---
title: "Move your personal library"
description: "Transfer Saved or a single collection between the website, offline files and browser profiles."
type: how-to
applies_to: "offline-5e1e5bffd356"
last_verified: null
---

# Move your personal library

Use a private JSON backup to transfer Saved. The website and downloaded copies do not sync. Moving the HTML file alone can leave notes behind.

## Recover Saved after the domain change

Browser storage belongs to the address where you used the library. Following a redirect to nootopicslibrary.com does not move notes or bookmarks.

1. On the same device and in the same browser profile you used for the old website, open [Recover your saved items](https://bagellover08.github.io/nootopics-saved-recovery/). Leave the old site’s storage intact.
2. Choose **Download previous backup**. Keep the JSON file private. The recovery page reads the old entry only when you choose the button. It never uploads or deletes the data.
3. [Open Saved on the new site](https://nootopicslibrary.com/#view=saved). Back up any new items first. Choose **Import**, select the file and review the changes.
4. Choose **Merge backup**. Check your notes and collections. If a note conflicts, the destination copy wins. Keep both files.

You can also reach recovery from an empty **Saved** list or from **Import** on the new site. If the old browser data was cleared, use an earlier backup. For downloaded copies, open the original HTML file in its original location and follow the transfer steps below.

## Upgrade from an earlier reader

If you see **Upgrade Saved**, choose **Back up original** first. Check that the file downloaded. Choose **Upgrade Saved** and verify a collection and a note. Your old browser data stays in place. When it is available, **Saved** → **Back up** → **Download previous v1 data** retrieves it again.

If you already have a version 1 backup file, import it directly. You can also open your previous reader in its original location and use its **Back up** command. Older readers cannot import version 2 files.

## Transfer everything

1. In the original browser open **Saved** → **Back up** → **Download backup**. Keep the file private. It contains your saved searches and annotations.
2. Back up the destination too if it has saved items. Transfer the JSON file privately.
3. Open **Saved** → **Import** in the destination and choose the file.
4. Review the added items, unavailable references and conflicting notes or reading statuses. Choose **Merge backup**.
5. Check a note, a collection and the reading queue. Keep both files until you have verified the result.

Import combines tags and memberships, keeps the destination’s nonempty notes and reading statuses, and appends new queue entries. Repeating the import does not duplicate a membership. An unavailable item remains in **Saved** → **Unavailable**. You can still edit its note and back it up for another copy.

## Transfer one collection

Choose the collection, then **Export collection** → **Download collection**. The file includes every item in the collection, even if a filter hides some. It includes those items’ private notes, tags, searches, reading statuses and relative queue order. Other collection memberships are excluded. Restore it through **Import**.

For a bibliography without personal annotations, use [Export results](export-references.md).

## Related

[Backup validation](../reference/files.md#backups) · [Storage warnings](../troubleshooting.md)
