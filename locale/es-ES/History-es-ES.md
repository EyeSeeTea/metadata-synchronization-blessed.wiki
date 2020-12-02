# History

Para todos los diferentes tipos de sincronización (eventos, datos agregados y metadatos) hay una sección de historial. Todos los intentos de sincronización (sincronizaciones manuales o ejecuciones de reglas de sincronización) se almacenan en un historial.

![History/Untitled.png](History/Untitled.png)

Puedes filtrar los elementos del historial por regla o por estado (éxito, error). Cada entrada almacena la misma información que aparece al final de la sincronización.

- Estado: Éxito, error.
- Resumen: Cuántos valores se sincronizaron (eliminaron, actualizaron, removieron, crearon) o ignoraron,
- Respuesta JSON: La respuesta sin procesar de la instancia remota.
- Estadísticas de datos (solo para datos agregados y eventos) La lista de elementos de datos creados/actualizados/eliminados ... con la cantidad de valores de datos (no desagregados por *category options*)

![History/Untitled%201.png](History/Untitled%201.png)

El historial es un registro detallado que hace que el proceso sea más replicable. Es especialmente útil durante sincronizaciones complejas donde puede ser fácil perder la noción de lo que se hace y lo que falta.


![History/history.gif](History/history.gif)