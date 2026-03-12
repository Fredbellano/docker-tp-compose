# Commandes exercice 3 

docker compose up --build

docker compose ps

docker compose logs

docker compose logs api

docker compose logs web

docker compose logs db

docker compose down

docker compose down -v

L’API doit être connectée au réseau frontend pour communiquer avec le service web et au réseau backend pour accéder à la base de données.

Combiner build et image permet de construire l’image localement tout en lui donnant un nom réutilisable.

La base ne doit pas être publiée avec ports afin qu’elle soit accessible uniquement par les services internes pour plus de sécurité.