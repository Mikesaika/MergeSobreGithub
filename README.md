# MergeSobreGithub

## 4. Estructura de la Base de Datos

El sistema guarda su información en la base de datos `fishgold_db`. El proyecto incluye dos scripts SQL en la raíz.

### 4.1. Creación de la base: `database.sql`

Crea la base de datos y sus tablas si todavía no existen.

| Tabla | Información que guarda |
|---|---|
| `usuarios` | Cuentas de acceso con rol de Administrador, Capitán o Digitador |
| `configuracion_pago` | Pago base por kilo, en un solo registro de configuración |
| `trabajadores` | Cédula, nombre, cargo, contacto y estado de cada trabajador |
| `planificaciones` | Viajes de pesca: embarcación, destino, fecha de salida, meta en kilos y estado |
| `faena_asistencia` | Asistencia de cada trabajador a un viaje: Presente, Ausente o Justificado |
| `liquidacion_captura` | Peso total pescado, monto calculado y datos de cierre de un viaje |

El script también inserta un usuario administrador inicial y un pago base de 2.50 por kilo, si esos registros no existen.

### 4.2. Relaciones e integridad de los datos

- `faena_asistencia` se relaciona con `planificaciones` y `trabajadores`.
- Un trabajador no puede registrarse dos veces en el mismo viaje.
- `liquidacion_captura` se relaciona con `planificaciones`, con un máximo de una liquidación por viaje.
- Si se borra una planificación, también se borran su asistencia y su liquidación. Si se borra un trabajador, se borra su asistencia.

### 4.3. Actualización: `database_migracion.sql`

Actualiza una base `fishgold_db` existente. Se debe hacer un respaldo antes de ejecutarlo.

- Inserta el pago por kilo si falta, y cambia de 5.00 a 2.50 cuando corresponde.
- Agrega, si falta, el campo `activo` en las planificaciones, usado para el borrado lógico.
- Actualiza los estados de las planificaciones para incluir `Cancelada`.
- Agrega, si falta, el campo `estado_asistencia`.

> Nota: la sintaxis `ADD COLUMN IF NOT EXISTS` de este script funciona en MariaDB, pero MySQL 8 no la admite.