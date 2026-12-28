---
title: "Install NooTopics MCP"
description: "Give a local AI assistant read-only access to paper citations and compound profiles."
type: how-to
applies_to: "offline-dbdb03277666"
last_verified: null
---

# Install NooTopics MCP

[Open Install MCP](https://nootopicslibrary.com/#install-mcp) or choose **Install MCP** beside **About the library** in the offline reader. Select your app. Your browser prepares the download locally, even with the network disconnected.

The Model Context Protocol (MCP) lets your assistant call the library’s search tools directly. The free server runs on your computer and needs no library account, API key or subscription. Your AI app may have its own fees or restrictions. Use a desktop client that can start a local process over standard input and output (stdio). A remote URL field alone cannot run this package.

## Claude Desktop

1. Choose **Claude Desktop** and **Download .mcpb**. Keep the file intact.
2. In Claude Desktop, open **Settings → Desktop app** and choose **Manage** beside **Extensions**. Older versions list **Extensions** directly under **Settings**.
3. Open **Advanced settings → Install Extension**, select `nootopics-mcp.mcpb` and review it before installing. This is a custom, unsigned extension. A managed workspace may limit custom extensions. See [Claude’s local extension guide](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop).

## Codex, Claude Code and other local clients

1. Choose your app and **Download ZIP**. Extract `nootopics-mcp.zip` to a folder you will keep. Leave the five files together. This ZIP is separate from the full offline reader.
2. Use [Node.js LTS](https://nodejs.org/en/download). Open Terminal or PowerShell in the folder containing `server.cjs`. Run `node server.cjs --check`. For this release, expect 22,135 paper sources, 20,642 provisional publications and 970 compound labels.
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

## Privacy and updates

The package omits community comments, participant lists, conversations and everything in Saved. Your assistant can send queries and results to its model provider. Following a library link can reveal the surrounding public discussion. See [what leaves your browser](../security.md).

The server searches a fixed copy. To update, download from a newer reader and reinstall the extension or replace all extracted files together. Restart the client. If the folder moved or Node changed, run the setup again with the new paths. To uninstall, remove the server or extension in your app before deleting the extracted folder. This leaves the browser’s Saved data alone.
