# Trojan: malware disfrazado de programa de recuperación de datos

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Hack%20The%20Box-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black" alt="Plataforma: Hack The Box">
  <img src="https://img.shields.io/badge/Difficulty-Easy-9FEF00?style=for-the-badge" alt="Dificultad: Easy">
  <img src="https://img.shields.io/badge/Category-Memory%20%26%20Network-007EC6?style=for-the-badge" alt="Categoría: memoria y red">
  <img src="https://img.shields.io/badge/Focus-DFIR-E05D44?style=for-the-badge" alt="Enfoque: DFIR">
</p>

🌎 [English](README.md) | **Español**

Writeup del Sherlock **Trojan** de Hack The Box (Blue Team / DFIR).

| | |
|---|---|
| **Plataforma** | Hack The Box, Sherlocks |
| **Dificultad** | Easy |
| **Estado** | Retirado |
| **Resuelto** | 26/12/2026 (13 de 13 preguntas) |
| **Evidencia** | Captura de memoria de VMware (`memory.vmem`), captura de red (`network.pcapng`) y artefactos del disco (`disk_artifacts.ad1`) |
| **Entorno de análisis** | VM de Kali Linux |

> ⚠️ Este documento contiene todas las respuestas. Las URLs maliciosas están desactivadas (`hxxp`, `[.]`).

## Resumen del caso

John Grunewald borró por accidente un documento importante, buscó un programa para recuperarlo e instaló lo que encontró. Su PC empezó a comportarse de forma extraña, y el área de IT la aisló y recolectó evidencia.

El análisis mostró que:

1. John entró a un sitio en un **hosting gratuito** que ofrecía "software gratis de recuperación de datos" y descargó `Data_Recovery.zip` por HTTP, sin cifrar.
2. El ZIP contenía `Recovery_Setup.exe`, un instalador malicioso hecho con **Inno Setup** que se hacía pasar por un programa real, **FinalRecovery**.
3. Lo ejecutó **dos veces**. En cada una, el malware contactó tres servidores de la misma red, descargó un **binario de 95 KB** y siguió consultando a su servidor de comando y control (C2).
4. La memoria se capturó alrededor de **un minuto después de la segunda ejecución**.

## Herramientas

| Herramienta | Uso |
|---|---|
| Volatility 3 | Análisis de memoria |
| `tshark`, Wireshark | Análisis del tráfico y extracción de archivos |
| `strings`, `grep` | Búsqueda de patrones en la captura de memoria |
| `exiftool` | Metadatos del ejecutable, sin ejecutarlo |
| VirusTotal | Consulta por hash, sin subir el archivo |

## Metodología

Cada fuente ve una parte distinta del incidente, así que la elegí según la pregunta:

| Fuente | Qué responde |
|---|---|
| Memoria | Datos del sistema, procesos activos, archivos en uso, restos de texto |
| Red | De dónde vino el archivo, su contenido exacto, la comunicación con el C2 |
| Disco | Historial de ejecuciones (Prefetch) |

---

## Análisis

### 1. Build del sistema operativo

**Por qué:** identificar el sistema es el primer paso con cualquier captura de memoria.

```bash
vol -f "memory capture/memory.vmem" windows.info
```

![Build del sistema operativo](img/01-os-build.png)

**Respuesta:** `19041`, la segunda parte de `Major/Minor: 15.19041`.

`SystemTime` indica cuándo se capturó la memoria: `2023-05-30 02:09:03` UTC. Todo lo que aparece en memoria pasó antes de esa hora.

### 2. Nombre del equipo

**Por qué:** es un dato de configuración, guardado en el hive `SYSTEM` del registro, que Windows mantiene cargado en memoria.

```bash
vol -f "memory capture/memory.vmem" windows.registry.printkey --key "ControlSet001\Control\ComputerName\ComputerName"
```

![Nombre del equipo](img/02-hostname.png)

**Respuesta:** `DESKTOP-38NVPD0`

### 3. ZIP descargado

**Por qué:** al abrir un archivo, Windows crea en memoria un objeto con su ruta, y `filescan` encuentra esos objetos.

```bash
vol -f "memory capture/memory.vmem" windows.filescan > filescan.txt
grep -i "\.zip" filescan.txt
```

![ZIP en memoria](img/03-zip-in-memory.png)

**Respuesta:** `Data_Recovery.zip`

### 4. Dominio de la descarga

**Por qué:** antes de descargar algo de un dominio, el equipo tiene que averiguar su IP por DNS.

```bash
tshark -r "packet capture/network.pcapng" -Y "dns.flags.response == 0" -T fields -e dns.qry.name | sort | uniq -c | sort -nr
```

![Consulta DNS](img/04-dns-domain.png)

Una consulta DNS solo prueba que se buscó el dominio. Las peticiones HTTP prueban la descarga:

```
145.14.144.155  praetorial-gears.000webhostapp.com  /free-data-recovery-software/
145.14.144.155  praetorial-gears.000webhostapp.com  /wp-content/uploads/2023/05/Data_Recovery.zip
```

**Respuesta:** `praetorial-gears.000webhostapp.com`

**Falso positivo:** `qhlgrodwhtdyh`, `kbgbjus` e `ihhzfegawqn` parecen dominios generados por malware. Coinciden con un comportamiento conocido de Chromium: el navegador consulta tres nombres al azar para comprobar si la red redirige los dominios que no existen.

### 5 y 6. Proceso sospechoso

```bash
vol -f "memory capture/memory.vmem" windows.pstree > pstree.txt
grep -i "recovery" pstree.txt
```

![Árbol de procesos](img/05-pstree.png)

- **PID:** `484`. Lo confirma el proceso hijo `is-NJBAT.tmp` (5956), que tiene como padre al 484.
- **Ruta:** `C:\Users\John\Downloads\Data_Recovery\Recovery_Setup.exe`

Los nombres `is-XXXXX.tmp` son típicos de **Inno Setup**, un creador de instaladores legítimo.

### 7. SHA-256 del ejecutable

Esta pregunta muestra por qué importa de dónde sale un archivo.

**Primer intento, desde la memoria.** Extraje la copia que Windows guardaba en su caché de archivos:

![Hash de la copia extraída de la memoria](img/06-memory-hash.png)

Ese hash era **incorrecto**. El archivo extraído pesaba 2.174.976 bytes, exactamente 531 páginas de memoria de 4.096 bytes. Volatility recupera la caché página por página, así que el final de la última probablemente sea relleno, y un solo byte de más cambia todo el hash. El ZIP que estaba en la caché también estaba incompleto.

**Segundo intento, desde la red.** La descarga fue por HTTP, así que el ZIP completo estaba en la captura. Lo exporté en Wireshark con **File > Export Objects > HTTP**:

![Hash de la copia extraída de la red](img/07-network-hash.png)

**Respuesta:** `c34601c5da3501f6ee0efce18de7e6145153ecfac2ce2019ec52e1535a4b3193`

### 8 y 9. Primera ejecución y cantidad de ejecuciones

**Por qué:** `pstree` mostraba una ejecución a las 02:07:59, pero solo lista los procesos que existían al capturar la memoria. El historial de ejecuciones está en el **Prefetch**, en el disco.

- **Primera ejecución:** `2023-05-30 02:06:29` UTC
- **Cantidad de ejecuciones:** `2`

**Origen de estos valores:** la imagen del disco está en formato AD1 y no pude abrirla, porque no tenía FTK Imager. La hora exacta sale de dos writeups públicos ([tmechen](https://tmechen.me/posts/ctf/sherlock/trojan/), [vladvlaicu](https://vladvlaicu.com/write-ups/trojan_writeup/write-up/)) que la leyeron del Prefetch.

Mi propia evidencia respalda la cantidad de ejecuciones por dos vías independientes:

- **Memoria:** dos parejas distintas de archivos temporales de Inno Setup (pregunta 10).
- **Red:** la secuencia completa de peticiones al C2 aparece dos veces (pregunta 12).

### 10. El otro archivo `.tmp`

**Por qué:** Inno Setup crea un archivo con nombre al azar en cada ejecución. No conocía el nombre, pero sí su **forma**.

| Intento | Resultado |
|---|---|
| `pstree` (procesos activos) | Solo `is-NJBAT.tmp` |
| `psscan` (también procesos terminados) | Solo `is-NJBAT.tmp` |
| `strings` (cualquier resto de texto) | Los dos |

```bash
strings -el "memory capture/memory.vmem" | grep -oiE 'is-[a-z0-9]{5}\.tmp\\is-[a-z0-9]{5}\.tmp' | sort | uniq -c
```

![Archivos temporales](img/08-tmp-files.png)

**Respuesta:** `is-R7RFP.tmp`

Carpetas como `is-LKSST.tmp` tienen la misma forma. Al buscar la pareja completa *carpeta\archivo*, quedan afuera.

### 11. URLs maliciosas en VirusTotal

![URLs contactadas en VirusTotal](img/09-virustotal-urls.png)

**Respuesta:** `4` de las 8 URLs contactadas tenían detecciones (consultado el 26/12/2026). Las otras cuatro son de certificados de Microsoft y Sectigo.

### 12. Binario descargado del C2

**Por qué:** el nombre del archivo lo elige el atacante, así que comparé **qué devolvió el servidor**.

```bash
tshark -r "packet capture/network.pcapng" -Y 'http && ip.addr == 45.12.253.0/24' -T fields -e tcp.stream -e http.request.uri -e http.response.code -e http.content_type -e http.content_length -e tcp.reassembled.length
```

![Respuestas del C2](img/10-c2-responses.png)

| Recurso | Tipo de contenido | Tamaño |
|---|---|---|
| `plus.php` | `text/html` | 1 byte |
| `stuk.php` | `text/html` | 21 bytes |
| **`puk.php`** | **`application/octet-stream`** | **95.248 bytes** |
| `dll.php` | `text/html` | 1 byte |

**Respuesta:** `puk.php`

`dll.php` suena a librería de Windows, pero devolvió un solo byte cada vez. El malware lo pedía una y otra vez, algo típico del ***beaconing***: avisarle al C2 que sigue activo y esperar instrucciones.

### 13. Programa que el malware finge ser

Los metadatos del ejecutable no sirvieron: el nombre del producto, su versión y la empresa estaban vacíos, algo poco común en un programa comercial. La respuesta estaba en la memoria:

```bash
strings "memory capture/memory.vmem" | grep -F -B 3 -A 3 "3.0.7.0325"
```

![FinalRecovery en memoria](img/11-finalrecovery.png)

**Respuesta:** `FinalRecovery v3.0.7.0325`

Buscar el nombre junto con la versión no había funcionado, porque el título está escrito con un espacio entre cada letra. Tomé la versión de uno de los writeups y la usé como término de búsqueda, con lo que quedó confirmada en mi propia evidencia.

---

## Línea de tiempo (UTC)

| Fecha y hora | Evento | Fuente |
|---|---|---|
| 2023-05-30, antes de las 02:06:29 | Descarga de `Data_Recovery.zip` | Red |
| 2023-05-30 02:06:29 | Primera ejecución | Prefetch (writeups públicos) |
| Después de cada ejecución | Contacto con el C2 y descarga de `puk.php` | Red |
| 2023-05-30 02:07:59 | Segunda ejecución | Memoria (`pstree`) |
| 2023-05-30 02:09:03 | Captura de la memoria | Memoria (`windows.info`) |

## Indicadores de compromiso (IoCs)

| Tipo | Valor |
|---|---|
| SHA-256 | `c34601c5da3501f6ee0efce18de7e6145153ecfac2ce2019ec52e1535a4b3193` |
| Archivo | `Data_Recovery.zip` |
| Archivo | `Recovery_Setup.exe` |
| Dominio | `praetorial-gears.000webhostapp[.]com` |
| URL | `hxxp://45.12.253[.]56/advertisting/plus.php?s=NOSUB&str=mixtwo&substr=mixinte` |
| URL | `hxxp://45.12.253[.]72/default/stuk.php` |
| URL | `hxxp://45.12.253[.]72/default/puk.php` |
| URL | `hxxp://45.12.253[.]75/dll.php` |

La IP del sitio de descarga (`145.14.144.155`) no está en la lista porque es de un hosting compartido, y bloquearla podría afectar a sitios legítimos.

## MITRE ATT&CK

| Técnica | ID | Evidencia |
|---|---|---|
| User Execution: Malicious File | T1204.002 | John ejecutó el instalador |
| Masquerading | T1036 | El malware se hacía pasar por FinalRecovery |
| Application Layer Protocol: Web Protocols | T1071.001 | Comunicación con el C2 por HTTP |
| Ingress Tool Transfer | T1105 | Descarga de `puk.php` |

## Conclusiones

1. **El equipo quedó comprometido.** El malware se ejecutó dos veces y en las dos se comunicó con su C2.
2. **Hubo una segunda etapa.** `puk.php` entregó un binario, así que el instalador era solo el primer paso.
3. **No se conoce todo el impacto.** No analicé el contenido de `puk.php`, así que no puedo decir qué era capaz de hacer.

### Recomendaciones

- Reinstalar el equipo desde una imagen limpia, en vez de solo borrar el archivo.
- Cambiar las contraseñas que John usó en ese equipo.
- Bloquear los IoCs y buscarlos en el resto de la red.
- Permitir solo la instalación de programas aprobados.
- Tener copias de seguridad y un canal claro para recuperar archivos, así los usuarios no tienen que buscar herramientas por su cuenta.

## Lecciones aprendidas

- **Un archivo extraído de la memoria sirve para analizarlo, no para obtener un hash confiable.** La captura de red tenía la copia exacta.
- **Cuando no se conoce un dato, se busca su forma.** Así apareció el segundo `.tmp`.
- **Los nombres pueden mentir, el contenido es más difícil de falsificar.** `dll.php` devolvía 1 byte y el binario era `puk.php`.
- **Un resultado vacío no prueba que algo no exista.** El proceso no estaba en `pstree` ni en `psscan`, pero su ruta seguía en memoria.
- **Aclarar de dónde sale cada dato.** Lo que verifiqué y lo que tomé de otras fuentes está separado.

![Sherlock resuelto](img/12-solved.png)
