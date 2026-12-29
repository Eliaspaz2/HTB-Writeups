# Jinkies: Source Code Theft Through a Shared Folder

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Hack%20The%20Box-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black" alt="Platform: Hack The Box">
  <img src="https://img.shields.io/badge/Difficulty-Medium-FFA500?style=for-the-badge" alt="Difficulty: Medium">
  <img src="https://img.shields.io/badge/Category-Windows%20Forensics-007EC6?style=for-the-badge" alt="Category: Windows Forensics">
  <img src="https://img.shields.io/badge/Focus-DFIR-E05D44?style=for-the-badge" alt="Focus: DFIR">
</p>

🌎 **English** | [Español](README.es.md)

Writeup of the Hack The Box Sherlock **Jinkies** (Blue Team / DFIR).

| | |
|---|---|
| **Platform** | Hack The Box, Sherlocks |
| **Difficulty** | Medium |
| **Status** | Retired |
| **Solved** | December 29, 2026 (10 of 10 questions) |
| **Evidence** | KAPE triage of a Windows computer (disk artifacts and live response) |
| **Analysis environment** | Windows 10 VM |

> ⚠️ This document contains all the answers. The people, companies and passwords belong to the lab scenario.

## Case summary

The CEO of a startup heard that the company's intellectual property was being used elsewhere. One of the developers, Velma, said that she might have shared her Documents folder by accident, and that she was away from her computer on October 6, 2023.

The evidence shows a chain of small mistakes:

1. Velma's **Documents** folder was shared on the network, and so was **`C:\Users`**.
2. Documents contained a database backup with **216 credentials in plain text**.
3. Velma used the **same password** for that website and for Windows.
4. Someone logged on to her account through **Remote Desktop**, opened a company script, and left a mocking note. The browser history points to **`pastes.io`** as the likely place where the code was uploaded.

## Tools

| Tool | Purpose |
|---|---|
| Registry Explorer | Shared folders in the registry |
| EvtxECmd | Windows and Sysmon event logs |
| MFTECmd | File system index (`$MFT`) |
| Timeline Explorer | Filtering and sorting the results |
| PowerShell | Extracting readable text from binary files |
| CyberChef | Calculating the NT hash |

## Methodology

I treated what the user said as a lead and not as a fact, and chose the artifact according to the question:

| Question | Artifact |
|---|---|
| What was exposed? | Registry (`SYSTEM`) and user documents |
| When did they get in, and how? | `Security` log, event 4624 |
| What did they run? | Sysmon, event 1 |
| Where did the file go? | Browser history |
| What did they leave behind? | `$MFT` |

---

## Analysis

### 1. Shared folders

**Why:** sharing a folder is a setting for the whole computer, so it is stored in the `SYSTEM` registry hive.

```
ControlSet001\Services\LanmanServer\Shares
```

![Shared folders](img/01-shared-folders.png)

**Answer:** `C:\Users\Velma\Documents, C:\Users`

Velma only mentioned Documents. The `C:\Users` share could expose much more, depending on its permissions.

### 2 & 3. File with the credentials

**Why:** question 3 asks how many credentials the file contained, so I looked in the shared documents for something that could store many users and passwords.

`bk\bk_db.ibd` stood out: it is a MySQL table inside a login website project, and its name suggests a backup. An `.ibd` file is binary, so I extracted its readable text:

```powershell
$f = (dir -Recurse -Filter bk_db.ibd).FullName
$t = [IO.File]::ReadAllText($f)
[regex]::Matches($t, '[\x20-\x7E]{5,}') | % Value
[regex]::Matches($t, '@gmail\.').Count
```

![Velma's record and number of credentials](img/02-credentials.png)

- **File:** `bk_db.ibd`
- **Credentials:** `216`

I counted email addresses because each person has exactly one. Counting lines would have failed, since short usernames did not appear on their own line.

### 4 & 5. NT hash and password reuse

**Why:** the file had the website password. To know whether it was also the Windows password, I calculated its NT hash and tested it.

![NT hash](img/03-nt-hash.png)

- **NT hash:** `967452709AE89EAEEF4E2C951C3882CE`
- **Same password?** `Yes`

HTB accepted this hash as the one for the user's Windows password, which confirms the reuse.

### 6. First interactive logon

**Why:** event **4624** records successful logons, and its *Logon Type* shows how the person logged on.

```powershell
EvtxECmd.exe -f .\TriageData\C\Windows\System32\winevt\logs\Security.evtx --inc 4624 --csv C:\clases\jinkies --csvf logons.csv
```

![Logons to Velma's account on October 6](img/04-logons.png)

| Time (UTC) | Type | Meaning |
|---|---|---|
| 17:15:56 | 3 (network) | First network logon in the sequence |
| 17:16:09 | 3 (network) | Another network logon |
| **17:17:23** | 3 (network) | Credentials checked before opening the desktop |
| 17:17:24 | 10 (remote) | Remote Desktop session opened |

**Answer:** `2023-10-06 17:17:23`

My first answer was 17:17:24, because Windows classifies type 10 as the remote interactive logon. HTB rejected it and accepted the event from one second earlier, which belongs to the same connection. In a real report I would include both.

Sysmon confirms that the session was remote: `rdpclip`, the Remote Desktop clipboard, started at 17:17:25.

![Start of the remote session](img/05-rdp-session.png)

### 7. First command

**Why:** Sysmon event **1** records every program that runs, with its full command line.

```powershell
EvtxECmd.exe -f .\TriageData\C\Windows\System32\winevt\logs\Microsoft-Windows-Sysmon%4Operational.evtx --inc 1 --csv C:\clases\jinkies --csvf sysmon.csv
```

![First command](img/06-first-command.png)

**Answer:** `whoami`

The console was opened 20 seconds after the logon.

### 8. File opened in VS Code

**Why:** when a file is opened with a program, its path usually appears in the command line. I filtered the same table by `Code.exe`.

![File opened in VS Code](img/07-vscode-file.png)

**Answer:** `Version-1.0.1 - TERMINAL LOGIN.py`

It was opened at 17:18:26, about a minute after the logon. The folder is called `official guru terminal aws script`, which suggests that it was company code.

### 9. Exfiltration site

**Why:** the question says that a browser was opened next, so I searched the browser history for anything shaped like a web address.

```powershell
$u = dir -Recurse -File -Filter History | % { [IO.File]::ReadAllText($_.FullName) }
[regex]::Matches($u, 'https?://[\w.-]+') | % Value | sort -Unique
```

![Browser history](img/08-browser-history.png)

**Answer:** `pastes.io`

Most of the other sites were software downloads. `pastes.io` is used to paste text and share it with a link, which makes it possible to leak code without transferring a file.

### 10. Attacker's handle

**Why:** I first expected to find it on `pastes.io`, but a public writeup pointed me to the `$MFT`. It is the index of every file on the disk, and very small files are stored **inside the index itself**.

```powershell
MFTECmd.exe -f '.\TriageData\C\$MFT' --csv C:\clases\jinkies --csvf mft.csv --dr
```

I filtered `.txt` files created on October 6 inside Velma's profile:

![learn.txt in the MFT](img/09-learn-txt.png)

`learn.txt` was only 55 bytes and had been created on its own at 17:23:46, during the attacker's session. The `--dr` option had extracted its content:

![Attacker's note](img/10-attacker-note.png)

**Answer:** `pwnmaster12`

The note tells the victim to check her drives, which fits the shared folders from question 1.

---

## Timeline (UTC)

| Date and time | Event | Source |
|---|---|---|
| 2023-10-06 17:15:56 | First network logon in the sequence | `Security` (4624) |
| 2023-10-06 17:17:23 | Remote Desktop credentials accepted | `Security` (4624) |
| 2023-10-06 17:17:24 | Remote Desktop session opened | `Security` (4624) |
| 2023-10-06 17:17:45 | `whoami` executed | Sysmon (1) |
| 2023-10-06 17:18:26 | Company script opened in VS Code | Sysmon (1) |
| Exact time not verified | Visit to `pastes.io` | Browser history |
| 2023-10-06 17:23:46 | `learn.txt` created | `$MFT` |

## Indicators

| Type | Value |
|---|---|
| Handle | `pwnmaster12` |
| File | `learn.txt` (55 bytes) |
| Site | `pastes[.]io` |
| Compromised account | `Velma` |

`pastes.io` is a legitimate service. A visit is only suspicious in context.

## MITRE ATT&CK

| Technique | ID | Evidence |
|---|---|---|
| Unsecured Credentials: Credentials In Files | T1552.001 | Plain text passwords in `bk_db.ibd` |
| Valid Accounts | T1078 | Logon with Velma's account |
| Remote Services: Remote Desktop Protocol | T1021.001 | Logon type 10 and `rdpclip` |
| System Owner/User Discovery | T1033 | `whoami` |
| Exfiltration Over Web Service: Exfiltration to Text Storage Sites | T1567.003 | `pastes.io` in the history (likely) |

## Conclusions

1. **The user's version was true but incomplete.** She had shared Documents, but also `C:\Users`.
2. **No exploit was found or needed to explain the case.** A shared folder, a backup and a reused password are enough.
3. **The breach goes beyond Velma.** The 216 credentials in the file must be considered exposed.

### Limitations

- **I did not verify when `pastes.io` was visited** or recover the published text. HTB itself describes it as the *likely* destination.
- **I did not check the source IP address** of the logons, so the network logons are linked to the attacker by their timing.
- **There is no direct proof that `bk_db.ibd` was opened over the network.** It follows from the shares, the reused password and the questions.
- **There were other keyboard logons (type 2) on October 6**, even though the user said she was away. I did not determine who made them.
- **I consulted public writeups** for the time in question 6, the use of Sysmon in question 7 and the `$MFT` in question 10: [mwalkowski](https://mwalkowski.com/post/sherlock-jinkies/), [TwentySeV](https://hackmd.io/@TwentySeV/H1OgG0E2bl). I then checked each point in the evidence.

### Recommendations

- Stop sharing `C:\Users` and Documents, and review the shares on every computer.
- Change Velma's password and notify the other people in the database so they can change theirs.
- Never store passwords in plain text: use a salted hash such as bcrypt or Argon2.
- Do not keep backups with real data in personal folders.
- Restrict Remote Desktop to a VPN and require multi-factor authentication.
- Create alerts for `whoami` on regular users' computers and for visits to text-sharing sites.
- Ask `pastes.io` to take down the content if it is found.

## Lessons learned

- **What the victim says is a lead, not a fact.** Checking it revealed a second share that she had not mentioned.
- **Before trusting an empty result, check the file and the date.** I got zero results twice: once for reading the wrong log and once for filtering by the wrong year.
- **When a time is rejected, look at the events next to it.** One action can leave several records.
- **To count, look for what each record has exactly once.** Here it was the email address.
- **Small files can survive inside the `$MFT`**, even if nobody copied them.

![Sherlock solved](img/11-solved.png)
