# Python

## [虚拟环境](https://fastapi.tiangolo.com/zh/virtual-environments/#activate-the-virtual-environment)

```shell
# Windows PowerShell
# Python 自带的 venv 模块创建一个 env 目录的虚拟环境
python -m venv .venv
# 激活虚拟环境
.venv\Scripts\Activate.ps1
```

## Python 版本管理

pyenv

## 依赖管理 uv

```shell
# 创建项目
uv init puppy

# 创建虚拟环境
uv venv

# 安装依赖
uv add requests
```
