# COMMANDS - Exercice 2

```bash
cd exercice-2-api-db-config

cp .env.example .env

docker compose up -d --build

docker compose ps

docker compose logs api
docker compose logs db

curl http://localhost:3000
curl http://localhost:3000/health

docker compose down

docker compose down -v
```
