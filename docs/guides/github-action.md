---
title: GitHub Action
description: Compare SBOMs in a workflow, write the summary to the job page, and gate on findings.
---

# Run Sbomly in GitHub Actions

Sbomly ships as a composite action. It writes the Markdown summary to the job page, exposes the report paths for a PR comment or an artifact upload, and fails the step when a `fail-on` category occurs.

## Compare two SBOMs you already have

```yaml
- uses: fullstackspectrum/sbomly@v1
  with:
    old: sbom-main.cdx.json
    new: sbom-pr.cdx.json
    fail-on: hash,copyleft
```

## Compare a pull request with its base

If your build doesn't produce SBOMs yet, generate one for each side. This example uses Syft through `anchore/sbom-action` on the repository's files:

```yaml
name: SBOM diff
on: pull_request

permissions:
  contents: read

jobs:
  sbomly:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.base.sha }}
          path: base
      - uses: actions/checkout@v4
        with:
          path: head

      - uses: anchore/sbom-action@v0
        with:
          path: base
          format: cyclonedx-json
          output-file: base.cdx.json
          upload-artifact: false
      - uses: anchore/sbom-action@v0
        with:
          path: head
          format: cyclonedx-json
          output-file: head.cdx.json
          upload-artifact: false

      - uses: fullstackspectrum/sbomly@v1
        with:
          old: base.cdx.json
          new: head.cdx.json
          fail-on: hash,copyleft
```

To compare container images instead, build both and point the SBOM generator at each image.

## Inputs

| Input | Default | |
| --- | --- | --- |
| `old` | required | path to the baseline SBOM |
| `new` | required | path to the SBOM to compare against it |
| `fail-on` | | comma-separated [categories](ci-gating.md) that fail the step |
| `title` | | title for the reports |
| `html` | `sbomly-report.html` | where to write the HTML report |
| `markdown` | `sbomly-diff.md` | where to write the Markdown summary |
| `version` | latest | Sbomly version to install from PyPI |

## Outputs

| Output | |
| --- | --- |
| `html`, `markdown` | paths to the reports |

## Post the summary as a PR comment

The Markdown summary is kept under GitHub's comment size limit, so it can go straight into a comment:

```yaml
      - uses: fullstackspectrum/sbomly@v1
        id: sbomly
        with:
          old: base.cdx.json
          new: head.cdx.json
      - if: always()
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh pr comment ${{ github.event.pull_request.number }} --body-file ${{ steps.sbomly.outputs.markdown }} --edit-last --create-if-none
```

This needs `pull-requests: write` in the workflow's `permissions`. `--edit-last` updates the previous comment instead of adding one per push.

## Keep the HTML report

```yaml
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: sbomly-report
          path: ${{ steps.sbomly.outputs.html }}
```

## Other CI systems

Call the CLI directly:

```bash
pipx run sbomly diff baseline.json current.json --markdown sbomly.md --fail-on hash
```
