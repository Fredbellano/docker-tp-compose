docker compose up -d --build
docker compose

1)
environment est une variables définies directement dans le compose.yaml

env_file charge les variables depuis un fichier .env externe

2)
Un volume nommé permet de persister les données. Sans volume les données sont supprimées quand le conteneur est supprimé mais avec volume les données restent sur le disque la base peut être recréée sans perdre les données

3)
depends_on garantit que le service db démarre avant api mais ne garantit pas que la base est prête à accepter des connexions