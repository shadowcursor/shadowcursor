# Installing TandemClick (for AI agents)

TandemClick is a desktop app, not a package. The MCP server is part of the app, so the user installs the app once and you then add one MCP entry.

## 1. Ask the user to install the app

TandemClick needs macOS 15 or later, or Windows 10 (1903 or later) or 11 (beta). Ask the user to:

1. Download TandemClick from https://tandemclick.com/download/ and install it (Mac: drag it into Applications and open it from there; Windows: extract the ZIP, open `shadowcursorw.exe` and choose Install for me).
2. On the Mac, allow Accessibility and Screen Recording when the setup asks.
3. Start the 7 day trial in the app (no card needed).

Do not continue until the user confirms the app is installed and open. Opening the app and granting permissions are steps only the user can do.

## 2. Add the MCP server

Add a stdio server named `tandemclick`. The program paths still carry the former name ShadowCursor; that is correct. With the default install locations:

- Mac: command `/Applications/ShadowCursor.app/Contents/MacOS/ShadowCursor`, args `["mcp"]`
- Windows: command `%LOCALAPPDATA%\ShadowCursor\shadowcursor.exe` (expand the variable to the full path), args `["mcp"]`

For Cline, in `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "tandemclick": {
      "command": "/Applications/ShadowCursor.app/Contents/MacOS/ShadowCursor",
      "args": ["mcp"]
    }
  }
}
```

If the app is installed elsewhere, the user can copy the exact command from TandemClick > Set up manually. No API key or environment variable is needed.

## 3. Check it

Call `list_apps`. It returns the running apps and their windows. If it reports that TandemClick is not running or a permission is missing, ask the user to open the app and finish its setup.

More: [docs/connect.md](docs/connect.md), [docs/troubleshooting.md](docs/troubleshooting.md).
