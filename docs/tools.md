# Tools

ShadowCursor exposes 14 MCP tools, the same on the Mac and on Windows and the same through the web bridge. Every tool takes `app` (app name, bundle id or process id from `list_apps`). Most take an optional `window_id`; without it they use the window of the latest state of that app, else its main window.

Every action ends by returning the window's new state, screenshot and accessibility elements, once its effect shows and a loading page has finished. The agent acts on that state directly instead of calling `get_app_state` again. Element indexes are never reused, so several actions sent together can all use indexes from the same state.

## Reading

| Tool | Parameters | What it does |
| --- | --- | --- |
| `list_apps` | none | Lists running apps and their windows. The app marked frontmost is where the user is working. |
| `get_app_state` | `app`, `window_id` | Screenshot of one app window (with its open menus and popovers) plus its accessibility elements with indexes, after a loading page finished. Called before the first action in a window. |

## Acting

| Tool | Parameters | What it does |
| --- | --- | --- |
| `launch_app` | `app`, `open` | Starts an app, or opens a file or URL with it, in the background without bringing it to the front. |
| `click` | `element_index` or `x`/`y`, `mouse_button`, `click_count` (1 to 3), `key` (held modifiers), `duration` (long press), `menu_item` | Clicks an element (preferred) or a screenshot pixel. `menu_item` chooses an item in the menu the click opens, such as a context menu, in the same call. |
| `hover` | `element_index` or `x`/`y` | Moves the agent's cursor over an element or pixel to reveal hover menus or tooltips. Safari pages and many native views react; Chrome and Electron apps show hover effects only for the real mouse. |
| `drag` | `from_x`, `from_y`, `to_x`, `to_y`, `path`, `to_app`, `to_window_id`, `mouse_button`, `key`, `duration` | Presses, moves and releases inside the window: sliders, canvases, selections, reordering, resizing. With `path`, the pointer draws a smooth pen stroke through the given points (signatures, sketches). Selected text in accessible editors can be moved, or copied with alt held. |
| `scroll` | `element_index` or `x`/`y`, `direction`, `pages` | Scrolls at an element, a pixel or the window center, by visible pages. |
| `type_text` | `text` | Types into the focused element. Newlines press Return, tabs press Tab. |
| `press_key` | `key`, `duration` | Presses a key or chord such as `Return`, `Escape`, `cmd+s`, `ctrl+shift+Tab`. Several chords separated by spaces are pressed in order. |
| `set_value` | `element_index`, `value` | Sets an element directly: text of a field, number of a slider or stepper, true or false of a checkbox, radio button or switch, or the option of a pop-up menu, dropdown or combo box. |
| `select_text` | `element_index`, `text`, `prefix`, `suffix`, `selection_type` | Selects text inside an editable element, or puts the caret before or after it. |
| `perform_secondary_action` | `element_index`, `action` | Runs an accessibility action listed for an element, such as ShowMenu, Increment, Decrement, Raise, Cancel, Confirm or Pick. |
| `select_menu_item` | `path` | Chooses an item from the app's menu bar by path, such as `File > Export…` or `Format > Font > Bold`, while the app stays in the background. |
| `paste` | `text` | Inserts plain text at the selection through accessibility, without reading or writing the system clipboard. Needs a field with writable selected text. |

## Titles and hints

Every tool has a `title` (such as "List apps" or "Type text") and MCP annotations, so clients that ask before each action can tell reading from acting:

- **Read-only** (`readOnlyHint: true`, `openWorldHint: false`): `list_apps`, `get_app_state`.
- **Destructive** (`destructiveHint: true`): `click`, `drag`, `type_text`, `press_key`, `set_value`, `paste`, `select_menu_item`, `perform_secondary_action`. A click on Delete or Send, or typing over a selection, can change or remove data in the app.
- **Not destructive, not read-only**: `launch_app`, `hover`, `scroll`, `select_text`.

All tools except the two read-only ones have `openWorldHint: true`, because they act in apps that may reach outside the computer.

## The agent's clipboard

Command-C, X and V and the standard Copy, Cut and Paste menu commands use the agent's private text clipboard when the selection is accessible, and fail when it is not. They never read or change your clipboard. App-specific Copy buttons, custom shortcuts and automatic clipboard writes by an app are not virtualized.

## Browsers

An agent works in a browser window of its own, never in your windows or tabs: it opens one with the browser's New Window menu command, sets the address field and confirms. A background tab of your window cannot be seen or operated, and selecting it would change what you see.

## File dialogs

Open and save dialogs take accessibility input: the agent clicks their elements by index, sets the name field and presses Return or Escape. To open a file, `launch_app` with `open` is simpler than an open dialog.
