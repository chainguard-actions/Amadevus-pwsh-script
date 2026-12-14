<!-- markdownlint-disable -->

# Hardening Report: Amadevus--pwsh-script/v2.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Amadevus--pwsh-script/v2.0.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is placed directly inside a run: command string. Offending line: `run: ${{ github.action_path }}/action.ps1`. The expression is filled in by template substitution before pwsh parses the script. Fix: pass the path through env and call it quoted. In pwsh, use `& "$env:GITHUB_ACTION_PATH/action.ps1"`. GITHUB_ACTION_PATH is already set in the step's environment.

Locations:

- `action.yml:19`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 74fd31e..7c1d7a0 100644
--- a/action.yml
+++ b/action.yml
@@ -1,8 +1,8 @@
 name: PowerShell script
 author: Amadevus
 description: >
-  Run PowerShell scripts within a hydrated context,
-  with workflow-command cmdlets; inspired by actions/github-script.
+  Run PowerShell scripts within a hydrated context, with workflow-command cmdlets; inspired by actions/github-script.
+
 inputs:
   script:
     description: PowerShell script to execute in Actions-hydrated context
@@ -17,7 +17,8 @@ outputs:
 runs:
   using: composite
   steps:
-    - run: ${{ github.action_path }}/action.ps1
+    - run: |
+        & "$env:GITHUB_ACTION_PATH/action.ps1"
       id: script
       shell: pwsh
       env:

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

In action.yml, the step that ran `${{ github.action_path }}/action.ps1` now runs `& "$env:GITHUB_ACTION_PATH/action.ps1"` instead. Because the step uses pwsh, the path is quoted and called with `&` so it parses, which avoids the `$env:VAR/path` division parse error. The runner already sets GITHUB_ACTION_PATH, so no new env entry was needed. This fix is the same as the previous harden's security change. That patch also reformatted the description text; I left the description as upstream wrote it. Nothing was run to test the change.

