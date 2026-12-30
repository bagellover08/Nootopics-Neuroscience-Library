---
title: "Install NooTopics MCP"
description: "Give a local AI assistant read-only access to paper citations and compound profiles."
type: how-to
applies_to: "offline-ca2e740f7035"
last_verified: null
---

# Install NooTopics MCP

[Open Install MCP](https://nootopicslibrary.com/#install-mcp) or choose **Install MCP** beside **About the library** in the offline reader. Select your app. Your browser prepares the download locally, even with the network disconnected.

The Model Context Protocol (MCP) lets your assistant call the library’s search tools directly. The free server runs on your computer and needs no library account, API key or subscription. Your AI app may have its own fees or restrictions. Use a desktop client that can start a local process over standard input and output (stdio). A remote URL field alone cannot run this package.

## Choose how to get updates

Leave **Automatically update library data** checked to follow published releases. The server checks [the release description](https://nootopicslibrary.com/mcp/latest.json) at startup and every 15 minutes while running. A recent successful check can be shared between clients on the same computer. If the data changes, the server downloads a compressed copy, checks its size, SHA-256 and record structure, then uses it for new searches. While offline or during an update, you can search the last usable copy. There is no background service when your client is closed.

For a completely offline installation, clear the checkbox before downloading. That copy uses only its bundled data and skips all network checks. You can still open the original source links yourself.

**Upgrading from v1.5.0?** Replace the old extension or all extracted files once with the new download. Restart the client. Reuse your configuration if the server path stays the same. Later data releases install automatically when enabled. Changes to executable code always require a new installation.

## Claude Desktop

1. Choose **Claude Desktop** and **Download .mcpb**. Keep the file intact.
2. In Claude Desktop, open **Settings → Desktop app** and choose **Manage** beside **Extensions**. Older versions list **Extensions** directly under **Settings**.
3. Open **Advanced settings → Install Extension**, select `nootopics-mcp.mcpb` and review it before installing. This is a custom, unsigned extension. A managed workspace may limit custom extensions. See [Claude’s local extension guide](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop).

## Codex, Claude Code and other local clients

1. Choose your app and **Download ZIP**. Extract `nootopics-mcp.zip` to a folder you will keep. Keep all seven files together. This ZIP is separate from the full offline reader.
2. Use [Node.js LTS](https://nodejs.org/en/download). Open Terminal or PowerShell in the folder containing `server.cjs`. Run `node server.cjs --check`. The bundled data for this release contains 22,135 paper sources, 20,642 provisional publications and 970 compound labels.
3. Follow the instructions for your app. The command shown in the reader uses the current folder. Choosing **Copy** only copies the command. It does not install software or change app settings.

| App | Setup |
|---|---|
| [Codex CLI](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) | Run `codex mcp add nootopics -- node "$PWD/server.cjs"`. |
| [Claude Code](https://code.claude.com/docs/en/mcp) | Run `claude mcp add --scope user --transport stdio nootopics -- node "$PWD/server.cjs"`. This applies to all your projects. |
| T3 Code | Run `node server.cjs --config`. Ask your T3 agent to add a local MCP server named `nootopics` with the printed command and argument. Specify one project or all projects. |
| [VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers) | Run `node server.cjs --vscode`. Merge the printed entry under `servers` into your user MCP configuration. |
| [ChatGPT desktop](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) | Run `node server.cjs --config`. In **Settings → MCP servers**, add a stdio server with the printed command and argument. Restart the app. |
| Other local clients | Run `node server.cjs --config`. Use the printed command and argument in a local server form, or merge the entry under `mcpServers`. Preserve your existing entries. |

The commands using `$PWD` work in macOS and Linux shells and Windows PowerShell. A printed configuration includes your local file paths. Keep it private.

## Try a search

Open a new chat with the tools enabled and ask the following question.

> Use NooTopics to find a randomized trial on caffeine timing and sleep. Link to the original paper and its library record.

Check the [library record](https://nootopicslibrary.com/#view=papers&record=p-qaiXb2pb0jzB8SRo) and the [original paper](https://doi.org/10.1093/sleep/zsae230).

- `search_papers` accepts paper keywords, [search operators and fields](../reference/reader.md#advanced-search), an exact compound tag, publication year or study label. It groups matching sources by publication by default. Set `group_by_publication` to false to see individual sources. Member and channel searches are unavailable.
- `get_paper` retrieves citation details by record ID, source link, DOI, PMID or PMCID. Check the original paper for findings, study design and publication status. The snapshot contains citations only.
- `get_compound` retrieves a label, reviewed chemical identity where available and papers tagged with that label. Tags alone do not establish that a study tested a compound.

## Check the active release

Ask your assistant which `snapshot.release` and `snapshot.updates` the last tool result reported. A result marked `checking` may use the previous release. An `unavailable` result means the last check failed. A `memory-only` update works during this session but could not be saved to disk.

For a ZIP installation, run `node server.cjs --check` in its folder to inspect the local copy without a network request. Run `node server.cjs --refresh` for an immediate check. If you want another running client to pick up new data immediately, restart that client. Launching with `--offline` or setting `NOOTOPICS_OFFLINE=1` temporarily stops connections and retains access to verified cached data.

## Privacy and removal

The package omits community comments, participant lists, conversations and everything in Saved. Your assistant can send queries and results to its model provider. Following a library link can reveal the surrounding public discussion. See [what leaves your browser](../security.md).

Remove the server or extension in your app before deleting its folder. After closing all clients, you can remove `nootopics-mcp/v1` from your user cache directory (macOS `~/Library/Caches`, Windows `%LOCALAPPDATA%`, Linux `$XDG_CACHE_HOME` or `~/.cache`). This leaves the browser’s Saved data alone.
