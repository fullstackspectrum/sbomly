---
title: Supported formats
description: The SBOM formats and versions Sbomly reads.
---

# Supported formats

| Format | Versions |
| --- | --- |
| CycloneDX JSON | 1.4 to 1.6 tested; older versions usually work |
| SPDX JSON | 2.2, 2.3 |

The two SBOMs can be different formats.

## Not supported yet

CycloneDX XML, SPDX tag-value and SPDX 3.0. Sbomly says so and exits with code `2` rather than guessing.

## What Sbomly reads

| From | Used for |
| --- | --- |
| the document's subject (CycloneDX `metadata.component`, the package an SPDX document describes) | the header: what each SBOM describes; the subject isn't counted as a component |
| each component's purl, or group and name | [matching](matching.md) |
| version | the kind of change |
| licences (SPDX expressions or IDs) | `copyleft` and `license` findings |
| hashes | `hash` findings |
| supplier | `supplier` findings |
| the generating tools and creation time | the reports and JSON |

A component that doesn't record a field simply can't raise the findings that need it.
