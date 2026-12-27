---
title: "Check a reader change"
description: "Check the full reader and its documentation against the same archive snapshot."
type: how-to
applies_to: "offline-087d3b53b534"
last_verified: null
---

# Check a reader change

Check the full reader and its documentation against the same archive snapshot.

## Establish the baseline

Use a clean browser profile and the [Quick Start](quickstart.md). Record the revision and browser version. Compare behavior with the same dataset. A refreshed snapshot can change results without changing search logic.

## Review a change

1. Identify whether the change affects layout, search, saved data or the embedded records. Request the matching generator source before changing generated output.
2. Keep data changes separate from interface changes. Retain asset notices and use synthetic examples for notes or user reports.
3. Compare the 589 keyword hits with 301 tagged papers. Check an empty query, an unmatched query and the last result page.
4. Test the [reading list](tutorials/01-reading-list.md), a private backup round trip and a rejected result export in the import dialog.
5. Check that [author-specific searches](how-to/search-members.md) reject words found only in another person’s replies. Compare the [compound package counts](how-to/download-compound.md) with the manifest.
6. Include results, affected guides and any unresolved browser differences with the proposed change. Never attach a real backup.

The public snapshot supplies no build, automated test, lint or submission configuration. The docs package contains Markdown pages under `docs/` and a machine-readable inventory under `docs/_meta/`.

## Related

[Safety](security.md) · [Agent guidance](../AGENTS.md)
