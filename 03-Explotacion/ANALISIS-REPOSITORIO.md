# Recuperación y análisis del repositorio Git

## 1. Comprobar la exposición

Nmap identificó `/.git/` en el puerto web. La lectura directa de `/.git/HEAD` confirmó la referencia `refs/heads/main`. Esto permitió comprobar que el servidor estaba entregando archivos de control de versiones.

## 2. Por qué falló `git clone`

Se probó la URL `http://10.65.167.16:8080/.git`. La operación devolvió 404. El comando `git clone` necesita un endpoint de transporte Git; que el servidor exponga los archivos sueltos dentro de `.git` no significa que implemente ese transporte.

## 3. Recuperación con git-dumper

`pipx run git-dumper` recorrió las rutas conocidas, descargó el índice, referencias y objetos accesibles y reconstruyó el árbol en `02-Reconocimiento/git-dump/`. La herramienta consiguió hacer checkout de un único commit.

Archivos reconstruidos:

- `README.md`: descripción interna de la aplicación y una bandera de staging.
- `app.js`: stub de interfaz; declara `/api/guest`, pero no realiza una petición al API.
- `index.html`: página estática de BYTE LOTUS.

## 4. Resultado

La bandera web estaba almacenada en el README dentro del repositorio recuperado y se validó en TryHackMe. Por seguridad y por el protocolo FANTASMA, su valor no aparece en ningún archivo público de este repositorio.

La copia completa `git-dump/` debe permanecer local. El `.gitignore` la excluye para impedir publicar por accidente el README con la bandera.
