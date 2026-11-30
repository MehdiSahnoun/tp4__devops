# Preuves — Atelier 4

## 1. Configuration validée

```bash
docker compose config
```

La configuration est valide (aucune erreur YAML, services `api`, `db`, `adminer` profil `debug`, volume `pgdata`).

## 2. État des services (healthy)

```bash
$ docker compose ps
NAME                IMAGE                COMMAND                  SERVICE   STATUS                    PORTS
tp4__devops-api-1   tp4__devops-api      "gunicorn --bind 0.0…"   api       Up (healthy)              0.0.0.0:8080->8080/tcp
tp4__devops-db-1    postgres:17-alpine   "docker-entrypoint.s…"   db        Up (healthy)              5432/tcp
```

## 3. Health endpoint

```bash
$ curl -fsS http://localhost:8080/health
{"database":"ok","service":"campus-tasks","status":"ok"}
```

## 4. Réseau privé — résolution de noms

```bash
$ docker compose exec api getent hosts db
172.18.0.2      db

$ docker compose exec db psql -U campus -d campus -c 'select now();'
              now
-------------------------------
 2026-11-30 23:46:...
(1 row)
```

Le port `5432` n'est pas publié sur l'hôte ; seule l'API peut joindre la base via le réseau Docker Compose.

## 5. Persistance — volume nommé `pgdata`

Démonstration :

```bash
docker compose exec -T db psql -U campus -d campus <<'SQL'
create table essai(id int);
insert into essai values (1);
select * from essai;
SQL
# id
# ----
#  1

docker compose down
docker compose up -d
# attendre que db soit healthy...

docker compose exec -T db psql -U campus -d campus -c "select * from essai;"
# id
# ----
#  1
# (1 row)
```

La table `essai` survit à `docker compose down` suivi de `docker compose up -d` grâce au volume nommé `pgdata` monté sur `/var/lib/postgresql/data`.

## 6. Incident étape 5

Voir `docs/incident-etape5.md`.

## 7. Défi final — Adminer (profil debug)

```bash
docker compose up -d                  # ne démarre pas adminer
docker compose --profile debug up -d  # démarre adminer sur http://localhost:8081
```
