---
title: "Move your personal library"
description: "Transfer Saved or a single collection between the website, offline files and browser profiles."
type: how-to
applies_to: "offline-2c24c74612ed"
last_verified: null
---

# Move your personal library

Use a private JSON backup to transfer Saved. The website and downloaded copies do not sync. Moving the HTML file alone can leave notes behind.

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
