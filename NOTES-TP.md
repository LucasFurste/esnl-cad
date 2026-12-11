# Notes : problèmes rencontrés pendant les TP 1 et 2

Travail commencé le 9 décembre 2026, vérifié et complété le 11 décembre 2026.

| Problème | Conséquence | Solution retenue |
|---|---|---|
| Peu d'espace libre sur le disque C du PC | impossible d'installer Node.js, `node_modules` et Docker Desktop sur ce disque | travail réalisé dans un environnement distant, copie du dépôt sur le disque D |
| Virtualisation désactivée dans le BIOS | ni Docker Desktop ni machine virtuelle ne démarrent sur le PC | les manipulations Docker locales (`docker exec esnl-cad id`, essai `pirate.html`, comparaison des tailles d'image) n'ont pas pu être faites sur le PC ; le fonctionnement de l'image est prouvé par le pipeline (construction, tests, déploiement `healthy`) |
| Le `.gitignore` d'origine ne se termine pas par un retour à la ligne | `echo '*.tar.gz' >> .gitignore` collait la règle à `CDC/` (`CDC/*.tar.gz`) : l'archive n'était pas ignorée | fichier réécrit avec une règle par ligne, vérifié avec `git check-ignore -v esnl-cad.tar.gz` |
| Version de Node.js différente en local (22) et dans le pipeline (24) | sortie des tests au format TAP (`# pass 35`) au lieu de `ℹ pass 35` | aucun impact sur le résultat ; le pipeline utilise Node.js 24 comme demandé |
| Docker Hub et GHCR inaccessibles depuis l'environnement distant | impossible de construire ou de lancer l'image en dehors de GitHub | construction, analyse, publication et déploiement vérifiés dans les journaux de GitHub Actions |
| Premier déploiement réel sans le secret `GHCR_TOKEN` | le déploiement réussit quand même, car l'image publiée est publique | jeton personnel (classic, portée `read:packages`) créé, secret ajouté, pipeline relancé : `GHCR_TOKEN: ***` et `Login Succeeded` dans le journal |
| Rapport Trivy : 33 vulnérabilités HIGH et CRITICAL | elles viennent toutes de l'image de base `nginxinc/nginx-unprivileged:1.30-alpine`, pas du code du projet | analyse laissée informative (`exit-code: 0`), comme le prévoit le TP ; le cas bloquant a été testé puis rétabli |
| Cas 3 du TP 2 (contrôle de santé sur le port 8081) | le conteneur reste `starting` au lieu de passer `unhealthy` | comportement attendu : Docker attend 3 échecs espacés de 30 s, plus longtemps que les 60 s d'attente du script, qui refuse donc le déploiement avant |
| Capture d'écran du site | prise dans l'environnement distant avec un serveur web local sur `localhost:8080`, pas sur le PC ni dans le conteneur Docker | à refaire sur le PC avec `docker compose up -d --build` une fois la virtualisation activée |

## Vérification du 11 décembre 2026

- `npm run lint` : aucune erreur
- `npm test` : 35 tests, 35 réussis
- pipeline relancé par l'envoi de cette note : voir l'onglet « Actions »
