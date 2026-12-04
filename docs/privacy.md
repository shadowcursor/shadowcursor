# Privacy and permissions

## What runs where

ShadowCursor runs on your computer. Screenshots, element lists and what an agent types go from the app to the agent that asked for them, and nowhere else. An agent sees only the windows it works in.

The app contacts shadowcursor.com for:

- **Trial and subscription:** a device id (a SHA-256 hash of the computer's hardware id, never the raw id), the platform and the app version. A license key once you buy one.
- **Updates:** the signed update feed and the download.
- **Web bridge**, only while you turn it on: calls from Claude or ChatGPT in the browser and their results, passed through in memory and not stored. See [web-bridge.md](web-bridge.md).

There is no analytics, tracking or crash reporting in the app. The website sets no cookies and loads nothing from third-party servers. It counts page visits and downloads per day, page and source (the referring site's name, a `utm_source` value or an AI assistant fetching the page), and stores nothing about the visitor. Payments run through Stripe Checkout; ShadowCursor never sees card data. The full [privacy policy](https://shadowcursor.com/privacy/) covers data collection, use, retention and your rights.

## Permissions on the Mac

- **Accessibility:** to click, type and scroll in apps.
- **Screen Recording:** to see the windows the agent works in. If macOS later asks whether ShadowCursor may bypass the private window picker, choose Allow; the agent needs it to see windows.

You grant both in System Settings > Privacy & Security and can withdraw them there at any time.

## Windows

Windows has no Accessibility or Screen Recording switch, so there is no permission to grant. ShadowCursor needs a signed-in desktop session and does not bypass the Windows sign-in. Apps that run with administrator rights are refused.

## What you stay in control of

- Input goes to the one app and window an agent names. Input to the window you are working in is refused on Windows; on the Mac the agent waits for your pauses in that app.
- Every agent's cursor is drawn on screen with its name, so you see what it is doing.
- Agents are told to ask before sending messages, purchases or other irreversible actions you did not request. That is an instruction to the model, not a technical barrier.

## Prompt injection

Text on screen (a web page, an email, a document) can try to steer an agent into doing something you did not ask for. Give agents tasks you would hand to an assistant, keep them out of apps where a wrong click costs money unless you watch, and read [Is it safe to let an AI agent control your Mac?](https://shadowcursor.com/guides/is-it-safe-to-let-ai-control-your-mac/).
