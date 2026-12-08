---
sidebar_position: 9
---

# 同步模式

在同一集群中创建工作负载的克隆，使用 Syncthing 将本地目录同步到克隆，并通过节点代理附加将匹配流量路由到克隆。

```shell
kubevpn sync deployment/authors -c authors --headers foo=bar --sync ~/code:/app/code
```

源工作负载不会被修补或重启。只有克隆会被修改，并获得 Syncthing 辅助容器和共享卷。匹配流量从原工作负载经节点代理路由到最新就绪的克隆 PodIP，不匹配的流量返回源工作负载。

每个源工作负载都有独立的同步会话。`kubevpn unsync` 接受其源或克隆标识，并且只移除该会话。移除路由先于删除克隆。如果路由移除失败，会保留克隆以便重试；使用相同标识重复执行 `kubevpn unsync` 可重试失败的清理。

使用 `kubevpn status` 查看状态。

```shell
➜  ~ kubevpn status
CURRENT   CONNECTION ID   CLUSTER                 KUBECONFIG                         NAMESPACE    STATUS      NETIF
*         03dc50feb8c3    ccdpol3fqtofinnpvv720   /Users/naison/.kube/config         default      connected   utun5

          CONNECTION ID   NAMESPACE   NAME                       HEADERS   PORTS               CURRENT PC
          03dc50feb8c3    default     deployments.apps/authors   foo=bar   80->80,9080->9080   false

          CONNECTION ID   NAMESPACE   NAME                 HEADERS   TO NAME                          SYNCTHING GUI
          03dc50feb8c3    default     deployment/authors   foo=bar   deployments/authors-sync-108ce   http://127.0.0.1:51766
➜  ~
```

然后在本地浏览器中打开 `SyncthingGUI` 地址 `http://127.0.0.1:51766`。

![syncthing](img/syncthing.png)

- 同步完成后，本地代码会同步到 Kubernetes 中的 `deployment/authors-sync-108ce` 克隆。
- 您可以手动在这个克隆 Pod 中启动应用程序。
- 带有 header `foo=bar` 的流量会到达 `deployment/authors-sync-108ce`，其他流量返回原始的 `deployment/authors`。
