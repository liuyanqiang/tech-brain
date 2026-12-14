# Kubernetes 笔记

[返回技术笔记](README.md) · [复制模板](../06-模板/技术笔记.md) · [回到首页](../README.md)

## HPA 显示内存使用率 75%，为什么监控面板只显示 37.5%？

更新于 2026-12-14 · 标签 `Kubernetes` `HPA` `内存`

### 要解决的问题

同一个 Pod，在同一时间点看到两个相差一倍的内存百分比。应用实际使用量没有变化，为什么一个数值已经超过扩容阈值？

### 适用条件与版本

Kubernetes 的 `autoscaling/v2`，指标类型为 `Resource`，目标类型为 `Utilization`。示例假设只有一个就绪 Pod 和一个容器，面板与 HPA 使用相同的内存采样值。计算可在本地 Python 3 直接运行。

### 结论与原因

HPA 计算资源利用率时使用资源申请量（request）作为分母。监控面板可能使用资源上限（limit）。排查时把两个百分比换回字节，再核对采样时间、容器集合与聚合方式。

### 最小示例

```python
usage_mib = 384
request_mib = 512
limit_mib = 1024

print(f"按申请量 {usage_mib / request_mib:.1%}")
print(f"按上限 {usage_mib / limit_mib:.1%}")
```

### 怎么验证

- **预期结果**　同样的 384 MiB，除以申请量得到 75.0%，除以上限得到 37.5%。
- **实际结果**　本地运行得到以上两个比例。只验证了示例计算，未连接真实集群。在集群侧需要核对 Pod 实际生效的资源配置和面板查询表达式。
- **失效条件**　若 HPA 目标为 `AverageValue`，它直接比较平均用量和目标值。若缺少相关资源申请量，利用率可能无法计算。多容器、多副本时还需核对指标范围。

### 参考资料

[Kubernetes 的资源申请与上限](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) · [Pod 数量与内存排查](../03-开发经验/排查Pod增多的原因.md)

## 为什么 HPA 同时看 CPU 和内存时，低内存利用率没有触发缩容？

更新于 2026-12-14 · 标签 `Kubernetes` `HPA` `多指标`

### 要解决的问题

工作负载当前有 4 个副本，CPU 利用率超过目标，内存利用率只有目标的一半。这两项指标给出的副本建议方向相反，控制器如何选择？

### 适用条件与版本

Kubernetes 的 `autoscaling/v2`，两个资源指标均可用，Pod 已就绪且采样完整。示例使用虚构数据，忽略稳定窗口、容差和每周期扩缩速度限制。

### 结论与原因

对每个指标，先用当前副本数乘以当前指标值与目标值之比，再向上取整。多指标 HPA 选取其中最大的副本建议，避免其中一项资源已经紧张时仍然缩容。

### 最小示例

```python
from math import ceil

current = 4
bounds = (2, 8)
metrics = {"cpu": (84, 60), "memory": (30, 60)}
proposals = {
    name: ceil(current * observed / target)
    for name, (observed, target) in metrics.items()
}
chosen = max(proposals.values())
print(proposals)
print(min(bounds[1], max(bounds[0], chosen)))
```

### 怎么验证

- **预期结果**　CPU 建议 6 个副本，内存建议 2 个，按范围裁剪后仍选 6。若最大副本数改成 5，则输出 5。
- **实际结果**　本地计算在两种上限下分别输出 6 和 5。示例验证了计算规则，未在集群中触发扩缩容。
- **失效条件**　真实 HPA 还会考虑缺失指标、容差、就绪状态和扩缩容策略。若一个指标读取失败、其他指标只建议缩容，控制器会跳过本次缩容。排查时对照 HPA 的 `status.conditions`、`status.desiredReplicas` 和事件记录。

### 参考资料

[HPA 算法与多指标决策](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/#algorithm-details) · [HPA 多指标示例](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/#autoscaling-on-multiple-metrics-and-custom-metrics)

## 缩容后平均内存升高，怎么判断是不是同一批进程在涨？

更新于 2026-12-14 · 标签 `Kubernetes` `内存` `监控`

### 要解决的问题

副本从 4 个减到 3 个，平均工作集从 150 MiB 上升到 170 MiB。被移除的恰好是低占用实例时，剩余进程即使没有多用内存，平均值也可能升高。

### 适用条件与版本

比较两个时点同一工作负载中同名业务容器的工作集，单位统一为 MiB。示例使用 Python 3.8 及以上，数据均为模拟值。

### 结论与原因

用 Pod UID 和容器实例 ID 组成键。只比较两个时点都存在的键，再逐个计算增量。Pod 内的容器重启后，UID 可以保持不变，容器实例 ID 会变化。示例中 Pod C 发生了重启，Pod D 被移除。

### 最小示例

```python
from statistics import mean

before = {("A", "a1"): 200, ("B", "b1"): 200, ("C", "c1"): 100, ("D", "d1"): 100}
after = {("A", "a1"): 200, ("B", "b1"): 200, ("C", "c2"): 110}
same = sorted(before.keys() & after.keys())
print(mean(before.values()), mean(after.values()))
print([(key, after[key] - before[key]) for key in same])
```

### 怎么验证

- **预期结果**　全体均值增加 20 MiB，持续运行的 A 和 B 各自增量均为 0。
- **实际结果**　本地 Python 3.9 输出 `150 170`，第二行只有 A 和 B，两项增量均为 0。仅验证了样本计算。
- **失效条件**　只看存活实例会产生幸存者偏差。应另查退出原因、重启次数和 OOM 记录，尤其关注被终止前的内存曲线。即使存活实例确有增长，也要在负载可比时观察多个回收周期，才能进一步判断泄漏风险。

### 参考资料

[Pod 生命周期](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) · [排查 Pod 增多的原因](../03-开发经验/排查Pod增多的原因.md)
