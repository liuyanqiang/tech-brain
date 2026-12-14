# MySQL 笔记

[返回技术笔记](README.md) · [复制模板](../06-模板/技术笔记.md) · [回到首页](../README.md)

## 在第 2 位插入条目，如何避免位置唯一键冲突？

更新于 2026-12-14 · 标签 `InnoDB` `行锁` `唯一索引`

### 要解决的问题

列表原有 A、B、C 三项。把 X 放到第 2 位，若先把 B 从 2 改成 3，就会撞上 C 的位置。两个会话同时插入时，还可能基于同一份旧顺序计算新位置。

### 适用条件与版本

MySQL 8.0 及以上，InnoDB 表。列表有独立的父记录，所有排序操作都遵循相同的加锁顺序。以下 SQL 在空的本地练习库里运行。

### 结论与原因

先按主键锁定父记录。即使列表为空，同一列表的写入者也能在这行上排队。向后挪一位时，单表 `UPDATE` 按位置降序更新，先让出第 3 位，再让出第 2 位。唯一约束负责防止重号，位置连续性仍由写入逻辑维护。

### 最小示例

先在会话 A 建表并持有锁。两个会话使用同一练习库。

```sql
CREATE TABLE demo_list (
    id INT PRIMARY KEY
) ENGINE=InnoDB;

CREATE TABLE demo_item (
    list_id INT NOT NULL,
    item CHAR(1) NOT NULL,
    pos INT NOT NULL,
    PRIMARY KEY (list_id, item),
    UNIQUE KEY uq_position (list_id, pos)
) ENGINE=InnoDB;

INSERT INTO demo_list VALUES (7);
INSERT INTO demo_item VALUES (7, 'A', 1), (7, 'B', 2), (7, 'C', 3);

START TRANSACTION;
SELECT id FROM demo_list WHERE id = 7 FOR UPDATE;
```

在会话 B 尝试获取同一行。这里使用 `NOWAIT` 让锁冲突立即可见。出现预期错误后，在 B 执行最后一行结束事务。

```sql
START TRANSACTION;
SELECT id FROM demo_list WHERE id = 7 FOR UPDATE NOWAIT;
ROLLBACK;
```

回到会话 A 继续执行。实际接入时要确认父行存在、目标位置有效。任一写入失败都应回滚整个事务。

```sql
UPDATE demo_item
SET pos = pos + 1
WHERE list_id = 7 AND pos >= 2
ORDER BY pos DESC;

INSERT INTO demo_item VALUES (7, 'X', 2);
COMMIT;
SELECT item, pos FROM demo_item WHERE list_id = 7 ORDER BY pos;
```

### 怎么验证

- **预期结果**　B 收到锁冲突，A 最终读到 `A1 X2 B3 C4`。
- **实际结果**　在隔离的 MySQL 8.4.13 实例中使用两个连接，B 返回错误码 `3572`，A 的顺序与预期一致。
- **失效条件**　其他入口绕过父行锁时，并发操作不再按约定串行。已有条目互换位置涉及循环依赖，也无法仅靠降序更新处理。

### 参考资料

[列表按指定位置排序](../05-方案设计/列表按指定位置排序.md) · [MySQL 单表 UPDATE 的执行顺序](https://dev.mysql.com/doc/refman/8.4/en/update.html)

## 相同发布时间的记录如何稳定翻到下一页？

更新于 2026-12-14 · 标签 `游标分页` `复合索引` `ORDER BY`

### 要解决的问题

按发布时间倒序，每页两条。若三条记录时间相同，下一页使用 `published_at < 上页末尾时间` 会跳过第三条，改成小于等于又会重复前两条。

### 适用条件与版本

MySQL 8.0 及以上。按固定频道查询，发布时间非空、精度不丢失，主键唯一。示例使用独立练习表。

### 结论与原因

排序、游标和下一页条件必须采用相同顺序。先按发布时间倒序，再按主键倒序。游标保存上一页最后一条的两个值。复合索引将等值过滤列放在前面，后面按排序列排列。

### 最小示例

```sql
CREATE TABLE demo_feed (
    id INT PRIMARY KEY,
    channel_id INT NOT NULL,
    published_at DATETIME NOT NULL,
    KEY idx_page (channel_id, published_at DESC, id DESC)
) ENGINE=InnoDB;

INSERT INTO demo_feed VALUES
    (10, 7, '2026-01-01 09:00:00'),
    (11, 7, '2026-01-01 10:00:00'),
    (12, 7, '2026-01-01 10:00:00'),
    (13, 7, '2026-01-01 10:00:00'),
    (14, 8, '2026-01-01 10:00:00');

SELECT id, published_at FROM demo_feed
WHERE channel_id = 7
ORDER BY published_at DESC, id DESC
LIMIT 2;

SET @last_time = '2026-01-01 10:00:00', @last_id = 12;
SELECT id, published_at FROM demo_feed
WHERE channel_id = 7
  AND (published_at < @last_time
       OR (published_at = @last_time AND id < @last_id))
ORDER BY published_at DESC, id DESC
LIMIT 2;
```

### 怎么验证

- **预期结果**　第一页是 `13, 12`，第二页是 `11, 10`。记录 14 属于其他频道。
- **实际结果**　MySQL 8.4.13 上两页共返回四个不同的主键。小样本只验证查询语义，查询成本需要另用代表性数据和执行计划评估。
- **失效条件**　翻页期间修改排序字段或切换过滤条件可能造成重复或遗漏。对账导出需要固定数据快照。普通动态列表应将游标与筛选条件绑定。

### 参考资料

[MySQL 对 LIMIT 与排序的说明](https://dev.mysql.com/doc/refman/8.4/en/limit-optimization.html) · [MySQL 复合索引](https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html)

## 合集成员不见了，视频状态条件应该放在 ON 还是 WHERE？

更新于 2026-12-14 · 标签 `LEFT JOIN` `NULL` `查询语义`

### 要解决的问题

后台要核对合集里的所有有效成员，播放页只显示可播放的视频。两处都用了左连接，后台却看不到下架视频对应的成员关系。

### 适用条件与版本

MySQL 8.0 及以上。关系表标识成员是否仍属于合集，视频表单独记录能否播放。示例使用当前会话的临时表。

### 结论与原因

以成员关系为左表，把视频状态写在 `ON` 中，只限制右表能否匹配。没有匹配时，左表的成员编号仍会保留。把 `v.playable = 1` 放到 `WHERE` 中还会过滤连接后的行，补出的 `NULL` 也无法通过该条件。播放页需要这种筛选时，可以直接写成内连接。

在第一种写法中，`COUNT(*)` 可统计有效关系数，`COUNT(v.id)` 只统计匹配到的可播放视频数。这里要求右表的编号唯一，避免一次匹配放大计数。

### 最小示例

```sql
CREATE TEMPORARY TABLE demo_member (
    list_id INT, video_id INT, active INT
);
CREATE TEMPORARY TABLE demo_video (
    id INT PRIMARY KEY, playable INT
);
INSERT INTO demo_member VALUES (7, 1, 1), (7, 2, 1), (7, 3, 1), (7, 4, 0);
INSERT INTO demo_video VALUES (1, 1), (2, 0), (4, 1);

SELECT m.video_id, v.id
FROM demo_member m
LEFT JOIN demo_video v ON v.id = m.video_id AND v.playable = 1
WHERE m.list_id = 7 AND m.active = 1
ORDER BY m.video_id;

SELECT m.video_id, v.id
FROM demo_member m
LEFT JOIN demo_video v ON v.id = m.video_id
WHERE m.list_id = 7 AND m.active = 1 AND v.playable = 1
ORDER BY m.video_id;
```

### 怎么验证

- **预期结果**　第一条保留 1、2、3，第二条仅返回 1。成员 4 已移出合集，两条都排除它。
- **实际结果**　MySQL 8.4.13 返回的第一组为 `(1,1)、(2,NULL)、(3,NULL)`，第二组仅有 `(1,1)`。
- **失效条件**　第一条无法区分视频不存在与视频不可播放。若要诊断具体原因，只按编号连接，在结果列中同时查看 `v.id` 和 `v.playable`。

### 参考资料

[MySQL 外连接与条件过滤](https://dev.mysql.com/doc/refman/8.4/en/outer-join-simplification.html)
