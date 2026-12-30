---
title: "Troubleshoot the Member archive"
description: "Start with the symptom in your downloaded copy. Protect unsaved notes before reloading."
type: troubleshooting
applies_to: "offline-ca2e740f7035"
last_verified: null
---

# Troubleshoot the Member archive

Start with the symptom in your downloaded copy. Protect unsaved notes before reloading.

## Could not load the papers or the community archive

Choose **Retry** after reconnecting. If the error persists, choose **Open complete reader** to keep the current link and use the self-contained copy on the same site. For offline reading, [extract the full ZIP](install/index.md). Keep your browser storage intact.

## Opening the library… or Could not load the library

Check that the browser opened the raw file, not GitHub’s preview. Check JavaScript permissions and the [file size](install/index.md). Reopen an intact copy. If **Anecdotes** and **All links** are missing, check whether you opened a citations-only edition.

## NooTopics tools are missing

Check that the app supports local stdio servers and that you installed the [MCP package](how-to/install-mcp.md) for your client. Restart the app or open a fresh chat. For ZIP installs, run `node server.cjs --check` in the extracted folder. If a path changed, regenerate the settings. Starting `node server.cjs` alone waits for the client to send a request.

## NooTopics results look out of date

Check the [active release](how-to/install-mcp.md#check-the-active-release). The server follows published releases only. Older packages from v1.5.0 and offline-only installations need a fresh download with automatic updates enabled. If the network is unavailable or verification fails, the prior copy stays searchable. Try again after the next check. Check free space and user cache permissions if the result says `memory-only`.

## No matches

Use **Clear all** and repeat one word in the right section. For member comments use **All links**. For thread messages use **Anecdotes**. In **Saved**, also check the active collection. A keyword match does not require a matching tag.

## Check your search

Close quoted phrases and check the spelling of [field names](reference/reader.md#advanced-search). Use uppercase operators only between complete terms, or select **Treat operators and quotes as plain text**. Confirm that the start of a date range comes before its end.

## A copied link does not open the record

Use a reader from v1.1.0 or later. If the text begins with `#`, [attach the fragment to the reader address](how-to/trace-discussions.md#share-a-record-or-reply). **Record unavailable** can mean the item was removed, its identifying fields changed or the archive could not distinguish it from another item.

## My search shows someone else’s words

Choose **Member** or use the `member:` field. A name typed as an ordinary keyword can match anywhere. In [Messages by member](how-to/search-members.md), one message by that person must satisfy a complete search alternative. Thread modes can match another participant’s words. Downloads preserve everyone’s replies.

## My compound download contains only counts

You exported the Compounds list. Open the compound and select [Download compound data](how-to/download-compound.md). If the button is absent, check the [edition](install/index.md). The earlier reader and citations-only preview lack this action.

## Search unavailable

Choose **Reset search**. Retry the [Quick Start](quickstart.md) in the same file without address parameters. If it still fails, note the browser version and any nonidentifying error text.

## Saved items disappeared or changes are temporary

If this happened after the move to nootopicslibrary.com, [recover Saved from GitHub Pages](how-to/move-saved.md#recover-saved-after-the-domain-change) before clearing any site data.

Return to the original browser profile and file location. Choose **All items** and **All collections** and clear filters. Check **Unavailable** for records missing in this copy.

If storage fails, download a backup before closing the tab. Allow browser storage or free space and select **Retry storage**. An interrupted upgrade leaves the old data in place. If another tab made a change, copy your draft before closing the editor. For unreadable data, choose **Download original data** before attempting recovery. [Import a known good copy](how-to/move-saved.md) in a clean profile.

## Could not read this backup

Choose a JSON file from **Back up** or **Export collection**. Result exports cannot be restored. Compare its size and fields to the [backup schema](reference/files.md#backups). Use an intact copy. Do not post it publicly.

## Still stuck

Send the maintainer the revision, browser version, section and shortest reproducible steps using the caffeine example. Omit real member names, notes and search history. See the [message index](reference/errors.md).
