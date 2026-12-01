---
title: Overview
description: What Sbomly compares, what it flags, and where to start.
---

# Sbomly

Sbomly compares two SBOMs, CycloneDX or SPDX JSON in any combination, and tells you which components were added, removed, upgraded or downgraded. Then it flags the changes a reviewer should stop for.

![The Sbomly HTML report comparing two releases of payments-api](screenshots/report.png)

## What it flags

- **Integrity:** same version, different digest. The artifact was rebuilt or replaced.
- **Copyleft:** a new dependency, or a new licence, that brings in GPL, LGPL, AGPL and similar terms.
- **Licence:** a licence changed, or stopped being declared.
- **Supplier:** a package's supplier changed. In a language ecosystem, that's what an account takeover looks like.

Each is described in [Finding types](reference/findings.md).

## Where the output goes

A terminal summary, a [line-by-line diff](guides/diff-view.md), Markdown sized for a pull request comment, JSON for other tools, and a self-contained HTML report that works offline. `--fail-on` turns any category into a [CI gate](guides/ci-gating.md).

## Where to start

- New to Sbomly: [Getting started](getting-started.md).
- Comparing SBOMs on every pull request: [GitHub Action](guides/github-action.md).
- Why a component did or didn't pair up: [How components are matched](reference/matching.md).

Sbomly has no runtime dependencies, makes no network requests, and needs Python 3.10 or later.
