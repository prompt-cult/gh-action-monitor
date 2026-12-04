# gh-action-monitor

用于监控 GitHub Actions 运行和 PR 检查的小型 GitHub CLI 轮询器，包含 Lua 实现和可选的 POSIX `sh` 入口。

规范的技能/工具内容位于 [`gh-actions-monitor/`](gh-actions-monitor/)。

## 为什么需要它

有时 `gh` 的 watch 流程不能满足运维需求。典型故障模式是长时间盲目等待，然后在任务早已结束后才刷新到过期状态。

`gh-actions-monitor` 以较短间隔轮询最新的 `gh` 状态，并在运行或 PR 检查状态变化时立即返回。

## 依赖

必需：

- `gh`
- `jq`
- LuaJIT，或面向 Lua 5.1 API 的 `lua`（优先使用 LuaJIT）

可选：

- `timeout` 或 `gtimeout`，仅在设置 `GH_ACTIONS_MONITOR_TIMEOUT` 时需要
- `tee`，仅在设置 `GH_ACTIONS_MONITOR_LOG` 时需要
- `actionlint`，用于本地验证工作流
- `shellcheck`，用于检查 POSIX 包装脚本

macOS 上可能没有 `timeout`。Coreutils 提供 `gtimeout`，也可能通过其 `libexec/gnubin` 目录提供 `timeout`。请使用 `command -v timeout` 和 `command -v gtimeout` 检查；安装任何内容前必须先获得批准。

## 布局

[`gh-actions-monitor/`](gh-actions-monitor/) 中包含：

| 文件 | 作用 |
|------|------|
| [`gh-actions-monitor/SKILL.md`](gh-actions-monitor/SKILL.md) | 代理技能说明 |
| [`gh-actions-monitor/gh-actions-monitor`](gh-actions-monitor/gh-actions-monitor) | 可选的 POSIX `sh` 入口 |
| [`gh-actions-monitor/gh-actions-monitor.lua`](gh-actions-monitor/gh-actions-monitor.lua) | 规范的 Lua 轮询工具 |

## 安装

**Codex / Claude 技能安装：**

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/prompt-cult/gh-action-monitor.git ~/.codex/skills/gh-actions-monitor
```

在仓库根目录执行：

```sh
chmod +x gh-actions-monitor/gh-actions-monitor gh-actions-monitor/gh-actions-monitor.lua
export PATH="$PWD/gh-actions-monitor:$PATH"
```

然后直接调用包装脚本：

```sh
gh-actions-monitor --help
```

未设置任何可选环境变量时，包装脚本会查找 LuaJIT 或 Lua，并直接 `exec` Lua 工具。它不会调用 `timeout`、`gtimeout` 或 `tee`。

### 原始 Lua 逃生通道

包装脚本是可选的。要绕过运行时检测和包装脚本控制，请显式调用 Lua 工具：

```sh
luajit gh-actions-monitor/gh-actions-monitor.lua --help
```

文件具有可执行权限时，也可以使用 shebang：

```sh
./gh-actions-monitor/gh-actions-monitor.lua --help
```

## 用法

### 监控单个运行

```sh
gh-actions-monitor run 26059219391 \
  --repo livemorecapital/livemore-pricing-engine \
  --interval 15 \
  --soft-deadline 480 \
  --timeout 1200
```

### 监控 PR 检查

```sh
gh-actions-monitor pr-checks 389 \
  --repo livemorecapital/livemore-pricing-engine \
  --interval 15 \
  --soft-deadline 480 \
  --timeout 1200 \
  --fail-fast
```

### 可选的包装脚本控制

`GH_ACTIONS_MONITOR_TIMEOUT` 为整个 Lua 进程添加外部超时。它独立于工具自身的 `--timeout` 选项，适用于某个 `gh` 调用卡住的情况。所选的 `timeout` 或 `gtimeout` 退出状态会原样传递。

```sh
GH_ACTIONS_MONITOR_TIMEOUT=1200 gh-actions-monitor run RUN_ID --repo OWNER/REPO
```

`GH_ACTIONS_MONITOR_LOG` 将合并后的 stdout/stderr 通过 `tee` 写入文件，同时保留 Lua 工具的退出状态：

```sh
GH_ACTIONS_MONITOR_LOG=.tmp/logs/monitor_00.txt \
  gh-actions-monitor run RUN_ID --repo OWNER/REPO
```

两项控制可以同时使用。如果请求的可选工具不可用，包装脚本会以状态 `5` 退出并给出明确错误，而不会静默忽略请求。

### 生产环境日志模式

将日志保存在已加入 gitignore 的 `.tmp/` 目录中，每条命令使用一个编号文件。包装脚本的内置日志功能可保留被监控命令的退出状态，无需 shell 管道：

```sh
mkdir -p .tmp/logs/$(date +%Y%m%d_%H%M%S)
GH_ACTIONS_MONITOR_LOG=.tmp/logs/$(date +%Y%m%d_%H%M%S)/monitor_00.txt \
  gh-actions-monitor run RUN_ID --repo OWNER/REPO --timeout 1200
```

使用手动 `tee` 管道时，请启用 `pipefail`，以免 `tee` 的状态覆盖监控工具的状态。

zsh：

```zsh
setopt pipefail
gh-actions-monitor run RUN_ID --repo OWNER/REPO --timeout 1200 2>&1 \
  | tee .tmp/logs/monitor_00.txt
```

bash：

```bash
set -o pipefail
gh-actions-monitor run RUN_ID --repo OWNER/REPO --timeout 1200 2>&1 \
  | tee .tmp/logs/monitor_00.txt
```

每个 clobber 文件递增后缀（`monitor_00.txt`、`monitor_01.txt`，依此类推）；不要让两个写入者共用同一个文件。

## 语义

- 以较短的固定间隔轮询
- 成功时立即退出
- 失败时立即退出
- 支持软截止时间，用于“情况不对；立即重新检查”
- 支持硬超时，因此不会无限等待

## 运维提示

有关 `actionlint`、有界 `gh` 调用、稳定作业 ID、定向重跑和监控日志卫生的实用指导，请参阅 [`gh-actions-monitor/SKILL.md`](gh-actions-monitor/SKILL.md#operating-tips)。

## 退出码

Lua 工具和包装脚本：

- `0` 成功
- `2` 被监控的运行/检查失败
- `3` 仍处于 pending 时超过软截止时间
- `4` 仍处于 pending 时超过硬超时
- `5` 工具 / `gh` 错误、缺少所需运行时，或请求的包装脚本依赖不可用

外部 `timeout` 或 `gtimeout` 超时时，其自身状态会原样传递（通常为 `124`）。

## 验证

已针对以下场景验证：

- 已完成的 CI 运行
- 已完成的 PR 检查
- 快速失败的实时 GitHub Actions 工作流
- 运行约 6 分钟后成功的实时 GitHub Actions 定时任务部署
