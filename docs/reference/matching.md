---
title: How components are matched
description: How Sbomly pairs components across two SBOMs, and orders versions.
---

# How components are matched

Before Sbomly can say a component was upgraded, it has to decide that a component in the old SBOM and one in the new SBOM are the same package. Getting this wrong turns an upgrade into a removal plus an addition, so the rules are deliberate.

## The key

Components are paired by package URL (purl), **ignoring the version**.

- Qualifiers that only describe the build environment, like `distro` and `repository_url`, are also ignored. Moving to a new base image doesn't report every OS package as removed and re-added.
- `arch`, `classifier` and `type` are kept, because they identify a different artifact.
- PyPI names are normalised as [PEP 503](https://peps.python.org/pep-0503/) describes, so `Foo_Bar` and `foo-bar` pair up.
- Components without a purl fall back to their group and name.

## Several versions of one package

When a package has several versions in both SBOMs, which npm often does, versions present on both sides stay unchanged, and the leftover versions are paired in version order. In the [getting started](../getting-started.md) example, `debug` has 2.6.9 on both sides and 4.3.4 → 4.3.5 is an upgrade.

## Version order

A paired change is an **upgrade** or a **downgrade** when the two versions can be ordered. When they can't, for example two commit SHAs or digests, it's reported as **changed**.

## Mixing formats

The two SBOMs don't need to be the same format: a CycloneDX file can be compared with an SPDX one. Pairing uses the purls both formats record.
