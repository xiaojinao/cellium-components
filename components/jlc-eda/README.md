# 嘉立创 EDA（Cellium 组件）

把 [嘉立创 EDA 专业版](https://pro.lceda.cn)（lceda-pro）的自动化能力接进 Cellium Agent。

## 前置条件

| 项目 | 要求 |
|---|---|
| 系统 | Windows（lceda-pro.exe 只有 Windows 版） |
| 编辑器 | 嘉立创 EDA 专业版已安装，且**已打开并登录** |
| CLI 入 PATH | `lceda-pro` 能直接执行；否则自动在常见安装目录查找 |

## 命令一览

| 命令 | 说明 |
|---|---|
| `status` | 查 CLI 与编辑器连接状态 |
| `open` | 打开工程 |
| `sessions` | 列出当前会话 |
| `close` | 关会话 |
| `invoke` | 在编辑器里执行 JS 扩展 API |
| `api` | 查某个类的方法列表 |
| `format` | 查类的方法签名 |
| `project` | 工程操作（info / new） |
| `export` | 导出 bom / netlist / pcb / schematic |
| `versions` | 查可用版本 |
| `install` | 下载安装指定版本 |
| `netlist` | 导出并解析网表 |
| `drc` | 跑设计规则检查 |
| `bom` | 导出并解析 BOM |
| `shot` | 截图（原理图 / PCB） |
| `labels` | 批量调整丝印位号 |
| `reload_doc` | 重载当前文档 |
| `help` | 帮助 |

## 典型流程

```
jlc_eda command=status
jlc_eda command=sessions
jlc_eda command=api class_name=PCB_Document
jlc_eda command=invoke code="return await eda.dmt_Project.getCurrentProjectInfo();"
jlc_eda command=drc
jlc_eda command=bom
```

## 返回值

所有命令统一返回 JSON：`{"success": true, "ok": true, "value": {...}, "error": null, "raw": "..."}`

## 注意事项

- `invoke` 的 `code` 是 async 函数体，用 `return` 返回值，可以 `await`
- 文件写入限制在 `%USERPROFILE%\Documents\LCEDA-Pro` 目录内
- 路径统一用正斜杠 `/`

## 许可证

MIT
