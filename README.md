# devops-projet-

![CI/CD](https://github.com/yankennelly1-crypto/devops-projet-/actions/workflows/ci-cd.yml/badge.svg)

API REST Node.js de gestion de tâches accompagnée d'un pipeline complet d'intégration et de déploiement continu sous GitHub Actions.

## Installation et démarrage

```bash
npm ci
npm start
```

Par défaut, le serveur écoute sur le port défini par la variable d'environnement `PORT` (ou `3000`).

## Qualité du code et tests

```bash
# Vérification du style (lint)
npm run lint

# Exécution des tests unitaires et mesure de la couverture (seuil minimal : 80 %)
node --test --experimental-test-coverage
```

## Routes de l'API

| Méthode | Route | Description |
| :--- | :--- | :--- |
| `GET` | `/tasks` | Récupérer la liste des tâches |
| `POST` | `/tasks` | Créer une nouvelle tâche (`{"title": "..."}`) |
| `GET` | `/tasks/:id` | Consulter une tâche par son identifiant |
| `DELETE` | `/tasks/:id` | Supprimer une tâche existante |

## Architecture CI/CD

- **Intégration continue (`ci`)** : exécution du linter, des tests et du contrôle de couverture (80 % minimum) sur une matrice **Node.js 20 et 22**, suivie de la création de l'artefact `app.zip`.
- **Déploiement staging (`deploy-staging`)** : déploiement automatique sur *runner* auto-hébergé (port `3001`) à chaque fusion sur `main`, validé par un test de fumée fonctionnel.
- **Déploiement production (`deploy-production`)** : déploiement sur le port `3002` soumis à une approbation manuelle obligatoire, suivi d'un test de fumée fonctionnel.
- **Releases automatiques (`release`)** : création automatique d'un tag et publication d'une release GitHub avec l'archive `app.zip`.
- **Maintenance (`dependabot.yml`)** : vérification hebdomadaire des mises à jour `npm` et `github-actions`.
