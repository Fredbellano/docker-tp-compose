# Commandes

```bash
docker compose up -d
```

```bash
docker compose ps
```
NAME                                  IMAGE                               COMMAND                  SERVICE   CREATED         STATUS         PORTS
exercice-1-api-single-service-web-1   exercice-1-api-single-service-web   "/docker-entrypoint.…"   web       3 minutes ago   Up 3 minutes   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

```bash
docker compose logs

```
```bash
curl http://localhost:8080
```
StatusCode        : 200
StatusDescription : OK
Content           : <!DOCTYPE html>
                    <html lang="fr">
                      <head>
                        <meta charset="UTF-8" />
                        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
                        <title>TP Compose Exercice 1</title>
                        <...
RawContent        : HTTP/1.1 200 OK
                    Connection: keep-alive
                    Accept-Ranges: bytes
                    Content-Length: 1300
                    Content-Type: text/html
                    Date: Thu, 12 Mar 2026 17:15:19 GMT
                    ETag: "69b2ec61-514"
                    Last-Modified: Thu, 12 Mar 2026...
Forms             : {}
Headers           : {[Connection, keep-alive], [Accept-Ranges, bytes], [Content-Length, 1300], [Content-Type, text/html]...}
Images            : {}
InputFields       : {}
Links             : {}
ParsedHtml        : mshtml.HTMLDocumentClass
RawContentLength  : 1300


```bash
docker compose down
```


## Questions de reflexion

- Quel est l'avantage de decrire ce service dans un fichier plutot qu'avec `docker run` ?

    le compose.yaml permet de décrire l'infrastructure utilisé de façon simple sans devoir passer par de nombreuses commandes


- Quelle difference entre le nom du service et le nom du conteneur cree ?

    Le nom du service est le nom défini dans le compose.yaml --> web
    Le nom du conteneur est défini par le projet ici on a web-1

- Que permettent `docker compose ps` et `docker compose logs` pendant le diagnostic ?

docker compose ps permet de voir l’état des services, les ports exposés
docker compose logs permet d’afficher les logs du conteneur







