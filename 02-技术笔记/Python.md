# Python 笔记

[返回技术笔记](README.md) · [复制模板](../06-模板/技术笔记.md) · [回到首页](../README.md)

## pip 显示安装成功，为什么当前脚本找不到包？

更新于 2026-12-14 · 标签 `Python` `pip` `虚拟环境`

### 要解决的问题

同一台机器装了多个 Python 版本。终端里的 `pip` 可以查到依赖，IDE 或定时任务运行脚本时却报 `ModuleNotFoundError`。

### 适用条件与版本

Python 3.8 及以上，目标环境已安装 pip。示例在当前解释器中检查 pip 自身，无需联网安装包。

### 结论与原因

命令行的 `pip` 由搜索路径决定。用 `sys.executable` 取得运行脚本的解释器，再通过 `-m pip` 调用模块，就能让诊断命令与脚本使用同一个 Python。排查时要同时检查发行包的元数据和实际导入位置。

### 最小示例

在出错的启动环境中运行以下脚本。最后两行只比较版本，不会安装或卸载任何依赖。

```python
import subprocess
import sys
from importlib import metadata, util

print(sys.executable)
print(sys.prefix != sys.base_prefix)
print(util.find_spec("pip").origin)
report = subprocess.check_output([sys.executable, "-m", "pip", "--version"], text=True)
print(report.split()[1] == metadata.version("pip"))
```

### 怎么验证

- **预期结果**　第一行指向启动脚本的 Python，第二行判断是否使用标准 `venv`，第三行显示 pip 模块文件，最后一行在版本一致时为 `True`。
- **实际结果**　在本地 Python 3.9 运行后，pip 命令报告的版本与当前环境元数据一致。对实际故障还要比较终端、IDE 和任务执行器的解释器路径。
- **失效条件**　同一版本可以安装在多个环境，版本相同不能证明路径相同。发行包名和导入名也可能不同，例如 `scikit-learn` 对应 `sklearn`。查其他包时，先判断 `find_spec()` 是否返回 `None`，再读取路径。

### 参考资料

[Python 官方虚拟环境文档](https://docs.python.org/3/library/venv.html) · [升级 Python 后缺少二进制包](../04-踩坑记录/Python升级后缺少二进制包.md)

## CSV 有三行数据，为什么解析后只有两条记录？

更新于 2026-12-14 · 标签 `Python` `CSV` `数据核对`

### 要解决的问题

导出一批记录后，用文本行数减去表头，结果比程序读到的记录数多。逐条核对时还发现，某个标题里的英文逗号会让手写的分列逻辑错位。

### 适用条件与版本

Python 3.8 及以上。输入遵循 CSV 的常用约定，字段用逗号分隔，含逗号或换行的字段用双引号包裹。

### 结论与原因

CSV 的一条记录可以跨多个物理行。把完整文本流交给 `csv.reader`，用迭代次数统计记录数，另用 `reader.line_num` 标出已读物理行数。保留标识符的字符串类型，避免丢掉前导零。

### 最小示例

```python
import csv
import io

raw = 'id,title\r\n0012,"alpha,beta"\r\n0013,"line 1\r\nline 2"\r\n'
reader = csv.reader(io.StringIO(raw, newline=""), strict=True)
header = next(reader)
for number, row in enumerate(reader, start=1):
    assert len(row) == len(header)
    print(number, reader.line_num, row[0], repr(row[1]))
```

### 怎么验证

- **预期结果**　第一条记录在物理行 2 结束，标题是 `'alpha,beta'`。第二条在物理行 4 结束，标题是 `'line 1\r\nline 2'`。
- **实际结果**　Python 3.9 下共读出两条记录，每条两列，标识符分别保留为 `0012`、`0013`。把样本的换行从 CRLF 改为 LF 后，记录数和行号保持不变。
- **失效条件**　若导出方没有正确引用带换行的字段，解析器无法可靠还原记录。真实导入任务应显式检查列数并记录出错行，不能只依赖可能被优化掉的 `assert`。读取磁盘文件时用 `open("sample.csv", encoding="utf-8", newline="")`。

### 参考资料

[Python CSV 模块](https://docs.python.org/3/library/csv.html) · [reader.line_num 的含义](https://docs.python.org/3/library/csv.html#csv.csvreader.line_num)

## 向量召回为什么不能混用两版模型的向量？

更新于 2026-12-14 · 标签 `Python` `向量召回` `ONNX Runtime` `Milvus`

### 要解决的问题

模型升级期间，离线写入的内容向量和在线生成的查询向量可能来自不同版本。两版维度相同，检索请求也能成功，但相似度高的结果看起来不相关。把旧版和已看内容从返回列表中删除，又可能凑不够 TopK。

### 适用条件与版本

以 Go 和 Python 分别通过 ONNX Runtime 做推理、Milvus 按余弦相似度召回为背景。示例用 Python 3.8 及以上的标准库精确打分，假设每个候选条目有唯一标识，输入是有限实数。

### 结论与原因

维度相同只保证点积可以计算。假设新版把旧版的两个坐标轴交换了，旧版的 `(1, 0)` 在新版中应该表示为 `(0, 1)`。拿新版查询 `(1, 0)` 直接和旧坐标比较，余弦得分为 1，转换到相同坐标系后得分却为 0。

除非已经验证跨版本向量对齐，否则应按查询的 `model_version` 限定候选范围，排除已看内容，再取 TopK。版本还要能追溯到模型文件、输入预处理和输出层，方便核对 Go 与 Python 对同一份输入产生的向量。

### 最小示例

虚构五个候选条目。下方故意让旧版向量和已看条目占据混排的前两名。

```python
import math

rows = [
    ("old", "v1", (1, 0)),
    ("seen", "v2", (10, 1)),
    ("A", "v2", (4, 3)),
    ("B", "v2", (3, 4)),
    ("empty", "v2", (0, 0)),
]
seen = {"seen"}
eligible = [row for row in rows if row[1] == "v2" and row[0] not in seen]


def topk(query, candidates, k):
    norm = math.hypot(*query)
    if not norm:
        raise ValueError("查询向量不能为零")
    scores = []
    for item, _, vector in candidates:
        if len(vector) != len(query):
            raise ValueError("向量维度不一致")
        size = math.hypot(*vector)
        if not size:
            continue
        dot = sum(x * y for x, y in zip(query, vector))
        scores.append((item, dot / (norm * size)))
    return sorted(scores, key=lambda pair: (-pair[1], pair[0]))[:k]


mixed = topk((1, 0), rows, 2)
allowed = {row[0] for row in eligible}
print(mixed)
print([pair for pair in mixed if pair[0] in allowed])
print(topk((1, 0), eligible, 2))
```

### 怎么验证

- **预期结果**　混排后取前两名只有旧版和已看条目，事后过滤得到空列表。先过滤时，A、B 的得分依次为 0.8 和 0.6。
- **实际结果**　本地 Python 3.9 的输出符合预期。零向量候选被跳过，传入全零查询时抛出 `ValueError`。这里只验证了标准库示例，未运行 ONNX 推理或连接 Milvus。
- **失效条件**　若有效候选不足 K 条，预过滤也无法补足。实际检索使用近似索引时，可以先用同一批候选的精确排序作对照，再区分模型差异、过滤条件和近似检索误差。

### 参考资料

[Milvus 过滤检索](https://milvus.io/docs/filtered-search.md) · [Python 向量范数 math.hypot](https://docs.python.org/3/library/math.html#math.hypot)
