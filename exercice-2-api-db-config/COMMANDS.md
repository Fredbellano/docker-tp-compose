# Commandes 

```bash
docker compose up --build
```

```bash
docker compose down
```

# Questions: 
- Quelle difference entre environment et env_file ?
  - environment permet de définir les variables d'environnement dans le docker compose, le env_file sert à charger les variables depuis le fichier .env
- Pourquoi un volume nomme est-il utile pour la base de donnees ?
  - permet de garder les données hors du conteneur, et surtout permet de récupérer les données même si on ferme et qu'on relance le docker compose
- Que garantit depends_on et que ne garantit-il pas ?
  - l'ordre de démarrage des conteneur, donc si l'api dépend de la db alors on va faire un depends_on : db sur le service API