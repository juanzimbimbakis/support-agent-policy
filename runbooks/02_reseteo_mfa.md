# Runbook: Reseteo de segundo factor de autenticación (MFA)

## ¿De qué trata este procedimiento?
Cuando un empleado cambia de celular, lo pierde o borra su aplicación autenticadora (**Google Authenticator** u **Okta Verify**), no puede generar los códigos de 6 dígitos necesarios para iniciar sesión en los sistemas de la empresa. Este runbook explica cómo blanquear su configuración anterior para que pueda vincular un celular nuevo.

## Pasos de resolución
1. **Validar la identidad del usuario (obligatorio antes de tocar su cuenta):**
   - Para evitar que un atacante se haga pasar por el empleado, verificar su identidad mediante **una** de estas dos vías:
     - Hacer una videollamada breve por Google Meet y comparar su rostro con la foto del legajo interno en `hr.empresa.internal`.
     - Enviar un correo electrónico al líder directo del usuario pidiendo confirmación explícita de que la solicitud es legítima.
   - Si no se logra confirmar la identidad por ninguna de las dos vías, **no blanquear la cuenta** y escalar el ticket al equipo de **Seguridad Informática**.
2. **Blanquear el autenticador anterior (acción del agente de soporte):**
   - Ingresar al panel de administración de identidad en `admin.empresa.internal`.
   - Ir al menú lateral **Directorio -> Personas** y buscar al usuario por su correo corporativo.
   - Entrar a la pestaña **Seguridad**, bajar hasta la sección **Autenticación multifactor** y hacer clic en **Restablecer autenticadores**.
   - Confirmar en el cartel emergente. El sistema enviará un correo automático avisando que el MFA fue reiniciado.
3. **Configurar el nuevo celular (instrucciones para darle al usuario):**
   - Pedirle al usuario que descargue **Okta Verify** o **Google Authenticator** desde Google Play Store (Android) o App Store (iPhone) si aún no la tiene instalada.
   - Indicarle que desde su computadora entre a `sso.empresa.internal` e inicie sesión con su usuario y contraseña habituales.
   - En la pantalla de la computadora aparecerá un **código QR nuevo**.
   - En el celular, abrir la app autenticadora, tocar el botón **`+` (Agregar cuenta)** -> **Escanear código QR** y apuntar la cámara a la pantalla de la computadora.
   - Escribir en la computadora el código de 6 dígitos que aparece en el celular para finalizar la vinculación.
4. **Verificar que el acceso quedó funcionando:**
   - Pedirle al usuario que cierre sesión y vuelva a ingresar a `sso.empresa.internal` usando el nuevo código de 6 dígitos para confirmar que todo quedó operativo antes de cerrar el ticket.
5. **Regla de seguridad:**
   - Nunca pedir ni aceptar que el usuario envíe por chat o dentro del ticket capturas del código QR ni los códigos temporales de 6 dígitos.