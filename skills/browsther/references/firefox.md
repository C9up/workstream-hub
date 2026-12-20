# browsther sur Firefox

Firefox se pilote en WebDriver BiDi, avec les mêmes commandes, les mêmes uid et les mêmes sorties que Chrome. À utiliser quand la tâche le demande (« vérifie sous Firefox », un bug propre à Gecko, une comparaison entre navigateurs) ; sinon, Chrome reste le navigateur par défaut.

## Viser Firefox

```bash
browsther --browser firefox goto localhost:5173      # sur chaque appel…
export BROWSTHER_BROWSER=firefox                      # …ou une fois pour tout le shell
browsther --browser-path ~/bin/firefox-nightly goto … # un autre exécutable : Firefox s'il s'appelle firefox
```

- Le premier appel lance Firefox (le flatpak `org.mozilla.firefox` s'il n'y en a pas d'autre) sur un profil propre à browsther, jamais celui de l'utilisateur. `--isolated` et `--headless` marchent comme avec Chrome.
- Chrome et Firefox tournent côte à côte, mais **une session ne suit qu'un navigateur** : en changer lui fait oublier ses onglets et ses uid (les onglets restent ouverts). Pour comparer les deux, une session chacun : `browsther --session ff --browser firefox …` à côté des appels Chrome habituels.
- `browsther --browser firefox status` : version, onglets, page courante.
- Firefox n'accepte qu'un pilote à la fois : un **relais** lancé par browsther tient la connexion tant que Firefox tourne, et garde la console, le réseau et les boîtes de dialogue. `--connect` n'existe pas pour Firefox.

## Ce qui est propre à Chrome

Ces commandes échouent sous Firefox avec « `X` est propre à Chrome » : relance-les avec `--browser chrome`.

| Commande | Pourquoi |
|---|---|
| `trace` | les traces de performance passent par le traceur de Chrome |
| `audit` | Lighthouse n'audite que Chrome |
| `drag` | le glisser-déposer HTML5 passe par l'interception de Chrome |

L'option `--human` (rythme humain) l'est aussi : `click`, `click-at`, `hover`, `fill`, `fill-form`, `type` et `key` échouent avec elle sous Firefox plutôt que de faire des gestes immédiats. Relance sans `--human` (ou avec `BROWSTHER_HUMAN=0`), ou sur Chrome.

## Discrétion

- **`navigator.webdriver` vaut `true`** pour toute page : Firefox le met dès que son agent distant tourne, et aucune préférence ne le retire (essayé sur Firefox 162). Un site qui cherche les robots le verra : sur un tel site, préfère Chrome.
- Le reste ne se voit pas : l'user-agent ne dit pas « headless », les scripts de browsther ne passent pas par les fonctions de la page, et lire la console ne laisse pas de trace. **La console se lit donc sans `--console`** sous Firefox.

## Ce qui diffère

- **`emulate`** : `--device` (taille, densité, user-agent), `--geo`, `--user-agent` et `--network offline`. Échouent avant tout changement : `--color-scheme`, `--cpu`, les autres profils réseau. Un appareil mobile n'a ni le tactile ni la mise en page mobile (la balise viewport est ignorée) : la sortie le dit. `--geo` accorde aussi la géolocalisation à l'origine de la page.
- **L'émulation tient entre deux appels**, et après une navigation (c'est le relais qui la porte) : un script de la page la voit aussi entre deux commandes, contrairement à Chrome.
- **`resize`** ne touche que l'onglet visé, jamais la fenêtre.
- **`permissions`** : seulement `camera`, `geolocation`, `microphone`, `midi`, `notifications`, `persistent-storage`, `screen-wake-lock` (pas de presse-papiers). `permissions reset` les remet à « prompt » pour l'origine de la page, pas pour toutes.
- **`net`** : l'adresse du serveur n'existe pas, et l'initiateur est souvent `other`. Le détail le dit (« non fourni par le navigateur : … ») et le JSON les liste dans `missing` : ne les cherche pas ailleurs.
- **`console`** : une exception s'écrit `Error: …`, sans le « Uncaught » de Chrome ; une promesse rejetée ressemble à une exception.
- **`snapshot`** : mêmes lignes que Chrome, sauf `input type=date`, qui donne `Date "Date"` sans les sous-champs Jour, Mois, Année. Pour la valeur : `eval --arg <uid> '(el) => el.value'`.
- **`upload` sur un bouton** qui ouvre le sélecteur de fichiers : browsther clique et répond au sélecteur ; sur un `input type=file`, il remplit le champ directement.
- **Une boucle infinie** (`while (true) {}`) bloque l'onglet : Firefox ne permet pas d'interrompre un script par BiDi. `eval --timeout` rend la main, mais la page reste figée ; `browsther --browser firefox stop` relance tout.
