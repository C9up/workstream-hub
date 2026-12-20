# Console and network

A browsther call lasts only as long as one command. So that a page's console and network are known between two calls, browsther starts a **collector** in the background on its own (one per Chrome) as soon as `goto`, `new` or `start` runs. It keeps the latest messages and requests per tab, and stops when Chrome closes or after 30 min without a question. There is nothing to manage.

**The console needs `--console`** (or `BROWSTHER_CONSOLE=1`). To read it, Chrome must enable a domain the page can spot (it logs a trapped object and sees that it is being read): browsther therefore does it only on request. Without the option, `console` fails and gives the hint; with it, the collector listens to the console until it stops, and picks up the messages the page logged before. `--no-stealth` (a site in development) reads it by default. The network is always readable without an option.

## `console`

```bash
export BROWSTHER_CONSOLE=1                 # once for the shell, or --console on each call
browsther console                          # since the current page's last load
browsther console --types error,exception  # log, debug, info, warn, error, exception, issue
browsther console --all                    # the earlier loads too (--since-nav: the default)
browsther console --limit 20 --page 2
browsther console 14                       # one message in full: arguments (objects expanded) and stack
```

```
6 messages depuis le dernier chargement
13 error     erreur signalée · /console.html:9
14 exception Uncaught Error: exception non attrapée · /console.html:10
```

`issue` entries are the problems Chrome reports itself (refused cookie, mixed content, CORS…).

The list cuts each text to one line (`clipped: true` in JSON); `console <id>` gives it in full, with objects expanded as they are in the page at that moment. Once the page has reloaded, those objects no longer exist: the detail shows the ones the collector expanded when the message arrived (up to 64,000 characters per object, and it says so), or, for a message that arrived while the page was too busy to answer (and until it answers again), the preview Chrome kept of it, with a note saying so. For `net`, the list cuts the URL; `net <id>` gives it in full.

## `net`

```bash
browsther net                               # since the last load
browsther net --status 4xx,5xx,failed       # 2xx, 3xx, 4xx, 5xx, a code (404), failed, pending
browsther net --types fetch,xhr --url /api/
browsther net 9                             # headers, timing, initiator
browsther net 9 --body                      # the response body, written to a file
browsther net 9 --body -o response.json     # …at that place
browsther net 9 --request-body              # the body sent (POST, PUT…)
```

`--body` and `--request-body` write a file (by default in `~/.tmp/browsther/<session>/`, or where `-o` says) and return its path: read that file to see the body. One call gives only one of the two bodies. The header of `console` and `net` recalls the filters applied.

```
$ browsther net --status 4xx,5xx,failed
2 requêtes depuis le dernier chargement · statut 4xx,5xx,failed · 2 en erreur
 7 GET 404 image 460 o 2 ms /missing.png
10 POST 500 fetch 681 o 1 ms /api/fail
```

Bodies never go through the output: a file, whose path is returned. Read it next (or run `jq` on it).

## Recipes

**Find out why a page breaks.** `goto <url>`, then `console --types error,exception` and `net --status 4xx,5xx,failed`. For an exception, `console <id>` gives the stack; for a request, `net <id> --body` the server's response.

**A failing fetch after an action.** `click <uid>`, then `net --types fetch,xhr`: the request is there with its status. `net <id> --request-body` shows what the page sent.

## Limits

- **What precedes browsther's first call on a tab is not known** (a tab opened by hand, or a Chrome joined with `--connect`): the output says so, and `goto --reload` reloads the page to see everything.
- With `--collect demand` (or `BROWSTHER_COLLECT=demand`), the collector starts only at the first `console` or `net`, or at the first action (`click`, `key`, `type`…) to keep open a dialog it might open: earlier requests are lost and the objects of old messages show without a preview (`Object`).
- The buffers are bounded (the oldest go first).
