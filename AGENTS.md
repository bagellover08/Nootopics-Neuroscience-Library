---
title: "Public reader maintenance"
description: "These instructions apply to this documentation package and the corresponding public archive, not the private generator workspace."
type: reference
applies_to: "offline-cfcfd3c0012c"
last_verified: null
---

# Public reader maintenance

These instructions apply to this documentation package and the corresponding public archive, not the private generator workspace.

## Scope

The offline ZIP contains a self-contained `index.html`. The website uses a smaller `index.html`, two checksum-named data files and a complete `standalone.html` fallback. Inventory line numbers refer to the offline file. The documentation package adds reader guides and reference pages in `docs/`. Keep the revision, inventory and site map together in `docs/_meta/`. The public baseline has no build, test or lint commands.

## Checks

Preserve the embedded data, asset licenses and backup compatibility. Do not log messages or use personal data in examples. Compare search counts only within a fixed snapshot. Check all internal links and inventory anchors. Update relevant guides with any behavior change.

## Related

[Manual regression checks](docs/contributing.md) · [Privacy](docs/security.md)
