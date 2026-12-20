---
name: browsther
category: browser
description: Piloter Chrome (ou Firefox) depuis le shell avec la commande `browsther` — ouvrir et vérifier une page (site local en dev ou en ligne), tester une interface, cliquer, remplir et envoyer un formulaire, capturer l'écran en mobile ou en desktop, lire la console et les requêtes réseau, exécuter du JavaScript dans la page, mesurer LCP, CLS et TBT, auditer avec Lighthouse. Utiliser pour toute tâche dans un navigateur, à la place des outils MCP chrome-devtools et playwright.
---

# browsther

`browsther <commande>` pilote un Chrome par le protocole DevTools. Chaque appel est un processus court : il rejoint le Chrome déjà lancé (ou en lance un, avec une fenêtre et le profil persistant de browsther), agit sur la page, puis rend la main. Rien à démarrer avant : la première commande s'en charge.

- **La session** : chaque agent a la sienne, trouvée seule (`CLAUDE_CODE_SESSION_ID`, `CODEX_THREAD_ID` ; ailleurs, la session `default`, partagée : passe alors `--session <nom>` ou `BROWSTHER_SESSION`). Elle garde sa page courante, ses onglets et les uid du dernier snapshot. Des sous-agents lancés en parallèle partagent la session de leur parent : donne-leur chacun `--session <nom>` pour qu'ils ne se volent pas la page.
- **Chaque sortie finit par la page courante** : `page <id> · <titre> · <url>`. Lis-la plutôt que de relancer `pages`.
- **Un échec** sort en code 1 : `erreur : <ce qui ne va pas> — <la piste>`. Suis la piste (nouveau snapshot, `--timeout` plus long, autre option) au lieu de deviner.
- `--json` sur n'importe quelle commande : `{ok, result, page}`, pour un script. Une erreur de syntaxe aussi y répond en JSON (code 2).
- `browsther <commande> -h` donne toutes les options d'une commande.

## Le geste de base

```bash
browsther goto localhost:5173          # sans schéma : http:// pour localhost, https:// sinon
browsther snapshot                     # l'arbre d'accessibilité, une ligne par nœud, avec un uid
browsther click 1_33                   # agir avec les uid du dernier snapshot
browsther fill 1_4 "Ada"
browsther shot                         # capture sur disque ; lire ensuite le fichier rendu
```

Le snapshot donne `uid=1_4 textbox "Nom"`, `uid=1_33 button "Envoyer"`… Les uid valent jusqu'au prochain chargement de la page : **après une navigation, reprends un snapshot**. Un uid périmé est refusé (« uid 1_3 inconnu ou périmé »), jamais appliqué à un autre élément. Le snapshot comprend le contenu des iframes, celles d'une autre origine comprises (marquées `crossorigin`) ; une iframe dont Chrome ne donne pas l'arbre est marquée `unreadable`, avec son `url`. Leurs uid servent comme les autres, à `click` comme à `shot --uid`. Les actions (`click`, `fill`, `key`, `type`…) acceptent `--snapshot` pour rendre l'arbre d'après dans la même commande.

## Les commandes, des plus utilisées aux plus rares

```bash
# Exécuter du JavaScript : une expression, des instructions (la valeur de la dernière) ou une fonction appelée aussitôt
browsther eval 'document.title'
browsther eval 'async () => (await fetch("/api/me")).status'
browsther eval --arg 1_33 '(el) => getComputedStyle(el).color'      # l'élément d'un uid en paramètre
browsther eval -f check.js                                           # code multiligne : un fichier…
browsther eval - <<'EOF'                                             # …ou l'entrée standard
const rows = [...document.querySelectorAll("tr")];
rows.length
EOF

# Naviguer
browsther goto https://exemple.ch
browsther goto https://exemple.ch --wait networkidle   # ou none, domcontentloaded, load (par défaut)
browsther goto --back                 # ou --forward
browsther goto --reload
browsther goto --reload --no-cache

# Capturer (jamais l'image dans la sortie : un chemin, des dimensions, un poids)
browsther shot                        # .png dans le dossier temporaire de la session
browsther shot --full -o docs/accueil.png
browsther shot --uid 1_12 -o bouton.webp --quality 80

# Onglets
browsther new http://localhost:3000/admin     # ouvre un onglet, attend son chargement, en fait la page courante
browsther pages                               # → la page courante, • les autres onglets de la session
browsther select 23e6                         # un id de `pages`, ou son début
# `goto`, `snapshot`, `click`… agissent toujours sur la page courante : après `new`, c'est le nouvel onglet
browsther close                               # ferme la page courante
browsther close 23e6                          # ou un onglet par son id

# Taille et appareil (détails : references/emulation.md)
browsther resize 1280x800
browsther emulate --device iphone
browsther emulate --color-scheme dark --network slow-3g --cpu 4   # les options se combinent
browsther emulate --reset                     # annule aussi un `resize` : refaire le `resize` après

# Formulaires et clavier
browsther fill 1_20 Suisse                    # liste : par valeur ou par libellé ; case : true / false
browsther fill-form 1_4=Ada 1_6=ada@exemple.ch 1_26=true
browsther fill-form --data '{"1_4": "Ada", "1_26": true, "1_9": ["a", "b"]}'   # un objet JSON (liste : choix multiple)
browsther click 1_29                          # un bouton radio se coche par un clic
browsther type "bonjour" --uid 1_25 --submit Enter
browsther key Tab Tab Enter                   # ou Control+A, Shift+Tab, Escape, ArrowDown…
browsther hover 1_8                           # menus et infobulles
browsther upload 1_31 ./photo.jpg
browsther drag 1_5 1_9
browsther click-at 640 360                    # un point (canvas, carte) : pixels CSS d'une capture non réduite
browsther permissions grant clipboard-read clipboard-write   # sans boîte d'accord, pour l'origine de la page
browsther permissions                         # leur état sur la page ; `permissions reset` les retire toutes

# Attendre
browsther wait --text "Enregistré"
browsther wait --text "Enregistré" --text "Erreur"   # le premier qui apparaît
browsther wait --selector ".toast"     # l'élément existe (même masqué)
browsther wait --gone ".spinner"
browsther wait --ms 500
browsther click 1_33 && browsther wait --text "Merci"   # l'effet d'un clic qui ne recharge pas la page

# Console et réseau, depuis le dernier chargement (détails : references/console-et-reseau.md)
browsther console --console                  # la console demande --console (ou BROWSTHER_CONSOLE=1) : voir Règles
browsther console --console --types error,exception
browsther console --console 14               # le détail d'un message, par son id
browsther net
browsther net --status 4xx,5xx,failed
browsther net 9                              # le détail d'une requête, par son id
browsther net 9 --body -o reponse.json       # le corps va dans un fichier (lis-le ensuite) ; --request-body : celui envoyé

# Performance (détails : references/performance.md)
browsther trace --reload                      # LCP, CLS, TBT, tâches longues ; trace ouvrable dans DevTools
browsther audit                               # Lighthouse : scores et audits en échec
```

## Règles

- **Captures** : `shot` écrit un fichier et rend son chemin. Pour voir l'image, lis ce fichier avec l'outil de lecture d'image. La largeur est réduite à 1568 px par défaut, la plus grande qu'un modèle lit sans réduire lui-même (`--max-width 0` : jamais réduire). Pour comparer mobile et desktop : `emulate --device iphone`, `shot -o m.png`, `emulate --reset`, `shot -o d.png`.
- **Après une navigation, un nouveau snapshot.** `click` attend lui-même le chargement que le clic lance. Pour une page qui charge ses données plus tard, `wait --text …` puis `snapshot` (ou `wait … --snapshot`).
- **Code multiligne : `eval -f` ou `eval -` avec un heredoc**, jamais des guillemets imbriqués sur une ligne. La valeur rendue doit être sérialisable en JSON : rends `el.textContent`, pas `el`.
- **Boîtes de dialogue** : une alert est fermée. Un confirm ou un prompt sans réponse préparée **reste ouvert** : la sortie de l'action le dit, et `browsther dialog accept [--text …]` ou `browsther dialog dismiss` répond à cette boîte-là, sans refaire l'action. Tant qu'elle est ouverte, les autres commandes sur la page échouent et le rappellent. `browsther dialog` seul montre la boîte ouverte. Pour répondre d'avance, lance `dialog accept|dismiss` **avant** l'action quand aucune boîte n'est ouverte : la réponse sert une fois. C'est le collecteur qui garde la boîte ouverte : avec `--collect demand`, l'action le lance avant son premier clic ou sa première touche.
- **Discret par défaut** : une page ne voit pas que browsther pilote Chrome (ni `navigator.webdriver`, ni `HeadlessChrome`, ni les scripts de browsther). Lire la console, en revanche, se voit : **`console` demande `--console`** (ou `BROWSTHER_CONSOLE=1`). Sans l'option, `console` échoue et le dit ; avec elle, les messages déjà affichés par la page sont repris, et la console reste écoutée ensuite. Le réseau (`net`) se lit toujours sans option.
  - **Site en dev** (localhost, préproduction) : `--no-stealth` (ou `BROWSTHER_STEALTH=0`) coupe toutes les protections et lit la console d'office. Les options de lancement de Chrome ne changent qu'à son prochain lancement : `status` dit s'il tourne avec ou sans elles.
  - **Site qui surveille la souris et le clavier** (anti-robot, formulaire protégé, captcha invisible) : `--human` (ou `BROWSTHER_HUMAN=1`). `click`, `hover`, `fill`, `type` et `key` bougent alors la souris en courbe depuis sa dernière position, visent un point au hasard de l'élément, font défiler à la molette et tapent touche par touche : une à deux secondes de plus par action. Propre à Chrome.
- **Console et réseau** ne montrent que le dernier chargement de la page ; `--all` ajoute les précédents. Ce qui s'est passé avant le premier appel de browsther sur un onglet n'est pas connu : `goto --reload` pour le voir.
- **L'émulation** est reposée à chaque appel, pas entre deux : un script de la page qui tourne entre deux commandes voit Chrome sans elle. La taille (`resize`, et celle d'un appareil) tient, elle, sauf pour un onglet ouvert par la page, qui partage sa fenêtre.
- **Ne ferme pas Chrome** (`browsther stop`) : d'autres sessions peuvent l'utiliser. Ferme tes onglets avec `close`. Pour un essai qui ne doit rien laisser : `--isolated` (un profil jetable, supprimé par `stop`) et `--headless`, ou `BROWSTHER_ISOLATED=1 BROWSTHER_HEADLESS=1`.
- **Sous flatpak**, Chrome ne voit pas les dossiers de l'hôte : `upload` copie lui-même les fichiers dans son bac à sable et vérifie que la page les a reçus en entier.
- Un Chrome lancé ailleurs : `--connect http://127.0.0.1:9222`. Un autre exécutable (Brave, Chromium, Edge) : `--chrome <chemin>`.
- **Firefox** : `--browser firefox` (ou `BROWSTHER_BROWSER=firefox`), seulement quand la tâche le demande. Mêmes commandes et mêmes sorties, sauf `trace`, `audit`, `drag` et `--human` (propres à Chrome), une émulation et des permissions réduites, quelques champs absents, et un `navigator.webdriver` visible des pages : lis `references/firefox.md` avant.

## Correspondance avec les outils MCP chrome-devtools

| Outil MCP | browsther |
|---|---|
| `evaluate_script` | `eval '<fonction ou expression>'` ; `args: [{uid}]` → `--arg <uid>` |
| `navigate_page` | `goto <url>` ; `type: back / forward / reload` → `--back`, `--forward`, `--reload` ; `ignoreCache` → `--no-cache` ; `initScript` → `--init-script <fichier>` |
| `take_screenshot` | `shot` ; `filePath` → `-o` (l'extension choisit le format) ; `fullPage` → `--full` ; `uid` → `--uid` ; `quality` → `--quality` |
| `new_page` | `new <url>` ; `background` → `--background` |
| `take_snapshot` | `snapshot` ; `verbose` → `--verbose` ; `filePath` → `-o` |
| `click` | `click <uid>` ; `dblClick` → `--double` ; `includeSnapshot` → `--snapshot` |
| `list_pages` / `select_page` / `close_page` | `pages` / `select <id>` / `close [id]` |
| `resize_page` | `resize <largeur>x<hauteur>` |
| `emulate` | `emulate` ; `viewport` → `--device` ou `resize` ; `colorScheme` → `--color-scheme` ; `networkConditions` → `--network` ; `cpuThrottlingRate` → `--cpu` ; `geolocation` → `--geo lat,lon` ; `userAgent` → `--user-agent` |
| `list_console_messages` / `get_console_message` | `console --console` / `console --console <id>` (sans `--console`, `console` échoue : voir Règles) ; `types` → `--types` ; `pageSize` → `--limit` ; `pageIdx` → `--page` **plus 1** (le MCP compte depuis 0, browsther depuis 1 : `pageIdx: 1` = `--page 2`) ; `includePreservedMessages` → `--all` |
| `list_network_requests` / `get_network_request` | `net` / `net <id>` ; `resourceTypes` → `--types` ; `pageSize` → `--limit` ; `pageIdx` → `--page` plus 1 ; `includePreservedRequests` → `--all` ; corps → `--body`, `--request-body`, `-o` |
| `fill` / `fill_form` | `fill <uid> <valeur>` / `fill-form uid=valeur…` ou `--data '{"uid": "valeur"}'` |
| `type_text` / `press_key` | `type <texte>` / `key <touche>…` |
| `hover` / `drag` / `upload_file` | `hover <uid>` / `drag <uid> <uid>` / `upload <uid> <fichier>…` |
| `wait_for` | `wait --text <texte>` (répétable), ou `--selector`, `--gone` |
| `handle_dialog` | `dialog accept [--text …]` ou `dialog dismiss` : répond à la boîte ouverte, ou d'avance à la prochaine |
| `performance_start_trace` / `performance_stop_trace` | `trace start [--reload]` / `trace stop` ; d'un seul appel : `trace --reload` |
| `performance_analyze_insight` | pas d'équivalent : `trace` rend déjà LCP (avec son élément), CLS, TBT et les tâches longues ; la trace s'ouvre dans le panneau Performance de DevTools |
| `lighthouse_audit` | `audit` ; `mode` → `--mode navigation / snapshot` ; `device` → `--device desktop / mobile` ; `outputDirPath` → `-o` |
| `get_css_styles` | `eval --arg <uid> '(el) => getComputedStyle(el).<propriété>'` |
| `pageId` (sur chaque outil) | la page courante de la session ; une autre : `select <id>` d'abord |

Pas d'équivalent : `take_heapsnapshot`, `set_logpoints`, `screencast_*`, les outils d'extension et ceux qui ouvrent DevTools.

## Correspondance avec les outils MCP playwright

Les refs de playwright (`ref=e12`) deviennent les uid du `snapshot` de browsther.

| Outil playwright | browsther |
|---|---|
| `browser_navigate` / `browser_navigate_back` | `goto <url>` / `goto --back` |
| `browser_resize` | `resize <largeur>x<hauteur>` |
| `browser_take_screenshot` | `shot` ; `fullPage` → `--full` ; `ref` → `--uid` ; `filename` → `-o` |
| `browser_snapshot` / `browser_find` | `snapshot` (puis chercher dans sa sortie) |
| `browser_click` / `browser_hover` | `click <uid>` (`doubleClick` → `--double`) / `hover <uid>` |
| `browser_type` / `browser_press_key` | `fill <uid> <texte>` ou `type <texte> --uid <uid>` (`submit` → `--submit Enter`) / `key <touche>` |
| `browser_fill_form` / `browser_select_option` | `fill-form uid=valeur…` / `fill <uid> <option>` |
| `browser_drag` / `browser_drop` / `browser_file_upload` | `drag <uid> <uid>` / `upload <uid> <fichier>…` |
| `browser_handle_dialog` | `dialog accept [--text …]` ou `dialog dismiss` (la boîte ouverte, ou la prochaine) |
| `browser_evaluate` | `eval '<fonction ou expression>'` ; `ref` → `--arg <uid>` |
| `browser_console_messages` | `console --console` (`--types error,exception` pour les erreurs ; sans `--console`, `console` échoue : voir Règles) |
| `browser_network_requests` / `browser_network_request` | `net` / `net <id>` |
| `browser_wait_for` | `wait --text` ; `textGone` → `--gone` ; `time` → `--ms` |
| `browser_tabs` | `pages`, `new <url>`, `select <id>`, `close [id]` |
| `browser_emulate_media` | `emulate --color-scheme dark` |
| `browser_close` | `close` (l'onglet ; Chrome reste ouvert pour les autres sessions) |
| `browser_run_code_unsafe` | une suite de commandes dans le shell (boucle de `goto`, `click`, `wait --ms`, `shot`) ; un calcul dans la page : `eval` d'une fonction `async` ; un fichier à lire : le shell, puis `fill` ; `context.grantPermissions` / `clearPermissions` : `permissions grant <noms>` / `permissions reset` |
