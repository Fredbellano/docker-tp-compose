# 1

Copy-Item .env.example .env

# 2

docker compose up --build -d

# 3

docker compose ps

# 4

docker compose logs -f db

# 5

docker compose logs -f api

# 6

docker compose logs -f web

# 7

http://localhost:8080

# 8

http://localhost:8080/api/health

# 9

docker compose down

# 10

docker compose down -v
