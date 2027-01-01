# Web Compliance Suite Scan (GitHub Action)

Automate website compliance, accessibility, security, and performance audits directly inside GitHub Actions CI/CD workflows.

---

## Usage in GitHub Workflows

### Option 1: Official GitHub Action (Standard)
When using the published action repository:
```yaml
name: Web Compliance Audit
on: [push, pull_request]

jobs:
  compliance:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
      contents: read
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Run Web Compliance Suite Scan
        uses: ProzenTechnologies/webcompsuite-github-action@v1
        with:
          url: https://example.com
          api-url: https://webcompsuite.com
          api-key: ${{ secrets.WCS_API_KEY }}
          fail-under: 80
          fail-on: critical
          sarif-file: wcs.sarif
          sarif-target: index.html

      - name: Upload to GitHub Code Scanning
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: wcs.sarif
```

A custom scan of chosen frameworks (`gdpr` no longer includes the cookie checks, so `eprivacy` is listed too):
```yaml
      - name: Run Web Compliance Suite Scan (custom frameworks)
        uses: ProzenTechnologies/webcompsuite-github-action@v1
        with:
          url: https://example.com
          api-url: https://webcompsuite.com
          api-key: ${{ secrets.WCS_API_KEY }}
          level: custom
          frameworks: gdpr,eprivacy,wcag
```

### Option 2: Extracted Action (no dependency on the public repository)
From the Action zip (`/api/developer/packages/github-action` on your workspace's developer page), extracted into your repository:
```yaml
      # Extracted into .github/actions/wcs:
      - uses: ./.github/actions/wcs
        with:
          url: https://example.com
          api-url: https://webcompsuite.com
          api-key: ${{ secrets.WCS_API_KEY }}
          sarif-file: wcs.sarif
```

### Option 3: Direct CLI Runner (Zero Action Dependencies)
Run scans with no custom GitHub Action installation required:
```yaml
      - name: Run Compliance Scan via CLI
        run: |
          npx @webcompsuite/cli scan https://example.com \
            --api-url https://webcompsuite.com \
            --api-key "${{ secrets.WCS_API_KEY }}" \
            --fail-under 80 \
            --fail-on critical \
            --format sarif \
            --output wcs.sarif
        env:
          WCS_API_KEY: ${{ secrets.WCS_API_KEY }}

      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: wcs.sarif
```

---

## Inputs

| Input | Description | Required | Default |
| :--- | :--- | :--- | :--- |
| `url` | Website URL to scan (a public address starting with `https://`) | **Yes** | — |
| `api-key` | WCS API Key (store securely in GitHub Secrets as `WCS_API_KEY`) | **Yes** | — |
| `api-url` | Base URL of your WCS backend (e.g. `https://webcompsuite.com`) | **Yes** | — |
| `level` | Scan level: `quick`, `full`, or `custom` | No | `quick` |
| `frameworks` | Comma-separated list of compliance framework IDs (used when `level: custom`), e.g. `gdpr,eprivacy,wcag`. `gdpr` no longer includes the cookie checks, so add `eprivacy`; `ecommerce` is deprecated and expands to its laws. The ids are listed in the API reference and by the MCP `list_frameworks` tool | No | `""` |
| `project-id` | Optional WCS project ID to associate scan results with | No | `""` |
| `authenticated` | `true` scans signed in with the login saved for the project (the project needs one) | No | `false` |
| `crawl-depth` | How many links deep to follow from the start page (1-10; your plan may lower it) | No | plan default |
| `crawl-limit` | Most pages to scan (1-500; your plan may lower it) | No | plan default |
| `fail-under` | Fail the job if the score is lower than this threshold (`0`–`100`) | No | `""` |
| `fail-on` | Fail the job if issues at or above this severity exist: `critical`, `high`, `medium`, `low`, `none` | No | `none` |
| `min-coverage` | Fail the job if less than this share (`0`–`100`) of the pages found was scanned. `100` also fails a scan that left any area unchecked | No | `""` |
| `scan-rest` | When a plan's page limit left pages unscanned, run up to this many more scans of them (`0`–`10`). Pro and above; each counts against your quota | No | `0` |
| `on-pages-left` | What to do when pages are still left after the scan and any follow-ups: `ignore`, `warn` or `fail` | No | `warn` |
| `sarif-file` | File path to write SARIF 2.1.0 output (for `upload-sarif@v3`) | No | `""` |
| `sarif-target` | Target repository file to anchor web findings to in Code Scanning | No | `index.html` |
| `junit-file` | File path to write JUnit XML results for CI test reporters | No | `""` |
| `llm-json-detail` | `full` (default) or `compact`. `compact` keeps two examples and shorter code per finding and leaves out scanner details, for a smaller file | No | `full` |
| `llm-json-file` | File path to write a compact, LLM-ready JSON report for your own AI coding agent | No | `""` |
| `timeout` | Timeout in seconds to wait for scan completion | No | `900` |

---

## Outputs

| Output | Description |
| :--- | :--- |
| `scan-id` | Unique ID of the completed scan |
| `score` | Overall compliance score (`0`–`100`) |
| `coverage` | `complete`, `sampled` or `partial`: how much of the site the scan covered (of the last scan when `scan-rest` ran) |
| `pages-remaining` | Pages found but not scanned |
| `pages-left` | Pages still left after the scan and any follow-ups |
| `units` | Scans used against your plan, follow-ups included |
| `session-id` | The scan session, to continue it later |
| `passed` | Boolean (`true` or `false`) indicating if quality gates passed |
| `report-url` | Web link to the interactive HTML report in the WCS dashboard |

---

## Package Distribution

Authenticated developers can download the standalone pre-packaged GitHub Action directly:
- `GET https://webcompsuite.com/api/developer/packages/github-action`

## License

Commercial software. Copyright (c) 2026 Prozen Technologies OPC Pvt Ltd. All rights reserved. Web Compliance Suite is a product of Prozen Technologies OPC Pvt Ltd. Use is governed by the LICENSE file included with this package and the [Terms of Service](https://webcompsuite.com/terms-of-service).
