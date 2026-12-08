---
sidebar_position: 12
---

# RBAC 权限

KubeVPN 涉及**两个不同的身份**，各自需要不同的 RBAC 权限：

| 身份 | 是谁 | 做什么 | RBAC 来源 |
|---|---|---|---|
| **服务端** — `kubevpn-traffic-manager` ServiceAccount | 集群内的 traffic-manager Pod | 在**单个进程**中运行 VPN、xDS/DHCP 和 DNS；解析工作负载与 Service 目标、发布 node-agent attachment 和 sync 路由、发现路由/服务、探测 CIDR/DNS 信息并分配 DHCP IP | 由 `helm install`（推荐）**或** `kubevpn connect` 首次连接时自动创建 |
| **客户端** — 开发者 kubeconfig | 运行 `kubevpn` 命令行的用户 | 引导/升级 traffic manager 和 node-agent DaemonSet、对 manager 做端口转发、按需创建/删除 sync clone，并通过 gRPC 下发 proxy/leave 意图 | 绑定到用户运行 `kubevpn` 所用的 kubeconfig |

manager **不会** patch proxy 目标的 PodSpec。它解析请求的目标，并为 node agent 发布
attachment 状态。客户端安装器负责管理 node-agent DaemonSet；sync 使用客户端
kubeconfig 创建和删除 clone 工作负载，manager 则解析这些 clone 并发布其路由。

---

## 1. 服务端 —— traffic manager ServiceAccount

traffic-manager Pod 以 `kubevpn-traffic-manager` 这个 ServiceAccount 运行，需要三组授权：

1. **manager Role**（命名空间级）——通过 `resourceNames` 管理自己的 ConfigMap 和 Secret，
   并为服务端 CIDR 探测执行 pod `list` 以及 Service `create`/`list`。
2. **route Role**（`kubevpn-traffic-manager-route`，命名空间级）——对 pods 与 Services 做
   `list`/`watch`，用于服务端路由/服务发现。
3. **proxy Role/ClusterRole**（`kubevpn-traffic-manager-proxy`）——解析任意工作负载类型
   （含 Argo Rollouts 等 CRD）、发现 pod/Service 与 sync clone 目标，并发布 attachment。
   保留现有的通配规则与动词集合；它们并不表示 proxy 会 patch 目标工作负载。

一般**无需手写**，它们会被自动创建。下面的 YAML 展示的是规范化的授权（即 `kubevpn connect`
自动创建时使用的固定名 `kubevpn-traffic-manager*`）；Helm 会创建等价的授权，但每个对象以
release 名命名（例如 `helm install kubevpn …` → `kubevpn`、`kubevpn-proxy`）。

### 推荐：使用 Helm 安装（集群级、集中式）

位于 `kubevpn` 命名空间的集中式 manager 会为**所有**命名空间的客户端服务。当
`rbac.proxyClusterRole=true`（默认值）时，Chart 除 ServiceAccount 和命名空间级的 manager
Role/RoleBinding 外，还会创建 proxy ClusterRole/ClusterRoleBinding：

```yaml
# manager Role —— 自己的 ConfigMap/Secret，以及服务端 CIDR 探测。
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: kubevpn-traffic-manager
  namespace: kubevpn
rules:
  - apiGroups: [ "" ]
    resources: [ "configmaps", "secrets" ]
    resourceNames: [ "kubevpn-traffic-manager" ]
    verbs: [ "get", "list", "watch", "create", "update", "patch", "delete" ]
  - apiGroups: [ "" ]
    resources: [ "pods" ]
    verbs: [ "list" ]
  - apiGroups: [ "" ]
    resources: [ "services" ]
    verbs: [ "create", "list" ]
---
# proxy ClusterRole —— 在所有命名空间解析工作负载、Service 和 sync clone 目标，
# 以发布 node-agent attachment。通配 API 组和资源保留对任意目标控制器类型（含 CRD）的支持。
# 以下是基线规则：proxy 发布 attachment 状态，不会 patch 目标 PodSpec。
# 由 values.rbac.proxyClusterRole=true（默认）开启。
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kubevpn-traffic-manager-proxy
rules:
  - apiGroups: [ "*" ]
    resources: [ "*" ]
    verbs: [ "get", "list", "watch", "create", "delete", "patch", "update" ]
```

```bash
helm install kubevpn kubevpn/kubevpn -n kubevpn --create-namespace
# 单命名空间 manager（不创建集群级服务端 proxy 授权）：
# helm install ... --set rbac.proxyClusterRole=false
```

> 在集中式安装下，路由发现所需的授权已被通配的 proxy ClusterRole 覆盖。当
> `rbac.proxyClusterRole=false` 时，manager 只服务自身命名空间，命名空间级的 route/proxy
> Role 由 `kubevpn connect` 按需惰性创建。

### 最小：单命名空间（不使用集群级服务端 RBAC）

如果 manager 只需服务**一个**命名空间，则以命名空间级授予这三组角色。这正是 `kubevpn connect`
在面向单命名空间 manager 时自动（best-effort）创建的内容——仅当集群里客户端 kubeconfig
不被允许创建 RBAC 时，才需要提前手工预置：

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: kubevpn-traffic-manager
  namespace: YOUR_NAMESPACE
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: kubevpn-traffic-manager
  namespace: YOUR_NAMESPACE
rules:
  - apiGroups: [ "" ]
    resources: [ "configmaps", "secrets" ]
    resourceNames: [ "kubevpn-traffic-manager" ]
    verbs: [ "get", "list", "watch", "create", "update", "patch", "delete" ]
  - apiGroups: [ "" ]
    resources: [ "pods" ]
    verbs: [ "list" ]
  - apiGroups: [ "" ]
    resources: [ "services" ]
    verbs: [ "create", "list" ]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: kubevpn-traffic-manager-route   # 服务端路由与 Service 发现
  namespace: YOUR_NAMESPACE
rules:
  - apiGroups: [ "" ]
    resources: [ "pods", "services" ]
    verbs: [ "list", "watch" ]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: kubevpn-traffic-manager-proxy   # 目标解析与 node-agent attachment
  namespace: YOUR_NAMESPACE
rules:
  # 解析内置及 CRD 工作负载类型，并发现 sync clone 目标。
  # 保留基线通配规则；发布 attachment 不会 patch proxy 目标。
  - apiGroups: [ "*" ]
    resources: [ "*" ]
    verbs: [ "get", "list", "watch", "create", "delete", "patch", "update" ]
---
# 每个 Role 对应一个 RoleBinding，均绑定同一个 ServiceAccount。以 manager Role 为例：
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: kubevpn-traffic-manager
  namespace: YOUR_NAMESPACE
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: kubevpn-traffic-manager
subjects:
  - kind: ServiceAccount
    name: kubevpn-traffic-manager
    namespace: YOUR_NAMESPACE
# ... 对 -route 与 -proxy 重复同样的 RoleBinding
```

---

## 2. 客户端 —— 开发者 kubeconfig

即绑定到开发者运行 `kubevpn` 所用 kubeconfig 上的 RBAC。

### 推荐：全功能、覆盖所有命名空间

覆盖全部命令——`connect`、`proxy`、`leave`、`reset`、`sync`、`run`——包括在 traffic manager
和 node-agent DaemonSet 未预装时由客户端自行引导创建它们。将下面这个 ClusterRole 以集群级
绑定给开发者（或其用户组）：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kubevpn-user
rules:
  # traffic-manager 和 node-agent 引导 / 升级 / 清理
  - apiGroups: [ "" ]
    resources: [ "namespaces" ]
    verbs: [ "get", "list", "update" ]        # 给 manager 命名空间打标签；list 用于 DNS 搜索域
  - apiGroups: [ "" ]
    resources: [ "serviceaccounts", "services", "configmaps", "secrets" ]
    verbs: [ "get", "list", "watch", "create", "update", "patch", "delete" ]
  - apiGroups: [ "rbac.authorization.k8s.io" ]
    resources: [ "roles", "rolebindings" ]
    verbs: [ "get", "create", "delete" ]
  - apiGroups: [ "rbac.authorization.k8s.io" ]      # 仅集中式（kubevpn 命名空间）安装需要
    resources: [ "clusterroles", "clusterrolebindings" ]
    verbs: [ "get", "create", "delete" ]
  - apiGroups: [ "batch" ]
    resources: [ "jobs" ]
    verbs: [ "get", "create", "delete" ]
  # proxy/reset：解析目标；sync：创建/删除 clone；安装器：管理 Deployment/DaemonSet
  - apiGroups: [ "apps" ]
    resources: [ "deployments", "statefulsets", "daemonsets", "replicasets" ]
    verbs: [ "get", "list", "create", "update", "patch", "delete" ]
  - apiGroups: [ "" ]
    resources: [ "replicationcontrollers" ]
    verbs: [ "get", "list", "create", "update", "patch", "delete" ]
  # connect/proxy/run/本地代理：发现 manager、目标和后端 Pod
  - apiGroups: [ "" ]
    resources: [ "pods" ]
    verbs: [ "get", "list" ]
  - apiGroups: [ "" ]
    resources: [ "pods/portforward" ]
    verbs: [ "create" ]                       # manager 隧道和本地代理的 Pod 拨号
  - apiGroups: [ "" ]
    resources: [ "pods/exec" ]
    verbs: [ "create" ]                       # DNS 缓存回退；run 还会读取容器环境变量
  - apiGroups: [ "" ]
    resources: [ "endpoints" ]
    verbs: [ "get", "list" ]
```

### 最小：单命名空间内 `connect` + `proxy`

当 traffic manager 和 node-agent DaemonSet **已由管理员安装**（例如通过 Helm）时使用此配置，
客户端完全不需要创建它们或任何 RBAC。attachment 发布、路由/服务发现以及 CIDR/DNS 缓存预热
都在服务端完成，客户端只需做端口转发、读取少量资源、以及解析 proxy 目标：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: kubevpn-user-minimal
  namespace: YOUR_NAMESPACE
rules:
  - apiGroups: [ "" ]
    resources: [ "pods" ]
    verbs: [ "get", "list" ]
  - apiGroups: [ "" ]
    resources: [ "pods/portforward" ]
    verbs: [ "create" ]                 # 连接到 traffic-manager Pod 的隧道
  - apiGroups: [ "" ]
    resources: [ "pods/exec" ]
    verbs: [ "create" ]                 # 仅 DNS：ConfigMap 缓存不可用时 cat /etc/resolv.conf
  - apiGroups: [ "" ]
    resources: [ "services", "configmaps" ]
    verbs: [ "get", "list" ]            # manager Service ClusterIP + 缓存的 CIDR/DNS
  - apiGroups: [ "apps" ]
    resources: [ "deployments", "statefulsets", "daemonsets", "replicasets" ]
    verbs: [ "get", "list" ]            # 解析 proxy 目标；由 manager 发布 attachment
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: kubevpn-user-minimal
  namespace: YOUR_NAMESPACE
subjects:
  - kind: ServiceAccount
    name: YOUR_SERVICE_ACCOUNT
    namespace: YOUR_NAMESPACE
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: kubevpn-user-minimal
```

> **说明**
> - 最小 Role 假定服务端 traffic manager 和 node-agent DaemonSet（见 §1）已预先安装。若需由
>   客户端自行引导创建它们，还需对 serviceaccounts、roles、rolebindings、services、configmaps、
>   secrets、deployments 和 daemonsets 具备 `create`/`delete` 权限（见推荐 ClusterRole）。
> - 此最小 Role 中的 `pods/exec` 仅用于 `pkg/util/dns.go`：只有当 manager 发布到 ConfigMap 的
>   DNS 缓存缺失或无法解析时，才会在 manager Pod 中执行 `cat /etc/resolv.conf`。CIDR 探测及其
>   回退路径不使用 exec。
> - 如果 manager 尚未预热 CIDR 缓存，客户端回退路径可能需要对 manager ConfigMap 执行 `patch`，
>   并对 Services 执行 `create`，以发起服务端 dry-run CIDR 探测。缓存已预热时，稳态下
>   `get`/`list` 即可。
> - Namespace 是集群级资源，因此命名空间级 Role 无法授予 `namespaces list`。没有这项可选的
>   ClusterRole 授权时，DNS 搜索域回退为仅使用已连接的命名空间。若需跨命名空间短名扩展，请单独
>   授予集群级 `namespaces list`。
> - `reset` 更新 manager ConfigMap，而不是 patch 目标工作负载。`sync` 使用客户端 kubeconfig
>   创建/删除 clone 控制器；随后由 manager 解析 clone 并发布路由。对于基于 CRD 的 sync 源，
>   还需为该自定义资源添加对应的 `get`/`list`/`create`/`delete` 授权。
