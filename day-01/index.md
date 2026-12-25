---
title: "Day 01: Windows Account and Security Log Investigation"
description: "Investigate a Windows workstation through account enumeration, administrator membership and Security log events to identify and disable an unauthorized user account."
permalink: /day-01/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "Windows Security"
  - "Windows Event Logs"
  - "Account Investigation"
---

# Day 01: Windows Account and Security Log Investigation

## Learning focus

This page shows how to turn Windows account, group and Security log evidence into a specific investigation conclusion. The important sequence is account discovery, administrator membership, account creation, successful logons and controlled account disablement.

> **Platform:** TryHackMe  
> **Event:** Advent of Cyber 2026  
> **Difficulty:** Easy  
> **Completion:** 100%  
> **Category:** Windows Security / User Account Investigation

[Open the TryHackMe room](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91) · [Back to all write-ups](../index.md)

---

## Objective

Investigate the Wareville workstation to identify an unauthorized user account by examining local user accounts, administrator group membership, Windows Security Event Logs, successful login activity, and evidence from the Notice Board and Mail. The objective was to identify the imposter and disable their account.

## Lab scope and evidence

This investigation was performed in the TryHackMe lab with Windows Local Users and Groups and Event Viewer. The relevant evidence came from the workstation itself; the Notice Board and Mail were corroborating sources, not substitutes for account and authentication records.

I kept each conclusion tied to the evidence available:

1. Account membership showed that `betti_user` had administrator privileges.
2. Event ID 4720 showed who created the account and when.
3. Event ID 4624 showed successful logons, including a remote logon for `betti_user`.
4. Notice Board and Mail entries helped confirm that Betti was not the employee or intern represented by the real names in the records.

The room's Windows Event Viewer was used for this local lab. The exact logon timestamps and account names are verified lab observations, not examples to repeat in a real environment.

## Investigation Walkthrough

### 1. Enumerating User Accounts

Opened **Local Users and Groups → Users** and identified these accounts:

| Username | Full Name / Description |
|---|---|
| Administrator | Built-in account |
| betti_user | Betti Dangs |
| buzz | Buzz |
| Guest | Built-in account |
| holly | Holly – Town Records |
| McSkidy_Admin | McSkidy – SOC Lead |
| svc_backup | Nightly backup service account |
| vihari | Vihari – IT Lead |

### 2. Checking Administrator Membership

Opened **Local Users and Groups → Groups → Administrators**. The listed members were:

- Administrator
- betti_user
- McSkidy_Admin
- vihari

**Finding:** `betti_user` had administrator privileges and required further investigation.

### 3. Investigating Account Creation — Event ID 4720

Filtered the Security log in Event Viewer using **Event ID 4720**.

| Attribute | Finding |
|---|---|
| Account created | betti_user |
| Created by | Administrator |
| Date | 29/11/2026 |
| Time | 23:47:36 |

Event ID 4720 indicates that a user account was created.

This event establishes account creation, but it does not by itself prove malicious intent. It also needed to be connected to later privileged membership and unexpected authentication activity before the account could be identified as unauthorized.

### 4. Investigating Successful Logins — Event ID 4624

Filtered the Security log using **Event ID 4624** and investigated activity between 30 November at 18:00 and 1 December at 08:00.

| Account | Date and Time | Logon Type |
|---|---|---|
| betti_user | 01/12/2026 03:12:47 | 10 — Remote |
| svc_backup | 01/12/2026 02:00:03 | 5 — Service |
| vihari | 30/11/2026 22:15:31 | 10 — Remote |

**Observations:**

- `betti_user` had an unexpected remote login.
- `svc_backup` had a service login consistent with its backup-service description.
- Vihari required verification through the workstation evidence.

The `4624` logon type matters. Logon type 10 identifies a remote interactive/RDP-style session, whereas type 5 represents a service logon. Correlating the account, time, logon type and workstation context reduces the chance of treating every successful login as suspicious.

### 5. Checking Notice Board and Mail

Reviewed the workstation's Notice Board and Mail. Confirmed:

- Employee of the Month: **Vihari**
- New Intern: **Buzz**

### 6. Disabling the Unauthorized Account

Returned to **Local Users and Groups → Users → betti_user → Properties**. On the General tab:

1. Selected **Account is disabled**.
2. Clicked **Apply**.
3. Confirmed that the account was successfully disabled.

The challenge accepted the action and awarded the completion flag.

## Final Results

| Item | Answer |
|---|---|
| Employee of the Month | Vihari |
| New Intern | Buzz |
| Unauthorized account | betti_user |
| Full name | Betti Dangs |
| Room completion | 100% |

### Completion Flag

```text
THM{b3tt1_d4ngs_l0ck3d_0ut}
```

## Key Concepts Learned

| Event ID | Description |
|---|---|
| 4720 | User account created |
| 4624 | Successful account login |

Other concepts: Windows Local Users and Groups, administrator privileges, Windows Event Viewer, authentication log analysis, remote login investigation, suspicious account detection, and account disabling.

## Key Takeaway

User account enumeration and Windows Security Event Logs can help identify suspicious account activity. Monitoring account creation, administrator membership, and unusual authentication events is an important part of security monitoring and incident response.

### Defensive investigation lesson

In a real incident, a SOC analyst would preserve the relevant Security log, confirm whether account creation was approved, review the initiating account and source, and investigate later activity associated with the same session. Common follow-up checks include privileged-group changes, Event ID 4720/4722, logon events, PowerShell or remote-management activity, and the asset's owner.

Account removal or disabling should be a controlled response. The analyst would first confirm that no approved process depends on the account, then record the action and review the account for persistence or follow-on activity.

## References

- [Microsoft — 4720(S): A user account was created](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4720)
- [Microsoft — 4624(S): An account was successfully logged on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)
- [Microsoft — Local Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-principals)

---

**Advent of Cyber 2026 progress: 2/24 completed.**  
[Back to the project homepage](../index.md)

---

## Related write-ups

[Advent of Cyber homepage](../index.md) · [Day 02 write-up](../day-02/index.md)
