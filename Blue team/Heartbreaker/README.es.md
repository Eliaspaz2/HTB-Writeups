# Heartbreaker: del phishing a la exfiltración de datos (DFIR)

🌎 [English](README.md) | **Español**

Writeup del Sherlock **Heartbreaker** de Hack The Box (Blue Team / DFIR).

| | |
|---|---|
| **Plataforma** | Hack The Box, Sherlocks |
| **Dificultad** | Medium |
| **Categoría** | DFIR |
| **Resuelto** | 18/12/2026 (14 de 14 preguntas) |
| **Evidencia** | Triage del equipo Windows `wb-ws-01` (carpetas de usuario, registro, logs de eventos, Prefetch, `$MFT`) |

> ⚠️ Este documento contiene todas las respuestas. Las URLs maliciosas están desactivadas (`hxxp`) y las credenciales filtradas, tapadas.

## Resumen del caso

El cliente recibió reportes de que datos de su base de datos se estarían vendiendo en un mercado de la darknet. La investigación partió de un correo que recibió la empleada `ash.williams`.

El análisis mostró que:

1. Ash recibió un correo de phishing de un **remitente anónimo** con un link a una supuesta "tarjeta de membresía".
2. El archivo era un **ejecutable disfrazado de imagen** (`.tiff.exe`). Al abrirlo, actuó solo y en menos de 3 minutos:
   - hizo **reconocimiento del dominio** con herramientas legítimas de Windows,
   - descargó **WinSCP** desde un sitio de terceros y lo escondió en una carpeta con nombre de soporte técnico,
   - **juntó 26 archivos** (documentos de la empresa, todo su buzón y los resultados del reconocimiento), los comprimió y los **exfiltró** con WinSCP,
   - **se reenvió** desde la cuenta de Ash a **58 contactos** en copia oculta.
3. El buzón de Ash tenía además un **borrador con credenciales de AWS en texto plano**, que el atacante obtuvo.

## Herramientas

| Herramienta | Uso |
|---|---|
| `readpst` (pst-utils) | Extraer los correos del `.ost` de Outlook |
| `sccainfo` (libscca) | Leer los Prefetch de Windows 10 |
| `sqlite3` | Consultar las bases de historial de los navegadores |
| `python-evtx` | Convertir los logs `.evtx` a XML |
| **Chainsaw** | Buscar en los logs de eventos de forma rápida y confiable |
| `grep`, `strings`, `find` | Búsqueda y filtrado |

## Metodología

Un incidente que empieza por correo casi siempre sigue la misma cadena. Cada eslabón deja rastro en un lugar distinto, y eso definió dónde buscar:

| Etapa | Pregunta | Dónde queda registrado |
|---|---|---|
| 1. Llegada | ¿Qué correo, de quién, con qué link? | Buzón de Outlook (`.ost`) |
| 2. Ejecución | ¿Se ejecutó? ¿Cuándo? | Prefetch, evento 1 de Sysmon |
| 3. Acciones | ¿Qué hizo? | Prefetch, Sysmon, historial del navegador, registro |
| 4. Exfiltración | ¿Qué se llevó y cómo? | Eventos 1 y 11 de Sysmon |

Los resultados de mis herramientas se guardaron siempre **fuera de la carpeta de evidencia**, para no mezclar lo original con lo generado.

---

## Análisis

### 1. Remitente del phishing

Outlook guarda una copia local del buzón en un archivo `.ost`.

```bash
find wb-ws-01/C -iname "*.ost" -o -iname "*.pst"
readpst -e -o correo/ "wb-ws-01/C/Users/ash.williams/AppData/Local/Microsoft/Outlook/ashwilliams012100@gmail.com.ost"
grep -rhiE "^(From|Subject|Date):" correo/
```

![Ubicación del .ost](img/01-ost-location.png)

![Remitentes](img/02-senders.png)

Descartando los avisos del sistema (`MAILER-DAEMON`), los correos de la propia Ash y los de sus compañeros, quedó un remitente que desentonaba: sin nombre real ("It's Me"), en un proveedor externo orientado a la privacidad y con un asunto vago.

**Respuesta:** `ImSecretlyYours@proton.me`

### 2. URL donde estaba el binario malicioso

```bash
grep -oiE "https?://[^\" <>]+" "correo/ashwilliams012100@gmail.com.ost/Inbox/5.eml" | sort -u
```

![URL del phishing](img/03-phishing-url.png)

**Respuesta:** `hxxp://44.206.187.144:9000/Superstar_MemberCard.tiff.exe`

Dos señales de alerta: una **IP directa con un puerto raro** en vez de un dominio, y una **doble extensión**. Windows oculta por defecto las extensiones conocidas, así que la víctima ve `Superstar_MemberCard.tiff` y cree que es una imagen.

### 3 y 4. Credenciales de AWS

Las Access Key ID de AWS siempre empiezan con `AKIA` seguido de 16 caracteres, así que busqué esa forma en toda la evidencia:

```bash
grep -rlaE "AKIA[0-9A-Z]{16}" wb-ws-01/ correo/
```

Las claves estaban en un **borrador** (`Drafts/2.eml`).

- **Tipo de archivo:** `.ost`. Los `.eml` los generó `readpst` durante el análisis y no existían en el equipo. El atacante tenía acceso al archivo del buzón de Outlook.
- **Credenciales:** `AKIA52GPOBQCK73P2PXL:OFqG/****************************` (tapadas).

### 5. Cuándo se ejecutó el binario

El Prefetch solo se crea cuando un programa se ejecuta, y guarda hasta sus últimas 8 ejecuciones.

```bash
sccainfo "wb-ws-01/C/Windows/prefetch/SUPERSTAR_MEMBERCARD.TIFF.EXE-C2488B05.pf"
```

![Prefetch del malware](img/04-prefetch-execution.png)

**Respuesta:** `2024-03-13 10:45:02` UTC (una sola ejecución)

El archivo `.pf` se escribió a las 10:45:12, porque Windows crea el Prefetch unos 10 segundos después de que arranca el programa. La hora exacta es la que está guardada dentro del archivo.

### 6. Búsquedas después de la ejecución

Sysmon mostraba que la víctima usaba Firefox. Su historial es una base SQLite, que copié antes de abrirla porque SQLite puede escribir archivos auxiliares.

```bash
sqlite3 navegador/firefox_places.db "SELECT datetime(v.visit_date/1000000,'unixepoch'), p.url FROM moz_historyvisits v JOIN moz_places p ON v.place_id=p.id WHERE p.url LIKE '%q=%' ORDER BY v.visit_date;"
```

![Búsquedas en Firefox](img/05-firefox-searches.png)

**Respuesta:** `Superstar cafe membership` (10:46:17 UTC)

El resto del historial muestra lo que pensaba la víctima: el programa no mostró nada, así que buscó la tarjeta, su costo y la marca, y a las 10:49 ya buscaba cómo saber si la tarjeta era auténtica. Mientras tanto, el malware trabajaba en segundo plano.

### 7 y 8. Envío masivo a los contactos

Si el malware usó la cuenta de Ash, el correo tiene que estar en sus **enviados**.

```bash
grep -rl "Fingers crossed" correo/ | sort -u
grep -E "^(From|To|Cc|Bcc|Date):" "correo/ashwilliams012100@gmail.com.ost/[Gmail]/Sent Mail/6.eml"
```

![Encabezados del correo enviado](img/06-sent-mail-headers.png)

- **Hora:** `18:47:51 +0800` menos 8 horas = **`2024-03-13 10:47:51` UTC**, 2 minutos y 49 segundos después de la ejecución.
- **Destinatarios:** se envió **a la propia Ash**, con la lista real en **copia oculta**, para que ningún destinatario vea a los demás.

```bash
sed -n '/^Bcc:/,/^[A-Z][a-zA-Z-]*:/p' "correo/.../Sent Mail/6.eml" | grep -oiE '[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]+' | grep -vi "ashwilliams" | sort -u | wc -l
```

![Cantidad de destinatarios](img/07-recipient-count.png)

**Respuesta:** `58` destinatarios. Las direcciones de terceros están tapadas en la captura.

### 9. Programa legítimo usado para consultar el controlador de dominio

En vez de adivinar entre unos 200 archivos de Prefetch, filtré por la ventana del ataque:

```bash
find wb-ws-01/C/Windows/prefetch -newermt "2024-03-13 10:45:00" ! -newermt "2024-03-13 11:30:00" -printf "%TY-%Tm-%Td %TH:%TM:%TS  %f\n" | sort
```

![Programas ejecutados después del ataque](img/08-prefetch-window.png)

Agrupando por función (ruido de Windows, Defender, el malware, reconocimiento, transferencia de archivos, correo) quedaron tres herramientas de reconocimiento: `wmic` (sistema local), `gpresult` (políticas de grupo) y `nltest` (NetLogon, el servicio que localiza los controladores de dominio).

**Respuesta:** `nltest.exe`

### 10. Dominio desde donde se descargó la herramienta de exfiltración

El evento 22 de Sysmon registra las consultas DNS junto con el proceso que las hizo.

```bash
chainsaw search "softradar" wb-ws-01/C/Windows/System32/winevt/logs/Microsoft-Windows-Sysmon%4Operational.evtx
```

![Consulta DNS en Sysmon](img/10-sysmon-dns.png)

**Respuesta:** `us.softradar.com`, consultado por el malware a las 10:45:20 UTC. Es un sitio de descargas de terceros, así que la descarga no pasa por el dominio oficial de WinSCP.

### 11 y 12. Carpeta escondida y técnica de MITRE

WinSCP guarda su configuración en el registro del usuario, así que su ruta apareció en `NTUSER.DAT`:

```bash
strings -a -el wb-ws-01/C/Users/ash.williams/NTUSER.DAT | grep -i "winscp" | sort -u
```

![Ruta de WinSCP](img/09-winscp-path.png)

- **Carpeta:** `HelpDesk-Tools`, en `C:\Users\Public`, donde cualquier usuario puede escribir. El nombre la hace pasar por una carpeta del área de soporte.
- **Técnica:** `Masquerading` (T1036.005, Match Legitimate Name or Location).

### 13. Archivos juntados para exfiltrar

El evento 11 de Sysmon registra cada archivo creado y el proceso responsable, así que listé todos los archivos que tocó el malware:

```bash
chainsaw search "Superstar_MemberCard" wb-ws-01/C/Windows/System32/winevt/logs/Microsoft-Windows-Sysmon%4Operational.evtx 2>/dev/null | grep "TargetFilename" | sort -u
```

![Carpeta de preparación](img/11-staging-files.png)

El malware usó `C:\Users\Public\Public Files` como carpeta de **preparación** (*staging*). Adentro había:

- documentos de la empresa (políticas, arquitectura, inventario de servidores),
- **todo el buzón** (`.ost`), con las claves de AWS adentro,
- `Contacts.csv`, la lista usada para el envío masivo,
- los **resultados del reconocimiento** guardados: `DCinfo.txt`, `GPinfo.txt`, `AVinfo.txt`, `localusers.txt`, `Shareinfo.txt`, `UserProcesses.txt`.

Sin contar la carpeta ni los dos comprimidos (`WB-WS-01.zip` con los datos juntados y `WinSCP.zip`):

```bash
... | grep "Public Files\\\\" | grep -v "\.zip" | wc -l
```

**Respuesta:** `26`

### 14. Comando de exfiltración

El evento 1 de Sysmon registra la línea de comandos completa de cada proceso nuevo.

```bash
chainsaw search "WinSCP.com" wb-ws-01/C/Windows/System32/winevt/logs/Microsoft-Windows-Sysmon%4Operational.evtx 2>/dev/null | grep -E "EventID|UtcTime|CommandLine"
```

![Comando de exfiltración](img/12-exfil-command.png)

**Respuesta:**

```
"C:\Users\Public\HelpDesk-Tools\WinSCP.com" /script="C:\Users\Public\HelpDesk-Tools\maintenanceScript.txt"
```

`WinSCP.com` es la versión de consola de WinSCP, pensada para automatizar. Las instrucciones (servidor y archivos a subir) estaban en un script con nombre inofensivo. El campo `ParentCommandLine` prueba que lo lanzó el malware.

---

## Línea de tiempo (UTC)

| Fecha y hora | Evento | Fuente |
|---|---|---|
| 2024-03-13 08:37:12 | Llega el correo de phishing | `.ost` |
| 10:45:02 | Ash ejecuta `Superstar_MemberCard.tiff.exe` | Prefetch |
| ≈10:45:07 – 10:45:18 | Reconocimiento: `nltest`, `wmic`, `gpresult` | Prefetch |
| 10:45:20 | Consulta DNS a `us.softradar.com` | Sysmon 22 |
| 10:45:25 | Se crea `HelpDesk-Tools` y se descomprime WinSCP | Sysmon 11 |
| 10:45:25 | Se escribe `maintenanceScript.txt` y se lanza la exfiltración | Sysmon 11 y 1 |
| 10:46:17 – 10:49:59 | La víctima busca la "tarjeta de membresía" | Historial de Firefox |
| 10:47:51 | El malware se reenvía a 58 contactos | `.ost` (enviados) |

## Indicadores de compromiso (IoCs)

| Tipo | Valor |
|---|---|
| Remitente | `ImSecretlyYours@proton.me` |
| URL | `hxxp://44.206.187.144:9000/Superstar_MemberCard.tiff.exe` |
| IP | `44.206.187[.]144` |
| Dominio | `us.softradar[.]com` |
| Archivo | `Superstar_MemberCard.tiff.exe` |
| Carpeta | `C:\Users\Public\HelpDesk-Tools` |
| Carpeta | `C:\Users\Public\Public Files` |
| Archivo | `C:\Users\Public\HelpDesk-Tools\maintenanceScript.txt` |
| Archivo | `C:\Users\Public\Public Files\WB-WS-01.zip` |

## MITRE ATT&CK

| Técnica | ID | Evidencia |
|---|---|---|
| Spearphishing Link | T1566.002 | Correo con link al binario |
| User Execution: Malicious File | T1204.002 | Ash ejecutó el archivo |
| Double File Extension | T1036.007 | `.tiff.exe` |
| Match Legitimate Name or Location | T1036.005 | `HelpDesk-Tools` |
| Remote System Discovery | T1018 | `nltest` |
| Group Policy Discovery | T1615 | `gpresult` |
| Windows Management Instrumentation | T1047 | `wmic` |
| Ingress Tool Transfer | T1105 | WinSCP descargado de `us.softradar.com` |
| Credentials In Files | T1552.001 | Claves de AWS en un borrador |
| Local Data Staging | T1074.001 | `Public Files` |
| Archive Collected Data | T1560 | `WB-WS-01.zip` |
| Exfiltration Over Alternative Protocol | T1048 | WinSCP con un script |
| Internal Spearphishing | T1534 | Envío masivo desde la cuenta de la víctima |

## Conclusiones

1. **La filtración está confirmada.** El atacante se llevó documentos de la empresa, todo el buzón y credenciales de AWS válidas.
2. **El ataque fue totalmente automático.** Todo ocurrió en los 3 minutos posteriores a la ejecución.
3. **El impacto va más allá de este equipo:** 58 contactos recibieron el malware desde una cuenta de confianza, y las claves de AWS dan acceso a recursos en la nube.

### Recomendaciones

- Revocar y rotar las claves de AWS de inmediato, y revisar en CloudTrail su uso.
- Avisar a los 58 destinatarios y buscar el mismo correo en el resto de la organización.
- Bloquear los IoCs y vigilar `nltest`, `wmic` y `gpresult` lanzados por procesos padre inusuales.
- Mostrar las extensiones de archivo en Windows y bloquear ejecutables descargados desde links de correo.
- No guardar credenciales en correos ni en archivos de texto. Usar un gestor de contraseñas.

## Lecciones aprendidas

- **Separar la evidencia original de lo que generan las herramientas.** Responder `.eml` en vez de `.ost` habría sido un error.
- **Atención a las zonas horarias.** Los correos venían en `+0800` y `+0100`; el Prefetch y Sysmon usan UTC.
- **No confiar en una sola herramienta.** `python-evtx` no recuperó los eventos de Sysmon posteriores a las 10:25 UTC, lo que al principio hizo pensar que Sysmon había dejado de registrar. Una búsqueda a nivel de bytes en el `.evtx` original mostró que los eventos estaban, y Chainsaw los leyó correctamente.
- **Releer la pregunta cuando la respuesta obvia falla.** En la pregunta 13, *extracted* significaba *exfiltrados*, no *descomprimidos*.
- **Usar el tiempo para agrupar evidencia.** Los archivos creados en los mismos milisegundos provienen de la misma acción.
