# Resultado de shell y escalada

## Estado

**No se obtuvo una shell ni acceso root.** La sala Room 404 quedó completada mediante el hallazgo web: recuperación del repositorio Git publicado y validación de la bandera almacenada en el README.

## Por qué no se documenta una escalada

El objetivo observado de esta máquina era la bandera web. La evidencia disponible no demuestra ejecución de comandos en el servidor, acceso SSH autenticado ni una ruta local de escalada. El puerto 22 estaba abierto, pero no se probaron credenciales. Una petición posterior a `/booking` expiró cuando la instancia ya no respondía; esto no constituye acceso al sistema.

Por tanto, el resultado correcto para este informe es **completado en el alcance web, sin root**. No se atribuyen privilegios ni técnicas que no se hayan comprobado.
