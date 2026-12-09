# ESNL-CAD
ESNL-CAD (Container Administration & Deployment) est une application web qui aide à écrire, comprendre et vérifier des commandes et des fichiers Docker.

Application web pédagogique qui aide à écrire, comprendre et vérifier des commandes et des fichiers Docker. Elle ne lance rien sur la machine de l'utilisateur : elle produit un texte (une commande, un diagnostic) que l'on copie ensuite pour l'utiliser avec Docker sur son poste.

L'application contient trois outils.

| Outil | Page | Rôle |
|---|---|---|
| Générateur de commande `docker run` | `docker-run.html` | Construit la commande en direct à partir des options choisies (image, ports, volumes, variables, redémarrage, réseau) et explique chaque élément. |
| Décodeur de nom d'image | `nom-image.html` | Décompose un nom d'image en registre, espace de noms, dépôt, étiquette et empreinte, en montrant les valeurs que Docker ajoute implicitement. |
| Vérificateur de Dockerfile | `dockerfile.html` | Signale les erreurs et les mauvaises pratiques courantes d'un Dockerfile, ligne par ligne. |

Les couleurs du bandeau et du pied de page (bleu `#254061`, orange `#eb6a07`) reprennent celles des modèles de présentation de l'ESNL. Elles sont définies au début de `src/css/style.css`.

C'est un site statique : du HTML, du CSS et du JavaScript, sans framework ni étape de compilation. En production, il est servi par un serveur Nginx dans un conteneur.

---
# Prérequis
---

| Outil | Version | Utilité |
|---|---|---|
| Docker (Docker Desktop sous Windows 11, ou Docker Engine sous WSL2/Ubuntu) | avec Docker Compose v2 (commande `docker compose`) | Construire l'image et lancer l'application. |
| Node.js | 22.13 ou plus récente (24 recommandée) | Lancer le lint et les tests en local. Facultatif : ils peuvent aussi être lancés dans un conteneur (voir plus bas). |
| Un navigateur web | version récente | Utiliser l'application. |

---
# Structure du projet
---

```
esnl-cad/
├── .github/
│   └── workflows/
│       └── ci-cd.yml             pipeline CI/CD (GitHub Actions)
├── docs/
│   └── captures/                 captures d'écran utilisées dans ce README
├── src/                          code de l'application (seul dossier copié dans l'image finale)
│   ├── index.html                page d'accueil
│   ├── docker-run.html           page de l'outil 1
│   ├── nom-image.html            page de l'outil 2
│   ├── dockerfile.html           page de l'outil 3
│   ├── favicon.svg               icône de l'onglet
│   ├── img/
│   │   ├── logo-esnl.png         logo de l'école (bandeau)
│   │   └── logo-trentindev.png   logo trentinDev (pied de page)
│   ├── css/
│   │   └── style.css             mise en page commune
│   └── js/
│       ├── outils/               logique de chaque outil, sans affichage (testée automatiquement)
│       │   ├── docker-run.js
│       │   ├── nom-image.js
│       │   └── dockerfile.js
│       └── pages/                lien entre la logique et la page HTML (lecture des champs, affichage)
│           ├── docker-run-page.js
│           ├── nom-image-page.js
│           └── dockerfile-page.js
├── tests/                        tests automatisés, un fichier par outil
│   ├── docker-run.test.js
│   ├── nom-image.test.js
│   └── dockerfile.test.js
├── Dockerfile                    image de production, en deux étapes (tests, puis Nginx)
├── compose.yaml                  lancement de l'application, valeurs lues dans .env
├── .env.example                  modèle du fichier .env, avec les variables documentées
├── deploy.sh                     script de déploiement de l'image publiée sur GHCR
├── eslint.config.js              configuration d'ESLint (lint du JavaScript)
├── package.json                  nom, version, commandes test et lint
├── package-lock.json             versions exactes des dépendances de développement
├── .dockerignore                 fichiers exclus de la construction de l'image
├── .gitignore                    fichiers exclus du dépôt Git
└── README.md
```

La séparation entre `js/outils/` et `js/pages/` est volontaire. Les fichiers de `js/outils/` ne contiennent que des calculs : ils reçoivent des données et renvoient un résultat, sans toucher à la page. C'est ce qui permet de les tester automatiquement, sans navigateur.

| Fichier ajouté | Rôle |
|---|---|
| `.github/workflows/ci-cd.yml` | décrit le pipeline exécuté par GitHub Actions à chaque push et à chaque pull request vers `main` |
| `deploy.sh` | télécharge l'image depuis GHCR, lance le conteneur, attend l'état `healthy` et vérifie que la page d'accueil répond |
| `.env.example` | liste les variables de lancement avec une valeur d'exemple ; il sert de modèle au fichier `.env`, qui n'est pas versionné |
| `eslint.config.js` | règles d'ESLint pour le code du navigateur (`src/`) et pour le code Node.js (`tests/`) |
| `package-lock.json` | fige les versions d'ESLint et de ses compléments, pour que `npm ci` installe partout exactement les mêmes |

---
# Lancer l'application
---

## Avec Docker (méthode de production)

▶️ Se placer dans le dossier du projet, puis créer le fichier de configuration (une seule fois) :

```bash
cp .env.example .env
```

Le fichier `.env` contient les valeurs propres à la machine. Il est ignoré par Git et par Docker : il ne part ni sur GitHub ni dans l'image.

| Variable | Valeur par défaut | Rôle |
|---|---|---|
| `ESNL_CAD_PORT` | `8080` | port de la machine sur lequel l'application est publiée |
| `ESNL_CAD_IMAGE` | `esnl-cad` | nom de l'image Docker |
| `ESNL_CAD_TAG` | `local` | étiquette (version) de l'image |

Si le fichier `.env` n'existe pas, `compose.yaml` utilise ces valeurs par défaut. Une variable définie dans le terminal l'emporte sur le fichier `.env` (c'est ce qu'utilise `deploy.sh` pour choisir l'image à lancer).

▶️ Construire l'image et démarrer le conteneur :

```bash
docker compose up -d --build
```

▶️ Vérifier l'état du conteneur :

```bash
docker compose ps
```

La colonne `STATUS` doit afficher `healthy` au bout de quelques secondes : cela signifie que le contrôle de santé défini dans le `Dockerfile` a vérifié que la page répond.

▶️ Ouvrir http://localhost:8080 dans un navigateur (ou le port choisi dans `.env`).

▶️ Arrêter et supprimer le conteneur :

```bash
docker compose down
```

## Sans Docker (pour un essai rapide)

▶️ Ouvrir le fichier `src/index.html` directement dans un navigateur, par un double-clic.

Toutes les fonctions sont disponibles, mais le bouton de copie utilise une méthode de repli, car les navigateurs limitent l'accès au presse-papiers pour les pages ouvertes depuis un fichier.

---
# Lint et tests
---

Les tests vérifient la logique des trois outils (35 tests au total). Le lint (ESLint) vérifie le code sans l'exécuter. Les deux doivent passer avant toute mise en production.

▶️ Avec Node.js installé sur la machine :

```bash
npm ci
npm run lint
npm test
```

▶️ Sans Node.js, dans un conteneur temporaire :

```bash
docker run --rm -v "$PWD":/app -w /app node:24-alpine sh -c "npm ci && npm run lint && npm test"
```

Sous Windows avec Git Bash, il faut empêcher le terminal de convertir les chemins : on ajoute `MSYS_NO_PATHCONV=1` devant la commande et on remplace `"$PWD"` par `"$(pwd -W)"`.

Le lint ne doit afficher aucune erreur. Les tests ont réussi quand la ligne `fail` vaut 0 :

```
ℹ tests 35
ℹ pass 35
ℹ fail 0
```

Le fichier `tests/dockerfile.test.js` contient un test particulier : il applique le vérificateur au `Dockerfile` du projet lui-même. Si une modification du `Dockerfile` introduit une mauvaise pratique, ce test échoue.

Les tests sont aussi exécutés **à chaque construction de l'image** (voir la partie suivante) : une image ne peut pas être produite si un test échoue.

---
# Image de production
---

## Un Dockerfile en deux étapes

Le `Dockerfile` est multistage : chaque `FROM` ouvre une étape, et seule la dernière forme l'image finale.

| Étape | Image de départ | Ce qu'elle fait | Va en production |
|---|---|---|---|
| `tests` | `node:24-alpine` | installe les dépendances (`npm ci`) et exécute les tests (`npm test`) | non |
| finale | `nginxinc/nginx-unprivileged:1.30-alpine` | reçoit le dossier `src` depuis l'étape `tests` (`COPY --from=tests`) et le sert avec Nginx | oui |

C'est le `COPY --from=tests` qui relie les deux étapes : sans lui, Docker ne lancerait même pas l'étape des tests. Si un test échoue, la construction s'arrête et aucune image n'est produite.

L'image finale ne contient ni Node.js, ni ESLint, ni les tests. Sur notre machine, elle occupe 90,3 Mo, contre 274 Mo pour l'étape de tests.

![Tests exécutés pendant la construction et taille des images](docs/captures/tests-et-taille-image.png)

| Élément | Valeur | Raison |
|---|---|---|
| Image de base | `nginxinc/nginx-unprivileged:1.30-alpine` | Version précise de Nginx, variante légère (Alpine). |
| Contenu copié | dossier `src/` uniquement, depuis l'étape `tests` | Les tests et la documentation ne vont pas en production. |
| Utilisateur | `101` (utilisateur `nginx`) | Le conteneur ne tourne pas en root. |
| Port exposé | `8080` | Port d'écoute configuré par l'image de base, à la place du port 80 habituel de Nginx. |
| Contrôle de santé | requête sur `http://127.0.0.1:8080/` toutes les 30 secondes | Docker sait si l'application répond, et pas seulement si le conteneur tourne. |

## Pourquoi `USER 101` et le fichier `.dockerignore`

**`USER 101`.** Sans instruction `USER`, les programmes d'un conteneur tournent en général en `root`, et l'utilisateur 0 du conteneur est le même que celui de la machine hôte. Avec `USER 101`, Nginx tourne sous l'utilisateur `nginx`. On l'a vérifié : `docker exec esnl-cad id` affiche `uid=101(nginx)` et tous les processus appartiennent à `nginx`. Quand on essaie de créer un fichier dans le dossier du site (comme le ferait quelqu'un qui aurait pris la main sur le serveur web), on obtient `Permission denied`, car les fichiers appartiennent à `root` et `nginx` peut seulement les lire. Avec le même conteneur lancé en `root` (`--user 0`), le fichier est créé sans problème. L'utilisateur sans privilèges limite donc ce qu'un attaquant pourrait faire en cas de faille.

![Utilisateur nginx : modification refusée, alors qu'en root elle passe](docs/captures/utilisateur-non-root.png)

**`.dockerignore`.** Ce fichier retire des fichiers du contexte de construction, c'est-à-dire de ce que Docker reçoit pour construire l'image. Un fichier exclu ne peut pas se retrouver dans l'image, même par erreur. Il devient indispensable avec le `COPY . .` de l'étape `tests`, qui copie tout le dossier : sans lui, l'image recevrait le dossier `.git` (tout l'historique du dépôt) et le `node_modules` de la machine. Il exclut aussi `.env`, qui peut contenir des valeurs sensibles.

Il faut aussi faire attention à ce qu'on y met. Au départ, il excluait le dossier `tests` : la construction réussissait, mais avec `tests 0`, donc sans rien vérifier. On a retiré cette ligne. Depuis, il contient :

```
.git
node_modules
*.md
.env
```

![Le piège : la construction réussit avec 0 test exécuté](docs/captures/piege-tests-0.png)

## Construire l'image seule

▶️ Construire l'image sans la lancer :

```bash
docker build -t esnl-cad:1.0.0 .
```

Cette commande exécute aussi les tests (étape `tests`) : elle échoue si l'un d'eux échoue.

▶️ Lancer l'image sans Docker Compose :

```bash
docker run -d --name esnl-cad -p 8080:8080 esnl-cad:1.0.0
```

---
# Pipeline CI/CD
---

Le pipeline est décrit dans `.github/workflows/ci-cd.yml` et s'exécute avec GitHub Actions.

![Dernière exécution du pipeline : les trois jobs réussissent](docs/captures/pipeline-vert.png)

## Déclenchement

| Événement | Jobs exécutés |
|---|---|
| Push sur `main` | Intégration, Image (avec publication), Déploiement |
| Pull request vers `main` | Intégration, Image (sans publication) |

## Jobs

| Job | Étapes | Condition |
|---|---|---|
| Intégration | installation des dépendances (`npm ci`), lint (`npm run lint`), tests (`npm test`) | toujours |
| Image | construction de l'image multistage, analyse des vulnérabilités avec Trivy (rapport non bloquant sur les niveaux CRITICAL et HIGH), publication sur GitHub Container Registry | après la réussite d'Intégration ; publication sur push uniquement |
| Déploiement | exécution de `deploy.sh` : téléchargement de l'image, lancement du conteneur, attente de l'état `healthy`, vérification de la page d'accueil | après la réussite d'Image, sur push uniquement |

Chaque job ne démarre que si le précédent a réussi : une erreur de lint, un test en échec ou une image qui ne se construit pas empêchent la publication et le déploiement.

Les actions utilisées sont épinglées par l'empreinte (SHA) complète de leur commit, avec la version en commentaire. Une étiquette comme `v7` peut être déplacée vers un autre code, une empreinte non.

## Analyse des vulnérabilités

Le rapport de Trivy s'affiche sur la page de résumé de chaque exécution. Au moment de nos essais, il trouvait 33 vulnérabilités (28 HIGH, 5 CRITICAL), toutes dans les paquets Alpine de l'image de base Nginx, aucune dans le code d'ESNL-CAD. L'analyse reste informative (`exit-code: 0`) : la rendre bloquante arrêterait le pipeline pour des failles que nous ne pouvons pas corriger nous-mêmes.

## Image publiée

L'image est publiée sous le nom `ghcr.io/bodowt/esnl-cad`, avec l'étiquette `sha-` suivie des 7 premiers caractères du commit qui l'a produite (par exemple `sha-110053a`). Les versions publiées sont visibles dans la rubrique « Packages » du dépôt.

Le nom est en minuscules parce que Docker refuse les majuscules dans un nom d'image : le workflow convertit l'identifiant du compte (`BodoWT`) avec `${GITHUB_REPOSITORY_OWNER,,}`.

## Secrets nécessaires

| Secret | Contenu | Utilisé par |
|---|---|---|
| `GHCR_TOKEN` | jeton personnel GitHub (classic) avec la seule portée `read:packages` | `deploy.sh`, pour télécharger l'image |

Le job Image publie avec le jeton automatique `GITHUB_TOKEN`, qui ne demande aucune configuration. Il reçoit le droit `packages: write` pour ce seul job ; le reste du workflow n'a que `contents: read`.

## Déployer à la main

▶️ Depuis le dossier du projet, avec Docker et le jeton :

```bash
export GHCR_USER=BodoWT
read -rs GHCR_TOKEN
export GHCR_TOKEN
bash deploy.sh ghcr.io/bodowt/esnl-cad sha-110053a
```

`read -rs` lit le jeton sans l'afficher : on le colle, puis on appuie sur Entrée. Il faut taper `read -rs GHCR_TOKEN` seul, et non le coller avec les lignes suivantes, sinon la ligne suivante est lue à la place du jeton.

![Déploiement en local de l'image publiée sur GHCR](docs/captures/deploiement-local.png)

Le script s'arrête avec un code d'erreur si le conteneur n'atteint pas l'état `healthy` ou si la page d'accueil ne répond pas.

▶️ Après usage, on ferme la connexion et on efface le jeton du terminal :

```bash
docker compose down
docker logout ghcr.io
unset GHCR_TOKEN
```

## Ce que le pipeline arrête

On a provoqué une erreur à chacun des trois points de contrôle pour vérifier que le pipeline bloque bien.

| Erreur provoquée | Job qui échoue | Image publiée | Déploiement |
|---|---|---|---|
| Un test échoue (nom de variable qui commence par un chiffre accepté) | Intégration, étape « Tests » | non | ignoré |
| Analyse rendue bloquante sur les vulnérabilités critiques | Image, étape « Analyser les vulnérabilités » | non | ignoré |
| Contrôle de santé sur le mauvais port (8081) | Déploiement, étape « Déployer » | oui | en échec |

![Cas 1 : un test échoue, Image et Déploiement sont ignorés](docs/captures/cas1-test-en-echec.png)

![Cas 2 : l'analyse bloquante trouve 5 vulnérabilités critiques](docs/captures/cas2-analyse-bloquante.png)

![Cas 3 : l'image est publiée mais le conteneur ne devient jamais healthy](docs/captures/cas3-controle-de-sante.png)

Le troisième cas montre la limite du pipeline : une image publiée n'est pas forcément une image qui fonctionne. C'est le contrôle de santé, vérifié au moment du déploiement, qui détecte le problème.

---
# Ajouter un outil
---

Chaque outil suit la même organisation en quatre fichiers. Pour ajouter un outil nommé par exemple `mon-outil` :

| Fichier | Rôle |
|---|---|
| `src/js/outils/mon-outil.js` | La logique, sur le modèle de `nom-image.js` : une fonction qui reçoit la saisie et renvoie un résultat. |
| `tests/mon-outil.test.js` | Les tests de cette logique, sur le modèle de `nom-image.test.js`. |
| `src/mon-outil.html` | La page, sur le modèle de `nom-image.html`, qui charge les deux scripts ci-dessous. |
| `src/js/pages/mon-outil-page.js` | La lecture des champs de la page et l'affichage du résultat. |

Il faut ensuite ajouter le lien vers la nouvelle page dans le menu de chaque fichier HTML, et une carte sur la page d'accueil `src/index.html`.
