# Evidencias públicas — Room 404

Esta carpeta contiene evidencia sanitizada. El valor de la bandera, el repositorio reconstruido íntegro y cualquier dato privado se mantienen fuera de GitHub.

## Evidencias verificables

1. El servidor web identificó la página Byte Lotus y la versión Werkzeug/Python.
2. Nmap detectó accesible el directorio `/.git/`.
3. `/.git/HEAD` respondió `200 OK` y señaló `refs/heads/main`.
4. `git-dumper` reconstruyó tres archivos del commit inicial.
5. El README recuperado contenía la bandera web; se validó en TryHackMe. El valor se omite.
6. El escaneo completo confirmó como puertos abiertos `22/tcp` y `8080/tcp`.

Consulta [RECONOCIMIENTO.md](../../02-Reconocimiento/RECONOCIMIENTO.md) y [INFORME-TECNICO.md](../../01-Informes/INFORME-TECNICO.md) para el detalle y las limitaciones.
