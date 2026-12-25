---
title: "Day 08: Hidden Directory Enumeration with Gobuster"
description: "Enumerate exposed web paths with Gobuster, interpret HTTP status codes and investigate a configuration file in the Behind Every Door challenge."
permalink: /day-08/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "Web Enumeration"
  - "Gobuster"
  - "Directory Discovery"
---

# Day 08: Hidden Directory Enumeration with Gobuster

## Learning focus

This page explains directory enumeration as evidence discovery: a wordlist finds a path, an HTTP status shows how the server responded and credential or configuration exposure must be verified separately.

> **Platform:** TryHackMe  
> **Event:** Advent of Cyber 2026  
> **Day:** 08  
> **Room:** Behind Every Door  
> **Status:** Completed — 100%  
> **Topics:** Directory Brute-Forcing, Gobuster, Wordlists, Web Enumeration, Exposed Configuration Files, CMS Authentication

---

## 1. Introduction

Day 8 of TryHackMe Advent of Cyber 2026 focuses on web directory enumeration and discovering hidden resources using Gobuster.

In the Wareville scenario, McSkidy investigates The Wareville Gazette website. The homepage does not reveal an administrative login page, but the website must have a way for staff to manage and publish articles.

The objective is to discover hidden website paths, locate an exposed configuration file, retrieve the CMS credentials and access the staff dashboard.

## Lab scope and tool purpose

The enumeration was performed only against the temporary TryHackMe target. A directory scan is not proof that a discovered path is exploitable: it establishes that a URL was reachable and provides an HTTP status to investigate.

Gobuster's value in this step was to test likely resource names consistently with a wordlist. The scan first identified a known application area, and a second `.env`-focused scan targeted a higher-confidence configuration location. The target IP and lab content are session-specific, so a repeated scan in the same authorised environment may produce different addresses or timing.

## 2. Learning Objectives

- Understand what hidden website directories and files are.
- Learn directory brute-forcing.
- Understand dictionary-based enumeration and wordlists.
- Use Gobuster to discover website resources.
- Find an exposed `.env` configuration file.
- Understand the risks of publicly exposed credentials.
- Access a CMS admin panel using the discovered credentials.

---

## 3. Task 1 — Introduction

The room introduced the scenario and explained how the GET Bandits discover website pages that developers have not linked publicly.

The AttackBox and target lab machine were started successfully.

**Status:** Completed — no answer required.

---

## 4. Task 2 — What Is a Hidden Folder, Really?

A website contains files and directories hosted on a web server.

The homepage is only one resource. Other pages may exist in separate directories, even when there are no links to them on the homepage.

For example:

```text
website/
├── index.html
├── about/
├── contact/
├── admin/
├── backup/
└── config.env
```

Some directories may not be publicly linked, but they may still be accessible when their paths are known.

### 4.1 Directory Brute-Forcing

Directory brute-forcing is the process of automatically trying many possible directory or file names against a website to discover resources that are not publicly linked.

Instead of manually guessing paths such as:

```text
/admin
/login
/backup
/config
```

a tool can test thousands of possible names using a wordlist.

### 4.2 Dictionary Attack vs Pure Brute-Force

| Technique | Explanation |
|---|---|
| Dictionary attack | Tests likely names from a prepared wordlist |
| Pure brute-force | Systematically tests every possible combination |

Gobuster uses wordlists to perform efficient directory enumeration.

### Task 2 — Answer

**Question:** What do we call it when a tool automatically tries thousands of possible folder or file names on a website to find ones the developer didn't link publicly?

**Answer:**

```text
directory brute-forcing
```

---

## 5. Task 3 — Brute-Forcing the Wareville Gazette

### 5.1 Starting the Investigation

The target website was available at:

```text
http://10.146.151.183
```

The homepage displayed The Wareville Gazette, including its news articles and search bar.

There was no visible link to an administrator login page.

The objective was to enumerate the website and find hidden paths.

*Note: The IP address above belongs to this temporary TryHackMe lab session and may change in another session.*

### 5.2 Meet Gobuster

Gobuster is a tool used for discovering directories and files on web servers.

It requires two main inputs:

1. A target website.
2. A wordlist containing possible directory or file names.

The wordlist used in this exercise was:

```text
/usr/share/wordlists/dirb/common.txt
```

### 5.3 First Gobuster Scan — Directory Enumeration

Command:

```bash
gobuster dir -u http://10.146.151.183 -w /usr/share/wordlists/dirb/common.txt
```

Explanation:

| Option | Purpose |
|---|---|
| `gobuster` | Starts Gobuster |
| `dir` | Runs directory enumeration mode |
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist |

The scan discovered several paths:

| Path | HTTP status | Observation |
|---|---:|---|
| `/.hta` | 403 | Forbidden |
| `/.htpasswd` | 403 | Forbidden |
| `/.htaccess` | 403 | Forbidden |
| `/admin` | 301 | Redirect to `/admin/` |
| `/index.html` | 200 | Homepage found |
| `/server-status` | 403 | Forbidden |

The important discovery was:

```text
/admin
```

It returned HTTP `301`, indicating a redirect.

The browser redirected to:

```text
http://10.146.151.183/admin/
```

This revealed the hidden Gazette staff login page.

### 5.4 Understanding HTTP Status Codes

| Status code | Meaning |
|---|---|
| `200` | OK — resource found and accessible |
| `301` | Moved permanently — redirect |
| `403` | Forbidden — access denied |
| `404` | Not Found |

A `301` response can still reveal an important resource, so it should not be ignored during enumeration.

---

## 6. Discovering the Exposed Configuration File

Finding the admin panel was only the first step. Authentication was still required.

The room explained that configuration files can accidentally expose sensitive values such as usernames and passwords.

### 6.1 Second Gobuster Scan — Finding `.env` Files

The second scan used the `-x env` option to test filenames with the `.env` extension.

Command:

```bash
gobuster dir -u http://10.146.151.183 -w /usr/share/wordlists/dirb/common.txt -x env
```

The important option was:

```text
-x env
```

It tells Gobuster to try the wordlist entries with the `.env` extension.

For example:

```text
config.env
backup.env
admin.env
```

The scan discovered:

```text
/config.env
```

The result was:

```text
/config.env    (Status: 200) [Size: 76]
```

This indicated that the file was accessible.

### 6.2 Retrieving the Configuration File

The file was retrieved using `curl`:

```bash
curl http://10.146.151.183/config.env
```

The terminal returned:

```env
APP_NAME=Wareville Gazette CMS
CMS_USERNAME=admin
CMS_PASSWORD=Gazette2026!
```

This exposed the CMS login credentials.

**Security finding:** The website was exposing a configuration file containing administrative credentials. A sensitive environment file should never be publicly accessible from a production web server.

---

## 7. Logging In to the Admin Panel

The discovered admin panel was opened at:

```text
http://10.146.151.183/admin/
```

The credentials retrieved from `config.env` were used.

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `Gazette2026!` |

After successful authentication, the Wareville Gazette staff dashboard opened.

The dashboard displayed:

- 3 draft articles.
- 128 published articles.
- 1 pending review.

The dashboard confirmed that access to the administrative area had been obtained.

### 7.1 Capturing the Flag

The dashboard displayed the following flag:

```text
THM{WEBSITE_HACKED001}
```

<badge color="success">Flag captured</badge>

---

## 8. Complete Answer Summary

| Question | Accepted answer |
|---|---|
| Hidden admin panel path | `/admin/` |
| Admin password from `config.env` | `Gazette2026!` |
| Dashboard flag | `THM{WEBSITE_HACKED001}` |

**Room Status:** Completed — 100%.

---

## 9. Security Lessons

This room demonstrated several important web security weaknesses.

### 9.1 Hidden Does Not Mean Secure

A directory that is not linked from the homepage may still be discoverable using enumeration tools.

Administrative pages must use proper authentication and access controls.

### 9.2 Protect Configuration Files

Files such as `.env` can contain:

- Database usernames and passwords.
- Application secrets.
- API keys.
- CMS credentials.

They should not be exposed through a publicly accessible web directory.

### 9.3 Use Proper Access Controls

An admin login should be protected with strong authentication and appropriate access restrictions.

Finding an admin URL should not provide unauthorised access.

### 9.4 Monitor Enumeration Activity

Directory brute-forcing produces repeated requests to many possible paths.

Web servers and security monitoring systems can detect unusual scanning activity and investigate it.

### 9.5 Remove Unnecessary Files

Developers should remove leftover configuration, backup and temporary files from public web directories.

---

## 10. Key Takeaways

- Directory brute-forcing helps discover hidden website resources.
- Gobuster automates directory and file enumeration.
- Wordlists contain likely resource names.
- The `-x` option helps enumerate files with specific extensions.
- HTTP `301` indicates a redirect.
- HTTP `200` indicates a successful response.
- Publicly exposed `.env` files can reveal sensitive information.
- Credentials must be protected using secure configuration and secret management.
- Hidden administrative pages still require proper authentication.

---

## 11. Advent of Cyber 2026 Progress

- [x] Day 01 — Who's Home?
- [x] Day 02 — Key Under the Mat
- [x] Day 03 — Gone Phishing
- [x] Day 04 — /home Alone
- [x] Day 05 — Open House
- [x] Day 06 — hLLM Alone
- [x] Day 07 — Home (Page) Alone
- [x] Day 08 — Behind Every Door
- [ ] Day 09–24 — Upcoming

**Overall Progress: 8/24 challenges completed (33.3%).**

---

**My takeaway:** A website may appear simple from its homepage, but directory enumeration can reveal hidden resources. This challenge showed why exposed configuration files and weakly protected admin areas can create serious security risks.

*Personal learning notes from TryHackMe Advent of Cyber 2026 — Behind Every Door.*

#TryHackMe #AdventOfCyber2026 #Gobuster #DirectoryBruteForcing #WebEnumeration #CyberSecurity #EthicalHacking #InfoSec

---

## Related write-ups

[Day 07 write-up](../day-07/index.md) · [Advent of Cyber homepage](../index.md) · [Day 09 write-up](../day-09/index.md)
