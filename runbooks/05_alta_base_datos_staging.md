# Runbook: Creación de usuario de solo lectura en Base de Datos Staging

## ¿De qué trata este procedimiento?
En nuestra infraestructura existen dos entornos separados: **Producción** (datos reales de clientes) y **Staging** (entorno de pruebas para reproducir errores sin riesgo). Cuando un desarrollador necesita investigar un bug mirando registros en PostgreSQL, se le crea un usuario personal de **solo lectura (`Read-Only`)** únicamente en **Staging**, para que pueda hacer consultas (`SELECT`) sin modificar ni borrar datos.

## Síntomas
- Un desarrollador pide acceso para consultar tablas o datos en la base de datos de pruebas (**Staging**) para depurar un bug o validar una migración.
- El usuario no tiene credenciales personales para conectarse a PostgreSQL en Staging.

## Pasos de resolución
1. **Verificar que el pedido sea exclusivamente para Staging:**
   - Leer el ticket y confirmar que el entorno solicitado sea **Staging**.
   - Si el usuario pide acceso directo a la base de datos de **Producción** o pide permisos de escritura (`INSERT`, `UPDATE`, `DELETE`), rechazar el pedido y escalar el ticket al equipo de **Seguridad Informática / DBA**.
2. **Confirmar la aprobación del Tech Lead y el correo corporativo:**
   - Verificar que el Tech Lead del equipo haya aprobado el pedido en los comentarios del ticket.
   - Anotar el correo corporativo exacto del solicitante (ejemplo: `nombre.apellido@empresa.com`), ya que se usará como identificador de usuario.
3. **Conectarse al servidor puente (Bastion Host) de Staging:**
   - La base de datos no está expuesta directamente a internet; solo se administra desde un servidor intermedio seguro (*bastion host*).
   - El agente de soporte debe abrir una terminal y conectarse por SSH ejecutando:
     `ssh soporte@bastion-staging.empresa.internal`
4. **Ejecutar el script de creación automática del usuario:**
   - Una vez dentro del servidor, ejecutar el script interno pasando el correo corporativo del desarrollador:
     `sudo /opt/scripts/create_ro_user.sh <correo_corporativo_del_usuario>`
   - Este script crea automáticamente un rol en PostgreSQL con permisos únicamente de lectura (`SELECT`) y con vencimiento automático a los 30 días.
5. **Indicar al desarrollador cómo activar su contraseña:**
   - Al terminar el script, el sistema envía automáticamente un correo electrónico al desarrollador con un **enlace de un solo uso válido por 15 minutos**.
   - Avisar en el ticket que el desarrollador debe abrir ese enlace, definir su propia contraseña personal y guardarla en su gestor de contraseñas corporativo (1Password).
6. **Compartir los datos técnicos de conexión (sin credenciales):**
   - Dejar en el ticket los datos públicos internos para que el desarrollador configure su cliente SQL (DBeaver, pgAdmin o DataGrip):
     - **Host:** `db-staging.empresa.internal`
     - **Puerto:** `5432`
     - **Base de datos:** `app_staging`
     - **Usuario:** su correo corporativo
     - **SSL Mode:** `require`
7. **Política estricta de credenciales:**
   - Nunca generar contraseñas manualmente, nunca pedirle su clave al usuario y nunca escribir contraseñas ni URLs de conexión con claves en texto plano dentro del ticket o por chat.