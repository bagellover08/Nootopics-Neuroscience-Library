---
title: "Changelog"
description: "This record covers the documented snapshot, not reconstructed release history."
type: changelog
applies_to: "offline-3e446749a2ed"
last_verified: null
---

# Changelog

This record covers the documented snapshot, not reconstructed release history.

## 2.6.0 - 2026-12-29

- Added 19,093 source-reviewed summaries. The collection now contains 19,752 summaries.
- Search summaries by title or identifier and browse results by page. Preprints and article-text evidence are labeled.
- The website fetches summary data when requested. The complete reader includes it for offline use.

## 2.5.0 - 2026-12-29

- Reviewed summaries now contains 659 paper summaries with evidence excerpts and source links.
- The complete reader includes the mobile header layout used on the website.

- Choose **Donate** to open the library’s PayPal donation page in a new tab.

## 2.4.1 - 2026-12-28

- The reader is now called NooTopics Library, reflecting its coverage of the neuroscience, bioscience and anecdotes channels.

## 2.4.0 - 2026-12-28

- Open **Reviewed summaries** to read AI-assisted summaries reviewed against their source abstracts. Expand **Abstract evidence** to see the excerpt behind a claim.
- The first summary covers a randomized crossover trial of cocoa flavanols and caffeine. The summary works offline in the complete reader.

## 2.3.0 - 2026-12-28

- Choose **Find related external papers** in paper details to check for matches outside the archive. This release contains no external papers.
- Archive contents, related paper suggestions and Saved backups are unchanged.

## 2.2.0 - 2026-12-28

- Open a paper and select a title under **Related papers** to explore similar work. Use Back to return.
- Suggestions work offline. Search, Saved backups and the December 23 archive are unchanged.

## 2.0.0 - 2026-12-28

- Open Papers and Topics with a smaller initial download. The website checks each file before using it. Choose **Retry** or **Open complete reader** if a download fails.
- Direct links to community records start both downloads together. Saved waits for the complete record index.
- The December 23 archive, record links, backups and MCP data are unchanged. Use the [offline ZIP](docs/install/index.md) for a self-contained copy.

## 1.6.0 - 2026-12-27

- [Install MCP](docs/how-to/install-mcp.md) once to follow published citation and compound updates. If you installed the v1.5.0 package, replace it once to enable this feature.
- The server checks on startup and every 15 minutes while running. It keeps searching the last verified copy if a check fails. Clear **Automatically update library data** before downloading to stay fully offline.
- Updates contain data only. The reader archive, stable record links and Saved backup format are unchanged.

## 1.5.0 - 2026-12-27

- [Install NooTopics MCP](docs/how-to/install-mcp.md) from the website or the offline reader. Choose a Claude Desktop extension or a ZIP for other local MCP clients.
- Search paper citations, retrieve original sources and look up compounds from an AI assistant. The read-only package excludes member conversations and Saved data.
- The archive, record links and version 2 backup format are unchanged.

## 1.4.1 - 2026-12-27

- [Open the library at nootopicslibrary.com](https://nootopicslibrary.com/). The hosted reader copies record and reply links using the new address.
- [Recover Saved from the old site](docs/how-to/move-saved.md#recover-saved-after-the-domain-change) using a private download and import. The dataset, record IDs and backup format are unchanged.

## 1.4.0 - 2026-12-27

- [Save papers, shared links, compounds, threads, messages and searches](docs/reference/files.md#organizing). Add notes and tags, track reading status and reorder a reading queue.
- [Export a collection or move the whole library](docs/how-to/move-saved.md) between the website and offline copies. Version 2 backups include private annotations. The reader still imports version 1.
- Saved now uses IndexedDB. You can download the old data before upgrading and retry after a storage failure. The archive dataset is unchanged.

## 1.3.0 - 2026-12-27

- [Explore a compound](docs/how-to/download-compound.md#explore-a-profile) by publication year or topic. Use **Has structure** to find six profiles with chemical identifiers and offline drawings.
- [Compound packages](docs/reference/files.md#compound-packages) now include the profile and separate counts for exact tags, expanded tags and additional keyword matches. The saved backup format is unchanged.

## 1.2.0 - 2026-12-27

- [Group matching sources by publication](docs/how-to/find-papers.md#compare-publications-and-sources) and switch between their original records, notes and discussions.
- [Expand compound tags](docs/how-to/find-papers.md#expand-compound-names) using synonyms or related forms. Compound packages record the included names.
- Inspect study evidence, version links and recorded status in paper details. The source catalog and saved backup format are unchanged.
- [Paper and compound downloads](docs/reference/files.md#exports) include new fields. Scripts that read a fixed set of CSV columns should use the headers.

## 1.1.0 - 2026-12-27

- [Copy a link to a record or a specific reply](docs/how-to/trace-discussions.md#share-a-record-or-reply). The reader opens the linked detail and expands a collapsed reply. A missing or ambiguous link shows an explanation.
- [Advanced search](docs/reference/reader.md#advanced-search) supports phrases, AND, OR, exclusions, fields, publication years, first-share dates, identifiers and recorded publication flags. Excerpts highlight the words that matched.
- [Choose several compounds](docs/how-to/find-papers.md#combine-compound-tags) and match any or all of the tags. The same search controls results and downloads.
- The archive data, saved-paper backups and numeric identifiers in exports retain their v1.0.2 formats.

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
