---
sidebar_position: 5
---

# KubeVPN leave

移除当前调用方的代理关联

此命令仅从选定工作负载中移除当前连接 OwnerID 的关联及派生规则，保留其他用户的关联和规则。
leave 不会更改或重启原始工作负载，包括其 PodTemplate 或容器。

# 示例

## 移除当前调用方的代理关联

```shell
kubevpn leave deployment/authors
```

# 选项

```text
--debug=false:
是否启用调试模式，true 或 false
```
