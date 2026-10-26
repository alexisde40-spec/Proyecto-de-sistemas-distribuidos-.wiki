<html>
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