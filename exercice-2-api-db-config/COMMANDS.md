``` bash
#préparation de l'environnement
cp .env.example .env

# lancement de la stack 
docker compose up --build -d

#vérification des logs 
docker compose logs api

# Vérification des volumes
docker volume ls
docker volume inspect exercice-2-api-db-config_db_data

#Arrêt des services (mais pas les volumes)
docker compose down

# Arrêt des services et suppression des volumes
docker compose down -v


```
1) environment définit les variables directement dans le YAML ; env_file les importe depuis un fichier externe dédié.

2) Le volume nommé assure la persistance des données après la suppression du conteneur et délègue la gestion du stockage au moteur Docker.

3) depends_on définit l'ordre de démarrage séquentiel des conteneurs sans garantir que l'application interne est prête à recevoir des connexions.