# Runbook: Problemas de conexión a la VPN corporativa

## Síntomas
El usuario no puede conectarse a la VPN corporativa o pierde conexión a los sistemas internos.

## Pasos de resolución
1. **Verificar la versión del cliente WireGuard:**
   - Abrir la aplicación **WireGuard** desde la barra superior (macOS) o el menú de inicio (Windows).
   - Hacer clic en el menú **WireGuard -> Acerca de WireGuard** (en Windows, botón **Acerca de** abajo a la izquierda).
   - Comprobar que la versión sea `1.0.16` o superior. Si es anterior, descargar la actualización desde el portal interno `software.empresa.internal`.
2. **Descartar bloqueo por red pública (cafeterías, hoteles, aeropuertos):**
   - Estas redes suelen bloquear el puerto UDP `51820` que usa la VPN.
   - Para probarlo, desconectarse del Wi-Fi actual y compartir datos móviles (hotspot) desde el celular por 1 minuto. Si la VPN conecta con datos móviles, el problema es el Wi-Fi público.
3. **Reiniciar el túnel VPN:**
   - Dentro de la ventana de WireGuard, hacer clic en **Desactivar** y esperar 5 segundos.
   - Hacer clic nuevamente en **Activar** y verificar que el estado cambie a **Activo** (punto verde).
4. **Limpiar la caché DNS del equipo:**
   - Abrir la terminal y ejecutar según el sistema operativo:
     - **macOS:** `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`
     - **Windows (CMD como administrador):** `ipconfig /flushdns`
     - **Linux:** `sudo resolvectl flush-caches`
5. **Escalamiento:**
   - Si tras realizar estos 4 pasos el estado sigue sin conectar, derivar el ticket al equipo de **Infraestructura y Redes** adjuntando captura de la pestaña **Registro (Log)** de WireGuard.