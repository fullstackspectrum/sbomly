---
title: JSON output
description: The shape of sbomly diff --json, for scripts and dashboards.
---

# JSON output

`--json FILE` writes, and `--format json` prints, one object:

```json
{
  "tool": {"name": "sbomly", "version": "1.0.0"},
  "old": {
    "source": "old.cdx.json", "format": "CycloneDX", "specVersion": "1.6",
    "subject": "payments-api", "subjectVersion": "2.3.0",
    "created": "2026-10-01T09:00:00Z", "tools": ["…"], "components": 9
  },
  "new": { "…": "…" },
  "summary": {
    "added": 2, "removed": 1, "upgraded": 3, "downgraded": 1, "changed": 0,
    "hash": 1, "copyleft": 2, "license": 1, "supplier": 1,
    "unchanged": 4
  },
  "changes": [
    {"kind": "upgraded", "name": "lodash", "ecosystem": "npm", "key": "pkg:npm/lodash",
     "old_version": "4.17.20", "new_version": "4.17.21", "license": "MIT"}
  ],
  "findings": [
    {"kind": "hash", "name": "axios", "ecosystem": "npm", "version": "1.6.0",
     "message": "Same version, different SHA256 digest: the artifact was rebuilt or replaced",
     "old": "aaaa…", "new": "bbbb…", "gating": true}
  ],
  "failOn": {"categories": ["hash"], "triggered": {"hash": 1}}
}
```

## Fields

| Field | |
| --- | --- |
| `old`, `new` | what each SBOM is: its file, format and spec version, subject, creation time, generating tools and component count |
| `summary` | counts for each kind of change and each finding type, plus `unchanged` |
| `changes[].kind` | `added`, `removed`, `upgraded`, `downgraded` or `changed` |
| `changes[].key` | the [matching key](matching.md): the purl without its version |
| `changes[].old_version`, `new_version` | empty on the missing side |
| `findings[].kind` | a [finding type](findings.md) |
| `findings[].old`, `new` | the values that changed: digests, licences or suppliers |
| `findings[].gating` | `false` for information-only findings, which never fail a gate |
| `failOn` | only with `--fail-on`: what was asked for and what was triggered |
