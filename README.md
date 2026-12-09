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
| Node.js | 22.13 ou plus récente (24 recommandée) | Lancer le lint et les tests automatisés. Facultatif : les tests sont aussi exécutés pendant la construction de l'image. |
| Un navigateur web | version récente | Utiliser l'application. |

---
# Structure du projet
---

```
esnl-cad/
├── src/                          code de l'application (seul dossier copié dans l'image)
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
├── .github/
│   └── workflows/
│       └── ci-cd.yml             pipeline CI/CD (GitHub Actions) : lint, tests, image, analyse, publication, déploiement
├── Dockerfile                    recette de l'image de production (multistage : tests, puis Nginx)
├── compose.yaml                  lancement de l'application, avec les valeurs lues dans .env
├── .env.example                  modèle documenté des variables de lancement (à copier en .env, non versionné)
├── deploy.sh                     déploiement : téléchargement de l'image, lancement du conteneur, vérifications
├── eslint.config.js              configuration de l'outil de lint ESLint
├── .dockerignore                 fichiers exclus de la construction de l'image
├── .gitignore                    fichiers exclus du dépôt Git
├── package.json                  nom, version, commandes test et lint, dépendances de développement
├── package-lock.json             versions exactes des dépendances, utilisées par npm ci
└── README.md
```

La séparation entre `js/outils/` et `js/pages/` est volontaire. Les fichiers de `js/outils/` ne contiennent que des calculs : ils reçoivent des données et renvoient un résultat, sans toucher à la page. C'est ce qui permet de les tester automatiquement, sans navigateur.

---
# Lancer l'application
---

## Avec Docker (méthode de production)

▶️ Se placer dans le dossier du projet, puis créer le fichier de configuration (une seule fois) :

```bash
cp .env.example .env
```

Le fichier `.env` contient les valeurs propres à la machine. Il n'est jamais versionné ni copié dans l'image. `compose.yaml` lit ces trois variables, et applique une valeur par défaut si elles ne sont pas définies :

| Variable | Valeur par défaut | Rôle |
|---|---|---|
| `ESNL_CAD_PORT` | `8080` | port de la machine sur lequel l'application est publiée |
| `ESNL_CAD_IMAGE` | `esnl-cad` | nom de l'image Docker |
| `ESNL_CAD_TAG` | `local` | étiquette (version) de l'image |

La commande `docker compose config` affiche la configuration obtenue une fois les variables remplacées. Une variable définie dans le terminal l'emporte sur le fichier `.env`.

▶️ Construire l'image et démarrer le conteneur :

```bash
docker compose up -d --build
```

▶️ Vérifier l'état du conteneur :

```bash
docker compose ps
```

La colonne `STATUS` doit afficher `healthy` au bout de quelques secondes : cela signifie que le contrôle de santé défini dans le `Dockerfile` a vérifié que la page répond.

▶️ Ouvrir http://localhost:8080 dans un navigateur (ou le port choisi dans `ESNL_CAD_PORT`).

▶️ Arrêter et supprimer le conteneur :

```bash
docker compose down
```

## Sans Docker (pour un essai rapide)

▶️ Ouvrir le fichier `src/index.html` directement dans un navigateur, par un double-clic.

Toutes les fonctions sont disponibles, mais le bouton de copie utilise une méthode de repli, car les navigateurs limitent l'accès au presse-papiers pour les pages ouvertes depuis un fichier.

---
# Lancer les tests
---

Les tests vérifient la logique des trois outils (35 tests au total). Ils doivent tous réussir avant toute mise en production. Ils sont exécutés à trois endroits : en local, dans le job « Intégration » du pipeline, et à chaque construction de l'image (étape `tests` du `Dockerfile`).

▶️ Installer les dépendances de développement (ESLint), une seule fois :

```bash
npm ci
```

▶️ Lancer le lint, qui analyse le code sans l'exécuter :

```bash
npm run lint
```

▶️ Avec Node.js installé sur la machine :

```bash
npm test
```

▶️ Sans Node.js, dans un conteneur temporaire :

```bash
docker run --rm -v "$PWD":/app -w /app node:24-alpine npm test
```

Le résumé final contient notamment les lignes suivantes. Les tests ont réussi quand la ligne `fail` vaut 0 :

```
ℹ tests 35
ℹ pass 35
ℹ fail 0
```

Le fichier `tests/dockerfile.test.js` contient un test particulier : il applique le vérificateur au `Dockerfile` du projet lui-même. Si une modification du `Dockerfile` introduit une mauvaise pratique, ce test échoue.

---
# Image de production
---

Le `Dockerfile` est **multistage** : il contient deux étapes, et seule la dernière forme l'image finale.

| Étape | Image de départ | Ce qu'elle fait | Va en production |
|---|---|---|---|
| `tests` | `node:24-alpine` | installe les dépendances (`npm ci`) et exécute les tests (`npm test`) | non |
| finale | `nginxinc/nginx-unprivileged:1.30-alpine` | reçoit le dossier `src` depuis l'étape `tests` (`COPY --from=tests`) et le sert avec Nginx | oui |

L'instruction `COPY --from=tests` relie les deux étapes : l'image finale ne peut exister que si les tests ont réussi. Elle ne contient ni Node.js, ni les dépendances, ni les tests, ce qui la rend environ trois fois plus légère que l'étape `tests` et réduit sa surface d'attaque.

| Élément | Valeur | Raison |
|---|---|---|
| Image de base finale | `nginxinc/nginx-unprivileged:1.30-alpine` | Version précise de Nginx, variante légère (Alpine), prévue pour tourner sans droits d'administrateur. |
| Contenu copié | dossier `src/` uniquement, depuis l'étape `tests` | Les tests et la documentation ne vont pas en production. |
| Utilisateur | `101` (utilisateur `nginx`) | Le conteneur ne tourne pas en root (voir ci-dessous). |
| Port exposé | `8080` | Port d'écoute configuré par l'image de base, à la place du port 80 habituel de Nginx. |
| Contrôle de santé | requête sur `http://127.0.0.1:8080/` toutes les 30 secondes | Docker sait si l'application répond, et pas seulement si le conteneur tourne. |

## Pourquoi `USER 101`

Sans instruction `USER`, les processus d'un conteneur tournent en général en root (identifiant 0), et Docker ne sépare pas par défaut cet utilisateur de celui de la machine hôte. Avec `USER 101`, la commande `docker exec esnl-cad id` affiche `uid=101(nginx)`, et `docker exec esnl-cad ps -o user,pid,comm` montre que tous les processus, y compris le processus principal, appartiennent à `nginx`. Les fichiers du site appartiennent à root et ne sont lisibles que par l'utilisateur 101 : la tentative `docker exec esnl-cad touch /usr/share/nginx/html/pirate.html` échoue avec `Permission denied`. Le même essai lancé en root (`docker run --rm --user 0 ...`) réussit. Un attaquant qui prendrait la main sur le serveur web ne pourrait donc pas modifier le site, et une faille d'isolement ne lui donnerait pas les droits d'administrateur sur la machine.

## Pourquoi le fichier `.dockerignore`

Le fichier `.dockerignore` exclut `.git`, `node_modules`, `*.md` et `.env` du contexte de construction. Comme l'étape `tests` copie tout le projet (`COPY . .`), sans lui l'image de construction recevrait l'historique Git (qui peut contenir d'anciennes versions de fichiers sensibles), le `node_modules` de la machine (qui écraserait celui installé par `npm ci`) et le fichier `.env`. Le contexte envoyé à Docker passe ainsi d'environ 13 Mo à moins de 150 ko. Le dossier `tests` n'est en revanche **pas** exclu : sinon `npm test` ne trouverait aucun test (`tests 0`) et la construction réussirait sans rien vérifier.

▶️ Construire l'image seule, sans la lancer :

```bash
docker build -t esnl-cad:1.0.0 .
```

Cette commande exécute aussi l'étape `tests` : si un test échoue, la construction s'arrête (`failed to solve: process "/bin/sh -c npm test" did not complete successfully: exit code: 1`) et aucune image n'est produite. L'option `--progress=plain` affiche la sortie complète des tests.

▶️ Lancer l'image sans Docker Compose :

```bash
docker run -d --name esnl-cad -p 8080:8080 esnl-cad:1.0.0
```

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

---
# Pipeline CI/CD
---

Le pipeline est décrit dans `.github/workflows/ci-cd.yml` et s'exécute avec GitHub Actions.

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

Chaque job ne démarre que si le précédent a réussi : une erreur de lint, un test en échec ou une image qui ne se construit pas empêchent la publication et le déploiement. Les actions utilisées sont épinglées par l'empreinte (SHA) de leur commit, et le jeton du workflow n'a par défaut que le droit `contents: read` ; seul le job Image reçoit en plus `packages: write`.

## Image publiée

L'image est publiée sous le nom `ghcr.io/lucasfurste/esnl-cad`, avec l'étiquette `sha-` suivie des 7 premiers caractères du commit qui l'a produite. Les versions publiées sont visibles dans la rubrique « Packages » du dépôt.

## Secrets nécessaires

| Secret | Contenu | Utilisé par |
|---|---|---|
| `GHCR_TOKEN` | jeton personnel GitHub (classic) avec la seule portée `read:packages` | `deploy.sh`, pour télécharger l'image |

Le job Image publie avec le jeton automatique `GITHUB_TOKEN`, qui ne demande aucune configuration.

## Déployer à la main

▶️ Depuis le dossier du projet, avec Docker et le jeton :

```bash
export GHCR_USER=lucasfurste
read -rs GHCR_TOKEN
export GHCR_TOKEN
bash deploy.sh ghcr.io/lucasfurste/esnl-cad sha-cbddf3d
```

Le script s'arrête avec un code d'erreur si le conteneur n'atteint pas l'état `healthy` ou si la page d'accueil ne répond pas.

▶️ Après usage, on arrête l'application et on ferme la connexion au registre :

```bash
docker compose down
docker logout ghcr.io
unset GHCR_TOKEN
```
