---
title: "Day 05: OSINT and PDF Metadata Investigation"
description: "Use OSINT, robots.txt discovery and PDF metadata analysis to trace exposed employee information in the Open House challenge."
permalink: /day-05/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "OSINT"
  - "PDF Metadata"
  - "Website Enumeration"
---

# Day 05: OSINT and PDF Metadata Investigation

## Learning focus

This page follows one OSINT chain from public website discovery through hidden-directory exposure and PDF metadata. It shows how public evidence can support an investigation without turning a metadata field into proof of intent.

> **Platform:** TryHackMe  
> **Event:** Advent of Cyber 2026  
> **Day:** 05  
> **Room:** Open House  
> **Status:** Completed — 100%  
> **Topics:** OSINT, Website Enumeration, PDF Metadata, Username Investigation, Phishing Awareness

**Room Link:** https://tryhackme.com/room/osint-aoc2026-7vwh

---

## 1. Introduction

Day 5 of TryHackMe Advent of Cyber 2026 focused on **Open Source Intelligence (OSINT)** and how attackers collect publicly available information to create personalised phishing campaigns.

In the Wareville scenario, residents received phishing emails containing personal information. McSkidy investigated how attackers gathered these details without necessarily hacking into any system.

The investigation involved exploring a public website, discovering an unlinked directory, extracting PDF metadata and identifying an employee using a username.

## 2. Learning Objectives

- Understand OSINT and its importance in cybersecurity.
- Discover website paths using `robots.txt`.
- Extract metadata from PDF documents.
- Investigate usernames to identify public profiles.
- Understand how publicly available information can support targeted phishing attacks.

## 3. Task 1 — Everybody Got the Same Email

### Scenario

Residents of Wareville received personalised phishing emails.

Rather than sending generic messages, the attackers included information relevant to each individual.

The investigation suggested that the attackers had researched publicly available information about the residents.

### What is OSINT?

OSINT stands for **Open Source Intelligence**.

It is the process of collecting and analysing information from publicly available sources.

Examples include:

- Public social media profiles.
- Company websites and employee directories.
- Public documents and reports.
- Website directories.
- Public usernames and online profiles.

OSINT does not necessarily require hacking, exploiting vulnerabilities or stealing passwords.

## 4. Task 2 — Looking Up Wareville

### Step 1: Explore the Wareville Gazette website

The room provided a website hosted on the target lab machine.

```text
http://10.146.133.198
```

I opened the website using Firefox in the TryHackMe AttackBox.

The first page I investigated was **Our Team**.

It contained information about Gazette employees, including:

- Employee names.
- Job titles.
- Work email addresses.

The website revealed the email format:

```text
firstname.lastname@gazette.thm
```

This information could help an attacker identify employees and construct convincing targeted emails.

### Step 2: Discover hidden directories using robots.txt

I opened the following URL:

```text
http://10.146.133.198/robots.txt
```

The file contained:

```text
User-agent: *
Allow: /
Disallow: /archive/
```

The important discovery was:

```text
/archive/
```

I then visited the discovered directory:

```text
http://10.146.133.198/archive/
```

The archive page was accessible even though it was not linked from the public website.

**Question 1:** What is the name of the file that tells search engines which pages to skip?

**Answer:**

```text
robots.txt
```

### Security Note

The `robots.txt` file provides instructions to search engine crawlers. It does not prevent users from accessing the listed directories.

Sensitive directories must be protected using proper authentication and access controls.

### Step 3: Download the annual report

Inside the hidden archive, I discovered the following PDF:

```text
WarevilleGazetteAnnualReport2025.pdf
```

I downloaded the document to the AttackBox.

The next step was to inspect its metadata.

### Step 4: Extract PDF metadata using ExifTool

PDF documents may contain additional information that is not visible when reading their contents.

This additional information is called **metadata**.

It can include:

- Author information.
- Creation date.
- Modification date.
- Document title.
- Software used to create the document.

I used ExifTool to inspect the downloaded PDF.

**Command:**

```bash
exiftool ~/Downloads/WarevilleGazetteAnnualReport2025.pdf
```

### Important Output

```text
Author                          : jfrostwood
Create Date                     : 2025:11:14 09:42:17+00:00
Creator                         : Microsoft Word
Title                           : The Wareville Gazette - Annual Report 2025
```

The important finding was the Author field:

```text
jfrostwood
```

This username became the next lead in the investigation.

**Question 2:** Which username is stored in the report's metadata?

**Answer:**

```text
jfrostwood
```

### Step 5: Identify the Gazette staff member

I returned to the Gazette Contributor Archive and searched for the username:

```text
jfrostwood
```

The archive contained several employee profiles:

| Username | Staff Member |
|---|---|
| `mholloway` | Marguerite Holloway |
| `jfrostwood` | Jamie Frostwood |
| `pdanniston` | Priya Danniston |
| `amarchetti` | Ade Marchetti |

The username `jfrostwood` matched **Jamie Frostwood**.

The profile revealed that Jamie:

- Has written for the Gazette since 2019.
- Took over the features desk in 2023.
- Covers the town council.
- Covers the harbour redevelopment.
- Covers the winter markets.
- Is a keen sea swimmer and reluctant cyclist.

This demonstrated how a username discovered in document metadata can be used to find additional publicly available information about a person.

**Question 3:** Which member of Gazette staff does that username belong to?

**Answer:**

```text
Jamie Frostwood
```

## 5. Task 3 — What the Town Gave Away

The final section explained the central security lesson of the investigation.

None of the individual actions appeared particularly dangerous:

1. The Gazette published a staff page.
2. An annual report was uploaded with its metadata intact.
3. An employee reused a familiar username.

However, combining these details exposed valuable information about an individual.

An attacker could use this information to create a convincing phishing email targeting a particular employee.

### Security Recommendations

| Risk | Recommended Protection |
|---|---|
| Excessive employee information | Review publicly displayed information |
| Exposed PDF metadata | Remove unnecessary metadata before publishing |
| Username reuse | Avoid reusing identifiable usernames across unrelated services |
| Unprotected website directories | Implement proper authentication and access controls |
| Targeted phishing | Train employees to verify unexpected requests |

## 6. Final Answers

| Question | Answer |
|---|---|
| 1. File that tells search engines which pages to skip | `robots.txt` |
| 2. Username stored in report metadata | `jfrostwood` |
| 3. Gazette staff member | `Jamie Frostwood` |

**All three answers were accepted by TryHackMe.**

## 7. Tools and Techniques Used

| Tool / Technique | Purpose |
|---|---|
| Firefox | Explore the Gazette website |
| `robots.txt` | Discover crawler-excluded website paths |
| ExifTool | Extract PDF metadata |
| Username investigation | Match a username to a public profile |
| OSINT | Collect and correlate publicly available information |

### Important Commands

```bash
## Inspect the website's robots.txt file
curl http://10.146.133.198/robots.txt

## Extract PDF metadata
exiftool ~/Downloads/WarevilleGazetteAnnualReport2025.pdf

## Search a downloaded text file for a username
grep -in "jfrostwood" filename
```

## 8. Key Takeaways

- OSINT helps security professionals understand what information is publicly exposed.
- `robots.txt` is not an access-control mechanism.
- PDF metadata can reveal author information and timestamps.
- Reused usernames can connect different public profiles.
- Individually harmless information can become valuable when combined.
- Organisations should review public information and remove unnecessary document metadata before publishing files.
- Targeted phishing can be made more convincing using information gathered from public sources.

## References

- [ExifTool Documentation](https://exiftool.org/)
- [DICOM Standard](https://www.dicomstandard.org/)

## 9. Advent of Cyber 2026 Progress

- [x] Day 01 — Who's Home?
- [x] Day 02 — Key Under the Mat
- [x] Day 03 — Gone Phishing
- [x] Day 04 — /home Alone
- [x] Day 05 — Open House
- [ ] Day 06–24 — Upcoming

**Progress: 5/24 challenges completed (20.83%).**

---

**My takeaway:** Sometimes attackers do not need to break into a system. They only need to know where to look and how to connect publicly available information.

*Personal learning notes from TryHackMe Advent of Cyber 2026 — Open House.*

#TryHackMe #AdventOfCyber2026 #OSINT #CyberSecurity #Phishing #InformationSecurity

---

## Related write-ups

[Day 04 write-up](../day-04/index.md) · [Advent of Cyber homepage](../index.md) · [Day 06 write-up](../day-06/index.md)
