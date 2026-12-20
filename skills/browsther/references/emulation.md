# Taille de page et émulation

## `resize` : la taille du viewport

```bash
browsther resize 1280x800      # la taille du contenu de la page, en pixels CSS
browsther resize               # montre la taille en cours
browsther resize --reset       # rend la taille d'avant le premier resize
```

Chaque onglet ouvert par browsther a sa propre fenêtre (1280×800 au départ) : changer sa taille ne touche aucune autre session. La taille tient d'un appel à l'autre.

Un onglet ouvert par la page (lien `target=_blank`, `window.open`) partage la fenêtre de celle-ci. Là, `resize` ne touche pas la fenêtre, qui changerait aussi l'autre onglet : il pose la taille sur l'onglet seul, comme l'émulation, et la repose à chaque appel (`per_call: true` en JSON). Elle ne tient donc pas entre deux commandes, comme le reste de l'émulation. De même, `resize --reset` et `emulate --reset` ne rendent pas sa taille à une fenêtre que d'autres onglets ont rejointe depuis le `resize` : ils posent la taille d'origine sur l'onglet seul, et les autres gardent la leur.

## `emulate` : un appareil, un thème, un réseau

Les options s'ajoutent à l'émulation déjà en place ; `--reset` annule tout (taille comprise) avant d'appliquer les autres. Sans option : l'émulation en cours.

| `--device` | Viewport | Ratio | Mobile et tactile |
|---|---|---|---|
| `iphone` | 393×852 | 3 | oui, user-agent Safari iOS |
| `pixel` | 412×915 | 2,625 | oui, user-agent Chrome Android |
| `ipad` | 820×1180 | 2 | oui, user-agent Safari iPadOS |
| `desktop-1440` | 1440×900 | 1 | non |
| `desktop-1920` | 1920×1080 | 1 | non |

```bash
browsther emulate --device iphone --color-scheme dark
browsther emulate --network slow-3g          # slow-3g, fast-3g, 4g, offline
browsther emulate --cpu 4                    # 4 : un téléphone moyen ; 1 : plus de ralentissement
browsther emulate --geo 46.52,6.63           # la permission de géolocalisation est accordée
browsther emulate --user-agent "Mozilla/5.0 …"   # vide : celui de Chrome
browsther emulate --reset
```

**Ce qui tient, ce qui ne tient pas.** Chrome efface l'émulation (ratio, mode mobile, tactile, user-agent, thème, réseau, processeur, position) dès que la connexion qui l'a posée se ferme. La session la garde et browsther la repose au début de chaque appel : les commandes la voient toutes, mais un script de la page qui tourne *entre* deux commandes voit Chrome sans elle. La taille de la fenêtre, elle, tient (sauf dans une fenêtre partagée, voir `resize`).

**Une page sans balise `<meta name="viewport">`** s'affiche en mobile comme sur un vrai téléphone : dézoomée sur 980 px de large. `emulate` le signale (« viewport 980×… ») et `shot` capture bien l'écran du téléphone (1179×2556 pour un iPhone). Si la page devait être responsive, c'est la balise qui manque.

## Recette : capturer en mobile et en desktop

```bash
browsther goto localhost:5173
browsther emulate --device iphone && browsther shot --full -o /chemin/accueil-mobile.png
browsther emulate --reset && browsther resize 1440x900 && browsther shot --full -o /chemin/accueil-desktop.png
```

Puis lire les deux fichiers avec l'outil de lecture d'image. `--max-width` (1568 par défaut) réduit l'image à la capture ; une capture `--full` très haute reste lisible en la découpant par zone avec `--uid`.
