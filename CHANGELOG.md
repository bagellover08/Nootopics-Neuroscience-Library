---
title: "Changelog"
description: "This record covers the documented snapshot, not reconstructed release history."
type: changelog
applies_to: "offline-01d78b59462c"
last_verified: null
---

# Changelog

This record covers the documented snapshot, not reconstructed release history.

## Unreleased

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
