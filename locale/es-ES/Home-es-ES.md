- [Overview](#overview)
  * [Credits](#credits)
  * [Contributions](#contributions)
- [DHIS2 Requirements](#dhis2-requirements)

Español
## Overview

Bienvenido al manual de usuario de *MetaData Synchronization* (MDSync)

Si trabajas dentro del ecosistema DHIS2, ya sabes que cada instancia de DHIS2 es un entorno autónomo, y compartir datos y metadatos a través de múltiples implementaciones puede ser un proceso complejo y laborioso.

MDSync es una aplicación DHIS2 que ha sido concebida y diseñada para simplificar y automatizar el proceso de envío de datos y metadatos desde una instancia de DHIS2 a una o varias otras implementaciones de DHIS2, por diferentes que sean.

Esta herramienta te ahorrará mucho tiempo y esfuerzo al sincronizar datos y metadatos entre diversas instancias de DHIS2.


![Intro/eng.png](Intro/eng.png)

*MD Sync* can synchronize:

- Metadatos
- Eventos
- Datos Agregados


***
<img align="left" width="32" height="32" src="icons/warning.png">

*Una instancia de MD Sync puede enviar datos a otras instancias (push) o recuperar datos de otras instancias (pull). En este documento, asumimos que estamos configurando una instancia local para enviar datos hacia otras instancias.*

***

A través de esta guía aprenderás a instalarlo y utilizarlo en tus procesos.

Primero, una descripción general rápida de esta guía:

- [Configuración de la instancia](Instance-configuration-Basics-es-es) aprenderás a configurar la instancia de destino.
- [Mapping](Mapping-DHIS2-instances-es-es) es un función muy importante que te permite sincronizar datos entre instancias con diferentes metadatos
- El es una guía completa para aprender cómo crear procesos de sincronización para datos agregados, eventos y metadatos.
- Finalmente la  [sección de reglas](Synchronization-Rules-es-es) explica cómo guardar y programar sincronizaciones.
- [History](History-es-es) is about keeping track of the synching operations you have made.

    El flujo de trabajo de configuración y uso típico con sincronización de metadatos implica estos pasos y requiere diferentes roles: Sysadmin, DHIS admin, MDSync configurator y MDSync *run-only user*

  
<img src="Intro/workflow.png" width="auto" height="480">

Con este diagrama en mente, ahora este panel principal cobra más sentido.

![Intro/Untitled.png](Intro/Untitled.png)

### Credits

Este trabajo ha sido financiado por el [Programa Global de Malaria de la](https://www.who.int/malaria/en/) Organización Mundial de la Salud. Si te gusta, contáctales para agradecerselo ;)

### Contribuciones

Como cualquier otro software EyeSeeTea, este es de código abierto (Licencia Pública General GNU v3.0) Úsalo bajo tu propia responsabilidad tanto como desees.

El código fuente está [disponible en github](https://github.com/EyeSeeTea/metadata-synchronization). Estamos muy contentos de recibir cualquier contribución, así que, si tienes algo que aportar, no dudes en enviarnos tu código.

## Requisitos DHIS2

MetaData Synchronization is compatible with DHIS2 V2.30 to 2.34