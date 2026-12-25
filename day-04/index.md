---
title: "Day 04: Linux CLI and File System Investigation"
description: "Use Linux commands to inspect users, services, filesystem files and a Bash script while investigating the /home Alone challenge in TryHackMe."
permalink: /day-04/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "Linux"
  - "Linux CLI"
  - "Bash"
---

# Day 04: Linux CLI and File System Investigation

## Learning focus

This investigation demonstrates which basic Linux commands establish host identity, filesystem context and system state, then uses `grep` to narrow one known script for challenge evidence.

> **Platform:** TryHackMe  
> **Event:** Advent of Cyber 2026  
> **Day:** 04  
> **Room:** /home Alone  
> **Status:** Completed — 100%  
> **Difficulty:** Beginner  
> **Topics:** Linux CLI, Filesystem Navigation, System Information, Services, Bash Scripting

**Room link:** https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg

---

## Overview

Day 4 introduced the fundamentals of the Linux command-line interface through a practical investigation of an old machine named `ECTO1-WEB`.

In this challenge, I explored the Linux filesystem, identified the current user and hostname, checked system information, investigated running services, and inspected a Bash script to discover a hidden secret.

## Task 1 — Introduction

The scenario involved McSkidy discovering an old test machine while performing an inventory of the Wareville Data Centre.

The machine had been running for a long time and contained an old project that McSkidy had created and forgotten.

The objective was to investigate the machine using basic Linux commands.

## Lab scope

The target was the TryHackMe lab machine `ECTO1-WEB`. Commands were run in that authorised environment to identify the current context, inspect system state and locate a flag in the web directory. Output values below are preserved as room observations; they are not expected to match another machine.

## Task 2 — Old Ghosts

### 1. Print Working Directory — `pwd`

The `pwd` command displays the current working directory.

```bash
pwd
```

Output:

```text
/home/mcskidy
```

### 2. List Files — `ls`

The `ls` command lists files and directories in the current location.

```bash
ls
```

Output:

```text
notes.txt
```

Useful variations:

```bash
ls -l
ls -a
```

- `ls -l` displays detailed file information.
- `ls -a` also displays hidden files.

### 3. Identify User and Hostname

The `whoami` command identifies the currently logged-in user.

```bash
whoami
```

Output:

```text
mcskidy
```

The `hostname` command displays the machine's hostname.

```bash
hostname
```

Output:

```text
ECTO1-WEB
```

### 4. Check System Uptime

The `uptime` command provides information about how long the system has been running.

```bash
uptime -p
```

Output:

```text
up 397 days, 16 hours, 51 minutes
```

The machine had been running for more than a year.

### 5. Read a File — `cat`

The `cat` command displays the contents of a file.

```bash
cat notes.txt
```

The notes revealed the development history of the ECTO1 project:

- Development started on 2 November 2025.
- The developer considered several possible names.
- The project was eventually named ECTO1.
- A final note on 30 November 2025 mentioned leaving everything running before the holidays.

### 6. Check Linux Distribution

The `lsb_release` command displays Linux distribution information.

```bash
lsb_release -a
```

Output:

```text
Distributor ID: Ubuntu
Description:    Ubuntu 24.04.4 LTS
Release:        24.04
Codename:       noble
```

### 7. Check RAM and Disk Usage

The `free` command displays memory usage.

```bash
free -h
```

The `df` command displays filesystem disk usage.

```bash
df -h
```

The machine's root filesystem showed:

| Property | Value |
|---|---|
| Total disk size | 20 GB |
| Used space | 17 GB |
| Available space | 2.5 GB |
| Usage | 88% |

`free -h` and `df -h` provide different views of resource pressure. Free memory can be interpreted through the cached and available fields rather than as the single `used` value, while disk usage is a filesystem-specific measurement. In this challenge, the 88% result was a useful system-state observation, not evidence of compromise by itself.

### 8. Investigate System Services

The `systemctl` command is used to inspect system services.

```bash
systemctl status
```

The system showed a degraded state with one failed unit.

To inspect the Apache web server:

```bash
systemctl status apache2
```

The output confirmed that Apache was active and running.

### 9. Explore the Apache Web Directory

Apache's web content was located under `/var/www/`.

Navigate to the directory:

```bash
cd /var/www/
```

List its contents:

```bash
ls
```

Output:

```text
ecto1
html
```

Enter the ECTO1 directory:

```bash
cd ecto1
ls
```

Output:

```text
call-ecto1.sh
index.html
quotes.txt
```

The file `call-ecto1.sh` was the Bash script investigated in this challenge.

### 10. Inspect the Bash Script

The `less` command allows a user to read a file interactively.

```bash
cat call-ecto1.sh | less
```

The script contained a hidden secret. Searching the script for relevant keywords helped reveal it.

Command used:

```bash
grep -inE 'THM\{|flag|secret' /var/www/ecto1/call-ecto1.sh
```

The script revealed the following message:

```text
Glad you asked, I have something for you: THM{m3rry_chr1stm4s_mcsk1dy}
```

The `grep` pattern combined a case-insensitive search with a regular expression for `THM{`, `flag`, or `secret`. It was used to narrow one known script instead of reading every application file. The result was conclusive for the challenge because the matching script text contained the accepted flag.

## Final Flag

The answer for Task 2 — Old Ghosts was:

```text
THM{m3rry_chr1stm4s_mcsk1dy}
```

**Room completion:** 100%

## Linux Commands Practised

| Command | Purpose |
|---|---|
| `pwd` | Print current working directory |
| `ls` | List files and directories |
| `ls -l` | Display detailed file information |
| `ls -a` | Show hidden files |
| `whoami` | Display current username |
| `hostname` | Display system hostname |
| `uptime -p` | Display system uptime |
| `cat` | Read file contents |
| `lsb_release -a` | Display Linux distribution details |
| `free -h` | Check RAM usage |
| `df -h` | Check disk usage |
| `systemctl status` | Inspect system status |
| `systemctl status apache2` | Inspect Apache service |
| `cd` | Change directory |
| `less` | Read files interactively |
| `grep` | Search text using patterns |
| `\|` | Pipe output between commands |

## Key Learnings

- Navigating a Linux filesystem using the command line.
- Identifying users and hostnames.
- Checking system uptime and distribution information.
- Monitoring memory and disk usage.
- Inspecting running system services.
- Exploring Apache web server directories.
- Reading and investigating Bash scripts.
- Searching files for specific keywords with `grep`.

### SOC and defensive relevance

The commands in this room are also useful as a first-response checklist. An analyst can confirm the logged-in identity, host, uptime, distribution, resource pressure and active service state. These facts establish context, but they do not prove compromise: an active Apache service or a busy disk can be normal. The next step would be to correlate host state with authentication, web access, process and system-log evidence.

## Advent of Cyber 2026 Progress

- [x] Day 01 — Who's Home?
- [x] Day 02 — Key Under the Mat
- [x] Day 03 — Gone Phishing
- [x] Day 04 — /home Alone
- [ ] Day 05–24 — Upcoming

**Progress: 4/24 challenges completed (16.67%).**

---

*These are my personal learning notes from the TryHackMe Advent of Cyber 2026 room.*

#TryHackMe #AdventOfCyber2026 #Linux #CyberSecurity #LinuxCLI

---

## Related write-ups

[Day 03 write-up](../day-03/index.md) · [Advent of Cyber homepage](../index.md) · [Day 05 write-up](../day-05/index.md)
