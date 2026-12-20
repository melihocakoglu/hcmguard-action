# hcmguard GitHub Action

Scans the ABAP code of an abapGit repository with the hcmguard rules (SAP HCM: infotype reads without
authorization, direct PA writes, payroll clusters, personal data leaving SAP and more). Findings appear
as annotations on the changed lines and, with SARIF upload, in the repository's code scanning alerts.
On a pull request it also scans the target branch and sums up what the change adds and what it closes.
The code is scanned on the runner; nothing is sent anywhere.

```yaml
name: hcmguard
on: [push, pull_request]

permissions:
  contents: read
  security-events: write   # only for the SARIF upload
  pull-requests: write     # only for comment: true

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
          new-only: true
          comment: true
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
| `summary` | `true` | summary on the job summary page; on pull requests the new and closed findings |
| `new-only` | `false` | on pull requests, annotations, SARIF and `fail-on` cover only the findings the change adds |
| `comment` | `false` | on pull requests, post the summary as a comment and update it on every push (needs `pull-requests: write`) |
| `token` | `github.token` | token for the comment |

Outputs: `sarif`, and on pull requests `added` and `closed` (number of findings the change adds and closes).

## Pull request summary

On `pull_request` events the action fetches the target branch commit (`git fetch --depth=1`), scans the same
`path` there and compares: a finding is matched by its object, file name, rule and the text of its line, so
it still matches after code above it moved. The summary lists the new findings with links to their lines and
counts the closed ones by rule and object. With `new-only: true` findings that were already in the target
branch do not fail the pull request, so a team can start on old code without a baseline file.

Pull requests from forks get a read-only token: the comment is skipped with a warning, the job summary still
shows the result. The checkout must keep its credentials (the default of `actions/checkout`) for the fetch
of a private repository.

The action installs a fixed hcmguard version from npm (input `version`, default `0.3.12`); npm checks the
package against its published checksum. A scan that skipped files (too large, broken ZIP) fails with exit
code 2 unless `allow-incomplete: true`.

## Without the action

```yaml
      - run: npx --yes hcmguard@0.3.12 src --format github --fail-on none --quiet
      - run: npx --yes hcmguard@0.3.12 src --format sarif --output hcmguard.sarif
```

## License

This action is under the MIT license. The scanner it installs, the `hcmguard` npm package, is under
[PolyForm Shield 1.0.0](https://polyformproject.org/licenses/shield/1.0.0): free to use, also at work and in CI.
