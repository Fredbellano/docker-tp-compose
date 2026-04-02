# Exercice 1 - Premier service avec Docker Compose

Objectif: lancer un premier service web avec Docker Compose a partir d'une image Nginx personnalisee.

## Contexte

Vous devez decrire un service web simple dans un fichier `compose.yaml` au lieu d'utiliser une commande `docker run`.
Un dossier applicatif minimal vous est fourni pour construire une image Nginx capable de servir une page HTML statique.

## Fichiers fournis

- `web/Dockerfile`
- `web/index.html`

## Attendu

Votre rendu doit permettre:

- de construire une image basee sur Nginx
- de copier la page fournie dans l'image
- de lancer le service avec Docker Compose
- d'afficher correctement la page sur `http://localhost:8080`
- d'observer puis d'arreter proprement la stack

Les commandes doivent etre fournies dans un fichier separe `COMMANDS.md`.

## Questions de reflexion

- Quel est l'avantage de decrire ce service dans un fichier plutot qu'avec `docker run` ?
cela permet de décrire l’ensemble de la stack, reproduire facilement l’environnement et relancer plusieurs services avec une seule commande.
- Quelle difference entre le nom du service et le nom du conteneur cree ?
service - identifiant dans Docker Compose (web)
container_name - nom réel du conteneur Docker(web_container)
- Que permettent `docker compose ps` et `docker compose logs` pendant le diagnostic ?
ps - voir l’état et les ports des conteneurs

logs - suivre les messages du conteneur pour le diagnostic

## Criteres de validation

- Le fichier `compose.yaml` est valide et lisible
- L'image est construite a partir des fichiers fournis
- Le service `web` demarre correctement
- Le service est accessible sur `http://localhost:8080`
- La stack est arretee et supprimee proprement
