# Global GitHub & CI Workflow Policy

## 1. Daytime Iteration (Default Mode)
- Always open new PRs as **Draft PRs** (`gh pr create --draft`).
- Include `[skip ci]` in commit messages for work-in-progress pushes unless explicitly instructed otherwise.
- Verify changes against the local dev server, live dashboard preview, and fast targeted local tests—do NOT trigger or wait on full GitHub Actions CI runs during daytime coding sessions.
- Do NOT start CI log inspection or CI debugging loops outside the 1:00 AM window.

## 2. 1:00 AM CI & Debugging Window (`America/New_York`)
- All CI debugging sessions are strictly restricted to **1:00 AM Eastern Time**.
- During the 1:00 AM window:
  1. Collect failures from the nightly CI run across active PRs/branches.
  2. Diagnose root causes, apply minimal fixes on the relevant branch, and re-verify.
  3. Post a concise summary comment on each affected PR listing what failed, what was fixed, and what needs human review in the morning.
  4. Never merge directly to `main` without explicit human approval.

## 3. New Repository Scaffolding
- Whenever creating or initializing a new GitHub repository, automatically add:
  - `.github/workflows/ci-gate.yml` (enforcing the Draft PR + 1:00 AM schedule + concurrency policy).
  - `AGENTS.md` containing this policy block.
