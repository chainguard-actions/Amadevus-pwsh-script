<!-- markdownlint-disable -->

# Hardening Report: Amadevus--pwsh-script/v2.0.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Amadevus--pwsh-script/v2.0.3** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) violation: the composite step's `run:` line puts a GitHub Actions expression straight into the shell command string: `run: ${{ github.action_path }}/action.ps1`. The runner substitutes the expression into the pwsh script before the shell runs, so the path is never quoted. Fix: read it from the environment instead and invoke it with quotes, e.g. `run: '& "$env:GITHUB_ACTION_PATH/action.ps1"'`.

Locations:

- `action.yml:20`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

Changed the composite step in action.yml from `run: ${{ github.action_path }}/action.ps1` to `run: '& "$env:GITHUB_ACTION_PATH/action.ps1"'`. The step runs under `shell: pwsh`, so the path is now read from the runner's environment variable, quoted, and called with the `&` operator. A bare `$env:...` path would fail to parse in PowerShell. This change has not been run or tested yet.

