# Connect your AI to ShadowCursor

ShadowCursor is an MCP server. Local clients start it as a program on your computer (stdio); claude.ai and ChatGPT reach it through the web bridge at `https://shadowcursor.com/mcp`.

## Automatic setup (recommended)

Open ShadowCursor. On the Mac, the setup asks for Accessibility and Screen Recording first; Windows has no such switch. Then click **Connect automatically**. ShadowCursor looks for these clients and adds itself to each one it finds:

| Client | Mac | Windows |
| --- | --- | --- |
| Claude Code | `claude mcp add --scope user` | `claude mcp add --scope user` |
| Claude Desktop | `claude_desktop_config.json` | `claude_desktop_config.json` |
| Codex | `~/.codex/config.toml` | `%USERPROFILE%\.codex\config.toml` |
| Cursor | `~/.cursor/mcp.json` | `%USERPROFILE%\.cursor\mcp.json` |
| VS Code | user `mcp.json` | user `mcp.json` |

Only the entry named `shadowcursor` is added or replaced, and the previous version of every changed file is kept as a backup. Start a new session of your agent afterwards so it loads the tools. Clients that are not installed are listed as such; nothing is created for them.

On the Mac, run ShadowCursor from the Applications folder, not from the opened DMG: a read-only disk image cannot give your agent a lasting path to the server.

## Manual setup

For any client that starts MCP servers over stdio, open ShadowCursor and choose **Set up manually** (Windows: **Set up by hand**). The app shows the exact command for this computer. With the default install locations it is:

- **Mac:** `/Applications/ShadowCursor.app/Contents/MacOS/ShadowCursor mcp`
- **Windows:** `%LOCALAPPDATA%\ShadowCursor\shadowcursor.exe mcp`

Use the app's copy if it differs. The entry per client:

**Claude Code** (Terminal):

```sh
claude mcp add --scope user shadowcursor -- /Applications/ShadowCursor.app/Contents/MacOS/ShadowCursor mcp
```

**Codex** (`~/.codex/config.toml`):

```toml
[mcp_servers.shadowcursor]
command = "/Applications/ShadowCursor.app/Contents/MacOS/ShadowCursor"
args = ["mcp"]
```

**Claude Desktop, Cursor, Windsurf, Cline and other clients with an `mcpServers` file:**

```json
{
  "mcpServers": {
    "shadowcursor": {
      "command": "/Applications/ShadowCursor.app/Contents/MacOS/ShadowCursor",
      "args": ["mcp"]
    }
  }
}
```

**VS Code** (user `mcp.json`):

```json
{
  "servers": {
    "shadowcursor": {
      "type": "stdio",
      "command": "/Applications/ShadowCursor.app/Contents/MacOS/ShadowCursor",
      "args": ["mcp"]
    }
  }
}
```

**opencode, Gemini CLI, Zed, GitHub Copilot CLI:** add a local (stdio) server named `shadowcursor` with the command above and the single argument `mcp`, in the format of the client's own MCP settings.

The server needs ShadowCursor's setup to have run once on this computer (permissions on the Mac, trial or license). Every MCP connection is its own agent with its own cursor, keyboard and clipboard, so several clients and sessions can work at the same time.

## Claude and ChatGPT in the browser

See [web-bridge.md](web-bridge.md).

## Claude plugin

The plugin in [plugins/shadowcursor](../plugins/shadowcursor) bundles a skill that teaches Claude the ShadowCursor workflow and a reference to the web connector. In Claude Code:

```
/plugin install shadowcursor --marketplace shadowcursor/shadowcursor
```

In Claude Code, the local connection from the app is faster than the web connector because calls do not leave your computer. If you already connected ShadowCursor locally, the plugin's skill works with that connection as well; you can leave the plugin's web connector unauthenticated or turn it off with `/mcp`.

## Check that it works

In a new session, ask your agent:

> Use ShadowCursor to list my open apps.

It should call `list_apps` and answer with your running apps. If the tools are missing, start a new session; if the agent reports that ShadowCursor is not running, open the app once. More in [troubleshooting.md](troubleshooting.md).
