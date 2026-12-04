---
name: gh-actions-monitor
description: GitHub Actions run / PR-jobs monitoring and polling. Blocking poll loop over fresh `gh` state; use when `gh --watch` is not trustworthy and you must not miss state changes.
---

# GH Actions Monitor

Use this when `gh ... --watch` is not trustworthy enough and you need a blocking poll loop that notices state changes quickly instead of sleeping through them.

## Tool

`gh-actions-monitor/gh-actions-monitor.lua`

Examples:

```sh
gh-actions-monitor/gh-actions-monitor.lua run 26059219391 \
  --repo livemorecapital/livemore-pricing-engine \
  --interval 15 \
  --soft-deadline 480 \
  --timeout 1200
```

```sh
gh-actions-monitor/gh-actions-monitor.lua pr-checks 389 \
  --repo livemorecapital/livemore-pricing-engine \
  --interval 15 \
  --soft-deadline 480 \
  --timeout 1200 \
  --fail-fast
```

Exit codes:

- `0` success
- `2` monitored thing failed
- `3` soft deadline exceeded while still pending
- `4` hard timeout exceeded while still pending
- `5` tool or `gh` error

## Operating tips

- After pushing a branch or opening a PR, allow a short bounded delay before listing runs so GitHub has time to register the workflow event:

  ```sh
  sleep 5
  timeout 15 gh run list --repo OWNER/REPO --branch BRANCH --limit 4
  ```

- Wrap `gh` calls in `timeout` and capture output to a repo-local log when the result matters:

  ```sh
  timeout 30 gh run view RUN_ID --repo OWNER/REPO --json jobs \
    --jq '.jobs[] | {name, databaseId, conclusion, url}'
  ```

- Use the stable `databaseId` from `gh run view` for targeted reruns and failed-job inspection. Do not use the job number from the browser URL:

  ```sh
  gh run rerun RUN_ID --repo OWNER/REPO --job DATABASE_ID
  ```

- Validate workflow changes with `actionlint` before pushing. Custom runner labels and intentional ShellCheck findings can be ignored explicitly:

  ```sh
  actionlint \
    -ignore 'label "custom-runner-[^"]+" is unknown' \
    -ignore 'SC2046' \
    -ignore 'SC2086' \
    .github/workflows/build.yml
  ```

- Prefer one blocking monitor over repeated manual polling. Do not cancel an active run just to speed up iteration; wait for it to finish, then rerun only failed or cancelled jobs when appropriate.

- Treat separately named workflows such as Build and Pages as separate validation lanes, not duplicate builds. Record the run ID, head SHA, and monitor log path in handovers so the next session can resume without guessing.
