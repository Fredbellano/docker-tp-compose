Docker compose up -d --build
Docker compose down

1)
permet de décrire l’infrastructure comme du code, facilite la reproductibilité, évite les longues commandes, permet de gérer plusieurs services facilement, simplifie le versioning avec Git

2)
Nom du service : défini dans compose.yaml (ex : web)
Nom du conteneur : généré automatiquement par Docker Compose

3)
docker compose ps : liste les conteneurs de la stack, affiche leur état, montre les ports exposés
docker compose logs: affiche les logs des conteneurs, utile pour diagnostiquer les erreurs