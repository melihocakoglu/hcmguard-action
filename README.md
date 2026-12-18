# hcmguard GitHub Action

Scans the ABAP code of an abapGit repository with the hcmguard rules (SAP HCM: infotype reads without
authorization, direct PA writes, payroll clusters, personal data leaving SAP and more). Findings appear
as annotations on the changed lines and, with SARIF upload, in the repository's code scanning alerts.
The code is scanned on the runner; nothing is sent anywhere.

```yaml
name: hcmguard
on: [push, pull_request]

permissions:
  contents: read
  security-events: write   # only for the SARIF upload

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - uses: melihocakoglu/hcmguard-action@v1
        with:
          path: src
          fail-on: critical
          baseline: hcmguard-baseline.json
      - uses: github/codeql-action/upload-sarif@v4
        if: always()
        with:
          sarif_file: hcmguard.sarif
```

| Input | Default | |
|---|---|---|
| `path` | `.` | folder, files or .zip to scan |
| `fail-on` | `critical` | `critical`, `high`, `medium`, `info` or `none` |
| `baseline` | | baseline file: only new findings are reported |
| `profile` | | rule profile JSON |
| `lang` | `en` | `en`, `tr` or `de` |
| `annotations` | `true` | annotations on the changed files |
| `sarif` | `hcmguard.sarif` | SARIF file to write; empty for none |

The action downloads the latest `hcmguard.mjs` from hcmguard.com.tr on every run. To pin a version,
commit `hcmguard.mjs` to your repository and call it with `node` instead of using the action.

## Without the action

```yaml
      - run: curl -sSfO https://hcmguard.com.tr/hcmguard.mjs
      - run: node hcmguard.mjs src --format github --fail-on none --quiet
      - run: node hcmguard.mjs src --format sarif --output hcmguard.sarif
```

## License

This action is under the MIT license. The scanner it downloads, `hcmguard.mjs`, is under
[PolyForm Shield 1.0.0](https://polyformproject.org/licenses/shield/1.0.0): free to use, also at work and in CI.
