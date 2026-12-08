---
sidebar_position: 6
---

# 反向代理支持服务网格

支持 HTTP、gRPC、Thrift 和 WebSocket 等协议，携带指定请求头 `"foo: bar"` 的流量会路由到本地。

附加使用节点边界 DaemonSet、node-agent 直连监听器和主机 DNAT，原工作负载保持不变。不带 `--headers` 时，所有已声明容器端口都会被拦截；带 `--headers` 时，只有匹配的流量进入本地，不匹配的流量返回原 Pod。请参阅[节点边界流量代理](../architecture/12_node_agent.md)。

```shell
kubevpn proxy deployment/productpage --headers foo=bar
```

不带 header 直接访问集群资源，可以看到返回的是集群中的服务内容。

```shell
➜  ~ curl productpage:9080
<!DOCTYPE html>
<html>
  <head>
    <title>Simple Bookstore App</title>
<meta charset="utf-8">
<meta http-equiv="X-UA-Compatible" content="IE=edge">
<meta name="viewport" content="width=device-width, initial-scale=1">
...
```

带上特定 header `"foo: bar"` 访问集群资源，可以看到流量命中了本地服务。

```shell
➜  ~ curl productpage:9080 -H "foo: bar"
Hello world!%
```