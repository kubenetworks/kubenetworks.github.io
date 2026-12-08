---
sidebar_position: 8
---

# DNS 架构

如下图所示，`kubevpn-traffic-manager` Pod 内置了 DNS 服务器，用于域名解析。

当在本地使用域名访问集群资源时：

- 客户端通过 TUN 数据面向流量管理器发送 DNS 查询。
- 服务器先检查响应缓存，再按需使用配置的搜索域扩展原始名称。
- 扩展后的名称会并发查询各上游 DNS 服务器，第一个包含应答记录的响应（即第一个正向应答）胜出。
- `NXDOMAIN`/`NODATA` 响应不会取消其他扩展查询；只有所有分支均未获得正向应答后，才返回并缓存否定应答。

## DNS 转发服务器

DNS 转发服务器是流量管理器 Pod 中**单个流量管理器进程**的组件，监听 53/UDP 端口。它与 VPN、xDS/DHCP 组件
一同启动并接受监督，而不是作为独立 DNS 容器运行。

### 解析策略

对于每个查询（例如 `my-svc`）：

1. **缓存检查**：容量为 10,000 条的 LRU 缓存以 `(name, qtype, qclass)` 为键，存储**完整 DNS 响应**，而非仅名称映射。
   缓存响应的 TTL 会按缓存时长递减。正向应答按记录最小 TTL 过期（上限 30 分钟）。没有任何上游响应时合成的
   `SERVFAIL` 使用 TTL 0，**不会**被缓存。相反，应答部分为空的上游响应（包括上游返回的 `SERVFAIL`）可以作为
   最终否定响应保留；其缓存时间取 SOA 最小值且上限为 30 秒，没有 SOA 时使用默认值 30 秒。
2. **单飞合并**：并发的相同未命中查询会被合并，只发起一次上游查询。
3. **搜索域扩展**：如果未命中缓存，使用所有搜索域扩展名称：
   - `my-svc.`（裸名）
   - `my-svc.default.svc.cluster.local.`
   - `my-svc.svc.cluster.local.`
   - `my-svc.cluster.local.`
4. **扇出解析**：对每个扩展名称 × 每个上游 DNS 服务器并发查询，第一个包含应答记录的响应胜出，并取消其他在途分支。
5. **响应重写**：将胜出响应中的扩展名称替换回原始查询名称。
6. **缓存更新**：缓存重写后的正向应答。空的上游响应不会取消其他扩展查询。如果所有分支结束均未获得正向应答，
   则保留最后一个空的上游响应，通过否定条目路径返回，并保留其响应码（`NXDOMAIN`、`NODATA` 或 `SERVFAIL`）。
   缓存时间取 SOA 最小值且上限为 30 秒，没有 SOA 时使用默认值 30 秒。只有没有任何上游响应时合成的
   `SERVFAIL` 使用 TTL 0 并绕过缓存。

## 客户端 DNS 设置

平台特定的 DNS 配置：

- **Linux**：通过 systemd-resolved（首选）或 tailscale DNS 配置器实现分域 DNS。**没有 `/etc/resolv.conf` 降级**——
  若主机没有支持分域解析的 DNS 管理器，设置步骤会打印告警并返回，不触碰全局 resolver（KubeVPN 从不写
  `/etc/resolv.conf`）。
- **macOS**：使用 `/etc/resolver/` 下的按域解析器文件，并过滤常见公共顶级域。
- **Windows**：在 TUN 接口上尽力调用 `LUID.SetDNS`，分别配置 IPv4 和 IPv6，并提供 `netsh` 回退。DNS 配置失败
  只会降级，不会中止已建立的连接。

此外，还会为服务添加 `/etc/hosts` 条目（service.name -> ClusterIP），以支持短名称解析。这些条目由**流量管理器
推送驱动**：管理器发现服务并经 `WatchNamespaceRoutes` 流推送给客户端（见[连接模式](2_connect.md)），再写入 DNS
配置——客户端不再运行自己的 service informer。当分域 DNS 设置不可用时，hosts 条目也提供文档所述的回退解析。

![dns.svg](img/dns.svg)
