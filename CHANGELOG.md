---
title: "Changelog"
description: "This record covers the documented snapshot, not reconstructed release history."
type: changelog
applies_to: "offline-087d3b53b534"
last_verified: null
---

# Changelog

This record covers the documented snapshot, not reconstructed release history.

## 1.0.2 - 2026-12-27

- [Find papers a member shared](docs/how-to/find-papers.md#find-papers-a-member-shared) with the **Member** filter in **Papers** or by selecting a name under **Shared by** in a paper’s details.

## 1.0.1

### Updated archive

- The December 23 refresh adds 78 paper records, 90 links, 27 threads and 91 messages compared with v1.0.0. The [archive overview](docs/concepts/overview.md) explains how these counts overlap.
- The [compound download guide](docs/how-to/download-compound.md) includes updated counts for the caffeine example.

### Corrected citation

- A supplementary appendix in the December 23 refresh appeared as a separate paper. The PDF remains in **All links**. **Papers** and citation exports keep the original article and omit the false citation. All paper URLs from v1.0.0 remain available.

## 1.0.0 - 2026-12-18

### Added

- [Member modes](docs/how-to/search-members.md) with highlighted messages and navigation between matches.
- [Filtered exports](docs/reference/files.md#exports) from every section, including Markdown conversations.
- [Compound packages](docs/how-to/download-compound.md) with association labels, counts and a dataset fingerprint.

### Changed

- Existing links with a member filter now default to messages by that person. Choose **Threads involving member** for a thread-wide keyword search.
- Conversation exports include original usernames and full threads, sorted by timestamp with original positions retained in JSON and CSV.

### Fixed

- A member search no longer previews someone else’s message. In the default mode, another participant’s words cannot satisfy the selected member’s query.

## 56dbda5 - 2026-12-18

### Snapshot

- [Documentation baseline](docs/concepts/overview.md) for the single-file Member archive. The date identifies the commit, not a numbered release.
