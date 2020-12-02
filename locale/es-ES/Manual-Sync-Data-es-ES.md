# Sincronización Manual / Datos

La sincronización de eventos enviará elementos de datos desde la instancia de origen a la instancia de destino.

Dentro de esta sección explicamos la interfaz de sincronización manual, pero, si creas una sincronización de datos directamente como regla, el proceso **es el mismo** con un par de pasos adicionales

***
<img align="left" width="32" height="32" src="icons/warning.png">

si los metadatos en la instancia de origen y destino son diferentes, entonces necesitas mapear tus metadatos antes de intentar cualquier operación de sincronización de datos.  [Lea más sobre el proceso de mapeo aquí](Mapping-DHIS2-instances-es-es)

***

![Manual%20Sync%20Data/eng.png](Manual%20Sync%20Data/eng.png)

Un par de casos de uso comunes:

- un país que envía a una región los datos que ha recopilado para un programa específico.
- Sincronizar datos entre instancias de desarrollo y producción

*MD Sync* te permite sincronizar :

- **Datos agregados** (Dataset)
- **Eventos** (Programas) con:
    - **Indicadores**: La fórmula para ese indicador se calculará localmente y en el destino recibirán el resultado.
    - **Data** **elements**

El proceso es similar en ambos casos. Lee sobre esto aquí:

[Manual Sync / Data / Events Synchronization](Events-Synchronization-es-es)

[Manual Sync / Data / Aggregated data](Aggregated-data-Synchronization-es-es)