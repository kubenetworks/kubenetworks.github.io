---
sidebar_position: 6
---

# Reverse proxy with mesh

Support HTTP, gRPC, Thrift and WebSocket etc. with specific header `"foo: bar"` will route to your local machine.

Attachment uses the node-boundary DaemonSet, node-agent direct listeners, and host DNAT, leaving the original workload unchanged. Without `--headers`, all declared container ports are intercepted. With `--headers`, only matching traffic goes local and unmatched traffic returns to the original pod. See [Node-boundary traffic agent](../architecture/12_node_agent.md).

```shell
kubevpn proxy deployment/productpage --headers foo=bar
```

first access without header "foo: bar", it will access existing pod on kubernetes cluster.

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

Now let's access local service with HTTP header `"foo: bar"`

```shell
➜  ~ curl productpage:9080 -H "foo: bar"
>>Received request: GET / from xxx.xxx.xxx.xxx:51296
Hello world!  
```