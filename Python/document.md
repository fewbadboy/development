# Python

## [虚拟环境](https://fastapi.tiangolo.com/zh/virtual-environments/#activate-the-virtual-environment)

```shell
# Windows PowerShell
# Python 自带的 venv 模块创建一个 .env 目录的虚拟环境
python -m venv .env
# 激活虚拟环境
.env\Scripts\Activate.ps1
# 退出虚拟环境
deactivate
```

## 依赖管理 uv

```shell
# 安装多个版本
# install uninstall list pin find
uv python install 3.13 3.14

# 当前目录使用特定版本
uv python pin 3.13

# 创建项目
# add/remove sync lock run build publish
# uv lock --upgrade
# uv lock --upgrade-package <package>==<version>
# uv sync
uv init <project-name>

# 创建虚拟环境
uv venv --python 3.14.7

# 取代 pip 
uv pip install/show/check/list/uninstall/tree

# 清理缓存
uv cache clean/prune/dir

# 升级 
uv self update

# 安装工具，比反复调用 uvx 方便
uv tool install/upgrade

# 删除
rm $HOME\.local\bin\uv.exe
rm $HOME\.local\bin\uvx.exe
rm $HOME\.local\bin\uvw.exe
```
