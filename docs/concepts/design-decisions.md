---
title: "Why the reader works offline"
description: "These trade-offs follow from the published file. The repository does not record which alternatives its authors considered."
type: explanation
applies_to: "offline-b7ddce429401"
last_verified: null
---

# Why the reader works offline

These trade-offs follow from the published file. The repository does not record which alternatives its authors considered.

## One file instead of a search service

The archive includes the interface and data in a single HTML file. A downloaded copy needs no server for searches. The website downloads papers and sharing context first. It fetches the remaining community records when needed and checks both files against the revision named by the page. Changing a filter cannot restrict access to the underlying records. Updating the archive requires a new copy.

## Text matching instead of a ranked full-text index

Substring checks can match part of a name or identifier. Each search examines the section in memory. A match is not a measure of scientific relevance. Title hits affect ranking, but study quality does not.

## Sharing a record

The reader looks up a record by an ID derived from its identifying fields. Moving a record to another position in the archive does not change its ID. An edited opening message can change the ID of a thread. The reader only follows reviewed redirects. If a match is ambiguous, it withholds the link.

## Saved items

Stable IDs distinguish a shared link from the paper it points to and a reply from the whole thread. When an item is missing, the reader preserves the original reference and your note. A saved search stores the query so it can run again after an archive update. Private backups keep those details. Result exports omit them.

## Related

[Data flow](overview.md) · [Storage rules](../reference/files.md#storage) · [Privacy](../security.md)
