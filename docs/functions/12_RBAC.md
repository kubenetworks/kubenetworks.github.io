---
sidebar_position: 12
---

# RBAC permission

KubeVPN involves **two distinct identities**, each needing a different set of RBAC
permissions:

| Identity | Who | What it does | How RBAC is provided |
|---|---|---|---|
| **Server** — `kubevpn-traffic-manager` ServiceAccount | The in-cluster traffic-manager pod | Runs VPN, xDS/DHCP, and DNS in a **single process**; resolves workload and Service targets, publishes node-agent attachments and sync routes, discovers routes/services, detects CIDR/DNS information, and allocates DHCP IPs | Created automatically by `helm install` (recommended) **or** by `kubevpn connect` on first connect |
| **Client** — developer kubeconfig | The user running the `kubevpn` CLI | Bootstraps/upgrades the traffic manager and node-agent DaemonSet, port-forwards to the manager, creates/deletes sync clones when requested, and sends proxy/leave intent over gRPC | Bound to the kubeconfig the user runs `kubevpn` with |

The manager does **not** patch proxy target PodSpecs. It resolves the requested targets and
publishes attachment state for the node agents. The client-side installer manages the
node-agent DaemonSet; sync creates and deletes clone workloads with the client kubeconfig,
while the manager resolves those clones and publishes their routes.

---

## 1. Server side — traffic manager ServiceAccount

The traffic-manager pod runs as the `kubevpn-traffic-manager` ServiceAccount. It needs three
grants:

1. **Manager Role** (namespaced) — manage its own ConfigMap and Secret by `resourceNames`,
   list pods, and create/list Services for server-side CIDR detection.
2. **Route Role** (`kubevpn-traffic-manager-route`, namespaced) — `list`/`watch` pods and
   Services for server-side route/service discovery.
3. **Proxy Role/ClusterRole** (`kubevpn-traffic-manager-proxy`) — resolve arbitrary workload
   types (including CRDs such as Argo Rollouts), discover pod/Service and sync-clone targets,
   and publish attachments. The existing wildcard rules and verb set are retained; they do
   not imply that proxying patches target workloads.

You normally **do not write these by hand** — they are created for you. The YAML below shows
the canonical grants (the fixed `kubevpn-traffic-manager*` names that `kubevpn connect`
auto-creates); Helm provisions the equivalent grants but names each object after the release
(e.g. `helm install kubevpn …` → `kubevpn`, `kubevpn-proxy`).

### Recommended: install with Helm (cluster-scoped, central)

A central manager in the `kubevpn` namespace serves clients across **all** namespaces. When
`rbac.proxyClusterRole=true` (the default), the chart creates the proxy
ClusterRole/ClusterRoleBinding in addition to the ServiceAccount and namespaced manager
Role/RoleBinding:

```yaml
# Manager Role — own ConfigMap/Secret plus server-side CIDR detection.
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
# Proxy ClusterRole — resolve workload, Service, and sync-clone targets in all namespaces
# for node-agent attachment publication. Wildcard API groups/resources preserve support for
# arbitrary target controller types, including CRDs. These are the baseline rules: proxying
# publishes attachment state and does not patch target PodSpecs.
# Enabled by values.rbac.proxyClusterRole=true (default).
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
# single-namespace manager (no cluster-scoped server-side proxy grant):
# helm install ... --set rbac.proxyClusterRole=false
```

> The route-discovery grant is subsumed by the wildcard proxy ClusterRole in the central
> install. When `rbac.proxyClusterRole=false`, the manager only serves its own namespace and
> the namespaced route/proxy Roles are created lazily by `kubevpn connect`.

### Minimal: single-namespace (no cluster-scoped server RBAC)

If the manager should only serve **one** namespace, grant the three roles namespaced. This is
exactly what `kubevpn connect` creates automatically (best-effort) when it targets a
per-namespace manager — provision them ahead of time only in clusters where the client
kubeconfig is not allowed to create RBAC:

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
  name: kubevpn-traffic-manager-route   # server-side route and Service discovery
  namespace: YOUR_NAMESPACE
rules:
  - apiGroups: [ "" ]
    resources: [ "pods", "services" ]
    verbs: [ "list", "watch" ]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: kubevpn-traffic-manager-proxy   # target resolution and node-agent attachments
  namespace: YOUR_NAMESPACE
rules:
  # Resolve built-in and CRD workload kinds and discover sync-clone targets.
  # Keep the baseline wildcard rules; attachment publication does not patch proxy targets.
  - apiGroups: [ "*" ]
    resources: [ "*" ]
    verbs: [ "get", "list", "watch", "create", "delete", "patch", "update" ]
---
# One RoleBinding per Role, all binding the same ServiceAccount. Example for the manager Role:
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
# ... repeat for -route and -proxy
```

---

## 2. Client side — developer kubeconfig

This is the RBAC bound to the kubeconfig a developer runs `kubevpn` with.

### Recommended: full features across all namespaces

Covers every command — `connect`, `proxy`, `leave`, `reset`, `sync`, `run` — including
bootstrapping the traffic manager and node-agent DaemonSet when they are not pre-installed.
Bind this ClusterRole to the developer (or their group) cluster-wide:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kubevpn-user
rules:
  # traffic-manager and node-agent bootstrap / upgrade / cleanup
  - apiGroups: [ "" ]
    resources: [ "namespaces" ]
    verbs: [ "get", "list", "update" ]        # label the manager ns; list for DNS search domains
  - apiGroups: [ "" ]
    resources: [ "serviceaccounts", "services", "configmaps", "secrets" ]
    verbs: [ "get", "list", "watch", "create", "update", "patch", "delete" ]
  - apiGroups: [ "rbac.authorization.k8s.io" ]
    resources: [ "roles", "rolebindings" ]
    verbs: [ "get", "create", "delete" ]
  - apiGroups: [ "rbac.authorization.k8s.io" ]      # only for a central (kubevpn-namespace) install
    resources: [ "clusterroles", "clusterrolebindings" ]
    verbs: [ "get", "create", "delete" ]
  - apiGroups: [ "batch" ]
    resources: [ "jobs" ]
    verbs: [ "get", "create", "delete" ]
  # proxy/reset: resolve targets; sync: create/delete clones; installer: manage Deployments/DaemonSets
  - apiGroups: [ "apps" ]
    resources: [ "deployments", "statefulsets", "daemonsets", "replicasets" ]
    verbs: [ "get", "list", "create", "update", "patch", "delete" ]
  - apiGroups: [ "" ]
    resources: [ "replicationcontrollers" ]
    verbs: [ "get", "list", "create", "update", "patch", "delete" ]
  # connect/proxy/run/local proxy: discover manager, target, and backend pods
  - apiGroups: [ "" ]
    resources: [ "pods" ]
    verbs: [ "get", "list" ]
  - apiGroups: [ "" ]
    resources: [ "pods/portforward" ]
    verbs: [ "create" ]                       # manager tunnel and local-proxy pod dialing
  - apiGroups: [ "" ]
    resources: [ "pods/exec" ]
    verbs: [ "create" ]                       # DNS cache fallback; run also reads container environment
  - apiGroups: [ "" ]
    resources: [ "endpoints" ]
    verbs: [ "get", "list" ]
```

### Minimal: `connect` + `proxy` in a single namespace

Use this when the traffic manager and node-agent DaemonSet are **already installed by an
administrator** (e.g. via Helm), so the client never has to create them or any RBAC.
Attachment publication, route/service discovery, and CIDR/DNS cache warm-up run server-side,
so the client only needs to port-forward, read a few resources, and resolve the proxy target:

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
    verbs: [ "create" ]                 # tunnel to the traffic-manager pod
  - apiGroups: [ "" ]
    resources: [ "pods/exec" ]
    verbs: [ "create" ]                 # DNS only: cat /etc/resolv.conf if the ConfigMap cache is unavailable
  - apiGroups: [ "" ]
    resources: [ "services", "configmaps" ]
    verbs: [ "get", "list" ]            # manager Service ClusterIP + cached CIDR/DNS
  - apiGroups: [ "apps" ]
    resources: [ "deployments", "statefulsets", "daemonsets", "replicasets" ]
    verbs: [ "get", "list" ]            # resolve the proxy target; the manager publishes the attachment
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

> **Notes**
> - The minimal Role assumes the server-side traffic manager and node-agent DaemonSet (§1)
>   are pre-provisioned. If the client must bootstrap them itself, it additionally needs
>   `create`/`delete` on serviceaccounts, roles, rolebindings, services, configmaps, secrets,
>   deployments, and daemonsets (see the recommended ClusterRole).
> - `pods/exec` in this minimal Role is solely for `pkg/util/dns.go`: it runs
>   `cat /etc/resolv.conf` in the manager pod only when the manager-published ConfigMap DNS
>   cache is absent or unparseable. CIDR detection and its fallback do not use exec.
> - If the manager has not warmed the CIDR cache, the client fallback can require `patch` on
>   the manager ConfigMap and `create` on Services for a server-side dry-run CIDR probe.
>   With a warm cache, `get`/`list` suffices in steady state.
> - Namespaces are cluster-scoped, so a namespaced Role cannot grant `namespaces list`.
>   Without that optional ClusterRole grant, DNS search domains fall back to the connected
>   namespace. Grant cluster-wide `namespaces list` separately to enable cross-namespace
>   short-name expansion.
> - `reset` updates the manager ConfigMap rather than patching the target workload. `sync`
>   creates/deletes clone controllers with the client kubeconfig; the manager then resolves
>   the clones and publishes routes. For CRD-based sync sources, add the equivalent
>   `get`/`list`/`create`/`delete` grant for that custom resource.
