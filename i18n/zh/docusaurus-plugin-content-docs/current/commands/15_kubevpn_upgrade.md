---
sidebar_position: 15
---

# KubeVPN upgrade

升级 kubevpn 客户端到最新版本，自动从 GitHub 下载并安装最新的 kubevpn。升级前，请先对所有已代理资源执行 leave，并移除所有 sync 资源；然后断开与所有 Kubernetes 集群的连接，最后将本地守护进程 gRPC 服务器升级到最新版本。

## 示例

### 将 kubevpn 升级到最新版本

```bash
kubevpn upgrade
```