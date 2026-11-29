# FishGold - Sistema de Gestión Pesquera

Proyecto grupal desarrollado en Java (Swing + MySQL + Maven) para el control de trabajadores, planificación de faenas, asistencia y liquidación de capturas pesqueras.

## Requisitos del entorno

- **Java:** JDK 25 (`maven.compiler.release=25`)
- **Apache Maven:** 3.9.x
- **Base de datos:** MySQL 8.x (script inicial en `database.sql` y migración en `database_migracion.sql`)

## Configuración de base de datos

1. Crear la base de datos e importar `database.sql`.
2. Verificar los parámetros de conexión en `src/main/java/com/mycompany/fishgold/util/DatabaseConnection.java` (`fishgold_db`, usuario y contraseña locales).

## Comandos Maven (Compilación, Pruebas y Empaquetado)

```powershell
# Compilar el proyecto
mvn clean compile

# Ejecutar pruebas unitarias (JUnit 5)
mvn test

# Generar JAR ejecutable con dependencias (fat-JAR)
mvn clean package
```

El artefacto ejecutable se genera en `target/fishgold-1.0-SNAPSHOT.jar` y puede ejecutarse con:

```powershell
java -jar target/fishgold-1.0-SNAPSHOT.jar
```

## Integración y Despliegue Continuo (Jenkins)

El repositorio incluye un `Jenkinsfile` en la raíz con las siguientes etapas:

1. **Build:** Compilación del código fuente con Maven (`mvn clean compile`).
2. **Test:** Ejecución de pruebas unitarias con JUnit 5 (`mvn test`) y recolección de reportes Surefire.
3. **Deploy:** Empaquetado del JAR ejecutable (`mvn package -DskipTests`) y despliegue en el entorno de prueba local (`deploy_env/fishgold.jar`).
4. **Post-acciones:** Archivado de artefactos y plantilla lista para notificaciones por correo/Slack.


## Descripción del Proyecto (`fishgold`)

**Fishgold** es una aplicación de escritorio en **Java** (interfaz gráfica **Swing** y gestión de dependencias con **Maven**) bajo el patrón arquitectónico **MVC + DAO** con persistencia en **MySQL** (`fishgold_db`). Su propósito es centralizar la operación de faenas pesqueras: desde la planificación de viajes y el control de asistencia de la tripulación hasta la liquidación económica de las capturas.

### Tecnologías y Requisitos

- **Lenguaje:** Java (configurado con `maven.compiler.release` `25` en `pom.xml`)
- **Construcción:** Apache Maven
- **Interfaz Gráfica:** Java Swing (`javax.swing`)
- **Base de Datos:** MySQL (`mysql-connector-j` `8.3.0`)

### Módulos Principales

- **Autenticación y Control de Acceso:** Inicio de sesión con roles de usuario (`Administrador`, `Capitan`, `Digitador`) sobre la tabla `usuarios`.
- **Dashboard:** Vista general con indicadores y métricas operativas del sistema (`DashboardController`, `DashboardPanel`).
- **Gestión de Trabajadores:** Registro y administración de personal y tripulación (`trabajadores`, `TrabajadorController`).
- **Planificación de Faenas:** Programación de viajes por embarcación, destino/ruta, fecha de salida y meta de peso en kg (`planificaciones`, `PlanificacionController`).
- **Asistencia en Faena:** Control de asistencia de trabajadores por viaje (`Presente`, `Ausente`, `Justificado` en `faena_asistencia`).
- **Liquidación de Capturas:** Registro del peso total capturado y cálculo del monto final al cierre de cada viaje (`liquidacion_captura`, `LiquidacionCalculo`).
- **Configuración de Pago:** Parámetro central del precio base por kilogramo (`configuracion_pago`, `ConfiguracionController`).

### Estructura Básica y Base de Datos

- `src/main/java/com/mycompany/fishgold/`: Punto de entrada (`Fishgold.java`), paquetes `controllers`, `models`, `views` y `util`.
- `database.sql`: Script de creación de la base de datos `fishgold_db`, tablas e inserción de datos iniciales.
- `database_migracion.sql`: Script de migración incremental sobre una instancia existente de `fishgold_db`.

### Compilación rápida

```bash
mvn clean compile
```


## 3. Requisitos del Entorno de Desarrollo
Para compilar y ejecutar Fishgold se requiere:
- **Java Development Kit (JDK):** Versión 25 (el `pom.xml` define `maven.compiler.release=25`; con versiones anteriores el proyecto no compila).
- **Apache Maven:** 3.9.x o superior.
- **Motor de Base de Datos:** MySQL Server 8.0 o MariaDB 10.5+.
- **Driver de Conexión:** `mysql-connector-j` versión 8.3.0 (gestionado vía `pom.xml`).
- **Pruebas unitarias:** JUnit 5 (`junit-jupiter` 5.11.4, gestionado vía `pom.xml`).
