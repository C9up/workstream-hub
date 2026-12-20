# browsther on Firefox

Firefox is driven through WebDriver BiDi, with the same commands, the same uids and the same outputs as Chrome. Use it when the task asks for it ("check on Firefox", a Gecko-specific bug, a comparison between browsers); otherwise Chrome stays the default browser.

## Targeting Firefox

```bash
browsther --browser firefox goto localhost:5173      # on each call…
export BROWSTHER_BROWSER=firefox                      # …or once for the whole shell
browsther --browser-path ~/bin/firefox-nightly goto … # another executable: Firefox if it is called firefox
```

- The first call starts Firefox (the `org.mozilla.firefox` flatpak if there is no other) on a profile of browsther's own, never the user's. `--isolated` and `--headless` work as with Chrome.
- Chrome and Firefox run side by side, but **a session follows only one browser**: switching makes it forget its tabs and uids (the tabs stay open). To compare the two, one session each: `browsther --session ff --browser firefox …` next to the usual Chrome calls.
- `browsther --browser firefox status`: version, tabs, current page.
- Firefox accepts only one driver at a time: a **relay** started by browsther holds the connection as long as Firefox runs, and keeps the console, the network and dialogs. `--connect` does not exist for Firefox.

## What is Chrome only

These commands fail on Firefox with « `X` est propre à Chrome »: run them again with `--browser chrome`.

| Command | Why |
|---|---|
| `trace` | performance traces go through Chrome's tracer |
| `audit` | Lighthouse only audits Chrome |
| `drag` | HTML5 drag and drop goes through Chrome's interception |

The `--human` option (human pacing) is too: with it, `click`, `click-at`, `hover`, `fill`, `fill-form`, `type` and `key` fail on Firefox rather than making instant gestures. Run them again without `--human` (or with `BROWSTHER_HUMAN=0`), or on Chrome.

## Discretion

- **`navigator.webdriver` is `true`** for every page: Firefox sets it as soon as its remote agent runs, and no preference removes it (tried on Firefox 162). A site that looks for bots will see it: on such a site, prefer Chrome.
- The rest cannot be seen: the user agent does not say "headless", browsther's scripts do not go through the page's functions, and reading the console leaves no trace. **So the console is read without `--console`** on Firefox.

## What differs

- **`emulate`**: `--device` (size, density, user agent), `--geo`, `--user-agent` and `--network offline`. These fail before any change: `--color-scheme`, `--cpu`, the other network profiles. A mobile device has neither touch nor mobile layout (the viewport tag is ignored): the output says so. `--geo` also grants geolocation to the page's origin.
- **Emulation holds between two calls**, and after a navigation (the relay carries it): a page script sees it between two commands too, unlike Chrome.
- **`resize`** touches only the targeted tab, never the window.
- **`permissions`**: only `camera`, `geolocation`, `microphone`, `midi`, `notifications`, `persistent-storage`, `screen-wake-lock` (no clipboard). `permissions reset` puts them back to "prompt" for the page's origin, not for all.
- **`net`**: the server address does not exist, and the initiator is often `other`. The detail says so (« non fourni par le navigateur : … ») and the JSON lists them in `missing`: do not look for them elsewhere.
- **`console`**: an exception reads `Error: …`, without Chrome's "Uncaught"; a rejected promise looks like an exception.
- **`snapshot`**: the same lines as Chrome, except `input type=date`, which gives `Date "Date"` without the Day, Month, Year subfields. For the value: `eval --arg <uid> '(el) => el.value'`.
- **`upload` on a button** that opens the file picker: browsther clicks and answers the picker; on an `input type=file`, it fills the field directly.
- **An infinite loop** (`while (true) {}`) blocks the tab: Firefox does not allow interrupting a script over BiDi. `eval --timeout` returns, but the page stays frozen; `browsther --browser firefox stop` restarts everything.
