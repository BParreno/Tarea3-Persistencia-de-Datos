# Informe de Práctica: Persistencia de Datos en Docker con PostgreSQL (Tarea 3)

## 1. Objetivo de la Práctica

El objetivo de esta práctica es **demostrar la diferencia entre el almacenamiento temporal de un contenedor (no persistente)** y el **almacenamiento persistente** usando un **Volumen de Docker** para una base de datos PostgreSQL.

Se realizaron dos partes: la **Parte 1** sin volumen para confirmar la pérdida de datos, y la **Parte 2** con volumen para confirmar la persistencia.

---

## 2. Parte 1: Base de Datos NO Persistente (Pérdida de Datos)

En esta fase se creó un contenedor de PostgreSQL (`server_db1`) sin mapear ningún volumen externo, permitiendo que la base de datos se almacenara únicamente dentro del sistema de archivos del contenedor.

### 2.1. Creación e Inserción de Datos

Se ejecutó el contenedor y se insertaron datos de prueba (`Bryan Parreno` y `Maria Lopez`) usando DBeaver.

| **Acción** | **Comando de Docker/SQL** |
| :--- | :--- |
| **Crear Contenedor** | `docker run --name server_db1 -e POSTGRES_PASSWORD=midbpass -p 5432:5432 -d postgres:latest` |
| **Crear BD** | `CREATE DATABASE test;` |
| **Crear Tabla** | `CREATE TABLE customer (id INTEGER PRIMARY KEY, fullname VARCHAR(100), status BOOLEAN);` |
| **Insertar Datos** | `INSERT INTO customer (id, fullname, status) VALUES (1, 'Bryan Parreno', TRUE);` |

### 2.2. Demostración de Pérdida

Se detuvo y eliminó el contenedor, y luego se creó una nueva instancia con el mismo nombre y configuración.

| **Acción** | **Comando de Docker** |
| :--- | :--- |
| **Detener** | `docker stop server_db1` |
| **Eliminar** | `docker rm server_db1` |
| **Recrear** | `docker run --name server_db1 -e POSTGRES_PASSWORD=midbpass -p 5432:5432 -d postgres:latest` |

### 2.3. Conclusión de la Parte 1

Al reconectar DBeaver a la nueva instancia, se confirmó que **la base de datos `test` y todos los registros se habían perdido**. Esto demuestra que sin un volumen persistente, los datos de la base de datos son **volátiles** y se eliminan al destruir el contenedor.

---

## 3. Parte 2: Base de Datos Persistente (Conservación de Datos)

En esta fase se creó un **Volumen de Docker** llamado `pgdata` y se montó en la ubicación interna donde PostgreSQL almacena sus datos (`/var/lib/postgresql/data`).

### 3.1. Creación del Volumen y Contenedor Persistente

Se creó el volumen y luego se ejecutó el contenedor `server_db2` con el parámetro `-v` para mapear el volumen al contenedor. Se utilizó la imagen `postgres:16` para evitar conflictos de inicialización.

| **Acción** | **Comando de Docker** |
| :--- | :--- |
| **Crear Volumen** | `docker volume create pgdata` |
| **Crear Contenedor** | `docker run --name server_db2 -e POSTGRES_PASSWORD=midbpass -p 5432:5432 -d -v pgdata:/var/lib/postgresql/data postgres:16` |
| **Insertar Datos** | `INSERT INTO customer (id, fullname, status) VALUES (3, 'Carlos Perez', FALSE);` |

### 3.2. Demostración de Persistencia

Se detuvo y eliminó el contenedor `server_db2` (el cual estaba utilizando el volumen), y luego se creó una nueva instancia con la misma configuración.

| **Acción** | **Comando de Docker** |
| :--- | :--- |
| **Detener** | `docker stop server_db2` |
| **Eliminar** | `docker rm server_db2` |
| **Recrear (Usando el mismo volumen)** | `docker run --name server_db2 -e POSTGRES_PASSWORD=midbpass -p 5432:5432 -d -v pgdata:/var/lib/postgresql/data postgres:16` |

### 3.3. Conclusión de la Parte 2

Al reconectar DBeaver, se verificó que **la base de datos `test` y el registro 'Carlos Perez' seguían intactos**. Esto demuestra que los **Volúmenes de Docker** son la herramienta adecuada para garantizar la **persistencia** de datos, ya que el ciclo de vida del dato se desacopla del ciclo de vida del contenedor.

---

## 4. Conclusión General

La práctica confirma que los contenedores son efímeros por diseño. Para cualquier aplicación que requiera conservar el estado o los datos (como una base de datos), es **obligatorio** el uso de mecanismos de persistencia como los **Volúmenes de Docker** (`docker volume`). El volumen permite que los datos sobrevivan a la eliminación, reinicio o actualización del contenedor, asegurando la integridad y disponibilidad de la información.