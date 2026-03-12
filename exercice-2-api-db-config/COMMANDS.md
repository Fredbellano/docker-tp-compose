# Copier le fichier d'environnement
cp .env.example .env

# Construire les images
docker compose build

# Lancer la stack
docker compose up -d

# Voir les conteneurs
docker compose ps

# Voir les logs de l'API
docker compose logs api

# Arreter la stack
docker compose down

# Arreter et supprimer le volume
docker compose down -v



# Questions de réflexion
- Quelle difference entre `environment` et `env_file` ?
environment : variables écrites directement dans le fichier Compose.

env_file : variables lues depuis un fichier .env.


- Pourquoi un volume nomme est-il utile pour la base de donnees ?

Le volume permet de garder les données de la base même si le conteneur est supprimé.


- Que garantit `depends_on` et que ne garantit-il pas ?

depends_on garantit que le conteneur db démarre avant l’API, mais il ne garantit pas que la base soit déjà prête à accepter les connexions.

