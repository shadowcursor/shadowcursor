# How ShadowCursor compares

There are several ways to let an AI agent use the apps on your computer. This page compares ShadowCursor with the built-in computer use of Claude and Codex and with open-source drivers, based on each vendor's own documentation as of November 2026. Products change quickly; check the linked sources before you decide.

## Claude computer use

- **Claude Desktop and Cowork** (research preview, macOS and Windows): on macOS it can work in the background while you keep working and generally waits while you type; outside background mode it hides your other windows. Available on Pro, Max and Ultra, and since November 2026 in beta for Team and Enterprise. Source: [code.claude.com/docs/en/desktop](https://code.claude.com/docs/en/desktop), [support.claude.com/en/articles/14128542](https://support.claude.com/en/articles/14128542).
- **Claude Code CLI** (research preview, macOS only): a built-in `computer-use` MCP server. It hides other visible apps while Claude works and restores them after the turn, and only one session at a time can use the computer. Pro, Max or Ultra plan; not with an API key, Bedrock, Vertex or Foundry, and not in `claude -p`. Source: [code.claude.com/docs/en/computer-use](https://code.claude.com/docs/en/computer-use).
- Claude Code applies control tiers per app category: view only for browsers and trading platforms, click only for terminals and IDEs, full control otherwise.

## Codex computer use

- In the Codex and ChatGPT desktop apps on macOS, computer use can run a task in the background. On Windows it runs on the active desktop, takes over foreground input and needs the target app visible. It cannot automate terminal apps, and availability is limited by region. Source: [learn.chatgpt.com/docs/computer-use](https://learn.chatgpt.com/docs/computer-use).

## Open-source drivers

- **Cua Driver** (MIT, cross-platform): background cursors per session, but sessions share keyboard and focus; `clipboard_write` replaces the system clipboard; it can use inactive Chrome tabs. Source: [cua.ai/docs](https://cua.ai/docs).
- **Peekaboo** (MIT, macOS 15): a scriptable CLI and MCP server; some actions need foreground consent, and there is no cursor overlay for targeted background input. Source: [github.com/openclaw/Peekaboo](https://github.com/openclaw/Peekaboo).
- **Windows-MCP** (MIT, Windows): UI Automation based; desktop actions take ownership of the desktop and use the real Windows clipboard. Source: [github.com/CursorTouch/Windows-MCP](https://github.com/CursorTouch/Windows-MCP).
- Many other open-source MCP servers drive the real pointer and keyboard, so you cannot work while they run.

## Where ShadowCursor differs

- **Any MCP client:** Claude Code, Codex CLI, Cursor, VS Code, opencode, Gemini CLI and others, also on Claude Team or Enterprise plans and with API keys, plus claude.ai and ChatGPT in the browser through the web bridge.
- **Several agents at once,** each with its own cursor, keyboard, clipboard and windows.
- **Its own clipboard per agent,** separate from yours and from every other agent's.
- **Windows** (beta) with background windows, in addition to the Mac.
- **Human motion:** curved pointer paths and typing with a human rhythm.

## Where the others are the better choice

- Built-in computer use costs nothing extra if your plan and client include it, and needs no other app.
- Cua Driver and Peekaboo are free, open source and scriptable. Cua Driver runs on more platforms and can use inactive Chrome tabs.
- For web pages only, a browser automation tool such as Playwright MCP is faster and more precise than any computer use.

ShadowCursor's own limits are in the [README](../README.md#limits) and, for Windows, in [windows.md](windows.md).

Longer comparisons: [Claude vs Codex computer use vs ShadowCursor](https://shadowcursor.com/guides/claude-vs-codex-computer-use/), [Cua Driver vs ShadowCursor](https://shadowcursor.com/guides/cua-driver-vs-shadowcursor/), [Peekaboo vs ShadowCursor](https://shadowcursor.com/guides/peekaboo-vs-shadowcursor/).
