# Performance : `trace` et `audit`

## `trace` : une trace de performance et ses métriques

```bash
browsther trace --reload                  # recharge la page, enregistre 5 s après le chargement, s'arrête seul, analyse
browsther trace --reload --auto-stop      # la même chose, avec le nom de l'outil MCP
browsther trace --reload --no-cache       # comme un premier chargement
browsther trace --duration 10             # sans recharger : 10 s de la page telle qu'elle vit (animations, minuteurs)
browsther trace start                     # pour mesurer une interaction : lancer (--reload : en rechargeant)…
browsther click 1_8                       # …agir…
browsther trace stop                      # …arrêter et analyser
browsther trace --reload -o mesure.json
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

- **LCP** (seuils 2,5 s / 4 s), avec l'élément qui le porte : à optimiser en premier (image trop lourde, police, rendu bloqué).
- **CLS** (0,1 / 0,25) : les décalages de mise en page, par fenêtres de session comme Chrome.
- **TBT** (200 / 600 ms) : la part des tâches de plus de 50 ms après le FCP. Les tâches les plus longues disent quoi corriger : fonction, fichier et ligne.
- Sans `--reload`, il n'y a pas de chargement à mesurer : seuls CLS et les tâches longues comptent.
- Pour mesurer comme sur un téléphone : `emulate --device pixel --cpu 4 --network fast-3g` avant la trace.

Les appels d'une même session passent l'un après l'autre : pendant `trace --duration`, un `click` attend la fin de la trace. Pour mesurer une interaction, c'est donc `trace start`, les actions, puis `trace stop`. Une seule trace à la fois. Le fichier complet s'ouvre dans DevTools → Performance → « Load trace… » pour le détail que le résumé ne donne pas.

## `audit` : Lighthouse

```bash
browsther audit                                   # recharge et audite : accessibility, best-practices, seo
browsther audit --categories performance,accessibility --device mobile
browsther audit --mode snapshot                   # la page telle qu'elle est (après des clics, une connexion…)
browsther audit -o rapports/                      # sinon : un dossier temporaire
```

```
scores : Accessibility 42 · Best Practices 100 · SEO 82
6 audits en échec (22 réussis), les 5 qui coûtent le plus :
  ✗ Image elements do not have `[alt]` attributes [image-alt]
      body > img
```

- Lighthouse n'est pas dans browsther : il le cherche sur la machine (`BROWSTHER_LIGHTHOUSE`, la commande `lighthouse`, `npm -g`, le cache de npx). Absent : `npm install -g lighthouse`.
- Les rapports complets sont écrits en JSON et en HTML ; leurs chemins sont dans la sortie. Ouvre le HTML pour l'utilisateur, ou lis le JSON pour les audits suivants.
- `--mode navigation` (par défaut) recharge la page : il lui faut une URL http(s). `--mode snapshot` ne mesure pas la performance (« — non mesuré ») ; pour elle, `trace` est plus rapide et plus précis.
- Un audit prend 6 à 15 s. L'émulation de Lighthouse disparaît à la fin : la page retrouve sa taille et l'émulation de la session.
