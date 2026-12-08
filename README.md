# ci-standards

Central GitHub workflow and agent-policy template enforcing the **Daytime Live Iteration + 1:00 AM ET Nightly CI Gate** policy across repositories.

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| `.github/workflows/reusable-ci-gate.yml` | Centralized `workflow_call` workflow with optional PR preview gating, runtime setup, Gitleaks secret scanning, and DST-safe 1:00 AM `America/New_York` guard. |
| `templates/ci-gate-caller.yml` | Thin caller workflow referencing `Perseus39/ci-standards/.github/workflows/reusable-ci-gate.yml@main`. |
| `templates/ci-gate-standalone.yml` | Self-contained `.github/workflows/ci-gate.yml` for repositories needing custom inline jobs (includes optional `discover-open-prs` pattern). |
| `AGENTS.md` | Portable `# Global GitHub & CI Workflow Policy` block for any repository and AI coding tool. |

## Reusable Workflow Inputs

`.github/workflows/reusable-ci-gate.yml` accepts the following `workflow_call` inputs:

| Input | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enable_preview` | `boolean` | `false` | When `true`, enables `preview-dashboard` on `pull_request` events. |
| `preview_command` | `string` | `""` | Lightweight preview/dashboard command to run on `pull_request` when `enable_preview` is `true`. |
| `ci_command` | `string` | `'echo "Replace with repo test/lint/build commands"'` | Full test/lint/build command run during the 1:00 AM ET nightly gate or `workflow_dispatch`. |
| `node_version` | `string` | `""` | Optional Node.js version (e.g. `'20'`, `'22'`); skipped when empty. |
| `python_version` | `string` | `""` | Optional Python version (e.g. `'3.12'`); skipped when empty. |
| `runner_os` | `string` | `'ubuntu-latest'` | Runner OS label for `preview-dashboard` and `nightly-ci-and-debug`. |
| `fetch_depth` | `number` | `1` | `fetch-depth` passed to `actions/checkout@v4` (`0` fetches full git history). |
| `enable_gitleaks` | `boolean` | `false` | When `true`, installs Gitleaks `v8.21.2` and runs `gitleaks git --log-opts="-n 1 HEAD" --config .gitleaks.toml --verbose` (or without `--config` if `.gitleaks.toml` is absent) before `ci_command`. |

## Usage

### Option A: Thin Caller (Recommended)
> **Note:** On a GitHub personal account, `Perseus39/ci-standards` is **public** so private repositories can call its reusable workflows.

1. Copy `templates/ci-gate-caller.yml` to `.github/workflows/ci-gate.yml` in the target repository.
2. Configure the needed inputs (`enable_preview`, `preview_command`, `ci_command`, `node_version`, `python_version`, `runner_os`, `fetch_depth`, `enable_gitleaks`).
3. Copy `AGENTS.md` to the repository root (or merge into existing `AGENTS.md`).

#### Example: Python + Gitleaks (`wire-intelligence-*` repositories)

```yaml
name: Standard CI Gate (1 AM Policy)

on:
  pull_request:
    types: [opened, reopened, synchronize]
  schedule:
    - cron: '0 5 * * *' # 1:00 AM EDT
    - cron: '0 6 * * *' # 1:00 AM EST
  workflow_dispatch: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.event_name == 'pull_request' && github.ref || github.run_id }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  ci-gate:
    uses: Perseus39/ci-standards/.github/workflows/reusable-ci-gate.yml@main
    with:
      enable_preview: false
      python_version: '3.12'
      fetch_depth: 0
      enable_gitleaks: true
      ci_command: |
        pip install -r requirements.txt
        pytest -q
```

### Option B: Standalone Template (Custom Inline Jobs)
1. Copy `templates/ci-gate-standalone.yml` to `.github/workflows/ci-gate.yml` in the target repository.
2. Replace the placeholder commands in `preview-dashboard` and `nightly-ci-and-debug`.
3. Optionally uncomment `discover-open-prs` and the matrix strategy to test every open PR head branch during the 1:00 AM ET window.
4. Copy `AGENTS.md` to the repository root (or merge into existing `AGENTS.md`).

## Policy Summary
- **Daytime:** Open PRs as Drafts (`gh pr create --draft`), use `[skip ci]` on WIP commits, verify locally/via preview, and do not trigger or debug full CI runs.
- **1:00 AM ET (`America/New_York`):** Scheduled DST-safe crons (`0 5 * * *` and `0 6 * * *`) verify the local hour is `01` before running full CI suites and debugging loops.
- **Manual Override:** `workflow_dispatch` bypasses the hour guard for explicit human-triggered runs.
