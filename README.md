# runlit GitHub Action

[![license: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

Evaluate AI-generated code in your CI pipeline. Wraps the runlit CLI as a GitHub Action.

## Usage

```yaml
# .github/workflows/runlit.yml
name: runlit eval

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Evaluate PR
        uses: runlit-dev/action@v1
        with:
          api-key: ${{ secrets.RUNLIT_API_KEY }}
          # Optional: override thresholds
          block-threshold: 50
          warn-threshold: 70
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `api-key` | ✅ | — | runlit API key (store in GitHub Secrets) |
| `block-threshold` | | `50` | Score below which the action fails |
| `warn-threshold` | | `70` | Score below which a warning annotation is added |
| `signals` | | `hallucination,intent,security` | Comma-separated list of signals to run |

## Outputs

| Output | Description |
|---|---|
| `score` | Composite eval score (0–100) |
| `grade` | `PASS`, `WARN`, or `BLOCK` |
| `eval-id` | UUIDv7 eval identifier for audit trail |

## How it works

1. Action calls the runlit CLI with PR number + API key
2. CLI sends the PR diff to `api.runlit.dev/v1/eval`
3. Score is posted as a PR comment by the API server
4. Action exits with code `1` if grade is `BLOCK` (fails the check)

## GitHub App vs Action

The **GitHub App** (install at `github.com/apps/runlit`) is the recommended approach — zero config, works automatically on every PR. The Action is for teams that need CI-level control over when evals run or want to integrate the score into custom workflows.

## License

MIT — see [LICENSE](LICENSE).
