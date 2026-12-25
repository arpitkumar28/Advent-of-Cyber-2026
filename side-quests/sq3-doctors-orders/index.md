---
title: "SQ3: Doctors Orders OSINT and DICOM Security"
description: "Trace an OSINT lead into a DICOM environment, investigate command execution and use Linux enumeration and cron wildcard abuse in the lab."
permalink: /side-quests/sq3-doctors-orders/
tags:
  - TryHackMe
  - Advent of Cyber 2026
  - Cypher Creek
  - SideQuest
  - OSINT
  - DICOM
  - Linux
  - Command Injection
  - Privilege Escalation
  - SOC
---

# SQ3: Doctors Orders OSINT and DICOM Security

## Learning focus

The investigation moves from publicly visible OSINT evidence into an authorized DICOM environment, command execution and Linux privilege escalation. Each stage explains what evidence established the next trust boundary.

> Help Sheriff Hashley investigate what is happening to Dr. Will and the Cypher Creek Clinic.

| Challenge Detail | Information |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 — Cypher Creek |
| Room | SQ3: Doctors Orders |
| Category | OSINT + Priv Esc |
| Difficulty | Medium |
| Points | 60 |
| Objectives | 3 |
| Status | Completed — 100% |

## 1. Introduction

In SQ3: Doctors Orders, Sheriff Hashley suspects that somebody is targeting the Cypher Creek Clinic and Dr. Will.

The investigation begins with Open Source Intelligence (OSINT). By examining the attacker's online activity and digital footprint, the objective is to identify the person behind the incident and understand how the clinic's system was compromised.

The challenge then moves into medical imaging infrastructure, Linux command execution, and privilege escalation.

This SideQuest demonstrates how publicly available information can lead to an initial compromise, how insecure application input can expose an operating system, and how misconfigured scheduled tasks can result in root-level access.

## 2. Objectives

The investigation focuses on:

1. Identify the person targeting the clinic using OSINT.
2. Investigate the attacker's online identity and communications.
3. Discover the clinic's medical imaging configuration.
4. Understand how the attacker accessed the clinic's system.
5. Reproduce the initial access in the authorised lab.
6. Retrieve the user flag.
7. Escalate privileges and retrieve the root flag.

## 3. Lab Environment

| Detail | Information |
|---|---|
| Attacker Environment | TryHackMe AttackBox |
| Target Environment | Linux |
| Main Application | Orthanc / DICOM |
| DICOM Service Port | 11112 |
| OSINT Portal | Web application on port 8080 |
| Initial Access Technique | DICOM metadata command injection |
| Initial Service Account | `orthanc` |
| Privilege Escalation | Tar wildcard injection through a root cron job |

The target IP is assigned dynamically when the lab starts.

Set your own target IP:

```bash
export TARGET=<TARGET_IP>
```

Replace `<TARGET_IP>` with the IP shown in your TryHackMe machine panel.

**Note:** Start the Lab Machine as well as the AttackBox before beginning the investigation.

## 4. Phase 1 — OSINT Investigation

### 4.1 Investigating the Clinic Incident

The first stage is to understand who is targeting the clinic.

Rather than immediately attacking the machine, the investigation begins with the information available in Cypher Creek's online environment.

The OSINT portal is hosted on the target's web service:

```text
http://TARGET_IP:8080/
```

Replace `TARGET_IP` with the actual machine address.

The investigation involves examining online profiles, usernames, posts, and communications to identify suspicious activity.

### 4.2 Identifying the Attacker

The investigation leads to an online identity associated with the username:

```text
RidgeRunner_84
```

The profile provides additional information that can be correlated with other online activity.

The investigation identifies the profile display name:

```text
Ben Dit
```

This demonstrates the importance of correlating usernames, profile details, and publicly available information rather than relying on a single data point.

### 4.3 Investigating Online Communications

The next step is to examine the attacker's activity on the Cypher Creek social platform.

The investigation reveals communications involving Dr. Will.

These messages provide context about the attack and help establish how the attacker may have obtained access to the clinic.

A password discovered through the OSINT investigation is:

<details>
<summary><strong>Reveal OSINT credential clue</strong></summary>

```text
Username: RidgeRunner_84
Password: Cherrypie1991
```

</details>

The investigation also leads to a private message attachment containing medical imaging configuration information.

This information becomes important during the next stage.

**Security lesson:**

Publicly available information can expose details that help attackers conduct targeted attacks. Reusing passwords and revealing personal information online can increase the risk of account compromise.

## 5. Phase 2 — Discovering the DICOM Configuration

### 5.1 Understanding DICOM

DICOM stands for Digital Imaging and Communications in Medicine.

It is a standard used to store, transmit, and manage medical imaging information.

DICOM systems use Application Entity (AE) Titles to identify participating imaging applications.

An AE Title is important when configuring communication between medical imaging systems.

### 5.2 Finding the AE Title

The investigation uses the medical imaging configuration discovered through the OSINT process.

The relevant configuration contains two AE Titles:

| Configuration | Value |
|---|---|
| Local Calling AE Title | `HAYWRD_XR1` |
| Called AE Title | `CCPACS7QK2XM4RT9` |

The challenge asks for the AE Title.

<details>
<summary><strong>Reveal accepted AE Title</strong></summary>

```text
CCPACS7QK2XM4RT9
```

</details>

### 5.3 Why This Information Matters

The AE Title identifies the destination application entity in DICOM communication.

The discovered configuration helps reconstruct how the attacker interacted with the clinic's imaging service.

**Security lesson:**

Medical imaging infrastructure should be configured carefully. Exposing system configuration and allowing unauthorised DICOM communication can create serious security risks.

## 6. Phase 3 — Initial Access Through DICOM Command Injection

### 6.1 Understanding the Vulnerability

The next stage investigates how the attacker gained access to the clinic's Linux system.

The challenge involves a DICOM service running through Orthanc.

The vulnerability occurs when user-controlled DICOM metadata is passed into an operating-system shell command without safe handling.

The affected metadata field is:

| DICOM Tag | Field |
|---|---|
| `(0008,0080)` | Institution Name |

The application processes the metadata in an unsafe way, allowing specially crafted input to be interpreted as shell commands.

This is an example of OS command injection.

### 6.2 Reproducing the Attack

Within the authorised TryHackMe environment, the objective is to submit a crafted DICOM request to the imaging service.

The important investigation points are:

1. Identify the DICOM service and its communication configuration.
2. Use the discovered Called AE Title.
3. Inspect how the service handles incoming DICOM metadata.
4. Investigate the Institution Name field.
5. Verify whether crafted input causes operating-system command execution.

The vulnerable processing path allows command execution in the context of the Orthanc service.

**Initial execution account:**

```text
orthanc
```

### 6.3 Understanding the Initial Foothold

The DICOM service runs with a restricted Linux service account.

Although this is not root access, command execution provides a foothold for further enumeration.

The next objective is to locate the user flag and investigate possible privilege-escalation paths.

**Security lesson:**

Applications should never pass untrusted metadata directly into shell commands. Safer implementations use structured APIs, argument separation, input validation, and restricted service permissions.

## 7. Phase 4 — Linux Enumeration and User Flag

### 7.1 Identifying the Current User

After obtaining command execution, the first step is to identify the execution context.

Useful Linux enumeration commands include:

```bash
whoami
id
hostname
pwd
```

These commands help establish:

- The current account.
- Group membership.
- The target hostname.
- The current working directory.

The initial execution context is the `orthanc` service account.

### 7.2 Exploring the Application Environment

The next stage is to inspect the Orthanc environment and identify accessible directories.

Useful commands include:

```bash
ls -la
find /var/lib/orthanc -maxdepth 3 -type f 2>/dev/null
```

The investigation identifies the user flag in the Orthanc data directory:

```text
/var/lib/orthanc/user.txt
```

### 7.3 Retrieving the User Flag

Read the file from the authorised lab shell:

```bash
cat /var/lib/orthanc/user.txt
```

<details>
<summary><strong>Reveal User Flag</strong></summary>

```text
THM{th1s_institut1on_run5_sh3lls}
```

</details>

**Security lesson:**

Service accounts should have only the permissions required to perform their intended functions. Sensitive files should not be accessible to unrelated application processes.

## 8. Phase 5 — Privilege Escalation to Root

### 8.1 Investigating Scheduled Tasks

After obtaining the user flag, the next objective is to identify how the service account can escalate privileges.

Linux enumeration should include scheduled tasks and cron configurations.

Useful commands:

```bash
ls -la /etc/cron.d/
cat /etc/crontab
```

The investigation identifies a scheduled backup task:

```text
/etc/cron.d/orthanc-backup
```

The task periodically executes:

```text
/opt/cypher-imaging/bin/backup-archive.sh
```

The backup process runs with root privileges.

### 8.2 Inspecting the Backup Script

The backup script operates inside the Orthanc archive directory:

```text
/var/lib/orthanc/archive
```

The important part of the vulnerable backup operation is the use of a wildcard:

```bash
tar czf /var/backups/orthanc-archive.tgz *
```

The archive directory is writable by the lower-privileged Orthanc account.

This creates a dangerous trust relationship:

- A low-privileged user can create files in the archive directory.
- A root-owned scheduled task processes those files.
- The backup command expands the wildcard.
- GNU tar interprets specially named files as command-line options.

This technique is known as **tar wildcard injection**.

### 8.3 Understanding Tar Wildcard Injection

The weakness is not simply that the backup uses `tar`.

The problem is that a privileged script expands an uncontrolled wildcard in a directory writable by a lower-privileged account.

Specially named files can be interpreted as tar options, potentially allowing commands to execute with the privileges of the backup process.

The two important option-like filenames used in this technique are:

```text
--checkpoint=1
--checkpoint-action=exec=sh backup.sh
```

### 8.4 Exploitation Concept

In the authorised lab, the attack relies on creating the specially named files and a script in the writable archive directory.

A simplified illustration of the technique is:

```bash
cd /var/lib/orthanc/archive
```

Create a script that copies the root flag to a location accessible to the current account:

```bash
cat > backup.sh <<'EOF'
#!/bin/sh
cp /root/root.txt /var/lib/orthanc/archive/root_flag.txt
chmod 644 /var/lib/orthanc/archive/root_flag.txt
EOF
```

Create the option-like filenames:

```bash
touch -- '--checkpoint=1'
touch -- '--checkpoint-action=exec=sh backup.sh'
```

The scheduled backup task processes the directory with root privileges.

**Important:** This is a description of the lab's exploitation technique. Exact timing and file-processing behaviour depend on the active machine instance and the backup script. Verify the task and directory permissions in your own lab before relying on the example.

### 8.5 Retrieving the Root Flag

After the privileged backup process has executed the injected command, inspect the resulting file:

```bash
cat /var/lib/orthanc/archive/root_flag.txt
```

<details>
<summary><strong>Reveal Root Flag</strong></summary>

```text
THM{d4shing_thr0ugh_th3_sh3ll}
```

</details>

The final objective is complete: root-level access has been achieved in the lab.

**Security lesson:**

Privileged automation must never process attacker-controlled filenames or execute arbitrary content from directories writable by lower-privileged accounts.

Safer backup scripts should use controlled file lists, restrictive directory permissions, secure argument handling, and carefully reviewed execution privileges.

## 9. All Three Accepted Answers

<details>
<summary><strong>Reveal all SQ3 answers</strong></summary>

| Question | Accepted Answer |
|---|---|
| What is the AE title? | `CCPACS7QK2XM4RT9` |
| What is the user.txt flag? | `THM{th1s_institut1on_run5_sh3lls}` |
| What is the root.txt flag? | `THM{d4shing_thr0ugh_th3_sh3ll}` |

**Result:** All three answers accepted. Room completed — 100%.

</details>

## 10. Complete Attack Chain

The investigation can be summarised as follows:

```text
Start Investigation
        |
        v
Explore Cypher Creek OSINT Portal
        |
        v
Identify RidgeRunner_84
        |
        v
Investigate Online Profiles
        |
        v
Discover Communications with Dr. Will
        |
        v
Recover DICOM Configuration
        |
        v
Identify Called AE Title
        |
        v
Investigate Orthanc DICOM Service
        |
        v
Discover Institution Name Injection
        |
        v
Command Execution as orthanc
        |
        v
Linux Enumeration
        |
        v
Retrieve user.txt
        |
        v
Inspect Cron Configuration
        |
        v
Discover Root Backup Process
        |
        v
Identify Tar Wildcard Injection
        |
        v
Root-Level Command Execution
        |
        v
Retrieve root.txt
```

## 11. Vulnerability Summary

| Vulnerability / Weakness | Location | Impact | Recommended Mitigation |
|---|---|---|---|
| OSINT exposure | Public online profiles and communications | Targeted account compromise | Reduce unnecessary public exposure and protect accounts |
| Password reuse / weak credentials | User account access | Unauthorised account access | Unique passwords and MFA |
| Exposed DICOM configuration | Medical imaging configuration | Infrastructure information disclosure | Restrict access to configuration data |
| OS command injection | DICOM Institution Name processing | Command execution as Orthanc | Avoid shell execution and safely handle metadata |
| Excessive service permissions | Orthanc service account | Increased impact of compromise | Apply least privilege |
| Unsafe wildcard handling | Root backup script | Privilege escalation | Use controlled file lists and safe argument handling |
| Writable privileged task input | Orthanc archive directory | Root command execution | Restrict directory ownership and permissions |

## 12. What I Learned

### OSINT

- Online identities can reveal useful information about a target.
- Usernames and profile details can be correlated across platforms.
- Private communications may expose operational details.
- Password reuse creates opportunities for account compromise.

### DICOM and Medical Imaging Security

- DICOM is used for medical imaging communication.
- AE Titles identify application entities.
- Medical imaging services require secure configuration.
- Metadata must be treated as untrusted input.

### Linux Security

- `whoami`, `id`, and filesystem enumeration help establish the current execution context.
- Application service accounts can provide an initial foothold.
- Cron jobs and backup scripts are important privilege-escalation investigation targets.
- Directory permissions can determine whether a privileged process is exploitable.

### Privilege Escalation

- Wildcard expansion can become dangerous when filenames are attacker-controlled.
- Tar checkpoint options can be abused in unsafe privileged backup scripts.
- Root-owned automation needs strong trust boundaries.
- Least privilege reduces the impact of application compromise.

## 13. SOC Analyst / Blue Team Relevance

This SideQuest connects with several practical SOC investigation activities.

A SOC analyst investigating a compromised medical imaging server should consider the following evidence:

| Attack Stage | Defensive Investigation |
|---|---|
| OSINT reconnaissance | Review exposed organisational information and account security |
| Account compromise | Investigate authentication logs and unusual login activity |
| DICOM access | Review imaging service access and DICOM communication logs |
| Command injection | Investigate unexpected child processes and shell execution |
| Service account compromise | Review Orthanc process activity and account permissions |
| Local enumeration | Monitor unusual access to application and system files |
| Privilege escalation | Review cron jobs and privileged process execution |
| Backup abuse | Investigate unexpected archive files and backup process behaviour |

### Practical Detection Opportunities

Monitor for:

- Unexpected shell processes launched by Orthanc.
- Unusual commands executed by service accounts.
- Unexpected changes to DICOM-related application files.
- New or modified cron configurations.
- Unexpected files in backup and archive directories.
- Suspicious tar options appearing in filenames.
- Unusual access to `/root` and other protected locations.
- Unexpected permission or ownership changes.

### Recommended Defensive Controls

1. Keep medical imaging services updated.
2. Restrict DICOM network access to authorised systems.
3. Validate and safely process all DICOM metadata.
4. Avoid passing untrusted input to operating-system shells.
5. Run services with minimum required permissions.
6. Protect cron configurations and backup scripts.
7. Prevent low-privileged users from writing to directories consumed by root processes.
8. Monitor process creation and file changes.
9. Centralise logs for investigation and alerting.

**SOC takeaway:** The challenge demonstrates how OSINT, account compromise, application vulnerabilities, and insecure privileged automation can combine into a complete system compromise.

## 14. Evidence and Screenshots

Add original screenshots from your completed TryHackMe room to strengthen the write-up.

Suggested evidence:

- [ ] TryHackMe SQ3 room overview.
- [ ] OSINT portal investigation.
- [ ] Attacker profile discovery.
- [ ] Relevant online communication evidence.
- [ ] DICOM configuration and AE Title.
- [ ] Orthanc service investigation.
- [ ] Initial command execution evidence.
- [ ] Linux user enumeration.
- [ ] User flag acceptance.
- [ ] Cron configuration discovery.
- [ ] Backup script investigation.
- [ ] Tar wildcard injection evidence.
- [ ] Root flag acceptance.
- [ ] TryHackMe room completion showing 100%.

Do not publish private account information, unrelated credentials, or sensitive data from your local machine.

## 15. Conclusion

SQ3: Doctors Orders was a practical investigation combining OSINT, medical imaging security, Linux enumeration, command injection, and privilege escalation.

The investigation began by identifying the person targeting the clinic through online information. The discovered DICOM configuration helped uncover the vulnerable medical imaging service.

The initial foothold came from unsafe processing of DICOM metadata. Further Linux enumeration revealed the user flag and an insecure root backup process.

The final privilege-escalation stage demonstrated how a root-owned backup task can become dangerous when it processes files from a directory writable by a lower-privileged account.

The most important lesson is that security must be enforced across every trust boundary: user accounts, application input, medical imaging services, filesystem permissions, and privileged automation.

**Challenge completed successfully — 3/3 answers accepted, 100%.**

---

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [TryHackMe Profile — ArpitKumar28](https://tryhackme.com/p/ArpitKumar28)
- [GitHub Profile — arpitkumar28](https://github.com/arpitkumar28)
- [Advent of Cyber 2026 Write-ups](https://github.com/arpitkumar28/Advent-of-Cyber-2026)
- [DICOM Standard](https://www.dicomstandard.org/)
- [Orthanc Documentation](https://orthanc.uclouvain.be/book/)

Part of my hands-on cybersecurity learning journey, documenting practical labs and developing skills toward a **SOC Analyst L1 / Blue Team** career.

---

## Related write-ups

[Cypher Creek SideQuest index](../../index.md) · [Previous SideQuest: SQ2](../sq2-box-office/index.md) · [Day 24 final showdown](../../day-24/index.md) · [Next SideQuest: SQ4](../sq4-hand-me-down/index.md)
