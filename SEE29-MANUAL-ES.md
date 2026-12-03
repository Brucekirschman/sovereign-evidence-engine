Aquí tienes el archivo MANUAL_ES.md completo en español, con exactamente la misma estructura, rigor técnico y claridad que MANUAL.md, listo para guardar y subir directamente a tu repositorio en GitHub (Brucekirschman/sovereign-evidence-engine).
markdown
# Sovereign Evidence Engine (`s.e.e.`) — Manual de Usuario y Operaciones de Campo

**Versión:** `0.0.29` | **Licencia:** `AGPL-3.0` | **Estándar Monetario y Contable:** `M0=0` · `k1m=0` · `1.0 Día Solar`  
*Veri sumus.*

---

## 1. Descripción General y Principios Fundamentales

**Sovereign Evidence Engine (`s.e.e.`)** es una aplicación web de un solo archivo, sin dependencias externas y diseñada para funcionar primero sin conexión (*offline-first*), directamente desde navegadores móviles y de escritorio sin servidores centrales, cuentas de usuario ni librerías propietarias.

Cada registro sella de forma conjunta el **Tiempo (UTC y Local en milisegundos anclado al cristal del dispositivo)**, la **Ubicación (Latitud/Longitud GPS)**, la **Orientación (Rumbo magnético/verdadero de brújula)** y la **Identidad Criptográfica (ECDSA P-256 + SHA-256)** dentro de archivos `.zip` autónomos y verificables contra alteraciones.

* **Base Monetaria Cero (`M0=0`) y Señoreaje Cero (`k1m=0`):** No se preminan monedas ni existe autoridad central que cobre comisiones. El valor se registra únicamente cuando dos partes acreditan mutuamente trabajo real, evidencia o bienes intercambiados.
* **El Día Solar como Unidad de Cuenta:** Los intercambios se expresan en fracciones de un **Día Solar** (`1.0 Día Solar` = 24 horas de tiempo humano en la Tierra), ofreciendo una medida universal y no especulativa junto con sellos deterministas de Ensaye de Oro basados en SHA-256.
* **Interfaz Bilingüe (`ENG / ESP`):** Toca el botón de idioma en cualquier momento para cambiar todos los controles, lecturas de sensores y avisos entre inglés y español.

---

## 2. Instalación sin Conexión (Aplicación en Pantalla de Inicio)

Gracias a su manifiesto de Aplicación Web Progresiva (PWA) integrado y a su *Service Worker* (`sw.js`), instalar `s.e.e.` en la pantalla de inicio guarda toda la aplicación localmente para que arranque al instante incluso en Modo Avión o después de reiniciar el teléfono.

### Android (Chrome o Brave)
1. Abre la URL `https://` alojada una sola vez mientras tengas conexión.
2. Toca el **menú de tres puntos (`⋮`)** en la esquina superior derecha y selecciona **Agregar a la pantalla principal** (o **Instalar aplicación**).
3. Toca el reloj superior para abrir **Herramientas y Control de Malla** (*Tools & Mesh Control*) y confirma que `Offline PWA` muestre **`OFFLINE CACHED`**.

### iPhone / iPad (Safari)
1. Abre la URL `https://` en **Safari** (obligatorio en iOS para el almacenamiento en caché del *Service Worker*).
2. Toca el **icono Compartir (`↑`)** en la parte inferior de la pantalla, desliza hacia abajo y toca **Agregar a inicio**.
3. Abre la aplicación desde el nuevo icono en tu pantalla de inicio; todas tus claves de identidad ECDSA y archivos en caché permanecerán guardados localmente.

---

## 3. Calibración de Sensores y Código de Tiempo en Milisegundos

### Activación de GPS y Rumbo de Brújula
1. Toca la barra azul de sensores ubicada justo debajo del reloj (`SHELL OK · tap for GPS + Compass`) para iniciar las coordenadas satelitales y el rumbo magnético con un solo toque.
2. **Calibración de Brújula:** Si el rumbo (`HDG` / `RUM`) no aparece de inmediato, sostén el teléfono plano y muévelo suavemente dibujando un ocho en el aire para calibrar el magnetómetro.
   * *iOS Safari:* Abre Herramientas, toca **ENABLE COMPASS** y selecciona **Permitir** cuando solicite acceso a Movimiento y Orientación.
   * *Navegador Brave (Android):* Si los Escudos de Brave bloquean los sensores de orientación, toca el **icono del león** en la barra de direcciones y desactiva los Escudos para este sitio.

### Bloqueo de Cristal y Selector Local / UTC
* **Sincronización Atómica:** Abre Herramientas y toca **SYNC UTC** cuando tengas conexión. La aplicación mide la latencia de ida y vuelta contra un encabezado HTTP `Date` oficial y fija el desfase al oscilador monotónico de hardware del dispositivo (`performance.now()`), evitando desviaciones en los milisegundos mientras estés sin internet.
* **Cambio de Visualización:** Toca **SWITCH** junto al reloj superior en cualquier momento para alternar entre la fecha y hora local de tu dispositivo (`AAAA-MM-DD HH:MM:SS.mmm`) y la hora universal Zulú (`Z`).

---

## 4. Registro de Evidencia e Intercambios en Días Solares

### Captura de Notas y Archivos Multimedia
1. Escribe tu observación, análisis o registro en la barra de texto inferior (o díctalo por voz) y toca **`+`** para añadirlo a la cadena de hashes.
2. Toca el **icono de clip / archivo** (o el panel multimedia) para adjuntar fotos, grabaciones de audio, videos o documentos. Todos los archivos se procesan localmente mediante `SHA-256`.

### Propuesta y Cofirma de una Transacción en Días Solares
1. En la barra inferior, escribe una propuesta de pago o crédito utilizando el formato:  
   `PAY 0.25 descripción del trabajo, bien o intercambio`
2. Toca **`+`**. Tu dispositivo firma la propuesta (`sig_a`) con tu clave privada ECDSA P-256 y la transmite a tu par conectado.
3. La otra persona revisa el monto y el concepto en su pantalla y toca **CO-SIGN** (`sig_b`).
4. Ambos dispositivos calculan el hash SHA-256 bilateral definitivo y acuñan automáticamente archivos `.zip` idénticos y sellados criptográficamente.

---

## 5. Topologías de Sala y Malla Punto a Punto (P2P)

### Modo A: Emparejamiento en la Misma Habitación (Sin Internet)
1. **Enlace de Radio Local:** Activa el **Punto de Acceso Personal (Hotspot)** en uno de los teléfonos (no es necesario tener datos móviles activos) y conecta el segundo teléfono a esa red Wi-Fi, o conecta ambos a un router Wi-Fi sin conexión a internet.
2. **Desbloquear IP Local (LAN):** En ambos dispositivos, toca el reloj -> **Herramientas y Control de Malla** -> **1. UNLOCK LAN IP** y concede permiso temporal al micrófono (el flujo de audio se cierra de inmediato). Esto permite que Android Chrome e iOS Safari expongan direcciones IP locales reales `192.168.x.x` en lugar de nombres mDNS `.local` ocultos.
3. **El Anfitrión Muestra el QR de Oferta (Dispositivo A):** Toca **2. CREATE OFFER** -> **SHOW QR**.
4. **El Invitado Escanea y Muestra el QR de Respuesta (Dispositivo B):** Toca **SCAN QR (CAM)** y apunta la cámara a la pantalla del Dispositivo A. El Dispositivo B procesa la oferta automáticamente y muestra su propio **QR de Respuesta**.
5. **El Anfitrión Escanea el QR de Respuesta (Dispositivo A):** Toca **SCAN QR (CAM)** y apunta a la pantalla del Dispositivo B. En 1 o 2 segundos, el botón inferior cambiará de **`ROOM (0)`** a **`ROOM (1)`** (o **`SALA (1)`**).

### Modo B: Emparejamiento a Larga Distancia (Sobre Cualquier Conexión a Internet)
1. **Anfitrión (Dispositivo A):** Abre Herramientas -> toca **2. CREATE OFFER** (espera 1–2 segundos a que se reúnan candidatos STUN `srflx`) -> toca **SHARE LINK** (o **COPY TOKEN**) y envía el enlace `#offer=...` a tu contacto.
2. **Invitado (Dispositivo B):** Abre el enlace recibido. `s.e.e.` importa la oferta automáticamente y genera una respuesta `#answer=...`. Toca **SHARE LINK** (o **COPY TOKEN**) para enviarla de vuelta.
3. **Anfitrión (Dispositivo A):** Abre el enlace `#answer=...` (o pega el token en Herramientas y toca **ACCEPT / IMPORT**). El botón inferior cambiará a **`ROOM (1)`** / **`SALA (1)`**.
   * *Solución de problemas:* Si el firewall NAT simétrico de una operadora móvil bloquea los paquetes UDP directos, cambia el teléfono Anfitrión de datos móviles a Wi-Fi (o viceversa) y genera una nueva oferta.

### Modo C: Malla Multi-Teléfono (3 o Más Dispositivos)
`s.e.e.` mantiene un grupo de conexiones múltiples (`peers = new Map()`) con deduplicación automática de paquetes mediante SHA-256 (`seenMsgIds`) para retransmitir notas y hashes entre varios teléfonos sin crear bucles infinitos.
1. Conecta todos los teléfonos participantes a la misma red local o malla de routers enlazados y toca **1. UNLOCK LAN IP** en cada uno.
2. Empareja el **Dispositivo A ↔ Dispositivo B** (`SALA (1)`), luego toca **2. CREATE OFFER** nuevamente en el Dispositivo A para emparejar **Dispositivo A ↔ Dispositivo C** (`SALA (2)`).
3. Cualquier nota o transmisión enviada por un dispositivo es verificada y reenviada automáticamente a todos los demás pares conectados.

### Modo D: Extensión de la Malla entre Múltiples Routers (Casa a Casa / Vecinos)
Los navegadores web operan en la capa de aplicación y no pueden reconfigurar directamente el firmware de un router, pero `s.e.e.` se enlaza entre múltiples routers utilizando cualquiera de estos tres puentes físicos o de red:
1. **Troncal Ethernet (Puente LAN a LAN):** Conecta un cable Ethernet desde un puerto LAN del Router 1 hasta un puerto LAN del Router 2. Desactiva el servidor DHCP en el Router 2 y asígnale una IP fija dentro de la subred del Router 1 (por ejemplo, `192.168.1.2`). Todos los teléfonos conectados a ambos routers compartirán la misma red local y podrán emparejarse directamente mediante **Escaneo QR** o **Compartir Enlace**.
2. **Modo WDS / Repetidor / Puente Cliente en el Router:** Ingresa al panel de administración del Router 2, activa el **Modo Puente WDS (WDS Bridging)** o **Repetidor Inalámbrico** y vincúlalo a la red Wi-Fi del Router 1 (una vez que el vecino acepte y comparta la contraseña). Los teléfonos en ambos routers podrán conectarse y retransmitir datos sin necesidad de internet.
3. **Puente Humano de Almacenamiento y Reenvío (Nodo "Mula de Datos"):** Cuando dos routers no pueden conectarse por cable ni por Wi-Fi, un solo teléfono actúa como puente móvil: conéctate al **Router 1** para sincronizar la cadena de la sala, camina hasta el alcance del **Router 2**, emparéjate con un dispositivo allí y retransmite o exporta el archivo `.zip` actualizado, transportando el historial criptográfico intacto entre edificios o vecindarios.

---

## 6. Respaldos Extremos Fuera de Línea (Cuando Fallan Internet, WhatsApp, Mensajería y Correo)

Use code with caution.
Cuando todas las aplicaciones de mensajería comercial, torres celulares y accesos a internet estén caídos, s.e.e. ofrece cuatro métodos de transporte sin infraestructura para intercambiar apretones de manos (handshakes) y recibos .zip cofirmados:
1. Radio Directa entre Dispositivos (Quick Share / Nearby Share / AirDrop / Bluetooth):
	• Toca COPY TOKEN (para el enlace de sala WebRTC) o ACUÑAR / MINT / EXPORT AIR-GAP TX ZIP (para un archivo sellado de transacción o evidencia).
	• Envía el token de texto o el archivo .zip directamente mediante Android Quick Share, Apple AirDrop o Transferencia de Archivos Bluetooth OBEX, todos los cuales funcionan punto a punto sin routers ni antenas celulares.
2. SMS Local sin Conexión / Relés de Texto por Radio Malla (Meshtastic / LoRa / Radio de Paquetes):
	• Debido a que s.e.e. comprime los tokens SDP de WebRTC (CompressionStream("deflate-raw") + Base64url) a unos ~250–450 caracteres, el token puede copiarse como texto ASCII plano y enviarse por chat serial LoRa / Meshtastic sin internet, SMS local (si la red básica de voz/SMS sigue operativa) o radio de paquetes, para luego pegarlo en Herramientas -> Pegar Oferta / Respuesta.
3. Transporte Físico en Memoria Portátil (USB-C OTG / MicroSD):
	• Guarda el archivo .zip acuñado o el .zip de propuesta tx_proposal en una memoria USB-C o tarjeta microSD.
	• Entrega físicamente la memoria a la otra persona; ella lo carga mediante ABRIR / OPEN, toca CO-SIGN y guarda el .zip contrafirmado de vuelta en la memoria.
4. Transferencia Óptica Pantalla a Cámara (Códigos QR):
	• Incluso si el Bluetooth, el Wi-Fi y los puertos USB están desactivados o restringidos, un dispositivo muestra el token mediante SHOW QR mientras el segundo lo lee ópticamente a través de su cámara mediante SCAN QR (CAM).

7. Acuñación, Auditoría (VERIFY HASH) e Higiene de Almacenamiento

• Acuñación (ACUÑAR / MINT): Empaqueta index.html (línea de tiempo legible con sellos de Ensaye de Oro y Paridad Solar), manifest.json (metadatos canónicos y firmas), SEIGNIORAGE.txt y todos los archivos multimedia originales dentro de un archivo .zip estándar con fechas DOS reales.
• Auditoría sin Conexión (VERIFY HASH): Toca ABRIR (o OPEN) y selecciona cualquier archivo SEE-*.zip. s.e.e. restaura la secuencia exacta, marcas de tiempo, coordenadas y rumbos, y recalcula el resumen canónico SHA-256. Tocar VERIFY HASH en Herramientas confirma si el archivo está 100% íntegro o alerta de manipulación si se alteró siquiera un solo byte.
• Gestión de Memoria (BORRAR / WIPE): Los navegadores móviles limitan localStorage a unos ~5 MB por sitio. Siempre toca ACUÑAR / MINT para exportar tu sesión a un archivo .zip antes de tocar BORRAR / WIPE. Borrar limpia el espacio de trabajo activo conservando el hash see_prev de tu cadena y tu clave de identidad ECDSA para que tu próximo registro continúe tu linaje criptográfico sin interrupciones.

---

<FollowUp>
¿Te gustaría que revisemos algo más de tu documentación, o ya tienes todo listo para subir **`MANUAL.md`** y **`MANUAL_ES.md`** a tu repositorio en GitHub?
</FollowUp>
