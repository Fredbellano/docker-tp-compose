# Construire et lancer la stack
docker compose up -d --build

# Verifier l'état des services
docker compose ps

# Verifier les réseaux créés
docker network ls
docker network inspect exercice-3_frontend
docker network inspect exercice-3_backend

# arrêter et supprimer la stack avec suppression du volume
docker compose down -v