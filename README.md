# pyflow-releases

pyflow 的分发件仓库，**只放安装包**，源码与 CI 在 [data-python/pyflow](https://github.com/data-python/pyflow)。

## 下载

到 [Releases](https://github.com/data-python/pyflow-releases/releases) 按平台取对应资产：

| 平台 | 资产 | 说明 |
| --- | --- | --- |
| Windows | `pyflow-<日期>.exe` | 单文件绿色版，需 Edge WebView2 运行时（Win10/11 一般自带） |
| macOS | `pyflow-macos.zip` | 内含 `pyflow.app`，保留符号链接，解压后首次运行需在系统设置里放行 |
| Linux | `pyflow-linux.tar.gz` | 文件夹版，解压即用；CI 用 Ubuntu 22.04 构建（glibc ≥ 2.35） |

## 发版流程

在源码仓库推 `v*` tag 触发 `.github/workflows/build.yml`，三端构建通过后由 release job 跨仓库发布到这里，tag 与源码仓库保持一致。

手动触发 workflow（`workflow_dispatch`）只产出 Actions artifact，不会发到这里。
