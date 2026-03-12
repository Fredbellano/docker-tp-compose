# COMMANDS - Exercice 3

```bash
=cd exercice-3-fullstack-compose

cp .env.example .env

docker compose up -d --build

docker compose ps

docker compose logs web
docker compose logs api
docker compose logs db

curl http://localhost:8080
curl http://localhost:8080/api/message
curl http://localhost:8080/api/health

docker compose down

docker compose down -v
```
