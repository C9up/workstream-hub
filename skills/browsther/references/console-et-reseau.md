# Console et réseau

Un appel de browsther ne dure que le temps d'une commande. Pour que la console et le réseau d'une page soient connus entre deux appels, browsther lance seul un **collecteur** en arrière-plan (un par Chrome) dès `goto`, `new` ou `start`. Il garde par onglet les derniers messages et requêtes, et s'arrête quand Chrome se ferme ou après 30 min sans question. Il n'y a rien à gérer.

**La console demande `--console`** (ou `BROWSTHER_CONSOLE=1`). Pour la lire, Chrome doit activer un domaine que la page peut repérer (elle logge un objet piégé et voit qu'on le lit) : browsther ne le fait donc qu'à la demande. Sans l'option, `console` échoue et donne la piste ; avec elle, le collecteur écoute la console jusqu'à son arrêt, et reprend les messages que la page a affichés avant. `--no-stealth` (un site en dev) la lit d'office. Le réseau, lui, se lit toujours sans option.

## `console`

```bash
export BROWSTHER_CONSOLE=1                 # une fois pour le shell, ou --console sur chaque appel
browsther console                          # depuis le dernier chargement de la page courante
browsther console --types error,exception  # log, debug, info, warn, error, exception, issue
browsther console --all                    # aussi les chargements précédents (--since-nav : le défaut)
browsther console --limit 20 --page 2
browsther console 14                       # un message en entier : arguments (objets dépliés) et pile
```

```
6 messages depuis le dernier chargement
13 error     erreur signalée · /console.html:9
14 exception Uncaught Error: exception non attrapée · /console.html:10
```

Les `issue` sont les problèmes que Chrome relève lui-même (cookie refusé, contenu mixte, CORS…).

La liste coupe chaque texte à une ligne (`clipped: true` en JSON) ; `console <id>` le donne en entier, avec les objets dépliés tels qu'ils sont dans la page à ce moment. Une fois la page rechargée, ces objets n'existent plus : le détail montre ceux que le collecteur a dépliés à l'arrivée du message (jusqu'à 64 000 caractères par objet, et le signale), ou, pour un message arrivé pendant que la page était trop occupée pour répondre (et jusqu'à ce qu'elle réponde de nouveau), l'aperçu que Chrome en avait gardé, avec une note qui le dit. Pour `net`, c'est l'URL que la liste coupe ; `net <id>` la donne en entier.

## `net`

```bash
browsther net                               # depuis le dernier chargement
browsther net --status 4xx,5xx,failed       # 2xx, 3xx, 4xx, 5xx, un code (404), failed, pending
browsther net --types fetch,xhr --url /api/
browsther net 9                             # en-têtes, temps, initiateur
browsther net 9 --body                      # le corps de la réponse, écrit dans un fichier
browsther net 9 --body -o reponse.json      # …à cet endroit
browsther net 9 --request-body              # le corps envoyé (POST, PUT…)
```

`--body` et `--request-body` écrivent un fichier (par défaut dans `~/.tmp/browsther/<session>/`, ou là où dit `-o`) et rendent son chemin : lis ce fichier pour voir le corps. Un appel ne donne qu'un des deux corps. L'en-tête de `console` et de `net` rappelle les filtres appliqués.

```
$ browsther net --status 4xx,5xx,failed
2 requêtes depuis le dernier chargement · statut 4xx,5xx,failed · 2 en erreur
 7 GET 404 image 460 o 2 ms /missing.png
10 POST 500 fetch 681 o 1 ms /api/fail
```

Les corps ne passent jamais dans la sortie : un fichier, dont le chemin est rendu. Lis-le ensuite (ou `jq` dessus).

## Recettes

**Trouver pourquoi une page casse.** `goto <url>`, puis `console --types error,exception` et `net --status 4xx,5xx,failed`. Pour une exception, `console <id>` donne la pile ; pour une requête, `net <id> --body` la réponse du serveur.

**Un fetch en échec après une action.** `click <uid>`, puis `net --types fetch,xhr` : la requête est là avec son statut. `net <id> --request-body` montre ce que la page a envoyé.

## Limites

- **Ce qui précède le premier appel de browsther sur un onglet n'est pas connu** (un onglet ouvert à la main, ou un Chrome rejoint par `--connect`) : la sortie le signale, et `goto --reload` recharge la page pour tout voir.
- Avec `--collect demand` (ou `BROWSTHER_COLLECT=demand`), le collecteur ne démarre qu'au premier `console` ou `net`, ou à la première action (`click`, `key`, `type`…) pour garder ouverte une boîte de dialogue qu'elle ouvrirait : les requêtes d'avant sont perdues et les objets des anciens messages s'affichent sans aperçu (`Object`).
- Les tampons sont bornés (les plus anciens partent en premier).
