# RoomBook – API de réservation de salles conteneurisée

Architecture : `proxy` (nginx) → `api` (Flask/gunicorn) → `db` (PostgreSQL 16) et `cache` (Redis 7).
Réseau `frontend` : proxy, api. Réseau `backend` : api, db, cache. Seul le proxy publie un port (8000).

## Lancer le projet en trois commandes

```bash
git clone https://github.com/<utilisateur>/roombook.git && cd roombook
cp .env.example .env        # puis renseigner les valeurs
docker compose up -d --build
```

L'API répond sur http://localhost:8000/salles

## Commandes utiles

| Action | Commande |
| --- | --- |
| État des services | `docker compose ps` |
| Journaux de l'API | `docker compose logs -f api` |
| Trois copies de l'API | `docker compose up -d --scale api=3` puis `docker compose restart proxy` |
| Interface Adminer (profil outils) | `docker compose --profile outils up -d` puis http://localhost:8080 |
| Publier l'image sur Docker Hub | `docker compose build` puis `docker compose push api` |
| Tout arrêter | `docker compose down` (ajouter `-v` pour effacer les données) |

## Variables (.env)

| Variable | Rôle |
| --- | --- |
| POSTGRES_USER / POSTGRES_PASSWORD / POSTGRES_DB | Identifiants de la base |
| DOCKERHUB_USER | Identifiant Docker Hub, utilisé pour nommer l'image |
| PROXY_PORT | Port publié du proxy (8000 par défaut) |
| ADMINER_PORT | Port publié d'Adminer (8080 par défaut) |

Le fichier `.env` n'est jamais versionné ; `.env.example` sert de modèle.
