---
title: "SQ4: Hand-Me-Down Windows Process Privilege Escalation"
description: "Analyse a crash dump and Windows service behaviour, inspect process handles and explain the route to SYSTEM privileges from a standard account."
permalink: /side-quests/sq4-hand-me-down/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "Cypher Creek"
  - "SideQuest"
  - "Windows Security"
---

# SQ4: Hand-Me-Down Windows Process Privilege Escalation

## Learning focus

This walkthrough separates crash-dump discovery from Windows service behaviour and unsafe process-handle inheritance. The accepted SYSTEM result is tied to the lab's debug and privilege mechanism rather than licence-key recovery alone.

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026 — Cypher Creek SideQuests  
**Category:** Windows Reverse Engineering  
**Difficulty:** Medium  
**Room Points:** 60  
**Status:** Completed — 100%  
**Target:** `TBL-JUMP-01`  
**Access:** RDP — standard Windows user  
**Primary Focus:** Crash dump analysis, Windows service investigation, process handles, and privilege escalation.

---

## 1. Overview

In SQ4 — Hand-Me-Down, Sheriff Hashley asks us to investigate a Windows jumpbox previously maintained by an external contractor.

The contractor installed a device-health monitoring application called **Timberline Device Health**. After the contract ended, the District discovered suspicious irregularities on the machine.

The challenge provides access through a standard, non-administrator account. The objective is to investigate the monitoring agent, recover its licence key, understand its behaviour, and identify a route to SYSTEM privileges.

The room focuses on an important Windows security concept: **a privileged process can accidentally pass its own powerful process handle to a less-privileged child process.**

## 2. Objectives

- Log in to `TBL-JUMP-01` using the recovered standard account.
- Recover the monitoring agent's licence key.
- Investigate what the monitoring agent actually does.
- Identify the security weakness in its debug/support functionality.
- Obtain SYSTEM-level access.
- Recover the root flag.

## 3. Lab Environment

**Account supplied by TryHackMe:**

```text
Username: testuser
Password: Provided in the room
Target: MACHINE_IP
```

The target is isolated. The room provides Windows debugging and administration tools, including:

- WinDbg
- Sysinternals
- System Informer
- RDP

## 4. Investigation and Methodology

### Step 1 — Initial Access and Enumeration

Connect to the target through the in-browser machine or RDP using the credentials supplied by TryHackMe.

Start with basic system enumeration:

```powershell
whoami
hostname
whoami /groups
systeminfo
```

Important checks:

- Confirm the current account.
- Identify the hostname.
- Review group membership.
- Determine whether the current account has administrator privileges.
- Identify the Windows version.

The supplied account is a standard user, so the investigation must rely on local discovery and the evidence left by the contractor.

### Step 2 — Locate the Monitoring Agent

The application is installed under:

```text
C:\Program Files\Timberline Systems\Device Health\
```

Its associated data is stored under:

```text
C:\ProgramData\Timberline Systems\Device Health\
```

The investigation focuses on three directories:

```text
C:\ProgramData\Timberline Systems\Device Health\
│
├── crashdumps\
├── logs\
└── core\
```

The crash-dump directory contains an important artifact:

```text
svchost.exe.4392.dmp
```

The process ID and dump filename may vary between lab instances.

### Step 3 — Recover the Licence Key from the Crash Dump

The monitoring service runs inside a Windows service-host process.

A previous crash left behind a dump of that process. The dump contains information from the process's memory, including its environment variables.

The relevant environment variable is:

```text
TDHA_LICENCE_KEY
```

On an analysis machine with Sysinternals Strings or GNU strings:

```bash
strings -el svchost.exe.4392.dmp | grep -i "TDHA_LICENCE_KEY"
```

The `-el` option extracts UTF-16 little-endian strings.

An alternative PowerShell approach, useful when the string begins at an odd byte offset:

```powershell
$dump = "C:\ProgramData\Timberline Systems\Device Health\crashdumps\svchost.exe.4392.dmp"

$bytes = [System.IO.File]::ReadAllBytes($dump)

$content = [System.Text.Encoding]::Unicode.GetString(
    $bytes,
    1,
    $bytes.Length - 1
)

[regex]::Match($content, 'THM\{[^}]+\}').Value
```

The important lesson is that crash dumps can expose sensitive information that was present in a process's memory.

### Step 4 — Identify the Windows Service

The monitoring agent is associated with a service named:

```text
TimberlineDHS
```

Enumerate the service:

```powershell
Get-CimInstance Win32_Service |
    Where-Object { $_.Name -eq "TimberlineDHS" } |
    Format-List Name, State, StartName, ProcessId, PathName
```

The key finding is that the service runs as:

```text
LocalSystem
```

It is hosted by `svchost.exe` and uses the Timberline service components, including:

```text
TimberlineHealthCore.dll
TimberlineHealthTray.exe
TimberlineHealthExt.dll
```

This is important because the service operates with much higher privileges than the standard user account.

### Step 5 — Understand the Agent's Behaviour

The monitoring agent uses a service and a tray application.

The service periodically checks the configuration and active Windows session. It can launch the tray application in the interactive user's session.

Important Windows APIs involved include:

```text
WTSEnumerateSessions
WTSQueryUserToken
CreateProcessAsUserW
```

The investigation reveals that the service checks for a debug marker:

```text
C:\ProgramData\Timberline Systems\Device Health\logs\TDHADEBUG.log
```

The presence of this file activates the support/debug path.

The tray application is then relaunched with:

```text
/debug
```

The critical security problem is not simply that debug mode exists. It is how the privileged service creates the child process and handles inherited process handles.

### Step 6 — Investigate Directory Permissions

Inspect the permissions on the application directories:

```powershell
icacls "C:\ProgramData\Timberline Systems\Device Health\logs"

icacls "C:\ProgramData\Timberline Systems\Device Health\crashdumps"

icacls "C:\ProgramData\Timberline Systems\Device Health\core"
```

The important findings are:

- Standard users can read the crash dump.
- Standard users can create files in the logs directory.
- The core directory is readable but not writable by ordinary users.

This creates two security problems:

1. Sensitive process memory is exposed to a low-privilege user.
2. A low-privilege user can influence a privileged service's debug behaviour.

### Step 7 — Understand the Debug Switch

The debug switch is based on the existence of a file.

The marker path is:

```text
C:\ProgramData\Timberline Systems\Device Health\logs\TDHADEBUG.log
```

A reference command for creating the marker is:

```powershell
New-Item `
  "C:\ProgramData\Timberline Systems\Device Health\logs\TDHADEBUG.log" `
  -ItemType File `
  -Force
```

The service detects the marker and relaunches the tray application in support/debug mode.

The resulting process command line contains:

```text
TimberlineHealthTray.exe /debug
```

A useful way to inspect the process is:

```powershell
Get-CimInstance Win32_Process |
    Where-Object { $_.Name -eq "TimberlineHealthTray.exe" } |
    Select-Object ProcessId, SessionId, CommandLine
```

### Step 8 — Investigate Process Handles

This is the most important part of the challenge.

When the SYSTEM service launches the debug tray, it inadvertently passes an inheritable handle to its own process.

The tray runs as the ordinary user, but it receives a handle with powerful access to the SYSTEM service process.

Use System Informer to investigate:

1. Locate `TimberlineHealthTray.exe`.
2. Inspect its process properties.
3. Open the Handles view.
4. Show unnamed handles if necessary.
5. Inspect handles of type `Process`.
6. Look for a handle referring to the service-host process.

The critical finding is:

```text
Low-privilege tray process
        |
        v
Inherited process handle
        |
        v
SYSTEM service process (svchost.exe)
```

The standard user does not need to become an administrator through a conventional password or token privilege. The application has already passed a powerful process capability to the user's process.

### Step 9 — Understand the Privilege Escalation

The underlying weakness is **unsafe Windows handle inheritance**.

The general investigation and escalation concepts include:

- Inspecting the system handle table.
- Finding the inherited process handle.
- Using `DuplicateHandle` to duplicate the handle.
- Identifying the SYSTEM service process.
- Using the powerful handle for privileged process operations.

Relevant Windows APIs and concepts:

```text
NtQuerySystemInformation
DuplicateHandle
GetProcessId
PROCESS_DUP_HANDLE
PROCESS_ALL_ACCESS
```

Published solution approaches demonstrate how the leaked handle can be used for privileged process execution, including remote-thread execution or parent-process-based process creation.

The important security concept is that the child process is running as the normal user, but the inherited handle gives it access to a privileged process.

### Step 10 — Verify SYSTEM Access and Retrieve the Root Flag

The proof of successful escalation is:

```text
nt authority\system
```

Once SYSTEM-level access has been obtained, the root flag can be read from the Administrator's desktop:

```text
C:\Users\Administrator\Desktop\flag.txt
```

The room is completed after submitting both accepted flags.

---

## 5. Accepted Flags

<details>
<summary>Show the user flag — licence key</summary>

```text
THM{cr4sh_dump5_n3v3r_f0rg3t}
```

</details>

<details>
<summary>Show the root flag</summary>

```text
THM{4_d00r_k3pt_0p3n_f0r_y}
```

</details>

## 6. Important Tools

| Tool | Purpose |
|---|---|
| RDP | Connect to the Windows jumpbox |
| PowerShell | Windows enumeration and investigation |
| WinDbg | Crash dump analysis |
| Sysinternals Strings | Extract strings from memory dumps |
| System Informer | Inspect processes and handles |
| Process Explorer | Inspect Windows processes |
| Windows APIs | Understand process and handle behaviour |

## 7. Key Technical Concepts Learned

### Crash Dump Analysis

A crash dump can preserve sensitive process memory, including environment variables and application secrets.

### Windows Service Security

A service running as LocalSystem has substantially more privileges than a standard user.

### Debug Mode Abuse

A debug switch becomes dangerous when an ordinary user can activate privileged functionality.

### Handle Inheritance

Windows process handles represent capabilities. Accidentally inheriting a privileged handle can expose access to a SYSTEM process.

### DuplicateHandle

This API can duplicate a handle from another process when the required permissions are available.

### Least Privilege

Privileged services should not expose unnecessary access to processes running under less-privileged users.

## 8. SOC Analyst / Blue Team Relevance

This challenge is directly relevant to Windows endpoint investigation and privilege-escalation detection.

A SOC Analyst should investigate:

- Unexpected crash dumps in application data directories.
- Memory dumps readable by ordinary users.
- Secrets exposed in process memory or environment variables.
- User-created files that change privileged service behaviour.
- Unexpected debug-mode process launches.
- Unusual process-handle access.
- Suspicious use of process manipulation APIs.
- Unexpected child processes associated with privileged services.
- Applications that inherit handles without restricting the handle list.

### Defensive Recommendations

1. Restrict crash dump access to SYSTEM and authorized administrators.
2. Avoid passing secrets through environment variables where possible.
3. Protect service configuration and logging directories with appropriate ACLs.
4. Never allow a standard user to activate a privileged debugging path.
5. Disable handle inheritance unless required.
6. Use explicit handle allowlists when creating child processes.
7. Apply least-privilege access rights to process handles.
8. Monitor suspicious process and file activity using endpoint security telemetry.

### Potential Detection Ideas

| Activity | Investigation |
|---|---|
| Unexpected `.dmp` file | Check its owner, ACLs and contents |
| New `TDHADEBUG.log` file | Identify the creator and timeline |
| Tray launches with `/debug` | Verify the parent process and user |
| Unusual process handle access | Inspect source and target processes |
| Unexpected remote process activity | Investigate the process tree and API usage |

Useful Windows telemetry includes process creation, file creation, and process-access events where those sources are configured. Correlate events with the service account, process tree, command line, and file timeline rather than treating one event as proof of compromise.

## 9. Lessons Learned

- A crash dump can reveal information that should never have been exposed.
- A service running as SYSTEM must be treated as a security boundary.
- Debug functionality can become a privilege-escalation path.
- File permissions are an important part of Windows security.
- Process handles should be treated as security-sensitive capabilities.
- Inherited handles can create unexpected privilege boundaries.
- Reverse engineering helps explain the actual behaviour of unfamiliar software.
- Good investigation depends on connecting evidence across files, processes, permissions and Windows APIs.

## 10. Completion Record

| Item | Result |
|---|---|
| Room | SQ4 — Hand-Me-Down |
| Category | Windows Reverse Engineering |
| Difficulty | Medium |
| Room progress | 100% |
| User flag | Accepted |
| Root flag | Accepted |
| XP shown | +52 XP |
| Bonus XP shown | +12 XP |
| Final status | Completed |

## 11. Screenshot Evidence

Add your own TryHackMe screenshots here:

```text
screenshots/
├── sq4-room-completed.png
├── sq4-crash-dump.png
├── sq4-service-enumeration.png
├── sq4-debug-mode.png
├── sq4-process-handles.png
└── sq4-system-proof.png
```

The room-completion screenshot confirms the final 100% completion. Add the other screenshots only when you have captured the corresponding evidence.

## 12. References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/)
- [SQ4 — Hand-Me-Down walkthrough: crash dump and handle inheritance](https://j0k34.medium.com/sq4-hand-me-down-walkthrough-37443a238c3f)
- [SQ4 — Hand-Me-Down technical walkthrough](https://tejapunna.in/blog/tryhackme-aoc-2026-side-quest-4-hand-me-down-walkthrough)

---

**Author:** Arpit Kumar  
**Focus:** Cybersecurity | Windows Security | Blue Team | SOC Analyst L1

*Learning by doing. Investigating evidence. Building practical Blue Team skills.*

---

## Related write-ups

[Cypher Creek SideQuest index](../../index.md) · [Previous SideQuest: SQ3](../sq3-doctors-orders/index.md) · [Day 24 final showdown](../../day-24/index.md) · [Next SideQuest: SQ5](../sq5-silent-night/index.md)
