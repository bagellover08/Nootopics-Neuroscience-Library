---
title: "Why the reader works offline"
description: "These trade-offs follow from the published file. The repository does not record which alternatives its authors considered."
type: explanation
applies_to: "offline-bd4f3bf5776e"
last_verified: null
---

# Why the reader works offline

These trade-offs follow from the published file. The repository does not record which alternatives its authors considered.

## One file instead of a search service

The archive includes the interface and data in 28,892,118 bytes. A downloaded copy needs no server for searches. Every reader receives the full dataset, even when viewing one result. Changing a filter cannot restrict access to the underlying records. Updating the archive requires a new copy.

## Text matching instead of a ranked full-text index

Substring checks can match part of a name or identifier. Each search examines the section in memory. A match is not a measure of scientific relevance. Title hits affect ranking, but study quality does not.

## Sharing a record

The reader looks up a record by an ID derived from its identifying fields. Moving a record to another position in the archive does not change its ID. An edited opening message can change the ID of a thread. The reader only follows reviewed redirects. If a match is ambiguous, it withholds the link.

## Saved papers

A URL gives bookmarks an identity across reordered snapshots. A replacement URL can leave an older bookmark outside the catalog. Private backups retain those entries. Citation exports omit notes so they can serve a different purpose.

## Related

[Data flow](overview.md) · [Storage rules](../reference/files.md#storage) · [Privacy](../security.md)
