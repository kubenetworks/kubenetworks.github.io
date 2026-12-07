---
sidebar_position: 12
---

# KubeVPN quit

断开与集群的连接，退出守护进程 gRPC 服务器并清理 dns 和 hosts。

退出 kubevpn 之前，它会移除代理附加和同步资源，断开与集群的连接，并清理 DNS 和 hosts 相关设置。此清理不会更改或重启原始工作负载。

# 示例

```bash
kubevpn quit
```

# 选项

```text
--debug=false:
是否启用调试模式，true 或 false
```