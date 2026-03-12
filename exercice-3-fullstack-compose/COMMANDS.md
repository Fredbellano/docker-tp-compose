```bash
# Initialisation de l'environnement
cp .env.example .env

# Construction et lancement
docker compose up --build -d

#Nettoyage complet
docker compose down -v --rmi all
``` 

1) L'API sert de passerelle (proxy) entre le réseau frontend (accessible par le client web) et le réseau backend (accès privé à la donnée).

2) Combiner build et image permet de spécifier un nom et un tag personnalisés à l'image construite localement au lieu d'utiliser le nom par défaut.

3) Ne pas publier les ports de la base renforce la sécurité en interdisant toute connexion depuis l'extérieur du réseau privé Docker.