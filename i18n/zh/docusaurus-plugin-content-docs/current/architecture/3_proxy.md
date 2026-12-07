---
sidebar_position: 3
---

# 代理模式

如下图所示，用户运行 `kubevpn proxy deployment/authors` 将工作负载的入站流量拦截到本地电脑。因此，发往 `authors`
工作负载已声明容器端口的流量可以被路由到本地应用程序。

代理资源后，还会自动连接到集群网络。只需在本地启动应用程序并等待入站流量即可。

## 工作原理

1. 连接到集群网络（与 connect 模式相同）。
2. 用户守护进程通过 gRPC（`ProxyInject`）向流量管理器发送期望附加状态。管理器记录工作负载身份、Pod 中声明的端口
   以及 `--portmap` 追加的端口、OwnerID、可选 header 和端口映射，不修改源工作负载，也不触发其滚动更新。
3. 管理器解析目标 Pod 并发布按节点的直接监听器分配。共享[节点边界流量代理](12_node_agent.md)为原始
   Pod IP/容器端口安装带标记的主机网络命名空间 `PREROUTING` DNAT 规则，将流量导向其本地直接 Envoy 监听器。
4. Envoy 应用 xDS 规则：
   - **不带 `--headers`**——每个已附加的声明端口或 `--portmap` 追加端口上的所有请求都经隧道转发到本地；
     其他未声明端口不会被附加，继续流向真实应用；
   - **带 `--headers k=v`**——只有匹配的请求到本地。不匹配的流量返回显式 Pod IP/容器端口（显式 Service 目标则返回
     Service ClusterIP/ServicePort），多个用户可以使用不同 header 代理同一工作负载。
5. 由于路由目标位于派生的 Envoy xDS 配置中，客户端 TUN IP 变化会被自动感知（TCP + UDP），**无需重启源工作负载**。
6. `--portmap` 可以向附加端口集合追加容器端口，并把已附加的容器端口映射到不同的本地监听端口，同时不改变显式
   原始端点的返回路径。

“VPN-only”代理（不带 `--headers`）使用同一节点代理路径和空 header 全匹配规则，没有独立的附加机制。

```text
代理意图 → 流量管理器期望状态 → 节点代理主机 DNAT → 直接 Envoy 监听器
                                                   ├─ 匹配   → 用户 TUN → 本地应用
                                                   └─ 不匹配 → 显式原始端点
```

![proxy.svg](img/proxy.svg)
