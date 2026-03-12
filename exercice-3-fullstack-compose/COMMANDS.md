```bash

docker compose up --build -d


docker compose down -v --rmi all
``` 
## Questions de reflexion

- Pourquoi `api` doit-il etre connecte a deux reseaux dans cette architecture ?
    L'API sert de passerelle entre frontend et le backend 
- Quel interet de combiner `build` et `image` sur un meme service ?
Combiner build et image permet de spécifier un nom et un tag personnalisés à l'image construite localement 
- Pourquoi la base ne doit-elle pas etre publiee avec `ports` dans ce cas ?
     Pour renforcer la sécurité