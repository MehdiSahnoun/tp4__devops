# Atelier 4 — Application multi-conteneurs avec Docker Compose

Pile **Campus Tasks** : API Flask + PostgreSQL, orchestrée avec Docker Compose.

## Démarrage

```bash
docker compose up -d --build
```

Vérification :

```bash
docker compose ps
curl -fsS http://localhost:8080/health
```

## Architecture

- `api` : API Python/Flask (Gunicorn), port hôte `8080`, healthcheck `/health`.
- `db` : PostgreSQL 17 Alpine, port `5432` **non publié** sur l'hôte, volume nommé `pgdata`.
- `adminer` (optionnel, profil `debug`) : interface web sur `8081`.

La base est joignable depuis l'API par le nom de service `db` sur le réseau privé Docker Compose.

## Commandes utiles

```bash
docker compose config
docker compose ps
docker compose logs -f api db
docker compose exec db psql -U campus -d campus -c 'select now();'
docker compose down          # conserve le volume
docker compose down -v       # destructif : supprime les données
```

## Preuves

- État healthy et persistance : `docs/preuves.md`
- Incident étape 5 : `docs/incident-etape5.md`
