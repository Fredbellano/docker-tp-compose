# Construire et démarrer la stack
docker compose up -d --build

# Verifier que les services tournent
docker compose ps

# arreter et supprimer la stack avec suppréssion du volume
docker compose down -v