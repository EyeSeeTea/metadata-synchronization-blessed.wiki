# Manual Sync / Data / Aggregated data
* [Select Aggregated dataset](#select-aggregated-dataset)
- [Guided process](#guided-process)
    + [1 Organisation units](#1-organisation-units)
    + [2 Period](#2-period)
    + [3 Category options](#3-category-options)
    + [4 Aggregation](#4-aggregation)
    + [5 Instance Selection](#5-instance-selection)
    + [6 Summary](#6-summary)
- [Synchronization Results](#synchronization-results)

**→ MetaData Synchronization /  Aggregated data sync / Manual Sync**

## Seleccionar conjunto de datos agregados

La sincronización de conjuntos de datos es similar a la sincronización de eventos.

MD Sync mostrará una pantalla con una lista de objetos de metadatos. Para facilitar la búsqueda, puedes filtrar estos objetos por nombre, por tipo de metadatos y por fecha de la última actualización.

***
<img align="left" width="32" height="32" src="icons/warning.png">

*¿No encuentras lo que buscas? Puede haber varias páginas dentro de esta pantalla. Verifica la sección debajo de los resultados de la búsqueda.*
***

![Manual%20Sync%20Data%20Aggregated%20data/dataset_sync_main.png](Manual%20Sync%20Data%20Aggregated%20data/dataset_sync_main.png)

***
<img align="left" width="32" height="32" src="icons/pointing.png">

*Observa que no necesitas sincronizar un conjunto de datos completo, dentro de esta ventana puedes desplegar el conjunto de datos y seleccionar/anular la selección de los elementos dentro del conjunto de datos. Esto es útil para la anonimización de datos o simplemente para enviar solo la información significativa a la instancia de destino.*
***

Después de seleccionar los elementos que deseas sincronizar, inicia el proceso, haciendo clic en el botón de sincronización (esquina inferior derecha). La ventana modal de sincronización aparecerá para guiar en 6 pasos. Exploremos el proceso:

![Manual%20Sync%20Data%20Aggregated%20data/wizzard_exported.gif](Manual%20Sync%20Data%20Aggregated%20data/wizzard_exported.gif)

1. Selecciona la unidad organizativa para la que se sincronizarán los conjuntos de datos
2. Selecciona el período de datos que deben sincronizarse
3. Opciones de categoría. Selección manual opcional.
4. Agregado de eventos (opcional)
5. Selecciona la instancia destino
6. Por último, ejecuta la sincronización o guárdala como regla

# Guided process

### 1 Organisation units

Este primer paso te permite filtrar los datos agregados según la unidad organizativa en la que se registraron. Haz clic en cada unidad organizativa que necesites sincronizar o utiliza los selectores de la derecha para ayudarte con las selecciones múltiples.

![Manual%20Sync%20Data%20Aggregated%20data/dataset_sync_OU.png](Manual%20Sync%20Data%20Aggregated%20data/dataset_sync_OU.png)

***
<img align="left" width="32" height="32" src="icons/warning.png">

Al seleccionar una unidad organizativa (OU) en el árbol: observa que seleccionar una OU principal no significa que estás seleccionando todas sus secundarias.

Este comportamiento es diferente cuando eliges agregar datos en el [paso 4](#4-aggregation)
***

### 2 Period

At this step you select the aggregated data based on its date. You can choose a pre-defined period of time or introduce the start and end date.

![Manual%20Sync%20Data%20Aggregated%20data/Period.png](Manual%20Sync%20Data%20Aggregated%20data/Period.png)

### 3 Category options
Puedes elegir entre sincronizar *todas las opciones de categoría de atributos* o elegir una selección manual y decidir cuál.

Al hacer una selección manual, aparece un nuevo panel con el subconjunto de opciones de categoría que están vinculadas a los metadatos que has seleccionado.

Solo los datos con las categorías seleccionadas en el panel lateral derecho se enviarán a la instancia de destino

![Manual%20Sync%20Data%20Aggregated%20data/Untitled.png](Manual%20Sync%20Data%20Aggregated%20data/Untitled.png)

### 4 Aggregation

Aunque ya estamos sincronizando datos agregados, en este paso podemos realizar una agregación adicional.

Cuando la habilitas, esta agregación ocurrirá en dos dimensiones: temporal y espacial al mismo tiempo. Dentro de este paso, tú eliges la agregación temporal (porque la agregación espacial está definida por las Unidades Organizativas que seleccionaste en el paso 1). Por ejemplo, pensemos en lo que sucede cuando seleccionas *Agregación Mensual* en este paso y previamente seleccionaste tres OU.



![Manual%20Sync%20Data%20Aggregated%20data/dataset_sync_OU.png](Manual%20Sync%20Data%20Aggregated%20data/dataset_sync_OU.png)

El resultado es que enviará datos agregados correspondientes a las tres unidades organizativas seleccionadas y todos los elementos secundarios por mes. Por lo tanto, toma las unidades organizativas seleccionadas en el paso uno y agrega la información de sí misma y de los elementos secundarios en el nivel de esa unidad organizativa.

Si no seleccionas la agregación, los datos no incluirán unidades organizativas secundarias.

### 5 Selección de instancia

En este paso, selecciona la instancia de destino donde se enviarán los datos agregados.


![Manual%20Sync%20Data%20Aggregated%20data/Untitled%201.png](Manual%20Sync%20Data%20Aggregated%20data/Untitled%201.png)

**Advanced options:**

- Dry run: Para pruebas. Realiza un intento sin aplicar cambios en la instancia de destino.
- Nuevo y actualizaciones / NUEVO / Actualizaciones.
    - **Nuevo**: only synchronizes new data
    - **Actualizaciones**:  Sincroniza solo los datos que han cambiado de origen a destino
    - **Nuevo y Actualizaciones**: Ambos

### 6 Resumen**

Este paso te muestra la lista de acciones involucradas en la sincronización. Como en otros tipos de sincronización, puedes elegir entre:

- Sincronizar ahora
- [Guardar como regla](Synchronization-Rules-es-eS)
- O descargar el JSON que contiene el archivo.

# Synchronization Results

Cuando finalizas el proceso, el "Informe de resultados de sincronización" proporciona un resumen del resultado con la siguiente información:

- Resumen: cuántos valores se sincronizaron (eliminaron, actualizaron, removieron, crearon) o ignoraron
- Estadísticas de datos: la lista de los elementos de datos creados/actualizados/eliminados ... con la cantidad de valores de datos (no desagregados por opciones de categoría)
- Respuesta JSON: la respuesta sin procesar de la instancia de destino.


![Manual%20Sync%20Data%20Aggregated%20data/Untitled%202.png](Manual%20Sync%20Data%20Aggregated%20data/Untitled%202.png)

![Manual%20Sync%20Data%20Aggregated%20data/Untitled%203.png](Manual%20Sync%20Data%20Aggregated%20data/Untitled%203.png)

![Manual%20Sync%20Data%20Aggregated%20data/Untitled%204.png](Manual%20Sync%20Data%20Aggregated%20data/Untitled%204.png)

***
<img align="left" width="32" height="32" src="icons/link.png">

*Los informes de todos los intentos de sincronización se guardan en la [history section](history-es-es)*
***