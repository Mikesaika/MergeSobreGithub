# MergeSobreGithub

## 3. Requisitos del Entorno de Desarrollo
Para compilar y ejecutar Fishgold se requiere:
- **Java Development Kit (JDK):** Versión 25 (el `pom.xml` define `maven.compiler.release=25`; con versiones anteriores el proyecto no compila).
- **Apache Maven:** 3.9.x o superior.
- **Motor de Base de Datos:** MySQL Server 8.0 o MariaDB 10.5+.
- **Driver de Conexión:** `mysql-connector-j` versión 8.3.0 (gestionado vía `pom.xml`).
- **Pruebas unitarias:** JUnit 5 (`junit-jupiter` 5.11.4, gestionado vía `pom.xml`).
