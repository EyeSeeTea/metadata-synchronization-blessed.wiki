# Installation

MD Sync se puede instalar en cualquier instancia DHIS2 existente en la versión 2.30 y posteriores. Se instala mediante el Administrador de aplicaciones integrado. La última versión de la aplicación se puede encontrar aquí en formato zip:

 [https://github.com/EyeSeeTea/metadata-synchronization-blessed/releases](https://github.com/EyeSeeTea/metadata-synchronization-blessed/releases)

En el repositorio de GitHub encontrarás todas las versiones de MD Sync, asegúrate de tener siempre la última versión. Para descargar el archivo zip para una versión determinada, simplemente haz clic en "metadata-synchronization.zip" debajo de cada sección de "Activos".

Una vez que tengas el archivo zip en tu ordenador, visita la aplicación "Administración de aplicaciones" en tu instancia DHIS2 y carga el archivo que acabas de descargar desde GitHub.


![Installation/Untitled.png](Installation/Untitled.png)

Una vez que finalice la carga, podrás acceder a la aplicación MD Sync desde el menú de aplicaciones que puedes encontrar en la barra de búsqueda.

![Installation/Untitled%201.png](Installation/Untitled%201.png)

# Installing updates

Para instalar una actualización de la aplicación, visita "Administración de Aplicaciones" en tu instancia DHIS2 y carga el archivo actualizado desde la página de versiones en GitHub.

![Installation/Untitled%202.png](Installation/Untitled%202.png)

Puedes verificar si la aplicación que has instalado en tu instancia está actualizada comparando el número de versión, que es incremental, con la numeración de versión principal, secundaria y de parche. Por ejemplo, 2.0.1 es más reciente que 2.0.0 y 2.1.0 es más nuevo que 2.0.1.

### Database upgrades

Después de actualizar la aplicación, en algunos casos es necesario actualizar tu base de datos interna antes de poder utilizar la actualización. Ese procedimiento de actualización se denomina "migración" dentro de la aplicación y aparecerá antes de iniciar la aplicación como un cuadro de diálogo solo cuando se necesite actualizar la base de datos.

![Installation/Untitled%203.png](Installation/Untitled%203.png)

Antes de la actualización, se creará una copia de seguridad de la base de datos como medida de seguridad. No cierres el navegador web mientras la actualización está en proceso.

Las migraciones solo deberían durar unos minutos, pero esto depende de la complejidad de la tarea y la cantidad de datos que hayas creado dentro de MD Sync. Una vez que hayas terminado, podrás seguir usando la aplicación.

![Installation/Untitled%204.png](Installation/Untitled%204.png)

Dado que el proceso de migración es bastante delicado, recomendamos al usuario que ha actualizado la aplicación que acceda y se asegure de que no haya migraciones pendientes. De esta forma, ningún otro usuario que visite MD Sync verá esta página de error.