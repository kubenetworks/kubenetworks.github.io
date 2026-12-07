---
sidebar_position: 6
---

# KubeVPN sync

将本地目录同步到当前命名空间中的克隆工作负载，并保留源工作负载的卷、环境变量和网络配置。

源工作负载不会被修补或重启，也不会被添加 VPN 或 Envoy 容器。只有克隆会被修改，并获得 Syncthing 辅助容器和共享卷。声明式“源工作负载到克隆”路由使用节点代理附加：匹配流量从原工作负载经节点代理路由到最新就绪的克隆 PodIP，不匹配的流量返回源工作负载。

每个源工作负载都有独立的同步会话。`kubevpn unsync` 接受其源或克隆标识，并且只移除该会话。移除路由先于删除克隆；如果路由移除失败，会保留克隆以便重试。重复执行 `kubevpn unsync` 可重试失败的清理。

# 示例

## 同步 deployment 并将本地目录同步到远程

```shell
kubevpn sync deployment/productpage --sync ~/code:/code/app
```

## 使用服务网格同步，带有 HTTP header foo=bar 的流量命中同步工作负载，否则命中原始工作负载

```shell
kubevpn sync deployment/productpage --sync ~/code:/code/app --headers foo=bar
```

## 同步位于堡垒机或 SSH 跳板机后面的工作负载

```shell
kubevpn sync deployment/productpage --sync ~/code:/code/app --ssh-addr 192.168.1.100:22 --ssh-username root --ssh-keyfile ~/.ssh/ssh.pem --headers foo=bar
```

## 支持 ProxyJump

```text
┌──────┐     ┌──────┐     ┌──────┐     ┌──────┐                 ┌────────────┐
│  pc  ├────►│ ssh1 ├────►│ ssh2 ├────►│ ssh3 ├─────►... ─────► │ api-server │
└──────┘     └──────┘     └──────┘     └──────┘                 └────────────┘
```

```shell
kubevpn sync deployment/productpage --sync ~/code:/code/app --ssh-alias <alias> --headers foo=bar
```

## 支持 SSH 认证 GSSAPI

```shell
kubevpn sync deployment/productpage --sync ~/code:/code/app --ssh-addr <HOST:PORT> --ssh-username <USERNAME> --gssapi-keytab /path/to/keytab
kubevpn sync deployment/productpage --sync ~/code:/code/app --ssh-addr <HOST:PORT> --ssh-username <USERNAME> --gssapi-cache /path/to/cache
kubevpn sync deployment/productpage --sync ~/code:/code/app --ssh-addr <HOST:PORT> --ssh-username <USERNAME> --gssapi-password <PASSWORD>
```

# 选项

```text
-c, --container='':
容器名称

--debug=false:
是否启用调试模式

--extra-cidr=[]:
额外的网段 CIDR

--extra-domain=[]:
额外的域名字符串

--extra-node-ip=false:
将集群节点 IP 添加到路由表

-H, --headers=[]:
带有特定 Header 的流量将被路由到同步工作负载

--image='ghcr.io/kubenetworks/kubevpn:latest':
使用此镜像启动容器

--image-pull-secret-name='':
拉取私有仓库镜像时使用的 Secret 名称

--remote-kubeconfig='':
远程 SSH 服务器上 kubeconfig 的绝对路径

--ssh-addr='':
SSH 跳板服务器地址

--ssh-alias='':
SSH 配置别名

--ssh-jump='':
堡垒机配置字符串

--ssh-keyfile='':
SSH 私钥文件

--ssh-password='':
SSH 密码

--ssh-username='':
SSH 用户名

--sync='':
同步本地目录到远程 pod 目录，格式：LOCAL_DIR:REMOTE_DIR

--target-image='':
同步容器使用此镜像启动，如果未指定，使用原始镜像

--transfer-image=false:
将镜像转存到远程仓库
```
