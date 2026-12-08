---
sidebar_position: 6
---

# 运行模式

如下图所示，`用户 A` 和 `用户 B` 分别使用 `kubevpn run` 和 `kubevpn proxy` 命令开发同一个服务 `authors`：

- 用户 A：`kubevpn run deployment/authors --headers user=A`
- 用户 B：`kubevpn proxy deployment/authors --headers user=B`

当集群中的 `authors` 服务收到流量时：

- `HTTP header` 中带有 `user: A` 的流量会转到`用户 A` 的本地 Docker 容器。
- `HTTP header` 中带有 `user: B` 的流量会转到`用户 B` 的本地电脑。
- header 不匹配的流量返回集群中原始的 `authors` 工作负载。

与普通代理流程的不同之处在于，`用户 A` 使用 Docker 在本地模拟 Pod 运行时。Pod 的存储卷、环境变量和网络配置
会在本地 Docker 容器中复现，从而更快地进行代码调试。

Run 与 proxy 使用相同的[节点边界流量代理](12_node_agent.md)附加路径。流量管理器发布期望状态，节点代理安装指向直接
Envoy 监听器的主机 DNAT，匹配的流量经隧道转发到本地 Docker 容器。不匹配的流量返回显式原始 Pod 或 Service 端点。
源工作负载不会被修改或重启。

不带 `--headers` 时，只有工作负载的**已声明容器端口**会被路由到本地容器；未声明端口继续流向集群中的真实应用。
端口映射用于选择对应的本地容器监听端口。

![run.svg](img/run.svg)
