# Reconocimiento

## Contexto

Objetivo asignado por TryHackMe: `10.65.167.16`. La IP pertenece a una instancia dinámica y puede cambiar al reiniciar la sala.

## Escaneo inicial

```bash
nmap --top-ports 100 -sC -sV -oN 02-Reconocimiento/nmap-top100.txt 10.65.167.16
```

| Puerto | Estado | Servicio observado |
|---|---|---|
| 22/tcp | open | OpenSSH 9.6p1 Ubuntu 3ubuntu13.16 |
| 106/tcp | filtered | pop3pw |
| 8080/tcp | open | Werkzeug 3.0.1 / Python 3.12.3; HTTP |

Nmap mostró como título `Byte Lotus — Stay Noticed` y notificó que `/.git/` era accesible.

## Escaneo completo

```bash
nmap -p- --open -T4 -oN 02-Reconocimiento/nmap-full.txt 10.65.167.16
```

Resultado: `22/tcp` y `8080/tcp` abiertos; los demás puertos aparecieron cerrados o filtrados en el momento del escaneo.

## Enumeración HTTP

| Ruta | Resultado observado | Interpretación |
|---|---|---|
| `/` | `200 OK`; página Byte Lotus | Página de bienvenida con enlace a `/booking` y mención de staging. |
| `/.git/HEAD` | `200 OK`; `ref: refs/heads/main` | Metadato de Git publicado por HTTP. |
| `/api/guest` | `404 NOT FOUND` | El endpoint declarado en el stub JavaScript no estaba implementado en esa ruta. |
| `/booking` | Tiempo de espera agotado en una petición posterior | La instancia dejó de responder; no se atribuye contenido ni vulnerabilidad a esta ruta. |

## Repositorio expuesto

`git clone http://10.65.167.16:8080/.git` respondió 404 porque el servidor no ofrecía el protocolo smart HTTP de Git. Con `pipx run git-dumper` se recuperaron los objetos publicados y se reconstruyó el commit inicial. Los archivos rastreados eran `README.md`, `app.js` e `index.html`.

El `README.md` recuperado contenía una bandera de staging. El archivo íntegro permanece en la evidencia local de la máquina y no se incluye en esta publicación. Las notas de comandos están en [COMANDOS.md](../06-Comandos/COMANDOS.md).
