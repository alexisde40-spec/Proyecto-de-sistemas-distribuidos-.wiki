# Sistema Distribuido de Alta Disponibilidad y Resiliencia

## 1. Introducción

En este proyecto trabajamos con una arquitectura de sistema distribuido de tres capas. El objetivo fue ejecutar el proyecto proporcionado por el profesor y mejorar su arquitectura para aumentar la disponibilidad, la tolerancia a fallos y la capacidad de recuperación de sus diferentes componentes.

Para realizar el trabajo tomamos como referencia el archivo `ToDo.md`, que contiene las mejoras solicitadas para los componentes de la infraestructura.

Los principales puntos que se trabajaron fueron:

- **MongoDB:** punto 2.1 del archivo `ToDo.md`.
- **Redis:** puntos 2.2 y 2.3 del archivo `ToDo.md`.
- **GaleraDB:** todo el punto 3 del archivo `ToDo.md`.

Además de realizar las modificaciones de configuración, se prepararon pruebas para comprobar cómo responde el sistema cuando uno o varios nodos dejan de estar disponibles.

En esta documentación explicamos las herramientas utilizadas, la preparación del entorno, las modificaciones realizadas y los espacios donde posteriormente se agregarán el diagrama de arquitectura y las evidencias de las pruebas.

---

## 2. Herramientas utilizadas

Para desarrollar y probar el proyecto utilizamos diferentes herramientas. Cada una cumplió una función específica durante el trabajo.

### 2.1 Docker Desktop

Utilizamos Docker Desktop para ejecutar y administrar los contenedores que forman parte del sistema distribuido.

Esta herramienta nos permitió visualizar los servicios, comprobar su estado y detener determinados contenedores durante las pruebas de tolerancia a fallos.

Entre las tareas realizadas con Docker se encuentran:

- Ejecutar los servicios del proyecto.
- Comprobar qué contenedores estaban activos.
- Revisar el estado de los servicios.
- Consultar los registros de ejecución.
- Detener nodos para simular fallos.
- Comprobar el comportamiento de los servicios restantes.

Docker fue especialmente importante porque los componentes de la arquitectura se ejecutan de manera independiente mediante contenedores.

### 2.2 Visual Studio Code

Utilizamos Visual Studio Code como editor principal para revisar la estructura del repositorio y modificar los archivos de configuración.

Desde este editor trabajamos con los archivos de la aplicación, las configuraciones de las bases de datos y la infraestructura definida en Docker Compose.

La estructura observada en el proyecto es la siguiente:

```text
distributedsystems/
├── .kilo/
├── application/
│   ├── Dockerfile
│   ├── index.js
│   ├── init-db.js
│   └── package.json
├── database/
├── haproxy/
├── keepalived/
├── mongo/
├── nagios/
├── proxysql/
├── redis/
├── resilience-lab/
├── web/
├── .env
├── .gitignore
├── docker
├── docker-compose.yml
├── README.md
└── ToDo.md
```

Esta estructura corresponde a las carpetas y los archivos que observamos en el explorador de Visual Studio Code.

Cada carpeta contiene componentes o configuraciones relacionadas con una parte de la infraestructura. Durante el desarrollo revisamos los archivos necesarios para implementar las mejoras solicitadas por el profesor.

### 2.3 Terminal y PowerShell

La terminal se utilizó para ejecutar los comandos necesarios durante la preparación, el despliegue y las pruebas del proyecto.

Entre las tareas realizadas se encuentran:

- Clonar el repositorio.
- Acceder a la carpeta del proyecto.
- Abrir Visual Studio Code.
- Iniciar los contenedores.
- Revisar el estado de los servicios.
- Detener contenedores para simular fallos.
- Comprobar la conectividad entre equipos.
- Ejecutar pruebas de funcionamiento.

Para clonar el repositorio utilizamos:

```bash
git clone https://github.com/tuxtter/distributedsystems.git
```

Después accedimos a la carpeta:

```bash
cd distributedsystems
```

Para abrir el proyecto en Visual Studio Code:

```bash
code .
```

Para revisar los contenedores activos:

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
```

Para detener un contenedor durante las pruebas:

```bash
docker stop NOMBRE_DEL_CONTENEDOR
```

Estos comandos nos ayudaron a administrar el entorno desde la terminal y comprobar el comportamiento de los servicios.

### 2.4 Git y GitHub

Utilizamos Git para obtener el repositorio y trabajar con sus archivos. GitHub sirve como plataforma para alojar el proyecto y documentar el desarrollo.

El repositorio base utilizado fue:

[https://github.com/tuxtter/distributedsystems](https://github.com/tuxtter/distributedsystems)

La Wiki de GitHub se utilizará para documentar las herramientas, las modificaciones realizadas y las pruebas efectuadas durante el proyecto.

### 2.5 Archivos importantes del proyecto

Durante la revisión de la estructura identificamos los siguientes archivos y directorios:

| Archivo o carpeta | Función |
|---|---|
| `application/` | Contiene el código de la API y sus archivos de configuración. |
| `database/` | Contiene archivos relacionados con la base de datos. |
| `haproxy/` | Contiene configuraciones de balanceo de carga. |
| `keepalived/` | Contiene configuraciones relacionadas con la alta disponibilidad. |
| `mongo/` | Contiene archivos relacionados con la configuración de MongoDB. |
| `nagios/` | Contiene configuraciones relacionadas con el monitoreo. |
| `proxysql/` | Contiene archivos de configuración de ProxySQL. |
| `redis/` | Contiene archivos de configuración de Redis y Sentinel. |
| `resilience-lab/` | Contiene recursos para las pruebas de carga y resiliencia. |
| `web/` | Contiene los archivos del frontend y sus configuraciones. |
| `.env` | Contiene variables de entorno utilizadas por los servicios. |
| `docker-compose.yml` | Define los servicios que se ejecutan mediante Docker Compose. |
| `README.md` | Contiene información general del proyecto. |
| `ToDo.md` | Describe las tareas y mejoras solicitadas por el profesor. |

---

## 3. Preparación del entorno de desarrollo

Antes de modificar la arquitectura, preparamos el entorno de trabajo y revisamos la organización del repositorio.

### 3.1 Clonación del repositorio

Primero descargamos el proyecto proporcionado por el profesor desde GitHub:

```bash
git clone https://github.com/tuxtter/distributedsystems.git
```

Después ingresamos a la carpeta del repositorio:

```bash
cd distributedsystems
```

### 3.2 Apertura del proyecto

Abrimos la carpeta del proyecto en Visual Studio Code mediante el comando:

```bash
code .
```

Desde el explorador de archivos revisamos los directorios principales y localizamos los archivos relacionados con Docker, MongoDB, Redis, ProxySQL y la aplicación.

Esta revisión nos permitió identificar dónde se encontraban las configuraciones que debíamos modificar para cumplir con los requisitos del proyecto.

### 3.3 Inicio de Docker Desktop

Abrimos Docker Desktop para comprobar que el entorno estuviera preparado para ejecutar los contenedores.

También utilizamos su interfaz para observar el estado de los servicios durante el desarrollo y verificar que los contenedores se iniciaran correctamente.

### 3.4 Revisión del archivo `ToDo.md`

Antes de comenzar con las modificaciones, revisamos el archivo `ToDo.md` para identificar los requisitos del proyecto.

Esta revisión permitió organizar el trabajo de acuerdo con los puntos solicitados por el profesor:

- **MongoDB:** punto 2.1.
- **Redis:** puntos 2.2 y 2.3.
- **GaleraDB:** todo el punto 3.

A partir de estos requisitos identificamos los componentes que debían modificarse y los archivos de configuración relacionados con cada uno.

---

## 4. Ejecución inicial del proyecto

Antes de realizar las mejoras, el primer paso fue ejecutar el proyecto en Docker para comprobar su funcionamiento inicial.

El archivo de orquestación que aparece en nuestro repositorio es `docker-compose.yml`.

Para iniciar los servicios utilizamos:

```bash
docker compose up -d
```

El parámetro `-d` permite ejecutar los contenedores en segundo plano.

Después comprobamos el estado de los servicios mediante:

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
```

Esta comprobación permitió revisar qué contenedores estaban activos antes de comenzar las modificaciones.

También utilizamos Docker Desktop para observar los servicios y familiarizarnos con la arquitectura original.

La ejecución inicial fue importante para tener una referencia del funcionamiento del sistema antes de implementar las mejoras.

---

## 5. Mejoras solicitadas en el archivo `ToDo.md`

Una vez revisada la arquitectura original, comenzamos a trabajar en las mejoras solicitadas por el profesor.

El objetivo fue mejorar la disponibilidad de los servicios y reducir la dependencia de un único nodo.

Los cambios se organizaron en tres bloques principales.

### 5.1 MongoDB — Punto 2.1

Se trabajó en la configuración de un Replica Set con tres nodos para mejorar la disponibilidad de la base de datos y permitir la elección de un nuevo nodo primario cuando se cumplen las condiciones necesarias.

### 5.2 Redis — Puntos 2.2 y 2.3

Se trabajó en la replicación, la supervisión de los nodos mediante Redis Sentinel y los mecanismos de persistencia de datos.

Estas mejoras buscan facilitar la recuperación del servicio y reducir el riesgo de pérdida de información ante fallos o reinicios.

### 5.3 GaleraDB — Punto 3

Se trabajó en la incorporación de ProxySQL, la administración de conexiones, la separación de operaciones de lectura y escritura y la configuración del pool de conexiones de la aplicación.

Las siguientes secciones describen las mejoras realizadas en cada componente.

---

## 6. Mejoras realizadas en MongoDB — Punto 2.1

### 6.1 Objetivo

El objetivo del punto 2.1 fue mejorar la disponibilidad de MongoDB y evitar que una única instancia representara un punto único de fallo (*Single Point of Failure*).

Para ello se trabajó en la configuración de un Replica Set compuesto por tres nodos:

- `mongodb1`
- `mongodb2`
- `mongodb3`

El conjunto se identificó con el nombre `rs0`.

### 6.2 Funcionamiento del Replica Set

Un Replica Set permite que varios nodos de MongoDB mantengan copias de los datos y participen en un mecanismo de elección del nodo primario.

De forma simplificada, la arquitectura se representa así:

```text
MongoDB Replica Set: rs0

       mongodb1
           |
    +------+------+
    |             |
    v             v
 mongodb2      mongodb3
```

En condiciones normales, uno de los nodos actúa como primario y los otros participan como secundarios.

Si el primario deja de estar disponible, los miembros restantes pueden elegir un nuevo primario cuando se cumplen las condiciones necesarias para la elección.

Este mecanismo permite mejorar la disponibilidad de la base de datos sin depender permanentemente de un solo nodo.

### 6.3 Archivo de autenticación

Para permitir la autenticación entre los miembros del Replica Set se utilizó un archivo denominado:

```text
mongo/keyfile
```

Este archivo se emplea como mecanismo de autenticación interna entre los nodos.

Es importante mantener sus permisos restringidos para evitar que usuarios no autorizados puedan acceder a su contenido.

### 6.4 Script de inicialización

Para automatizar la inicialización del Replica Set se preparó el archivo:

```text
mongo/rs-init.sh
```

El propósito de este script es configurar el Replica Set `rs0` y registrar los nodos que forman parte del conjunto.

De esta forma se facilita la inicialización de MongoDB dentro de la infraestructura.

### 6.5 Configuración de los contenedores

Los servicios de MongoDB se integraron en la configuración de Docker Compose.

Los tres nodos utilizados son:

```text
mongodb1
mongodb2
mongodb3
```

La definición de estos servicios se encuentra en la configuración de Docker Compose utilizada para levantar la arquitectura.

En nuestro repositorio, el archivo principal de orquestación es:

```text
docker-compose.yml
```

En este archivo se definen los servicios, las redes y los parámetros necesarios para ejecutar los contenedores del proyecto.

### 6.6 Conexión desde la aplicación

También se trabajó en la conexión de la aplicación con MongoDB para que el cliente pudiera conocer varios miembros del Replica Set.

La URI de conexión multi-seed utilizada como referencia es:

```text
mongodb://mongodb1:27017,mongodb2:27017,mongodb3:27017/db
```

La configuración de la aplicación se relaciona con archivos como:

```text
application/index.js
application/.env
```

La URI definitiva debe coincidir con los nombres de los servicios, las variables de entorno y la configuración real del entorno Docker.

Al proporcionar varios nodos, el cliente puede descubrir los miembros del Replica Set y localizar al primario.

### 6.7 Beneficio de la mejora

La configuración del Replica Set permite reducir la dependencia de un único nodo.

Sin embargo, la continuidad del servicio depende de que los miembros restantes puedan comunicarse y mantener el quórum necesario para elegir un primario.

Por esta razón, las pruebas de caída de uno o varios nodos son necesarias para comprobar el comportamiento real de la configuración.

---

## 7. Mejoras realizadas en Redis — Punto 2.2

### 7.1 Objetivo

El objetivo fue mejorar la disponibilidad de Redis mediante replicación y supervisión automática.

Para ello se configuró una instancia principal y una réplica:

- `redis-master`
- `redis-replica`

La instancia principal recibe las operaciones de escritura y la réplica mantiene una copia de los datos mediante el mecanismo de replicación configurado.

### 7.2 Configuración de Redis

El archivo principal de configuración utilizado es:

```text
redis/redis.conf
```

En este archivo se definen los parámetros necesarios para el funcionamiento de Redis y su comunicación con la réplica.

### 7.3 Redis Sentinel

Para supervisar el estado de Redis se configuraron tres instancias de Sentinel.

Los archivos relacionados son:

```text
redis/sentinel-1.conf
redis/sentinel-2.conf
redis/sentinel-3.conf
```

Los tres Sentinel supervisan el estado del nodo principal y participan en la detección de fallos.

Cuando se cumplen las condiciones de quórum y se detecta una caída del primario, Sentinel puede iniciar un proceso de failover para promover una réplica.

De forma simplificada, la arquitectura es:

```text
     Sentinel 1 ----+
                    |
     Sentinel 2 ----+---- Supervisión de Redis
                    |
     Sentinel 3 ----+

          redis-master
                |
                v
          redis-replica
```

La configuración de Sentinel debe coincidir con los nombres de los servicios, los puertos y los parámetros establecidos en Docker Compose.

### 7.4 Beneficio de la mejora

La incorporación de Redis Sentinel permite supervisar el estado del servicio y automatizar el proceso de conmutación por error.

Esto ayuda a mejorar la disponibilidad de Redis, aunque el resultado depende de que la réplica esté correctamente sincronizada y de que Sentinel pueda completar el proceso de failover.

---

## 8. Mejoras de persistencia en Redis — Punto 2.3

### 8.1 Objetivo

Además de mejorar la disponibilidad, era necesario reducir el riesgo de pérdida de datos ante reinicios de Redis.

Para ello se trabajó con los mecanismos de persistencia AOF y RDB.

### 8.2 AOF — Append Only File

AOF permite registrar las operaciones realizadas sobre Redis en un archivo.

Este mecanismo ayuda a reconstruir el estado de los datos cuando Redis vuelve a iniciarse.

La configuración correspondiente se encuentra en:

```text
redis/redis.conf
```

La frecuencia con la que se sincronizan las operaciones y la política de escritura influyen en la cantidad de datos que se pueden recuperar después de un fallo.

### 8.3 RDB — Redis Database Snapshots

RDB permite generar snapshots periódicos del estado de la base de datos.

Estos archivos pueden utilizarse para recuperar una versión guardada de los datos.

De forma simplificada, Redis dispone de los siguientes mecanismos:

```text
Redis
  |
  +---- AOF: registro de operaciones
  |
  +---- RDB: snapshots periódicos
```

### 8.4 Beneficio de la mejora

La combinación de AOF y RDB ofrece alternativas para recuperar los datos después de un reinicio.

La cantidad de información que puede recuperarse depende de la configuración de persistencia, la frecuencia de los snapshots y las políticas de escritura de AOF.

Estas medidas complementan la replicación, ya que la replicación y la persistencia cumplen funciones diferentes.

---

## 9. Mejoras realizadas en GaleraDB — Punto 3

### 9.1 Objetivo

El objetivo del punto 3 fue mejorar la forma en que la aplicación se conecta al clúster GaleraDB.

La arquitectura utiliza tres nodos:

- `galera1`
- `galera2`
- `galera3`

El objetivo es evitar que la aplicación dependa directamente de un único nodo y disponer de un mecanismo centralizado para gestionar las conexiones.

### 9.2 Estructura del clúster

De forma simplificada, GaleraDB está compuesto por tres nodos:

```text
       GaleraDB Cluster

           galera1
              |
        +-----+-----+
        |           |
        v           v
     galera2     galera3
```

Los nodos forman parte de un clúster que mantiene la información sincronizada de acuerdo con la configuración de Galera.

La disponibilidad del clúster depende de su estado, de la comunicación entre los miembros y de las condiciones necesarias para continuar aceptando operaciones.

---

## 10. Incorporación de ProxySQL

### 10.1 ProxySQL como intermediario

Una de las mejoras principales fue incorporar ProxySQL como intermediario entre la aplicación y GaleraDB.

En lugar de conectarse directamente a un nodo específico, la aplicación utiliza ProxySQL para gestionar las conexiones hacia el clúster.

La estructura general es:

```text
      Aplicación Node.js
              |
              v
           ProxySQL
              |
        +-----+-----+
        |     |     |
        v     v     v
     galera1 galera2 galera3
```

### 10.2 Puertos de ProxySQL

Los puertos utilizados habitualmente para esta configuración son:

- `6033`: conexiones de las aplicaciones.
- `6032`: interfaz administrativa de ProxySQL.

La configuración definitiva debe coincidir con la que se encuentre definida en el archivo de configuración y en Docker Compose.

### 10.3 Archivo de configuración

El archivo relacionado con ProxySQL es:

```text
proxysql/proxysql.cnf
```

En él se definen los parámetros necesarios para registrar los servidores de GaleraDB, administrar los grupos de hosts y configurar las reglas de enrutamiento.

### 10.4 Beneficio de la mejora

ProxySQL permite centralizar la administración de las conexiones y facilita el enrutamiento hacia los nodos disponibles.

Su comportamiento ante una caída depende de los monitores, los grupos de hosts y las reglas de configuración definidas.

Por eso es importante verificar su funcionamiento durante las pruebas de tolerancia a fallos.

---

## 11. Separación de consultas de lectura y escritura

### 11.1 Objetivo

Otra de las mejoras trabajadas fue separar las consultas de lectura de las operaciones que modifican datos.

Esta técnica se conoce como *Read/Write Split*.

Las consultas de lectura incluyen operaciones como:

```sql
SELECT
```

Las operaciones de escritura incluyen:

```sql
INSERT
UPDATE
DELETE
```

Las reglas de enrutamiento se configuran en ProxySQL mediante el archivo:

```text
proxysql/proxysql.cnf
```

### 11.2 Funcionamiento general

La idea es que ProxySQL identifique el tipo de consulta y la dirija al grupo de servidores correspondiente.

De forma simplificada:

```text
             Aplicación
                  |
                  v
               ProxySQL
                  |
          +-------+-------+
          |               |
          v               v
     Escrituras         Lecturas
          |               |
          v               v
    Grupo de hosts   Grupo de hosts
    de escritura      de lectura
```

Las reglas reales deben configurarse de acuerdo con los grupos de hosts y las características del clúster.

### 11.3 Beneficio de la mejora

La separación de lecturas y escrituras puede ayudar a distribuir la carga y mejorar el aprovechamiento de los recursos.

Sin embargo, es importante comprobar que las reglas sean compatibles con la configuración real de GaleraDB y que las consultas que requieren datos actualizados se dirijan al grupo apropiado.

---

## 12. Configuración del pool de conexiones

### 12.1 Objetivo

Para controlar la cantidad de conexiones abiertas por la aplicación, se trabajó en la configuración del pool de conexiones.

En el archivo de la aplicación:

```text
application/index.js
```

se utilizó el parámetro:

```javascript
connectionLimit: 20
```

Este valor establece el límite de conexiones del pool de la aplicación cuando el controlador utilizado admite esta opción.

### 12.2 Relación con ProxySQL

También es necesario coordinar los límites de conexión de la aplicación con los parámetros establecidos en ProxySQL.

El objetivo es evitar que un número excesivo de conexiones sature los servicios durante momentos de alta demanda.

### 12.3 Beneficio de la mejora

La configuración del pool permite controlar el número de conexiones que utiliza cada instancia de la aplicación.

Esto contribuye a administrar mejor los recursos y a reducir el riesgo de saturación, siempre que los límites estén ajustados de acuerdo con la capacidad de la infraestructura.

---

## 13. Resumen de las mejoras realizadas

| Componente | Mejora | Objetivo |
|---|---|---|
| MongoDB | Replica Set de tres nodos | Mejorar la disponibilidad de la base de datos. |
| MongoDB | Archivo `keyfile` | Permitir la autenticación entre los miembros. |
| MongoDB | Script `rs-init.sh` | Automatizar la inicialización del Replica Set. |
| MongoDB | Conexión multi-seed | Permitir que el cliente conozca varios nodos. |
| Redis | Replicación | Mantener una copia de los datos. |
| Redis | Sentinel | Supervisar el estado del nodo principal. |
| Redis | Failover | Facilitar la promoción de una réplica. |
| Redis | AOF | Registrar operaciones para la recuperación de datos. |
| Redis | RDB | Crear snapshots periódicos. |
| GaleraDB | Clúster de tres nodos | Mantener los datos sincronizados entre los miembros del clúster. |
| GaleraDB | ProxySQL | Centralizar la gestión de conexiones. |
| GaleraDB | Read/Write Split | Separar el enrutamiento de lecturas y escrituras. |
| Aplicación | Pool de conexiones | Controlar el número de conexiones abiertas. |

---

## 14. Ejecución de la arquitectura modificada

Una vez realizadas las modificaciones, ejecutamos la infraestructura utilizando el archivo `docker-compose.yml` que aparece en el repositorio.

Para iniciar los servicios:

```bash
docker compose up -d
```

Para comprobar los contenedores:

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
```

Si necesitamos consultar los registros de un servicio específico:

```bash
docker logs NOMBRE_DEL_CONTENEDOR
```

Estos comandos permiten revisar el estado de la infraestructura y detectar posibles problemas de inicio.

Antes de comenzar las pruebas, debemos comprobar que los servicios estén correctamente configurados y que las bases de datos hayan terminado su proceso de inicialización.

---

## 15. Diagrama de la arquitectura

En este apartado se agregará el diagrama general de la arquitectura del sistema distribuido.

**Pendiente: insertar aquí el diagrama de arquitectura.**

El diagrama deberá mostrar, según corresponda a la configuración implementada:

- Capa de presentación.
- Balanceadores de carga.
- Servidores web.
- Capa de aplicación.
- Instancias de la API.
- Replica Set de MongoDB.
- Redis principal y réplica.
- Instancias de Redis Sentinel.
- ProxySQL.
- Nodos de GaleraDB.
- Comunicación entre los componentes.

El propósito del diagrama será facilitar la comprensión de cómo se comunican los componentes y cómo se distribuyen las responsabilidades dentro de la arquitectura.

---

## 16. Pruebas de tolerancia a fallos

Después de implementar las mejoras, realizaremos pruebas para comprobar cómo responde el sistema cuando uno o varios nodos dejan de estar disponibles.

El objetivo es comprobar si los mecanismos de replicación, supervisión y enrutamiento permiten mantener operativos los servicios restantes.

Los resultados se registrarán junto con las capturas correspondientes. En cada prueba se documentará el comportamiento observado, sin asumir que el servicio continúa funcionando hasta comprobarlo.

### 16.1 Prueba de MongoDB: caída de un nodo

**Escenario**

Se detendrá uno de los nodos de MongoDB.

**Objetivo**

Comprobar si el Replica Set mantiene un primario disponible y si la aplicación puede continuar realizando las operaciones necesarias.

**Comando de referencia**

```bash
docker stop NOMBRE_REAL_DEL_CONTENEDOR_MONGODB1
```

El nombre debe sustituirse por el nombre real del contenedor que aparece en Docker Desktop o en la salida de `docker ps`.

**Comprobaciones**

- Estado de los nodos restantes.
- Estado del Replica Set.
- Disponibilidad del primario.
- Respuesta de la aplicación.
- Funcionamiento de la página web.

**Evidencia**

Pendiente: agregar las capturas de la prueba y describir el resultado obtenido.

### 16.2 Prueba de MongoDB: caída de dos nodos

**Escenario**

Se detendrán dos nodos de MongoDB, dejando solamente uno activo.

**Objetivo**

Comprobar el comportamiento del Replica Set cuando pierde la mayoría de sus miembros.

**Comandos de referencia**

```bash
docker stop NOMBRE_REAL_DEL_CONTENEDOR_MONGODB1
docker stop NOMBRE_REAL_DEL_CONTENEDOR_MONGODB2
```

**Consideración técnica**

Un Replica Set de tres miembros normalmente necesita la mayoría de sus votos para elegir un primario. Si solamente queda un miembro disponible, es posible que no pueda elegir un primario y que las operaciones de escritura dejen de estar disponibles.

Por ello, esta prueba permite comprobar los límites reales de la tolerancia a fallos de MongoDB.

**Comprobaciones**

- Estado de los tres nodos.
- Posibilidad de elegir un primario.
- Respuesta de la aplicación.
- Comportamiento de la página web.
- Errores registrados durante la prueba.

**Evidencia**

Pendiente: agregar las capturas y los resultados obtenidos.

### 16.3 Prueba de Redis: caída del nodo principal

**Escenario**

Se detendrá la instancia principal de Redis.

**Comando de referencia**

```bash
docker stop NOMBRE_REAL_DEL_CONTENEDOR_REDIS_MASTER
```

**Objetivo**

Comprobar si Sentinel detecta la caída y promueve la réplica cuando se cumplen las condiciones necesarias.

**Comprobaciones**

- Estado de los Sentinel.
- Estado de la réplica.
- Resultado del failover.
- Disponibilidad de Redis para la aplicación.
- Funcionamiento de la página web.

**Evidencia**

Pendiente: agregar las capturas y los resultados obtenidos.

### 16.4 Prueba de GaleraDB: caída de un nodo

**Escenario**

Se detendrá uno de los nodos de GaleraDB.

**Comando de referencia**

```bash
docker stop NOMBRE_REAL_DEL_CONTENEDOR_GALERA1
```

**Objetivo**

Comprobar si ProxySQL detecta la indisponibilidad del nodo y dirige las consultas a los miembros disponibles.

**Comprobaciones**

- Estado de los nodos restantes.
- Estado de ProxySQL.
- Respuesta de las consultas.
- Funcionamiento de la aplicación.
- Funcionamiento de la página web.

**Evidencia**

Pendiente: agregar las capturas y los resultados obtenidos.

### 16.5 Prueba de caída de la capa web

**Escenario**

Se detendrá uno de los servidores web.

**Objetivo**

Comprobar si el balanceador dirige las peticiones a los servidores restantes.

**Comando de referencia**

```bash
docker stop NOMBRE_REAL_DEL_CONTENEDOR_WEB1
```

**Comprobaciones**

- Respuesta de la página.
- Estado del balanceador.
- Estado de los servidores web restantes.
- Alertas registradas en Nagios.

**Evidencia**

Pendiente: agregar las capturas de la página funcionando y del monitoreo.

### 16.6 Prueba de caída de la capa de aplicación

**Escenario**

Se detendrá una de las instancias de la API.

**Objetivo**

Comprobar si las otras instancias continúan atendiendo las solicitudes.

**Comando de referencia**

```bash
docker stop NOMBRE_REAL_DEL_CONTENEDOR_APP1
```

**Comprobaciones**

- Respuesta de la API.
- Estado del balanceador de aplicación.
- Estado de las instancias restantes.
- Códigos HTTP obtenidos.
- Alertas registradas en Nagios.

**Evidencia**

Pendiente: agregar las capturas y los resultados obtenidos.

### 16.7 Prueba de Chaos Engineering

**Escenario**

Se simulará un fallo múltiple deteniendo dos nodos de GaleraDB.

**Objetivo**

Observar cómo responde la infraestructura ante la pérdida simultánea de varios nodos.

**Comandos de referencia**

```bash
docker stop NOMBRE_REAL_DEL_CONTENEDOR_GALERA1
docker stop NOMBRE_REAL_DEL_CONTENEDOR_GALERA2
```

**Consideración técnica**

La disponibilidad de GaleraDB depende del estado del clúster y de las condiciones de quórum. Por ello, no se debe asumir que el nodo restante podrá aceptar escrituras sin verificar primero el estado real del clúster.

**Comprobaciones**

- Estado de GaleraDB.
- Estado de ProxySQL.
- Alertas de Nagios.
- Respuesta de la aplicación.
- Funcionamiento de la página web.

**Evidencia**

Pendiente: agregar las capturas y los resultados obtenidos.

---

## 17. Pruebas de carga

Además de las pruebas de caída de nodos, se realizarán pruebas para observar el comportamiento del sistema cuando recibe múltiples solicitudes.

Para ello se utilizarán dos equipos conectados a la misma red local.

### 17.1 PC A: servidor

La PC A ejecutará la infraestructura mediante Docker Desktop.

En este equipo estarán los contenedores que forman parte del sistema distribuido.

### 17.2 PC B: cliente

La PC B se utilizará para generar solicitudes hacia la infraestructura y comprobar la respuesta de la aplicación.

### 17.3 Comprobación de conectividad

Antes de comenzar, se comprobará que ambos equipos puedan comunicarse mediante la red local.

Desde PowerShell, en la PC A, se puede habilitar la respuesta a solicitudes ICMPv4 mediante una regla de firewall ejecutada con permisos de administrador:

```powershell
New-NetFirewallRule -Name "Allow_Ping" -DisplayName "Permitir Ping" -Protocol ICMPv4 -IcmpType 8 -Action Allow
```

Después, desde la PC B, se comprobará la conectividad:

```powershell
ping DIRECCION_IP_PC_A
```

Se debe sustituir `DIRECCION_IP_PC_A` por la dirección IP real del equipo servidor.

### 17.4 Generación de solicitudes

Desde PowerShell, en la PC B, se pueden generar múltiples solicitudes hacia la dirección del servidor.

El siguiente ejemplo utiliza una dirección IP de referencia que debe sustituirse por la dirección real del equipo servidor:

```powershell
1..50 | ForEach-Object {
    Start-Job -ScriptBlock {
        1..20 | ForEach-Object {
            Invoke-WebRequest -Uri "http://DIRECCION_IP_PC_A/" -UseBasicParsing
        }
    }
}
```

Este ejemplo genera trabajos en paralelo para realizar múltiples solicitudes HTTP.

**Nota:** la cantidad de trabajos y solicitudes debe ajustarse a la capacidad de los equipos. También conviene controlar y cerrar los trabajos de PowerShell una vez finalizada la prueba.

### 17.5 Comprobaciones

Durante la prueba se observarán:

- Disponibilidad de la página.
- Respuestas HTTP.
- Estado de los contenedores.
- Comportamiento de los balanceadores.
- Uso de recursos.
- Comportamiento de las bases de datos.

**Evidencia**

Pendiente: agregar las capturas de la prueba de carga.

---

## 18. Tabla de resultados

Los resultados de las pruebas se registrarán en la siguiente tabla.

| Prueba | Componente afectado | ¿La página continuó funcionando? | Resultado |
|---|---|---|---|
| Caída de un nodo MongoDB | MongoDB | Pendiente | Pendiente |
| Caída de dos nodos MongoDB | MongoDB | Pendiente | Pendiente |
| Caída del principal de Redis | Redis | Pendiente | Pendiente |
| Caída de un nodo GaleraDB | GaleraDB | Pendiente | Pendiente |
| Caída de un servidor web | Capa de presentación | Pendiente | Pendiente |
| Caída de una instancia de la API | Capa de aplicación | Pendiente | Pendiente |
| Caída simultánea de dos nodos GaleraDB | GaleraDB | Pendiente | Pendiente |
| Prueba de carga | Arquitectura completa | Pendiente | Pendiente |

En cada caso se documentará lo que ocurrió realmente, incluyendo las posibles interrupciones, los errores encontrados y la forma en que se recuperó el servicio.

---

## 19. Evidencias del proyecto

En este apartado se agregarán las capturas obtenidas durante el desarrollo y las pruebas.

### 19.1 Docker Desktop

Pendiente: insertar una captura de Docker Desktop mostrando los contenedores del proyecto.

### 19.2 MongoDB

Pendiente: insertar capturas de los nodos y del estado del Replica Set.

### 19.3 Redis

Pendiente: insertar capturas de Redis, la réplica y Sentinel.

### 19.4 GaleraDB y ProxySQL

Pendiente: insertar capturas de los nodos del clúster y la configuración de ProxySQL.

### 19.5 Nagios

Pendiente: insertar capturas del monitoreo y las alertas generadas durante las pruebas.

### 19.6 Página web

Pendiente: insertar capturas que muestren el funcionamiento de la página durante las pruebas de tolerancia a fallos.

---

## 20. Conclusión

Durante este proyecto trabajamos en la ejecución y mejora de una arquitectura distribuida de tres capas.

Para ello utilizamos Docker Desktop para ejecutar y administrar los contenedores, Visual Studio Code para revisar y modificar los archivos del proyecto y la terminal para ejecutar los comandos necesarios durante el desarrollo.

Las mejoras se centraron en los componentes solicitados en el archivo `ToDo.md`.

En MongoDB se trabajó en la configuración de un Replica Set de tres nodos para mejorar la disponibilidad de la base de datos.

En Redis se trabajó en la replicación, la supervisión mediante Sentinel y los mecanismos de persistencia AOF y RDB.

En GaleraDB se incorporó ProxySQL como intermediario entre la aplicación y el clúster. También se trabajó en el enrutamiento de consultas y el control de las conexiones.

Finalmente, se prepararon diferentes pruebas para comprobar el comportamiento de los servicios cuando uno o varios nodos dejan de estar disponibles.

Los resultados de estas pruebas, junto con el diagrama de arquitectura y las evidencias, se incorporarán en los apartados correspondientes para documentar el funcionamiento real de la infraestructura.