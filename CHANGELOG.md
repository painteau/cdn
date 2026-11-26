# Changelog

Toutes les évolutions notables de `cdn` sont documentées ici.

Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/), versionnage
[SemVer](https://semver.org/lang/fr/). La section `[Unreleased]` accumule au fil de l'eau et
est renommée en numéro de version au moment de poser le tag.

Ce fichier est créé le 2026-09-05, après la mise en service : les évolutions antérieures ne sont
pas reconstituées, ce qui serait de la réécriture d'historique plutôt que de la documentation.
L'historique git reste la source de vérité pour ce qui précède.

## [Unreleased]

## [0.8.0] - 2026-11-26

### Ajouté
- **`img/badges/`** : badges officiels des magasins en français, non modifiés (`app-store-fr-noir.svg`,
  `app-store-fr-blanc.svg`, `google-play-fr.png`), avec leurs sources et leurs règles d'usage dans `LISEZMOI.md`.

## [0.7.0] - 2026-11-26

### Ajouté
- **`fonts/appermittent-fonts.css`** pour la vitrine `appermittent.fr` : Cormorant Garamond 300, 400 et 600,
  Sora 400, 500 et 600, URL relatives.
- **Cormorant Garamond Light (300) et Regular (400)** dans `fonts/cormorant-garamond/`, même jeu de 229
  caractères et mêmes fonctions typographiques que le SemiBold déjà servi, signature `wOF2` vérifiée.
- Domaine `cdn.appermittent.fr`.

## [0.6.0] - 2026-11-21

### Modifié
- **Publication sur tag seulement** : Cloudflare Pages publiait le CDN à chaque push sur `main`. La
  publication automatique est coupée côté Cloudflare, et `.github/workflows/deploy.yml` (transcrit de
  `oyant-web`) la déclenche sur un tag `vX.Y.Z` ou à la main, refuse un tag qui n'est pas la pointe de
  `main`, attend la fin du déploiement et compare le `CHANGELOG.md` servi à celui du commit publié.
- La synchro GitLab ne part plus que sur un push de `main` : lancée aussi par chaque tag, elle échouait
  (« src refspec main does not match any »).

### Retiré
- `static.yml` et la copie GitHub Pages (`painteau.github.io/cdn`) : elle ne servait aucun domaine, et
  son déploiement échouait au tag v0.5.0.

## [0.5.0] - 2026-11-21

### Ajouté
- **`fonts/magic-osc-fonts.css`** : feuille du site vitrine de Magic OSC, Antonio (titres), Archivo (texte
  courant) et IBM Plex Mono (messages OSC), quatre fichiers déjà présents dans le dépôt. Aucune des trois n'a
  l'espace fine insécable ni le hangeul, ce que la feuille rappelle en tête.

### Modifié
- `.gitignore` : toute variante `.env.*` est ignorée, sauf `.env.example`. Une copie de sauvegarde `.env.bak-*` porte les mêmes secrets que `.env` (règle de parc du 2026-11-03).

## [0.4.0] - 2026-10-22

### Ajouté

- **`fonts/cartulaire-fonts.css`** : feuille du site vitrine de Cartulaire, Nordwand Mono (titres,
  cotes, chiffres), Archivo (texte courant) et JetBrains Mono en repli des glyphes que Nordwand n'a
  pas (guillemets français, espaces fines, Œ). 12 blocs extraits par script des feuilles
  existantes, les 12 fichiers référencés vérifiés présents.

## [0.3.0] - 2026-10-20

### Ajouté

- **`fonts/nordwand-mono.css`** et **`fonts/nordwand-mono/`** : Nordwand Mono 1.3.1
  (`tywr/Nordwand-Mono`, licence OFL jointe), 14 styles woff2 de la release officielle, de Thin à
  Bold, droit et italique. Feuille générée par script, les 14 fichiers référencés vérifiés présents.
  ⚠️ **Couverture du français incomplète** (300 glyphes) : ni « », ni €, ni espace insécable, ni Œ
  et Ÿ. Toujours déclarer une police de repli derrière elle.

## [0.2.0] - 2026-10-02

### Ajouté

- **`fonts/mome-fonts.css`** et **`fonts/manrope/`** (quatre graisses 400/500/700/800 en woff2,
  convertis depuis `@expo-google-fonts/manrope`, licence OFL jointe), pour le site de Môme : Fraunces
  en titrage (blocs extraits de `breme-fonts.css`, pas réécrits) et Manrope pour le texte, soit les
  deux familles de l'application. ⚠️ **Cette feuille n'existait pas** alors que la page de
  confidentialité de l'API de Môme la référençait : le CDN répond `200` avec le texte « oui bonjour »
  (`text/html`) pour tout chemin absent, donc aucune erreur ne se voyait et la page tombait sur
  Georgia en silence. Un `200` ne prouve pas qu'un fichier existe sur ce CDN, vérifier le
  `Content-Type`.

### Modifié

- **`actions/checkout` et `actions/setup-node` passent en v7** dans les workflows : les versions
  posées déclaraient `using: node20`, déprécié et déjà forcé sur Node 24 par GitHub. Les quatre
  changements de rupture de ces majeures ont été lus et confrontés au parc, aucun ne s'y applique,
  et les 11 runners de l'org sont en 2.336.0 ou mieux, au-dessus du minimum 2.327.1 qu'exigent
  `checkout` v5 et `setup-node` v5. Vérifié par un build iOS réel avant propagation.


### Ajouté

- `fonts/cedule-fonts.css` : polices de l'administration Cédule. IM Fell English SC pour les
  intitulés, EB Garamond pour le texte, Fragment Mono pour les heures. **Blocs extraits par script**
  de `nopost-fonts.css`, `hucheor-fonts.css` et `noisecrypt-fonts.css` plutôt que réécrits, et les
  17 fichiers référencés ont été vérifiés présents sur le disque avant commit.

### Ajouté

- **`fonts/breme-fonts.css`**, pour le site vitrine de Brême : Fraunces en titrage, Space Mono
  pour les libellés et les chiffres. Ce sont **exactement les deux familles de l'application
  mobile**, et c'est le point : le site et l'app sont le même produit, une police différente entre
  les deux se voit immédiatement. Esprit « grand livre de compte », cohérent avec la direction
  artistique « Grand Livre Hanséatique » de l'app.
- Les blocs `@font-face` sont **extraits** de `maeil-fonts.css` (Fraunces) et `patelin-fonts.css`
  (Space Mono) plutôt que réécrits : une plage `unicode-range` recopiée de travers fait
  silencieusement tomber les caractères accentués sur un sous-ensemble, défaut qu'aucune relecture
  n'attrape. URL relatives, comme toutes les feuilles d'ici.

### Ajouté

- **`fonts/noisecrypt-fonts.css`**, pour le site vitrine de NoiseCrypt : Fragment Mono en
  titrage, IBM Plex Sans en corps, IBM Plex Mono pour les commandes. La monospace en display
  n'est pas décorative, l'identité visuelle de l'outil étant la grille de cellules noires et
  blanches que son codec dessine à l'écran. Plex Sans porte un manuel, et Plex Mono est conçu
  pour aller avec lui. URL relatives, comme toutes les feuilles d'ici.

### Corrigé

- **Convention de fins de ligne du parc posée dans `.gitattributes`.** Le bloc `run:` d'un
  workflow GitHub Actions est un script shell exécuté sur un runner Linux : un antislash de
  continuation suivi d'un retour chariot **ne continue pas** la ligne, la commande est coupée en
  deux, et le message d'erreur ne parle jamais de fins de ligne.
- Cas réel du 2026-09-07 sur `bzhzion/cabanon` : un `.yml` recommité en CRLF depuis une machine
  Windows (où `core.autocrlf` est actif) a fait échouer le déploiement de l'API sur un
  `usage: ssh`, la destination de la commande ayant disparu avec la continuation.
- LF forcé sur ce qu'exécute Linux (`*.sh`, `*.yml`, `*.yaml`, `Dockerfile`), CRLF sur ce
  qu'exécute Windows (`*.ps1`, `*.bat`, `*.cmd`), et `* text=auto` comme filet général.
  Référence : `admin/.claude/gitattributes-parc`.


## [0.1.0] - 2026-09-05

### Modifié

- **Le déploiement ne part plus sur un push de branche, mais sur un tag `vX.Y.Z`.** Pousser un
  correctif de documentation ou une expérimentation sur `main` déclenchait jusqu'ici une livraison
  en production, ce qui va contre la règle du parc et rend toute modification du dépôt risquée.
  `workflow_dispatch` est conservé comme filet, ainsi que les crons de reconstruction et les
  déclencheurs de `pull_request`, qui sont des vérifications et non des livraisons.
- Volontairement **sans filtre de chemin** : GitHub combine (branches/tags) ET `paths`, ce qui rend
  un déclencheur sur tag imprévisible dès qu'un filtre de chemin subsiste.

### Ajouté

- **Convention changelog du parc posée sur ce dépôt** : ce fichier, les hooks `pre-commit` et
  `pre-push` dans `.githooks/`, et le workflow `changelog-guard.yml` qui rejoue les mêmes
  contrôles en CI au moment du tag. Ce dépôt en était dépourvu alors qu'il est déployé, ce qui
  le laissait hors de la garantie que les autres ont.

