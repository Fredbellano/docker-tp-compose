```
docker compose up -d
docker compose down
```


Questions de reflexion
Quel est l'avantage de decrire ce service dans un fichier plutot qu'avec docker run ?
Quelle difference entre le nom du service et le nom du conteneur cree ?
Que permettent docker compose ps et docker compose logs pendant le diagnostic ?

- pourvoir le lancer et l'arrêter beaucoup plus facilement
- le service comprend l'ensemble des conteneurs et on peut donc communiquer avec eux en passant par le nom du service
- d'inspecter ou de lister l'ensemble des services du compose