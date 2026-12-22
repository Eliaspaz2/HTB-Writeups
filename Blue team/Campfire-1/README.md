# Campfire-1: Detecting a Kerberoasting Attack

🌎 **English** | [Español](README.es.md)

Writeup of the Hack The Box Sherlock **Campfire-1** (Blue Team / DFIR).

| | |
|---|---|
| **Platform** | Hack The Box, Sherlocks |
| **Category** | DFIR |
| **Status** | Retired |
| **Solved** | December 22, 2026 (7 of 7 questions) |
| **Evidence** | Domain controller Security log, workstation PowerShell-Operational log and Prefetch files |
| **Analysis environment** | Windows VM with Eric Zimmerman's tools |

> ⚠️ This document contains all the answers.

## Case summary

Alerts suggested that an attacker had performed a **Kerberoasting** attack in the domain. The evidence came from two different machines:

![Evidence provided](img/01-scenario-evidence.png)

The analysis showed that, from the workstation `172.17.79.129` and under the user `alonzo.spire`, the attacker:

1. ran **PowerView** to enumerate Active Directory,
2. ran **Rubeus** from the `Downloads` folder,
3. obtained a service ticket for **`MSSQLService`** encrypted with **RC4**, which can be cracked offline to recover that account's password.

Everything happened within **97 seconds**.

## What is Kerberoasting?

Any domain user can request a Kerberos **service ticket** (TGS) for an account that has an SPN (Service Principal Name). Part of that ticket is encrypted with the password of the **service account**. The attacker saves it and cracks it offline, without generating any more traffic.

If the attacker requests the ticket with **RC4**, the key is the account's NTLM hash, so cracking is much faster than with AES. That is why requesting RC4 is a strong sign of this attack.

## Tools

| Tool | Purpose |
|---|---|
| **EvtxECmd** | Convert `.evtx` logs to CSV |
| **PECmd** | Parse Prefetch files |
| **Timeline Explorer** | Filter, sort and inspect the CSV output |

## Methodology

Each machine shows a different part of the attack, so the analysis moved from one to the other:

| Source | Machine | What it answers |
|---|---|---|
| Security log | Domain controller | **What** happened: which ticket was requested, when and from where |
| PowerShell-Operational | Workstation | **Which scripts** the attacker ran |
| Prefetch | Workstation | **Which executables** the attacker ran |

The source IP found on the domain controller was the link to the workstation.

---

## Analysis

### Preparing the logs

```powershell
EvtxECmd.exe -f ".\Triage\Domain Controller\SECURITY-DC.evtx" --csv .\out --csvf dc.csv
EvtxECmd.exe -f ".\Triage\Workstation\Powershell-Operational.evtx" --csv .\out --csvf powershell.csv
PECmd.exe -d ".\Triage\Workstation\2024-05-21T033012_triage_asset" --csv .\out --csvf prefetch.csv
```

The EvtxECmd summary already gives an overview. The log only covers 16 minutes (03:05 to 03:21 UTC), and it contains 16 service ticket requests (event 4769).

![EvtxECmd summary](img/02-evtxecmd-summary.png)

### 1. When did the Kerberoasting happen?

Event **4769** is logged on the domain controller every time it issues a service ticket. Filtering it in Timeline Explorer left 16 events. Fifteen used **AES256**, which is normal. One used **RC4-HMAC**.

![RC4 ticket among the 4769 events](img/03-rc4-ticket.png)

**Answer:** `2024-05-21 03:18:09` UTC

### 2. Targeted service

The same event contains the requested service:

![Service name](img/04-service-name.png)

**Answer:** `MSSQLService`. SQL Server service accounts are a common Kerberoasting target, because they have an SPN and their passwords are rarely changed.

### 3. Workstation IP

![Source IP](img/05-source-ip.png)

**Answer:** `172.17.79.129`. The `::ffff:` prefix is an IPv4 address written as IPv6, and `58107` is the source port.

### 4. File used to enumerate Active Directory

PowerShell event **4104** (Script Block Logging) records the code of the scripts that run, along with their path.

![PowerView path](img/06-powerview-path.png)

**Answer:** `powerview.ps1`, in `C:\Users\alonzo.spire\Downloads\`. PowerView, part of PowerSploit, lists users, groups and the accounts that have an SPN.

### 5. When was the script executed?

![PowerView execution time](img/07-powerview-time.png)

**Answer:** `2024-05-21 03:16:32` UTC, 97 seconds before the ticket request.

### 6 & 7. Kerberoasting tool and execution time

Prefetch records executables. Sorting PECmd's output by `Last Run` showed `RUBEUS.EXE` right before the ticket request.

![Rubeus in Prefetch](img/08-rubeus-prefetch.png)

The `Source Created` and `Source Modified` columns show when the file was extracted on the analysis VM, not when the program ran. The execution time is the one stored inside the Prefetch file (`Last Run`).

The full path is in the `Files Loaded` column:

![Rubeus path](img/09-rubeus-path.png)

Prefetch replaces the drive letter with the volume serial number (`\VOLUME{01d951602330db46-52233816}`). That volume is the system drive, `C:`.

- **Path:** `C:\Users\alonzo.spire\Downloads\Rubeus.exe`
- **Execution:** `2024-05-21 03:18:08` UTC

---

## Timeline (UTC)

| Time | Machine | Event | Source |
|---|---|---|---|
| 03:16:32 | Workstation | `alonzo.spire` runs PowerView | PowerShell 4104 |
| 03:18:08 | Workstation | Rubeus runs from `Downloads` | Prefetch |
| 03:18:09 | Domain controller | RC4 ticket issued for `MSSQLService` to `172.17.79.129` | Security 4769 |
| 03:30:12 | — | Evidence collected | Triage folder name |

Three sources on two machines agree to the second.

## Indicators of Compromise (IoCs)

| Type | Value |
|---|---|
| Source IP | `172.17.79.129` |
| Compromised user | `alonzo.spire` |
| Targeted account | `MSSQLService` |
| File | `C:\Users\alonzo.spire\Downloads\powerview.ps1` |
| File | `C:\Users\alonzo.spire\Downloads\Rubeus.exe` |

## MITRE ATT&CK

| Technique | ID | Evidence |
|---|---|---|
| PowerShell | T1059.001 | PowerView executed |
| Domain Account Discovery | T1087.002 | Enumeration with PowerView |
| Kerberoasting | T1558.003 | Rubeus and the RC4 ticket for `MSSQLService` |

## Conclusions

1. **The Kerberoasting is confirmed.** The attacker obtained a ticket that can be cracked offline.
2. **The `MSSQLService` account must be considered compromised**, since its password could already be known.
3. **`alonzo.spire` was already compromised** before the attack, because the attacker used that session to run the tools.

### Recommendations

- Change the `MSSQLService` password to a long, random one, or replace it with a **gMSA** (Group Managed Service Account), whose password Windows rotates automatically.
- Disable RC4 for Kerberos where possible, so tickets can only be issued with AES.
- Alert on event 4769 with encryption type `0x17` (RC4) for accounts that do not end in `$`.
- Investigate how `alonzo.spire` was compromised.

### Open question

The domain controller log also contains **177 event 4771 records** (Kerberos pre-authentication failures) in only 16 minutes. No question of this Sherlock used them, but such a volume deserves its own investigation.

## Lessons learned

- **Correlate across machines.** The IP on the domain controller led to the workstation, and the timestamps from three sources matched.
- **The file's date is not the event's date.** Prefetch file timestamps reflected the analysis VM, while the real execution time was inside the file.
- **Windows forensic tools.** EvtxECmd, PECmd and Timeline Explorer handle Windows artifacts more reliably than generic parsers.
- **Handle evidence carefully.** Evidence should never be stored in a cloud-synced folder.

![Sherlock solved](img/10-solved.png)
