# Campfire-1: detección de un ataque de Kerberoasting

🌎 [English](README.md) | **Español**

Writeup del Sherlock **Campfire-1** de Hack The Box (Blue Team / DFIR).

| | |
|---|---|
| **Plataforma** | Hack The Box, Sherlocks |
| **Categoría** | DFIR |
| **Estado** | Retirado |
| **Resuelto** | 22/12/2026 (7 de 7 preguntas) |
| **Evidencia** | Log de seguridad del controlador de dominio, log PowerShell-Operational y Prefetch de la workstation |
| **Entorno de análisis** | VM de Windows con las herramientas de Eric Zimmerman |

> ⚠️ Este documento contiene todas las respuestas.

## Resumen del caso

Unas alertas indicaban que un atacante habría hecho un ataque de **Kerberoasting** en el dominio. La evidencia venía de dos equipos distintos:

![Evidencia entregada](img/01-scenario-evidence.png)

El análisis mostró que, desde la workstation `172.17.79.129` y con el usuario `alonzo.spire`, el atacante:

1. ejecutó **PowerView** para enumerar Active Directory,
2. ejecutó **Rubeus** desde la carpeta `Downloads`,
3. obtuvo un ticket de servicio de **`MSSQLService`** cifrado con **RC4**, que se puede crackear offline para recuperar la contraseña de esa cuenta.

Todo ocurrió en **97 segundos**.

## ¿Qué es el Kerberoasting?

Cualquier usuario del dominio puede pedir un **ticket de servicio** (TGS) de Kerberos para una cuenta que tenga un SPN (Service Principal Name). Parte de ese ticket está cifrada con la contraseña de la **cuenta de servicio**. El atacante lo guarda y lo crackea offline, sin generar más tráfico.

Si el atacante pide el ticket con **RC4**, la clave es el hash NTLM de la cuenta, y crackearlo es mucho más rápido que con AES. Por eso pedir RC4 es una señal fuerte de este ataque.

## Herramientas

| Herramienta | Uso |
|---|---|
| **EvtxECmd** | Convertir los logs `.evtx` a CSV |
| **PECmd** | Leer los archivos de Prefetch |
| **Timeline Explorer** | Filtrar, ordenar y revisar los CSV |

## Metodología

Cada equipo muestra una parte distinta del ataque, así que el análisis pasó de uno a otro:

| Fuente | Equipo | Qué responde |
|---|---|---|
| Log de seguridad | Controlador de dominio | **Qué** pasó: qué ticket se pidió, cuándo y desde dónde |
| PowerShell-Operational | Workstation | **Qué scripts** ejecutó el atacante |
| Prefetch | Workstation | **Qué ejecutables** ejecutó el atacante |

La IP de origen que aparecía en el controlador fue el puente hacia la workstation.

---

## Análisis

### Preparación de los logs

```powershell
EvtxECmd.exe -f ".\Triage\Domain Controller\SECURITY-DC.evtx" --csv .\out --csvf dc.csv
EvtxECmd.exe -f ".\Triage\Workstation\Powershell-Operational.evtx" --csv .\out --csvf powershell.csv
PECmd.exe -d ".\Triage\Workstation\2024-05-21T033012_triage_asset" --csv .\out --csvf prefetch.csv
```

El resumen de EvtxECmd ya da un panorama. El log cubre solo 16 minutos (de 03:05 a 03:21 UTC) y tiene 16 pedidos de tickets de servicio (evento 4769).

![Resumen de EvtxECmd](img/02-evtxecmd-summary.png)

### 1. ¿Cuándo ocurrió el Kerberoasting?

El controlador de dominio registra el evento **4769** cada vez que entrega un ticket de servicio. Al filtrarlo en Timeline Explorer quedaron 16 eventos. Quince usaban **AES256**, que es lo normal, y uno usaba **RC4-HMAC**.

![Ticket RC4 entre los eventos 4769](img/03-rc4-ticket.png)

**Respuesta:** `2024-05-21 03:18:09` UTC

### 2. Servicio atacado

El mismo evento indica qué servicio se pidió:

![Nombre del servicio](img/04-service-name.png)

**Respuesta:** `MSSQLService`. Las cuentas de servicio de SQL Server son un objetivo común de Kerberoasting, porque tienen SPN y sus contraseñas casi nunca se cambian.

### 3. IP de la workstation

![IP de origen](img/05-source-ip.png)

**Respuesta:** `172.17.79.129`. El prefijo `::ffff:` es una IPv4 escrita en formato IPv6, y `58107` es el puerto de origen.

### 4. Archivo usado para enumerar Active Directory

El evento **4104** de PowerShell (Script Block Logging) guarda el código de los scripts que se ejecutan, junto con su ruta.

![Ruta de PowerView](img/06-powerview-path.png)

**Respuesta:** `powerview.ps1`, en `C:\Users\alonzo.spire\Downloads\`. PowerView, de PowerSploit, lista usuarios, grupos y las cuentas que tienen SPN.

### 5. ¿Cuándo se ejecutó el script?

![Hora de ejecución de PowerView](img/07-powerview-time.png)

**Respuesta:** `2024-05-21 03:16:32` UTC, 97 segundos antes del pedido del ticket.

### 6 y 7. Herramienta del Kerberoasting y hora de ejecución

El Prefetch registra los ejecutables. Al ordenar la salida de PECmd por `Last Run` apareció `RUBEUS.EXE` justo antes del pedido del ticket.

![Rubeus en el Prefetch](img/08-rubeus-prefetch.png)

Las columnas `Source Created` y `Source Modified` muestran cuándo se descomprimió el archivo en la VM de análisis, no cuándo se ejecutó el programa. La hora de ejecución es la que está guardada dentro del Prefetch (`Last Run`).

La ruta completa está en la columna `Files Loaded`:

![Ruta de Rubeus](img/09-rubeus-path.png)

El Prefetch reemplaza la letra de la unidad por el número de serie del volumen (`\VOLUME{01d951602330db46-52233816}`). Ese volumen es el disco del sistema, `C:`.

- **Ruta:** `C:\Users\alonzo.spire\Downloads\Rubeus.exe`
- **Ejecución:** `2024-05-21 03:18:08` UTC

---

## Línea de tiempo (UTC)

| Hora | Equipo | Evento | Fuente |
|---|---|---|---|
| 03:16:32 | Workstation | `alonzo.spire` ejecuta PowerView | PowerShell 4104 |
| 03:18:08 | Workstation | Se ejecuta Rubeus desde `Downloads` | Prefetch |
| 03:18:09 | Controlador de dominio | Entrega un ticket RC4 de `MSSQLService` a `172.17.79.129` | Security 4769 |
| 03:30:12 | — | Se recolecta la evidencia | Nombre de la carpeta del triage |

Tres fuentes de dos equipos coinciden al segundo.

## Indicadores de compromiso (IoCs)

| Tipo | Valor |
|---|---|
| IP de origen | `172.17.79.129` |
| Usuario comprometido | `alonzo.spire` |
| Cuenta atacada | `MSSQLService` |
| Archivo | `C:\Users\alonzo.spire\Downloads\powerview.ps1` |
| Archivo | `C:\Users\alonzo.spire\Downloads\Rubeus.exe` |

## MITRE ATT&CK

| Técnica | ID | Evidencia |
|---|---|---|
| PowerShell | T1059.001 | Ejecución de PowerView |
| Domain Account Discovery | T1087.002 | Enumeración con PowerView |
| Kerberoasting | T1558.003 | Rubeus y el ticket RC4 de `MSSQLService` |

## Conclusiones

1. **El Kerberoasting está confirmado.** El atacante obtuvo un ticket que puede crackear offline.
2. **La cuenta `MSSQLService` debe darse por comprometida**, porque su contraseña podría ya ser conocida.
3. **`alonzo.spire` ya estaba comprometido** antes del ataque, porque el atacante usó esa sesión para ejecutar las herramientas.

### Recomendaciones

- Cambiar la contraseña de `MSSQLService` por una larga y aleatoria, o reemplazarla por una **gMSA** (Group Managed Service Account), cuya contraseña Windows rota de forma automática.
- Desactivar RC4 en Kerberos donde sea posible, para que los tickets solo se entreguen con AES.
- Generar una alerta para el evento 4769 con cifrado `0x17` (RC4) en cuentas que no terminen en `$`.
- Investigar cómo se comprometió `alonzo.spire`.

### Pregunta abierta

El log del controlador tiene además **177 eventos 4771** (fallos de preautenticación de Kerberos) en solo 16 minutos. Ninguna pregunta de este Sherlock los usó, pero ese volumen merece su propia investigación.

## Lecciones aprendidas

- **Correlacionar entre equipos.** La IP del controlador llevó a la workstation, y las horas de tres fuentes coincidieron.
- **La fecha del archivo no es la fecha del evento.** Las fechas de los archivos de Prefetch eran las de la VM de análisis; la hora real de ejecución estaba dentro del archivo.
- **Herramientas forenses de Windows.** EvtxECmd, PECmd y Timeline Explorer leen los artefactos de Windows de forma más confiable que los parsers genéricos.
- **Cuidar la evidencia.** La evidencia nunca debe guardarse en una carpeta sincronizada con la nube.

![Sherlock resuelto](img/10-solved.png)
