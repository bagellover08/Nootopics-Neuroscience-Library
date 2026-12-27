---
title: "Saved data and file formats"
description: "The reader distinguishes the archive, browser storage, private backups and citation exports."
type: reference
applies_to: "offline-90c16057e30c"
last_verified: null
---

# Saved data and file formats

The reader distinguishes the archive, browser storage, private backups and citation exports.

## Archive

`index.html` contains UTF-8 markup, styles, assets, scripts and a JSON block named `dataset`. The paper tuples contain title, URL, identifier, year, journal, source, topic, study type, flags, shares, first share, compounds, authors, publication date, DOI and PMID in order. Flag bits 1 and 2 mark preprint and retraction respectively.

The v3 dataset adds `profiles`, keyed by exact archive label. It retains `research` from v2. It holds citation evidence, source groups, review flags, version links, a study pilot and the compound dictionary. Group positions refer to the paper array in this copy.

The `community` object holds shared links in `rows` and threads in `anec`. Tables include `anecAuthors`, `compoundCats`, `sources`, `channels`, `servers`, `studyTypes`, `subtopics`, `topics` and `compounds`. Links can point to paper positions. Threads contain start, main participant, tags, firsthand marker, doses, routes, durations, previous thread and messages. This internal layout differs from every download below.

A separate `record-index` block maps [record links](../how-to/trace-discussions.md#share-a-record-or-reply) to this snapshot. The numeric row and message positions in downloads are local to that snapshot. Saved papers still use their citation URLs.

## Storage

Browser `localStorage` holds `nt.theme` (dark when set to dark, otherwise light) and `nt.nootopics.reading.v1` (backup schema). Only when the latter is absent does the reader try `nt.saved`, a legacy JSON array of URLs, defaulting to empty. There is no account sync. Failed writes can leave changes only in the current tab. **Download original data** preserves unreadable data when available.

## Organizing

The bookmark toggles **Save paper** and **Remove from saved**. Removing an annotated or grouped paper requires **Remove paper**, deleting its note and memberships. An unannotated, ungrouped bookmark can disappear immediately.

**Organize & add note** or **Organize & edit note** opens membership checkboxes, **New collection (optional)** and **Personal note**. **Save changes** updates the entry. Closing with a changed note can prompt “Discard your unsaved note changes?”

**Collection** defaults to **All saved papers**. **New collection** and **Create collection** add a name. **Rename** updates memberships. **Delete collection** leaves the papers and notes intact. Selecting a collection resets the Saved search.

## Backups

**Back up** → **Download backup** writes a private JSON object dated in UTC. **Import** → **Choose backup** previews changes. **Merge backup** combines collection memberships by URL, retains nonempty local notes and fills blank notes. Conflicting incoming notes are skipped. Links absent from this catalog remain in backups.

| Field | Constraint |
|---|---|
| `format`, `version` | String `nootopics-saved`, numeric 1 |
| `collections` | Array of distinct trimmed names, 1–80 UTF-16 units, no ASCII controls below 32. Comparison uses NFC normalization and lowercase. |
| `papers` | Array of unique entries by exact `url` |
| `url` | Lowercase HTTPS prefix followed by non-whitespace, at most 4,096 UTF-16 units total |
| `note` | String, at most 10,000 UTF-16 units |
| Per-paper `collections` | Array of distinct names present in the top-level list, spelling must match |

File and serialized list checks reject sizes above 16,777,216 bytes. Browser storage can run out sooner. The legacy array is not an import file.

## Exports

**Export results** follows the current filters and sort in every section. **File format** starts with CSV. **All matching results** is the default unless records are checked. **Current page** covers up to 20 results.

**Select papers** or **Select results** enables checkboxes. **Select page** toggles the current page. **Export selected** opens the dialog with **Selected papers**, **Selected results** or **Selected threads** active. **Cancel selection** or a changed query, section, member mode, collection or filter clears picks. Sorting and paging preserve them.

| Section | Formats | Contents |
|---|---|---|
| Papers and Saved | CSV, JSON, RIS, BibTeX | Paper metadata as described below |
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

Result files exclude personal notes and collections. Filenames can include search terms and filters, a page or selection suffix and the local date. A JSON export cannot restore Saved.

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

[Move saved papers](../how-to/move-saved.md) · [Export references](../how-to/export-references.md) · [Messages](errors.md)
