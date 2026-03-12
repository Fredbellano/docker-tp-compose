Docker compose up -d --build
docker compose down 
docker compose down -v

1)
L’API est un service intermédiaire elle doit recevoir des requêtes du frontend mais aussi elle doit communiquer avec la base de données

2)
Cela permet de construire l’image localement et de lui donner un nom explicite

3)
Dans cette architecture seule l’API doit accéder à la base, cela réduit les risques de sécurité et respecte le principe d’isolation réseau