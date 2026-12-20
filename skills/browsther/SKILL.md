---
name: browsther
category: browser
description: Drive Chrome (or Firefox) from the shell with the `browsther` command — open and check a page (a local dev site or a live one), test a UI, click, fill in and submit a form, take mobile or desktop screenshots, read the console and network requests, run JavaScript in the page, measure LCP, CLS and TBT, audit with Lighthouse. Use for any task in a browser, instead of the chrome-devtools and playwright MCP tools.
---

# browsther

`browsther <command>` drives a Chrome through the DevTools protocol. Each call is a short process: it joins the Chrome already running (or starts one, with a window and browsther's persistent profile), acts on the page, then returns. Nothing to start beforehand: the first command takes care of it.

browsther speaks French: its output, errors and help are in French, and the examples below quote them as they appear.

- **The session**: each agent has its own, found on its own (`CLAUDE_CODE_SESSION_ID`, `CODEX_THREAD_ID`; elsewhere the shared `default` session: then pass `--session <name>` or `BROWSTHER_SESSION`). It keeps its current page, its tabs and the uids of the last snapshot. Subagents started in parallel share their parent's session: give each of them `--session <name>` so they do not steal each other's page.
- **Every output ends with the current page**: `page <id> · <title> · <url>`. Read it rather than running `pages` again.
- **A failure** exits with code 1: `erreur : <what is wrong> — <the hint>`. Follow the hint (a new snapshot, a longer `--timeout`, another option) instead of guessing.
- `--json` on any command: `{ok, result, page}`, for a script. A syntax error answers in JSON too (code 2).
- `browsther <command> -h` gives every option of a command.

## The basic move

```bash
browsther goto localhost:5173          # without a scheme: http:// for localhost, https:// otherwise
browsther snapshot                     # the accessibility tree, one line per node, each with a uid
browsther click 1_33                   # act with the uids of the last snapshot
browsther fill 1_4 "Ada"
browsther shot                         # screenshot on disk; then read the file it names
```

The snapshot gives `uid=1_4 textbox "Nom"`, `uid=1_33 button "Envoyer"`… Uids last until the page loads again: **after a navigation, take a new snapshot**. A stale uid is refused (« uid 1_3 inconnu ou périmé »), never applied to another element. The snapshot includes the content of iframes, cross-origin ones too (marked `crossorigin`); an iframe whose tree Chrome does not give is marked `unreadable`, with its `url`. Their uids work like the others, for `click` as for `shot --uid`. Actions (`click`, `fill`, `key`, `type`…) accept `--snapshot` to return the tree afterwards in the same command.

## Commands, from the most used to the rarest

```bash
# Run JavaScript: an expression, statements (the value of the last one) or a function called at once
browsther eval 'document.title'
browsther eval 'async () => (await fetch("/api/me")).status'
browsther eval --arg 1_33 '(el) => getComputedStyle(el).color'      # the element of a uid as parameter
browsther eval -f check.js                                           # multi-line code: a file…
browsther eval - <<'EOF'                                             # …or standard input
const rows = [...document.querySelectorAll("tr")];
rows.length
EOF

# Navigate
browsther goto https://example.com
browsther goto https://example.com --wait networkidle   # or none, domcontentloaded, load (the default)
browsther goto --back                 # or --forward
browsther goto --reload
browsther goto --reload --no-cache

# Screenshots (never the image in the output: a path, dimensions, a size)
browsther shot                        # .png in the session's temporary folder
browsther shot --full -o docs/home.png
browsther shot --uid 1_12 -o button.webp --quality 80

# Tabs: only to keep several pages open at once (see Rules)
browsther new http://localhost:3000/admin     # opens a tab beside the current page, in its window, waits for it to load, makes it the current page
browsther pages                               # → the current page, • the session's other tabs
browsther select 23e6                         # an id from `pages`, or its start
# `goto`, `snapshot`, `click`… always act on the current page: after `new`, that is the new tab
browsther close                               # closes the current page
browsther close 23e6                          # or a tab by its id

# Size and device (details: references/emulation.md)
browsther resize 1280x800
browsther emulate --device iphone
browsther emulate --color-scheme dark --network slow-3g --cpu 4   # options combine
browsther emulate --reset                     # also undoes a `resize`: run the `resize` again after it

# Forms and keyboard
browsther fill 1_20 Switzerland               # select: by value or by label; checkbox: true / false
browsther fill-form 1_4=Ada 1_6=ada@example.com 1_26=true
browsther fill-form --data '{"1_4": "Ada", "1_26": true, "1_9": ["a", "b"]}'   # a JSON object (array: multiple choice)
browsther click 1_29                          # a radio button is checked by a click
browsther type "hello" --uid 1_25 --submit Enter
browsther key Tab Tab Enter                   # or Control+A, Shift+Tab, Escape, ArrowDown…
browsther hover 1_8                           # menus and tooltips
browsther upload 1_31 ./photo.jpg
browsther drag 1_5 1_9
browsther click-at 640 360                    # a point (canvas, map): CSS pixels of an unscaled screenshot
browsther permissions grant clipboard-read clipboard-write   # without a prompt, for the page's origin
browsther permissions                         # their state on the page; `permissions reset` removes them all

# Wait
browsther wait --text "Saved"
browsther wait --text "Saved" --text "Error"  # whichever appears first
browsther wait --selector ".toast"     # the element exists (even hidden)
browsther wait --gone ".spinner"
browsther wait --ms 500
browsther click 1_33 && browsther wait --text "Thanks"   # the effect of a click that does not reload the page

# Console and network, since the last load (details: references/console-and-network.md)
browsther console --console                  # the console needs --console (or BROWSTHER_CONSOLE=1): see Rules
browsther console --console --types error,exception
browsther console --console 14               # one message in full, by its id
browsther net
browsther net --status 4xx,5xx,failed
browsther net 9                              # one request in full, by its id
browsther net 9 --body -o response.json      # the body goes to a file (read it next); --request-body: the one sent

# Performance (details: references/performance.md)
browsther trace --reload                      # LCP, CLS, TBT, long tasks; a trace DevTools can open
browsther audit                               # Lighthouse: scores and failing audits
```

## Rules

- **One tab, reused**: to go to another page, `goto` in the current tab; never `new` just to navigate. `new` is for a page that must stay open beside the current one (compare two pages, an admin page next to the site, a second user): the session's tabs open as tabs of one window. Before `new`, check `pages`: a page already open gets `select`ed, not opened again. Close with `close` the tabs you no longer need.
- **Screenshots**: `shot` writes a file and returns its path. To see the image, read that file with the image-reading tool. The width is reduced to 1568 px by default, the largest a model reads without scaling it down itself (`--max-width 0`: never reduce). To compare mobile and desktop: `emulate --device iphone`, `shot -o m.png`, `emulate --reset`, `shot -o d.png`.
- **After a navigation, a new snapshot.** `click` itself waits for the load the click starts. For a page that loads its data later, `wait --text …` then `snapshot` (or `wait … --snapshot`).
- **Multi-line code: `eval -f` or `eval -` with a heredoc**, never nested quotes on one line. The returned value must be JSON-serialisable: return `el.textContent`, not `el`.
- **Dialogs**: an alert is closed. A confirm or a prompt with no prepared answer **stays open**: the action's output says so, and `browsther dialog accept [--text …]` or `browsther dialog dismiss` answers that dialog, without redoing the action. While it is open, the other commands on the page fail and say so. `browsther dialog` alone shows the open dialog. To answer in advance, run `dialog accept|dismiss` **before** the action, while no dialog is open: the answer is used once. The collector is what keeps the dialog open: with `--collect demand`, the action starts it before its first click or key.
- **Discreet by default**: a page cannot tell that browsther drives Chrome (no `navigator.webdriver`, no `HeadlessChrome`, none of browsther's scripts). Reading the console, however, can be seen: **`console` needs `--console`** (or `BROWSTHER_CONSOLE=1`). Without the option, `console` fails and says why; with it, the messages the page already logged are picked up, and the console stays listened to afterwards. The network (`net`) is always readable without an option.
  - **A site in development** (localhost, staging): `--no-stealth` (or `BROWSTHER_STEALTH=0`) turns every protection off and reads the console by default. Chrome's launch options change only at its next launch: `status` says whether it runs with or without them.
  - **A site that watches the mouse and keyboard** (anti-bot, protected form, invisible captcha): `--human` (or `BROWSTHER_HUMAN=1`). `click`, `hover`, `fill`, `type` and `key` then move the mouse along a curve from its last position, aim at a random point of the element, scroll with the wheel and type key by key: one to two seconds more per action. Chrome only.
- **Console and network** only show the page's last load; `--all` adds the earlier ones. What happened before browsther's first call on a tab is not known: `goto --reload` to see it.
- **Emulation** is set again on each call, not in between: a page script running between two commands sees Chrome without it. The size (`resize`, and a device's size) holds for a tab alone in its window; a tab that shares its window (opened by `new` or by the page) gets its size on its own, set again on each call.
- **Do not close Chrome** (`browsther stop`): other sessions may be using it. Close your tabs with `close`. For a trial that must leave nothing behind: `--isolated` (a throwaway profile, deleted by `stop`) and `--headless`, or `BROWSTHER_ISOLATED=1 BROWSTHER_HEADLESS=1`.
- **Under flatpak**, Chrome does not see the host's folders: `upload` copies the files into its sandbox itself and checks that the page received them whole.
- A Chrome started elsewhere: `--connect http://127.0.0.1:9222`. Another executable (Brave, Chromium, Edge): `--chrome <path>`.
- **Firefox**: `--browser firefox` (or `BROWSTHER_BROWSER=firefox`), only when the task asks for it. Same commands and same outputs, except `trace`, `audit`, `drag` and `--human` (Chrome only), a reduced emulation and permissions, a few missing fields, and a `navigator.webdriver` pages can see: read `references/firefox.md` first.

## Mapping from the chrome-devtools MCP tools

| MCP tool | browsther |
|---|---|
| `evaluate_script` | `eval '<function or expression>'`; `args: [{uid}]` → `--arg <uid>` |
| `navigate_page` | `goto <url>`; `type: back / forward / reload` → `--back`, `--forward`, `--reload`; `ignoreCache` → `--no-cache`; `initScript` → `--init-script <file>` |
| `take_screenshot` | `shot`; `filePath` → `-o` (the extension picks the format); `fullPage` → `--full`; `uid` → `--uid`; `quality` → `--quality` |
| `new_page` | `new <url>`; `background` → `--background` |
| `take_snapshot` | `snapshot`; `verbose` → `--verbose`; `filePath` → `-o` |
| `click` | `click <uid>`; `dblClick` → `--double`; `includeSnapshot` → `--snapshot` |
| `list_pages` / `select_page` / `close_page` | `pages` / `select <id>` / `close [id]` |
| `resize_page` | `resize <width>x<height>` |
| `emulate` | `emulate`; `viewport` → `--device` or `resize`; `colorScheme` → `--color-scheme`; `networkConditions` → `--network`; `cpuThrottlingRate` → `--cpu`; `geolocation` → `--geo lat,lon`; `userAgent` → `--user-agent` |
| `list_console_messages` / `get_console_message` | `console --console` / `console --console <id>` (without `--console`, `console` fails: see Rules); `types` → `--types`; `pageSize` → `--limit`; `pageIdx` → `--page` **plus 1** (the MCP counts from 0, browsther from 1: `pageIdx: 1` = `--page 2`); `includePreservedMessages` → `--all` |
| `list_network_requests` / `get_network_request` | `net` / `net <id>`; `resourceTypes` → `--types`; `pageSize` → `--limit`; `pageIdx` → `--page` plus 1; `includePreservedRequests` → `--all`; bodies → `--body`, `--request-body`, `-o` |
| `fill` / `fill_form` | `fill <uid> <value>` / `fill-form uid=value…` or `--data '{"uid": "value"}'` |
| `type_text` / `press_key` | `type <text>` / `key <key>…` |
| `hover` / `drag` / `upload_file` | `hover <uid>` / `drag <uid> <uid>` / `upload <uid> <file>…` |
| `wait_for` | `wait --text <text>` (repeatable), or `--selector`, `--gone` |
| `handle_dialog` | `dialog accept [--text …]` or `dialog dismiss`: answers the open dialog, or the next one in advance |
| `performance_start_trace` / `performance_stop_trace` | `trace start [--reload]` / `trace stop`; in one call: `trace --reload` |
| `performance_analyze_insight` | no equivalent: `trace` already returns LCP (with its element), CLS, TBT and long tasks; the trace opens in DevTools' Performance panel |
| `lighthouse_audit` | `audit`; `mode` → `--mode navigation / snapshot`; `device` → `--device desktop / mobile`; `outputDirPath` → `-o` |
| `get_css_styles` | `eval --arg <uid> '(el) => getComputedStyle(el).<property>'` |
| `pageId` (on every tool) | the session's current page; another one: `select <id>` first |

No equivalent: `take_heapsnapshot`, `set_logpoints`, `screencast_*`, the extension tools and those that open DevTools.

## Mapping from the playwright MCP tools

Playwright's refs (`ref=e12`) become the uids of browsther's `snapshot`.

| playwright tool | browsther |
|---|---|
| `browser_navigate` / `browser_navigate_back` | `goto <url>` / `goto --back` |
| `browser_resize` | `resize <width>x<height>` |
| `browser_take_screenshot` | `shot`; `fullPage` → `--full`; `ref` → `--uid`; `filename` → `-o` |
| `browser_snapshot` / `browser_find` | `snapshot` (then search its output) |
| `browser_click` / `browser_hover` | `click <uid>` (`doubleClick` → `--double`) / `hover <uid>` |
| `browser_type` / `browser_press_key` | `fill <uid> <text>` or `type <text> --uid <uid>` (`submit` → `--submit Enter`) / `key <key>` |
| `browser_fill_form` / `browser_select_option` | `fill-form uid=value…` / `fill <uid> <option>` |
| `browser_drag` / `browser_drop` / `browser_file_upload` | `drag <uid> <uid>` / `upload <uid> <file>…` |
| `browser_handle_dialog` | `dialog accept [--text …]` or `dialog dismiss` (the open dialog, or the next one) |
| `browser_evaluate` | `eval '<function or expression>'`; `ref` → `--arg <uid>` |
| `browser_console_messages` | `console --console` (`--types error,exception` for errors; without `--console`, `console` fails: see Rules) |
| `browser_network_requests` / `browser_network_request` | `net` / `net <id>` |
| `browser_wait_for` | `wait --text`; `textGone` → `--gone`; `time` → `--ms` |
| `browser_tabs` | `pages`, `new <url>`, `select <id>`, `close [id]` |
| `browser_emulate_media` | `emulate --color-scheme dark` |
| `browser_close` | `close` (the tab; Chrome stays open for the other sessions) |
| `browser_run_code_unsafe` | a sequence of commands in the shell (a loop of `goto`, `click`, `wait --ms`, `shot`); a computation in the page: `eval` of an `async` function; a file to read: the shell, then `fill`; `context.grantPermissions` / `clearPermissions`: `permissions grant <names>` / `permissions reset` |
