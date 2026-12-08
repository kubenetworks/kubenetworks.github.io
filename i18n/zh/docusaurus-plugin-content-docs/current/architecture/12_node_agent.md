---
sidebar_position: 12
---

# 节点边界流量代理

KubeVPN 通过节点边界代理附加 proxy、run、sync 和显式 Service 目标，不会向工作负载注入 sidecar、修改 PodSpec 或触发滚动重启，也不提供 sidecar 或 Fargate 回退。

## 组件

- **Traffic manager**：集群侧单进程，提供 VPN 端点、xDS/DHCP、DNS 和生命周期协调，并发布目标附加状态与按节点派生的 xDS 配置。
- **Node-agent DaemonSet**：每个节点运行一个代理。每个代理拥有一条节点隧道，负责收敛带标记的主机 DNAT 规则并管理本地 Envoy 进程。
- **客户端数据面**：root daemon 管理本地 TUN、路由、DNS 和端口转发，user daemon 发送控制面意图。

## 附加与流量路径

1. `kubevpn proxy` 发布包含工作负载身份、端口、OwnerID 和可选请求头的附加状态。
2. manager 解析目标 Pod 和显式 Service，为相关节点发布直连监听器分配。
3. node-agent 在 `KUBE-SERVICES` 之前安装带标记的主机 `PREROUTING` DNAT 规则，将原 Pod IP/端口或 Service ClusterIP/ServicePort 的流量导向 Envoy 直连监听器。
4. 匹配请求头的流量经节点隧道转发到用户 TUN IP；不匹配的流量返回明确的 Pod IP/容器端口或 Service ClusterIP/ServicePort。
5. 所需直连监听器就绪后，附加操作才会报告成功。

显式 Service 附加不会重写 Service 的 `targetPort`；返回路径保留 ClusterIP/ServicePort，因此也保留 kube-proxy/IPVS 行为。

## 生命周期

- Pod 重新调度或代理重启后，会根据 manager 发布的状态收敛，不创建按目标 Pod 分配的 Job 或 DHCP 租约。
- leave 删除调用方的附加和派生路由状态，不需要恢复或滚动工作负载，因为原工作负载从未被修改。
- uninstall 删除 DaemonSet，代理退出时清理带标记的主机 DNAT 规则。
- sync 使用相同的附加路径，但派生路由将匹配流量解析到最新就绪的 sync clone Pod；只有 clone 包含 Syncthing 辅助容器。

## 安全与限制

代理使用 `hostNetwork: false`、`hostPID: true`、特权容器，并将主机 `/proc` 只读挂载到 `/host/proc`。manager 命名空间必须允许该特权 DaemonSet。这些权限是主机网络命名空间 DNAT 的必要条件，也构成重要信任边界。

`hostNetwork` 工作负载和遗留 sidecar 注入工作负载会被拒绝，不会自动迁移。无法允许 node-agent 的集群不能回退到 sidecar 或 Fargate。
