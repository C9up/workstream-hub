# Performance: `trace` and `audit`

## `trace`: a performance trace and its metrics

```bash
browsther trace --reload                  # reloads the page, records 5 s after the load, stops on its own, analyses
browsther trace --reload --auto-stop      # the same, under the MCP tool's name
browsther trace --reload --no-cache       # like a first load
browsther trace --duration 10             # without reloading: 10 s of the page as it lives (animations, timers)
browsther trace start                     # to measure an interaction: start (--reload: while reloading)…
browsther click 1_8                       # …act…
browsther trace stop                      # …stop and analyse
browsther trace --reload -o measure.json
```

```
trace écrite : …/trace-….json (671 Ko, 1.1 s enregistrées) — elle s'ouvre dans le panneau Performance de DevTools
chargement de http://…/ : DOMContentLoaded 12 ms · load 13 ms · FCP 42 ms
LCP  42 ms     bon · texte, p#hero « Le plus grand bloc… »
CLS  0.041     bon · 1 décalage
TBT  131 ms    bon · depuis le FCP, 1 tâche de plus de 50 ms
tâches les plus longues :
    181 ms à 113 ms du chargement · minuteur → blockMainThread (perf.html:24)
```

- **LCP** (thresholds 2.5 s / 4 s), with the element that carries it: optimise it first (image too heavy, font, blocked rendering).
- **CLS** (0.1 / 0.25): layout shifts, grouped in session windows as Chrome does.
- **TBT** (200 / 600 ms): the share of tasks longer than 50 ms after FCP. The longest tasks say what to fix: function, file and line.
- Without `--reload`, there is no load to measure: only CLS and the long tasks count.
- To measure as on a phone: `emulate --device pixel --cpu 4 --network fast-3g` before the trace.

Calls of the same session run one after another: during `trace --duration`, a `click` waits for the trace to end. To measure an interaction, it is therefore `trace start`, the actions, then `trace stop`. One trace at a time. The full file opens in DevTools → Performance → "Load trace…" for the detail the summary does not give.

## `audit`: Lighthouse

```bash
browsther audit                                   # reloads and audits: accessibility, best-practices, seo
browsther audit --categories performance,accessibility --device mobile
browsther audit --mode snapshot                   # the page as it is (after clicks, a login…)
browsther audit -o reports/                       # otherwise: a temporary folder
```

```
scores : Accessibility 42 · Best Practices 100 · SEO 82
6 audits en échec (22 réussis), les 5 qui coûtent le plus :
  ✗ Image elements do not have `[alt]` attributes [image-alt]
      body > img
```

- Lighthouse is not part of browsther: it looks for it on the machine (`BROWSTHER_LIGHTHOUSE`, the `lighthouse` command, `npm -g`, npx's cache). Missing: `npm install -g lighthouse`.
- The full reports are written in JSON and HTML; their paths are in the output. Open the HTML for the user, or read the JSON for the next audits.
- `--mode navigation` (the default) reloads the page: it needs an http(s) URL. `--mode snapshot` does not measure performance (« — non mesuré »); for that, `trace` is faster and more precise.
- An audit takes 6 to 15 s. Lighthouse's emulation goes away at the end: the page gets back its size and the session's emulation.
