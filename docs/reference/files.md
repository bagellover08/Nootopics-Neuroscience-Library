---
title: "Saved data and file formats"
description: "The reader distinguishes the archive, browser storage, private backups and citation exports."
type: reference
applies_to: "offline-ca2e740f7035"
last_verified: null
---

# Saved data and file formats

The reader distinguishes the archive, browser storage, private backups and citation exports.

## Archive

`index.html` contains UTF-8 markup, styles, assets, scripts and a JSON block named `dataset`. The paper tuples contain title, URL, identifier, year, journal, source, topic, study type, flags, shares, first share, compounds, authors, publication date, DOI and PMID in order. Flag bits 1 and 2 mark preprint and retraction respectively.

The v3 dataset adds `profiles`, keyed by exact archive label. It retains `research` from v2. It holds citation evidence, source groups, review flags, version links, a study pilot and the compound dictionary. Group positions refer to the paper array in this copy.

The `community` object holds shared links in `rows` and threads in `anec`. Tables include `anecAuthors`, `compoundCats`, `sources`, `channels`, `servers`, `studyTypes`, `subtopics`, `topics` and `compounds`. Links can point to paper positions. Threads contain start, main participant, tags, firsthand marker, doses, routes, durations, previous thread and messages. This internal layout differs from every download below.

A separate `record-index` block maps [record links](../how-to/trace-discussions.md#share-a-record-or-reply) to this snapshot. The numeric row and message positions in downloads are local to that snapshot. Saved records use stable IDs. Paper bookmarks retain the citation URL for recovery.

## Storage

Saved uses the browser’s IndexedDB database `nootopics.reading.v2`. Downloaded files use a separate entry per file path. Browsers may further isolate local files. Each website address has its own storage. Use [the recovery page](../how-to/move-saved.md#recover-saved-after-the-domain-change) to retrieve the old GitHub Pages entry. There is no account or automatic sync. Use [backup and import](../how-to/move-saved.md) to transfer your library.

The theme stays in `localStorage` under `nt.theme`. If no v2 snapshot exists, the reader checks `nt.nootopics.reading.v1`, then the legacy `nt.saved` URL array. **Back up original** lets you save a copy before upgrading. The reader validates the new data and reads it back within a single transaction. It leaves both old keys untouched.

If storage fails, back up changes in the current tab before leaving. **Retry storage** attempts to save them again. If you see **Download original data**, preserve the unreadable file before [troubleshooting](../troubleshooting.md).

## Organizing

Bookmark a paper, shared link or thread from the results. You can also open its details to save it with a note. Use **Save compound** in a profile or **Save message** beside a specific timestamp. Expand a short reply first if needed. An item marked **No unique link** cannot be saved individually.

Use **Save search** after entering a query or choosing filters outside Saved. Selecting the search in Saved runs it on the current copy from the first page, with the original section, filters and sort. A query can return different results in another snapshot.

- Choose **Organize** to edit a **Personal note**, choose collections, enter comma-separated **Tags**, or change **Reading status** to **Unread**, **Reading** or **Read**. Select **Save changes**. Closing a changed form asks whether to discard the edits.
- Check **In reading queue** or choose **Add to queue** in Saved. Open **Reading queue** to change priority with **Move up** and **Move down**. These controls swap consecutive visible items. **Remove from queue** keeps the bookmark. Status and queue membership are independent.
- Choose **All collections** or one named collection. **New collection** adds a name. **Rename** updates memberships. **Delete collection** leaves items and notes intact. Selecting a collection clears the keyword search.
- The filled bookmark removes a saved item. Removing an annotated, tagged, grouped, queued or in-progress item and removing a saved search require confirmation. Removing an item also removes its personal data. A plain unread bookmark can disappear immediately.

## Backups

**Back up** → **Download backup** writes all of Saved. **Export collection** downloads one complete collection. Both are private JSON files, including personal notes and saved queries. **Import** previews the changes before **Merge backup**. Existing nonempty notes and reading statuses take priority. The reader combines tags and memberships and appends new queue entries. Keep the original files to recover skipped versions.

| Field | Version 2 rules |
|---|---|
| `format`, `version` | String `nootopics-saved`, numeric 2 |
| `collections` | Distinct trimmed names of 1–80 UTF-16 units, no ASCII controls below 32. Comparison uses NFC normalization and lowercase. |
| `items` | Unique entries in save order. Each contains `ref`, `note`, `tags`, `status` and `collections`. |
| `ref` | A record `type` and stable `id` for a paper, link, compound, thread or message. A paper keeps its HTTPS `url` even without an ID. A search uses `type` of `search` and a `query` of reader parameters without the leading #, page offset or detail ID. |
| `note` | String of at most 10,000 UTF-16 units |
| `tags` | Distinct names with the same limits as collection names. Commas separate tags in the editor. |
| `status` | `unread`, `reading` or `read` |
| Item `collections` | Distinct names present in the top-level list, with matching spelling |
| `queue` | Ordered, unique item keys. Each is a record ID, a fallback paper URL or `search:` followed by the saved query. |

Version 1 backups use `papers` with a unique `url`, `note` and `collections` per paper. URLs must start with lowercase HTTPS, contain no whitespace and use at most 4,096 UTF-16 units. Imported v1 entries start unread with no tags or queue positions. Missing URLs remain recoverable. The bare legacy URL array is read from browser storage only.

The file and serialized library limit is 16,777,216 bytes. Browser storage can run out sooner.

## Exports

**Export results** follows the current filters and sort in every section. **File format** starts with CSV. **All matching results** is the default unless records are checked. **Current page** covers up to 20 results.

**Select papers** or **Select results** enables checkboxes. **Select page** toggles the current page. **Export selected** opens the dialog with **Selected papers**, **Selected results** or **Selected threads** active. **Cancel selection** or a changed query, section, member mode, collection or filter clears picks. Sorting and paging preserve them.

| Section | Formats | Contents |
|---|---|---|
| Papers and Saved results containing only available papers | CSV, JSON, RIS, BibTeX | Paper metadata as described below |
| Mixed Saved results | CSV, JSON | One row per item with type, stable ID, title and source URL where available. Saved queries and missing URLs are omitted. |
| Mixed Saved results containing available papers | RIS, BibTeX | Only the available papers in the chosen scope. Check the paper count on the export button. |
| Topics | CSV, JSON | Topic and paper count |
| Compounds | CSV, JSON | Name, class, category and record counts, not the underlying records |
| All links | CSV, JSON | Link metadata, associated paper URL, comments, channels, servers and archived sharer names |
| Anecdotes | CSV, JSON, Markdown | Complete threads, including other participants’ replies and original names |

Anecdotes sort messages by timestamp within each thread. CSV has one row per message. JSON nests messages under threads. Both preserve the original zero-based message position, reply attribution and first-hand flags. With the Member picker or a positive `member:` search, `member_match` marks qualifying messages. A thread that matches only a separate OR alternative can have no marked messages. Markdown displays matches with a **Member match** label. The export count refers to threads, not CSV rows.

### Paper formats

- **JSON** contains an array of `title`, `authors`, `journal`, `publication_date`, `doi`, `pmid`, `url`, `study_type`, `topic`, `compounds`, `preprint`, `retracted`, `first_shared` and `shares` fields. Authors and compounds are arrays. Status fields are booleans. Missing bibliographic values can be null.
- Additional JSON fields include `pmcid`, `publication_sources`, `publication_shares`, `matching_sources` and `evidence`. In grouped exports `shares` sums only the matching sources. Other citation fields describe the displayed source. Evidence includes status sources, available retrieval dates, review state and any associated versions. The grouped evidence lists the matching source records.
- Expanded searches include `compound_rule` in JSON and CSV, and an inclusion note in Markdown or citation files. It describes the option and tag matches. Expansion changes tag matching only.
- **CSV** uses that field order with extra evidence encoded as JSON, readable headers by default (**Include column headers**), UTF-8 with byte order mark, quoted cells and semicolon-separated arrays. Formula-like prefixes receive an apostrophe.
- **RIS** and **BibTeX** use journal article types for non-preprints with journals, generic or miscellaneous otherwise. Notes can include status flags and identifiers. BibTeX keys derive from the URL.

Result files exclude personal notes, tags, collections, reading status, queue positions and saved search definitions. Filenames outside Saved can include search terms and filters. A JSON result export cannot restore Saved.

## Compound packages

**Download compound data** in a compound’s detail dialog covers the whole snapshot, independent of the current result page. **Compound information**, **Research papers**, **All links** and **Anecdotes** start checked. At least one is required.

**Include additional keyword matches** starts off. A name substring can match a title, journal, identifier, DOI, URL, comment or message body, ignoring case and accents. The test excludes assigned tags and member names. Unlike a [Papers search](reader.md#sections), it does not split the compound name into separate terms or search all indexed fields.

Version 3 packages add `manifest.associations` for each selected record category. The sum of `exact_tag`, `expanded_tag` and `keyword_only` equals that category’s count. A record with an exact tag takes precedence over an expanded tag. A text hit adds a record only when it has neither tag and the keyword option is on.

**Compound information** includes `profile` with identity status, reviewed names, relationships, available target evidence and exact-tag year and topic counts. Missing years are null. Verified profiles include the PubChem CID, source URL, retrieval date, formula, molecular weight with unit, InChIKey, SMILES and 2D drawing data. Structure atoms use `[label, x, y]` in drawing units with y increasing downward. An empty label denotes carbon. Bonds use two zero-based atom indexes followed by bond order. These drawings omit carbon-bound hydrogens.

Packages retain an `expansion` manifest entry with both switches and the names tested. Each record lists `matched_tags` and `matched_keywords`. Keywords refer to the included names. Leaving keyword expansion off still records text matches on already tagged records.

Each record has an `association`: `tagged` for an assigned label alone, `keyword` for text alone or `both`. The default includes tagged and both. Expanding adds keyword-only records. A record appears once per category. A link and its associated paper can both appear.

- **JSON** contains a manifest and the selected sections. The manifest includes the schema version, UTC export time, SHA-256 of the embedded dataset, association filter, inclusion list and record counts. Compound information reports tagged counts even when the manifest counts include extra matches.
- **ZIP** (default) stores files without compression. The root includes `README.md`, `manifest.json` and optional `compound.json`. Selected record groups have JSON files and, when nonempty, CSV files. Research includes RIS and BibTeX references without association labels. Anecdotes also includes Markdown. IDs refer to this snapshot only.

[Download a compound package](../how-to/download-compound.md) · [Privacy](../security.md)

## Related

[Move your personal library](../how-to/move-saved.md) · [Export references](../how-to/export-references.md) · [Messages](errors.md)
