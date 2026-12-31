---
title: "Reader controls and search"
description: "The Member archive searches the current section, not the entire file at once."
type: reference
applies_to: "offline-b7ddce429401"
last_verified: null
---

# Reader controls and search

The Member archive searches the current section, not the entire file at once.

## Navigation

**Donate** opens the library’s PayPal donation page in a new tab. It requires an internet connection.

**Skip to results** targets the main area. **About the library** explains scope and labeling. [**Install MCP**](../how-to/install-mcp.md) prepares a local assistant package with paper citations and compounds. **Dark mode** and **Light mode** switch the [stored theme](files.md#storage). **Close**, Escape or a click outside a dialog dismisses it, subject to an unsaved-note prompt.

The slash key focuses **Search library** outside input and select fields when no dialog is open and neither Ctrl nor Meta is down. **Search** submits immediately. Typing normally triggers a search after 320 ms. Input stops at 200 UTF-16 code units.

Plain words match substrings, ignoring case and combining marks. Each word must appear somewhere in the searchable text. **Clear all** resets the section search. **Previous** and **Next** move by 20 records. Switching sections starts a fresh search.

## Advanced search

Type directly in **Search library** or open **Advanced search**. The field shortcuts insert a field name at the cursor. Choose **Apply search** to run the query. Select the active query below the main search box to edit it. From Compounds or Topics, Advanced search searches Research papers. **Clear filters** in this dialog clears its extra filters while keeping the terms. **Treat operators and quotes as plain text** restores whitespace-based matching for literal searches.

| Example | Meaning |
|---|---|
| `"sleep quality"` | Match the phrase in one field or one message. Inside quotes, use `\"` for a double quote and `\\` for a backslash. |
| `caffeine sleep` or `caffeine AND sleep` | Require both words. |
| `caffeine OR tea AND sleep` | Match caffeine, or require tea and sleep together. AND takes precedence over OR. |
| `sleep -mouse` or `sleep NOT mouse` | Exclude matches for mouse. Exclusions apply before AND and OR. |
| `year:2019..2024` | Match publication years 2019 through 2024. |
| `shared:2024-02..2025-01-31` | Match the first known share from February 2024 through January 2025. |
| `shared:2025..` or `year:..2020` | Leave either endpoint open. A single year, month or day can also stand alone for a share date. |
| `compound:Caffeine` | Require the full compound tag. |
| `member:example "sleep quality"` | In Anecdotes, require the named participant and the phrase in one message by default. |
| `author:"Example Researcher"` | Match part of one publication credit. |
| `channel:example` | Match a recorded channel name on a link or a link associated with the paper. |
| `study:review journal:sleep topic:memory` | Match text within the study type, journal and primary topic. |
| `has:doi` | Require a recorded DOI. Other choices are `has:pmid`, `has:pmcid` and `has:identifier`. Use `doi:`, `pmid:` or `pmcid:` (for example, `pmcid:PMC6611468`) with a specific value to match that identifier. |
| `is:preprint` or `is:retracted` | Require a recorded publication flag. A missing flag does not establish publication status. |

Only uppercase AND, OR and NOT act as operators. Ordinary URLs, hyphenated words and DOI punctuation such as parentheses stay intact. Parentheses do not group expressions. Use quotes for field values containing spaces. Dates are inclusive. A record with an unknown date cannot match a range.

**Papers**, **Saved** and **All links** support the publication fields above. Linked records can supply author and identifier metadata. Members match complete recorded names, ignoring case but preserving accents. A member and channel on the same record need not describe the same sharing event. **Anecdotes** supports `member:` and `compound:`. **Topics** and **Compounds** search names only. The archive contains no searchable abstracts.

### External papers

Select **Find related external papers** in a paper’s details to check the separate list included with your edition. This edition includes no external papers. The button works offline and sends no search to another service. It is unavailable for retracted papers.

### Related papers

Open a paper to see up to three suggestions. Select a title to open its record, then use Back to return. A paper may have no close matches. Suggestions use title similarity and shared words. Read each source to check its methods and conclusions. Similar titles can describe different findings. Suggestions work offline and do not use your searches, notes or Saved list.

### Reviewed summaries

Choose **Reviewed summaries** in the sidebar to search 19,752 AI-assisted summaries checked against their sources. On a narrow screen, use the document icon labeled **Reviewed summaries**. Enter a title or identifier in **Find a summary** and use **Previous** and **Next** to page through results. Preprints carry a **Preprint** label.

Expand **Abstract evidence** or **Article evidence** to read the excerpt behind a finding. **Source abstract** or **Source article** opens the material reviewed. Open a matching paper and choose **Load reviewed summary** when the website offers it. The complete reader includes all summaries and their evidence for offline use. Citation searches and exports use archive records.

Highlights mark matching text. An excerpt can show a match in a field missing from the visible title or byline. Result downloads include the underlying data without highlight markup.

## Sections

The first sort listed is the default. For Papers and All links, a nonempty query adds **Relevance** as the default. It counts terms found in the title, retaining input order for ties. **Newest publication** compares publication dates, falling back to year. A year alone follows more precise dates in that year.

| Section | Searchable text | Filters | Sort choices |
|---|---|---|---|
| Papers | Title, URL, identifier, DOI, PMID, journal, primary topic, compounds, authors | Topic, Compound, Study type, Publication year, Member, Author, Journal | Recently shared, Newest publication, Most shared |
| Topics | Topic name | None | A–Z, Most links (counts paper records) |
| Compounds | Compound name | Has structure | A–Z, Most links, Most anecdotes |
| Anecdotes | Messages, participant names, compounds, extracted doses, routes and durations | Compound, Member, First-hand only, Mentions a dose | Newest first, Oldest first, Longest threads (message count) |
| All links | Title, URL, identifier, journal, year, study type, topics, compounds, comment, sharers, channels, servers and source | Topic, Compound, Source, Channel, Server, Study type, Publication year | Recently shared, Newest publication, Most shared |
| Saved | Archive text for saved records, individual reply text for messages, terms and filters for searches. Personal notes are excluded. | Item type, reading status, tag, collection and queue. Choose Paper for the paper filters except Member. | Recently saved, Relevance with a query, Recently shared, Newest publication, Most shared. The queue uses its own order. |

Filters combine by intersection across all alternatives in the query. Most pickers choose one exact value. **Compound** → **Choose several** supports **Match any** and **Match all** for assigned tags. **Topic** tests the primary topic. In **Papers**, [Member](../how-to/find-papers.md#find-papers-a-member-shared) matches a name recorded on any link to that paper. **Author** matches a publication credit. Member, author and journal counts reflect the other filters and keywords. These paper filters and lists over 15 entries have a search box. Enter selects the first match. **Show more** adds up to 60 choices.

In **Anecdotes**, **Member** activates [member modes](#member-modes). **Mentions a dose** always tests the thread. Without a member, **First-hand only** also tests the thread.

## Member modes

In **Anecdotes**, the **Member** picker prioritizes exact name matches. Results count threads, not individual messages.

| Mode | Which threads qualify? | Where must keywords match? |
|---|---|---|
| Messages by member (default) | The selected person wrote a matching message. | One message by that person must satisfy a complete search alternative. |
| Threads started by member | The first archived message is by that person. | Anywhere in the searchable thread, including other replies. |
| Threads involving member | That person participated. | Anywhere in the searchable thread. |

With a member selected, **First-hand only** requires a message flagged first-hand by that person. In message mode it must also contain the search terms. Compound and dose filters still describe the thread.

The preview shows the selected member’s first qualifying message. Opening a thread highlights qualifying messages and scrolls to the first. **Previous match** and **Next match** cycle through multiple hits. In thread modes, highlights indicate the member’s contributions, not necessarily the source of the keywords.

[Search by author](../how-to/search-members.md) · [Conversation exports](files.md#exports)

## Details

Open **Study evidence and status** for study design, species or model, publication status and the available sources. Unknown means the archive lacks a classification. Unverified flags can be incomplete or out of date. Different sources can disagree. The pilot record `pmid:34836235` also includes sample size, population, measured outcomes, funding and access with a citation. Source links require an internet connection.

A topic offers **View papers** and its paper count. A [compound profile](../how-to/download-compound.md#explore-a-profile) links to tagged records and breaks down paper sources by year and topic. **Record details** includes available bibliographic fields, first share, share count, **Related compounds** and linked **Community discussion**. Selecting an author, compound or name under **Shared by** starts a new paper search. **Preprint** and **Retracted** reflect recorded flags only. **Open source** opens an external HTTP or HTTPS address in a new tab.

**View paper** appears on linked records with a paper reference. Threads show timestamps in UTC, replies and **First-hand report** labels. Without a search some short replies collapse. **Read earlier thread** follows a recorded predecessor. **Back to later thread** retraces that path.

## Address

The URL fragment stores search state. The `member` value is a sharer in **Papers** and a participant in **Anecdotes**. Only **Anecdotes** uses `mode` with a selected member. It accepts `messages` (default and fallback), `started` or `involved`. For example, `#view=papers&q=caffeine` opens a keyword search. **view** accepts **papers** (fallback), **topics**, **compounds**, **anecdotes**, **links** and **saved**. **q** defaults to empty. **offset** defaults to zero, clamps to 0–1,000,000 and resets if the page is empty.

Saved uses `sort=added` by default. Collection, queue, item type, tag and status choices stay out of the address. [Organize saved items](files.md#organizing) or [move a collection](../how-to/move-saved.md).

Other **sort** values include **recent**, **relevance**, **year**, **shares** for papers, saved and links; **name**, **links** for topics and compounds, plus **anecdotes** for compounds; **newest**, **oldest**, **longest** for anecdotes. Unsupported choices use the first available sort.

Filter keys are **author**, **journal**, **year**, **study_type**, **topic**, **compound**, **source**, **channel**, **server**, **member**, **firsthand** and **dose**. The last two accept **yes**. Repeat `compound` for multiple tags and add `match=all` to require all of them. The default is any. Advanced controls use `year_from`, `year_to`, `shared_from`, `shared_to`, `has`, `is` and `literal=yes`.

Use `structure=yes` in Compounds to show only labels with a verified 2D structure. Use `grouped=yes` in Papers for [publication groups](../how-to/find-papers.md#compare-publications-and-sources). The flags `synonyms=yes` and `related=yes` enable [compound expansion](../how-to/find-papers.md#expand-compound-names). All three default to off.

The `record` key opens a [specific detail or message](../how-to/trace-discussions.md#share-a-record-or-reply). Back and Forward restore search and detail state. A reviewed correction may redirect an old ID. A missing or ambiguous ID opens an explanation. Collections, selections and personal notes stay out of the address.

## Related

[Find papers](../how-to/find-papers.md) · [Trace discussions](../how-to/trace-discussions.md) · [Saved data](files.md)
