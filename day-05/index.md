# 🎄 TryHackMe Advent of Cyber 2026 — Day 05: Open House

> **Platform:** TryHackMe  
> **Event:** Advent of Cyber 2026  
> **Day:** 05  
> **Room:** Open House  
> **Topics:** OSINT, Website Enumeration, PDF Metadata, Username Investigation, Phishing Awareness  
> **Investigation:** 3/3 answers confirmed

---

## 1. Introduction

Day 5 of TryHackMe Advent of Cyber 2026 introduces **Open Source Intelligence (OSINT)** and demonstrates how attackers collect publicly available information to create targeted phishing campaigns.

In the Wareville scenario, residents receive personalised phishing emails containing details about their jobs, interests and personal lives.

McSkidy investigates how the attackers gathered this information without necessarily accessing private systems.

The investigation focuses on the Wareville Gazette website, its hidden archive, PDF metadata and publicly available employee profiles.

## 2. Learning Objectives

- Understand OSINT and its role in cybersecurity.
- Discover website paths using `robots.txt`.
- Extract metadata from PDF documents.
- Identify a person using a discovered username.
- Understand how publicly available information can support phishing attacks.

## 3. Task 1 — Everybody Got the Same Email

### Scenario

Residents of Wareville received personalised phishing emails.

Instead of sending generic messages, the attackers included information relevant to individual residents.

The investigation suggests that the attackers researched publicly available information before preparing their messages.

**Key concept: OSINT**

OSINT stands for Open Source Intelligence.

It is the process of collecting and analysing information from publicly accessible sources.

Examples include:

- Public social media profiles.
- Company websites.
- Employee directories.
- Public documents.
- Website directories.
- Publicly reused usernames.

OSINT does not necessarily require hacking or exploiting a vulnerability.

## 4. Task 2 — Looking Up Wareville

### Step 1: Explore the Wareville Gazette

The room provided a website hosted on the target machine.

```text
http://10.146.133.198
```

I started by exploring the public Gazette website and opening its **Our Team** page.

The page contained:

- Employee names.
- Job titles.
- Work email addresses.

The website also revealed the organisation's email format:

```text
firstname.lastname@gazette.thm
```

This information could help an attacker identify employees and construct convincing targeted emails.

### Step 2: Discover hidden directories using robots.txt

I opened:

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

I then visited:

```text
http://10.146.133.198/archive/
```

The hidden archive was accessible even though it was not linked from the public website.

**Important security concept:**

`robots.txt` provides instructions to web crawlers. It does not prevent users from accessing a directory.

Sensitive resources must be protected with proper authentication and access controls.

**Question 1:** What is the name of the file that tells search engines which pages to skip?

**Answer:**

```text
robots.txt
```

### Step 3: Download the annual report

Inside the archive, I discovered:

```text
WarevilleGazetteAnnualReport2025.pdf
```

I downloaded the PDF using the AttackBox browser.

The next step was to investigate its metadata.

### Step 4: Extract PDF metadata using ExifTool

Documents can contain additional information that may not be visible when reading their contents.

This information is called metadata.

It can include:

- Author name or username.
- Creation date.
- Modification date.
- Document title.
- Software used to create the document.

I used ExifTool to inspect the downloaded PDF.

**Command:**

```bash
exiftool ~/Downloads/WarevilleGazetteAnnualReport2025.pdf
```

### Important output

```text
Author                          : jfrostwood
Create Date                     : 2025:11:14 09:42:17+00:00
Creator                         : Microsoft Word
Title                           : The Wareville Gazette - Annual Report 2025
```

The important discovery was the Author field.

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

I returned to the Gazette Contributor Archive page and searched for:

```text
jfrostwood
```

The archive contained several employee profiles:

| Username | Staff member |
|---|---|
| `mholloway` | Marguerite Holloway |
| `jfrostwood` | Jamie Frostwood |
| `pdanniston` | Priya Danniston |
| `amarchetti` | Ade Marchetti |

The username matched the profile of **Jamie Frostwood**.

The profile revealed that Jamie:

- Has written for the Gazette since 2019.
- Took over the features desk in 2023.
- Covers the town council.
- Covers the harbour redevelopment.
- Covers the winter markets.
- Is a keen sea swimmer and reluctant cyclist.

This demonstrated how metadata can be used as a starting point to discover additional publicly available personal information.

**Question 3:** Which member of Gazette staff does that username belong to?

**Answer:**

```text
Jamie Frostwood
```

## 5. Task 3 — What the Town Gave Away

The final section explains the central lesson of the investigation.

None of the individual actions appeared particularly dangerous:

1. The Gazette published a staff page.
2. An annual report was uploaded with its metadata intact.
3. An employee reused a familiar username.

However, combining these details exposed valuable information.

An attacker could use this information to create a more believable phishing email targeting a particular employee.

### Security recommendations

| Risk | Recommended protection |
|---|---|
| Excessive employee information | Review what is publicly displayed |
| Exposed PDF metadata | Remove unnecessary metadata before publishing |
| Username reuse | Avoid reusing identifiable usernames across unrelated services |
| Unprotected directories | Apply authentication and access controls |
| Targeted phishing | Train employees to verify unexpected requests |

## 6. Final Answers

| Question | Answer |
|---|---|
| 1. File used to tell search engines which pages to skip | `robots.txt` |
| 2. Username in annual report metadata | `jfrostwood` |
| 3. Gazette staff member | `Jamie Frostwood` |

## 7. Tools and Techniques

| Tool / Technique | Purpose |
|---|---|
| Firefox | Explore the Gazette website |
| `robots.txt` | Discover crawler-excluded paths |
| ExifTool | Extract PDF metadata |
| Username investigation | Match a username to a public profile |
| OSINT | Collect and correlate public information |

## 8. Key Takeaways

- OSINT helps security professionals understand what information is publicly exposed.
- `robots.txt` is not a security mechanism.
- PDF metadata can expose author information and timestamps.
- Reused usernames can connect different public profiles.
- Individually harmless information can become valuable when combined.
- Organisations should review public information and strip unnecessary metadata before publishing files.

## 9. Advent of Cyber 2026 Progress

- [x] Day 01 — Who's Home?
- [x] Day 02 — Key Under the Mat
- [x] Day 03 — Gone Phishing
- [x] Day 04 — /home Alone
- [ ] Day 05 — Open House (investigation answers confirmed; final room completion pending)

**Previously confirmed completed rooms: 4/24.**

---

*Personal learning notes from TryHackMe Advent of Cyber 2026 — Open House.*

#TryHackMe #AdventOfCyber2026 #OSINT #CyberSecurity #Phishing
