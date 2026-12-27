---
title: "Download a compound’s papers, links and discussions"
description: "Get the associated records rather than a summary of compound counts."
type: how-to
applies_to: "offline-d4e6193bf1d1"
last_verified: 2026-12-26
---

# Download a compound’s papers, links and discussions

In the Member archive, **Export results** on the Compounds list downloads summary rows. To get the records behind those counts, open the compound first.

**Privacy:** Shared links and conversations can contain original names and personal reports. Deselect those categories if you only need citations.

1. Open **Compounds**, search for **Caffeine** and select it.
2. Choose **Download compound data**. Leave the categories you need checked.
3. Leave **Include additional keyword matches** off for assigned tags only. Turn it on to add text mentions. A mention does not establish that a study tested the compound.
4. Choose **ZIP** for separate files or **JSON** for one structured dataset. Select **Download**.

**Include synonyms** and **Include related forms** use the [compound name rules](find-papers.md#expand-compound-names). They start off independently of the keyword option. With only related forms enabled, the Caffeine package contains 307 paper sources, 346 links and 393 threads. The package counts each matching record once. It retains all citation sources even if you grouped results in Papers.

## Verify the package

Compare the manifest counts with the download dialog. With all categories selected in this snapshot, the tagged package contains 301 papers, 336 links and 305 threads. Enabling keyword matches gives 304 papers, 342 links and 306 threads. Counts overlap across categories.

For a ZIP, open `manifest.json`. For JSON, inspect the manifest at the top of the file. Keep it with your analysis so you can identify the dataset and inclusion rules later.

## Related

[Association rules and package formats](../reference/files.md#compound-packages) · [Export selected citations](export-references.md)
