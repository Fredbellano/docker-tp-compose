# Commandes

```bash
docker compose up -d --build
```

```bash
docker compose down
```

# Questions de reflexion

    - Pourquoi api doit-il etre connecte a deux reseaux dans cette architecture ?
      - Pour que l'api puisse communiquer avec le web et la bdd, car on nous dit que la bdd doit être connecté uniquement à l'api
    - Quel interet de combiner build et image sur un meme service ?
      - On peux construire l’image à partir du code local et ensuite permettre de facilité sans besoin de reconstruire
    - Pourquoi la base ne doit-elle pas etre publiee avec ports dans ce cas ?
      - Car si on publie avec ports alors la db sera exposé, ce qui n'est pas voulu dans ce cas là, et seulement l'API à besoin d'accéder à la bdd