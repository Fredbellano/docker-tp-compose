docker compose up -d --build



docker compose ps



curl http://localhost:3000/health



docker compose down



docker compose down -v



Q1 : 

'environment permet de définir des cariables directement dans le YAML

env\_file lui il charge un fichier externe

Q2 : 

Ce fichier sert a garantir que les données de PostgreSQL ne sont pas supprimées lorsque le conteneur s'arrête ou est supp

Q3 : 

il garantit l'ordre de démarrage mais le garantit pas que l'app a l'intérieur soit prête

