``` bash
# Initialisation de l'app 
docker compose up --build -d

# Vérification de l'état du container
docker compose ps

# Voir les logs en temps réel
docker compose logs -f

# Arrêter l'app et suppression des conteneurs
docker compose down

```
1) La description en fichier (IaC) garantit la reproductibilité, le versionnage et la gestion déclarative là où docker run est manuel et volatil.

2) Le nom du service est l'identifiant logique pour la résolution réseau interne ; le nom du conteneur est l'identifiant réel et unique généré sur l'hôte.

3) docker compose ps affiche l'état d'exécution et le mappage des ports ; docker compose logs agrège les journaux de sortie pour l'analyse des erreurs.