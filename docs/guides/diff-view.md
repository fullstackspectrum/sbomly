---
title: Diff view
description: Read SBOM changes as a unified diff, in the terminal, the HTML report and PR comments.
---

# Diff view

If you'd rather read changes the way you read code, `-u` prints a unified diff of the two component lists, like `diff -u`, with one line per component sorted like a lockfile.

```console
$ sbomly diff old.cdx.json new.cdx.json -u        # 3 lines of context
$ sbomly diff old.cdx.json new.cdx.json -u -U 0   # changes only
```

![The unified diff in a terminal](../screenshots/terminal-diff.png)

## What a line shows

Each line has the ecosystem, name, version and licence. A digest or supplier is added only where it changed, so a same-version finding still shows up as a `-`/`+` pair:

```diff
-npm       @acme/logger                     1.2.0    MIT  by Acme Inc
+npm       @acme/logger                     1.2.0    MIT  by Acme Holdings Ltd
-npm       axios                            1.6.0    MIT  sha256:aaaaaaaaaaaa
+npm       axios                            1.6.0    MIT  sha256:bbbbbbbbbbbb
+npm       chalk                            5.3.0    MIT
 npm       debug                            2.6.9    MIT
-npm       debug                            4.3.4    MIT
+npm       debug                            4.3.5    MIT
```

The lines come from Sbomly's own comparison, not the raw files. Anything it treats as the same, such as licence terms in a different order or a new `distro` qualifier, stays as context instead of showing up as noise.

## In a terminal, and in a pipe

In a colour terminal the diff gets an old/new line-number gutter, and the words that changed in each `-`/`+` pair are highlighted. When piped, or with `--no-color`, it's a plain unified diff that `patch` and other diff tools accept.

## In the HTML report

The report has the same diff behind a `table` / `diff` toggle, with line numbers and changed words highlighted. Add `#diff` to the report's URL to open it on the diff view.

![The diff view in the HTML report](../screenshots/diff.png)

## In PR comments

With `-u`, the Markdown output also gets a `diff` block, which GitHub colours in comments:

```console
$ sbomly diff old.cdx.json new.cdx.json -u --markdown pr.md
```
