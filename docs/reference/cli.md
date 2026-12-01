---
title: CLI flags
description: Every sbomly diff option, with defaults.
---

# CLI flags

```text
sbomly diff OLD NEW [options]
```

## Arguments

| Argument | |
| --- | --- |
| `OLD` | the baseline SBOM (before) |
| `NEW` | the SBOM to compare against it (after) |

Either can be `-` to read from stdin, but not both.

## Output

| Flag | Default | |
| --- | --- | --- |
| `-f`, `--format FORMAT` | `text` | what to print: `text`, `markdown` or `json` |
| `--html FILE` | | write a self-contained HTML report that works offline |
| `--markdown FILE` | | write a Markdown summary sized for a PR comment |
| `--json FILE` | | write the full diff as [JSON](json.md) |
| `-q`, `--quiet` | off | print nothing to stdout |

## Diff view

| Flag | Default | |
| --- | --- | --- |
| `-u`, `--unified` | off | print a line-by-line diff of the component lists instead of the summary, and add it to Markdown output ([Diff view](../guides/diff-view.md)) |
| `-U`, `--context N` | `3` | unchanged components shown around each change |

## CI gating

| Flag | Default | |
| --- | --- | --- |
| `--fail-on LIST` | | exit `1` if any of these comma-separated [categories](../guides/ci-gating.md) occur |

## Display

| Flag | Default | |
| --- | --- | --- |
| `--title TEXT` | | title for the HTML and Markdown reports |
| `--theme THEME` | `dark` | HTML report theme: `dark` or `light` |
| `--limit N` | `100` | rows per section in text and Markdown output |
| `--no-color` | off | plain terminal output; `NO_COLOR` and `FORCE_COLOR` are respected too |

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | passed, or nothing in `--fail-on` occurred |
| `1` | a `--fail-on` category occurred |
| `2` | bad usage, or an SBOM that can't be read |
