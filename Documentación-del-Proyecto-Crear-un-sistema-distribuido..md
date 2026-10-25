<html>
<body>
<!--StartFragment--><h1>Sistema Distribuido de Alta Disponibilidad y Resiliencia</h1><h2>1. Introducción</h2><p>El objetivo de este proyecto es ejecutar la aplicación distribuida proporcionada por el profesor y mejorar su arquitectura siguiendo las indicaciones del archivo <code dir="ltr">ToDo.md</code>. El trabajo se centra en reforzar la disponibilidad de los servicios de datos y mejorar la forma en que la aplicación se conecta a ellos.</p><p>Las mejoras solicitadas se dividen en tres partes:</p><ul><li><strong>MongoDB (punto 2.1):</strong> configurar un Replica Set para contar con varios nodos y permitir la elección de un nuevo nodo primario si el actual deja de estar disponible.</li><li><strong>Redis (puntos 2.2 y 2.3):</strong> configurar replicación y Sentinel para supervisar el servicio, además de revisar los mecanismos de persistencia solicitados.</li><li><strong>GaleraDB (todo el punto 3):</strong> incorporar ProxySQL, configurar el enrutamiento de consultas y ajustar el uso de las conexiones entre la aplicación y la base de datos.</li></ul><p>En esta documentación se describen las herramientas utilizadas, la preparación del entorno y las modificaciones realizadas. Al final se dejan espacios para agregar el diagrama de la arquitectura y las evidencias de las pruebas de funcionamiento y tolerancia a fallos.</p><hr><h2>2. Herramientas utilizadas</h2><p>Para preparar, modificar y ejecutar el proyecto se utilizaron varias herramientas. Cada una cumple una función diferente dentro del flujo de trabajo.</p><h3>2.1 Docker Desktop</h3><p><strong>Docker Desktop</strong> se utilizó para ejecutar y administrar los contenedores que componen el sistema distribuido. Desde esta herramienta es posible revisar qué contenedores están activos, consultar sus estados y acceder a sus registros.</p><p>El proyecto utiliza varios servicios separados en contenedores, por lo que Docker permite levantar la infraestructura como un conjunto en lugar de tener que iniciar cada componente manualmente.</p><h3>2.2 Visual Studio Code</h3><p><strong>Visual Studio Code</strong> se utilizó como editor principal para explorar las carpetas del repositorio, revisar el código y modificar los archivos de configuración.</p><p>Desde el editor se trabajó con archivos como <code dir="ltr">docker-compose.yml</code>, <code dir="ltr">docker-compose.mine.yml</code>, las configuraciones de HAProxy y los archivos relacionados con la aplicación y las bases de datos.</p><h3>2.3 Terminal de Visual Studio Code y PowerShell</h3><p>La terminal se utilizó para ejecutar comandos de Git y Docker, iniciar los servicios, consultar el estado de los contenedores y realizar las pruebas.</p><p>Algunos comandos utilizados durante el trabajo fueron:</p><pre dir="ltr"><code>git clone https://github.com/tuxtter/distributedsystems.git
cd distributedsystems
code .</code></pre><p>Para iniciar los servicios con Docker Compose se utiliza el archivo de configuración elegido para la ejecución:</p><pre dir="ltr"><code>docker compose -f docker-compose.yml up -d</code></pre><p>Para revisar los contenedores en ejecución:</p><pre dir="ltr"><code>docker ps --format "table {{.Names}}\t{{.Status}}"</code></pre><p>La terminal también se utilizó para detener temporalmente contenedores durante las pruebas, con el fin de observar cómo respondía el sistema cuando alguno de sus componentes dejaba de estar disponible.</p><h3>2.4 Git y GitHub</h3><p><strong>Git</strong> se utilizó para clonar el repositorio base y trabajar con los archivos del proyecto. <strong>GitHub</strong> es la plataforma donde se encuentra el repositorio original y donde se publicará la documentación del trabajo en la Wiki.</p><p>Repositorio utilizado:</p><p><a href="https://github.com/tuxtter/distributedsystems"><span><span>https://github.com/tuxtter/distributedsystems</span></span></a></p><h3>2.5 Archivos de configuración y documentación del proyecto</h3><p>Durante la revisión se utilizaron los archivos de configuración y la documentación incluidos en el repositorio, especialmente <code dir="ltr">ToDo.md</code>, que contiene los puntos que debían atenderse.</p><p>Entre las carpetas principales del proyecto se encuentran:</p><div><div><div>
Carpeta o archivo | Función dentro del proyecto
-- | --
application/ | Código de la API desarrollada en Node.js y sus archivos de configuración.
database/ | Scripts SQL relacionados con la base de datos.
haproxy/ | Configuración de los balanceadores y del enrutamiento de conexiones.
keepalived/ | Configuración relacionada con la alta disponibilidad de los balanceadores.
nagios/ | Archivos de configuración para el monitoreo de los servicios.
resilience-lab/ | Material y herramientas para las pruebas de carga y resiliencia.
web/ | Archivos del frontend y configuración de Nginx.
ToDo.md | Lista de tareas y mejoras solicitadas para la arquitectura.
docker-compose.yml | Definición de servicios, redes y configuraciones de la infraestructura.
docker-compose.mine.yml | Archivo Compose alternativo utilizado durante el trabajo.

</div></div></div><hr><h2>7. Conclusión</h2><p>El proyecto consiste en ejecutar una aplicación distribuida y mejorar su arquitectura de acuerdo con los puntos indicados en el archivo <code dir="ltr">ToDo.md</code>. Para trabajar en él se utilizaron Docker Desktop para ejecutar los servicios, Visual Studio Code para revisar y modificar los archivos, y la terminal para iniciar los contenedores y realizar las pruebas.</p><p>Las mejoras se concentran en la configuración de un Replica Set para MongoDB, la replicación y supervisión de Redis, los mecanismos de persistencia AOF y RDB, y el uso de ProxySQL con GaleraDB para administrar las conexiones y el enrutamiento de consultas.</p><p>El diagrama de arquitectura y las evidencias de las pruebas se incorporarán en sus respectivos apartados. Esto permitirá mostrar cómo está organizado el sistema y qué sucede cuando se simula la caída de alguno de sus componentes.</p><p>La finalidad de las pruebas es comprobar el comportamiento real de la aplicación ante los fallos, identificar posibles dependencias y verificar si las mejoras implementadas cumplen con los requisitos del proyecto.</p><hr><h2>8. Referencias</h2><ul><li><a href="https://github.com/tuxtter/distributedsystems"><span><span>Repositorio base del proyecto</span></span></a></li><li><a href="https://docs.docker.com/compose/"><span><span>Documentación de Docker Compose</span></span></a></li><li><a href="https://www.mongodb.com/docs/manual/replication/"><span><span>Documentación de MongoDB Replication</span></span></a></li><li><a href="https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/"><span><span>Documentación de Redis Sentinel</span></span></a></li><li><a href="https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/"><span><span>Documentación de Redis Persistence</span></span></a></li><li><a href="https://proxysql.com/documentation/"><span><span>Documentación de ProxySQL</span></span></a></li><li><a href="https://galeracluster.com/library/documentation/"><span><span>Documentación de Galera Cluster</span></span></a></li><li><a href="https://www.nagios.org/documentation/"><span><span>Documentación de Nagios</span></span></a></li></ul><!--EndFragment-->
</body>
</html>Sistema Distribuido de Alta Disponibilidad y Resiliencia
1. Introducción
El objetivo de este proyecto es ejecutar la aplicación distribuida proporcionada por el profesor y mejorar su arquitectura siguiendo las indicaciones del archivo ToDo.md. El trabajo se centra en reforzar la disponibilidad de los servicios de datos y mejorar la forma en que la aplicación se conecta a ellos.

Las mejoras solicitadas se dividen en tres partes:
- MongoDB (punto 2.1): configurar un Replica Set para contar con varios nodos y permitir la elección de un nuevo nodo primario si el actual deja de estar disponible.
- Redis (puntos 2.2 y 2.3): configurar replicación y Sentinel para supervisar el servicio, además de revisar los mecanismos de persistencia solicitados.
- GaleraDB (todo el punto 3): incorporar ProxySQL, configurar el enrutamiento de consultas y ajustar el uso de las conexiones entre la aplicación y la base de datos.
En esta documentación se describen las herramientas utilizadas, la preparación del entorno y las modificaciones realizadas. Al final se dejan espacios para agregar el diagrama de la arquitectura y las evidencias de las pruebas de funcionamiento y tolerancia a fallos.
2. Herramientas utilizadas
Para preparar, modificar y ejecutar el proyecto se utilizaron varias herramientas. Cada una cumple una función diferente dentro del flujo de trabajo.
2.1 Docker Desktop
Docker Desktop se utilizó para ejecutar y administrar los contenedores que componen el sistema distribuido. Desde esta herramienta es posible revisar qué contenedores están activos, consultar sus estados y acceder a sus registros.

El proyecto utiliza varios servicios separados en contenedores, por lo que Docker permite levantar la infraestructura como un conjunto en lugar de tener que iniciar cada componente manualmente.
2.2 Visual Studio Code
Visual Studio Code se utilizó como editor principal para explorar las carpetas del repositorio, revisar el código y modificar los archivos de configuración.

Desde el editor se trabajó con archivos como docker-compose.yml, docker-compose.mine.yml, las configuraciones de HAProxy y los archivos relacionados con la aplicación y las bases de datos.
2.3 Terminal de Visual Studio Code y PowerShell
La terminal se utilizó para ejecutar comandos de Git y Docker, iniciar los servicios, consultar el estado de los contenedores y realizar las pruebas.

Algunos comandos utilizados durante el trabajo fueron:
git clone https://github.com/tuxtter/distributedsystems.git
cd distributedsystems
code .
Para iniciar los servicios con Docker Compose se utiliza el archivo de configuración elegido para la ejecución:
docker compose -f docker-compose.yml up -d
Para revisar los contenedores en ejecución:
docker ps --format "table {{.Names}}\t{{.Status}}"
La terminal también se utilizó para detener temporalmente contenedores durante las pruebas, con el fin de observar cómo respondía el sistema cuando alguno de sus componentes dejaba de estar disponible.
2.4 Git y GitHub
Git se utilizó para clonar el repositorio base y trabajar con los archivos del proyecto. GitHub es la plataforma donde se encuentra el repositorio original y donde se publicará la documentación del trabajo en la Wiki.

Repositorio utilizado:

https://github.com/tuxtter/distributedsystems
2.5 Archivos de configuración y documentación del proyecto
Durante la revisión se utilizaron los archivos de configuración y la documentación incluidos en el repositorio, especialmente ToDo.md, que contiene los puntos que debían atenderse.

Entre las carpetas principales del proyecto se encuentran:
Carpeta o archivo	Función dentro del proyecto
application/	Código de la API desarrollada en Node.js y sus archivos de configuración.
database/	Scripts SQL relacionados con la base de datos.
haproxy/	Configuración de los balanceadores y del enrutamiento de conexiones.
keepalived/	Configuración relacionada con la alta disponibilidad de los balanceadores.
nagios/	Archivos de configuración para el monitoreo de los servicios.
resilience-lab/	Material y herramientas para las pruebas de carga y resiliencia.
web/	Archivos del frontend y configuración de Nginx.
ToDo.md	Lista de tareas y mejoras solicitadas para la arquitectura.
docker-compose.yml	Definición de servicios, redes y configuraciones de la infraestructura.
docker-compose.mine.yml	Archivo Compose alternativo utilizado durante el trabajo.


Importante: antes de ejecutar comandos o tomar capturas, se debe identificar cuál archivo Compose contiene la configuración que se está probando. Los archivos docker-compose.yml y docker-compose.mine.yml pueden definir configuraciones diferentes; por eso, no deben considerarse equivalentes sin revisar su contenido.

3. Preparación del entorno de desarrollo
3.1 Clonar el repositorio
Primero se descargó el repositorio base proporcionado por el profesor. Para hacerlo, se abrió una terminal y se ejecutaron los siguientes comandos:
git clone https://github.com/tuxtter/distributedsystems.git
cd distributedsystems
El primer comando descarga los archivos del proyecto y el segundo permite entrar a la carpeta que se acaba de crear.
3.2 Abrir el proyecto en Visual Studio Code
Desde la carpeta del repositorio se ejecutó:
code .
Esto abrió el proyecto en Visual Studio Code, desde donde se pudieron explorar las carpetas, consultar el código y realizar los cambios necesarios.
3.3 Revisar el archivo ToDo.md
Antes de realizar las modificaciones, se revisó el archivo ToDo.md para identificar los componentes que debían mejorarse.

Los puntos que guiaron el trabajo fueron:
1. MongoDB: punto 2.1.
2. Redis: puntos 2.2 y 2.3.
3. GaleraDB: todo el punto 3.
A partir de estas indicaciones se revisaron los archivos de configuración relacionados con los servicios y se prepararon los cambios correspondientes.
3.4 Iniciar la infraestructura con Docker
Con Docker Desktop en ejecución, se utilizó Docker Compose para iniciar los servicios definidos en el archivo elegido.
docker compose -f docker-compose.yml up -d
El parámetro -d permite dejar los contenedores ejecutándose en segundo plano y continuar utilizando la terminal.

Para revisar el estado de los contenedores se ejecutó:
docker ps --format "table {{.Names}}\t{{.Status}}"
Esta revisión permite identificar qué servicios están activos y cuáles necesitan atención. Que un contenedor aparezca en ejecución no significa necesariamente que toda la aplicación esté funcionando correctamente, por lo que también se debe comprobar la página web y los servicios que utiliza.
4. Modificaciones y mejoras solicitadas en el ToDo.md
En esta sección se documentan las mejoras realizadas para atender los puntos indicados por el profesor. Cada apartado explica el objetivo de la modificación y los archivos o componentes relacionados.
4.1 MongoDB — Punto 2.1: Replica Set
Objetivo: evitar que la base de datos dependa de un único nodo y permitir que el servicio pueda recuperarse cuando el nodo primario deje de estar disponible.

Para atender este punto, se trabajó en la configuración de un Replica Set de MongoDB llamado rs0, compuesto por tres nodos. También se contemplaron los archivos necesarios para la autenticación entre los miembros y la inicialización del conjunto.

Los elementos relacionados con esta mejora son:
- mongo/keyfile: archivo utilizado para la autenticación interna entre los nodos de MongoDB.
- mongo/rs-init.sh: script destinado a inicializar el Replica Set.
- Los tres servicios de MongoDB definidos en la configuración de Docker Compose.
- La cadena de conexión utilizada por la aplicación para conectarse al conjunto.
La intención es que la aplicación conozca los miembros del Replica Set y pueda identificar el nodo primario disponible. Si el primario falla, MongoDB puede elegir otro siempre que se cumplan las condiciones necesarias para la elección.

¿Qué se busca conseguir?

Que la pérdida de uno de los nodos no implique automáticamente que la aplicación deje de consultar las reseñas almacenadas en MongoDB. Este comportamiento debe comprobarse mediante las pruebas de tolerancia a fallos descritas más adelante.

Archivos y evidencias que se documentarán:
- Configuración de los nodos MongoDB en Docker Compose.
- Archivo de autenticación y script de inicialización.
- Cadena de conexión de la API.
- Capturas o registros que permitan verificar el estado del Replica Set.
La presencia de tres contenedores no demuestra por sí sola que el Replica Set esté funcionando. También hay que comprobar que los tres nodos estén asociados al conjunto y que la aplicación utilice correctamente esa configuración.

4.2 Redis — Punto 2.2: Replicación y Sentinel
Objetivo: mejorar la disponibilidad del servicio Redis mediante una instancia principal, réplicas y mecanismos de supervisión que permitan detectar fallos.

Para este punto se trabajó en la configuración de Redis y en la incorporación de tres servicios Sentinel. Redis Sentinel supervisa el nodo principal y puede coordinar la promoción de una réplica cuando detecta que el maestro dejó de estar disponible y se cumplen las condiciones de quórum.

Los componentes relacionados con esta mejora son:
- redis/redis.conf: configuración del servicio Redis.
- redis/sentinel-1.conf.
- redis/sentinel-2.conf.
- redis/sentinel-3.conf.
- Los servicios de Redis y Sentinel definidos en Docker Compose.
¿Qué se busca conseguir?

Reducir la dependencia de una sola instancia de Redis y facilitar la recuperación del servicio ante la caída del nodo principal.

La aplicación también debe estar preparada para descubrir o utilizar el nodo principal vigente. Por eso, la configuración de Sentinel y la conexión utilizada por la API deben revisarse en conjunto.

Archivos y evidencias que se documentarán:
- Configuración de la instancia principal y sus réplicas.
- Configuración de los tres Sentinel.
- Estado de los servicios durante el funcionamiento normal.
- Resultado de las pruebas al detener la instancia principal.
4.3 Redis — Punto 2.3: Persistencia de datos
Objetivo: atender el requisito de persistencia de Redis mediante los mecanismos AOF y RDB indicados en el ToDo.md.

Para este apartado se revisó la configuración de persistencia de Redis:
- AOF (Append Only File): registra las operaciones de escritura para facilitar la recuperación de los datos.
- RDB (Redis Database Snapshots): genera instantáneas de los datos almacenados en determinados intervalos o condiciones.
Ambos mecanismos tienen propósitos relacionados con la recuperación, pero funcionan de manera diferente. AOF conserva un registro de operaciones, mientras que RDB guarda una representación de los datos en un momento determinado.

La configuración debe comprobarse en el archivo de Redis que realmente utiliza el contenedor. Si el servicio está configurado como una caché descartable y tiene desactivada la persistencia, esa configuración debe distinguirse de la mejora solicitada y revisarse antes de considerar completado el punto.

¿Qué se busca conseguir?

Que la configuración de Redis cumpla el requisito de persistencia indicado por el profesor y que su comportamiento después de reiniciar el servicio pueda comprobarse con una prueba controlada.

Archivos y evidencias que se documentarán:
- Parámetros AOF y RDB de la configuración activa.
- Estado de los volúmenes utilizados por Redis, si corresponde.
- Resultado de una prueba de reinicio y comprobación de los datos.
4.4 GaleraDB — Punto 3: ProxySQL, enrutamiento y conexiones
Objetivo: mejorar la forma en que la aplicación se conecta al clúster GaleraDB, evitar la dependencia directa de un único nodo y atender los requisitos del punto 3 del ToDo.md.
4.4.1 Incorporación de ProxySQL
Se trabajó en la incorporación de ProxySQL como intermediario entre la aplicación Node.js y los nodos de GaleraDB.

En lugar de depender directamente de un único servidor de base de datos, la aplicación puede conectarse al proxy, que administra el acceso a los servidores configurados.

En la configuración utilizada para esta mejora, ProxySQL contempla:
- Puerto 6033 para las conexiones de consulta.
- Puerto 6032 para la administración.
Los puertos y las reglas efectivas deben confirmarse en el archivo de configuración y en la definición de servicios que se ejecuta en Docker.
4.4.2 Separación de lecturas y escrituras
El Read/Write Split busca diferenciar las consultas que leen información de aquellas que modifican datos.
- Lecturas: consultas como SELECT, que recuperan información.
- Escrituras: operaciones como INSERT, UPDATE y DELETE, que modifican los datos.
La intención es distribuir las lecturas entre los nodos configurados para esa función y dirigir las escrituras al destino apropiado, manteniendo la coherencia con la configuración de GaleraDB.

Para que esta mejora funcione, las reglas de ProxySQL deben coincidir con la manera en que la aplicación envía las consultas. Por eso, no basta con definir puertos distintos: es necesario verificar la configuración del proxy y las conexiones que utiliza el código de la API.
4.4.3 Pool de conexiones
También se revisó el uso del pool de conexiones de la aplicación. Un pool permite reutilizar conexiones con la base de datos y controlar cuántas conexiones pueden utilizarse simultáneamente.

El requisito de esta mejora contempla configurar connectionLimit: 20 en el pool de la API y ajustar el límite correspondiente en ProxySQL para evitar una cantidad excesiva de conexiones durante las pruebas de carga.

El valor efectivo debe confirmarse en el archivo application/index.js utilizado para construir la imagen de Docker. Después de modificarlo, es necesario reconstruir o actualizar el contenedor para que el cambio se aplique.

¿Qué se busca conseguir con las mejoras de GaleraDB?
- Evitar que la API dependa directamente de un único nodo.
- Centralizar el enrutamiento de conexiones mediante ProxySQL.
- Distribuir las lecturas de acuerdo con las reglas configuradas.
- Dirigir las escrituras al destino correspondiente.
- Controlar las conexiones simultáneas desde la aplicación.
- Comprobar el comportamiento de la base de datos cuando uno de sus nodos deja de estar disponible.
Archivos y evidencias que se documentarán:
- Configuración de ProxySQL.
- Definición de los nodos GaleraDB y del servicio proxy en Docker Compose.
- Configuración del pool de conexiones de la API.
- Registros y trazas obtenidos durante las pruebas.
5. Diagrama de la arquitectura
En este apartado se agregará el diagrama de la arquitectura final del sistema distribuido. El diagrama se elaborará con una herramienta externa y se incorporará a la Wiki cuando esté listo.

Debe mostrar las tres capas del sistema, los balanceadores y los servicios principales, así como las relaciones entre la aplicación, MongoDB, Redis y GaleraDB/ProxySQL.

Espacio reservado para el diagrama:
<!-- Insertar aquí el diagrama de la arquitectura final. -->


Nota: reemplazar images/diagrama-arquitectura.png por la ruta real de la imagen cuando se agregue al repositorio o a la Wiki.
6. Pruebas de funcionamiento y tolerancia a fallos
En este apartado se documentarán las pruebas realizadas para comprobar que el sistema distribuido continúa funcionando cuando uno o varios nodos dejan de estar disponibles.

Cada prueba deberá incluir el objetivo, el procedimiento, el resultado observado y una captura o registro como evidencia. Se dejará constancia de lo que realmente sucedió, sin asumir que el resultado esperado se cumplió hasta verificarlo.
6.1 Comprobación del funcionamiento normal
Objetivo: verificar que la página web y los servicios principales funcionan antes de detener cualquier nodo.

Procedimiento:
1. Iniciar la arquitectura mediante Docker Compose.
2. Comprobar el estado de los contenedores.
3. Abrir la página web desde el navegador.
4. Realizar las operaciones necesarias para confirmar que la aplicación puede consultar los datos.
Resultado observado: pendiente de completar.

Evidencia: espacio reservado para captura de pantalla.
<!-- Insertar aquí la captura del funcionamiento normal. -->

6.2 Prueba de MongoDB: caída de dos nodos
Objetivo: comprobar si la aplicación puede seguir consultando las reseñas cuando dos nodos de MongoDB dejan de estar disponibles y el tercer nodo conserva las condiciones necesarias para atender las solicitudes.

Procedimiento previsto:
1. Confirmar que los tres nodos MongoDB se encuentran operativos y que el Replica Set está configurado correctamente.
2. Abrir la página y comprobar que las reseñas se muestran normalmente.
3. Detener de manera controlada los nodos mongodb1 y mongodb2.
4. Volver a consultar las reseñas desde la página web.
5. Revisar el estado del nodo restante, los registros de MongoDB y la respuesta de la aplicación.
Resultado esperado: la página debería seguir mostrando las reseñas si el nodo restante puede atender las operaciones requeridas y la aplicación está correctamente conectada al Replica Set.

Resultado observado: pendiente de completar después de ejecutar la prueba.

Evidencias: espacios reservados para capturas de la página web, el estado de los contenedores y los registros de MongoDB.
<!-- Insertar aquí las capturas de la prueba de MongoDB. -->

La continuidad depende de la configuración del Replica Set, de la elección del primario y de la conexión de la API. No debe darse por garantizada únicamente porque mongodb3 continúe ejecutándose.

6.3 Pruebas de Redis
Objetivo: observar el comportamiento de la aplicación cuando la instancia principal de Redis deja de estar disponible.

Procedimiento previsto:
1. Comprobar que Redis y los servicios Sentinel se encuentran operativos.
2. Consultar la página para verificar el acceso al catálogo.
3. Detener la instancia principal de Redis.
4. Consultar nuevamente el catálogo y revisar los registros de Redis, Sentinel y la API.
5. Documentar si Sentinel promueve una réplica y si la aplicación continúa atendiendo las solicitudes.
Resultado observado: pendiente de completar.

Evidencia: espacio reservado para capturas y registros.
<!-- Insertar aquí las capturas de la prueba de Redis. -->

6.4 Pruebas de GaleraDB y ProxySQL
Objetivo: verificar si la aplicación puede seguir accediendo a los datos cuando uno de los nodos de GaleraDB deja de estar disponible.

Procedimiento previsto:
1. Comprobar que GaleraDB y ProxySQL se encuentran operativos.
2. Consultar información desde la página web.
3. Detener de forma controlada uno de los nodos, por ejemplo galera1.
4. Realizar una nueva consulta que permita comprobar el acceso a la base de datos.
5. Revisar los registros del proxy y la respuesta de la aplicación.
6. Si corresponde, probar también una operación de escritura en un entorno controlado.
Resultado observado: pendiente de completar.

Evidencia: espacio reservado para capturas de la página web, los contenedores y los registros de ProxySQL.
<!-- Insertar aquí las capturas de la prueba de GaleraDB. -->

6.5 Resumen de las pruebas
Prueba	Componente afectado	Resultado observado	Evidencia
Funcionamiento normal	Arquitectura completa	Pendiente	Pendiente
Caída de dos nodos	MongoDB	Pendiente	Pendiente
Caída del nodo principal	Redis / Sentinel	Pendiente	Pendiente
Caída de un nodo	GaleraDB / ProxySQL	Pendiente	Pendiente
Pruebas adicionales	Por definir	Pendiente	Pendiente


7. Conclusión
El proyecto consiste en ejecutar una aplicación distribuida y mejorar su arquitectura de acuerdo con los puntos indicados en el archivo ToDo.md. Para trabajar en él se utilizaron Docker Desktop para ejecutar los servicios, Visual Studio Code para revisar y modificar los archivos, y la terminal para iniciar los contenedores y realizar las pruebas.

Las mejoras se concentran en la configuración de un Replica Set para MongoDB, la replicación y supervisión de Redis, los mecanismos de persistencia AOF y RDB, y el uso de ProxySQL con GaleraDB para administrar las conexiones y el enrutamiento de consultas.

El diagrama de arquitectura y las evidencias de las pruebas se incorporarán en sus respectivos apartados. Esto permitirá mostrar cómo está organizado el sistema y qué sucede cuando se simula la caída de alguno de sus componentes.

La finalidad de las pruebas es comprobar el comportamiento real de la aplicación ante los fallos, identificar posibles dependencias y verificar si las mejoras implementadas cumplen con los requisitos del proyecto.
8. Referencias
- [Repositorio base del proyecto](https://github.com/tuxtter/distributedsystems)
- [Documentación de Docker Compose](https://docs.docker.com/compose/)
- [Documentación de MongoDB Replication](https://www.mongodb.com/docs/manual/replication/)
- [Documentación de Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
- [Documentación de Redis Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [Documentación de ProxySQL](https://proxysql.com/documentation/)
- [Documentación de Galera Cluster](https://galeracluster.com/library/documentation/)
- [Documentación de Nagios](https://www.nagios.org/documentation/)