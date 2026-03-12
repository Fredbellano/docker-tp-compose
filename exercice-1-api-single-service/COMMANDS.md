# Commandes pour exercice 1

docker compose up --build

docker compose ps

docker compose logs web

docker compose down

L'avantage de decrire ce service dans un fichier plutot qu'avec `docker run` c'est qu'on peut reproduire facilement l'environnement sans retaper les commandes.

Le nom de service est défini dans le fichier compose.yaml alors que le nom de conteneur est générer automatiquement par docker compose.

`docker compose ps` affiche les conteneurs en cours d'exécution alors que `docker compose logs` affiche les journaux de services pour retrouver le problème.