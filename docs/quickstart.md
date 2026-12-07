---
sidebar_position: 0
---

# QuickStart

KubeVPN offers a Cloud Native Dev Environment, connect to kubernetes cluster network, you can access remote kubernetes
cluster network, remote kubernetes cluster service can also access your local service. and more, you can run your kubernetes pod
on local Docker container with same environment, volume, and network. You can develop your application on local PC
totally.

## Prerequisites

- Kubernetes cluster (v1.24+)
- Kubeconfig with appropriate permissions
- Docker (for `kubevpn run` mode, optional)
- Administrator/root privileges (for TUN device creation)
- The manager namespace must permit the privileged node-agent DaemonSet for proxy/run/sync attachment

Before starting, please review the [Security](./operations/security.md) documentation.

## Install Client

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs>
  <TabItem value="macOS" label="macOS" default>

### Use [brew](https://brew.sh/)

```shell
brew install kubevpn
```

### Use [krew](https://krew.sigs.k8s.io/)

```shell
kubectl krew index add kubevpn https://github.com/kubenetworks/kubevpn.git
kubectl krew install kubevpn/kubevpn
kubectl kubevpn
```

### Install from script

```shell
curl -fsSL https://kubevpn.dev/install.sh | sh
```

### Download from GitHub release

[https://github.com/kubenetworks/kubevpn/releases/latest](https://github.com/kubenetworks/kubevpn/releases/latest)

  </TabItem>
  <TabItem value="Linux" label="Linux">

### Use [brew](https://brew.sh/)

```shell
brew install kubevpn
```

### Use [krew](https://krew.sigs.k8s.io/)

```shell
kubectl krew index add kubevpn https://github.com/kubenetworks/kubevpn.git
kubectl krew install kubevpn/kubevpn
kubectl kubevpn
```

### Install from [snap](https://snapcraft.io/kubevpn)

```shell
sudo snap install kubevpn
```

### Install from script

```shell
curl -fsSL https://kubevpn.dev/install.sh | sh
```

### Download from GitHub release

[https://github.com/kubenetworks/kubevpn/releases/latest](https://github.com/kubenetworks/kubevpn/releases/latest)

  </TabItem>

  <TabItem value="Windows" label="Windows">

### Install from [scoop](https://scoop.sh/)

```shell
scoop bucket add extras
scoop install kubevpn
```

### Use [krew](https://krew.sigs.k8s.io/)

```shell
kubectl krew index add kubevpn https://github.com/kubenetworks/kubevpn.git
kubectl krew install kubevpn/kubevpn
kubectl kubevpn
```

### Download from GitHub release

[https://github.com/kubenetworks/kubevpn/releases/latest](https://github.com/kubenetworks/kubevpn/releases/latest)

  </TabItem>

</Tabs>

## Install Server in Kubernetes Cluster (Optional)

You can install kubevpn server previously (it will automatically install by kubevpn client with
command `kubevpn connect` if detect kubevpn server not exist):

```shell
helm repo add kubevpn https://raw.githubusercontent.com/kubenetworks/kubevpn/master/charts
helm repo update
```

```shell
helm search repo kubevpn
```

```shell
helm install kubevpn kubevpn/kubevpn --namespace kubevpn --create-namespace
```

If using private docker registry, use the following command to install:

```shell
helm install kubevpn kubevpn/kubevpn \
  --set image.repository=[YOUR_PRIVATE_REGISTRY]/kubevpn/kubevpn \
  --set 'imagePullSecrets[0].name=registry' \
  --namespace kubevpn \
  --create-namespace
```

## Create Demo Namespace

Let's create a dedicated namespace for our demo:

```shell
kubectl create namespace kubevpn-demo
```

## Deploy Bookinfo as Demo Application

Deploy the sample bookinfo application to the demo namespace:

```shell
kubectl apply -f https://raw.githubusercontent.com/kubenetworks/kubevpn/master/samples/bookinfo.yaml -n kubevpn-demo
```

Wait for all pods to become ready:

```shell
kubectl wait --for=condition=ready --timeout=5m pod --all -n kubevpn-demo
```

## Connect to the Cluster

Now let's connect to the cluster using KubeVPN:

```shell
kubevpn connect --namespace kubevpn-demo
```

## Check Connection Status

Verify your connection:

```shell
kubevpn status
```

## Access Cluster Service

Now you can access the productpage service directly from your local machine:

```shell
curl http://productpage:9080
```

Or open it in your browser:
```
http://productpage:9080
```

## Intercept Traffic with a Header

Proxy the demo workload and route only requests carrying `user: dev` to your local process:

```shell
kubevpn proxy deployment/productpage -n kubevpn-demo --headers user=dev
```

KubeVPN uses the node-boundary agent and does not modify or restart the `productpage` Deployment. Start your local process on the workload's declared port, then send a matching request:

```shell
curl -H 'user: dev' http://productpage:9080
```

See [Node-boundary traffic agent](./architecture/12_node_agent.md) for the architecture and privilege requirements.

## Cleanup

When you're done, clean up:

(Optional) If you used `kubevpn proxy`, leave proxy resources first:
```shell
kubevpn leave deployment/productpage -n kubevpn-demo
```

Disconnect from the cluster:
```shell
kubevpn disconnect --all
```

Before deleting the demo resources, optionally remove the KubeVPN manager installation. If `kubevpn connect` auto-installed a manager in the demo namespace, run:
```shell
kubevpn uninstall -n kubevpn-demo
```

If you installed the optional central manager and node-agent with Helm in the `kubevpn` namespace, remove that installation and its Helm release metadata instead:
```shell
helm uninstall kubevpn --namespace kubevpn
```

:::warning
Uninstalling either manager affects all users sharing that manager namespace in a shared cluster. Only uninstall the installation you intend to remove, and only when you are certain no one else is using KubeVPN in that namespace.
:::

Delete the bookinfo application:
```shell
kubectl delete -f https://raw.githubusercontent.com/kubenetworks/kubevpn/master/samples/bookinfo.yaml -n kubevpn-demo
```

Delete the demo namespace:
```shell
kubectl delete namespace kubevpn-demo
```
