
## Scenarios / use cases

Es posible que te preguntes cómo MD Sync puede hacer tu vida más fácil, pues bien, a continuación, podrás encontrar algunos de los principales casos de uso. ¡Echa un vistazo y contáctanos si tienes un nuevo caso de uso!


### *Propagación de metadatos en un sistema complejo de multi-instancias DHIS2.*

Las plataformas complejas de DHIS2 suelen estar compuestas por varias instancias (DEV, DEV-CONTINUOUS, PREPROD, PROD ...), cada instancia tiene su propósito y, por lo tanto, es ligeramente diferente a las demás. El flujo de trabajo generalmente comienza con los metadatos desarrollados en DEV y luego migrados a PREPROD o PROD, para finalmente migrar a PROD cuando todo se ya está correcto. Cuando los nuevos metadatos están listos para ser publicados, es necesario mover un paquete de metadatos con sus dependencias de DEV a PROD. Es importante que solo determinadas partes de los metadatos con las dependencias deseadas se puedan mover de una instancia a otra.

MDSync permite a los administradores crear perfiles de metadatos, guardarlos y luego sincronizarlos con una o varias instancias.


### Mantener un árbol de OU único en todas las instancias DHIS2

Tener un árbol de OU único sincronizado de forma permanente en varias instancias de DHIS2 puede resultar complicado y normalmente requiere muchas transferencias manuales de Unidades Organizativas (OU, Organization Units). Con MDSync podemos mantener el árbol completo de OU sincronizado en todas las plataformas.



### Transferencia de datos entre diferentes instancias de DHIS2

Los países u organizaciones pueden haber creado una infraestructura compuesta por varias instancias DHIS2. Por ejemplo, las organizaciones internacionales pueden tener diferentes instancias implementadas en diferentes niveles (regional, nacional) y pueden necesitar transferir datos entre ellas. En estas situaciones, los UID de los metadatos y las OU de las diferentes instancias pueden ser diferentes, lo que dificulta el intercambio de datos entre ellos. La aplicación MD Sync permite intercambiar datos entre diferentes instancias de DHIS2. Lo hace mapeando los metadatos de estas instancias y aplicando la transformación necesaria a medida que los datos se envían de una instancia a otra.

### Compartir datos anónimos

Hay diferentes situaciones en las que los datos deben compartirse entre instancias de DHIS2, pero a la vez contienen información que no debe compartirse. Por ejemplo, un programa tiene el nombre, el sexo y la edad de las personas entre la información recopilada, pero el resto de los datos del programa deben compartirse. Al usar MD Sync, es posible excluir siempre un cierto tipo de metadatos durante el proceso de sincronización.


### Administrar datos dentro de la misma instancia DHIS2

MD Sync puede cambiar el tipo de datos dentro de las mismas instancias de DHIS2. Por ejemplo, si los datos de la misma enfermedad se recopilan a través de un programa de seguimiento (tracker) en un distrito piloto y se agregan en otro, MD sync puede enviar datos de seguimiento a un DataSet
