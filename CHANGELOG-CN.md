# 更新日志

## v0.2.2

本版本新增可选的 POSIX `sh` 入口，并扩展了运维文档。Lua 轮询行为保持不变。

### 新增

- `gh-actions-monitor/gh-actions-monitor`：通过 ShellCheck 的 POSIX 包装脚本，优先使用 `luajit`，回退到 `lua`，原样转发参数并保留退出状态。
- `GH_ACTIONS_MONITOR_TIMEOUT`：显式使用 `timeout` 或 `gtimeout` 包裹整个 Lua 进程。
- `GH_ACTIONS_MONITOR_LOG`：显式使用 `tee` 记录合并后的 stdout/stderr，同时保留 Lua 工具的退出状态。
- 必需与可选依赖说明、macOS 超时工具说明、原始 Lua 逃生通道，以及使用 gitignored `.tmp/` 文件和编号 clobber 日志的生产环境日志模式。
- README 和技能文档的简体中文对应版本。

### 范围

- 未设置任何可选环境变量时，包装脚本直接 `exec` Lua 工具，不会产生 `timeout`、`gtimeout` 或 `tee` 开销。
- 规范 Lua 轮询逻辑保持不变；仅将其版本字符串升级为 `0.2.2`。
- 请求但不可用的可选包装脚本工具会以状态 `5` 失败，而不会被静默忽略。

### 必需工具

- `gh`
- `jq`
- LuaJIT，或面向 Lua 5.1 API 的 `lua`

### 可选工具

- `timeout` 或 `gtimeout`，仅与 `GH_ACTIONS_MONITOR_TIMEOUT` 一起使用
- `tee`，仅与 `GH_ACTIONS_MONITOR_LOG` 一起使用
- `actionlint`，用于验证工作流
- `shellcheck`，用于检查包装脚本
