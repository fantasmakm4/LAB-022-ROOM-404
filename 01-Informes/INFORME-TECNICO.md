# Informe técnico — LAB-022 Room 404

## 1. Ficha

- **Plataforma:** TryHackMe.
- **Máquina:** Room 404 — Byte Lotus.
- **IP observada:** `10.65.167.16` (dinámica).
- **Puertos abiertos:** `22/tcp` (SSH) y `8080/tcp` (HTTP/Werkzeug).
- **Resultado:** sala completada tras recuperar y validar la bandera web.
- **Acceso al sistema:** no se obtuvo shell ni acceso `root`; no eran necesarios para el objetivo web de la sala.

## 2. Resumen ejecutivo

La aplicación de staging permitía acceder desde HTTP al directorio `/.git/`. La exposición de `HEAD`, el índice y los objetos Git hizo posible reconstruir el repositorio con `git-dumper`. El historial recuperado contenía un commit y los archivos `README.md`, `app.js` e `index.html`. El README incluía una bandera de staging, cuyo valor no se publica en este informe.

La causa principal fue desplegar el directorio de control de versiones junto con los archivos públicos del sitio. La exposición permite recuperar no solo el código actual, sino también contenido rastreado en objetos e historial.

## 3. Alcance y método

La revisión se limitó a la máquina de TryHackMe asignada, a la web en `8080/tcp`, a la comprobación de `/.git/` y a la inspección de los objetos de ese repositorio. Se emplearon Nmap, `curl`, `pipx run git-dumper` y Git. No se probaron credenciales contra SSH ni se realizó explotación del sistema operativo.

## 4. Hallazgos

### H-01 — Repositorio Git accesible desde la web

**Severidad:** alta para una aplicación real; en esta máquina, hallazgo intencional de la práctica.

Nmap reconoció `http-git` en `10.65.167.16:8080`. La solicitud a `/.git/HEAD` obtuvo `200 OK` y devolvió la referencia `refs/heads/main`. Aunque `git clone` devolvió 404, `git-dumper` recuperó el contenido Git publicado y ejecutó el checkout local.

**Impacto:** lectura del código y de datos que hayan quedado almacenados en objetos del repositorio. En esta sala, el README recuperado contenía la bandera web. El valor se omite de la copia pública.

**Remediación:** eliminar `.git/` del artefacto desplegado; bloquear el acceso a rutas ocultas en el servidor; desplegar solo archivos necesarios; revisar los objetos e historial por secretos y revocar cualquier credencial que haya sido expuesta.

### H-02 — Información de staging en archivos rastreados

El README del repositorio recuperado identificaba el proyecto como staging e incluía un dato de la sala que no debía llegar a producción. El archivo `app.js` era un stub: declaraba `/api/guest` y solo escribía un mensaje en consola. La ruta `/api/guest` respondió 404.

**Remediación:** mantener datos de prueba fuera de los repositorios y usar escaneo de secretos antes de cada despliegue. Eliminar un dato de un commit posterior no borra necesariamente las versiones anteriores.

## 5. Evidencia y validación

- La web principal respondió `200 OK` y mostró la marca BYTE LOTUS y la referencia a staging.
- `/.git/HEAD` respondió `200 OK` y señaló `refs/heads/main`.
- `git-dumper` reconstruyó los tres archivos rastreados del commit inicial.
- La bandera encontrada se validó en TryHackMe y se omitió de esta publicación.
- El escaneo completo mostró abiertos únicamente `22/tcp` y `8080/tcp`.
- El intento posterior de solicitar `/booking` expiró cuando la instancia ya no aceptaba conexiones; no se considera un resultado explotable ni se infiere contenido de esa ruta.

## 6. Conclusión

El objetivo web quedó completado al recuperar la bandera desde el repositorio publicado accidentalmente. La práctica demuestra que servir el directorio `.git` permite reconstruir un proyecto aun cuando el endpoint de clonación convencional no esté habilitado. No se obtuvo acceso de sistema ni root; la sala se documenta como una resolución web, de acuerdo con su objetivo.
