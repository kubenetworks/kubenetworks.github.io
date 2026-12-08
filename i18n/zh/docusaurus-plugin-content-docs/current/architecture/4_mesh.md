---
sidebar_position: 4
---

# 使用服务网格进行代理

如下图所示，`用户 A` 和 `用户 B` 分别使用 `kubevpn proxy` 命令代理同一个服务 `authors`：

- 用户 A：`kubevpn proxy deployment/authors --headers user=A`
- 用户 B：`kubevpn proxy deployment/authors --headers user=B`

当集群中的 `authors` 服务收到流量时：

- `HTTP header` 中带有 `user: A` 的流量会转到`用户 A` 的本地电脑。
- `HTTP header` 中带有 `user: B` 的流量会转到`用户 B` 的本地电脑。
- header 不匹配的流量返回集群中原始的 `authors` 工作负载。

Envoy 是数据面，流量管理器为其提供 xDS 控制面。两个用户在每个相关节点上共享同一个
[节点边界流量代理](12_node_agent.md)；源工作负载不会被修改或滚动更新。

## 多用户 OwnerID 与 header 规则

每条期望规则都携带调用方的 OwnerID、header 匹配器、TUN 端点和端口映射：

- 不同 OwnerID、不同 header 的规则在同一共享工作负载和节点代理上共存。
- 使用同一 OwnerID 重新代理会更新该所有者的规则，而不是重复添加。
- 另一个 OwnerID 使用完全相同的 header 附加时，会接管该 header 匹配。
- 带 header 的精确匹配排在空 header 全匹配之前，避免一个用户的全量代理遮蔽另一个用户的 header 规则。
- leave 只删除调用方的规则与派生路由状态，其他用户保持附加。

客户端 TUN IP 变化通过 xDS 更新生效（TCP + UDP），无需重启源工作负载。不带 `--headers` 的代理使用同一路径，
以空 header 全匹配规则覆盖每个已声明端口。

## 节点代理拦截（需要特权）

流量管理器发布期望附加状态和按节点派生的配置。节点代理随后在 `KUBE-SERVICES` 之前收敛带标记的主机网络命名空间
`PREROUTING` DNAT 规则，把每个原始 Pod IP/容器端口（或显式 Service ClusterIP/ServicePort）发送到直接 Envoy 监听器。

Envoy 将匹配 header 的流量（或空 header 全匹配流量）路由到对应用户的 TUN IP。不匹配的流量转到显式原始端点，
保持正常工作负载或 Service 行为。

这种拦截要求节点代理 DaemonSet 具有特权、主机 PID 和主机网络命名空间访问能力；它不会创建每工作负载代理，
也不会修改工作负载控制器。

```shell
kubevpn proxy deployment/authors --headers user=A
```

![mesh.svg](img/mesh.svg)
