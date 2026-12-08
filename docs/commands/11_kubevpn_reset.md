---
sidebar_position: 11
---

# KubeVPN reset

Remove all users' proxy rules for the selected workloads, regardless of OwnerID.

`kubevpn reset` deletes the matching `Virtual` entries from the traffic manager's ConfigMap. It does not modify workload PodTemplates/PodSpecs, Services, or containers. Legacy sidecar-injected workload state is rejected rather than restored or migrated.

:::warning
Removing a selected `Virtual` removes its entire shared rule set, including rules owned by other users. Use `kubevpn leave` instead when you only want to remove your own attachment.
:::

# Examples

## Reset the deployment authors in default namespace

```bash
kubevpn reset deployment/authors
```

## Reset the deployment authors in another namespace test

```shell
kubevpn reset deployment/authors -n test
```

## Reset the deployment authors in cluster api-server behind of bastion host or ssh jump host

```shell
kubevpn reset deployment/authors --ssh-addr 192.168.1.100:22 --ssh-username root --ssh-keyfile ~/.ssh/ssh.pem
```

## It also support ProxyJump, like

```text
┌──────┐     ┌──────┐     ┌──────┐     ┌──────┐                 ┌────────────┐
│  pc  ├────►│ ssh1 ├────►│ ssh2 ├────►│ ssh3 ├─────►... ─────► │ api-server │
└──────┘     └──────┘     └──────┘     └──────┘                 └────────────┘
```

```shell
kubevpn reset deployment/authors --ssh-alias <alias>
```

## Support ssh auth GSSAPI

```shell
kubevpn reset deployment/authors --ssh-addr <HOST:PORT> --ssh-username <USERNAME> --gssapi-keytab /path/to/keytab
kubevpn reset deployment/authors --ssh-addr <HOST:PORT> --ssh-username <USERNAME> --gssapi-cache /path/to/cache
kubevpn reset deployment/authors --ssh-addr <HOST:PORT> --ssh-username <USERNAME> --gssapi-password <PASSWORD>
```

# Options

```text
--debug=false:
enable debug mode or not, true or false

--gssapi-cache='':
GSSAPI cache file path, use command `kinit -c /path/to/cache USERNAME@RELAM` to generate

--gssapi-keytab='':
GSSAPI keytab file path

--gssapi-password='':
GSSAPI password

--remote-kubeconfig='':
Abstract path of kubeconfig on ssh remote server

--ssh-addr='':
Optional ssh jump server address to dial as <hostname>:<port>, eg: 127.0.0.1:22

--ssh-alias='':
Optional config alias with ~/.ssh/config for SSH authentication

--ssh-jump='':
Optional bastion jump config string, eg: '--ssh-addr jumpe.naison.org --ssh-username naison --gssapi-password
xxx'

--ssh-keyfile='':
Optional file with private key for SSH authentication

--ssh-password='':
Optional password for ssh jump server

--ssh-username='':
Optional username for ssh jump server
```