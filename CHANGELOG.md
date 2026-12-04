# Changelog

## v0.2.2

This release adds an optional POSIX `sh` entry point and expands operator documentation. The Lua polling behavior is unchanged.

### Added

- `gh-actions-monitor/gh-actions-monitor`, a ShellCheck-clean POSIX wrapper that prefers `luajit`, falls back to `lua`, forwards arguments unchanged, and preserves exit status.
- `GH_ACTIONS_MONITOR_TIMEOUT` for an explicit external `timeout` or `gtimeout` around the complete Lua process.
- `GH_ACTIONS_MONITOR_LOG` for explicit `tee` logging of combined stdout/stderr while preserving the Lua tool's exit status.
- Required-versus-optional dependency guidance, macOS timeout guidance, a raw-Lua escape hatch, and production logging patterns using gitignored `.tmp/` files and numbered clobber logs.
- Simplified Chinese counterparts for the README and skill documentation.

### Scope

- With neither optional environment variable set, the wrapper directly `exec`s the Lua tool and incurs no `timeout`, `gtimeout`, or `tee` overhead.
- The canonical Lua polling logic is unchanged; only its version string advances to `0.2.2`.
- Requested but unavailable optional wrapper tools fail with status `5` rather than being silently ignored.

### Required tools

- `gh`
- `jq`
- LuaJIT, or `lua` for the Lua 5.1 API

### Optional tools

- `timeout` or `gtimeout`, only with `GH_ACTIONS_MONITOR_TIMEOUT`
- `tee`, only with `GH_ACTIONS_MONITOR_LOG`
- `actionlint`, for workflow validation
- `shellcheck`, for wrapper linting
