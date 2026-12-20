# Page size and emulation

## `resize`: the viewport size

```bash
browsther resize 1280x800      # the size of the page's content, in CSS pixels
browsther resize               # shows the current size
browsther resize --reset       # restores the size from before the first resize
```

Each session has its own window (1280×800 at first), where `new` adds its tabs: changing its size touches no other session. While a tab is alone in that window, `resize` changes the window, and the size holds from one call to the next.

A tab that shares its window — opened by `new` beside the current page, or by the page (a `target=_blank` link, `window.open`) — gets a size of its own. There, `resize` does not touch the window, which would change the other tabs too: it sets the size on that tab alone, like emulation, and sets it again on each call (`per_call: true` in JSON). So it does not hold between two commands, like the rest of the emulation. Likewise, `resize --reset` and `emulate --reset` do not give its size back to a window other tabs have joined since the `resize`: they set the original size on that tab alone, and the others keep theirs.

## `emulate`: a device, a theme, a network

Options add to the emulation already in place; `--reset` cancels everything (size included) before applying the others. Without options: the current emulation.

| `--device` | Viewport | Ratio | Mobile and touch |
|---|---|---|---|
| `iphone` | 393×852 | 3 | yes, iOS Safari user agent |
| `pixel` | 412×915 | 2.625 | yes, Android Chrome user agent |
| `ipad` | 820×1180 | 2 | yes, iPadOS Safari user agent |
| `desktop-1440` | 1440×900 | 1 | no |
| `desktop-1920` | 1920×1080 | 1 | no |

```bash
browsther emulate --device iphone --color-scheme dark
browsther emulate --network slow-3g          # slow-3g, fast-3g, 4g, offline
browsther emulate --cpu 4                    # 4: an average phone; 1: no more throttling
browsther emulate --geo 46.52,6.63           # the geolocation permission is granted
browsther emulate --user-agent "Mozilla/5.0 …"   # empty: Chrome's own
browsther emulate --reset
```

**What holds, what does not.** Chrome clears the emulation (ratio, mobile mode, touch, user agent, theme, network, CPU, position) as soon as the connection that set it closes. The session keeps it and browsther sets it again at the start of each call: every command sees it, but a page script running *between* two commands sees Chrome without it. The window size, however, holds (except in a shared window, see `resize`).

**A page without a `<meta name="viewport">` tag** shows on mobile as on a real phone: zoomed out to 980 px wide. `emulate` says so (« viewport 980×… ») and `shot` does capture the phone's screen (1179×2556 for an iPhone). If the page was meant to be responsive, the tag is what is missing.

## Recipe: screenshots in mobile and desktop

```bash
browsther goto localhost:5173
browsther emulate --device iphone && browsther shot --full -o /path/home-mobile.png
browsther emulate --reset && browsther resize 1440x900 && browsther shot --full -o /path/home-desktop.png
```

Then read both files with the image-reading tool. `--max-width` (1568 by default) reduces the image at capture; a very tall `--full` screenshot stays readable when cut by area with `--uid`.
