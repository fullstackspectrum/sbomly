---
title: Getting started
description: Install Sbomly, compare two SBOMs, and read the result.
---

# Compare your first two SBOMs

Sbomly reads two SBOMs, the before and the after, and tells you what changed and which changes deserve a closer look.

## Install

```bash
pipx install sbomly
```

Needs Python 3.10 or newer, and nothing else. Homebrew, pip and Docker work too: see [Install](install.md).

## Get two SBOMs

Any CycloneDX (1.4 to 1.6) or SPDX (2.2, 2.3) JSON file works, and the two don't need to be the same format. If you don't have SBOMs yet, a generator such as [Syft](https://github.com/anchore/syft) makes one from an image or a directory:

```console
$ syft my-image:1.0 -o cyclonedx-json > old.cdx.json
$ syft my-image:1.1 -o cyclonedx-json > new.cdx.json
```

## Compare them

```console
$ sbomly diff old.cdx.json new.cdx.json
```

Either file can be `-` to read it from stdin, so you can pipe a generator straight in:

```console
$ syft my-image:latest -o cyclonedx-json | sbomly diff baseline.cdx.json -
```

## Read the result

Here is Sbomly on the sample SBOMs in its test suite, two releases of a `payments-api` service:

```console
$ sbomly diff old.cdx.json new.cdx.json
sbomly: payments-api 2.3.0  →  payments-api 2.4.0
9 → 10 components, 4 unchanged

2 added, 1 removed, 3 upgraded, 1 downgraded, 5 findings to review.

Findings
  integrity axios 1.6.0  Same version, different SHA256 digest: the artifact was rebuilt or replaced
  copyleft  readline-sync 1.4.10  New dependency under strong copyleft licence (GPL-3.0-only)
  copyleft  sharp 0.33.0  Now weak copyleft (Apache-2.0 AND LGPL-3.0-or-later)
  licence   sharp 0.33.0  Licence changed from Apache-2.0 to Apache-2.0 AND LGPL-3.0-or-later
  supplier  @acme/logger 1.2.0  Supplier changed from Acme Inc to Acme Holdings Ltd

Added (2)
  + chalk 5.3.0
  + readline-sync 1.4.10

Removed (1)
  - left-pad 1.3.0

Upgraded (3)
  ~ debug 4.3.4 → 4.3.5
  ~ express 4.18.2 → 4.19.2
  ~ lodash 4.17.20 → 4.17.21

Downgraded (1)
  ~ org.apache.commons:commons-text 1.10.0 → 1.9
```

Read it from the top:

1. **The header** names what each SBOM describes and counts the components.
2. **Findings come first**, most serious at the top. Here `axios` changed contents without a version bump, a new dependency is GPL, `sharp` picked up an LGPL term, and `@acme/logger` has a new supplier.
3. **Then the changes**, by kind. A downgrade is worth a second look on its own: it's often a lockfile conflict resolved the wrong way.

What each finding means is in [Finding types](reference/findings.md).

## See it as a diff

```console
$ sbomly diff old.cdx.json new.cdx.json -u
```

`-u` prints the two component lists as a unified diff, one line per component. See [Diff view](guides/diff-view.md).

## Get a report to share

```console
$ sbomly diff old.cdx.json new.cdx.json --html report.html
```

The HTML report is one file with its fonts embedded. It opens offline, its search and filters work without a network connection, and `--theme light` gives a version for printing.

## Next

- Run it in CI: [GitHub Action](guides/github-action.md).
- Fail a build on certain findings: [Fail a build on findings](guides/ci-gating.md).
