# 升级 Python 后，为什么安装 pandas 会报缺少 pkg_resources？

更新于 2026-12-14 · 标签 `Python` `pip` `wheel`

## 现象

Linux x86_64 构建环境从 CPython 3.11 切换到 3.12 后，同一份依赖清单在安装 `pandas==2.0.3` 时失败。末尾的错误指向构建脚本无法导入 `pkg_resources`。

## 定位过程

从报错向前看，先确认 pip 下载的是预编译包（`.whl`）还是源码包（如 `.tar.gz`）。在目标环境用支持 `--dry-run` 的 pip 运行以下命令，单独检查 pandas 是否有可用的二进制包。

```bash
python -VV
python -m pip --version
python -m pip install --dry-run --ignore-installed --no-deps \
  --only-binary=:all: 'pandas==2.0.3'
```

`--ignore-installed` 排除已安装包的影响，`--no-deps` 暂时跳过间接依赖，`--only-binary=:all:` 禁止回退到源码构建。这样可以把“找不到匹配的包”和“源码编译失败”分开检查。

如果找不到候选包，先核对包索引和 `python -m pip debug --verbose` 列出的兼容标签。镜像同步滞后、平台架构不同也会导致同类报错。

## 根因

当时锁定的 pandas 版本没有匹配该环境的 CPython 3.12 wheel。pip 因而尝试从源码构建，在构建阶段遇到 `pkg_resources` 导入错误。只在应用环境里补装工具包，未必能影响隔离的构建环境。

## 修复与取舍

保留 3.11 的原版本，为 3.12 单独选择有匹配 wheel 的版本。这样可以分开验证两套环境，代价是后续升级要维护两组版本约束。下面是当时的依赖片段，仅适用于这两个 Python 版本。其他版本会跳过这些行，需另行声明依赖。

```text
pandas==2.0.3         ; python_version == "3.11"
numpy==1.24.3         ; python_version == "3.11"
scikit-learn==1.3.0   ; python_version == "3.11"
pandas==2.1.4         ; python_version == "3.12"
numpy==1.26.4         ; python_version == "3.12"
scikit-learn==1.3.1   ; python_version == "3.12"
```

## 回归验证

在两套目标环境中分别对完整依赖清单执行检查。去掉 `--no-deps`，让间接依赖也参与解析。

```bash
python -m pip install --dry-run --ignore-installed \
  --only-binary=:all: -r requirements.txt
```

当时已验证 wheel 解析，尚未复跑业务流水线。正式升级前，还应在干净环境里实际安装依赖，执行 `python -m pip check`，并用固定样本对比升级前后的业务输出。

[返回踩坑记录](README.md) · [回到首页](../README.md)
