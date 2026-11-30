# Incident étape 5 — Service injoignable

1. **Symptôme** : après `docker compose up -d --force-recreate api`, `curl /health` renvoie `{"database":"degraded: OperationalError","status":"ok"}` ; les logs API ne montrent pas de crash, mais la base est injoignable.
2. **Configuration effective** : `docker compose exec api env | grep DB_` montre `DB_HOST=localhost` au lieu de `DB_HOST=db`.
3. **Cause** : depuis le conteneur `api`, `localhost` désigne `api` lui-même, pas le service PostgreSQL ; la connexion échoue car aucun Postgres n’écoute sur `localhost:5432` dans ce conteneur.
4. **Correction et vérification** : remise de `DB_HOST=db` dans `compose.yaml`, puis `docker compose up -d --force-recreate api` et `curl -fsS http://localhost:8080/health` renvoie `database":"ok"`.
