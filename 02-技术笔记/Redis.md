# Redis 笔记

[返回技术笔记](README.md) · [复制模板](../06-模板/技术笔记.md) · [回到首页](../README.md)

## 分批写入有序集合时，为什么第二次 ZADD 只返回 1？

更新于 2026-12-14 · 标签 `ZADD` `NX` `去重`

### 要解决的问题

把不同批次的历史记录写入同一个有序集合，两批各有两条，第二批的返回值却只有 1。要判断是否丢数据，还需要看重复成员及其分数。

### 适用条件与版本

Redis 3.0.2 及以上，支持 `ZADD NX` 和 `CH`。在空的本地练习库中用 `redis-cli` 执行。示例用成员标识条目，用分数表示顺序。

### 结论与原因

有序集合按成员去重。默认的 `ZADD` 返回新增成员数，即使修改了已有成员的分数，也不把这次修改计入返回值。`NX` 只允许新增，保留第一次写入的分数。`CH` 则把新增和确实改变分数的成员都计入返回值。

### 最小示例

```redis
ZADD demo:ranking NX 10 a 20 b
ZADD demo:ranking NX 25 b 30 c
ZSCORE demo:ranking b
ZCARD demo:ranking
ZADD demo:ranking 25 b
ZSCORE demo:ranking b
ZADD demo:ranking CH 26 b
ZADD demo:ranking CH 26 b
```

### 怎么验证

- **预期结果**　两批新增数分别是 `2` 和 `1`。重复的 b 保留分数 20，去重后共有 3 个成员。默认写入将分数改为 25，返回值仍为 0。带 `CH` 的两次写入分别返回 1 和 0。
- **实际结果**　隔离的 Redis 8.0.1 实例依次返回 `2、1、20、3、0、25、1、0`。
- **失效条件**　如果业务要求最新时间优先，乱序到达时 `NX` 可能保留旧分数。只有当分数越大一定代表数据越新时，才适合考虑 Redis 6.2 起提供的 `GT`。

### 参考资料

[Redis ZADD 参数和返回值](https://redis.io/docs/latest/commands/zadd/) · [分批回填与半成品缓存](../04-踩坑记录/Redis分批回填与半成品缓存.md)

## 只在第一批设置了过期时间，为什么后面会留下永久键？

更新于 2026-12-14 · 标签 `TTL` `EXPIRE` `回填`

### 要解决的问题

后台任务为第一批临时数据设置过期时间。任务中途停顿，恢复后继续写入。最后看到临时键的 `TTL` 为 `-1`，而第一批成员已经消失。

### 适用条件与版本

Redis 2.8 及以上，`TTL` 会区分键不存在和键未设置过期时间。示例使用独立的临时键，假设只有一个任务向它写入。

### 结论与原因

向现有有序集合追加成员会保留原有过期时间。若键已过期，下一次 `ZADD` 会创建一个新集合。新键没有继承旧键的成员和过期时间。任务应在后续写入前检查临时键是否还属于本轮任务，失效后放弃本轮并重新构建。

### 最小示例

在空的本地练习库连续执行。用 `EXPIRE ... 0` 立即删除临时键，模拟下一批开始前旧键已过期。

```redis
ZADD demo:part:7 1 a
EXPIRE demo:part:7 300
ZADD demo:part:7 2 b
TTL demo:part:7
EXPIRE demo:part:7 0
TTL demo:part:7
ZADD demo:part:7 3 c
TTL demo:part:7
ZRANGE demo:part:7 0 -1
```

### 怎么验证

- **预期结果**　第一处 `TTL` 为正且不超过 300，第二处为 `-2`（键不存在），第三处为 `-1`（键存在且没有过期时间）。最终只剩成员 c。
- **实际结果**　Redis 8.0.1 本地连续执行时，三次依次读到 `300、-2、-1`，最终集合为 `[c]`。
- **失效条件**　先读 `TTL` 再单独写入，期间键仍可能过期。实际任务可用每轮唯一的键名，在短 Lua 脚本内检查剩余有效期再追加，发布前校验版本和成员完整性。只给新键补过期时间不能找回丢失的批次。

### 参考资料

[Redis TTL 的特殊返回值](https://redis.io/docs/latest/commands/ttl/) · [Redis EXPIRE 与原地更新](https://redis.io/docs/latest/commands/expire/) · [分批回填与半成品缓存](../04-踩坑记录/Redis分批回填与半成品缓存.md)

## 画像异步重建时，如何防止晚到的旧结果覆盖新版？

更新于 2026-12-14 · 标签 `画像缓存` `版本控制` `Lua`

### 要解决的问题

缓存里有第 7 版画像。第 8 版和第 9 版先后开始重建，但第 9 版先完成。若按完成顺序直接写入，最后读到的画像会退回第 8 版。

### 适用条件与版本

Redis 4.0 及以上。数据源为每个对象提供严格递增的快照版本，使用不超过 53 位的正整数。示例只处理已经初始化的单个哈希键，重建期间允许读取上一版完整结果。

### 结论与原因

先在缓存外生成完整画像。计算失败时保留旧值。成功后用短 Lua 脚本在 Redis 内比较已发布版本，仅当候选版本更大时，一次写入版本和内容。若在应用里先读后写，两个任务可能都读到第 7 版并同时通过检查。

### 最小示例

在空的本地练习库执行。两次 `EVAL` 使用相同逻辑，参数依次为候选版本和简化的画像内容。

```redis
HSET demo:profile version 7 data old
EVAL "local v=redis.call('HGET',KEYS[1],'version') if not v or tonumber(v)>=tonumber(ARGV[1]) then return 0 end redis.call('HSET',KEYS[1],'version',ARGV[1],'data',ARGV[2]) return 1" 1 demo:profile 9 fresh
EVAL "local v=redis.call('HGET',KEYS[1],'version') if not v or tonumber(v)>=tonumber(ARGV[1]) then return 0 end redis.call('HSET',KEYS[1],'version',ARGV[1],'data',ARGV[2]) return 1" 1 demo:profile 8 late
HMGET demo:profile version data
```

### 怎么验证

- **预期结果**　第 9 版写入成功，第 8 版被拒绝，版本和内容始终一起读取。
- **实际结果**　Redis 8.0.1 上两次脚本依次返回 `1` 和 `0`，最后读到 `9、fresh`。
- **失效条件**　键过期或被淘汰时，已发布的版本也会丢失。脚本遇到版本缺失会拒绝发布，调用方需从权威数据源重新确认最新快照后初始化，不能直接采纳晚到结果。

### 参考资料

[Redis Lua 脚本的原子执行](https://redis.io/docs/latest/develop/programmability/eval-intro/) · [分批回填与半成品缓存](../04-踩坑记录/Redis分批回填与半成品缓存.md)
