# Laboratorio de Redes de Datos — Protocolos de Aplicación, TCP, Direccionamiento IP y Ruteo

Trabajo obligatorio de la asignatura **Redes de Datos** (Universidad ORT Uruguay). Es un laboratorio integral en el que se recorre la pila TCP/IP de punta a punta: desde el uso e inspección de protocolos de aplicación, pasando por el análisis de tráfico y rendimiento de TCP, hasta el diseño de un plan de direccionamiento IP y la configuración de una red ruteada con protocolos estáticos y dinámicos.

El informe completo, con todas las capturas de pantalla de Wireshark, consolas y topologías, está en **`obligatorio de redes.pdf`** (70 páginas, incluye anexo con los `running-config` de los tres routers).

---

## Resumen ejecutivo

| Área | Qué se hizo |
|---|---|
| Protocolos de aplicación | Telnet, SMTP, POP3, HTTP, FTP y SSH operados **manualmente a nivel de protocolo**, sin clientes gráficos |
| DNS | Resolución iterativa vs. recursiva, jerarquía root → TLD → autoritativo, caché y balanceo de carga |
| TCP | Análisis paquete a paquete de handshake, transferencia y cierre; estados de socket; cálculo de throughput real |
| Direccionamiento | Diseño de plan de subredes VLSM sobre el bloque `10.0.0.0/8` para 3 LANs y 3 enlaces punto a punto |
| Ruteo | Ruteo estático, **RIPv2** y **OSPF** sobre 3 routers Cisco IOS, con análisis de distancia administrativa y métricas |
| Capa 2 | Comportamiento de ARP en red local vs. entre redes, y reescritura de direcciones MAC salto a salto |

**Herramientas:** Wireshark · Cisco IOS CLI (12.4) · GNS3/Dynamips · VirtualBox (servidor Linux con Telnet/SMTP/POP3/HTTP/FTP/SSH/BIND) · PuTTY · `nslookup` · `netstat` · `dism`

---

## Parte 3 — Protocolos de aplicación operados a mano

El objetivo de esta parte fue **hablar los protocolos directamente**, escribiendo los comandos del protocolo sobre una sesión TCP cruda, en lugar de usar un cliente que los oculte. Todo el tráfico se capturó en paralelo con Wireshark para contrastar lo que se escribe con lo que realmente viaja por la red.

### 3.1 — Telnet

- Habilitación del cliente Telnet en Windows (`dism /online /Enable-Feature /FeatureName:TelnetClient`) y conexión al servidor con `telnet 192.168.56.2 23`.
- Descripción del rol de **cada capa del modelo OSI/TCP-IP** en la conexión: física (transmisión de bits), enlace (tramas entre nodos adyacentes), red (enrutamiento por IP), transporte (TCP, entrega confiable y ordenada) y aplicación (interpretación de comandos Telnet).
- Análisis en Wireshark del par de puertos: el **puerto de destino es siempre el 23** (puerto bien conocido del protocolo), mientras que el **puerto de origen es efímero y variable** — se verificó con dos conexiones distintas (52062 y 52125).
- Observación del carácter interactivo del protocolo: **cada tecla genera su propio paquete Telnet**, incluido el `\b` del backspace, antes incluso de presionar Enter.
- Verificación de sesiones concurrentes con `who` en el servidor: dos conexiones del mismo usuario desde la misma IP aparecen como **pseudo-terminales (`pts`) distintas**.

> **Qué demuestra:** lectura de capturas de Wireshark, comprensión del modelo de capas aplicado a un caso concreto y del concepto de puerto efímero vs. puerto bien conocido.

### 3.2 — SMTP

- Envío de un correo completo por `telnet 192.168.56.2 25`, escribiendo el diálogo SMTP a mano: `HELO`, `MAIL FROM`, `RCPT TO`, `DATA` (terminado con `.`) y `QUIT`.
- Distinción explícita entre las **tres partes de un mensaje de correo**:
  - **Sobre (envelope):** `HELO`, `MAIL FROM`, `RCPT TO` — usado por los MTA para el ruteo, **no visible para el receptor**.
  - **Encabezado:** los `From:` / `To:` dentro de `DATA` — sí visible para el receptor.
  - **Cuerpo:** el contenido del mensaje.
- Envío a múltiples destinatarios: un `RCPT TO` por cada uno a nivel de sobre, más los destinatarios listados en el header `To:` dentro del `DATA`.

> **Qué demuestra:** entendimiento de por qué el sobre y el encabezado son independientes — la base conceptual detrás del *spoofing* de remitente y de las copias ocultas (BCC).

### 3.3 — POP3

- Sesión completa por `telnet 192.168.56.2 110`: `USER`, `PASS`, `LIST` (listado de mensajes en el buzón), `RETR n` (recuperación de un mensaje por número) y `DELE` (marcado para borrado).
- Verificación cruzada del correo enviado en la parte SMTP desde la cuenta del destinatario.

> **Qué demuestra:** manejo del modelo de recuperación de correo y de las credenciales viajando en claro sobre POP3 sin TLS.

### 3.4 — HTTP

- Petición HTTP construida a mano sobre `telnet 192.168.56.2 80`: `GET /index.html HTTP/1.0`, seguido del header `Host:` (necesario para indicar el *virtual host* al servidor) y de la línea en blanco que cierra la petición.
- Repetición del ejercicio con **`HEAD`** en lugar de `GET`, comprobando que devuelve exactamente los mismos encabezados **sin el cuerpo** del documento.
- Identificación del contenido devuelto como HTML.

> **Qué demuestra:** conocimiento de la estructura petición/respuesta de HTTP, del rol del header `Host` en el hosting virtual y de la diferencia semántica entre métodos.

### 3.5 — FTP

- Conexión con `ftp 192.168.56.2` y autenticación de usuario.
- **Análisis de seguridad:** FTP tradicional transmite datos y credenciales **en texto plano**, quedando expuesto a interceptación; se documentan las alternativas cifradas **FTPS** (FTP sobre SSL/TLS) y **SFTP** (transferencia sobre SSH).
- Descarga de un binario con `binary` + `get putty.exe`, entendiendo por qué el modo binario es obligatorio para no corromper archivos no textuales.
- Descarga masiva automatizada con la secuencia `prompt` (desactiva confirmaciones interactivas) → `binary` → `mget *`.

> **Qué demuestra:** operación práctica de FTP y criterio de seguridad para recomendar alternativas cifradas.

### 3.6 — SSH y comparación con Telnet

- Conexión al servidor con **PuTTY** por SSH.
- Captura filtrada por puerto 22 en Wireshark y **comparación directa contra la captura de Telnet (puerto 23)** de la parte 3.1:
  - **Telnet:** usuario, contraseña y comandos completamente legibles en texto plano.
  - **SSH:** todo el tráfico aparece como *Encrypted packet*; no se puede extraer ningún dato de la sesión.

> **Qué demuestra:** capacidad de sustentar una recomendación de seguridad con **evidencia de captura de tráfico**, no con teoría. Es el argumento clásico para eliminar Telnet de una red productiva.

---

## Parte 4 — DNS: jerarquía, recursión y caché

Consultas realizadas con `nslookup` contra un servidor DNS propio montado en la VM (`192.168.56.2`), capturando en paralelo el tráfico que ese servidor genera hacia Internet.

- **Resolución completa de `www.finance.gov.to`** (dominio del Ministerio de Finanzas de Tonga, elegido para forzar un recorrido largo por la jerarquía). Se reconstruyó la cadena completa a partir de los paquetes:
  1. Consulta al **root server `k.root-servers.net` (193.0.14.129)**, ubicado en Ámsterdam.
  2. Derivación al **TLD `.to`**, con los registros NS `cd5.tonic.to`, `cd6.tonic.to`, `cd7.tonic.to`.
  3. Respuesta final del servidor autoritativo: **`175.176.147.15`**.
- **Efecto de la caché:** al repetir la misma consulta, el servidor responde directamente y **sin generar ningún tráfico externo** hacia root ni TLD, con una latencia notablemente menor.
- **Consulta no recursiva** (`set norecurse`) sobre `www.u-tokyo.ac.jp`: al no tener la respuesta en caché, el servidor devuelve solo una **referral** con la lista de root servers, sin resolver el nombre.
- **Consulta recursiva** (`set recurse`) sobre el mismo dominio: el servidor actúa como *resolver* y devuelve la IP completa (`210.152.243.234`). Se ajustó `set timeout=10` tras un fallo inicial por tiempo de espera.
- **Balanceo de carga DNS:** dos consultas consecutivas a `www.yahoo.com` devolvieron el **mismo conjunto de IPs en distinto orden**, evidenciando *round-robin* DNS para distribuir carga y mejorar disponibilidad.

> **Qué demuestra:** comprensión operativa de DNS más allá de la definición — diferencia entre resolución iterativa y recursiva vista desde el lado del servidor, impacto medible de la caché y reconocimiento de patrones de infraestructura reales (round-robin) a partir de la evidencia.

---

## Parte 5 — Análisis de TCP con Wireshark

### 5.1 — Mensajes, números de secuencia y ciclo de vida de la conexión

Análisis paquete a paquete de una sesión HTTP entre el cliente (`192.168.56.1`) y el servidor (`192.168.56.2:80`):

- **Apertura (three-way handshake)** — identificación de los paquetes 3, 4 y 5 con sus SEQ/ACK exactos y las banderas **SYN** y **ACK**. Se documentó por qué el SEQ avanza en 1 aunque el largo del segmento sea 0: **el SYN consume un número de secuencia**.
- **Cierre** — se determinó que en esta captura **el servidor inicia el cierre** (paquete 20, banderas `FIN, ACK`) y el cliente confirma (paquete 21), aclarando que **el cierre puede ser iniciado por cualquiera de los dos extremos**.
- **Seguimiento de números de secuencia y ACK a lo largo de toda la transferencia**, verificando en cada paso que `SEQ_siguiente = SEQ_actual + bytes de payload TCP`. Se distinguió cuidadosamente entre los **bytes totales del frame** y los **bytes de payload TCP** (p. ej. 481 bytes en el frame → 427 bytes TCP, que son exactamente los que aparecen reflejados en el ACK del paquete siguiente).
- **Contabilidad de la transferencia:** cliente → servidor 481 + 422 + 422 bytes; servidor → cliente 719 + 1460 + 1469 + 553 bytes.
- **ACK puro:** en el paquete 16 se muestra un segmento con `Len = 0` cuyo SEQ **no se incrementa**, porque no transporta información nueva.
- **Bandera PSH:** se explica su función (entregar datos a la aplicación sin esperar a llenar el buffer) y se documenta honestamente que **no se observó activada** en esta captura, con la justificación de por qué es habitual que no aparezca en conexiones HTTP simples.
- **Fingerprinting de extremos por encabezados HTTP:**
  - `User-Agent` → informa al servidor navegador, versión y sistema operativo del cliente.
  - `Server: lighttpd/1.4.45` → identifica el software que atiende del lado del servidor.
- **Puerto cerrado:** al intentar HTTPS contra el puerto 443, el navegador muestra *connection refused*. En Wireshark se ve el `SYN` del cliente y la respuesta con bandera **RST**, que es el mecanismo con el que TCP señaliza que no hay servicio escuchando.
- **Códigos de respuesta y caché del navegador:** se identificó `HTTP/1.1 200 OK` con su `Last-Modified`, y al recargar la página **no se capturó tráfico HTTP nuevo** porque el navegador sirvió la copia en caché. Se documentó también el escenario alternativo: petición con `If-Modified-Since` y respuesta **`304 Not Modified`**.

### 5.2 — Estados de las conexiones (`netstat -na`)

Interpretación de la tabla de sockets del sistema y de los estados de la máquina de estados de TCP:

- **LISTENING** — un servicio esperando conexiones en un puerto (observados 135, 445 y puertos dinámicos).
- **ESTABLISHED** — conexión activa con intercambio de datos (varias hacia IPs públicas por el 443, correspondientes a navegación y actualizaciones en segundo plano).
- **TIME-WAIT** — conexión ya cerrada en la que el sistema espera un tiempo para asegurar que los paquetes en tránsito lleguen correctamente.
- **Validación práctica:** tras abrir la sesión Telnet, aparece una nueva línea `192.168.56.1 ↔ 192.168.56.2:23` en estado `ESTABLISHED`, confirmando la conexión desde el sistema operativo.

### 5.3 — Medición de throughput real de TCP

Se descargó un archivo por una conexión TCP y se calculó el rendimiento **directamente desde los números de secuencia de la captura**, sin herramientas de medición externas.

**Escenario 1 — enlace de 10 Mbps sin pérdida:**

```
Bytes = SEQ_final − SEQ_inicial = 3.205.712.064 − 3.160.525.673 = 45.186.391 bytes
Tiempo = 159,105269 s − 0,052629 s = 159,05 s
Throughput = (45.186.391 × 8) / (159,05 × 10⁶) ≈ 2,272 Mbps
```

**Escenario 2 — mismo enlace con 0,5 % de pérdida de paquetes (`./enlace2.sh`):**

```
Bytes = 1.808.801.790 − 1.763.615.399 = 45.186.391 bytes  (idéntico)
Tiempo = 217,797690 s − 0,051422 s = 217,75 s
Throughput = (45.186.391 × 8) / (217,75 × 10⁶) ≈ 1,660 Mbps
```

- **Interpretación del resultado:** con la **misma cantidad de bytes transferidos**, una pérdida de apenas **0,5 %** redujo el throughput un **~27 %** (de 2,272 a 1,660 Mbps) y alargó la transferencia de 159 s a 218 s. La explicación es el **control de congestión de TCP**: cada pérdida se interpreta como congestión y provoca una reducción de la ventana de congestión, bajando el ritmo de envío.
- **Validación cruzada con el gráfico Stevens:** la pendiente continua y suave confirma una transferencia estable, y los ejes del gráfico (≈45 millones de números de secuencia en el eje Y, ≈159 s en el eje X, pendiente ≈2,27) **coinciden con los cálculos hechos a mano**.
- **Cierre simétrico:** filtrando por la bandera `FIN` se observan los cuatro paquetes del cierre ordenado (FIN,ACK del servidor → FIN,ACK del cliente).

> **Qué demuestra:** capacidad de **medir y explicar rendimiento de red con evidencia**, relacionar una métrica de calidad de enlace (pérdida) con su impacto de negocio (tiempo de transferencia) y validar un cálculo por dos vías independientes. Es exactamente el tipo de análisis que se hace al diagnosticar una transferencia lenta en producción.

---

## Parte 6 — Diseño del plan de direccionamiento IP y configuración base

Diseño de un esquema de subredes **VLSM** sobre el bloque privado `10.0.0.0/8` para una topología de **3 routers (R1, R2, R3), 3 switches y 3 PCs**, asignando a cada LAN una máscara acorde a su tamaño y a cada enlace punto a punto una `/30` (2 hosts útiles, sin desperdicio de direcciones).

**Enlaces punto a punto entre routers:**

| Enlace | Subred | IP extremo A | IP extremo B |
|---|---|---|---|
| R1 – R2 | `10.0.6.128/30` | 10.0.6.129 | 10.0.6.130 |
| R1 – R3 | `10.0.6.132/30` | 10.0.6.133 | 10.0.6.134 |
| R2 – R3 | `10.0.6.136/30` | 10.0.6.137 | 10.0.6.138 |

**Redes LAN:**

| Segmento | Subred | IP del router / gateway | Broadcast |
|---|---|---|---|
| SW1 (R1) | `10.0.4.0/23` | 10.0.4.1 | 10.0.5.255 |
| SW2 (R2) | `10.0.6.0/25` | 10.0.6.1 | 10.0.6.127 |
| SW3 (R3) | `10.0.0.0/22` | 10.0.0.1 | 10.0.3.255 |

**Configuración aplicada en Cisco IOS:**

```
configure terminal
interface FastEthernet0/0
 ip address 10.0.0.1 255.255.252.0
 no shutdown
exit
exit
write
```

- Configuración de las PCs con IP, máscara y default gateway (`10.0.4.2/23`, `10.0.6.2/25`, `10.0.0.2/22`).
- Verificación del estado de las interfaces con `show interface brief`, confirmando que todas quedaron operativas.
- **Prueba de conectividad previa al ruteo:** se comprobó que **solo responden los destinos directamente conectados**, porque todavía no hay tabla de ruteo — un resultado esperado que valida que las interfaces están bien y que lo que falta es capa 3.
- Persistencia de la configuración con `write` y `copy running-config startup-config`, más respaldo de la salida de `show running-config` (incluida completa en el anexo del informe).

> **Qué demuestra:** subnetting VLSM aplicado (no solo teórico), configuración de routers Cisco desde CLI, verificación metódica y buenas prácticas de respaldo de configuración.

---

## Parte 7 — Ruteo estático

- Configuración de rutas estáticas con `ip route <red> <máscara> <próximo salto>`, empezando por **una sola ruta** y verificando su efecto de forma incremental: tras configurar el sentido R1→R3, el ping funciona en esa dirección pero **R3→R1 sigue fallando** porque la ruta de retorno aún no existe. Esta prueba aislada demuestra de forma explícita que **el ruteo es direccional y necesita configuración en ambos extremos**.
- Replicación del procedimiento hasta completar todas las rutas faltantes, logrando **conectividad total** entre los tres routers y las tres LANs (verificada con ping desde cada router hacia todas las interfaces del resto).
- Inspección de las tablas con `show ip route`, identificando las rutas marcadas con **`S`** (estáticas).
- **Propuesta de optimización:** reemplazar múltiples rutas individuales por una única ruta **sumarizada (supernetting)** cuando las redes destino pertenecen a un mismo superbloque, reduciendo el tamaño de la tabla de ruteo.

> **Qué demuestra:** metodología de troubleshooting incremental (cambiar una cosa, verificar, avanzar) y comprensión de la sumarización de rutas.

---

## Parte 8 — Ruteo dinámico

### 8.1 — RIPv2

- Configuración de RIP versión 2 en los tres routers, anunciando la red `10.0.0.0`.
- **Observación clave sobre precedencia:** con las rutas estáticas todavía activas, `show ip route` **no muestra las rutas RIP** — la tabla es idéntica a la anterior. Al eliminar las estáticas, las rutas aprendidas por RIP toman su lugar. Esto se explica por la **distancia administrativa**: la ruta estática (1) siempre gana frente a RIP (120).
- **Lectura de la tabla de ruteo:** interpretación de una entrada `R … [120/1]`:
  - `R` → ruta aprendida por RIP
  - `120` → distancia administrativa por defecto de RIP
  - `1` → métrica, es decir **cantidad de saltos**
- Verificación de conectividad completa mediante ping entre todos los pares de routers e interfaces LAN.
- **Prueba de convergencia ante falla:** se dio de baja intencionalmente la interfaz del enlace R1–R3 (`shutdown` en `FastEthernet1/0` de R3) y se observó el comportamiento del protocolo: el router deja de enviar y recibir actualizaciones por esa interfaz, RIP marca las rutas asociadas como inalcanzables, las elimina de la tabla y **selecciona automáticamente el camino alternativo vía R2**. Luego se restauró con `no shutdown`.

### 8.2 — OSPF

- Configuración de OSPF con `router ospf <id-proceso>` y `network 10.0.0.0 0.255.255.255 area 0`, documentando el significado de la **wildcard mask**: activa OSPF en todas las interfaces del bloque `10.0.0.0/8`.
- **Comprobación del reemplazo de protocolo:** la distancia administrativa de las rutas pasó de **120 (RIP) a 110 (OSPF)** en toda la tabla, confirmando que OSPF quedó activo y desplazó a RIP.
- **Análisis comparativo de métricas:** las rutas OSPF muestran valores como `[110/11]` y `[110/20]`, donde el segundo valor es el **costo, calculado en función del ancho de banda del enlace**. Se concluye que las métricas de RIP y OSPF **no son directamente comparables**: OSPF pondera la calidad del enlace mientras que RIP solo cuenta saltos.
- **Experimento sobre el cálculo de costo:** se modificó el parámetro `bandwidth` del enlace R1–R3 y se verificó que la métrica cambió en consecuencia — la red `10.0.6.136/30` pasó a ser alcanzable por **dos caminos de igual costo** (`[110/11]` vía `10.0.6.134` y vía `10.0.6.130`), habilitando balanceo de carga de costo equivalente (ECMP).
- **Coexistencia de protocolos:** con `show ip protocols` se confirmó que **RIP y OSPF corren simultáneamente**; RIP sigue recibiendo información, pero sus rutas **nunca se instalan en la tabla** mientras OSPF esté operativo, por su menor distancia administrativa.

> **Qué demuestra:** dominio del concepto que más confusión genera en ruteo — **distancia administrativa vs. métrica** — y capacidad de diseñar experimentos controlados (bajar una interfaz, cambiar el `bandwidth`) para verificar el comportamiento de un protocolo en lugar de asumirlo.

---

## Parte 9 — ARP y direccionamiento de capa 2

- Verificación de la configuración de PC2 mediante ping a su gateway, comprobando que **la tabla ARP se actualiza** con el par IP/MAC correspondiente.
- **ARP entre redes distintas:** tras un ping de PC2 a PC3 (en otra red), la tabla ARP de R2 contiene la entrada de PC2 y de sus interfaces conectadas, **pero no la MAC de PC3**. Esto es lo esperado: ARP resuelve direcciones MAC **únicamente dentro del mismo dominio de broadcast**, y R2 solo necesita la MAC del **siguiente salto** (R3), no la del destino final.
- **Reescritura de MAC salto a salto:** aunque PC2 conozca la IP de PC3, las direcciones MAC de origen y destino **cambian en cada enlace del trayecto**, mientras que **las IPs de origen y destino permanecen constantes de extremo a extremo**.

> **Qué demuestra:** el concepto que separa realmente capa 2 de capa 3 — direccionamiento local por salto vs. direccionamiento extremo a extremo — y que es la base para diagnosticar problemas de conectividad distinguiendo si fallan en el segmento local o en el ruteo.

---

## Anexo — Configuraciones completas

El informe incluye los `show running-config` completos de **R1, R2 y R3** (Cisco IOS 12.4), con:

- Direccionamiento de todas las interfaces FastEthernet
- Ajuste de `bandwidth` en el enlace R1–R3 (usado en el experimento de métrica OSPF)
- Configuración de `router ospf 1` con `network 10.0.0.0 0.255.255.255 area 0`
- Configuración de `router rip` versión 2
- Interfaces no utilizadas explícitamente en `shutdown`

---

## Competencias demostradas

**Análisis de tráfico y diagnóstico**
- Uso de Wireshark para captura, filtrado (por puerto, por bandera TCP) y análisis paquete a paquete.
- Reconstrucción de flujos completos: handshake TCP, cadena de resolución DNS, transacción HTTP, cierre de conexión.
- Cálculo de métricas de rendimiento a partir de la captura, con validación cruzada contra los gráficos de Wireshark.

**Protocolos**
- Operación manual de Telnet, SMTP, POP3, HTTP y FTP a nivel de protocolo.
- Comprensión de TCP en profundidad: números de secuencia, ACK, banderas SYN/ACK/FIN/RST/PSH, estados de socket y control de congestión.
- DNS: jerarquía, recursión, caché y balanceo de carga.

**Infraestructura y ruteo**
- Diseño de planes de direccionamiento IP con VLSM y sumarización.
- Configuración de routers Cisco desde CLI: interfaces, rutas estáticas, RIPv2 y OSPF.
- Interpretación de tablas de ruteo, distancias administrativas y métricas.

**Seguridad**
- Demostración empírica de la exposición de credenciales en Telnet, FTP y POP3 sin cifrado.
- Contraste con SSH y recomendación de alternativas seguras (SSH, FTPS, SFTP) sustentada en evidencia de captura.

**Método de trabajo**
- Verificación incremental: aplicar un cambio, comprobar su efecto, documentar el resultado esperado y el obtenido.
- Diseño de experimentos controlados (introducir pérdida de paquetes, dar de baja una interfaz, alterar el `bandwidth`) para validar el comportamiento de un protocolo.
- Documentación reproducible: cada conclusión está respaldada por el comando ejecutado y la captura correspondiente.
- Honestidad técnica: se documentan también los resultados negativos o inesperados (bandera PSH no observada, timeouts de DNS, dominio de prueba descartado) junto con su explicación.

---

## Contacto

**Santiago Franco** — santiago.franco.uy@gmail.com

*Trabajo obligatorio realizado en equipo (grupo 1) para la asignatura Redes, Universidad ORT Uruguay.*
