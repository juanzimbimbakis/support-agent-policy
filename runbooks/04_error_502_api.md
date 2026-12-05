# Runbook: Error 502 Bad Gateway en la API de Producción

## ¿De qué trata este incidente?
El error `502 Bad Gateway` significa que el servidor de entrada (proxy o balanceador de carga) está funcionando, pero el servicio backend (`api-gateway`) que procesa las peticiones está caído, congelado o no responde a tiempo.

## Síntomas 
- Los usuarios o aplicaciones cliente reciben códigos HTTP `502 Bad Gateway` o `504 Gateway Timeout` al consultar `https://api.empresa.com`.
- El monitoreo automático dispara una alerta de caída en el endpoint `/health`.

## Pasos de resolución 
1. **Confirmar desde afuera si la API está caída:**
   - Abrir una terminal local y ejecutar:
     `curl -I https://api.empresa.com/health`
   - Si la primera línea de respuesta dice `HTTP/2 502` (en lugar de `HTTP/2 200`), el incidente está activo y hay que continuar con los siguientes pasos.
2. **Conectarse por SSH al servidor de aplicaciones:**
   - Desde la terminal, iniciar sesión en el servidor de producción ejecutando:
     `ssh deploy@prod-app-01.empresa.internal`
   - (Se utilizará automáticamente tu clave SSH corporativa autorizada; nunca se pide contraseña por texto).
3. **Verificar si el contenedor de la API está encendido:**
   - Ejecutar `docker ps -a` para listar todos los contenedores y mirar la columna **STATUS** de `api-gateway`:
     - Si dice `Up ...`, el contenedor está encendido pero puede estar trabado.
     - Si dice `Exited (137)` o `Restarting`, el contenedor se cayó (el código `137` indica que se quedó sin memoria RAM).
4. **Revisar el consumo de memoria RAM y CPU en tiempo real:**
   - Ejecutar `docker stats --no-stream api-gateway` y mirar la columna **MEM %**.
   - Si supera el `90%`, el servicio está saturado y necesita reinicio.
5. **Inspeccionar los últimos mensajes de error en los logs:**
   - Ejecutar `docker logs --tail 100 api-gateway` para ver las últimas 100 líneas de registro.
   - Buscar palabras clave como `OutOfMemory`, `ECONNREFUSED` (error al conectar con la base de datos) o `Timeout`. Copiar esas líneas para documentar el incidente.
6. **Reiniciar el servicio de la API:**
   - Ir a la carpeta del proyecto en el servidor y reiniciar únicamente el contenedor afectado:
     `cd /opt/empresa-api && docker compose restart api-gateway`
   - Esperar 15 segundos a que termine de iniciar.
7. **Validar que el servicio volvió a responder correctamente:**
   - Ejecutar nuevamente `curl -I https://api.empresa.com/health` y confirmar que devuelva `HTTP/2 200`.
   - También comprobar en `docker ps` que el estado de `api-gateway` sea `Up`.
8. **Escalamiento (si el problema no se resuelve):**
   - Si tras reiniciar el endpoint sigue devolviendo `502`, o si el contenedor vuelve a caerse en menos de 2 minutos, no seguir reiniciando: escalar inmediatamente el ticket al equipo de **Guardia SRE** adjuntando la salida de `docker logs --tail 100 api-gateway`.