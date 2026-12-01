---
title: Finding types
description: The four findings Sbomly raises, what each means, and which are information only.
---

# Finding types

Findings are listed most serious first. Each type name also works with `--fail-on`, alongside the kinds of change (`added`, `removed`, `upgraded`, `downgraded`, `changed`).

| Type | Shown as | Flags |
| --- | --- | --- |
| `hash` | integrity | same version, different digest |
| `copyleft` | copyleft | a new dependency under copyleft terms, or a licence that becomes more restrictive |
| `license` | licence | a licence changed, or is no longer declared |
| `supplier` | supplier | a component's supplier changed |

## hash

The same component and version, with a different digest in the two SBOMs. The artifact was rebuilt, republished or replaced. Digests are only compared where both SBOMs record the same algorithm.

## copyleft

A new dependency whose licence has copyleft terms, or an existing one whose licence moved to stronger copyleft. Sbomly parses SPDX licence expressions, so `Apache-2.0 AND LGPL-3.0-or-later` counts as weak copyleft, and the message says whether the terms are strong (GPL, AGPL) or weak (LGPL, MPL and similar).

Copyleft classification is a triage signal, not legal advice.

## license

A component's licence changed, or it stopped declaring one. Differences in formatting or term order aren't changes.

## supplier

The supplier or publisher recorded for a component changed. For a language package that's worth checking: it's what an account takeover looks like.

## Information only

Some findings are shown but never fail a build, whatever `--fail-on` says. In JSON they have `gating: false`.

- A licence that was unknown and is now declared.
- A same-version digest change where the purl's `distro` qualifier also changed. Distros rebuild unchanged packages for each release.
- A supplier change for an OS package (apk, deb, rpm). There, the supplier is the distro maintainer, and maintainers rotate.
