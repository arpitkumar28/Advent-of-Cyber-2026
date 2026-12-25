---
title: "Day 21: Linux Privilege Escalation with CVE-2025-32463"
description: "Enumerate sudo and privilege boundaries, explain the sudo chroot vulnerability and verify root escalation in an authorized TryHackMe lab."
permalink: /day-21/
tags:
- TryHackMe
- Advent of Cyber 2026
- Top of the Stairs
- Linux
- Linux Privilege Escalation
- Vertical Privilege Escalation
- SUID
- sudo
- CVE-2025-32463
- chroot
- nsswitch.conf
- Root
- SOC
- Blue Team
---

# Day 21: Linux Privilege Escalation with CVE-2025-32463

## Learning focus

This investigation separates ordinary SUID enumeration from the sudo chroot weakness identified as CVE-2025-32463. The supplied lab exploit is used only to verify the privilege boundary and patch implications.

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe Advent of Cyber 2026" />
  <img src="https://img.shields.io/badge/Day-21-blue?style=for-the-badge" alt="Day 21" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Completed" />
</p>

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 21  
**Room:** Top of the Stairs  
**Category:** Linux Security · Privilege Escalation · SUID · Vulnerability Analysis  
**Target:** techo-relay  
**Initial account:** bandit-hunter  
**Primary vulnerability:** CVE-2025-32463 — sudo chroot option  
**Room Status:** ✅ Completed — 100%

<p align="center">
  <a href="https://tryhackme.com/room/privilegeescalation-aoc2026-2owxuuuvpt">Open the TryHackMe room</a>
  ·
  <a href="https://www.youtube.com/watch?v=yStMMl_tyIA">Video walkthrough</a>
</p>

---

## 📌 1. Introduction

Day 21, **Top of the Stairs**, focuses on Linux local privilege escalation. The earlier incidents across Wareville were revealed as part of an authorised penetration test, but Techo has now gone rogue and reclaimed control of the relay machine.

The target is **techo-relay**. Echo has already provided a low-privilege login, but ordinary access is not enough to read or change root-owned files. The objective is to investigate the system, identify the weakness in its trusted administrative utility, escalate to root, verify the new identity, and read the final flag.

The room follows a simple but important workflow:

1. Connect to the target using the supplied SSH account.
2. Understand the difference between a foothold and administrative control.
3. Enumerate the current user and installed sudo version.
4. Identify CVE-2025-32463 and understand why the chroot option is vulnerable.
5. Inspect and run the lab's supplied exploit files.
6. Verify root access with `id`.
7. Read `/root/flag.txt`.

**Core lesson:** Enumerate first, understand the weakness, exploit only within the authorised lab, and verify the resulting privileges.

## 🎯 2. Learning Objectives

By completing this room, I practised how to:

- Explain local privilege escalation and why a low-privilege foothold is not full control.
- Distinguish vertical privilege escalation from horizontal privilege escalation.
- Understand how the Linux SUID permission changes a program's execution identity.
- Enumerate a Linux account and its group memberships with `id`.
- Identify the installed sudo version and inspect the account's sudo permissions.
- Understand CVE-2025-32463 and the risk in sudo's `--chroot` (`-R`) option.
- Recognise the role of a user-controlled `nsswitch.conf` file in the lab's exploit chain.
- Run the supplied lab exploit and verify root access.
- Identify patching and least privilege as key defensive measures.

---

## 🔐 3. Task 1 — The Final Stand Begins

The room provides an SSH foothold on the target machine.

### 3.1 Connection details

| Field | Value |
| ----- | ----- |
| Target hostname | `techo-relay` |
| Username | `bandit-hunter` |
| Password | `CatchMeIfYouCan` |
| Target IP | `MACHINE_IP` (shown in the Active Machines panel) |
| Connection method | SSH |

The target IP is assigned when the lab machine starts. It may change between deployments, so use the address displayed in the room rather than a saved address.

### 3.2 Connect over SSH

From the AttackBox terminal:

```bash
ssh bandit-hunter@MACHINE_IP
```

Enter the supplied password when prompted. The terminal does not display password characters while typing.

After a successful login, commands run on the remote target rather than the AttackBox itself. The initial shell belongs to the ordinary `bandit-hunter` account.

**Task 1:** ✅ Deployment and SSH briefing completed. No answer needed.

---

## 🪜 4. Task 2 — From Foothold to Root

A foothold is an initial level of access. It allows a user to run commands with that account's permissions, but it does not automatically grant control over the entire machine.

### 4.1 What is privilege escalation?

Privilege escalation is the process of moving from an account with limited permissions to an account with greater permissions by exploiting a weakness or misconfiguration.

There are two broad types:

| Type | Meaning |
| ---- | ------- |
| Vertical privilege escalation | Moving from an ordinary account to a more privileged account, such as root. |
| Horizontal privilege escalation | Moving from one ordinary user account to another account at a similar privilege level. |

This room demonstrates **vertical privilege escalation**, because the objective is to move from `bandit-hunter` to `root` on the same Linux machine.

### 4.2 The root account

The all-powerful Linux account is named `root`. Its user ID is `0` (`UID 0`). Root can read, write, and execute files and commands without the normal restrictions applied to ordinary users.

A root shell is therefore a much greater level of access than an ordinary SSH login.

### 4.3 Understanding the SUID bit

Normally, a program runs with the privileges of the user who launched it. The SUID (Set User ID) permission changes this behaviour: an executable with SUID set runs with the privileges of the file's owner.

For example:

```bash
ls -l /usr/bin/passwd
```

Example permission string:

```text
-rwsr-xr-x 1 root root 68208 Mar 23 2024 /usr/bin/passwd
```

The lowercase `s` in the owner's execute position indicates that SUID is set and the owner-execute bit is present. Because the file is owned by root, the program runs with the file owner's privileges.

**Lowercase `s` vs uppercase `S`:**

- Lowercase `s`: the SUID bit is set and the corresponding execute bit is set.
- Uppercase `S`: the SUID bit is set, but the corresponding execute bit is absent.

SUID is a legitimate Linux feature, but a flaw in a privileged SUID program can become a route to elevated access.

### 4.4 Trusted tools can contain vulnerabilities

The room introduces two examples:

- **PwnKit (CVE-2021-4034):** a vulnerability in `pkexec`, part of the polkit toolkit.
- **Baron Samedit (CVE-2021-3156):** a vulnerability in `sudo`, a utility commonly used to run commands with elevated privileges.

The main lesson is that trusted system components must still be patched and configured securely. Their privileged role can make a logic flaw especially serious.

### 4.5 Task 2 — Answers

| Question | Answer |
| -------- | ------ |
| Name of the all-powerful Linux account with UID 0 | `root` |
| Command abused by Baron Samedit | `sudo` |
| SUID runs with privileges of the file's ___ | `owner` |
| Moving straight up from ordinary user to admin | `vertical` |

**Task 2:** ✅ Completed.

---

## 🔍 5. Task 3 — Finding the Weakness

The target uses sudo, but the presence of sudo alone is not the weakness. The important detail is the installed version and the vulnerable behaviour associated with one of its command-line options.

The room's workflow is to enumerate first and exploit only after the weakness is understood.

### 5.1 Confirm the current identity

Once connected over SSH, run:

```bash
id
```

The room reports:

```text
uid=1001(bandit-hunter) gid=1001(bandit-hunter) groups=1001(bandit-hunter)
```

This confirms that the current shell is running as `bandit-hunter`, with UID 1001. It is not a root session, and the account is not a member of the sudo group.

### 5.2 Identify the sudo version

Run:

```bash
sudo --version
```

The installed version reported by the target is:

```text
Sudo version 1.9.15p5
```

Version `1.9.15p5` is within the affected range for **CVE-2025-32463**.

### 5.3 Check sudo permissions

Run:

```bash
sudo -l
```

The room reports:

```text
Sorry, user bandit-hunter may not run sudo on techo-relay.
```

The account is not authorised by the sudoers policy to run commands through the normal sudo permission rules. However, the vulnerability being investigated is specifically a flaw in how sudo handles the chroot option before the policy check.

### 5.4 Understanding CVE-2025-32463

CVE-2025-32463 is a local privilege-escalation vulnerability in sudo involving its `--chroot` option, also written as `-R`.

The option is intended to make sudo operate using a selected root directory. The vulnerability is caused by the order in which sudo resolves paths and evaluates the sudoers policy. A user-controlled directory can influence the lookup configuration before the permission check has properly rejected the request.

In the lab's attack chain:

1. A fake root directory is prepared under a location controlled by the low-privilege user.
2. A crafted `nsswitch.conf` is placed inside the fake root.
3. The configuration directs name-service lookups to an attacker-controlled shared library.
4. Sudo's vulnerable chroot path handling causes the library to be loaded with elevated privileges.
5. The library's constructor executes code as root.

The configuration file involved is:

```text
nsswitch.conf
```

This is why the earlier `sudo -l` denial does not prevent the lab exploit: the weakness is in sudo's vulnerable processing of the `--chroot` request, rather than an ordinary sudoers rule granting permission.

### 5.5 The fix

The sudo release that fixes this vulnerability is:

```text
1.9.17p1
```

Upgrading to a fixed release closes this specific vulnerability. On production systems, administrators should use the security-supported package supplied by their Linux distribution, including any vendor backported security fixes.

### 5.6 Task 3 — Answers

| Question | Answer |
| -------- | ------ |
| Installed sudo version | `1.9.15p5` |
| Option abused by CVE-2025-32463 | `--chroot` |
| Malicious configuration filename | `nsswitch.conf` |
| Fixed sudo release | `1.9.17p1` |

**Task 3:** ✅ Completed.

---

## 🚀 6. Task 4 — The Climb

The room provides two files in the home directory:

| File | Purpose |
| ---- | ------- |
| `library.c` | C source for the shared library used in the lab demonstration. |
| `exploit.sh` | Script that prepares the fake root and triggers the vulnerable sudo behaviour. |

### 6.1 Inspect the supplied files

From the SSH session:

```bash
cd ~
ls -la
```

The files can be inspected before execution:

```bash
nano library.c
nano exploit.sh
```

Exit nano with `Ctrl+X`.

### 6.2 What the supplied exploit does

The C source file, `library.c`, contains a function marked as a constructor. A constructor is executed automatically when a shared library is loaded.

In this room, the constructor:

- Changes the process user and group identity to root using `setreuid(0,0)` and `setregid(0,0)`.
- Starts a Bash shell.

The driver script, `exploit.sh`, prepares the environment:

1. Creates a temporary working directory and a fake root filesystem.
2. Copies required group information into the fake root.
3. Places a malicious `nsswitch.conf` in the fake root.
4. Compiles `library.c` into a shared object that can be loaded during the name-service lookup.
5. Triggers the vulnerable sudo chroot handling using the supplied lab script.

The important point is not simply that a script is executed. It is that the vulnerable sudo version processes user-controlled name-service configuration before the normal policy check has rejected the request.

### 6.3 Run the supplied lab exploit

From the `bandit-hunter` SSH session and the home directory, execute:

```bash
cd ~
./exploit.sh
```

The room's expected result is a root shell similar to:

```text
root@techo-relay:/#
```

The prompt is an indication, but it is not sufficient proof by itself. Always verify the current identity.

### 6.4 Verify root access

Run:

```bash
id
```

The room's expected result is:

```text
uid=0(root) gid=0(root) groups=0(root),1001(bandit-hunter)
```

The key value is `uid=0(root)`. It confirms that the current process is running as the root user.

You can also check the current username:

```bash
whoami
```

Expected result:

```text
root
```

### 6.5 Retrieve the final flag

Once root access has been confirmed, read the root-owned flag file:

```bash
cat /root/flag.txt
```

The completed room's final flag is:

```text
THM{Priv_escing_to_the_grid}
```

**Final flag:** `THM{Priv_escing_to_the_grid}`

**Task 4:** ✅ Root access verified and final flag recovered.

---

## ✅ 7. Complete Answer Sheet

| Task | Question | Answer |
| ---- | -------- | ------ |
| Task 1 | Deploy the machine and read the briefing | No answer needed |
| Task 2 | All-powerful Linux account with UID 0 | `root` |
| Task 2 | Command abused by Baron Samedit | `sudo` |
| Task 2 | SUID uses privileges of the file's ___ | `owner` |
| Task 2 | Moving from ordinary user to admin | `vertical` |
| Task 3 | Installed sudo version | `1.9.15p5` |
| Task 3 | CVE-2025-32463 option | `--chroot` |
| Task 3 | Malicious configuration file | `nsswitch.conf` |
| Task 3 | Fixed sudo release | `1.9.17p1` |
| Task 4 | Final root flag | `THM{Priv_escing_to_the_grid}` |

---

## 🧰 8. Commands Used

```bash
### Connect to the target machine
ssh bandit-hunter@MACHINE_IP

### Confirm the current account and groups
id

### Check the installed sudo version
sudo --version

### Check the account's sudo permissions
sudo -l

### Inspect the supplied lab files
cd ~
ls -la
nano library.c
nano exploit.sh

### Run the supplied exploit in the authorised lab
./exploit.sh

### Verify root identity
id
whoami

### Read the final flag
cat /root/flag.txt
```

`MACHINE_IP` is a placeholder for the target IP displayed by the active TryHackMe room. Use the current lab address.

---

## 🛡️ 9. SOC Analyst and Blue Team Lessons

### 9.1 Monitor privileged utilities

- Track sudo version information across Linux assets.
- Prioritise vulnerable versions for patching.
- Monitor unexpected use of the `--chroot` (`-R`) option.
- Review unusual sudo execution and process ancestry.

### 9.2 Investigate privilege changes

- Monitor changes in effective user IDs and group IDs.
- Alert on unexpected transitions to UID 0.
- Review processes launched from ordinary user sessions that gain root privileges.
- Correlate sudo activity with authentication logs and process telemetry.

### 9.3 Protect name-service configuration

- Protect `/etc/nsswitch.conf` and related configuration files with appropriate ownership and permissions.
- Monitor unexpected changes to name-service configuration.
- Investigate shared libraries loaded from user-writable locations.
- Restrict access to sensitive directories and configuration paths.

### 9.4 Apply least privilege

- Give users only the permissions needed for their tasks.
- Review sudoers rules regularly.
- Avoid unnecessary privileged features and options.
- Restrict writable paths used by privileged programs.
- Remove or patch vulnerable software promptly.

### 9.5 Patch vulnerable software

CVE-2025-32463 demonstrates why privileged system utilities need prompt security updates. The upstream fix is sudo `1.9.17p1`. Administrators should verify the security status of the package provided by their distribution, since vendors may backport patches without using the same upstream version string.

---

## 🧠 10. Key Takeaways

1. A low-privilege foothold is not the same as owning a Linux machine.
2. Root is the all-powerful Linux account and has UID 0.
3. Vertical privilege escalation moves from an ordinary user to a more privileged account.
4. SUID causes an executable to run with the privileges of its file owner.
5. Enumeration should come before exploitation.
6. `id`, `sudo --version`, and `sudo -l` establish the user's identity, software version, and normal sudo permissions.
7. CVE-2025-32463 abuses sudo's `--chroot` (`-R`) option.
8. A user-controlled `nsswitch.conf` can direct name-service lookups to an attacker-supplied shared library in the vulnerable flow.
9. The lab demonstrates how a vulnerable privileged utility can provide root access even when the user is not permitted by the ordinary sudoers policy.
10. Patching, least privilege, configuration protection, and monitoring privileged execution are essential defensive measures.

---

## 🏆 11. Day 21 Completion Summary

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe Advent of Cyber 2026" />
  <img src="https://img.shields.io/badge/Day-21-blue?style=for-the-badge" alt="Day 21" />
  <img src="https://img.shields.io/badge/Room-100%25%20Complete-success?style=for-the-badge" alt="Room completed" />
</p>

| Achievement | Result |
| ----------- | ------ |
| Room | Top of the Stairs |
| Target | `techo-relay` |
| Initial account | `bandit-hunter` |
| Initial UID | `1001` |
| Vulnerable component | sudo |
| Installed version | `1.9.15p5` |
| Vulnerability | CVE-2025-32463 |
| Abused option | `--chroot` (`-R`) |
| Malicious configuration | `nsswitch.conf` |
| Fixed upstream release | `1.9.17p1` |
| Final privilege | `root` (UID 0) |
| Final flag | `THM{Priv_escing_to_the_grid}` |
| Room progress | 100% |
| Final result | ✅ Completed |

### Skills practised

- Linux user and group enumeration.
- SUID permissions and privileged execution.
- sudo version and policy inspection.
- CVE research and vulnerability analysis.
- Local privilege escalation concepts.
- Shared-library loading and name-service configuration.
- Root verification and protected-file access.
- Linux hardening and SOC detection considerations.

---

## 📚 12. References

- [TryHackMe — Top of the Stairs](https://tryhackme.com/room/privilegeescalation-aoc2026-2owxuuuvpt)
- [NVD — CVE-2025-32463](https://nvd.nist.gov/vuln/detail/CVE-2025-32463)
- [Sudo Security Advisory — chroot vulnerability](https://www.sudo.ws/security/advisories/chroot_bug/)
- [Openwall — CVE-2025-32463 disclosure](https://www.openwall.com/lists/oss-security/2025/06/30/3)

---

## ⚠️ Disclaimer

This writeup documents an educational exercise performed in the authorised TryHackMe Advent of Cyber lab. The privilege-escalation demonstration and supplied exploit files are intended for the assigned training environment only. Do not run the exploit against systems without explicit permission.

---

<p align="center">
  <b>Keep learning. Keep investigating. Keep securing. 🔐</b>
</p>

---

## Related write-ups

[Day 20 write-up](../day-20/index.md) · [Advent of Cyber homepage](../index.md) · [Day 22 write-up](../day-22/index.md)
