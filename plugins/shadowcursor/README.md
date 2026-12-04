# ShadowCursor plugin

This plugin teaches Claude how to operate desktop apps on your Mac or Windows PC with [ShadowCursor](https://shadowcursor.com/): its own cursor, keyboard and clipboard, in background windows, while you keep working. It contains one skill, `operate-apps`, with the workflow for ShadowCursor's tools, and a reference to ShadowCursor's remote MCP connector at `https://shadowcursor.com/mcp`.

## Install

In Claude Code:

```
/plugin install shadowcursor --marketplace shadowcursor/shadowcursor
```

On claude.ai and in Cowork, add it from the plugin directory once it is listed there.

## What you need

- The ShadowCursor app on your computer: macOS 15 or later, or Windows 10 or 11 (beta). Download it from [shadowcursor.com/download](https://shadowcursor.com/download/). It is a paid app with a 7-day free trial, no card needed; then $12.99 per month or $69.99 per year.
- For claude.ai and Cowork: in the app, open **Claude or ChatGPT online**, turn on web connections and keep the connection code ready. When you connect the plugin's connector, Claude opens a page on shadowcursor.com where you enter that code.
- For Claude Code: the app's **Connect automatically** adds a local connection, which is faster. The skill works with either connection.

## What the plugin runs and sends

- The skill is instructions only; it runs no code.
- The connector sends Claude's tool calls to `https://shadowcursor.com/mcp`, which relays them to the ShadowCursor app on your computer and returns the results (screenshots of the window the agent works in, its accessibility elements, and what was typed). They pass through in memory and are not stored or logged. Stored on the server are a hash of the computer's bridge secret, the registered OAuth clients and hashed tokens with the client name and times.
- Nothing else is fetched or sent.

## Examples

- "Use ShadowCursor to open the calendar and add a meeting tomorrow at 10."
- "Add the invoices from this email to my spreadsheet in Numbers."
- "Fill in the contact form on example.com in a Safari window of your own, then show me before you submit."

## Privacy policy

ShadowCursor's privacy policy is at [shadowcursor.com/privacy](https://shadowcursor.com/privacy/). It covers what the app and the web bridge collect (a hashed device id, platform and app version for the trial and license; the bridge data above), how it is used and stored, third parties (Stripe for payments), retention, and contact.

## Support

[Issues](https://github.com/shadowcursor/shadowcursor/issues) or hello@shadowcursor.com.
