---
title: "Check a reader change"
description: "Check the full reader and its documentation against the same archive snapshot."
type: how-to
applies_to: "offline-3ae8205805dd"
last_verified: null
---

# Check a reader change

Check the full reader and its documentation against the same archive snapshot.

## Establish the baseline

Use a clean browser profile and the [Quick Start](quickstart.md). Record the revision and browser version. Compare behavior with the same dataset. A refreshed snapshot can change results without changing search logic.

## Review a change

Check [compound profiles](how-to/download-compound.md#explore-a-profile) offline. Verify that Lithium orotate has its own record, Lithium has no assigned structure and the Caffeine year and topic counts each total 301. Compare both download formats with and without keyword matches.

1. Identify whether the change affects layout, search, saved data or the embedded records. Request the matching generator source before changing generated output.
2. Keep data changes separate from interface changes. Retain asset notices and use synthetic examples for notes or user reports.
3. Compare the 589 keyword hits with 301 tagged papers. Check an empty query, an unmatched query and the last result page.
4. Test the [reading list](tutorials/01-reading-list.md), a version 1 import, a mixed collection export and a rejected result export in the import dialog. Restore a backup in a clean profile and verify a message target, a saved query, a note and the queue order.
5. Check that [author-specific searches](how-to/search-members.md) reject words found only in another person’s replies. Compare the [compound package counts](how-to/download-compound.md) with the manifest.
6. Check a [record and reply link](how-to/trace-discussions.md#share-a-record-or-reply) in a fresh tab. Try Back, Forward and an invalid ID. Cancel navigation with an unsaved test note and verify that it survives.
7. Try an exact phrase and a date range. Compare multi-compound searches in both modes with the exported paper URLs.
8. Test [Install MCP](how-to/install-mcp.md) on the site and offline. Compare both formats with matching update settings. Verify that the bundled data matches the update feed, an offline restart preserves a verified update and a synthetic private note stays out of the package.
9. Include results, affected guides and any unresolved browser differences with the proposed change. Never attach a real backup.

The public snapshot supplies no build, automated test, lint or submission configuration. The docs package contains Markdown pages under `docs/` and a machine-readable inventory under `docs/_meta/`.

## Related

[Safety](security.md) · [Agent guidance](../AGENTS.md)
