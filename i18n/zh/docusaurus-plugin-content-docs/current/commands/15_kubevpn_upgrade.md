---
sidebar_position: 15
---

# KubeVPN upgrade

升级 kubevpn 客户端到最新版本，自动从 GitHub 下载并安装最新的 kubevpn。安装前，升级命令会通过两个守护进程的 `Quit` RPC 请求它们退出。Quit 会尝试清理连接、代理和 sync 资源，但该清理是**尽力而为**的：失败会记录日志，不会阻止安装。升级后，请检查是否有残留资源，并根据需要手动对代理资源执行 leave、对 sync 资源执行 unsync，以及断开连接。

## 示例

### 将 kubevpn 升级到最新版本

```bash
kubevpn upgrade
```