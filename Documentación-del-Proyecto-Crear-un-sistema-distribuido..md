# Documentación del Sistema Distribuido de Alta Disponibilidad y Resiliencia (3 Capas)

Este documento contiene la guía técnica del proyecto final, incluyendo la clonación del repositorio, la preparación del entorno, la implementación de mejoras en la arquitectura y la ejecución de las Pruebas de Concepto (*Proof of Concept*, PoC).

---

## 1. Preparación del Entorno de Desarrollo

### Paso 1.1: Clonación del Repositorio Base

El proyecto se inició clonando el repositorio base proporcionado por el profesor Ismael Jiménez en GitHub.

```bash
git clone https://github.com/tuxtter/distributedsystems.git
cd distributedsystems
```

### Paso 1.2: Apertura e Inspección en Visual Studio Code

1. Se abrió el repositorio clonado en **Visual Studio Code** ejecutando el siguiente comando:

   ```bash
   code .
   ```

2. Se revisaron los componentes y la estructura principal del proyecto en el explorador de archivos:

   - `application/`: API backend desarrollada en Node.js y Express. Contiene archivos como `index.js`, `Dockerfile` y `package.json`.
   - `database/`: Scripts de inicialización SQL, como `catalog.sql`.
   - `haproxy/`: Archivos de configuración para la capa de balanceo de carga, como `presentation.cfg` y `application.cfg`.
   - `keepalived/`: Archivos de configuración para la IP flotante y la alta disponibilidad, como `presentation-master.conf` y `application-master.conf`.
   - `nagios/`: Configuración del sistema de monitoreo en tiempo real, incluyendo `architecture.cfg`.
   - `resilience-lab/`: Entorno de laboratorios de resiliencia, scripts de carga e ingeniería de caos. Incluye `TEST-PLAN.md` y directorios como `chaosmonkey/`, `siege/`, `ab/` y `jmeter/`.
   - `web/`: Archivos del frontend estático distribuido. Incluye `site1/`, `site2/`, `site3/` y `nginx.conf`.

### Paso 1.3: Monitoreo y Verificación con Docker Desktop

Se inició **Docker Desktop** en el equipo de desarrollo para monitorear en tiempo real la creación de contenedores, la asignación de redes virtuales entre contenedores y el estado de los volúmenes persistentes.

---

## 2. Implementación de Mejoras de Arquitectura (`ToDo.md`)

Siguiendo las especificaciones del archivo `ToDo.md` del repositorio, se realizaron modificaciones en la infraestructura y los archivos de configuración, integrándolas en el archivo `docker-compose.mine.yml`.

![VS Code: configuración de docker-compose.mine.yml](images/vscode-docker-compose-mine.png)

### Paso 2.1: MongoDB Replica Set (Punto 2.1 del ToDo)

**Objetivo:** Eliminar el punto único de fallo (*Single Point of Failure*) en la base de datos NoSQL.

**Implementación:**

1. Se creó el archivo de autenticación entre nodos `mongo/keyfile`, con permisos restringidos (`400`).
2. Se elaboró el script `mongo/rs-init.sh` para automatizar la inicialización del Replica Set denominado `rs0`.
3. Se configuraron tres contenedores de MongoDB (`mongodb1`, `mongodb2` y `mongodb3`) en `docker-compose.mine.yml`.
4. Se actualizó la cadena de conexión en `application/index.js` y `application/.env` para utilizar una URI en modo *multi-seed*:

   ```text
   mongodb://mongodb1:27017,mongodb2:27017,mongodb3:27017/db
   ```

   Esta configuración permite que la API descubra los miembros del Replica Set y se conecte al nodo primario disponible.

### Paso 2.2: Alta Disponibilidad y Monitoreo en Redis (Punto 2.2 del ToDo)

**Objetivo:** Garantizar que el servicio de caché y gestión de sesiones pueda continuar funcionando ante la caída del servidor principal.

**Implementación:**

1. Se configuró el archivo `redis/redis.conf`, definiendo los parámetros necesarios para la comunicación entre el maestro y sus réplicas.
2. Se crearon tres archivos de configuración para los monitores independientes: `redis/sentinel-1.conf`, `redis/sentinel-2.conf` y `redis/sentinel-3.conf`.
3. En `docker-compose.mine.yml` se configuraron la instancia principal `redis-master`, una réplica `redis-replica` y los tres servicios Sentinel.
4. Los procesos Sentinel supervisan el estado del nodo maestro y utilizan un mecanismo de quórum para determinar cuándo es necesario promover una réplica tras detectar un fallo.

### Paso 2.3: Durabilidad y Persistencia en Redis (Punto 2.3 del ToDo)

**Objetivo:** Reducir el riesgo de pérdida de datos almacenados en memoria, como catálogos en caché o sesiones, ante reinicios del contenedor.

**Implementación:**

1. Se modificó `redis/redis.conf` para habilitar **AOF** (*Append Only File*), que registra las operaciones de escritura para facilitar la recuperación de datos.
2. Se habilitó el mecanismo de respaldos periódicos **RDB** (*Redis Database Snapshots*), que genera instantáneas de los datos almacenados.

La combinación de AOF y RDB proporciona mecanismos complementarios de persistencia y recuperación.

### Paso 2.4: GaleraDB, ProxySQL y Pool de Conexiones (Punto 3 del ToDo)

**Objetivo:** Evitar la conexión directa a un único nodo de base de datos (`galera1`), implementar el enrutamiento de consultas y optimizar el uso de recursos.

**Implementación:**

1. **ProxySQL como enrutador:** Se incorporó ProxySQL como intermediario entre la API Node.js y el clúster GaleraDB (`galera1`, `galera2` y `galera3`). Se configuraron los puertos `6033` para las consultas y `6032` para la administración.

2. **Separación de lecturas y escrituras (*Read/Write Split*):** Se definieron reglas de inspección del tráfico SQL en `proxysql/proxysql.cnf` para dirigir las sentencias de modificación (`INSERT`, `UPDATE` y `DELETE`) al grupo de servidores correspondiente y distribuir las consultas de lectura (`SELECT`) entre los nodos configurados para esa función.

3. **Pools de conexión:** Se estableció el parámetro `connectionLimit: 20` en `application/index.js` para cada réplica del backend. Además, se ajustó el valor de `max_connections` en ProxySQL para ayudar a prevenir la saturación de conexiones durante los picos de tráfico.

---

## 3. Despliegue de la Infraestructura

Para iniciar la arquitectura distribuida de tres capas con las mejoras implementadas, se ejecutó el siguiente comando desde el directorio del proyecto:

```bash
docker compose -f docker-compose.mine.yml up -d
```

La opción `-d` permite ejecutar los contenedores en segundo plano.

Para verificar los contenedores activos y consultar su estado, se utilizó:

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
```

Este comando permite revisar el nombre y el estado de cada contenedor, facilitando la identificación de servicios activos y posibles fallos.

---

## 4. Pruebas de Concepto (PoC)

Las pruebas se realizaron utilizando dos equipos conectados a la misma red Wi-Fi local:

- **PC A:** Servidor que aloja la infraestructura mediante Docker Desktop. Dirección IP: `192.168.100.225`.
- **PC B:** Equipo cliente utilizado para generar tráfico y ejecutar las pruebas de carga y estrés.

### Paso 4.1: Configuración de Conectividad entre PC A y PC B

En la **PC A**, se ejecutó la siguiente regla en PowerShell con permisos de administrador para permitir solicitudes ICMPv4 de tipo *Echo Request*, utilizadas por el comando `ping`, a través del Firewall de Windows.

```powershell
New-NetFirewallRule -Name "Allow_Ping" -DisplayName "Permitir Ping" -Protocol ICMPv4 -IcmpType 8 -Action Allow
```

Esta configuración permite comprobar la conectividad básica entre los equipos mediante solicitudes de ping, siempre que no existan otras restricciones de red o firewall.

---

### Paso 4.2: Load Testing (Prueba de Carga y Estrés)

Desde la **PC B**, se ejecutó una simulación de peticiones concurrentes dirigidas al balanceador de carga de la **PC A**:

`http://192.168.100.225/`

El siguiente script de PowerShell crea 50 trabajos y ejecuta 20 solicitudes HTTP dentro de cada trabajo.

```powershell
1..50 | ForEach-Object {
    Start-Job -ScriptBlock {
        1..20 | ForEach-Object {
            Invoke-WebRequest -Uri "http://192.168.100.225/" -UseBasicParsing
        }
    }
}
```

La prueba permite generar hasta **1,000 solicitudes HTTP**. Sin embargo, el número de solicitudes completadas correctamente debe verificarse mediante los resultados de ejecución, ya que iniciar los trabajos no garantiza que todas las peticiones finalicen con éxito.

![Simulación de carga desde PC B](images/pcb-load-testing.png)

---

### Paso 4.3: Simple Failover Test (Prueba de Conmutación por Error por Capas)

#### 1. Capa Web (Frontend)

**Procedimiento:**

En la PC A, se detuvo el nodo `web1` mediante el siguiente comando:

```powershell
docker stop distributed-three-tier-web1-1
```

**Resultado observado:**

El balanceador `presentation-lb-master` redirigió las solicitudes hacia los nodos `web2` y `web3`. La página web continuó respondiendo durante la prueba y Nagios identificó el nodo `web1` en estado `DOWN`, representándolo en rojo.

![Navegación web activa con web1 detenido](images/web1-down-ui.png)

![Nagios detectando web1 en estado DOWN](images/web1-down-nagios.png)

#### 2. Capa de Aplicación (API Backend)

**Procedimiento:**

En la PC A, se detuvo el nodo `app1`:

```powershell
docker stop distributed-three-tier-app1-1
```

**Resultado observado:**

El balanceador `application-lb-master` dirigió las solicitudes hacia `app2` o `app3`. Durante la prueba se observaron respuestas continuas de la API con código HTTP `200`, lo que indicó que las solicitudes verificadas se procesaron correctamente.

![Nagios detectando app1 en estado DOWN](images/app1-down-nagios.png)

#### 3. Capa de Base de Datos (GaleraDB / ProxySQL)

**Procedimiento:**

En la PC A, se detuvo el nodo `galera1`:

```powershell
docker stop distributed-three-tier-galera1-1
```

**Resultado observado:**

ProxySQL mantuvo el enrutamiento de las consultas hacia los nodos disponibles, según las reglas y el estado del clúster. En la interfaz web se observaron trazas de respuestas HTTP `200` durante la prueba.

![Traza de respuesta HTTP 200 con galera1 detenido](images/galera1-down-trace.png)

---

### Paso 4.4: Chaos Engineering (Ingeniería de Caos)

**Escenario:**

Se realizó una prueba de inyección de fallos múltiples, simulando una situación en la que dos nodos de la base de datos (`galera1` y `galera2`) dejan de estar disponibles simultáneamente.

**Validación:**

1. En el panel de Nagios se registraron alertas críticas para los nodos afectados.
2. Se observó el comportamiento de ProxySQL y del servicio web ante la pérdida de dos nodos de la base de datos.
3. Se evaluó la continuidad de las respuestas de la aplicación utilizando el nodo restante, `galera3`, de acuerdo con la configuración del clúster.

Esta prueba permite analizar la resiliencia de la arquitectura ante fallos múltiples. La continuidad de las operaciones de lectura y escritura debe comprobarse por separado, ya que depende del estado del clúster GaleraDB, de la configuración de ProxySQL y de la disponibilidad de un componente que pueda aceptar escrituras.

![Nagios mostrando el estado crítico durante la prueba de caos](images/nagios-chaos-status.png)

---

## 5. Conclusiones

La implementación permitió integrar mecanismos de alta disponibilidad, balanceo de carga, persistencia y monitoreo en una arquitectura distribuida de tres capas.

MongoDB Replica Set proporciona redundancia para la base de datos NoSQL; Redis Sentinel permite supervisar las instancias de Redis y gestionar la conmutación por error; AOF y RDB ofrecen mecanismos de persistencia; y ProxySQL facilita la administración de las conexiones y el enrutamiento de consultas hacia el clúster GaleraDB.

Las pruebas de carga, la detención controlada de nodos y la inyección de fallos múltiples permitieron observar el comportamiento de los servicios ante diferentes escenarios. En conjunto, estas pruebas sirven para evaluar la capacidad de recuperación y la tolerancia a fallos de la arquitectura.

La alta disponibilidad debe validarse considerando no solo que los contenedores estén activos, sino también que las operaciones críticas continúen funcionando correctamente durante los fallos y que los datos permanezcan consistentes.

---

## 6. Referencias Técnicas

- [[Repositorio base: distributedsystems](https://github.com/tuxtter/distributedsystems)](https://github.com/tuxtter/distributedsystems)
- [[Docker Compose](https://docs.docker.com/compose/)](https://docs.docker.com/compose/)
- [[MongoDB Replica Set](https://www.mongodb.com/docs/manual/replication/)](https://www.mongodb.com/docs/manual/replication/)
- [[Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
- [[Redis Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [[ProxySQL Documentation](https://proxysql.com/documentation/)](https://proxysql.com/documentation/)
- [[Galera Cluster Documentation](https://galeracluster.com/library/documentation/)](https://galeracluster.com/library/documentation/)
- [[Nagios Core Documentation](https://www.nagios.org/documentation/)](https://www.nagios.org/documentation/)