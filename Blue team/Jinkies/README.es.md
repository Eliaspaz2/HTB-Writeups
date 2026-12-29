# Jinkies: robo de código a través de una carpeta compartida

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Hack%20The%20Box-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black" alt="Plataforma: Hack The Box">
  <img src="https://img.shields.io/badge/Difficulty-Medium-FFA500?style=for-the-badge" alt="Dificultad: Medium">
  <img src="https://img.shields.io/badge/Category-Windows%20Forensics-007EC6?style=for-the-badge" alt="Categoría: análisis forense de Windows">
  <img src="https://img.shields.io/badge/Focus-DFIR-E05D44?style=for-the-badge" alt="Enfoque: DFIR">
</p>

🌎 [English](README.md) | **Español**

Writeup del Sherlock **Jinkies** de Hack The Box (Blue Team / DFIR).

| | |
|---|---|
| **Plataforma** | Hack The Box, Sherlocks |
| **Dificultad** | Medium |
| **Estado** | Retirado |
| **Resuelto** | 29/12/2026 (10 de 10 preguntas) |
| **Evidencia** | Triage de KAPE de un equipo con Windows (artefactos del disco y *live response*) |
| **Entorno de análisis** | VM de Windows 10 |

> ⚠️ Este documento contiene todas las respuestas. Las personas, empresas y contraseñas son del escenario del laboratorio.

## Resumen del caso

El CEO de una startup se enteró de que la propiedad intelectual de la empresa se estaba usando en otro lado. Una de las desarrolladoras, Velma, dijo que quizás había compartido por error su carpeta Documents, y que el 6 de octubre de 2023 no estuvo en su computadora.

La evidencia muestra una cadena de errores chicos:

1. La carpeta **Documents** de Velma estaba compartida en la red, y también **`C:\Users`**.
2. En Documents había una copia de una base de datos con **216 credenciales en texto plano**.
3. Velma usaba la **misma contraseña** en esa web y en Windows.
4. Alguien entró a su cuenta por **Escritorio remoto**, abrió un script de la empresa y dejó una nota burlona. El historial del navegador señala a **`pastes.io`** como el lugar donde probablemente se subió el código.

## Herramientas

| Herramienta | Uso |
|---|---|
| Registry Explorer | Carpetas compartidas en el registro |
| EvtxECmd | Registros de eventos de Windows y Sysmon |
| MFTECmd | Índice del sistema de archivos (`$MFT`) |
| Timeline Explorer | Filtrado y orden de los resultados |
| PowerShell | Extracción de texto legible de archivos binarios |
| CyberChef | Cálculo del NT hash |

## Metodología

Tomé lo que dijo la usuaria como una pista y no como un hecho, y elegí el artefacto según la pregunta:

| Pregunta | Artefacto |
|---|---|
| ¿Qué estaba expuesto? | Registro (`SYSTEM`) y documentos de la usuaria |
| ¿Cuándo entraron y cómo? | Registro `Security`, evento 4624 |
| ¿Qué ejecutaron? | Sysmon, evento 1 |
| ¿A dónde fue el archivo? | Historial del navegador |
| ¿Qué dejaron? | `$MFT` |

---

## Análisis

### 1. Carpetas compartidas

**Por qué:** compartir una carpeta es una configuración de todo el equipo, así que se guarda en el hive `SYSTEM` del registro.

```
ControlSet001\Services\LanmanServer\Shares
```

![Carpetas compartidas](img/01-shared-folders.png)

**Respuesta:** `C:\Users\Velma\Documents, C:\Users`

Velma solo mencionó Documents. Compartir `C:\Users` podía exponer mucho más, según sus permisos.

### 2 y 3. Archivo con las credenciales

**Por qué:** la pregunta 3 pide cuántas credenciales tenía el archivo, así que busqué en los documentos compartidos algo que pudiera guardar muchos usuarios y contraseñas.

Se destacó `bk\bk_db.ibd`: es una tabla de MySQL dentro del proyecto de una web de inicio de sesión, y su nombre sugiere una copia de seguridad. Un `.ibd` es binario, así que extraje su texto legible:

```powershell
$f = (dir -Recurse -Filter bk_db.ibd).FullName
$t = [IO.File]::ReadAllText($f)
[regex]::Matches($t, '[\x20-\x7E]{5,}') | % Value
[regex]::Matches($t, '@gmail\.').Count
```

![Registro de Velma y cantidad de credenciales](img/02-credentials.png)

- **Archivo:** `bk_db.ibd`
- **Credenciales:** `216`

Conté los emails porque cada persona tiene exactamente uno. Contar líneas no servía, porque los usuarios cortos no aparecían en su propia línea.

### 4 y 5. NT hash y reutilización de la contraseña

**Por qué:** el archivo tenía la contraseña de la web. Para saber si era también la de Windows, calculé su NT hash y lo probé.

![NT hash](img/03-nt-hash.png)

- **NT hash:** `967452709AE89EAEEF4E2C951C3882CE`
- **¿Es la misma contraseña?** `Yes`

HTB aceptó este hash como el de la contraseña de Windows de la usuaria, lo que confirma la reutilización.

### 6. Primer inicio de sesión interactivo

**Por qué:** el evento **4624** registra los inicios de sesión exitosos, y su *Logon Type* muestra cómo entró la persona.

```powershell
EvtxECmd.exe -f .\TriageData\C\Windows\System32\winevt\logs\Security.evtx --inc 4624 --csv C:\clases\jinkies --csvf logons.csv
```

![Inicios de sesión en la cuenta de Velma el 6 de octubre](img/04-logons.png)

| Hora (UTC) | Tipo | Significado |
|---|---|---|
| 17:15:56 | 3 (red) | Primer acceso por la red de la secuencia |
| 17:16:09 | 3 (red) | Otro acceso por la red |
| **17:17:23** | 3 (red) | Comprobación de la contraseña antes de abrir el escritorio |
| 17:17:24 | 10 (remoto) | Apertura de la sesión de Escritorio remoto |

**Respuesta:** `2023-10-06 17:17:23`

Mi primera respuesta fue 17:17:24, porque Windows clasifica el tipo 10 como el inicio de sesión interactivo remoto. HTB la rechazó y aceptó el evento de un segundo antes, que es parte de la misma conexión. En un informe real incluiría los dos.

Sysmon confirma que la sesión era remota: `rdpclip`, el portapapeles de Escritorio remoto, se inició a las 17:17:25.

![Inicio de la sesión remota](img/05-rdp-session.png)

### 7. Primer comando

**Por qué:** el evento **1** de Sysmon registra cada programa que se ejecuta, con su línea de comandos completa.

```powershell
EvtxECmd.exe -f .\TriageData\C\Windows\System32\winevt\logs\Microsoft-Windows-Sysmon%4Operational.evtx --inc 1 --csv C:\clases\jinkies --csvf sysmon.csv
```

![Primer comando](img/06-first-command.png)

**Respuesta:** `whoami`

La consola se abrió 20 segundos después del inicio de sesión.

### 8. Archivo abierto en VS Code

**Por qué:** cuando se abre un archivo con un programa, su ruta suele aparecer en la línea de comandos. Filtré la misma tabla por `Code.exe`.

![Archivo abierto en VS Code](img/07-vscode-file.png)

**Respuesta:** `Version-1.0.1 - TERMINAL LOGIN.py`

Se abrió a las 17:18:26, alrededor de un minuto después del inicio de sesión. La carpeta se llama `official guru terminal aws script`, lo que sugiere que era código de la empresa.

### 9. Sitio de exfiltración

**Por qué:** la pregunta dice que después se abrió un navegador, así que busqué en el historial todo lo que tuviera forma de dirección web.

```powershell
$u = dir -Recurse -File -Filter History | % { [IO.File]::ReadAllText($_.FullName) }
[regex]::Matches($u, 'https?://[\w.-]+') | % Value | sort -Unique
```

![Historial del navegador](img/08-browser-history.png)

**Respuesta:** `pastes.io`

La mayoría de los otros sitios eran descargas de programas. `pastes.io` sirve para pegar texto y compartirlo con un enlace, lo que permite filtrar código sin transferir un archivo.

### 10. Alias del atacante

**Por qué:** primero esperaba encontrarlo en `pastes.io`, pero un writeup público me orientó hacia el `$MFT`. Es el índice de todos los archivos del disco, y los archivos muy chicos se guardan **dentro del propio índice**.

```powershell
MFTECmd.exe -f '.\TriageData\C\$MFT' --csv C:\clases\jinkies --csvf mft.csv --dr
```

Filtré los `.txt` creados el 6 de octubre dentro del perfil de Velma:

![learn.txt en el MFT](img/09-learn-txt.png)

`learn.txt` pesaba solo 55 bytes y se había creado de forma aislada a las 17:23:46, durante la sesión del atacante. La opción `--dr` había extraído su contenido:

![Nota del atacante](img/10-attacker-note.png)

**Respuesta:** `pwnmaster12`

La nota le dice a la víctima que revise sus unidades, lo que encaja con las carpetas compartidas de la pregunta 1.

---

## Línea de tiempo (UTC)

| Fecha y hora | Evento | Fuente |
|---|---|---|
| 2023-10-06 17:15:56 | Primer acceso por la red de la secuencia | `Security` (4624) |
| 2023-10-06 17:17:23 | Contraseña aceptada para Escritorio remoto | `Security` (4624) |
| 2023-10-06 17:17:24 | Apertura de la sesión de Escritorio remoto | `Security` (4624) |
| 2023-10-06 17:17:45 | Ejecución de `whoami` | Sysmon (1) |
| 2023-10-06 17:18:26 | Script de la empresa abierto en VS Code | Sysmon (1) |
| Hora exacta sin verificar | Visita a `pastes.io` | Historial del navegador |
| 2023-10-06 17:23:46 | Creación de `learn.txt` | `$MFT` |

## Indicadores

| Tipo | Valor |
|---|---|
| Alias | `pwnmaster12` |
| Archivo | `learn.txt` (55 bytes) |
| Sitio | `pastes[.]io` |
| Cuenta comprometida | `Velma` |

`pastes.io` es un servicio legítimo. Una visita solo es sospechosa según el contexto.

## MITRE ATT&CK

| Técnica | ID | Evidencia |
|---|---|---|
| Unsecured Credentials: Credentials In Files | T1552.001 | Contraseñas en texto plano en `bk_db.ibd` |
| Valid Accounts | T1078 | Inicio de sesión con la cuenta de Velma |
| Remote Services: Remote Desktop Protocol | T1021.001 | Inicio de sesión tipo 10 y `rdpclip` |
| System Owner/User Discovery | T1033 | `whoami` |
| Exfiltration Over Web Service: Exfiltration to Text Storage Sites | T1567.003 | `pastes.io` en el historial (probable) |

## Conclusiones

1. **La versión de la usuaria era cierta, pero incompleta.** Había compartido Documents, pero también `C:\Users`.
2. **No se encontró ningún exploit, ni hace falta uno para explicar el caso.** Alcanzan una carpeta compartida, una copia de seguridad y una contraseña reutilizada.
3. **El incidente va más allá de Velma.** Las 216 credenciales del archivo deben considerarse expuestas.

### Limitaciones

- **No verifiqué cuándo se visitó `pastes.io`** ni recuperé el texto publicado. El propio HTB lo describe como el destino *probable*.
- **No revisé la IP de origen** de los inicios de sesión, así que los accesos por la red se relacionan con el atacante por su cercanía en el tiempo.
- **No hay una prueba directa de que `bk_db.ibd` se abriera por la red.** Se deduce de las carpetas compartidas, la contraseña reutilizada y las preguntas.
- **Hubo otros inicios de sesión frente al teclado (tipo 2) el 6 de octubre**, aunque la usuaria dijo que no estuvo. No determiné quién los hizo.
- **Consulté writeups públicos** para la hora de la pregunta 6, el uso de Sysmon en la 7 y el `$MFT` en la 10: [mwalkowski](https://mwalkowski.com/post/sherlock-jinkies/), [TwentySeV](https://hackmd.io/@TwentySeV/H1OgG0E2bl). Después comprobé cada punto en la evidencia.

### Recomendaciones

- Dejar de compartir `C:\Users` y Documents, y revisar las carpetas compartidas de todos los equipos.
- Cambiar la contraseña de Velma y avisarles a las demás personas de la base de datos para que cambien la suya.
- No guardar nunca contraseñas en texto plano: usar un hash con sal, como bcrypt o Argon2.
- No dejar copias de seguridad con datos reales en carpetas personales.
- Limitar Escritorio remoto a una VPN y exigir autenticación multifactor.
- Crear alertas por `whoami` en equipos de usuarios comunes y por visitas a sitios para compartir texto.
- Pedirle a `pastes.io` que dé de baja el contenido, si se encuentra.

## Lecciones aprendidas

- **Lo que dice la víctima es una pista, no un hecho.** Al comprobarlo apareció otra carpeta compartida que ella no había mencionado.
- **Antes de creerle a un resultado vacío, hay que revisar el archivo y la fecha.** Obtuve cero resultados dos veces: una por leer el registro equivocado y otra por filtrar con el año equivocado.
- **Cuando una hora es rechazada, conviene mirar los eventos vecinos.** Una sola acción puede dejar varios registros.
- **Para contar, hay que buscar lo que cada registro tiene exactamente una vez.** Acá era el email.
- **Los archivos chicos pueden sobrevivir dentro del `$MFT`**, aunque nadie los haya copiado.

![Sherlock resuelto](img/11-solved.png)
