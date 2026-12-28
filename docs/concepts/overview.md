---
title: "How the Member archive works"
description: "The reader searches a fixed copy of shared material in the browser."
type: explanation
applies_to: "offline-5e1e5bffd356"
last_verified: null
---

# How the Member archive works

The reader searches a fixed copy of shared material in the browser.

```text
HTML file → embedded data → searchable records → matching rows → result page
                                  ↑                  ↓
                           saved references       result export
                                  ↕
                            private backup
```

The website loads data in two stages. The diagram describes the offline ZIP. At startup the offline reader parses the embedded data, expands table references and builds normalized text for each record. A search scans the active section, applies filters, sorts matches and normally displays 20 rows. An export can include matches beyond that page. A [compound package](../reference/files.md#compound-packages) instead searches the complete snapshot for one compound and records the dataset fingerprint.

Saved keeps record IDs and search parameters in this browser. The reader retrieves titles and messages from the archive when you open Saved. A private backup preserves references and annotations independently of the archive.

## Why counts differ

The December 23, 2026 snapshot contains 22,135 paper URLs, 26,186 shared links, 5,933 threads with 27,022 messages, 970 compounds and 77 topics. Links can point to papers, so adding these counts would double-count material. Multiple URLs can refer to one study. The reader groups the 22,135 citation URLs into 20,642 provisional publications. These include 1,376 groups with more than one URL. The **Through** date comes from the first paper’s first-share timestamp, not an audit of Discord coverage.

## Related

[Design trade-offs](design-decisions.md) · [Reader reference](../reference/reader.md)
