# instance configuration / Mapping DHIS2 instances' metadata
- [Why mapping?](#why-mapping-)
- [How to map](#how-to-map)
  * [Set Mapping (Manual mapping)](#set-mapping--manual-mapping-)
  * [Mapping Organisational Units](#mapping-organisational-units)
  * [Auto-map element](#auto-map-element)
  * [Exclude mapping](#exclude-mapping)
  * [Reset mapping to default values](#reset-mapping-to-default-values)
  * [Related metadata mapping](#related-metadata-mapping)
  * [Validate mapping](#validate-mapping)

# ¿Por qué realizar un mapeo?

El mapeo es una de las funciones más potentes de MetaDataSync. Hay muchas situaciones en las que nuestra instancia de destino tiene metadatos diferentes que los mostrados por nuestra instancia de origen. Esto puede ocurrir cuando:

- Estas enviando datos o metadatos desde una instancia de desarrollo a una instancia de producción. En estos casos, DEV y PROD se desincronizan fácilmente, pudiendo causar una gran diferencia que podría plantear al publicar nuevos desarrollos.
- Cuando se recopilan datos de tópicos como un programa o una enfermedad, específicos de diferentes instancias (por ejemplo, instancias de diferentes países). Por ejemplo, necesitas combinar datos que se recopilaron en el contexto de un programa específico, pero luego los investigadores se dan cuenta de que la información podría ser útil para otro programa. Aunque los metadatos no son los mismos, los datos se pueden sincronizar utilizando esta función de mapeo.
- Cuando hay diferentes niveles de detalle en dos instancias. (Por ejemplo, si la instancia de origen contiene datos agregados en 5 grupos de edad y la instancia de destino en solo 2)
- Cuando necesitas sincronizar programas que se implementan de manera ligeramente diferente en diferentes unidades organizativas.

En estas situaciones, enviar datos de una instancia a otra es un proceso desafiante. MD Sync te permite superar esta dificultad. Toma datos de la instancia de origen y aplica la transformación necesaria para que la instancia de destino pueda recibirlos según la asignación de metadatos que has generado previamente.

# Cómo realizar un Mapeo**

La asignación se realiza entre la instancia de origen y cada instancia de destino. Por lo tanto, MD Sync guardará una asignación por instancia de destino. Para acceder a la configuración del mapeo lo hacemos desde:

**→ MetaData Synchronization /  Destination Instance Settings/ 3 Dots menu/ Metadata Mapping**

![instance%20configuration%20Mapping%20DHIS2%20instances/5_Screenshot_2020-07-09_at_12.53.43.png](instance%20configuration%20Mapping%20DHIS2%20instances/5_Screenshot_2020-07-09_at_12.53.43.png)

- Hay tres secciones diferentes según el tipo de datos que deseas enviar, es posible que debas mapear:
    - Metadatos **agregados** , incluidos elementos de datos, opciones de categoría e indicadores
    - **Programas** (eventos) Programas, elementos de datos, indicadores
    - **Unidades organizativas**

- **El mapeo global** complementa las secciones anteriores. Se utiliza para crear asignaciones de metadatos que aparecen con frecuencia. A veces, hay conjuntos de opciones o categorías que se aplican a diferentes elementos de datos. ¿Tienes que realizar un nuevo mapeo para uno de estos elementos cada vez que aparece? No, simplemente agrega ese mapeo como un mapeo global entre instancias y siempre se aplicará. Si es necesario, luego puedes sobrescribir este mapeo para datos específicos.


![instance%20configuration%20Mapping%20DHIS2%20instances/eng.png](instance%20configuration%20Mapping%20DHIS2%20instances/eng.png)

***
<img align="left" width="32" height="32" src="icons/ok.png">

 El *Mapping* puede ser o manual o *auto-mapping*. Consulta las siguientes secciones para aprender a realizar mapeos.
***

Dentro de cada una de las secciones de mapeo, tenemos la lista con todos los objetos de metadatos disponibles para mapeo.


![instance%20configuration%20Mapping%20DHIS2%20instances/Untitled.png](instance%20configuration%20Mapping%20DHIS2%20instances/Untitled.png)

Para cada elemento estas son las opciones:


![instance%20configuration%20Mapping%20DHIS2%20instances/Untitled%201.png](instance%20configuration%20Mapping%20DHIS2%20instances/Untitled%201.png)

***
<img align="left" width="32" height="32" src="icons/pointing.png">

*Recuerda que estamos definiendo el mapeo para una única instancia de destino.*

***


## Configurar un mapeo (Manual)

1. **Select source metadata object**
Selecciona el objeto de metadatos en la instancia de origen y haz clic en el icono "ID mapeado" (o la opción "Establecer un mapeo" en el menú de tres puntos)
2.  **Busca el ID de la instancia de destino que se asigna al elemento de metadatos en la instancia de origen.**
Después de seleccionar el elemento de origen, MD Sync recuperará los metadatos de la instancia de destino y te permitirá elegir los elementos de datos en la instancia de destino que se correlacionan con él.

    ![instance%20configuration%20Mapping%20DHIS2%20instances/Untitled%202.png](instance%20configuration%20Mapping%20DHIS2%20instances/Untitled%202.png)

    Esa ventana modal contiene la lista de objetos de metadatos de la instancia de destino. Elige el que deseas mapear. Para objetos sin metadatos vinculados, este es el final del proceso: el mapeo está terminado.

    ![instance%20configuration%20Mapping%20DHIS2%20instances/mapping_ok.gif](instance%20configuration%20Mapping%20DHIS2%20instances/mapping_ok.gif)

3. **Mapeo de metadatos relacionados**

Hay algunos elementos de datos para los que necesitas hacer un mapeo adicional. Si hay objetos de metadatos relacionados para mapear (por ejemplo, opciones u opciones de categoría), aparecerá una señal de alerta junto al objeto mapeado.

![instance%20configuration%20Mapping%20DHIS2%20instances/Untitled%203.png](instance%20configuration%20Mapping%20DHIS2%20instances/Untitled%203.png)

Solo necesitas indicar una asignación adicional porque los metadatos relacionados también deben traducirse a los metadatos del sistema de destino. Para hacer eso:

1. Haz clic en el icono para solucionar el problema.
2. Se mostrará una nueva ventana con la lista de metadatos relacionados. El icono de alerta indica los objetos que deben arreglarse.
3. Al hacer clic nuevamente en el icono de alerta de un objeto, se muestra otra lista con los objetos disponibles en la instancia de destino.
4. Selecciona el objeto de destino para finalizar este mapeo de metadatos relacionado.


![instance%20configuration%20Mapping%20DHIS2%20instances/fix_mapping_optionset2.gif](instance%20configuration%20Mapping%20DHIS2%20instances/fix_mapping_optionset2.gif)

***
<img align="left" width="32" height="32" src="icons/pointing.png">

*Si el conjunto de opciones o el combo de opciones de categoría que estás mapeando se aplica a más de un elemento de datos, se recomienda mapearlo desde la ventana Global. Todos los mapas realizados en global se aplicarán a todos los elementos de metadatos en las instancias.*
***
## Mapeo de Unidades Organizativas**

Un caso ligeramente especial de mapeo es el mapeo de *Unidades Organizativas* (mapeo de OU). Si hay diferencias entre las Unidades Organizacionales en las instancias, con el mapeo de OU podemos definir un mapeo entre una OU de origen y una OU de destino.

![instance%20configuration%20Mapping%20DHIS2%20instances/Untitled%204.png](instance%20configuration%20Mapping%20DHIS2%20instances/Untitled%204.png)

Sigue estos pasos para crear un mapeo de OU:

1. Selecciona la OU en la instancia de origen.
2. Haz clic en el ícono "Establecer Mapeo"
3. Selecciona la OU de la instancia destino.

## Mapeo Automático de Elementos**

MD Sync puede mapear automáticamente objetos de metadatos por ti. En lugar de permitirte seleccionar manualmente el objeto en la instancia de destino, se buscará automáticamente el objeto correspondiente. Lo hace mediante:

1. La búsqueda de objetos de metadatos en la instancia de destino que tienen los mismos UID que los de la instancia de origen.
2. Si no hay coincidencia, busca objetos de metadatos con el mismo código
3. Si ninguno de los pasos anteriores arroja un buen candidato, utiliza un algoritmo de "mejor esfuerzo" para buscar objetos de metadatos con nombres similares

Para realizar este mapeo automático, selecciona tantos elementos como necesites mapear y luego selecciona el *menú de tres puntos (o haz clic derecho) → Elemento de mapeo automático*

En el siguiente clip, el mapeo automático logra fácilmente encontrar un elemento de datos de destino con un nombre ligeramente diferente porque comparten el mismo UID:


![instance%20configuration%20Mapping%20DHIS2%20instances/automapping.gif](instance%20configuration%20Mapping%20DHIS2%20instances/automapping.gif)

## Exclude mapping

Al configurar una [operación de sincronización (Manual-Sync-Data-es-ES) puedes elegir qué elementos de datos vas a sincronizar y cuáles no deseas sincronizar. Pero ahora imagina que hay un elemento de datos que **nunca** deseas sincronizar con una instancia de destino, por ejemplo, el nombre o las identificaciones de una persona. En este caso, no es necesario que excluyas ese elemento manualmente de cada sincronización, puedes excluirlo de todas las sincronizaciones de la página de mapeo. Cuando excluyes un elemento de datos para una instancia de destino en particular, ese elemento siempre se ignorará durante el proceso de sincronización.

## Reset mapping to default values

Devuelve el mapeo al estado predeterminado: _no mapeado_.

***
<img align="left" width="32" height="32" src="icons/warning.png">

*Ten en cuenta que, si no hay mapeo, la sincronización asumirá que existen los mismos metadatos en la instancia de destino. Si ese no es el caso, el proceso arrojará un error, con un registro detallado que explica cuáles son los metadatos inconsistentes.*


***

## Related metadata mapping

![instance%20configuration%20Mapping%20DHIS2%20instances/Untitled%205.png](instance%20configuration%20Mapping%20DHIS2%20instances/Untitled%205.png)

Esta opción contextual solo aparece para objetos mapeados con metadatos relacionados. Está diseñado para el mapeo manual de conjuntos de opciones y opciones de categoría.

Este es un ejemplo de mapeo de metadatos relacionados. Al hacer clic en ID mapeado, puedes editar el mapeo si es necesario.

![instance%20configuration%20Mapping%20DHIS2%20instances/related_metadata_modal.png](instance%20configuration%20Mapping%20DHIS2%20instances/related_metadata_modal.png)

Aparece una nueva ventana con los objetos de metadatos relacionados: Asígnalos con los mismos tres pasos:

1. Selecciona el objeto de origen
2. Has clic en el ícono de establecer un mapeo
3. Selecciona el objeto de destino

***
<img align="left" width="32" height="32" src="icons/pointing.png">

*Después de crear el mapeo, es posible configurar el mismo mapeo como mapeo global seleccionando la opción del menú contextual "hacer este mapeo global"*

***

![instance%20configuration%20Mapping%20DHIS2%20instances/Untitled%206.png](instance%20configuration%20Mapping%20DHIS2%20instances/Untitled%206.png)

## Validar el mapeo

Esta opción contextual solo aparece para objetos ya mapeados.