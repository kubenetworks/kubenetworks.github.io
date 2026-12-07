---
sidebar_position: 7
---

# KubeVPN unsync

移除选定的同步会话

此命令移除由 `kubevpn sync` 创建的选定独立同步会话。源工作负载标识（例如 `deployment/authors`）或其克隆标识
（例如 `deployment/authors-sync-108ce`）会选择同一个会话。仅移除选定的会话，未选定的会话保持活跃。

# 示例

## 移除选定的同步会话

```shell
kubevpn unsync deployment/authors-sync-108ce
```

# 选项

```text
--debug=false:
是否启用调试模式，true 或 false
```
