# RoomBook — API de réservation de salles

API Flask qui liste les salles de l'école (PostgreSQL) et compte les consultations (Redis),
servie derrière un reverse proxy nginx. Tout est décrit dans `compose.yaml`.

```
navigateur ──8000──> proxy (nginx) ──> api (Flask/gunicorn, x N) ──> db (PostgreSQL 16)
                     réseau frontend   réseaux frontend + backend └──> cache (Redis 7)
                                                                     réseau backend
```

Le proxy ne peut joindre ni `db` ni `cache` : ils ne partagent aucun réseau avec lui.
Seul le port **8000** est publié.

## Prérequis

Docker et Docker Compose v2 (Docker Desktop, ou Docker Engine + plugin compose).

## Lancer le projet en trois commandes

```bash
cp .env.example .env              # 1. puis éditer .env (identifiant Docker Hub, mot de passe)
docker compose up -d --build      # 2. construire l'image de l'API et démarrer les services
curl http://localhost:8000/salles # 3. tester (ou ouvrir l'adresse dans un navigateur)
```

Réponse attendue :

```json
{"conteneur":"f301cc2ee656","salles":[{"capacite":200,"nom":"Amphi A"},{"capacite":30,"nom":"Labo Info 3"},{"capacite":40,"nom":"Salle 12"}],"visites":1}
```

Au premier démarrage, PostgreSQL exécute `db/init.sql`, qui crée la table `salles` et ses trois lignes.

## Configuration (`.env`)

| Variable | Rôle |
|---|---|
| `DOCKERHUB_USER` | Identifiant Docker Hub, préfixe de l'image `<identifiant>/roombook-api:1.0` |
| `POSTGRES_DB` | Nom de la base |
| `POSTGRES_USER` | Utilisateur PostgreSQL |
| `POSTGRES_PASSWORD` | Mot de passe PostgreSQL |

`.env` n'est **jamais versionné** (voir `.gitignore`) ; seul `.env.example` l'est.
Si vous changez le mot de passe après le premier démarrage, la base garde l'ancien :
faites `docker compose down -v` (**efface les données**), puis `docker compose up -d`.

## Utilisation courante

| Commande | Effet |
|---|---|
| `docker compose ps` | État des services (tous doivent être `healthy`) |
| `docker compose logs -f api` | Journaux de l'API |
| `docker compose up -d --scale api=3` puis `docker compose restart proxy` | Trois copies de l'API derrière le proxy |
| `docker compose --profile outils up -d` | Ajoute Adminer sur http://localhost:8080 (serveur `db`) |
| `docker compose down` | Arrête tout, **conserve** les données |
| `docker compose down -v` | Arrête tout et **supprime** les volumes (base et compteur) |

## Publier l'image sur Docker Hub

```bash
docker login                      # ou connexion via Docker Desktop
docker compose build
docker compose push api           # publie ${DOCKERHUB_USER}/roombook-api:1.0
```

## Structure

```
roombook/
├── api/
│   ├── app.py            code de l'API (fourni)
│   ├── requirements.txt  dépendances Python (fourni)
│   ├── Dockerfile        image de l'API
│   └── .dockerignore
├── db/init.sql           schéma et données initiales (fourni)
├── proxy/default.conf    configuration nginx (fourni)
├── compose.yaml          orchestration des services
├── .env.example          modèle de configuration (versionné)
├── .gitignore
└── README.md
```
