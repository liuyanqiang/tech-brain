# Kafka 笔记

[返回技术笔记](README.md) · [复制模板](../06-模板/技术笔记.md) · [回到首页](../README.md)

## 只有 4 个分区时，把消费者从 2 个加到 6 个会怎样？

更新于 2026-12-14 · 标签 `消费组` `分区分配` `扩容`

### 要解决的问题

消费服务的 Pod 数量接近分区数。扩容前，先估算新增的消费者能否分到工作，再判断当前瓶颈是否真的来自并行度。

### 适用条件与版本

以 Kafka 3.x 经典消费组为例。所有成员订阅同一个主题，使用轮询分配策略，消费组已经稳定。下面的分配模型用 Python 3.9 及以上版本即可运行。

### 结论与原因

同一组内，一个分区同一时刻只分配给一个成员。一个成员可以持有多个分区。4 个分区最多能让 4 个成员同时拿到该主题的分区。一个 Pod 可能启动多个消费者，计算时使用组成员数。

### 最小示例

把成员按固定顺序编号，依次把分区交给下一个成员。列表中每个数字代表一个成员拿到的分区数。

```python
def assignment_counts(partitions, members):
    counts = [0] * members
    for partition in range(partitions):
        counts[partition % members] += 1
    return counts


for members in (2, 4, 6):
    counts = assignment_counts(4, members)
    assert sum(counts) == 4
    assert sum(n > 0 for n in counts) == min(4, members)
    print(members, counts)
```

### 怎么验证

- **预期结果**　2 个成员各拿 2 个分区，4 个成员各拿 1 个，6 个成员中有 2 个空闲。
- **实际结果**　本地模型输出 `[2, 2]`、`[1, 1, 1, 1]`、`[1, 1, 1, 1, 0, 0]`。该模型只验证分配数量。实际部署需核对组成员、分区归属及各分区的输入速率。
- **失效条件**　多主题订阅、不同的分配策略或再均衡过程会改变具体归属。即便分区数均匀，热点分区仍可能使少数成员过载。

### 参考资料

[Kafka RoundRobinAssignor 的分配规则](https://kafka.apache.org/39/javadoc/org/apache/kafka/clients/consumer/RoundRobinAssignor.html) · [排查 Pod 增多的原因](../03-开发经验/排查Pod增多的原因.md)

## 总积压下降，为什么某个分区还在越积越多？

更新于 2026-12-14 · 标签 `消费位点` `Lag` `追赶时间`

### 要解决的问题

两个分区的总积压从 400 降到 250。仅按总量估算追赶时间，会掩盖其中一个分区持续落后的事实。

### 适用条件与版本

以 Kafka 3.x 经典消费组为例，连续两次采样相隔 60 秒。每个分区都有有效的已提交位点，窗口内没有重置位点或日志截断。示例使用 Python 3.9 及以上版本。

### 结论与原因

对每个分区，用日志末端位点减去已提交位点得到 lag。两次 lag 之差除以采样时长，得到平均每秒净消化的位点数。净消化为正、速率近似稳定且仍有积压时，才用当前 lag 除以该速率估算剩余时间。

### 最小示例

每个元组依次是日志末端位点和组已提交的下一次消费位点。两次采样都在持续写入。

```python
before = {0: (1000, 700), 1: (1000, 900)}
after = {0: (1100, 1000), 1: (1200, 1050)}
seconds = 60

for partition, (end, committed) in after.items():
    old_end, old_committed = before[partition]
    old_lag = old_end - old_committed
    lag = end - committed
    net_rate = (old_lag - lag) / seconds
    eta = 0 if lag == 0 else (lag / net_rate if net_rate > 0 else None)
    print(partition, old_lag, lag, eta)
```

### 怎么验证

- **预期结果**　分区 0 的 lag 从 300 降至 100，按当前速度约需 30 秒。分区 1 从 100 增至 150，继续按此速度运行无法追平。
- **实际结果**　本地样本计算输出 `0 300 100 30.0` 和 `1 100 150 None`。若现场出现类似分化，先对比各分区的写入量、处理耗时和提交频率，再决定是否扩容。
- **失效条件**　批量提交会让短窗口的位点跳变。日志压缩或事务记录也会让位点差与实际可处理的消息条数不同。缺少已提交位点时应单独标记，不能把它按 0 计算。

### 参考资料

[KafkaConsumer 的 position 与 committed offset](https://kafka.apache.org/39/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) · [排查 Pod 增多的原因](../03-开发经验/排查Pod增多的原因.md)

## 重复消费画像事件，怎样避免把一次播放累计两次？

更新于 2026-12-14 · 标签 `至少一次投递` `幂等` `画像统计`

### 要解决的问题

消费者把播放时长写入数据库后，在提交 Kafka 位点前退出。重新分配分区后，同一事件再次到达，直接累加会导致画像统计偏大。

### 适用条件与版本

使用手动提交位点的 Kafka 消费者，同一分区按顺序处理。每个逻辑事件有稳定且唯一的编号，重试时沿用该编号。示例使用 Python 3.9 及以上和 SQLite 3.24 及以上模拟数据库事务。

### 结论与原因

把去重记录和时长累加写进同一事务。只有首次插入事件编号时才更新画像。数据库提交后，再提交连续处理成功的下一消费位点。这样即使两次提交之间发生重启，重放也不会重复累加。

### 最小示例

三条输入都属于同一个示例用户，第一条与第三条代表同一次播放。

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
    CREATE TABLE seen (event_id TEXT PRIMARY KEY);
    CREATE TABLE profile (seconds INTEGER NOT NULL);
    INSERT INTO profile VALUES (0);
""")

for event_id, seconds in [("e1", 12), ("e2", 8), ("e1", 12)]:
    with db:
        result = db.execute(
            "INSERT INTO seen VALUES (?) ON CONFLICT(event_id) DO NOTHING",
            (event_id,),
        )
        if result.rowcount == 1:
            db.execute("UPDATE profile SET seconds = seconds + ?", (seconds,))

total = db.execute("SELECT seconds FROM profile").fetchone()[0]
assert total == 20
print(total)
db.close()
```

### 怎么验证

- **预期结果**　两次不同播放合计 20 秒。重复的 e1 不再增加 12 秒。
- **实际结果**　内存数据库输出 `20`，验证了重复输入的写入结果。示例没有使用 Kafka 集群，也没有模拟分区再均衡。
- **失效条件**　重试换了事件编号，或去重记录早于重放期限被清理，旧消息仍会重复计数。多用户场景还要按用户定位更新行，事件编号仅在用户内唯一时使用联合唯一键。

### 参考资料

[KafkaConsumer 手动提交位点](https://kafka.apache.org/39/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) · [SQLite UPSERT](https://www.sqlite.org/lang_upsert.html)
