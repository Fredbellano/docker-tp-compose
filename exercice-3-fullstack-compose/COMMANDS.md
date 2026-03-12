# Construire les images
docker compose build

# Lancer la stack
docker compose up -d

# Voir les conteneurs
docker compose ps

# Voir les logs
docker compose logs

# Arreter la stack
docker compose down

# Arreter et supprimer aussi le volume
docker compose down -v


# Questions de réflexion

- Pourquoi `api` doit-il etre connecte a deux reseaux dans cette architecture ?
"api" doit parler avec le front et la base de données, donc :

réseau frontend -> communication avec web
réseau backend -> communication avec db


- Quel interet de combiner `build` et `image` sur un meme service ?
"build" permet de construire l’image localement
"image" permet de donner un nom à l’image créée


- Pourquoi la base ne doit-elle pas etre publiee avec `ports` dans ce cas ?
La base est utilisée uniquement par l’API
Ne pas l’exposer évite un accès direct depuis l’extérieur et donc améliore la sécurité