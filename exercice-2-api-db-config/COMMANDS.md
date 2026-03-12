# Commandes

```bash
docker compose build
```

```bash
docker compose up -d
```

```bash
docker compose logs -f
```

```bash
docker compose down
```

## Questions de reflexion

- Quelle difference entre `environment` et `env_file` ?
    environment définit les variables directement dans le YAML ; env_file les importe depuis un fichier externe dédié
- Pourquoi un volume nomme est-il utile pour la base de donnees ?
    le volume nomme assure la persistance des données après la supression du conteneur
- Que garantit `depends_on` et que ne garantit-il pas ?
    défini l'order de démarrage des conteneur