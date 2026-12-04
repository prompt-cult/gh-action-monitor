# gh-action-monitor

Tiny LuaJIT wrapper around GitHub CLI for brute-force GitHub Actions run / PR-jobs monitoring and polling.

Canonical skill/tool contents live in [`gh-actions-monitor/`](gh-actions-monitor/).

## Why

Sometimes `gh` watch flows are not good enough operationally. The failure mode is a long blind sleep, then a stale refresh after the job finished ages ago.

`gh-actions-monitor` fixes that by polling fresh `gh` state on a short interval and returning as soon as the run or PR checks change state.

## Requirements

- `gh`
- `jq`
- `luajit`

## Layout

Bundled in [`gh-actions-monitor/`](gh-actions-monitor/):

| File | Role |
|------|------|
| [`gh-actions-monitor/SKILL.md`](gh-actions-monitor/SKILL.md) | Skill instructions for agents |
| [`gh-actions-monitor/gh-actions-monitor.lua`](gh-actions-monitor/gh-actions-monitor.lua) | Executable LuaJIT polling tool |

## Install

**Codex / Claude skill install:**

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/prompt-cult/gh-action-monitor.git ~/.codex/skills/gh-actions-monitor
```

```sh
chmod +x gh-actions-monitor/gh-actions-monitor.lua
export PATH="$PWD/gh-actions-monitor:$PATH"
```

Then invoke the tool directly:

```sh
gh-actions-monitor --help
```

Details and operator guidance: [`gh-actions-monitor/SKILL.md`](gh-actions-monitor/SKILL.md).

## Usage

### Watch one run

```sh
gh-actions-monitor run 26059219391 \
  --repo livemorecapital/livemore-pricing-engine \
  --interval 15 \
  --soft-deadline 480 \
  --timeout 1200
```

### Watch PR checks

```sh
gh-actions-monitor pr-checks 389 \
  --repo livemorecapital/livemore-pricing-engine \
  --interval 15 \
  --soft-deadline 480 \
  --timeout 1200 \
  --fail-fast
```

## Semantics

- polls on a short fixed interval
- exits early on success
- exits early on failure
- supports a soft deadline for “something looks wrong; re-check now”
- supports a hard timeout so it never waits forever

## Operating tips

See [`gh-actions-monitor/SKILL.md`](gh-actions-monitor/SKILL.md#operating-tips) for practical guidance on `actionlint`, bounded `gh` calls, stable job IDs, targeted reruns, and monitor log hygiene.

## Exit codes

- `0` success
- `2` monitored run/checks failed
- `3` soft deadline exceeded while still pending
- `4` hard timeout exceeded while still pending
- `5` tool / `gh` error

## Validation

Validated against:

- completed CI run
- completed PR checks
- live GitHub Actions workflow that failed fast
- live GitHub Actions scheduled-task deploy that ran ~6 minutes and completed successfully
