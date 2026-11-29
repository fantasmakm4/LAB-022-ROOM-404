![Portada del laboratorio LAB-022 Room 404](04-Imagenes/LAB-022-ROOM-404.png)

# TryHackMe Room 404 | LAB-022 | FANTASMA eJPT

Análisis de exposición accidental de un repositorio Git en una aplicación web de staging.

| Dato | Resultado |
|---|---|
| Plataforma | TryHackMe |
| Máquina | Room 404 — Byte Lotus |
| Dificultad | Muy fácil |
| Objetivo | `10.65.167.16` (IP dinámica del laboratorio) |
| Sistema observado | Ubuntu; servicio web en Python/Werkzeug |
| Estado | Completado: bandera web recuperada y validada en TryHackMe |
| Alcance | Aplicación web y repositorio Git expuesto |

## Objetivo

Identificar los servicios publicados por la máquina, revisar la aplicación Byte Lotus y comprobar si la exposición del directorio `/.git/` permite reconstruir el código fuente y encontrar información de staging.

## Resumen del hallazgo

El puerto `8080/tcp` servía la página de BYTE LOTUS mediante Werkzeug. Nmap detectó que `/.git/` era accesible. El endpoint entregaba los objetos y metadatos del repositorio, aunque `git clone` no funcionó porque el servidor no ofrecía el protocolo inteligente de Git. La recuperación recursiva con `git-dumper` permitió reconstruir el commit y leer tres archivos rastreados: `README.md`, `app.js` e `index.html`.

El README recuperado contenía la bandera web de la sala. Su valor se mantiene fuera de este repositorio público. El objetivo de la sala era web: no se obtuvo una sesión de shell ni privilegios de `root`, y la tarea no requería esa escalada.

## Recorrido por fases

| Fase | Acción | Hallazgo y aprendizaje |
|---|---|---|
| Reconocimiento | Escaneo de los 100 puertos más comunes y detección de versiones | SSH en `22/tcp`; HTTP en `8080/tcp` con Werkzeug 3.0.1/Python 3.12.3. Nmap señaló `/.git/` como expuesto. |
| Enumeración web | Revisión de `/`, `/.git/HEAD` y `/api/guest` | La página anunciaba una plataforma de staging. `/.git/HEAD` devolvió `refs/heads/main`; `/api/guest` respondió 404. |
| Recuperación del repositorio | Prueba de `git clone` y, al fallar el protocolo smart HTTP, uso de `git-dumper` | Se reconstruyó el único commit visible y se recuperaron tres archivos rastreados. |
| Análisis de código y contenido | Lectura de `README.md`, `app.js` e `index.html` | El README conservaba una bandera de staging; el JavaScript era un stub sin llamada efectiva al API. |
| Validación y cierre | Envío de la bandera en TryHackMe; escaneo completo de puertos | Sala completada. El escaneo completo confirmó que solo `22/tcp` y `8080/tcp` estaban abiertos. No se documenta acceso root porque no se consiguió ni era parte del objetivo. |

## Cadena técnica

1. Nmap identificó el servicio web y el directorio Git expuesto.
2. La respuesta `200 OK` de `/.git/HEAD` confirmó que los metadatos del repositorio eran legibles.
3. `git clone` devolvió 404: que los archivos internos se publiquen por HTTP no implica que exista el endpoint de clonación de Git.
4. `git-dumper` solicitó los objetos Git publicados, reconstruyó el árbol y permitió inspeccionar el contenido rastreado.
5. La bandera de staging encontrada en el README se validó en la sala. No se copia a los archivos públicos de este laboratorio.

## Lecciones y mitigaciones

- No incluir `.git/` en el directorio publicado por el servidor web. La configuración que oculta su listado no impide el acceso a rutas conocidas.
- Desplegar un artefacto limpio y comprobar en CI/CD que no contenga `.git`, archivos de desarrollo ni secretos.
- Tratar cualquier secreto que haya llegado a un commit como expuesto: retirarlo del código no invalida los objetos históricos; hay que revocarlo o rotarlo.
- Evitar almacenar banderas, contraseñas, tokens o datos de staging en archivos rastreados.
- Restringir SSH según la necesidad operativa y usar autenticación adecuada. En esta práctica no se autenticó por SSH.

## Estructura del laboratorio

```text
01-Informes/                 Informe técnico completo
02-Reconocimiento/           Escaneos y notas sanitizadas
03-Explotacion/              Recuperación y análisis del repositorio
04-Imagenes/                 Portada FANTASMA del laboratorio
05-Evidencias/publico/       Evidencias sin banderas ni secretos
05-Evidencias/privado/       Solo para evidencias locales; contenido ignorado por Git
06-Comandos/                 Comandos usados y explicación
README.md
.gitignore
```

## Archivos

- [Informe técnico](01-Informes/INFORME-TECNICO.md)
- [Reconocimiento](02-Reconocimiento/RECONOCIMIENTO.md)
- [Análisis del repositorio](03-Explotacion/ANALISIS-REPOSITORIO.md)
- [Resultado de shell y escalada](03-Explotacion/RESULTADO-ESCALADA.md)
- [Evidencias públicas](05-Evidencias/publico/HALLAZGOS.md)
- [Comandos explicados](06-Comandos/COMANDOS.md)

## Nota de publicación

La IP puede cambiar cuando TryHackMe reinicia la instancia. La carpeta original reconstruida con `git-dumper` puede contener la bandera; se conserva solo localmente y está excluida del repositorio. Revisa siempre que no haya secretos en el área de preparación antes de publicar evidencias de una máquina.
