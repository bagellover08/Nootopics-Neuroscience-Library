---
title: "Reader controls and search"
description: "The Member archive searches the current section, not the entire file at once."
type: reference
applies_to: "offline-087d3b53b534"
last_verified: null
---

# Reader controls and search

The Member archive searches the current section, not the entire file at once.

## Navigation

**Skip to results** targets the main area. **About the library** explains scope and labeling. **Dark mode** and **Light mode** switch the [stored theme](files.md#storage). **Close**, Escape or a click outside a dialog dismisses it, subject to an unsaved-note prompt.

The slash key focuses **Search library** outside input and select fields when no dialog is open and neither Ctrl nor Meta is down. **Search** submits immediately. Typing normally triggers a search after 320 ms. Input stops at 200 UTF-16 code units.

Each whitespace-separated term must occur as a substring somewhere in the searchable text. Matching ignores case and combining marks. Quotes and Boolean operators have no special syntax. **Clear all** resets the section search. **Previous** and **Next** move by 20 records. Switching sections starts a fresh search.

## Sections

The first sort listed is the default. For Papers, Saved and All links, a nonempty query adds **Relevance** as the default. It counts terms found in the title, retaining input order for ties. **Newest publication** compares publication dates, falling back to year. A year alone follows more precise dates in that year.

| Section | Searchable text | Filters | Sort choices |
|---|---|---|---|
| Papers | Title, URL, identifier, DOI, PMID, journal, primary topic, compounds, authors | Topic, Compound, Study type, Publication year, Member, Author, Journal | Recently shared, Newest publication, Most shared |
| Topics | Topic name | None | A–Z, Most links (counts paper records) |
| Compounds | Compound name | None | A–Z, Most links, Most anecdotes |
| Anecdotes | Messages, participant names, compounds, extracted doses, routes and durations | Compound, Member, First-hand only, Mentions a dose | Newest first, Oldest first, Longest threads (message count) |
| All links | Title, URL, identifier, journal, year, study type, topics, compounds, comment, sharers, channels, servers and source | Topic, Compound, Source, Channel, Server, Study type, Publication year | Recently shared, Newest publication, Most shared |
| Saved | Same as Papers, excluding notes and collection names | Paper filters except Member, plus the current collection | Same as Papers |

Filters combine by intersection. One exact value applies per field. **Topic** tests the primary topic. In **Papers**, [Member](../how-to/find-papers.md#find-papers-a-member-shared) matches a name recorded on any link to that paper. **Author** matches a publication credit. Member, author and journal counts reflect the other filters and keywords. These paper filters and lists over 15 entries have a search box. Enter selects the first match. **Show more** adds up to 60 choices.

In **Anecdotes**, **Member** activates [member modes](#member-modes). **Mentions a dose** always tests the thread. Without a member, **First-hand only** also tests the thread.

## Member modes

In **Anecdotes**, the **Member** picker prioritizes exact name matches. Results count threads, not individual messages.

| Mode | Which threads qualify? | Where must keywords match? |
|---|---|---|
| Messages by member (default) | The selected person wrote a matching message. | All terms in one message by that person. |
| Threads started by member | The first archived message is by that person. | Anywhere in the searchable thread, including other replies. |
| Threads involving member | That person participated. | Anywhere in the searchable thread. |

With a member selected, **First-hand only** requires a message flagged first-hand by that person. In message mode it must also contain the search terms. Compound and dose filters still describe the thread.

The preview shows the selected member’s first qualifying message. Opening a thread highlights qualifying messages and scrolls to the first. **Previous match** and **Next match** cycle through multiple hits. In thread modes, highlights indicate the member’s contributions, not necessarily the source of the keywords.

[Search by author](../how-to/search-members.md) · [Conversation exports](files.md#exports)

## Details

A topic opens filtered papers. A compound opens counts and shortcuts for nonempty sections. **Record details** includes available bibliographic fields, first share, share count, **Related compounds** and linked **Community discussion**. Selecting an author, compound or name under **Shared by** starts a new paper search. **Preprint** and **Retracted** reflect recorded flags only. **Open source** opens an external HTTP or HTTPS address in a new tab.

**View paper** appears on linked records with a paper reference. Threads show timestamps in UTC, replies and **First-hand report** labels. Without a search some short replies collapse. **Read earlier thread** follows a recorded predecessor. **Back to later thread** retraces that path.

## Address

The URL fragment stores search state. The `member` value is a sharer in **Papers** and a participant in **Anecdotes**. Only **Anecdotes** uses `mode` with a selected member. It accepts `messages` (default and fallback), `started` or `involved`. For example, `#view=papers&q=caffeine` opens a keyword search. **view** accepts **papers** (fallback), **topics**, **compounds**, **anecdotes**, **links** and **saved**. **q** defaults to empty. **offset** defaults to zero, clamps to 0–1,000,000 and resets if the page is empty.

**sort** values by section: **recent**, **relevance**, **year**, **shares** for papers, saved and links; **name**, **links** for topics and compounds, plus **anecdotes** for compounds; **newest**, **oldest**, **longest** for anecdotes. Unsupported choices use the first available sort.

Filter keys are **author**, **journal**, **year**, **study_type**, **topic**, **compound**, **source**, **channel**, **server**, **member**, **firsthand** and **dose**. The last two accept **yes**. Unknown values and unavailable fields are ignored. Collection, selection and open dialogs are absent from the address.

## Related

[Find papers](../how-to/find-papers.md) · [Trace discussions](../how-to/trace-discussions.md) · [Saved data](files.md)
