---
sidebar_position: 1
---

# 安全

本文档介绍使用 KubeVPN 时的安全考虑、权限和最佳实践。

## 本地权限

KubeVPN 在执行某些操作时需要提升权限：

- **TUN 设备创建**：创建虚拟网络接口需要 root/管理员权限
- **路由表管理**：修改系统路由以通过 TUN 设备路由集群流量
- **DNS 配置**：更新系统 DNS 设置以解析集群域名

首次使用时，KubeVPN 会请求权限提升（macOS/Linux 上是 sudo，Windows 上是 UAC）来设置这些组件。守护进程以提升的权限运行以维护网络连接，而 CLI 本身在初始设置后以非特权用户运行。

## 集群 RBAC

KubeVPN 使用 Kubernetes RBAC，并区分客户端与 traffic-manager 身份。所需权限包括：

- 读/写 ConfigMap，用于 IPAM 分配、Envoy 配置、attachment 状态和 reset 操作
- 读/写 Secret，用于 TLS 证书管理
- 在引导、升级或卸载 traffic manager 和 node agent 时，使用客户端 kubeconfig 创建/更新/删除 Deployment 和 DaemonSet
- 读取 Pod、Namespace、Service、Endpoints 和目标控制器，用于发现、DNS 配置、本地代理以及 attachment/sync 解析
- 通过 manager 发布 node-agent attachment 和 sync 路由；请求 sync 时，使用客户端 kubeconfig 创建/删除 sync clone 控制器

traffic manager 使用自己的 ServiceAccount，而不是自动使用开发者凭据。集中式安装保留通配的 proxy ClusterRole，用于跨命名空间目标解析和 attachment 发布；单命名空间安装使用命名空间级 Role。应将集中式通配授权视为较宽的信任边界。它不等同于完整的 cluster-admin，但确实授予对任意资源类型执行 create/update/patch/delete 的权限；这些变更操作并非正常 proxy 行为。

## 网络与 DNS

- **TUN 设备**：KubeVPN 创建一个隔离的 TUN 设备，仅路由进出 Kubernetes 集群的流量
- **DNS 隔离**：集群 DNS 查询通过集群路由，其他 DNS 查询继续使用系统解析器（Linux 除外，其中 `resolvectl` 设置每个链路的 DNS）
- **流量加密**：客户端与集群之间的所有数据平面流量都通过 TLS 加密，默认启用混淆（参见 [混淆](https://github.com/kubenetworks/kubevpn/blob/master/docs/54-traffic-obfuscation.md)）

## Node-agent 能力

KubeVPN 通过 `kubevpn-nodeagent` DaemonSet 在每个节点上运行一个 node agent。其 Pod 和容器的安全设置严格为：

- `hostNetwork: false`：agent 使用自己的 Pod IP 作为 DNAT 目标
- `hostPID: true`：agent 可以访问宿主机进程命名空间
- `privileged: true`：agent 容器以特权模式运行
- 宿主机 `/proc` 以**只读**方式挂载到 `/host/proc`

agent 会进入宿主机网络命名空间，并管理宿主机 DNAT 规则和本地 Envoy 进程。因此，即使宿主机 `/proc` 挂载为只读且禁用了 `hostNetwork`，`hostPID` 和特权模式仍构成重大的**节点级信任边界**。请保护 manager 命名空间、审查 agent 镜像，并审计此 DaemonSet 的变更。

manager 命名空间的准入控制和 Pod Security 策略必须允许特权 Pod。**不存在 sidecar 或 Fargate 回退路径**：无法准入此特权 DaemonSet 的集群不能使用 node-agent attachment 路径。

## 共享集群最佳实践

在共享集群上使用 KubeVPN 时：

1. **使用专用命名空间**：为 KubeVPN 创建一个特定的命名空间（例如 `kubevpn`），而不是使用 `default`
2. **限制权限**：使用 Kubernetes RBAC 限制 KubeVPN 在其他命名空间中可以执行的操作；不需要集中式通配授权时，优先使用单命名空间安装
3. **审计活动**：监控集群中的 Pod、Deployment、DaemonSet、ConfigMap 和 RBAC 创建/更新/删除
4. **正确清理**：始终使用 `kubevpn leave` 和 `kubevpn disconnect`，而不是终止进程，以确保资源被清理
5. **避免生产集群**：日常开发首选预发布或开发集群

## 最小权限与清理

KubeVPN 设计为：

- 使用现有的 kubeconfig 进行集群访问
- 通过 `kubevpn leave`、`kubevpn unsync` 和 `kubevpn disconnect` 清理代理/同步资源，包括 attachment 状态和按需创建的 sync clone
- 使用 `kubevpn disconnect` 时清理本地网络资源
- 完成设置后，仅保持 traffic manager 及其命名空间内、按节点运行的 `kubevpn-nodeagent` DaemonSet 常驻；`kubevpn uninstall` 会删除二者
- 使用自动轮换的临时 TLS 证书

DNS 故障排除请参阅：
- [Linux DNS](../faq/linux-dns.md)
- [Windows VMP](../faq/windows-vmp.md)

## 实现细节

深入的技术理解：

- [数据平面流混淆与 TLS 强制执行](https://github.com/kubenetworks/kubevpn/blob/master/docs/54-traffic-obfuscation.md)
- [流量管理器架构](https://github.com/kubenetworks/kubevpn/blob/master/docs/01-traffic-manager.md)
