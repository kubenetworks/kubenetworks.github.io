---
sidebar_position: 9
---

# Sync mode

Create a clone of a workload in the same cluster, synchronize a local directory to it with Syncthing, and route matching traffic to the clone through node-agent attachment.

```shell
kubevpn sync deployment/authors -c authors --headers foo=bar --sync ~/code:/app/code
```

The source workload is never patched or restarted. Only the clone is modified and receives the Syncthing helper and shared volume. Matching traffic is routed from the original workload through the node-agent to the newest Ready clone PodIP, while unmatched traffic returns to the source.

Each source workload has an independent sync session. `kubevpn unsync` accepts either its source or clone identity and removes only that session. Route removal precedes clone deletion. If route removal fails, the clone is preserved for retry; repeat `kubevpn unsync` with the same identity to retry failed cleanup.

Use `kubevpn status` to display status.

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

You can use a browser to open the `SyncthingGUI` address `http://127.0.0.1:51766`.

![syncthing](img/syncthing.png)

- After synchronization finishes, local code is synced to the `deployment/authors-sync-108ce` clone in Kubernetes.
- You can start the application in this clone Pod manually.
- Traffic with header `foo=bar` reaches `deployment/authors-sync-108ce`; other traffic returns to the original `deployment/authors`.
