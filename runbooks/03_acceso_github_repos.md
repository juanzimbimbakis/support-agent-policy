# Runbook: Solicitud de acceso a repositorios en GitHub

## Síntomas
Un integrante del equipo necesita permisos para ver, clonar (`git clone`) o subir cambios (`git push`) a un repositorio privado de la organización en GitHub, o recibe errores como `Repository not found` o `Permission denied (403)` al intentar acceder.

## Pasos de resolución
1. **Solicitar los datos necesarios al usuario (si faltan en el ticket):**
   - Confirmar que el ticket incluya el **nombre de usuario exacto de GitHub** del solicitante, el **nombre del repositorio** (o proyecto) y el **rol** que cumple en el equipo.
2. **Verificar que el usuario tenga 2FA activado en GitHub:**
   - Pedirle al usuario que verifique en su cuenta de GitHub (clic en su foto de perfil arriba a la derecha -> **Settings** -> **Password and authentication**) que **Two-factor authentication** aparezca como **Enabled**.
   - Si no lo tiene activo, indicarle que lo habilite primero, ya que la organización bloquea automáticamente el ingreso de cuentas sin 2FA.
3. **Confirmar la aprobación del Tech Lead:**
   - Revisar en los comentarios del ticket que exista aprobación escrita del **Tech Lead** del proyecto autorizando el acceso.
   - Si falta la aprobación, dejar el ticket en espera y etiquetar al Tech Lead correspondiente para que la confirme.
4. **Invitar al usuario a la organización (si aún no es miembro):**
   - Un administrador de GitHub debe ingresar a `github.com/orgs/empresa-org/people`, hacer clic en **Invite member**, escribir el usuario de GitHub del solicitante y enviar la invitación.
   - Avisar al usuario que debe aceptar la invitación que le llegará a su correo electrónico asociado a GitHub.
5. **Asignar al equipo correspondiente según su rol:**
   - Entrar a `github.com/orgs/empresa-org/teams`, seleccionar el equipo según el rol del solicitante y hacer clic en **Add a member**:
     - **Desarrollador Backend:** equipo `backend-devs` (permiso `Write`).
     - **Desarrollador Frontend:** equipo `frontend-devs` (permiso `Write`).
     - **QA o Auditor:** equipo `qa-readers` (permiso `Read`).
6. **Confirmar acceso con el usuario:**
   - Pedirle al usuario que refresque la página del repositorio o pruebe ejecutar `git clone` para verificar que ya tiene visibilidad y permisos antes de cerrar el ticket.
7. **Restricción de seguridad:**
   - Nunca otorgar permisos de `Admin` directo sobre un repositorio productivo sin aprobación escrita del CTO.