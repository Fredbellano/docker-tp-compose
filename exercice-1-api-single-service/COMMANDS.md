# Construire l'image
docker compose build


# Lancer les conteneurs
docker compose up -d


# Voir les conteneurs en cours
docker compose ps


# Voir les logs
docker compose logs web


# Arrêter la stack
docker compose down



# Questions de réflexion
- Quel est l'avantage de decrire ce service dans un fichier plutot qu'avec `docker run` ?

Le fichier compose permet de décrire la configuration une seule fois.
On peut relancer le service facilement sans retaper la commande.



- Quelle difference entre le nom du service et le nom du conteneur cree ?

Le service est le nom défini dans compose.yaml.
Le conteneur est créé automatiquement par Docker à partir de ce service.



- Que permettent `docker compose ps` et `docker compose logs` pendant le diagnostic ?

"docker compose ps" affiche les conteneurs en cours d’exécution
"docker compose logs" affiche les messages du conteneur pour voir les erreurs ou vérifier qu’il fonctionne



