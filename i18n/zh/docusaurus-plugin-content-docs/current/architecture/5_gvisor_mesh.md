---
sidebar_position: 5
---

# 使用 gVisor 服务网格进行代理

如下图所示，`用户 A` 和 `用户 B`，分别使用了 `kubevpn proxy`
命令代理了同一个服务 `authors`:

- 用户 A: `kubevpn proxy deployment/authors --headers user=A`
- 用户 B: `kubevpn proxy deployment/authors --headers user=B`

当集群中的 `authors` 服务收到流量时:

- `HTTP header` 中带有 `user: A` 的流量会击中 `用户 A` 的本地电脑
- `HTTP header` 中带有 `user: B` 的流量会击中 `用户 B` 的本地电脑
- `HTTP header` 中不匹配的流量会击中集群中原始的 `authors` 服务

其原理是使用 Envoy 作为数据面、流量管理器作为 xDS 控制面。与工作负载 mesh 一样，客户端发布期望状态，
拦截在共享[节点边界流量代理](12_node_agent.md)上执行。

## gVisor 转发与显式 Service 附加

对于 `service/authors` 这样的显式 Service 目标，管理器发布 Service 身份以及其原始 ClusterIP/ServicePort
（例如 `172.21.5.157:9080`）的直接监听器分配。在每个相关节点上，节点代理安装精确的主机 `PREROUTING` DNAT 规则，
将流量导向该直接 Envoy 监听器。

Envoy 把匹配 header 的流量发送到所选用户的 TUN IP。不匹配的流量显式返回同一个 Service ClusterIP/ServicePort，
因此 kube-proxy/IPVS 仍执行正常的 Service 路由。Service 的 `targetPort`、选择器和端点都不会被改写。

此路径适用于通过 Service ClusterIP 或名称访问的客户端。直接 Pod IP 拦截使用[使用服务网格进行代理](4_mesh.md)中描述的
工作负载附加方式。

```shell
kubevpn proxy service/authors --headers user=A
```

流量管理器的 gVisor 用户态数据包转发路径是非特权的，但这**不会**消除节点代理对特权主机拦截的要求。
无法运行特权节点代理 DaemonSet 的集群没有 Fargate 或工作负载 sidecar 回退路径。

![gvisor-mesh.svg](img/gvisor-mesh.svg)

## 每客户端 gVisor 栈（数据面内部）

gVisor 数据面围绕三个目标设计：**会话连续性**（某条隧道连接断开不能终止正在进行的 gVisor TCP 会话，
如 SSH/SCP）、**客户端隔离**（一个慢客户端不能拖慢其他客户端）以及**存活检测独立**（数据面拥塞不能阻塞
心跳探测，从而避免误判触发重连）。

### 每客户端栈（管理器侧）

每个客户端——以其 TUN IP 标识——在流量管理器上获得一个**独立的 gVisor 栈**，其生命周期是客户端会话，
而非任何单条连接。数据连接断开只会从路由表中移除该连接；客户端的 gVisor TCP 状态（序列号、窗口、拥塞）
得以保留，因此数据连接重连后会话可以直接恢复。一个慢客户端只能拖慢它自己的栈，不影响其他客户端。

```text
客户端 A（1 条数据连接 + 1 条控制连接） ─┐
                                        ├→ 栈-A（生命周期：客户端 A 会话）→ TCPForwarder → 集群
客户端 A 重连 ───────────────────────────┘

客户端 B（1 条数据连接 + 1 条控制连接） ─┐
                                        ├→ 栈-B（生命周期：客户端 B 会话）→ TCPForwarder → 集群
客户端 B 重连 ───────────────────────────┘

客户端之间（A→B）：通过 RouteHub 直接转发（不经过管理器侧 gVisor 栈）
```

在一个新客户端 IP 发出第一个发往集群的数据包时创建栈；当该客户端的数据连接消失后，经过一段宽限期
（3× 心跳周期 ≈ 180 秒）再销毁——足以覆盖短暂的网络抖动或笔记本休眠，又足够短以及时回收已真正断开
客户端的内存。

### 控制 / 数据面分离（客户端）

客户端向服务端开启一条业务/数据连接和一条独立的控制连接。并发业务流共享这一条数据连接，但这并不表示客户端
只能有一个应用流。

| 连接 | 前缀 | 服务端行为 |
|---|---|---|
| 数据连接（×1） | 原始 IP → 注入 gVisor 栈 | 注册路由，承载全部用户流量 |
| 控制连接（×1） | 控制帧（心跳 ICMP） | 不注册路由，独立于数据拥塞处理心跳应答 |

心跳走专用的控制连接，因此即使数据连接被拥塞阻塞，心跳仍能流通，存活看门狗不会误判隧道已死。数据包采用
**阻塞式**通道发送而非静默丢弃，因此背压能传递给 OS TCP，而不是触发 RTO 指数退避的卡顿。所有出站数据包
直接进入这一条数据连接。
