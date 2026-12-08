---
sidebar_position: 11
---

# IPv6 / 双栈架构

KubeVPN 端到端采用双栈：每一层处理地址时都**同时处理一个 IPv4 和一个 IPv6 地址对**。一次连接会从两个地址池
各分配一个地址，TUN 设备承载两者，路由和 DNS 为两族同时编程，gVisor 栈同时转发两者，Envoy 为可用地址族生成
直接监听器和 TUN 端点。

IPv6 尽力启用。当客户端或管理器不支持 IPv6 时，会优雅跳过 v6 部分，因此纯 IPv4 环境仍然可用。

## 地址池

定义在 `pkg/config/config.go`：

| 常量 | 值 | 作用 |
|---|---|---|
| `IPv4Pool` | `198.18.0.0/16` | TUN IPv4 分配池（基准测试保留段） |
| `IPv6Pool` | `2001:2::/64` | TUN IPv6 分配池（基准测试保留段） |

两个段都取自为基准测试保留的地址块（RFC 2544 / RFC 5180），以避免与真实集群流量冲突。

## v4/v6 对如何贯穿整栈

```text
DHCP               RentIP → 从两个 ipallocator.Range 位图返回 (IPv4, IPv6) 对
   │
NetworkManager     localTunIPv4 + localTunIPv6；ChangeTunIP() 热更新两者
   │
TUN 设备           分配两个地址；按平台走 v6 路径；按族配置路由 + iptables/ip6tables
   │
gVisor 栈          ipv4.NewProtocol + ipv6.NewProtocol；两者都开启转发
   │
DNS                为 AF_INET 和 AF_INET6 设置解析器
   │
Envoy xDS          LocalTunIPv6 传播到规则；按可用地址族生成直接监听器/端点
```

### DHCP——成对分配

DHCP 管理器持有**两个**分配位图，一个基于 IPv4 池，一个基于 IPv6 池。每次租用都返回一个 v4+v6 对；释放时按 IP
是否为 IPv4 分派。这保证每个连接都有一致的地址对，而非独立的 v4/v6 租约。

### NetworkManager——地址对持有者

`localTunIPv4` 和 `localTunIPv6` 是数据面的规范地址对。当控制面返回 TUN IP 时，非空 IPv6 字段会被解析为 v6 CIDR。
`ChangeTunIP(newIPv4, newIPv6)` 在不重启栈的情况下热更新两者。

### TUN 设备——按平台分配 v6

两个地址都分配到接口上；v6 路径按平台不同：

- **macOS/BSD**：只*添加*别名，因此会先移除旧地址，避免设备携带两个 IP。
- **Windows**：基于 `winipcfg` LUID 的地址管理。
- **Linux**：netlink。

路由与之对应：为 IPv4 配置 `nat PREROUTING` DNAT，为 IPv6 配置平行的 `ip6tables` 规则。这些本地 TUN 路由与
工作负载拦截不同：[节点边界流量代理](12_node_agent.md)收敛指向管理器所发布直接监听器的主机 DNAT，不修改工作负载 PodSpec。

### gVisor 栈——双网络协议

栈同时注册 `ipv4.NewProtocol` 和 `ipv6.NewProtocol`，设置每协议选项，并通过 `SetForwardingDefaultAndAllNICs`
为两族开启转发。

### DNS——双族

在 Windows 上，对 `AF_INET` 和 `AF_INET6` 都调用 `SetDNS`，销毁时两者都刷新。其他平台为两族配置解析器。

### Envoy xDS——直接监听器与按族端点

IPv6 TUN 地址携带在每条规则中，并传播到按节点派生的 Virtual。管理器发布每个 Pod 或显式 Service 原始端点及其
直接监听器端口；节点代理收敛指向这些监听器的主机 DNAT，并运行本地 Envoy 进程。

每个节点代理都使用共享的内嵌 `envoy.yaml` bootstrap 渲染配置，并设置唯一管理端口。不存在按工作负载选择 bootstrap
或修改工作负载附加的过程。生成快照时，管理器的 `DetectSupportIPv6` 检查决定 xDS 是否在 IPv4 之外添加 IPv6 TUN
端点；为空或不可用的 v6 地址会被跳过。不匹配的流量仍返回显式原始端点。附加生命周期见
[节点边界流量代理](12_node_agent.md)。

## 能力检测

| 检查 | 作用 |
|---|---|
| `IsIPv6Enabled` | 客户端主机是否有 IPv6（任一接口上有非环回 v6 地址，或 Windows 注册表标志） |
| `DetectSupportIPv6` | 管理器内核是否支持 IPv6，用于控制生成的 xDS 中的 IPv6 TUN 端点 |
| `IsIPv6(packet)` | 对原始数据包的首字节检查，用于数据面按族路由 |

IPv6 不可用时，会跳过 v6 部分的分配/赋值及其 TUN 端点生成，但仍使用相同的节点代理直接监听器和 bootstrap 路径。

## 数据包级按族分发

在数据面，原始数据包按 IP 版本首字节分类以选择正确的处理路径。为 v6 心跳生成 ICMPv6 包，与 IPv4 的 ICMP 心跳相对应。
