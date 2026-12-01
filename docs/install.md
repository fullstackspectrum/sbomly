---
title: Install
description: Install Sbomly with pipx, pip, uvx, Homebrew or Docker.
---

# Install

Sbomly is one Python package with no runtime dependencies. It needs Python 3.10 or later.

## pipx or pip

```bash
pipx install sbomly
# or
pip install sbomly
```

## uvx or pipx run

Run it without installing, for example on a CI system without an action:

```bash
uvx sbomly diff old.json new.json
pipx run sbomly diff old.json new.json
```

## Homebrew

```bash
brew install fullstackspectrum/sbomly/sbomly
```

## Docker

Mount the directory that holds your SBOMs:

```bash
docker run --rm -t -v "$PWD:/data" fullstackspectrum/sbomly diff old.json new.json
```

Tags follow the release: `:1.0.0`, `:1.0`, `:1` and `:latest`.

## GitHub Action

No install needed: the Action installs Sbomly from PyPI on the runner. See [GitHub Action](guides/github-action.md).

## Check it works

```console
$ sbomly --version
sbomly 1.0.0
```
