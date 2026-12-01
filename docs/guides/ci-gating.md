---
title: Fail a build on findings
description: Use --fail-on to turn changes and findings into a CI gate.
---

# Fail a build on findings

By default Sbomly reports and never fails. `--fail-on` (or the Action's `fail-on` input) takes a comma-separated list of categories; if any occur, Sbomly exits with code `1` after printing and writing everything else.

```console
$ sbomly diff main.cdx.json pr.cdx.json --fail-on hash,copyleft
sbomly: failing because of 1 hash, 2 copyleft
```

## Categories

Any [finding type](../reference/findings.md) or kind of change can gate:

| Category | Fails when |
| --- | --- |
| `hash` | same version, different digest |
| `copyleft` | a new dependency is copyleft, or a licence becomes more restrictive |
| `license` | a licence changes, or is no longer declared |
| `supplier` | a component's supplier changes |
| `added`, `removed` | a component appears or disappears |
| `upgraded`, `downgraded` | a component moves to a newer or older version |
| `changed` | a version changes but can't be ordered (commit SHAs, digests) |
| `any` | any of the above |

## Pick a set you'll keep

- **`hash`** should almost never happen in normal use, so it's a quiet gate.
- **`copyleft`** fits when licence review is a merge requirement. Treat it as a triage signal, not legal advice.
- **`downgraded`** catches dependency conflicts resolved the wrong way.
- **`supplier`** is worth gating on for language packages. Supplier changes on OS packages are informational and never fail, because distro maintainers rotate.
- **`added`** and **`upgraded`** fail on most dependency updates, so they suit a release gate more than pull requests.

Informational findings are shown but never fail a build; see [Finding types](../reference/findings.md#information-only).

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | passed, or nothing in `--fail-on` occurred |
| `1` | a `--fail-on` category occurred |
| `2` | bad usage, or an SBOM that can't be read |
