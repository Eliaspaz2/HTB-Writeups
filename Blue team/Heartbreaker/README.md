# Heartbreaker: Phishing to Data Exfiltration (DFIR)

🌎 **English** | [Español](README.es.md)

Writeup of the Hack The Box Sherlock **Heartbreaker** (Blue Team / DFIR).

| | |
|---|---|
| **Platform** | Hack The Box, Sherlocks |
| **Difficulty** | Medium |
| **Category** | DFIR |
| **Solved** | December 18, 2026 (14 of 14 questions) |
| **Evidence** | Triage of the Windows workstation `wb-ws-01` (user folders, registry, event logs, Prefetch, `$MFT`) |

> ⚠️ This document contains all the answers. Malicious URLs are defanged (`hxxp`) and the leaked credentials are masked.

## Case summary

The customer was alerted that data from its database was allegedly being sold on a darknet market. The investigation started from an email received by the employee `ash.williams`.

The analysis showed that:

1. Ash received a phishing email from an **anonymous sender** with a link to a fake "membership card".
2. The file was an **executable disguised as an image** (`.tiff.exe`). When she ran it, it acted automatically and in under 3 minutes:
   - ran **domain reconnaissance** with legitimate Windows tools,
   - downloaded **WinSCP** from a third-party site and hid it in a folder named like an IT support folder,
   - **collected 26 files** (corporate documents, her full mailbox and the reconnaissance output), compressed them and **exfiltrated** them with WinSCP,
   - **forwarded itself** from Ash's account to **58 contacts** using blind carbon copy.
3. Ash's mailbox also held a **draft with AWS credentials in plain text**, which the attacker obtained.

## Tools

| Tool | Purpose |
|---|---|
| `readpst` (pst-utils) | Extract emails from the Outlook `.ost` file |
| `sccainfo` (libscca) | Parse Windows 10 Prefetch files |
| `sqlite3` | Query browser history databases |
| `python-evtx` | Convert `.evtx` logs to XML |
| **Chainsaw** | Search event logs quickly and reliably |
| `grep`, `strings`, `find` | Search and filter |

## Methodology

An email-based incident almost always follows the same chain. Each link leaves a trace in a different place, and that decided where to look:

| Stage | Question | Where it is recorded |
|---|---|---|
| 1. Delivery | Which email, from whom, with what link? | Outlook mailbox (`.ost`) |
| 2. Execution | Was it run? When? | Prefetch, Sysmon event 1 |
| 3. Actions | What did it do? | Prefetch, Sysmon, browser history, registry |
| 4. Exfiltration | What was taken and how? | Sysmon events 1 and 11 |

Results from my own tools were always written **outside the evidence folder**, so original evidence and generated files were never mixed.

---

## Analysis

### 1. Phishing sender

Outlook keeps an offline copy of the mailbox in an `.ost` file.

```bash
find wb-ws-01/C -iname "*.ost" -o -iname "*.pst"
readpst -e -o correo/ "wb-ws-01/C/Users/ash.williams/AppData/Local/Microsoft/Outlook/ashwilliams012100@gmail.com.ost"
grep -rhiE "^(From|Subject|Date):" correo/
```

![Location of the .ost file](img/01-ost-location.png)

![Email senders](img/02-senders.png)

After discarding system messages (`MAILER-DAEMON`), Ash's own messages and her coworkers, one sender stood out: no real name ("It's Me"), an external privacy-focused provider and a vague subject.

**Answer:** `ImSecretlyYours@proton.me`

### 2. URL hosting the malicious binary

```bash
grep -oiE "https?://[^\" <>]+" "correo/ashwilliams012100@gmail.com.ost/Inbox/5.eml" | sort -u
```

![Phishing URL](img/03-phishing-url.png)

**Answer:** `hxxp://44.206.187.144:9000/Superstar_MemberCard.tiff.exe`

Two red flags: a **bare IP with an unusual port** instead of a domain, and a **double extension**. Windows hides known extensions by default, so the victim sees `Superstar_MemberCard.tiff` and assumes it is an image.

### 3 & 4. AWS credentials

AWS Access Key IDs always start with `AKIA` followed by 16 characters, so the whole evidence was searched for that pattern:

```bash
grep -rlaE "AKIA[0-9A-Z]{16}" wb-ws-01/ correo/
```

The keys were in a **draft email** (`Drafts/2.eml`).

- **File type:** `.ost`. The `.eml` files were created by `readpst` during the analysis and did not exist on the workstation. The attacker had access to the Outlook mailbox file.
- **Credentials:** `AKIA52GPOBQCK73P2PXL:OFqG/****************************` (masked).

### 5. When the binary was executed

Prefetch is created only when a program runs, and stores up to its last 8 run times.

```bash
sccainfo "wb-ws-01/C/Windows/prefetch/SUPERSTAR_MEMBERCARD.TIFF.EXE-C2488B05.pf"
```

![Prefetch of the malware](img/04-prefetch-execution.png)

**Answer:** `2024-03-13 10:45:02` UTC (run count: 1)

The `.pf` file itself was written at 10:45:12, because Windows writes Prefetch about 10 seconds after a program starts. The exact time is the one stored inside the file.

### 6. Searches after the execution

Sysmon showed that the victim used Firefox. Its history is a SQLite database. The file was copied before opening it, because SQLite may write auxiliary files.

```bash
sqlite3 navegador/firefox_places.db "SELECT datetime(v.visit_date/1000000,'unixepoch'), p.url FROM moz_historyvisits v JOIN moz_places p ON v.place_id=p.id WHERE p.url LIKE '%q=%' ORDER BY v.visit_date;"
```

![Firefox searches](img/05-firefox-searches.png)

**Answer:** `Superstar cafe membership` (10:46:17 UTC)

The rest of the history shows what the victim was thinking: the program showed nothing, so she searched for the card, its fee and the brand, and by 10:49 she was searching how to check whether the card was authentic. Meanwhile, the malware was working in the background.

### 7 & 8. Mass mailing to contacts

If the malware used Ash's account, the message must be in her **Sent** folder.

```bash
grep -rl "Fingers crossed" correo/ | sort -u
grep -E "^(From|To|Cc|Bcc|Date):" "correo/ashwilliams012100@gmail.com.ost/[Gmail]/Sent Mail/6.eml"
```

![Sent email headers](img/06-sent-mail-headers.png)

- **Time:** `18:47:51 +0800` minus 8 hours = **`2024-03-13 10:47:51` UTC**, 2 minutes and 49 seconds after the execution.
- **Recipients:** sent **to Ash herself**, with the real list in **Bcc**, so no recipient can see the others.

```bash
sed -n '/^Bcc:/,/^[A-Z][a-zA-Z-]*:/p' "correo/.../Sent Mail/6.eml" | grep -oiE '[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]+' | grep -vi "ashwilliams" | sort -u | wc -l
```

![Recipient count](img/07-recipient-count.png)

**Answer:** `58` recipients. Third-party addresses are hidden in the screenshot.

### 9. Legitimate program used to query the domain controller

Instead of guessing from about 200 Prefetch files, I filtered by the attack window:

```bash
find wb-ws-01/C/Windows/prefetch -newermt "2024-03-13 10:45:00" ! -newermt "2024-03-13 11:30:00" -printf "%TY-%Tm-%Td %TH:%TM:%TS  %f\n" | sort
```

![Programs run after the execution](img/08-prefetch-window.png)

Grouping the results by purpose (Windows background noise, Defender, the malware, reconnaissance, file transfer, email) left three reconnaissance tools: `wmic` (local system), `gpresult` (Group Policy) and `nltest` (NetLogon, the service that locates domain controllers).

**Answer:** `nltest.exe`

### 10. Domain used to download the exfiltration tool

Sysmon event 22 records DNS queries along with the process that made them.

```bash
chainsaw search "softradar" wb-ws-01/C/Windows/System32/winevt/logs/Microsoft-Windows-Sysmon%4Operational.evtx
```

![Sysmon DNS query](img/10-sysmon-dns.png)

**Answer:** `us.softradar.com`, queried by the malware at 10:45:20 UTC. It is a third-party software site, so the download does not reach the official WinSCP domain.

### 11 & 12. Hidden folder and MITRE technique

WinSCP stores its settings in the user registry, so its path appeared in `NTUSER.DAT`:

```bash
strings -a -el wb-ws-01/C/Users/ash.williams/NTUSER.DAT | grep -i "winscp" | sort -u
```

![WinSCP path](img/09-winscp-path.png)

- **Folder:** `HelpDesk-Tools`, in `C:\Users\Public`, which any user can write to. The name makes it look like an IT support folder.
- **Technique:** `Masquerading` (T1036.005, Match Legitimate Name or Location).

### 13. Files collected for exfiltration

Sysmon event 11 records file creation with the process responsible, so I listed every file touched by the malware:

```bash
chainsaw search "Superstar_MemberCard" wb-ws-01/C/Windows/System32/winevt/logs/Microsoft-Windows-Sysmon%4Operational.evtx 2>/dev/null | grep "TargetFilename" | sort -u
```

![Staging folder](img/11-staging-files.png)

The malware used `C:\Users\Public\Public Files` as a **staging** folder. Its contents included:

- corporate documents (policies, architecture, server inventory),
- the **full mailbox** (`.ost`), which contained the AWS keys,
- `Contacts.csv`, the list used for the mass mailing,
- the saved **reconnaissance output**: `DCinfo.txt`, `GPinfo.txt`, `AVinfo.txt`, `localusers.txt`, `Shareinfo.txt`, `UserProcesses.txt`.

Excluding the folder itself and the two archives (`WB-WS-01.zip` with the collected data and `WinSCP.zip`):

```bash
... | grep "Public Files\\\\" | grep -v "\.zip" | wc -l
```

**Answer:** `26`

### 14. Exfiltration command

Sysmon event 1 records the full command line of every new process.

```bash
chainsaw search "WinSCP.com" wb-ws-01/C/Windows/System32/winevt/logs/Microsoft-Windows-Sysmon%4Operational.evtx 2>/dev/null | grep -E "EventID|UtcTime|CommandLine"
```

![Exfiltration command](img/12-exfil-command.png)

**Answer:**

```
"C:\Users\Public\HelpDesk-Tools\WinSCP.com" /script="C:\Users\Public\HelpDesk-Tools\maintenanceScript.txt"
```

`WinSCP.com` is the console version of WinSCP, meant for automation. The instructions (server and files to upload) were in a script with an innocent-looking name. The `ParentCommandLine` field proves that the malware launched it.

---

## Timeline (UTC)

| Date and time | Event | Source |
|---|---|---|
| 2024-03-13 08:37:12 | Phishing email received | `.ost` |
| 10:45:02 | Ash runs `Superstar_MemberCard.tiff.exe` | Prefetch |
| ≈10:45:07 – 10:45:18 | Reconnaissance: `nltest`, `wmic`, `gpresult` | Prefetch |
| 10:45:20 | DNS query to `us.softradar.com` | Sysmon 22 |
| 10:45:25 | `HelpDesk-Tools` created and WinSCP extracted | Sysmon 11 |
| 10:45:25 | `maintenanceScript.txt` written and exfiltration launched | Sysmon 11 and 1 |
| 10:46:17 – 10:49:59 | Victim searches for the "membership card" | Firefox history |
| 10:47:51 | Malware emails itself to 58 contacts | `.ost` (Sent) |

## Indicators of Compromise (IoCs)

| Type | Value |
|---|---|
| Sender | `ImSecretlyYours@proton.me` |
| URL | `hxxp://44.206.187.144:9000/Superstar_MemberCard.tiff.exe` |
| IP | `44.206.187[.]144` |
| Domain | `us.softradar[.]com` |
| File | `Superstar_MemberCard.tiff.exe` |
| Folder | `C:\Users\Public\HelpDesk-Tools` |
| Folder | `C:\Users\Public\Public Files` |
| File | `C:\Users\Public\HelpDesk-Tools\maintenanceScript.txt` |
| File | `C:\Users\Public\Public Files\WB-WS-01.zip` |

## MITRE ATT&CK

| Technique | ID | Evidence |
|---|---|---|
| Spearphishing Link | T1566.002 | Email with a link to the binary |
| User Execution: Malicious File | T1204.002 | Ash ran the file |
| Double File Extension | T1036.007 | `.tiff.exe` |
| Match Legitimate Name or Location | T1036.005 | `HelpDesk-Tools` |
| Remote System Discovery | T1018 | `nltest` |
| Group Policy Discovery | T1615 | `gpresult` |
| Windows Management Instrumentation | T1047 | `wmic` |
| Ingress Tool Transfer | T1105 | WinSCP downloaded from `us.softradar.com` |
| Credentials In Files | T1552.001 | AWS keys in an email draft |
| Local Data Staging | T1074.001 | `Public Files` |
| Archive Collected Data | T1560 | `WB-WS-01.zip` |
| Exfiltration Over Alternative Protocol | T1048 | WinSCP with a script |
| Internal Spearphishing | T1534 | Mass mailing from the victim's account |

## Conclusions

1. **The breach is confirmed.** The attacker exfiltrated corporate documents, the full mailbox and valid AWS credentials.
2. **The attack was fully automated.** Every step happened within 3 minutes of execution.
3. **The impact goes beyond this workstation:** 58 contacts received the malware from a trusted account, and the AWS keys allow access to cloud resources.

### Recommendations

- Revoke and rotate the AWS keys immediately, and review CloudTrail for their use.
- Warn the 58 recipients and look for the same email in the rest of the organization.
- Block the IoCs and look for `nltest`, `wmic` and `gpresult` executed by unusual parent processes.
- Show file extensions in Windows and block executables from email links.
- Never store credentials in emails or plain-text files. Use a password manager.

## Lessons learned

- **Separate original evidence from tool output.** Answering `.eml` instead of `.ost` would have been wrong.
- **Watch time zones.** Emails used `+0800` and `+0100`, Prefetch and Sysmon use UTC.
- **Do not trust a single tool.** `python-evtx` failed to recover the Sysmon events after 10:25 UTC, which at first suggested that Sysmon had stopped logging. A byte-level search of the original `.evtx` showed that the events were there, and Chainsaw read them correctly.
- **Reread the question when the obvious answer fails.** In question 13, *extracted* meant *exfiltrated*, not *decompressed*.
- **Use time to group evidence.** Files created within the same milliseconds come from the same action.
