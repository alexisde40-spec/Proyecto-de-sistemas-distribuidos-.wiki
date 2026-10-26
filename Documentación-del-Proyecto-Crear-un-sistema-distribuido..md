# Sistema Distribuido de Alta Disponibilidad y Resiliencia

## 1. Introducción
En este proyecto se trabajó con una arquitectura de sistema distribuido de tres capas, con el objetivo de ejecutar el proyecto proporcionado por el profesor y realizar diferentes mejoras para aumentar su disponibilidad, tolerancia a fallos y capacidad de recuperación.

El trabajo se realizó tomando como referencia el archivo ToDo.md, donde se encuentran las actividades y mejoras que deben implementarse en los diferentes componentes de la arquitectura.

Los principales componentes trabajados fueron:

* MongoDB: punto 2.1 del ToDo.md.
* Redis: puntos 2.2 y 2.3 del ToDo.md.
* GaleraDB: todo el punto 3 del ToDo.md.

Además de realizar las modificaciones de configuración, se prepararon diferentes pruebas para comprobar el comportamiento del sistema cuando alguno de sus nodos deja de estar disponible.

La documentación está organizada de la siguiente manera:

1. Herramientas utilizadas.
2. Preparación del entorno.
3. Ejecución inicial del proyecto.
4. Revisión del archivo ToDo.md.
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

## 2. Herramientas utilizadas
Para desarrollar, modificar, ejecutar y probar el proyecto se utilizaron diferentes herramientas. Cada una cumplió una función específica durante el desarrollo.

### 2.1 Docker Desktop
Para ejecutar el sistema distribuido se utilizó Docker Desktop, ya que permite crear, iniciar, detener y administrar los diferentes contenedores que forman parte de la arquitectura.

Docker fue una de las herramientas principales del proyecto debido a que los diferentes servicios de la aplicación se ejecutan mediante contenedores.

Durante el desarrollo se utilizó Docker Desktop para:

* Ejecutar los servicios del sistema.
* Comprobar el estado de los contenedores.
* Iniciar y detener servicios.
* Revisar los logs de los contenedores.
* Comprobar que los diferentes componentes estuvieran funcionando.
* Simular la caída de determinados nodos durante las pruebas.

También permitió observar de forma visual los contenedores que forman parte de la infraestructura y comprobar cuáles se encontraban activos.

### 2.2 Visual Studio Code
Se utilizó Visual Studio Code como editor principal para revisar la estructura del proyecto, analizar los archivos de configuración y realizar las modificaciones necesarias.

Desde Visual Studio Code se trabajó directamente con los archivos relacionados con Docker, MongoDB, Redis, GaleraDB, balanceadores y la aplicación.

Entre las principales carpetas del proyecto se encuentran:

* `application/`
* `database/`
* `haproxy/`
* `keepalived/`
* `mongo/`
* `redis/`
* `nagios/`
* `resilience-lab/`
* `web/`

También se revisaron archivos importantes como:

* `docker-compose.yml`
* `ToDo.md`

Visual Studio Code permitió tener una visión general de cómo estaba organizado el proyecto y facilitó la modificación de los diferentes archivos de configuración.

### 2.3 Terminal y PowerShell
La terminal se utilizó para ejecutar los diferentes comandos necesarios durante el desarrollo y las pruebas.

Desde la terminal se realizaron tareas como:

* Clonar el repositorio.
* Acceder a la carpeta del proyecto.
* Abrir el proyecto en Visual Studio Code.
* Levantar los contenedores.
* Revisar el estado de los servicios.
* Detener contenedores.
* Consultar información de los servicios.
* Realizar pruebas de funcionamiento.
* Simular la caída de diferentes nodos.

**Clonar el repositorio**  
El proyecto se obtuvo mediante Git utilizando:

```bash
git clone [https://github.com/tuxtter/distributedsystems.git](https://github.com/tuxtter/distributedsystems.git)