# Neurotic Hedgehogs — GitHub Action

Evolved specialist agents probe your app inside CI on every pull request and
report replay-verified findings as a single, always-updated PR comment.
The check is a reporting tool: it never fails your build.

## Usage

Add one workflow file to the repo you want probed:

```yaml
# .github/workflows/hedgehogs.yml
name: hedgehogs
on: pull_request

permissions:
  contents: read
  pull-requests: write   # PR comment
  id-token: write        # OIDC — binds the run to this repo (required for pack delivery)

jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: neurotic-hedgehogs/hogputer@v1
        with:
          api-key: ${{ secrets.HEDGEHOGS_API_KEY }}
```

Get an API key from the dashboard (**API keys** page) after signing in with
GitHub at https://neurotic-hedgehogs.com.

## Inputs

| input | default | meaning |
|---|---|---|
| `api-key` | — (required) | `hh_…` key from the dashboard, stored as `HEDGEHOGS_API_KEY` secret |
| `api-url` | `https://neurotic-hedgehogs.com` | API base URL |
| `budget` | `500` | probe budget per run (effort cap) |
| `target` | `auto` | `auto` (start the app from `neurotic.json`), or an explicit base URL |
| `entry_points` | `/` | comma-separated seed paths |
| `spec_urls` | `/openapi.json,/swagger.json` | same-host OpenAPI/Swagger URLs |
| `allow_writes` | `true` | `false` = read-only probes |

## What it does

1. Asks the API for a run budget (`POST /api/v1/budget`), sending a GitHub
   Actions OIDC ID token when the workflow granted `id-token: write`.
2. Starts your app in the runner (from `neurotic.json`) or probes `target`.
3. Runs the scanner/engine against it — scope-locked to the target host.
4. Reports verified findings to the dashboard and keeps one PR comment
   up to date. Always exits 0.

The image is digest-pinned in `action.yml`
(`docker://ghcr.io/neurotic-hedgehogs/hungry@sha256:…`).
