# Sistema Distribuido de Alta Disponibilidad y Resiliencia

## 1. Introducción

En este proyecto se trabajó con una arquitectura de sistema distribuido de tres capas, con el objetivo de ejecutar el proyecto proporcionado por el profesor y realizar diferentes mejoras para aumentar su disponibilidad, tolerancia a fallos y capacidad de recuperación.

El trabajo se realizó tomando como referencia el archivo `ToDo.md`, donde se encuentran las actividades y mejoras que deben implementarse en los diferentes componentes de la arquitectura.

Los principales componentes trabajados fueron:

- **MongoDB:** punto 2.1 del `ToDo.md`.
- **Redis:** puntos 2.2 y 2.3 del `ToDo.md`.
- **GaleraDB:** todo el punto 3 del `ToDo.md`.

Además de realizar las modificaciones de configuración, se prepararon diferentes pruebas para comprobar el comportamiento del sistema cuando alguno de sus nodos deja de estar disponible.

La documentación está organizada de la siguiente manera:

1. Herramientas utilizadas.
2. Preparación del entorno.
3. Ejecución inicial del proyecto.
4. Revisión del archivo `ToDo.md`.
5. Mejoras realizadas en MongoDB.
6. Mejoras realizadas en Redis.
7. Persistencia de Redis.
8. Mejoras realizadas en GaleraDB.
9. Implementación de ProxySQL.
10. Configuración de lectura y escritura.
11. Configuración del pool de conexiones.
12. Ejecución de la arquitectura modificada.
13. Diagrama de la arquitectura.
14. Pruebas de tolerancia a fallos.
15. Resultados de las pruebas.
16. Conclusión.

---

# 2. Herramientas utilizadas

Para desarrollar, modificar, ejecutar y probar el proyecto se utilizaron diferentes herramientas. Cada una cumplió una función específica durante el desarrollo.

## 2.1 Docker Desktop

Para ejecutar el sistema distribuido se utilizó **Docker Desktop**, ya que permite crear, iniciar, detener y administrar los diferentes contenedores que forman parte de la arquitectura.

Docker fue una de las herramientas principales del proyecto debido a que los diferentes servicios de la aplicación se ejecutan mediante contenedores.

Durante el desarrollo se utilizó Docker Desktop para:

- Ejecutar los servicios del sistema.
- Comprobar el estado de los contenedores.
- Iniciar y detener servicios.
- Revisar los logs de los contenedores.
- Comprobar que los diferentes componentes estuvieran funcionando.
- Simular la caída de determinados nodos durante las pruebas.

También permitió observar de forma visual los contenedores que forman parte de la infraestructura y comprobar cuáles se encontraban activos.

---

## 2.2 Visual Studio Code

Se utilizó **Visual Studio Code** como editor principal para revisar la estructura del proyecto, analizar los archivos de configuración y realizar las modificaciones necesarias.

Desde Visual Studio Code se trabajó directamente con los archivos relacionados con Docker, MongoDB, Redis, GaleraDB, balanceadores y la aplicación.

Entre las principales carpetas del proyecto se encuentran:

```text
application/
database/
haproxy/
keepalived/
mongo/
redis/
nagios/
resilience-lab/
web/
```

También se revisaron archivos importantes como:

```text
docker-compose.yml
docker-compose.mine.yml
ToDo.md
```

Visual Studio Code permitió tener una visión general de cómo estaba organizado el proyecto y facilitó la modificación de los diferentes archivos de configuración.

---

## 2.3 Terminal y PowerShell

La terminal se utilizó para ejecutar los diferentes comandos necesarios durante el desarrollo y las pruebas.

Desde la terminal se realizaron tareas como:

- Clonar el repositorio.
- Acceder a la carpeta del proyecto.
- Abrir el proyecto en Visual Studio Code.
- Levantar los contenedores.
- Revisar el estado de los servicios.
- Detener contenedores.
- Consultar información de los servicios.
- Realizar pruebas de funcionamiento.
- Simular la caída de diferentes nodos.

### Clonar el repositorio

El proyecto se obtuvo mediante Git utilizando:

```bash
git clone https://github.com/tuxtter/distributedsystems.git
```

Después se ingresó a la carpeta del proyecto:

```bash
cd distributedsystems
```

### Abrir el proyecto en Visual Studio Code

Para abrir directamente la carpeta del proyecto:

```bash
code .
```

### Comprobar los contenedores

Para revisar los contenedores que se encuentran ejecutándose:

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
```

### Detener un contenedor

Durante las pruebas se utilizó:

```bash
docker stop NOMBRE_DEL_CONTENEDOR
```

Este comando permitió detener determinados servicios de forma controlada para comprobar cómo responde el sistema ante la pérdida de un nodo.

---

## 2.4 Git y GitHub

Se utilizó **Git** para clonar y administrar el código del proyecto, mientras que **GitHub** se utilizó como plataforma para almacenar el repositorio y documentar el trabajo realizado.

El repositorio base utilizado fue:

```text
https://github.com/tuxtter/distributedsystems
```

Git también permite mantener un registro de los cambios realizados durante el desarrollo del proyecto.

---

## 2.5 Archivos de configuración y documentación

Durante la revisión del proyecto se utilizaron los archivos de configuración y documentación incluidos en el repositorio.

Uno de los archivos más importantes fue:

```text
ToDo.md
```

Este archivo contiene los puntos que debían atenderse para mejorar la arquitectura.

También se revisaron diferentes carpetas y archivos relacionados con los servicios de la infraestructura.

| Carpeta o archivo | Función dentro del proyecto |
|---|---|
| `application/` | Código de la API desarrollada en Node.js y sus archivos de configuración. |
| `database/` | Scripts SQL relacionados con la base de datos. |
| `haproxy/` | Configuración de los balanceadores y del enrutamiento de conexiones. |
| `keepalived/` | Configuración relacionada con la alta disponibilidad de los balanceadores. |
| `nagios/` | Archivos de configuración para el monitoreo de los servicios. |
| `resilience-lab/` | Material y herramientas para las pruebas de carga y resiliencia. |
| `web/` | Archivos del frontend y configuración de Nginx. |
| `mongo/` | Configuraciones y scripts relacionados con MongoDB. |
| `redis/` | Configuraciones relacionadas con Redis y Sentinel. |
| `ToDo.md` | Lista de tareas y mejoras solicitadas para la arquitectura. |
| `docker-compose.yml` | Definición de servicios y configuración de la infraestructura original. |
| `docker-compose.mine.yml` | Archivo Compose utilizado para las modificaciones realizadas durante el proyecto. |

---

# 3. Preparación del entorno

Antes de comenzar con las modificaciones se preparó el entorno de trabajo.

El primer paso fue obtener el repositorio proporcionado por el profesor mediante Git:

```bash
git clone https://github.com/tuxtter/distributedsystems.git
```

Después se ingresó al directorio:

```bash
cd distributedsystems
```

Una vez dentro del proyecto, se abrió en Visual Studio Code:

```bash
code .
```

Desde Visual Studio Code se revisó la estructura de carpetas y archivos para identificar los diferentes componentes de la arquitectura.

También se inició Docker Desktop para poder ejecutar los contenedores y observar su estado durante el desarrollo.

---

# 4. Ejecución inicial del proyecto

Antes de realizar modificaciones, primero se ejecutó el proyecto original para comprobar su funcionamiento y conocer cómo estaba organizada la arquitectura.

La intención de esta primera ejecución fue verificar que los servicios proporcionados por el profesor funcionaran correctamente antes de comenzar a realizar cambios.

Para levantar los servicios se utilizó Docker Compose:

```bash
docker compose up -d
```

Después se comprobó el estado de los contenedores:

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
```

También se utilizó Docker Desktop para comprobar visualmente los contenedores que estaban activos.

Esta primera ejecución permitió identificar los diferentes componentes del sistema y comprender la relación entre las capas de la arquitectura.

---

# 5. Revisión del archivo `ToDo.md`

Después de comprobar el funcionamiento inicial del proyecto, se revisó el archivo `ToDo.md`.

Este archivo contiene los puntos que debían implementarse para mejorar la arquitectura.

Los principales cambios solicitados fueron:

### MongoDB

- Punto **2.1**.

### Redis

- Punto **2.2**.
- Punto **2.3**.

### GaleraDB

- Todo el **punto 3**.

A partir de estos requisitos se realizaron las modificaciones necesarias en los archivos de configuración y en `docker-compose.mine.yml`.

---

# 6. Mejoras realizadas en MongoDB

## 6.1 Objetivo

El objetivo del punto **2.1** fue mejorar la disponibilidad de MongoDB y evitar que una sola instancia se convierta en un punto único de fallo.

Para esto se implementó un **Replica Set de MongoDB compuesto por tres nodos**.

Los nodos utilizados fueron:

```text
mongodb1
mongodb2
mongodb3
```

El Replica Set fue denominado:

```text
rs0
```

---

## 6.2 Configuración del Replica Set

La arquitectura de MongoDB quedó organizada de la siguiente manera:

```text
                MongoDB Replica Set
                       rs0
                        |
        +---------------+---------------+
        |               |               |
        v               v               v
    mongodb1        mongodb2        mongodb3
     Primary        Secondary       Secondary
```

El nodo que actúa como `Primary` puede cambiar dependiendo del estado del Replica Set.

Los otros nodos mantienen una copia de los datos y participan en el funcionamiento del conjunto.

---

## 6.3 Archivo de autenticación

Para permitir la comunicación segura entre los miembros del Replica Set se creó:

```text
mongo/keyfile
```

Este archivo se utiliza como mecanismo de autenticación entre los nodos de MongoDB.

También se establecieron permisos restringidos sobre el archivo.

---

## 6.4 Script de inicialización

Para automatizar la creación del Replica Set se creó:

```text
mongo/rs-init.sh
```

Este script permite inicializar el Replica Set `rs0` y registrar los diferentes miembros:

```text
mongodb1
mongodb2
mongodb3
```

Esto evita tener que realizar manualmente toda la configuración cada vez que se inicia la infraestructura.

---

## 6.5 Configuración en Docker Compose

Los tres nodos de MongoDB fueron configurados dentro de:

```text
docker-compose.mine.yml
```

La estructura utilizada es:

```text
MongoDB
│
├── mongodb1
├── mongodb2
└── mongodb3
```

De esta manera Docker puede iniciar los tres nodos dentro de la misma infraestructura.

---

## 6.6 Modificación de la conexión de la aplicación

También fue necesario modificar la conexión utilizada por la aplicación para que no dependiera exclusivamente de un único servidor MongoDB.

La conexión utiliza varios nodos:

```text
mongodb://mongodb1:27017,mongodb2:27017,mongodb3:27017/db
```

Esta configuración se realizó en los archivos relacionados con la aplicación:

```text
application/index.js
application/.env
```

Al proporcionar varios servidores, el cliente de MongoDB puede conocer los diferentes miembros del Replica Set y determinar cuál es el nodo primario disponible.

---

# 7. Mejoras realizadas en Redis

## 7.1 Redis — Punto 2.2

El objetivo del punto **2.2** fue mejorar la disponibilidad de Redis mediante replicación y mecanismos de supervisión.

Se configuró una instancia principal:

```text
redis-master
```

y una réplica:

```text
redis-replica
```

La arquitectura queda de forma simplificada:

```text
                 Redis
                   |
             redis-master
                   |
                   v
             redis-replica
```

La réplica mantiene información del nodo principal y permite disponer de otro nodo en caso de que el principal deje de estar disponible.

---

## 7.2 Configuración de Redis

La configuración principal se realizó mediante:

```text
redis/redis.conf
```

En este archivo se establecieron los parámetros necesarios para la comunicación entre el nodo principal y su réplica.

---

## 7.3 Redis Sentinel

También se configuraron tres instancias de Redis Sentinel:

```text
redis-sentinel-1
redis-sentinel-2
redis-sentinel-3
```

Los archivos utilizados fueron:

```text
redis/sentinel-1.conf
redis/sentinel-2.conf
redis/sentinel-3.conf
```

Los Sentinel supervisan el estado del nodo principal y trabajan mediante un mecanismo de quórum.

La arquitectura puede representarse de forma simplificada:

```text
             Redis Sentinel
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
```

Si los Sentinel determinan que el nodo principal ha fallado, pueden iniciar el proceso de failover y promover la réplica.

---

# 8. Persistencia de Redis — Punto 2.3

Además de la replicación y Sentinel, se configuraron mecanismos de persistencia para reducir el riesgo de pérdida de información.

Los mecanismos utilizados fueron:

- **AOF — Append Only File**
- **RDB — Redis Database Snapshots**

---

## 8.1 AOF

Se habilitó el mecanismo **AOF** en:

```text
redis/redis.conf
```

AOF permite registrar las operaciones realizadas sobre Redis en un archivo.

Esto proporciona un mecanismo de recuperación de información después de un reinicio o fallo del servicio.

---

## 8.2 RDB

También se habilitó el mecanismo **RDB**, que permite crear snapshots periódicos del estado de Redis.

De forma simplificada:

```text
Redis
  |
  +----> AOF
  |
  +----> RDB
```

La combinación de AOF y RDB proporciona diferentes mecanismos para recuperar los datos después de un reinicio.

---

# 9. Mejoras realizadas en GaleraDB — Punto 3

## 9.1 Objetivo

El punto 3 del `ToDo.md` está enfocado en mejorar la arquitectura de GaleraDB y evitar que la aplicación dependa directamente de un único nodo.

El clúster está compuesto por:

```text
galera1
galera2
galera3
```

La estructura general es:

```text
              GaleraDB Cluster
                     |
        +------------+------------+
        |            |            |
        v            v            v
     galera1      galera2      galera3
```

---

# 10. ProxySQL

## 10.1 ProxySQL como intermediario

Una de las principales mejoras realizadas fue incorporar **ProxySQL** entre la aplicación y GaleraDB.

La arquitectura pasó a tener la siguiente estructura:

```text
             Aplicación Node.js
                     |
                     v
                 ProxySQL
                     |
          +----------+----------+
          |          |          |
          v          v          v
       galera1    galera2    galera3
```

ProxySQL funciona como intermediario y administra las conexiones hacia los diferentes nodos de GaleraDB.

---

## 10.2 Puertos utilizados

ProxySQL utiliza principalmente:

```text
6033 -> conexiones de las aplicaciones
6032 -> administración de ProxySQL
```

La aplicación utiliza ProxySQL como punto de conexión en lugar de depender directamente de un nodo específico.

---

# 11. Read/Write Split

Otra de las mejoras realizadas fue configurar reglas para separar las operaciones de lectura y escritura.

Las operaciones de lectura incluyen principalmente:

```sql
SELECT
```

Mientras que las operaciones de escritura incluyen:

```sql
INSERT
UPDATE
DELETE
```

Las reglas se configuraron en:

```text
proxysql/proxysql.cnf
```

La idea general es:

```text
                  Aplicación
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
```

De esta manera ProxySQL puede distribuir las consultas según el tipo de operación.

---

# 12. Pool de conexiones

También se realizaron modificaciones relacionadas con la cantidad de conexiones utilizadas por la aplicación.

En:

```text
application/index.js
```

se estableció:

```javascript
connectionLimit: 20
```

Este parámetro permite limitar el número de conexiones disponibles para cada instancia de la aplicación.

También se ajustó la configuración de conexiones en ProxySQL para evitar una cantidad excesiva de conexiones durante momentos de alta demanda.

El objetivo es mantener controlado el consumo de recursos y evitar una saturación de las conexiones disponibles.

---

# 13. Resumen de las mejoras realizadas

Después de realizar las modificaciones, la arquitectura cuenta con diferentes mecanismos destinados a mejorar la disponibilidad y tolerancia a fallos.

| Componente | Mejora | Objetivo |
|---|---|---|
| MongoDB | Replica Set de 3 nodos | Evitar depender de un único nodo |
| MongoDB | `keyfile` | Autenticación entre miembros |
| MongoDB | `rs-init.sh` | Automatizar la inicialización |
| MongoDB | Conexión multi-seed | Conocer varios nodos |
| Redis | Réplica | Mantener una copia de los datos |
| Redis | Redis Sentinel | Supervisar el servicio |
| Redis | Failover | Promover una réplica |
| Redis | AOF | Persistencia de operaciones |
| Redis | RDB | Snapshots periódicos |
| GaleraDB | 3 nodos | Mantener un clúster |
| GaleraDB | ProxySQL | Administrar conexiones |
| GaleraDB | Read/Write Split | Distribuir las consultas |
| GaleraDB | Pool de conexiones | Controlar las conexiones |

---

# 14. Ejecución de la arquitectura modificada

Después de realizar las modificaciones, se utilizó:

```text
docker-compose.mine.yml
```

para levantar la arquitectura modificada.

El comando utilizado fue:

```bash
docker compose -f docker-compose.mine.yml up -d
```

Después se comprobó el estado de los contenedores:

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
```

También se utilizó Docker Desktop para revisar visualmente los servicios que estaban ejecutándose.

Antes de realizar las pruebas de tolerancia a fallos se verificó que los diferentes servicios estuvieran disponibles.

---

# 15. Verificación de los servicios

Una vez levantada la arquitectura modificada, se revisaron los contenedores para confirmar que los diferentes componentes estuvieran funcionando.

Se utilizó:

```bash
docker ps
```

También se revisó el estado mediante Docker Desktop.

La finalidad de esta comprobación fue asegurarse de que la infraestructura estuviera funcionando correctamente antes de comenzar las pruebas de fallos.

---

# 16. Diagrama de la arquitectura

En esta sección se colocará el diagrama final de la arquitectura realizado para el proyecto.

> **Pendiente: colocar aquí el diagrama de arquitectura.**

El diagrama deberá mostrar:

- Capa de presentación.
- Balanceadores.
- Servidores web.
- Capa de aplicación.
- Instancias de la API.
- MongoDB y sus tres nodos.
- Redis.
- Réplica de Redis.
- Redis Sentinel.
- ProxySQL.
- GaleraDB.
- Comunicación entre los diferentes componentes.

---

# 17. Pruebas de tolerancia a fallos

Después de implementar las mejoras se realizarán diferentes pruebas para comprobar si la arquitectura puede continuar funcionando cuando alguno de sus componentes deja de estar disponible.

Estas pruebas permitirán comprobar en la práctica si los mecanismos de replicación, failover y balanceo funcionan correctamente.

La idea principal de las pruebas es detener determinados nodos y comprobar si los servicios restantes son capaces de mantener la aplicación funcionando.

---

# 18. Prueba de MongoDB

## 18.1 Caída de un nodo

### Escenario

Se detendrá uno de los nodos de MongoDB:

```text
mongodb1
```

El objetivo es comprobar que los otros nodos del Replica Set continúan disponibles.

Se verificará:

- Estado de `mongodb2`.
- Estado de `mongodb3`.
- Estado del Replica Set.
- Respuesta de la aplicación.
- Funcionamiento de la página web.

### Comando utilizado

```bash
docker stop mongodb1
```

### Resultado esperado

El sistema debería continuar funcionando utilizando los nodos disponibles, dependiendo del estado y del quórum del Replica Set.

### Evidencia

> **Pendiente: colocar aquí las capturas de la prueba.**

---

# 19. Prueba de caída de dos nodos MongoDB

## 19.1 Escenario

Para realizar una prueba más exigente se detendrán dos nodos:

```text
mongodb1
mongodb2
```

El nodo restante será:

```text
mongodb3
```

### Comandos

```bash
docker stop mongodb1
docker stop mongodb2
```

### Objetivo

Comprobar cómo responde MongoDB cuando solamente queda un nodo disponible.

También se comprobará el comportamiento de la aplicación y de la página web.

### Evidencia

> **Pendiente: colocar aquí las capturas de la prueba.**

---

# 20. Prueba de Redis

## 20.1 Caída del nodo principal

### Escenario

Se detendrá:

```text
redis-master
```

### Comando

```bash
docker stop redis-master
```

Después se observará el comportamiento de:

- Redis Sentinel.
- La réplica.
- El proceso de failover.
- La aplicación.
- La página web.

### Objetivo

Comprobar si Redis Sentinel detecta la caída del nodo principal y realiza el proceso correspondiente para mantener disponible el servicio.

### Evidencia

> **Pendiente: colocar aquí las capturas y resultados.**

---

# 21. Prueba de GaleraDB

## 21.1 Caída de un nodo

### Escenario

Se detendrá uno de los nodos del clúster:

```text
galera1
```

### Comando

```bash
docker stop galera1
```

### Objetivo

Comprobar si ProxySQL puede continuar utilizando los nodos disponibles:

```text
galera2
galera3
```

También se comprobará si la aplicación continúa respondiendo correctamente.

### Evidencia

> **Pendiente: colocar aquí las capturas y resultados.**

---

# 22. Pruebas de carga y funcionamiento

Además de las pruebas de caída de nodos, se realizarán pruebas para comprobar que la aplicación continúa respondiendo cuando recibe múltiples solicitudes.

Las pruebas se realizarán desde otro equipo conectado a la misma red local.

La infraestructura estará ubicada en un equipo servidor y otro equipo será utilizado como cliente para generar tráfico.

## 22.1 PC A — Servidor

La PC A será la encargada de ejecutar la infraestructura mediante Docker.

En ella estarán ejecutándose los diferentes contenedores que forman el sistema distribuido.

---

## 22.2 PC B — Cliente

La PC B será utilizada para generar peticiones hacia la infraestructura.

Desde este equipo se realizarán las pruebas de carga y se comprobará si la aplicación continúa respondiendo correctamente.

---

# 23. Prueba de conectividad entre equipos

Antes de comenzar con las pruebas de carga se comprobará que ambos equipos puedan comunicarse mediante la red local.

En la PC A se puede habilitar la respuesta a solicitudes ICMP mediante PowerShell con permisos de administrador:

```powershell
New-NetFirewallRule -Name "Allow_Ping" -DisplayName "Permitir Ping" -Protocol ICMPv4 -IcmpType 8 -Action Allow
```

Posteriormente, desde la PC B se puede comprobar la conectividad mediante:

```powershell
ping DIRECCION_IP_PC_A
```

El objetivo es verificar que existe comunicación entre los dos equipos antes de realizar las pruebas.

---

# 24. Prueba de carga

Desde la PC B se pueden generar múltiples solicitudes hacia el balanceador de carga de la PC A.

Por ejemplo:

```powershell
1..50 | ForEach-Object {
    Start-Job -ScriptBlock {
        1..20 | ForEach-Object {
            Invoke-WebRequest -Uri "http://DIRECCION_IP_PC_A/" -UseBasicParsing
        }
    }
}
```

El objetivo de esta prueba es generar múltiples solicitudes concurrentes y observar el comportamiento de la arquitectura.

Durante la prueba se comprobará:

- Respuesta de la página.
- Código HTTP.
- Estado de los contenedores.
- Uso de recursos.
- Comportamiento de los balanceadores.
- Comportamiento de las bases de datos.

### Evidencia

> **Pendiente: colocar aquí las capturas de la prueba de carga.**

---

# 25. Prueba de caída de la capa Web

También se realizará una prueba sobre la capa de presentación.

Se detendrá uno de los servidores web, por ejemplo:

```text
web1
```

Comando:

```bash
docker stop NOMBRE_DEL_CONTENEDOR_WEB1
```

Después se comprobará si el balanceador redirige las solicitudes hacia los otros servidores disponibles:

```text
web2
web3
```

### Resultado esperado

La página debería continuar disponible mientras existan otros servidores web funcionando.

### Evidencia

> **Pendiente: colocar aquí la captura de la página funcionando.**

> **Pendiente: colocar aquí la captura de Nagios mostrando el nodo detenido.**

---

# 26. Prueba de caída de la capa de aplicación

Se realizará una prueba similar sobre la capa de aplicación.

Se detendrá una de las instancias de la API, por ejemplo:

```text
app1
```

Después se comprobará si el balanceador de aplicación dirige las solicitudes hacia:

```text
app2
app3
```

### Resultado esperado

La API debería continuar respondiendo mediante las instancias disponibles.

### Evidencia

> **Pendiente: colocar aquí la captura de Nagios.**

> **Pendiente: colocar aquí la evidencia de las respuestas HTTP.**

---

# 27. Prueba de caída de GaleraDB

Se detendrá uno de los nodos del clúster:

```text
galera1
```

Después se observará el comportamiento de ProxySQL y de los nodos restantes:

```text
galera2
galera3
```

### Resultado esperado

ProxySQL debería detectar la disponibilidad de los nodos restantes y continuar enviando las consultas hacia los servidores disponibles.

### Evidencia

> **Pendiente: colocar aquí la captura de la prueba.**

---

# 28. Prueba de Chaos Engineering

Como prueba adicional se realizará una prueba de **Chaos Engineering**, donde se provocará la caída de más de un nodo para observar cómo responde el sistema ante un escenario más crítico.

Por ejemplo, se pueden detener simultáneamente:

```text
galera1
galera2
```

dejando disponible:

```text
galera3
```

El objetivo es comprobar el comportamiento de la infraestructura ante una falla múltiple.

Durante esta prueba se observará:

- Estado de los nodos.
- Alertas de Nagios.
- Estado de ProxySQL.
- Respuesta de la aplicación.
- Respuesta de la página web.
- Códigos HTTP obtenidos.

### Evidencia

> **Pendiente: colocar aquí las capturas de la prueba de Chaos Engineering.**

---

# 29. Resultados de las pruebas

Los resultados de las pruebas se registrarán en la siguiente tabla:

| Prueba | Nodo o servicio detenido | ¿La página continuó funcionando? | Resultado |
|---|---|---|---|
| MongoDB | `mongodb1` | Pendiente | Pendiente |
| MongoDB | `mongodb1` + `mongodb2` | Pendiente | Pendiente |
| Redis | `redis-master` | Pendiente | Pendiente |
| GaleraDB | `galera1` | Pendiente | Pendiente |
| Web | `web1` | Pendiente | Pendiente |
| Aplicación | `app1` | Pendiente | Pendiente |
| Chaos Engineering | `galera1` + `galera2` | Pendiente | Pendiente |

En cada prueba se agregarán las evidencias correspondientes y una explicación de lo ocurrido.

---

# 30. Evidencias

En esta sección se colocarán las capturas obtenidas durante las diferentes pruebas.

## 30.1 Docker Desktop

> **Pendiente: colocar captura de Docker Desktop mostrando los contenedores.**

---

## 30.2 MongoDB

> **Pendiente: colocar captura del Replica Set.**

---

## 30.3 Redis

> **Pendiente: colocar captura de Redis y Sentinel.**

---

## 30.4 GaleraDB y ProxySQL

> **Pendiente: colocar captura de GaleraDB y ProxySQL.**

---

## 30.5 Nagios

> **Pendiente: colocar capturas del monitoreo mediante Nagios.**

---

## 30.6 Página web

> **Pendiente: colocar capturas de la página funcionando durante las pruebas.**

---

# 31. Conclusión

Durante este proyecto se trabajó con una arquitectura distribuida de tres capas utilizando diferentes herramientas para mejorar su disponibilidad y tolerancia a fallos.

Docker Desktop permitió ejecutar y administrar los diferentes servicios mediante contenedores, mientras que Visual Studio Code se utilizó para revisar la estructura del proyecto y realizar las modificaciones necesarias. La terminal y PowerShell permitieron ejecutar comandos, iniciar los servicios, revisar su estado y realizar las diferentes pruebas.

Las mejoras principales se enfocaron en **MongoDB, Redis y GaleraDB**, siguiendo los puntos establecidos en el archivo `ToDo.md`.

En MongoDB se implementó un **Replica Set de tres nodos**, buscando evitar la dependencia de un único nodo y permitir que los miembros del conjunto participen en la elección del nodo primario.

En Redis se configuró una arquitectura con **replicación y Redis Sentinel**, además de mecanismos de persistencia mediante **AOF y RDB**.

En GaleraDB se incorporó **ProxySQL** para gestionar las conexiones entre la aplicación y los diferentes nodos del clúster. También se configuraron reglas para separar las operaciones de lectura y escritura y se estableció un límite de conexiones en la aplicación.

Finalmente, las pruebas de tolerancia a fallos permitirán comprobar en la práctica cómo responde el sistema cuando determinados nodos dejan de estar disponibles.

El objetivo principal de estas pruebas es comprobar que la arquitectura no dependa de un único componente y que, cuando sea posible, los servicios restantes puedan continuar atendiendo las solicitudes sin que el usuario perciba una interrupción del sistema.

Los resultados finales, las capturas de las pruebas y el diagrama de arquitectura se incorporarán en los apartados correspondientes de esta documentación.