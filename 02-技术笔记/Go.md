# Go 笔记

[返回技术笔记](README.md) · [复制模板](../06-模板/技术笔记.md) · [回到首页](../README.md)

## 给下游 RPC 设置更长的超时，能延长上游请求吗？

更新于 2026-12-14 · 标签 `Go` `context` `RPC`

### 要解决的问题

入口请求只剩 200 毫秒，下游客户端配置了 1 秒超时。排查提前返回时，应该查哪个计时器？

### 适用条件与版本

Go 1.7 及以上。调用方把同一条请求链的上下文传给下游，下游客户端支持取消。示例只依赖标准库。

### 结论与原因

从父上下文派生的子上下文采用两个截止时间中较早的一个。即使子超时更长，父请求取消时，子请求也会收到取消信号。排查时先读 `ctx.Deadline()` 和 `ctx.Err()`，再检查客户端是否另设了更短的超时。

### 最小示例

将以下代码保存为 `main.go` 并执行 `go run main.go`。示例故意设置较长的超时，再主动取消父请求，避免测试依赖精确的休眠时间。

```go
package main

import (
	"context"
	"fmt"
	"time"
)

func main() {
	parent, stop := context.WithTimeout(context.Background(), time.Minute)
	child, cancel := context.WithTimeout(parent, 2*time.Minute)
	defer cancel()

	p, _ := parent.Deadline()
	c, _ := child.Deadline()
	fmt.Println(c.Equal(p))

	stop()
	<-child.Done()
	fmt.Println(child.Err() == context.Canceled)
}
```

### 怎么验证

- **预期结果**　两行均为 `true`。第一行说明子请求继承较早的截止时间，第二行说明主动取消会向下传播。
- **实际结果**　在 Go 1.24 下运行得到两行 `true`。把子超时改为 30 秒后，第一行变为 `false`，第二行仍为 `true`。
- **失效条件**　若用新的 `context.Background()` 发起下游请求，继承关系就断了。具体 RPC 框架如何把剩余时间传到另一台机器，还需结合框架配置验证。

### 参考资料

[Go 标准库的 WithDeadline 说明](https://pkg.go.dev/context#WithDeadline) · [gRPC 的截止时间传播](https://grpc.io/docs/guides/deadlines/)

## 消费者提前返回，如何避免生产者卡在发送操作上？

更新于 2026-12-14 · 标签 `Go` `goroutine` `channel`

### 要解决的问题

并发查找只需要第一个结果。调用方拿到结果就退出，另一个结果没有接收者，后台任务可能一直阻塞在 `out <- value`。

### 适用条件与版本

Go 1.7 及以上。示例采用一个生产者和无缓冲通道，接收者只取一项。每段代码可独立保存为 `main.go` 运行。

### 结论与原因

给每个可能阻塞的发送操作加上取消分支。消费端提前退出时显式发出取消信号，再等待生产者退出。增大缓冲区只能容纳有限数量的未读结果，一旦写满，同样会阻塞。

### 最小示例

```go
package main

import (
	"context"
	"fmt"
)

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	out := make(chan int)
	done := make(chan struct{})

	go func() {
		defer close(done)
		defer close(out)
		for _, v := range []int{7, 8} {
			select {
			case out <- v:
			case <-ctx.Done():
				return
			}
		}
	}()

	fmt.Println(<-out)
	cancel()
	<-done
	fmt.Println("producer stopped")
}
```

### 怎么验证

- **预期结果**　消费者只读到 `7`，随后打印 `producer stopped`。最后一行只有在生产者关闭 `done` 后才能出现。
- **实际结果**　在 Go 1.24 运行并重复检查，进程均正常结束。示例验证了发送等待可以被取消。
- **失效条件**　如果生产者在发送前还会阻塞于网络读写，需为那次操作设置截止时间或传入上下文。多个生产者共用一个输出通道时，应由协调者等待全部生产者退出后统一关闭通道。

### 参考资料

[Go 官方文章《Pipelines and cancellation》](https://go.dev/blog/pipelines) · [Go 规范中的 select](https://go.dev/ref/spec#Select_statements)

## 为什么 Go 与 Python 选出的召回种子会差一条？

更新于 2026-12-14 · 标签 `Go` `Python` `向量召回` `去重`

### 要解决的问题

把向量召回逻辑从 Python 迁到 Go 时，明明候选分数相同，最终可用于查相似内容的种子数量却差了一条。排查时先对比发起向量检索前的种子列表，看看差异从哪一步开始。

### 适用条件与版本

这次对齐以 Python 行为为准。旧版 Go 会继续向后扫描，直到选满或耗尽候选。对齐后只在排序后的前 N 行内去重，相似向量和缺少向量的候选都会占用名额。其他业务如果承诺返回固定数量的有效种子，可能需要另行设计补位规则。

### 结论与原因

先把多路候选合并为一个列表，再按约定排序。下面用两组虚构候选演示，同分时按来源顺序、来源内顺序打破平局。第一组为 `A(95)、B(90)、D(80)`，第二组为 `A(95)、C(90)`。排序后得到 `A A B C D`，取前 4 个名额，只有 C 缺向量。

实际去重还会比较向量相似度。为了只观察截断顺序的影响，这里简化为按内容 ID 去重，两种顺序均在最后过滤缺向量的候选。

| 处理顺序 | 去重和截断都完成后 | 可用种子 |
| --- | --- | --- |
| 先去重再取 4 个 | A B C D | A B D |
| 先取 4 行再去重 | A B C | A B |

第二种顺序保留了前 4 行的边界。第二个 A 占了一个位置，C 缺向量也不会让第 5 行的 D 递补。两边应先对齐这些中间结果，再核对向量检索返回值。

### 最小示例

下面从已经排好序的切片开始，输出按首次出现顺序保留，避免遍历 Go 的 map 时打乱结果。

```go
package main

import "fmt"

func take(rows []string, k int) []string {
	if k <= 0 {
		return nil
	}
	if k < len(rows) {
		return rows[:k]
	}
	return rows
}

func unique(rows []string) []string {
	seen := map[string]bool{}
	var out []string
	for _, id := range rows {
		if !seen[id] {
			seen[id] = true
			out = append(out, id)
		}
	}
	return out
}

func main() {
	rows := []string{"A", "A", "B", "C", "D"}
	hasVector := map[string]bool{"A": true, "B": true, "D": true}
	for _, ids := range [][]string{take(unique(rows), 4), unique(take(rows, 4))} {
		var usable []string
		for _, id := range ids {
			if hasVector[id] {
				usable = append(usable, id)
			}
		}
		fmt.Println(ids, usable)
	}
}
```

### 怎么验证

- **预期结果**　两行分别为 `[A B C D] [A B D]` 和 `[A B C] [A B]`。
- **实际结果**　本地 Go 1.24 输出与预期一致。把两处名额都改为 0，均得到空列表。改为 6，两个版本的可用种子都变成 `A B D`。这里只验证了种子筛选，没有访问向量库。
- **失效条件**　若边界处有同分候选，两边输入顺序不同，即使都用稳定排序也可能截出不同结果。应先固定来源顺序或约定一致的次级排序键，再比较每一步的 ID 列表。

### 参考资料

[Go 的稳定排序](https://pkg.go.dev/sort#SliceStable) · [Python 排序稳定性](https://docs.python.org/3/howto/sorting.html#sort-stability-and-complex-sorts)
