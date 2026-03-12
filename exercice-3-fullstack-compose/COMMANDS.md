docker compose up -d -- build



docker compose ps



docker network inspect exercice-3\_backend



docker compose down -v



Q1 : 

L'API sert de pont, elle doit être sur le front pour recevoir les requêtes et sur le back pour interroger la bdd

Q2 : 

Permet a docker compose de construire l'image localement a partir du code

Q3 : 

C'est une règle de sécurité, quand on ne publie pas les ports, la base est invisible, elle est accessible que par l'API a l'interieur du réseau docker

