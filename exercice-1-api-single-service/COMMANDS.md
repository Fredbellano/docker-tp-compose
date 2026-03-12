# Commandes 

```bash
docker compose up --build
```

## Questions de reflexion

- Quel est l'avantage de decrire ce service dans un fichier plutot qu'avec `docker run` ?
  - De tout centralisé et pouvoir changer le docker sans refaire toutes les commandes à la main
- Quelle difference entre le nom du service et le nom du conteneur cree ?
  - le nom du service est l’identifiant qu'on donne dans le fichier compose, il sert à référencer le service à d'autres endroit. le nom du conteneur est donné lors que celui-ci est créer.
- Que permettent `docker compose ps` et `docker compose logs` pendant le diagnostic ?
  - docker compose ps affiche l’état actuel des conteneurs du fichier compose
  - docker compose logs affiche les logs entrée / sortie des conteneurs donc exemple sur une API