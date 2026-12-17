# `ai-agent-oz/.github`

Shared, stack-agnostic GitHub Actions reusable workflows, starter workflow templates, and hook/config templates for repositories in the `ai-agent-oz` organization.

## Reusable Workflows

Pin callers to a full 40-character release commit SHA (with a `# vX.Y.Z` comment) so Dependabot's `github-actions` ecosystem keeps references up to date automatically.

### `reusable-gitleaks.yml`

Runs `gitleaks/gitleaks-action` (`v3`, Node 24) with `fetch-depth: 0`, `persist-credentials: false`, `timeout-minutes: 10`, and automatic `.gitleaks.toml` detection.

```yaml
name: Gitleaks

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions: {}

concurrency:
  group: gitleaks-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  gitleaks:
    permissions:
      contents: read
      pull-requests: write
    uses: ai-agent-oz/.github/.github/workflows/reusable-gitleaks.yml@1ac5c00beaa0d5f6db10de319eba4db50a87e8fb # v1.0.0
    secrets:
      GITLEAKS_LICENSE: ${{ secrets.GITLEAKS_LICENSE }}
```

| Input / Secret | Default | Description |
| --- | --- | --- |
| `gitleaks_version` | `"8.30.1"` | Gitleaks CLI version executed by `gitleaks-action` |
| `enable_comments` | `true` | Post PR review comments when leaks are found (callers must still grant `pull-requests: write`) |
| `enable_upload_artifact` | `true` | Upload `results.sarif` artifact |
| `GITLEAKS_LICENSE` *(secret)* | *(optional)* | Required for organization repositories; omit for personal accounts |

### `reusable-shell-lint.yml`

Checks POSIX shell scripts (`*.sh`, `.githooks/*`, and optional `extra_files`) for LF line endings, valid POSIX shebang, `sh -n` syntax, and `shellcheck -s sh`.

```yaml
jobs:
  shell-lint:
    permissions:
      contents: read
    uses: ai-agent-oz/.github/.github/workflows/reusable-shell-lint.yml@1ac5c00beaa0d5f6db10de319eba4db50a87e8fb # v1.0.0
    with:
      require_bin_sh: false   # set true for strict #!/bin/sh (e.g. Alpine BusyBox)
      include_githooks: true
      exclude_dir: ".archive"
      extra_files: ""
```

## Starter Templates & Hooks

- **GitHub Starter Workflow:** `.github/workflow-templates/gitleaks.yml` appears under **Actions → New workflow** in every organization repository.
- **Pre-commit Hook (`templates/pre-commit`):** Copy into `.githooks/pre-commit` (executable `0755`) and run `git config core.hooksPath .githooks`.
- **Dependabot Baseline (`templates/dependabot-actions.yml`):** Weekly `github-actions` updates with a 7-day supply-chain cooldown.
