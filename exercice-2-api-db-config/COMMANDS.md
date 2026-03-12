# Commandes exercices 2 
docker compose up --build

docker compose ps 

docker compose logs api
docker compose logs db

docker compose down

docker compose down -v 

`environment` permet de définir des variables d'environnement directement depuis le fichier compose.yaml et `env_file` permet de charger les variables depuis le fichiers .env.

Un volume nomme est-il utile pour la base de donnees car il permet de conserver les données meme si le conteneur est supprimé.

`depends_on` garantit que docker compose démarre le service db avant l'api mais ne garantit pas si c'est ok pour les connexions.