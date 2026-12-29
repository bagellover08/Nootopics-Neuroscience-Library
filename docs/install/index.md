---
title: "Open or update the offline archive"
description: "A browser runs the downloaded Member archive directly."
type: how-to
applies_to: "offline-cfcfd3c0012c"
last_verified: null
---

# Open or update the offline archive

A browser runs the downloaded Member archive directly.

## On the website

Open [the library](https://nootopicslibrary.com/). If loading fails, choose **Retry** or [open the complete reader](https://nootopicslibrary.com/standalone.html). Both use the same browser storage on this site. Saving the homepage alone leaves out the data files. Get the matching offline ZIP from [Releases](https://github.com/bagellover08/Nootopics-Neuroscience-Library/releases) for use without a connection.

## Open a copy

1. If you received a ZIP containing this reader, extract it. Locate **index.html** beside the README. A compound ZIP contains records, not the reader.
2. Check that the v2.4.1 HTML file is 29,710,558 bytes. Open the file in a browser with JavaScript enabled. Saving changes requires IndexedDB and structured cloning.
3. Open **About the library** to confirm it says **Member archive**, then check the [first search result](../quickstart.md). The public repository has no package manifest or build step.

For an exact check, the SHA-256 of this HTML file is `cfcfd3c0012ca43223744140a6ce64e02c563bc1b63ea33d18cb1f488443363b`. The dataset SHA-256 in a [compound download](../how-to/download-compound.md) is `f5a5e8354cb5f09f0a702dcaa73d9e809640b82ee03abef761c9daa0143380ad`.

## Connect an AI assistant

Choose **Install MCP** in the reader for an optional local extension or server ZIP. [Follow the setup guide for your app](../how-to/install-mcp.md). The reader works without this step. The `mcp/` folder in the full reader ZIP contains public update data. Use **Install MCP** to download the runnable package.

## Update or remove

Before moving or replacing the file, [back up Saved](../how-to/move-saved.md). Keep the original until the new file opens and you have checked your notes. Import the backup if needed. Browser storage for local files can vary, so do not rely on moving the file to transfer notes.

To stop using the archive, close the tab. Removing the downloaded file does not request deletion of browser data or separate backup files. Clear stored data only after checking your backup.

## Related

[Storage warnings](../troubleshooting.md) · [Privacy](../security.md)
