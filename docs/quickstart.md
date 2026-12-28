---
title: "Quick Start"
description: "Find a paper and see where the community discussed it without leaving the archive."
type: quickstart
applies_to: "offline-0e28689c798d"
last_verified: 2026-12-26
---

# Quick Start

Find a paper and see where the community discussed it without leaving the archive.

## Before you begin

Use a browser with JavaScript enabled. No Discord account, token, Python installation or local service is required. These checks use the December 23, 2026 dataset from v1.0.1. The file includes identifiable discussions. [Read the privacy notes](security.md) before sharing a file or screenshot.

## Open the archive

[Extract the reader package](install/index.md) and open **index.html** in your browser. The HTML file contains everything you need to search offline.

Wait for **Opening the library…** to disappear. Look for **Research papers**, **Anecdotes** and **All links**. With a fresh address and no filters, the summary reads **1–20 of 22,135 results**. This identifies the snapshot used here. Other copies may contain different records.

## Find the discussion

1. In **Papers**, type **caffeine** into the search box. The reader updates as you type. With **Relevance** selected, expect **1–20 of 589 results**.
2. Select the first title, beginning “Caffeine and modafinil promote adult neuronal cell proliferation”. The **Record details** dialog opens. The diagonal arrow beside a result would open a different site instead.
3. Check the rest of the title. It says “in rat dentate gyrus”. That detail matters if you are looking for human evidence. The title alone does not tell you whether the methods support a conclusion.
4. Scroll to **Community discussion**. This section shows context from sharing the link. The comments are separate from the paper’s findings.
5. To return to this exact paper, use [Copy link](how-to/trace-discussions.md#share-a-record-or-reply). Select **Close** to return to the matching papers. Select **Clear all** to restore the full list.

## What happened

The [reader](concepts/overview.md) searched a snapshot already in the page. It did not query Discord or a journal database. The [keyword search](reference/reader.md#sections) matched text across several fields. A compound filter asks a different question: which records carry that exact tag?

## Finish

Close the tab when done. These steps create no saved papers or downloads beyond the archive itself. The search can remain in browser history. Keep the HTML file to repeat the search offline.

## Next steps

- [Build a reading list](tutorials/01-reading-list.md)
- [Compare keywords with tags](how-to/find-papers.md)
- [Trace a discussion](how-to/trace-discussions.md)
- [Look up filters and sorting](reference/reader.md)
- [Troubleshoot opening or searching](troubleshooting.md)
