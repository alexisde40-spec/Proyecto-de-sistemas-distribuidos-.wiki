![alt](url)<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sistema Distribuido de Alta Disponibilidad y Resiliencia</h1>
<h2>1. Introducción</h2>
<p>En este proyecto se trabajó con una arquitectura de sistema distribuido de tres capas, con el objetivo de ejecutar el proyecto proporcionado por el profesor y realizar diferentes mejoras para aumentar su disponibilidad, tolerancia a fallos y capacidad de recuperación.</p>
<p>El trabajo se realizó tomando como referencia el archivo <code>ToDo.md</code>, donde se encuentran las actividades y mejoras que deben implementarse en los diferentes componentes de la arquitectura.</p>
<p>Los principales componentes trabajados fueron:</p>
<ul>
<li><strong>MongoDB:</strong> punto 2.1 del <code>ToDo.md</code>.</li>
<li><strong>Redis:</strong> puntos 2.2 y 2.3 del <code>ToDo.md</code>.</li>
<li><strong>GaleraDB:</strong> todo el punto 3 del <code>ToDo.md</code>.</li>
</ul>
<p>Además de realizar las modificaciones de configuración, se prepararon diferentes pruebas para comprobar el comportamiento del sistema cuando alguno de sus nodos deja de estar disponible.</p>
<p>La documentación está organizada de la siguiente manera:</p>
<ol>
<li>Herramientas utilizadas.</li>
<li>Preparación del entorno.</li>
<li>Ejecución inicial del proyecto.</li>
<li>Revisión del archivo <code>ToDo.md</code>.</li>
<li>Mejoras realizadas en MongoDB.</li>
<li>Mejoras realizadas en Redis.</li>
<li>Persistencia de Redis.</li>
<li>Mejoras realizadas en GaleraDB.</li>
<li>Implementación de ProxySQL.</li>
<li>Configuración de lectura y escritura.</li>
<li>Configuración del pool de conexiones.</li>
<li>Ejecución de la arquitectura modificada.</li>
<li>Diagrama de la arquitectura.</li>
<li>Pruebas de tolerancia a fallos.</li>
<li>Resultados de las pruebas.</li>
<li>Conclusión.</li>
</ol>
<hr>
<h1>2. Herramientas utilizadas</h1>
<p>Para desarrollar, modificar, ejecutar y probar el proyecto se utilizaron diferentes herramientas. Cada una cumplió una función específica durante el desarrollo.</p>
<h2>2.1 Docker Desktop</h2>
<p>Para ejecutar el sistema distribuido se utilizó <strong>Docker Desktop</strong>, ya que permite crear, iniciar, detener y administrar los diferentes contenedores que forman parte de la arquitectura.</p>
<p>Docker fue una de las herramientas principales del proyecto debido a que los diferentes servicios de la aplicación se ejecutan mediante contenedores.</p>
<p>Durante el desarrollo se utilizó Docker Desktop para:</p>
<ul>
<li>Ejecutar los servicios del sistema.</li>
<li>Comprobar el estado de los contenedores.</li>
<li>Iniciar y detener servicios.</li>
<li>Revisar los logs de los contenedores.</li>
<li>Comprobar que los diferentes componentes estuvieran funcionando.</li>
<li>Simular la caída de determinados nodos durante las pruebas.</li>
</ul>
<p>También permitió observar de forma visual los contenedores que forman parte de la infraestructura y comprobar cuáles se encontraban activos.</p>
<hr>
<h2>2.2 Visual Studio Code</h2>
<p>Se utilizó <strong>Visual Studio Code</strong> como editor principal para revisar la estructura del proyecto, analizar los archivos de configuración y realizar las modificaciones necesarias.</p>
<p>Desde Visual Studio Code se trabajó directamente con los archivos relacionados con Docker, MongoDB, Redis, GaleraDB, balanceadores y la aplicación.</p>
<p>Entre las principales carpetas del proyecto se encuentran:</p>
<pre><code class="language-text">application/
database/
haproxy/
keepalived/
mongo/
redis/
nagios/
resilience-lab/
web/
</code></pre>
<p>También se revisaron archivos importantes como:</p>
<pre><code class="language-text">docker-compose.yml
ToDo.md
</code></pre>
<p>Visual Studio Code permitió tener una visión general de cómo estaba organizado el proyecto y facilitó la modificación de los diferentes archivos de configuración.</p>
<hr>
<h2>2.3 Terminal y PowerShell</h2>
<p>La terminal se utilizó para ejecutar los diferentes comandos necesarios durante el desarrollo y las pruebas.</p>
<p>Desde la terminal se realizaron tareas como:</p>
<ul>
<li>Clonar el repositorio.</li>
<li>Acceder a la carpeta del proyecto.</li>
<li>Abrir el proyecto en Visual Studio Code.</li>
<li>Levantar los contenedores.</li>
<li>Revisar el estado de los servicios.</li>
<li>Detener contenedores.</li>
<li>Consultar información de los servicios.</li>
<li>Realizar pruebas de funcionamiento.</li>
<li>Simular la caída de diferentes nodos.</li>
</ul>
<h3>Clonar el repositorio</h3>
<p>El proyecto se obtuvo mediante Git utilizando:</p>
<pre><code class="language-bash">git clone https://github.com/tuxtter/distributedsystems.git
</code></pre>
<p>Después se ingresó a la carpeta del proyecto:</p>
<pre><code class="language-bash">cd distributedsystems
</code></pre>
<h3>Abrir el proyecto en Visual Studio Code</h3>
<p>Para abrir directamente la carpeta del proyecto:</p>
<pre><code class="language-bash">code .
</code></pre>
<h3>Comprobar los contenedores</h3>
<p>Para revisar los contenedores que se encuentran ejecutándose:</p>
<pre><code class="language-bash">docker ps --format "table {{.Names}}\t{{.Status}}"
</code></pre>
<h3>Detener un contenedor</h3>
<p>Durante las pruebas se utilizó:</p>
<pre><code class="language-bash">docker stop NOMBRE_DEL_CONTENEDOR
</code></pre>
<p>Este comando permitió detener determinados servicios de forma controlada para comprobar cómo responde el sistema ante la pérdida de un nodo.</p>
<hr>
<h2>2.4 Git y GitHub</h2>
<p>Se utilizó <strong>Git</strong> para clonar y administrar el código del proyecto, mientras que <strong>GitHub</strong> se utilizó como plataforma para almacenar el repositorio y documentar el trabajo realizado.</p>
<p>El repositorio base utilizado fue:</p>
<pre><code class="language-text">https://github.com/tuxtter/distributedsystems
</code></pre>
<p>Git también permite mantener un registro de los cambios realizados durante el desarrollo del proyecto.</p>
<hr>
<h2>2.5 Archivos de configuración y documentación</h2>
<p>Durante la revisión del proyecto se utilizaron los archivos de configuración y documentación incluidos en el repositorio.</p>
<p>Uno de los archivos más importantes fue:</p>
<pre><code class="language-text">ToDo.md
</code></pre>
<p>Este archivo contiene los puntos que debían atenderse para mejorar la arquitectura.</p>
<p>También se revisaron diferentes carpetas y archivos relacionados con los servicios de la infraestructura.</p>

Carpeta o archivo | Función dentro del proyecto
-- | --
application/ | Código de la API desarrollada en Node.js y sus archivos de configuración.
database/ | Scripts SQL relacionados con la base de datos.
haproxy/ | Configuración de los balanceadores y del enrutamiento de conexiones.
keepalived/ | Configuración relacionada con la alta disponibilidad de los balanceadores.
nagios/ | Archivos de configuración para el monitoreo de los servicios.
resilience-lab/ | Material y herramientas para las pruebas de carga y resiliencia.
web/ | Archivos del frontend y configuración de Nginx.
mongo/ | Configuraciones y scripts relacionados con MongoDB.
redis/ | Configuraciones relacionadas con Redis y Sentinel.
ToDo.md | Lista de tareas y mejoras solicitadas para la arquitectura.
docker-compose.yml | Definición de servicios y configuración de la infraestructura original.
docker-compose.yml | Archivo Compose utilizado para las modificaciones realizadas durante el proyecto.


<hr>
<h1>3. Preparación del entorno</h1>
<p>Antes de comenzar con las modificaciones se preparó el entorno de trabajo.</p>
<p>El primer paso fue obtener el repositorio proporcionado por el profesor mediante Git:</p>
<pre><code class="language-bash">git clone https://github.com/tuxtter/distributedsystems.git
</code></pre>
<p>Después se ingresó al directorio:</p>
<pre><code class="language-bash">cd distributedsystems
</code></pre>
<p>Una vez dentro del proyecto, se abrió en Visual Studio Code:</p>
<pre><code class="language-bash">code .
</code></pre>
<p>Desde Visual Studio Code se revisó la estructura de carpetas y archivos para identificar los diferentes componentes de la arquitectura.</p>
<p>También se inició Docker Desktop para poder ejecutar los contenedores y observar su estado durante el desarrollo.</p>
<hr>
<h1>4. Ejecución inicial del proyecto</h1>
<p>Antes de realizar modificaciones, primero se ejecutó el proyecto original para comprobar su funcionamiento y conocer cómo estaba organizada la arquitectura.</p>
<p>La intención de esta primera ejecución fue verificar que los servicios proporcionados por el profesor funcionaran correctamente antes de comenzar a realizar cambios.</p>
<p>Para levantar los servicios se utilizó Docker Compose:</p>
<pre><code class="language-bash">docker compose up -d
</code></pre>
<p>Después se comprobó el estado de los contenedores:</p>
<pre><code class="language-bash">docker ps --format "table {{.Names}}\t{{.Status}}"
</code></pre>
<p>También se utilizó Docker Desktop para comprobar visualmente los contenedores que estaban activos.</p>
<p>Esta primera ejecución permitió identificar los diferentes componentes del sistema y comprender la relación entre las capas de la arquitectura.</p>
<hr>
<h1>5. Revisión del archivo <code>ToDo.md</code></h1>
<p>Después de comprobar el funcionamiento inicial del proyecto, se revisó el archivo <code>ToDo.md</code>.</p>
<p>Este archivo contiene los puntos que debían implementarse para mejorar la arquitectura.</p>
<p>Los principales cambios solicitados fueron:</p>
<h3>MongoDB</h3>
<ul>
<li>Punto <strong>2.1</strong>.</li>
</ul>
<h3>Redis</h3>
<ul>
<li>Punto <strong>2.2</strong>.</li>
<li>Punto <strong>2.3</strong>.</li>
</ul>
<h3>GaleraDB</h3>
<ul>
<li>Todo el <strong>punto 3</strong>.</li>
</ul>
<p>A partir de estos requisitos se realizaron las modificaciones necesarias en los archivos de configuración y en <code>docker-compose.yml</code>.</p>
<hr>
<h1>6. Mejoras realizadas en MongoDB</h1>
<h2>6.1 Objetivo</h2>
<p>El objetivo del punto <strong>2.1</strong> fue mejorar la disponibilidad de MongoDB y evitar que una sola instancia se convierta en un punto único de fallo.</p>
<p>Para esto se implementó un <strong>Replica Set de MongoDB compuesto por tres nodos</strong>.</p>
<p>Los nodos utilizados fueron:</p>
<pre><code class="language-text">mongodb1
mongodb2
mongodb3
</code></pre>
<p>El Replica Set fue denominado:</p>
<pre><code class="language-text">rs0
</code></pre>
<hr>
<h2>6.2 Configuración del Replica Set</h2>
<p>La arquitectura de MongoDB quedó organizada de la siguiente manera:</p>
<pre><code class="language-text">                MongoDB Replica Set
                       rs0
                        |
        +---------------+---------------+
        |               |               |
        v               v               v
    mongodb1        mongodb2        mongodb3
     Primary        Secondary       Secondary
</code></pre>
<p>El nodo que actúa como <code>Primary</code> puede cambiar dependiendo del estado del Replica Set.</p>
<p>Los otros nodos mantienen una copia de los datos y participan en el funcionamiento del conjunto.</p>
<hr>
<h2>6.3 Archivo de autenticación</h2>
<p>Para permitir la comunicación segura entre los miembros del Replica Set se creó:</p>
<pre><code class="language-text">mongo/keyfile
</code></pre>
<p>Este archivo se utiliza como mecanismo de autenticación entre los nodos de MongoDB.</p>
<p>También se establecieron permisos restringidos sobre el archivo.</p>
<hr>
<h2>6.4 Script de inicialización</h2>
<p>Para automatizar la creación del Replica Set se creó:</p>
<pre><code class="language-text">mongo/rs-init.sh
</code></pre>
<p>Este script permite inicializar el Replica Set <code>rs0</code> y registrar los diferentes miembros:</p>
<pre><code class="language-text">mongodb1
mongodb2
mongodb3
</code></pre>
<p>Esto evita tener que realizar manualmente toda la configuración cada vez que se inicia la infraestructura.</p>
<hr>
<h2>6.5 Configuración en Docker Compose</h2>
<p>Los tres nodos de MongoDB fueron configurados dentro de:</p>
<pre><code class="language-text">docker-compose.yml
</code></pre>
<p>La estructura utilizada es:</p>
<pre><code class="language-text">MongoDB
│
├── mongodb1
├── mongodb2
└── mongodb3
</code></pre>
<p>De esta manera Docker puede iniciar los tres nodos dentro de la misma infraestructura.</p>
<hr>
<h2>6.6 Modificación de la conexión de la aplicación</h2>
<p>También fue necesario modificar la conexión utilizada por la aplicación para que no dependiera exclusivamente de un único servidor MongoDB.</p>
<p>La conexión utiliza varios nodos:</p>
<pre><code class="language-text">mongodb://mongodb1:27017,mongodb2:27017,mongodb3:27017/db
</code></pre>
<p>Esta configuración se realizó en los archivos relacionados con la aplicación:</p>
<pre><code class="language-text">application/index.js
application/.env
</code></pre>
<p>Al proporcionar varios servidores, el cliente de MongoDB puede conocer los diferentes miembros del Replica Set y determinar cuál es el nodo primario disponible.</p>
<hr>
<h1>7. Mejoras realizadas en Redis</h1>
<h2>7.1 Redis — Punto 2.2</h2>
<p>El objetivo del punto <strong>2.2</strong> fue mejorar la disponibilidad de Redis mediante replicación y mecanismos de supervisión.</p>
<p>Se configuró una instancia principal:</p>
<pre><code class="language-text">redis-master
</code></pre>
<p>y una réplica:</p>
<pre><code class="language-text">redis-replica
</code></pre>
<p>La arquitectura queda de forma simplificada:</p>
<pre><code class="language-text">                 Redis
                   |
             redis-master
                   |
                   v
             redis-replica
</code></pre>
<p>La réplica mantiene información del nodo principal y permite disponer de otro nodo en caso de que el principal deje de estar disponible.</p>
<hr>
<h2>7.2 Configuración de Redis</h2>
<p>La configuración principal se realizó mediante:</p>
<pre><code class="language-text">redis/redis.conf
</code></pre>
<p>En este archivo se establecieron los parámetros necesarios para la comunicación entre el nodo principal y su réplica.</p>
<hr>
<h2>7.3 Redis Sentinel</h2>
<p>También se configuraron tres instancias de Redis Sentinel:</p>
<pre><code class="language-text">redis-sentinel-1
redis-sentinel-2
redis-sentinel-3
</code></pre>
<p>Los archivos utilizados fueron:</p>
<pre><code class="language-text">redis/sentinel-1.conf
redis/sentinel-2.conf
redis/sentinel-3.conf
</code></pre>
<p>Los Sentinel supervisan el estado del nodo principal y trabajan mediante un mecanismo de quórum.</p>
<p>La arquitectura puede representarse de forma simplificada:</p>
<pre><code class="language-text">             Redis Sentinel
          /        |        \
         v         v         v
    Sentinel 1 Sentinel 2 Sentinel 3
          \        |        /
           \       |       /
            +------v------+
               redis-master
                    |
                    v
              redis-replica
</code></pre>
<p>Si los Sentinel determinan que el nodo principal ha fallado, pueden iniciar el proceso de failover y promover la réplica.</p>
<hr>
<h1>8. Persistencia de Redis — Punto 2.3</h1>
<p>Además de la replicación y Sentinel, se configuraron mecanismos de persistencia para reducir el riesgo de pérdida de información.</p>
<p>Los mecanismos utilizados fueron:</p>
<ul>
<li><strong>AOF — Append Only File</strong></li>
<li><strong>RDB — Redis Database Snapshots</strong></li>
</ul>
<hr>
<h2>8.1 AOF</h2>
<p>Se habilitó el mecanismo <strong>AOF</strong> en:</p>
<pre><code class="language-text">redis/redis.conf
</code></pre>
<p>AOF permite registrar las operaciones realizadas sobre Redis en un archivo.</p>
<p>Esto proporciona un mecanismo de recuperación de información después de un reinicio o fallo del servicio.</p>
<hr>
<h2>8.2 RDB</h2>
<p>También se habilitó el mecanismo <strong>RDB</strong>, que permite crear snapshots periódicos del estado de Redis.</p>
<p>De forma simplificada:</p>
<pre><code class="language-text">Redis
  |
  +----&gt; AOF
  |
  +----&gt; RDB
</code></pre>
<p>La combinación de AOF y RDB proporciona diferentes mecanismos para recuperar los datos después de un reinicio.</p></body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>9. Mejoras realizadas en GaleraDB — Punto 3</h1>
<h2>9.1 Objetivo</h2>
<p>El punto 3 del <code>ToDo.md</code> está enfocado en mejorar la arquitectura de GaleraDB y evitar que la aplicación dependa directamente de un único nodo.</p>
<p>El clúster está compuesto por:</p>
<pre><code class="language-text">galera1
galera2
galera3
</code></pre>
<p>La estructura general es:</p>
<pre><code class="language-text">              GaleraDB Cluster
                     |
        +------------+------------+
        |            |            |
        v            v            v
     galera1      galera2      galera3
</code></pre>
<hr>
<h1>10. ProxySQL</h1>
<h2>10.1 ProxySQL como intermediario</h2>
<p>Una de las principales mejoras realizadas fue incorporar <strong>ProxySQL</strong> entre la aplicación y GaleraDB.</p>
<p>La arquitectura pasó a tener la siguiente estructura:</p>
<pre><code class="language-text">             Aplicación Node.js
                     |
                     v
                 ProxySQL
                     |
          +----------+----------+
          |          |          |
          v          v          v
       galera1    galera2    galera3
</code></pre>
<p>ProxySQL funciona como intermediario y administra las conexiones hacia los diferentes nodos de GaleraDB.</p>
<hr>
<h2>10.2 Puertos utilizados</h2>
<p>ProxySQL utiliza principalmente:</p>
<pre><code class="language-text">6033 -&gt; conexiones de las aplicaciones
6032 -&gt; administración de ProxySQL
</code></pre>
<p>La aplicación utiliza ProxySQL como punto de conexión en lugar de depender directamente de un nodo específico.</p>
<hr>
<h1>11. Read/Write Split</h1>
<p>Otra de las mejoras realizadas fue configurar reglas para separar las operaciones de lectura y escritura.</p>
<p>Las operaciones de lectura incluyen principalmente:</p>
<pre><code class="language-sql">SELECT
</code></pre>
<p>Mientras que las operaciones de escritura incluyen:</p>
<pre><code class="language-sql">INSERT
UPDATE
DELETE
</code></pre>
<p>Las reglas se configuraron en:</p>
<pre><code class="language-text">proxysql/proxysql.cnf
</code></pre>
<p>La idea general es:</p>
<pre><code class="language-text">                  Aplicación
                       |
                       v
                   ProxySQL
                  /       \
                 /         \
                v           v
           Escrituras     Lecturas
                |             |
                v             v
          Hostgroup       Hostgroup
           primario       secundario
</code></pre>
<p>De esta manera ProxySQL puede distribuir las consultas según el tipo de operación.</p>
<hr>
<h1>12. Pool de conexiones</h1>
<p>También se realizaron modificaciones relacionadas con la cantidad de conexiones utilizadas por la aplicación.</p>
<p>En:</p>
<pre><code class="language-text">application/index.js
</code></pre>
<p>se estableció:</p>
<pre><code class="language-javascript">connectionLimit: 20
</code></pre>
<p>Este parámetro permite limitar el número de conexiones disponibles para cada instancia de la aplicación.</p>
<p>También se ajustó la configuración de conexiones en ProxySQL para evitar una cantidad excesiva de conexiones durante momentos de alta demanda.</p>
<p>El objetivo es mantener controlado el consumo de recursos y evitar una saturación de las conexiones disponibles.</p>
<hr>
<h1>13. Resumen de las mejoras realizadas</h1>
<p>Después de realizar las modificaciones, la arquitectura cuenta con diferentes mecanismos destinados a mejorar la disponibilidad y tolerancia a fallos.</p>

Componente | Mejora | Objetivo
-- | -- | --
MongoDB | Replica Set de 3 nodos | Evitar depender de un único nodo
MongoDB | keyfile | Autenticación entre miembros
MongoDB | rs-init.sh | Automatizar la inicialización
MongoDB | Conexión multi-seed | Conocer varios nodos
Redis | Réplica | Mantener una copia de los datos
Redis | Redis Sentinel | Supervisar el servicio
Redis | Failover | Promover una réplica
Redis | AOF | Persistencia de operaciones
Redis | RDB | Snapshots periódicos
GaleraDB | 3 nodos | Mantener un clúster
GaleraDB | ProxySQL | Administrar conexiones
GaleraDB | Read/Write Split | Distribuir las consultas
GaleraDB | Pool de conexiones | Controlar las conexiones


<hr>
<h1>14. Ejecución de la arquitectura modificada</h1>
<p>Después de realizar las modificaciones, se utilizó:</p>
<pre><code class="language-text">docker-compose.yml
</code></pre>
<p>para levantar la arquitectura modificada.</p>
<p>El comando utilizado fue:</p>
<pre><code class="language-bash">docker compose -f docker-compose.yml up -d
</code></pre>
<p>Después se comprobó el estado de los contenedores:</p>
<pre><code class="language-bash">docker ps --format "table {{.Names}}\t{{.Status}}"
</code></pre>
<p>También se utilizó Docker Desktop para revisar visualmente los servicios que estaban ejecutándose.</p>
<p>Antes de realizar las pruebas de tolerancia a fallos se verificó que los diferentes servicios estuvieran disponibles.</p>
<hr>
<h1>15. Verificación de los servicios</h1>
<p>Una vez levantada la arquitectura modificada, se revisaron los contenedores para confirmar que los diferentes componentes estuvieran funcionando.</p>
<p>Se utilizó:</p>
<pre><code class="language-bash">docker ps
</code></pre>
<p>También se revisó el estado mediante Docker Desktop.</p>
<p>La finalidad de esta comprobación fue asegurarse de que la infraestructura estuviera funcionando correctamente antes de comenzar las pruebas de fallos.</p>
<hr>
<h1>16. Diagrama de la arquitectura</h1>
<p>En esta sección se colocará el diagrama final de la arquitectura realizado para el proyecto.</p>
<blockquote>
<img width="3660" height="8192" alt="Diagrama" src="https://github.com/user-attachments/assets/e29a04e9-8fa7-4799-83cb-f67e2fa8b0f3" />
</blockquote>
<p>El diagrama deberá mostrar:</p>
<ul>
<li>Capa de presentación.</li>
<li>Balanceadores.</li>
<li>Servidores web.</li>
<li>Capa de aplicación.</li>
<li>Instancias de la API.</li>
<li>MongoDB y sus tres nodos.</li>
<li>Redis.</li>
<li>Réplica de Redis.</li>
<li>Redis Sentinel.</li>
<li>ProxySQL.</li>
<li>GaleraDB.</li>
<li>Comunicación entre los diferentes componentes.</li>
</ul>
<hr>
<h1>17. Pruebas de tolerancia a fallos</h1>
<p>Después de implementar las mejoras se realizarán diferentes pruebas para comprobar si la arquitectura puede continuar funcionando cuando alguno de sus componentes deja de estar disponible.</p>
<p>Estas pruebas permitirán comprobar en la práctica si los mecanismos de replicación, failover y balanceo funcionan correctamente.</p>
<p>La idea principal de las pruebas es detener determinados nodos y comprobar si los servicios restantes son capaces de mantener la aplicación funcionando.</p>
<hr>
<h1>18. Prueba de MongoDB</h1>
<h2>18.1 Caída de un nodo</h2>
<h3>Escenario</h3>
<p>Se detendrá uno de los nodos de MongoDB:</p>
<pre><code class="language-text">mongodb1
</code></pre>
<p>El objetivo es comprobar que los otros nodos del Replica Set continúan disponibles.</p>
<p>Se verificará:</p>
<ul>
<li>Estado de <code>mongodb2</code>.</li>
<li>Estado de <code>mongodb3</code>.</li>
<li>Estado del Replica Set.</li>
<li>Respuesta de la aplicación.</li>
<li>Funcionamiento de la página web.</li>
</ul>
<h3>Comando utilizado</h3>
<pre><code class="language-bash">docker stop mongodb1
</code></pre>
<h3>Resultado esperado</h3>
<p>El sistema debería continuar funcionando utilizando los nodos disponibles, dependiendo del estado y del quórum del Replica Set.</p>
<h3>Evidencia</h3>
<blockquote>
<p><strong>
<img width="1570" height="435" alt="Captura de pantalla 2026-10-25 222854" src="https://github.com/user-attachments/assets/06a0cd59-2595-4824-978c-5484dcb9e62a" />
</strong></p>
</blockquote>
<hr>
<h1>19. Prueba de caída de dos nodos MongoDB</h1>
<h2>19.1 Escenario</h2>
<p>Para realizar una prueba más exigente se detendrán dos nodos:</p>
<pre><code class="language-text">mongodb1
mongodb2
</code></pre>
<p>El nodo restante será:</p>
<pre><code class="language-text">mongodb3
</code></pre>
<h3>Comandos</h3>
<pre><code class="language-bash">docker stop mongodb1
docker stop mongodb2
</code></pre>
<h3>Objetivo</h3>
<p>Comprobar cómo responde MongoDB cuando solamente queda un nodo disponible.</p>
<p>También se comprobará el comportamiento de la aplicación y de la página web.</p>
<h3>Evidencia</h3>
<blockquote>
<p><strong>
<img width="1410" height="601" alt="Captura de pantalla 2026-10-25 232728" src="https://github.com/user-attachments/assets/f7ca41f6-b7dc-43e7-b396-417466d196aa" />
</strong></p>
</blockquote>
<hr>
<h1>20. Prueba de Redis</h1>
<h2>20.1 Caída del nodo principal</h2>
<h3>Escenario</h3>
<p>Se detendrá:</p>
<pre><code class="language-text">redis-master
</code></pre>
<h3>Comando</h3>
<pre><code class="language-bash">docker stop redis-master
</code></pre>
<p>Después se observará el comportamiento de:</p>
<ul>
<li>Redis Sentinel.</li>
<li>La réplica.</li>
<li>El proceso de failover.</li>
<li>La aplicación.</li>
<li>La página web.</li>
</ul>
<h3>Objetivo</h3>
<p>Comprobar si Redis Sentinel detecta la caída del nodo principal y realiza el proceso correspondiente para mantener disponible el servicio.</p>
<h3>Evidencia</h3>
<blockquote>
<p><strong>Pendiente: colocar aquí las capturas y resultados.</strong></p>
</blockquote>
<hr>
<h1>21. Prueba de GaleraDB</h1>
<h2>21.1 Caída de un nodo</h2>
<h3>Escenario</h3>
<p>Se detendrá uno de los nodos del clúster:</p>
<pre><code class="language-text">galera1
</code></pre>
<h3>Comando</h3>
<pre><code class="language-bash">docker stop galera1
</code></pre>
<h3>Objetivo</h3>
<p>Comprobar si ProxySQL puede continuar utilizando los nodos disponibles:</p>
<pre><code class="language-text">galera2
galera3
</code></pre>
<p>También se comprobará si la aplicación continúa respondiendo correctamente.</p>
<h3>Evidencia</h3>
<blockquote>
<p><strong>
<img width="1838" height="702" alt="Captura de pantalla 2026-10-25 230428" src="https://github.com/user-attachments/assets/3bbc9e69-5dff-4efb-b5b0-46507f45cb73" />

</strong></p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>22. Pruebas de carga y funcionamiento</h1>
<p>Además de las pruebas de caída de nodos, se realizarán pruebas para comprobar que la aplicación continúa respondiendo cuando recibe múltiples solicitudes.</p>
<p>Las pruebas se realizarán desde otro equipo conectado a la misma red local.</p>
<p>La infraestructura estará ubicada en un equipo servidor y otro equipo será utilizado como cliente para generar tráfico.</p>
<h2>22.1 PC A — Servidor</h2>
<p>La PC A será la encargada de ejecutar la infraestructura mediante Docker.</p>
<p>En ella estarán ejecutándose los diferentes contenedores que forman el sistema distribuido.</p>
<hr>
<h2>22.2 PC B — Cliente</h2>
<p>La PC B será utilizada para generar peticiones hacia la infraestructura.</p>
<p>Desde este equipo se realizarán las pruebas de carga y se comprobará si la aplicación continúa respondiendo correctamente.</p>
<hr>
<h1>23. Prueba de conectividad entre equipos</h1>
<p>Antes de comenzar con las pruebas de carga se comprobará que ambos equipos puedan comunicarse mediante la red local.</p>
<p>En la PC A se puede habilitar la respuesta a solicitudes ICMP mediante PowerShell con permisos de administrador:</p>
<pre><code class="language-powershell">New-NetFirewallRule -Name "Allow_Ping" -DisplayName "Permitir Ping" -Protocol ICMPv4 -IcmpType 8 -Action Allow
</code></pre>
<p>Posteriormente, desde la PC B se puede comprobar la conectividad mediante:</p>
<pre><code class="language-powershell">ping DIRECCION_IP_PC_A
</code></pre>
<p>El objetivo es verificar que existe comunicación entre los dos equipos antes de realizar las pruebas.</p>
<hr>
<h1>24. Prueba de carga</h1>
<p>Desde la PC B se pueden generar múltiples solicitudes hacia el balanceador de carga de la PC A.</p>
<p>Por ejemplo:</p>
<pre><code class="language-powershell">1..50 | ForEach-Object {
    Start-Job -ScriptBlock {
        1..20 | ForEach-Object {
            Invoke-WebRequest -Uri "http://DIRECCION_IP_PC_A/" -UseBasicParsing
        }
    }
}
</code></pre>
<p>El objetivo de esta prueba es generar múltiples solicitudes concurrentes y observar el comportamiento de la arquitectura.</p>
<p>Durante la prueba se comprobará:</p>
<ul>
<li>Respuesta de la página.</li>
<li>Código HTTP.</li>
<li>Estado de los contenedores.</li>
<li>Uso de recursos.</li>
<li>Comportamiento de los balanceadores.</li>
<li>Comportamiento de las bases de datos.</li>
</ul>
<h3>Evidencia</h3>
<blockquote>
<p><strong>
<img width="1286" height="412" alt="Captura de pantalla 2026-10-25 225443" src="https://github.com/user-attachments/assets/cc22e52c-a323-46ff-8f38-f2ae6bf1ada0" />
</strong></p>
</blockquote>
<hr>
<h1>25. Prueba de caída de la capa Web</h1>
<p>También se realizará una prueba sobre la capa de presentación.</p>
<p>Se detendrá uno de los servidores web, por ejemplo:</p>
<pre><code class="language-text">web1
</code></pre>
<p>Comando:</p>
<pre><code class="language-bash">docker stop NOMBRE_DEL_CONTENEDOR_WEB1
</code></pre>
<p>Después se comprobará si el balanceador redirige las solicitudes hacia los otros servidores disponibles:</p>
<pre><code class="language-text">web2
web3
</code></pre>
<h3>Resultado esperado</h3>
<p>La página debería continuar disponible mientras existan otros servidores web funcionando.</p>
<h3>Evidencia</h3>
<blockquote>
<p><strong>
<img width="1707" height="433" alt="Captura de pantalla 2026-10-25 225622" src="https://github.com/user-attachments/assets/e1cdb29d-1496-4dd3-b3e9-6e24ec32fe09" />
</strong></p>
</blockquote>
<blockquote>
<p><strong>Pendiente: colocar aquí la captura de Nagios mostrando el nodo detenido.</strong></p>
</blockquote>
<hr>
<h1>26. Prueba de caída de la capa de aplicación</h1>
<p>Se realizará una prueba similar sobre la capa de aplicación.</p>
<p>Se detendrá una de las instancias de la API, por ejemplo:</p>
<pre><code class="language-text">app1
</code></pre>
<p>Después se comprobará si el balanceador de aplicación dirige las solicitudes hacia:</p>
<pre><code class="language-text">app2
app3
</code></pre>
<h3>Resultado esperado</h3>
<p>La API debería continuar respondiendo mediante las instancias disponibles.</p>
<h3>Evidencia</h3>
<blockquote>
<p><strong>Pendiente: colocar aquí la captura de Nagios.</strong></p>
</blockquote>
<blockquote>
<p><strong>
<img width="1826" height="587" alt="Captura de pantalla 2026-10-25 225830" src="https://github.com/user-attachments/assets/42dc77e2-06a8-45f5-902f-dc1375950a1d" />
</strong></p>
</blockquote>
<hr>
<h1>27. Prueba de caída de GaleraDB</h1>
<p>Se detendrá uno de los nodos del clúster:</p>
<pre><code class="language-text">galera1
</code></pre>
<p>Después se observará el comportamiento de ProxySQL y de los nodos restantes:</p>
<pre><code class="language-text">galera2
galera3
</code></pre>
<h3>Resultado esperado</h3>
<p>ProxySQL debería detectar la disponibilidad de los nodos restantes y continuar enviando las consultas hacia los servidores disponibles.</p>
<h3>Evidencia</h3>
<blockquote>
<p><strong>
<img width="1871" height="775" alt="Captura de pantalla 2026-10-25 230042" src="https://github.com/user-attachments/assets/a29852a5-a210-4076-8ef9-a085df235e62" />
</strong></p>
</blockquote>
<hr>
<h1>28. Prueba de Chaos Engineering</h1>
<p>Como prueba adicional se realizará una prueba de <strong>Chaos Engineering</strong>, donde se provocará la caída de más de un nodo para observar cómo responde el sistema ante un escenario más crítico.</p>
<p>Por ejemplo, se pueden detener simultáneamente:</p>
<pre><code class="language-text">galera1
galera2
</code></pre>
<p>dejando disponible:</p>
<pre><code class="language-text">galera3
</code></pre>
<p>El objetivo es comprobar el comportamiento de la infraestructura ante una falla múltiple.</p>
<p>Durante esta prueba se observará:</p>
<ul>
<li>Estado de los nodos.</li>
<li>Alertas de Nagios.</li>
<li>Estado de ProxySQL.</li>
<li>Respuesta de la aplicación.</li>
<li>Respuesta de la página web.</li>
<li>Códigos HTTP obtenidos.</li>
</ul>
<h3>Evidencia</h3>
<blockquote>
<p><strong>
<img width="1867" height="691" alt="Captura de pantalla 2026-10-25 230159" src="https://github.com/user-attachments/assets/3ede5dc2-7fe9-41e4-b885-4e24e4cda42a" />
</strong></p>
</blockquote>
<hr>
<h1>29. Resultados de las pruebas</h1>
<p>Los resultados de las pruebas se registrarán en la siguiente tabla:</p>

Prueba | Nodo o servicio detenido | ¿La página continuó funcionando? | Resultado
-- | -- | -- | --
MongoDB | mongodb1 | Pendiente | Pendiente
MongoDB | mongodb1 + mongodb2 | Pendiente | Pendiente
Redis | redis-master | Pendiente | Pendiente
GaleraDB | galera1 | Pendiente | Pendiente
Web | web1 | Pendiente | Pendiente
Aplicación | app1 | Pendiente | Pendiente
Chaos Engineering | galera1 + galera2 | Pendiente | Pendiente


<p>En cada prueba se agregarán las evidencias correspondientes y una explicación de lo ocurrido.</p>
<hr>
<h1>30. Evidencias</h1>
<p>En esta sección se colocarán las capturas obtenidas durante las diferentes pruebas.</p>
<h2>30.1 Docker Desktop</h2>
<blockquote>
<p><strong>Pendiente: colocar captura de Docker Desktop mostrando los contenedores.</strong></p>
</blockquote>
<hr>
<h2>30.2 MongoDB</h2>
<blockquote>
<p><strong>Pendiente: colocar captura del Replica Set.</strong></p>
</blockquote>
<hr>
<h2>30.3 Redis</h2>
<blockquote>
<p><strong>Pendiente: colocar captura de Redis y Sentinel.</strong></p>
</blockquote>
<hr>
<h2>30.4 GaleraDB y ProxySQL</h2>
<blockquote>
<p><strong>Pendiente: colocar captura de GaleraDB y ProxySQL.</strong></p>
</blockquote>
<hr>
<h2>30.5 Nagios</h2>
<blockquote>
<p><strong>Pendiente: colocar capturas del monitoreo mediante Nagios.</strong></p>
</blockquote>
<hr>
<h2>30.6 Página web</h2>
<blockquote>
<p><strong>Pendiente: colocar capturas de la página funcionando durante las pruebas.</strong></p>
</blockquote>
<hr>
<h1>31. Conclusión</h1>
<p>Durante este proyecto se trabajó con una arquitectura distribuida de tres capas utilizando diferentes herramientas para mejorar su disponibilidad y tolerancia a fallos.</p>
<p>Docker Desktop permitió ejecutar y administrar los diferentes servicios mediante contenedores, mientras que Visual Studio Code se utilizó para revisar la estructura del proyecto y realizar las modificaciones necesarias. La terminal y PowerShell permitieron ejecutar comandos, iniciar los servicios, revisar su estado y realizar las diferentes pruebas.</p>
<p>Las mejoras principales se enfocaron en <strong>MongoDB, Redis y GaleraDB</strong>, siguiendo los puntos establecidos en el archivo <code>ToDo.md</code>.</p>
<p>En MongoDB se implementó un <strong>Replica Set de tres nodos</strong>, buscando evitar la dependencia de un único nodo y permitir que los miembros del conjunto participen en la elección del nodo primario.</p>
<p>En Redis se configuró una arquitectura con <strong>replicación y Redis Sentinel</strong>, además de mecanismos de persistencia mediante <strong>AOF y RDB</strong>.</p>
<p>En GaleraDB se incorporó <strong>ProxySQL</strong> para gestionar las conexiones entre la aplicación y los diferentes nodos del clúster. También se configuraron reglas para separar las operaciones de lectura y escritura y se estableció un límite de conexiones en la aplicación.</p>
<p>Finalmente, las pruebas de tolerancia a fallos permitirán comprobar en la práctica cómo responde el sistema cuando determinados nodos dejan de estar disponibles.</p>
<p>El objetivo principal de estas pruebas es comprobar que la arquitectura no dependa de un único componente y que, cuando sea posible, los servicios restantes puedan continuar atendiendo las solicitudes sin que el usuario perciba una interrupción del sistema.</p>
<p>Los resultados finales, las capturas de las pruebas y el diagrama de arquitectura se incorporarán en los apartados correspondientes de esta documentación.</p></body></html><!--EndFragment-->
</body>
</html>