---
sidebar_position: 10
---

# 支持多种协议

支持 OSI 模型三层及三层以上的协议，例如：

- TCP
- UDP
- ICMP
- gRPC
- Thrift
- WebSocket
- HTTP
- ...

:::note
完整的协议支持（含 UDP、ICMP）适用于 VPN 数据面——`kubevpn connect` 以及代理非 Service 类工作负载（如 `kubevpn proxy deployment/xxx`），它们使用 TUN 设备。

显式代理 Service（`kubevpn proxy service/xxx`）使用相同的节点边界 DaemonSet、node-agent 直连监听器和主机 DNAT，Service 及后端工作负载保持不变。它会拦截已声明的 TCP 和 UDP Service 端口；ICMP 不是 Service 端口协议。不带 `--headers` 时，所有已声明端口都会被拦截；带 `--headers` 时，只有匹配的流量进入本地，不匹配的流量返回原 Pod 或 Service ClusterIP/ServicePort。不提供 Fargate 或受限集群的 sidecar 回退。请参阅[节点边界流量代理](../architecture/12_node_agent.md)。
:::