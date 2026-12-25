---
title: "SQ7: Peak 404 Cryptography and Privilege Escalation"
description: "Follow the red and blue paths through web, cryptographic and Linux challenges, with verified findings and seven accepted flags."
permalink: /side-quests/sq7-peak-404/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "Cypher Creek"
  - "SideQuest"
  - "Boot2Root"
---

# SQ7: Peak 404 Cryptography and Privilege Escalation

## Learning focus

The red and blue paths show how web, cryptographic and Linux weaknesses lead to separate base-permit findings. The final seven accepted flags should be read as verified checkpoints, not as one continuous exploit claim.

<p align="center">
&#x20; <img src="https://img.shields.io/badge/TryHackMe-SideQuest%207-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe SQ7" />
&#x20; <img src="https://img.shields.io/badge/Difficulty-Hard-orange?style=for-the-badge" alt="Hard difficulty" />
&#x20; <img src="https://img.shields.io/badge/Category-Boot2Root-blue?style=for-the-badge" alt="Boot2Root" />
&#x20; <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Completed" />
&#x20; <img src="https://img.shields.io/badge/Flags-7%2F7-brightgreen?style=for-the-badge" alt="Seven flags captured" />
</p>

> Two climbers. Two paths. One dark beacon.
>
> Trade your way up Peak 404 and light the Aurora Beacon before Christmas Eve.

---

## 📌 Room Information

| Field               | Details                                                                      |
| ------------------- | ---------------------------------------------------------------------------- |
| Platform            | TryHackMe                                                                    |
| Event               | Advent of Cyber 2026 – Cypher Creek SideQuests                               |
| Room                | SQ7 – Peak 404: Summit Not Found                                             |
| Category            | Boot2Root                                                                    |
| Difficulty          | Hard                                                                         |
| Points              | 90                                                                           |
| Completion          | 100%                                                                         |
| Flags               | 7/7                                                                          |
| Investigation Areas | Web Security, Cryptography, Linux, Binary Exploitation, Privilege Escalation |

**Room:** https://tryhackme.com/room/sq7-peak404-hb8ahdfo

---

## 🎯 1. Objective and Scenario

The Aurora Beacon at the summit of Peak 404 had gone dark. Summit Station, the outpost responsible for keeping it operational, was divided into two interconnected paths: RED and BLUE.

Each route contained information required by the other. Progress depended on understanding both paths, obtaining the necessary permits, and exchanging information to reach the summit.

### Objectives

- Obtain the RED and BLUE base permits.
- Clear Camp Red and Camp Blue.
- Reach High Camp Red and High Camp Blue.
- Recover both engineer flags.
- Coordinate the two paths at the summit.
- Release the final summit mechanism and restore the Aurora Beacon.

I completed the room with all seven flags accepted by TryHackMe.

---

## 🧰 2. Tools and Environment

| Tool / Component        | Purpose                                                                      |
| ----------------------- | ---------------------------------------------------------------------------- |
| Nmap                    | Port scanning and service enumeration                                        |
| Browser                 | Web application investigation                                                |
| Browser Developer Tools | Inspect application requests and responses                                   |
| curl                    | Send and inspect HTTP requests                                               |
| Python 3                | Data processing and custom protocol investigation                            |
| SSH                     | Access High Camp engineer environments                                       |
| Linux utilities         | File, permission, and process investigation                                  |
| Git                     | Review repository history and exposed configuration material                 |
| Redis CLI               | Not a core component of this room; not required for the seven Peak 404 flags |

### Lab Setup

Start the TryHackMe AttackBox and Lab Machine.

Set the target IP address supplied by TryHackMe:

```bash
export TARGET="YOUR_MACHINE_IP"
```

The Permit Office is the initial entry point:

```text
http://MACHINE_IP:8443
```

Replace `MACHINE_IP` with the dynamically assigned address from your active lab session.

---

### 🔍 3. Initial Reconnaissance

The first stage was identifying the available services and understanding the application's structure.

### 3.1 Initial Service Enumeration

```bash
nmap -Pn -n -sC -sV -p 22,8080,8443 "$TARGET"
```

For a full TCP port scan:

```bash
nmap -Pn -n -p- --open -T4 "$TARGET" -oN full-port-scan.txt
```

After identifying additional open ports, enumerate their services:

```bash
nmap -Pn -n -sC -sV -p <DISCOVERED_PORTS> "$TARGET" -oN service-scan.txt
```

### 3.2 Main Application Entry Points

| Port | Component          | Purpose                              |
| ---: | ------------------ | ------------------------------------ |
| 8080 | Summit Station     | Main web application                 |
| 8443 | Permit Office      | Permit and expedition management     |
| 9100 | RED Sensor         | Custom RED-side binary communication |
| 9101 | RED Admin          | Station administration               |
| 9200 | BLUE Route Planner | BLUE-side route processing           |
| 2201 | High Camp RED      | RED engineer SSH environment         |
| 2202 | High Camp BLUE     | BLUE engineer SSH environment        |
| 9400 | RED Key Lock       | Summit coordination                  |
| 9401 | BLUE Key Lock      | Summit coordination                  |

Note: Service availability can depend on the stage of the challenge and the active lab instance. Verify open ports against your own enumeration instead of assuming every service is externally accessible immediately.

### Key Observation

Peak 404 was not a traditional single-path Boot2Root challenge.

It required investigation of separate but interconnected RED and BLUE components. A finding on one path could provide information needed to progress through the other.

---

## 🗺️ 4. Challenge Architecture

The challenge was divided into four major phases.

| Phase     | RED Path                                       | BLUE Path                               |
| --------- | ---------------------------------------------- | --------------------------------------- |
| Base Camp | Unicode Homoglyph / Identity Canonicalisation  | MD5 Length Extension                    |
| Camp      | Blind SQL Injection                            | Integer Truncation and Heap Disclosure  |
| High Camp | Signed Configuration Include and Symlink Abuse | PID Reuse and Race Condition            |
| Summit    | Two-key coordination                           | Two-key coordination and Use-After-Free |

The progression involved multiple vulnerabilities across application logic, cryptographic implementation, filesystem operations, process verification, and memory management.

---

## 🔴 5. RED Path — Base Permit

**Vulnerability: Unicode Homoglyph and Inconsistent Identity Canonicalisation**

The RED base stage exposed a mismatch between how the application handled visually similar Unicode characters during registration and authentication.

Unicode characters can look identical while having different underlying code points and byte representations.

The investigation focused on:

- Comparing the identity used during account registration with the identity used during authentication.
- Recognising that visually similar strings are not necessarily identical.
- Understanding inconsistent Unicode normalisation across authentication components.
- Identifying an identity collision in the privileged expedition workflow.
- Accessing the RED-side functionality and obtaining the base permit.

The username format documented during the investigation used full-width Unicode characters:

```text
ｅｘｐｅｄｉｔｉｏｎ.ｌｅａｄ
```

### Technical Concepts

- Unicode normalisation.
- Homoglyph characters.
- Authentication logic flaws.
- Username canonicalisation.
- Identity collisions.
- Access-control weaknesses.

### Defensive Perspective

Applications should consistently normalise usernames before:

- Validation.
- Uniqueness checking.
- Database storage.
- Authentication.
- Authorisation.

Visual similarity should never be the only basis for identifying an account.

### 🚩 RED Base Permit

```text
THM{peak404_base_red_9de94c726419}
```

---

## 🔵 6. BLUE Path — Base Permit

**Vulnerability: MD5 Length Extension Attack**

The BLUE base stage used a secret-prefix MD5 construction for message authentication.

The general form of this unsafe construction is:

```text
MD5(secret || message)
```

MD5 is not designed to be used directly as a message authentication code.

Because of its Merkle–Damgård construction, MD5 is susceptible to length-extension attacks when used in this manner.

### Investigation

The challenge involved understanding how the application's signature mechanism worked.

The important concepts were:

- Identifying the signed message.
- Understanding how the secret-prefix construction was used.
- Recognising the length-extension property of MD5.
- Extending a valid signed message without knowing the original secret.
- Reaching the BLUE-side functionality and recovering the base permit.

### Technical Concepts

- MD5.
- Merkle–Damgård construction.
- Length-extension attacks.
- Signed messages.
- Session manipulation.
- HMAC authentication.

### Defensive Perspective

Do not use:

```text
MD5(secret || message)
```

Use a properly implemented HMAC construction with a modern hash function, such as:

```text
HMAC-SHA-256
```

Use established cryptographic libraries rather than creating custom authentication algorithms.

### 🚩 BLUE Base Permit

```text
THM{peak404_base_blue_c1d196d682ce}
```

---

## 🔴 7. RED Path — Camp Red

**Vulnerability: Blind SQL Injection**

The RED camp stage involved the route-planning functionality.

The application processed route and waypoint data. Differences in the application's responses revealed whether particular database conditions were true or false.

This behaviour created a blind SQL injection oracle.

### Investigation

The investigation involved:

1. Examining the route-planning functionality.
2. Identifying application responses that depended on database conditions.
3. Recognising the behaviour as blind SQL injection.
4. Investigating database information through the response differences.
5. Recovering the station-enrolment information required by the RED administration workflow.
6. Using the administrative functionality to obtain the Camp Red permit.

### Technical Concepts

- Blind SQL Injection.
- Boolean-based response analysis.
- Database enumeration.
- Input validation.
- Cross-service trust weaknesses.
- Administrative workflow security.

### Defensive Perspective

The application should use parameterised SQL queries and avoid directly inserting untrusted values into database statements.

Additional protections include:

- Strict input validation.
- Least-privileged database accounts.
- Secure database error handling.
- Monitoring unusual request patterns.
- Separating administrative operations from public-facing functionality.

### 🚩 Camp Red Permit

```text
THM{peak404_camp_red_6cdb09b25060}
```

---

## 🔵 8. BLUE Path — Camp Blue

**Vulnerability: Integer Truncation and Heap Memory Disclosure**

The BLUE route involved a custom binary communication protocol identified as:

```text
MST1
```

The protocol processing logic contained weaknesses in its handling of packet lengths.

Integer truncation can occur when a value is converted into a smaller integer type. If validation is performed using an incorrectly truncated value, the application may validate a different length from the one it actually processes.

### Investigation Findings

The challenge involved the following concepts:

- Custom binary protocol analysis.
- Packet-length validation.
- Integer truncation.
- Heap-memory disclosure.
- Exposure of sensitive signing material.
- Signed file-reference functionality.
- Unintended file access.

The heap disclosure exposed information that was useful for progressing through the BLUE-side workflow.

The recovered signing material was relevant to the signed file-reference mechanism, which could be abused to access an unintended permit file.

### Technical Concepts

| Concept                 | Security Impact                         |
| ----------------------- | --------------------------------------- |
| Integer truncation      | Incorrect length validation             |
| Unsafe packet handling  | Unexpected processing of malformed data |
| Heap disclosure         | Exposure of stale memory                |
| Signing-key exposure    | Weakening of cryptographic trust        |
| File-reference weakness | Unauthorised file access                |

### Defensive Perspective

Developers should:

- Validate lengths before converting integer types.
- Use safe arithmetic and overflow checks.
- Enforce maximum packet sizes.
- Initialise memory before returning it.
- Avoid exposing stale heap contents.
- Restrict file access to canonicalised, approved paths.
- Protect signing material from disclosure.

### 🚩 Camp Blue Permit

```text
THM{peak404_camp_blue_3485b9722120}
```

---

## 🔴 9. RED Path — High Camp

**Vulnerability: Signed Configuration Include and Symlink Abuse**

The RED High Camp stage involved a privileged configuration-import mechanism.

The importer processed signed configuration data containing include directives. However, its handling of configuration files and symbolic links created an opportunity for a low-privileged user to influence filesystem operations performed by a privileged process.

### Investigation Findings

The important security concepts were:

- Signed configuration imports.
- Include directives.
- Privileged file operations.
- Symbolic-link handling.
- SSH public-key placement.
- Linux privilege boundaries.

Information obtained through the connected challenge path was needed to prepare an accepted configuration.

The unsafe filesystem handling allowed SSH public-key material to be introduced into the `engineer-red` account's authorised-key location.

SSH access to High Camp RED then exposed the engineer flag.

### Technical Concepts

- Symlink abuse.
- File permission weaknesses.
- Signed configuration files.
- Privileged file operations.
- SSH authentication.
- Linux privilege escalation.

### Defensive Perspective

Privileged file importers should:

- Reject untrusted filesystem paths.
- Canonicalise and validate paths.
- Avoid following attacker-controlled symbolic links.
- Use safe file-opening APIs.
- Apply strict directory permissions.
- Validate signed configuration data completely.
- Avoid giving untrusted users influence over privileged file operations.

### 🚩 High Camp RED — engineer-red

```text
THM{peak404_red_rope_engineer_cb5df9b32072}
```

---

## 🔵 10. BLUE Path — High Camp

**Vulnerability: PID Reuse and Race Condition**

The BLUE High Camp stage involved a maintenance service that communicated through a local Unix-domain socket.

Its process-verification logic relied on a recently spawned helper process PID.

A PID is not a permanent process identity. Operating systems can reuse process identifiers after processes terminate.

Therefore, relying only on a PID for authorisation can create process-identity and race-condition weaknesses.

### Investigation Findings

The important observations included:

- A maintenance service communicating through a Unix-domain socket.
- PID-based process verification.
- PID reuse as a security concern.
- A race condition in the verification workflow.
- Signing material exposed through repository history.
- An engineer-level maintenance operation.

Combining the recovered signing information with the process-verification weakness enabled progression into the BLUE engineer environment.

SSH access to High Camp BLUE exposed the second engineer flag.

### Technical Concepts

- Process identifiers.
- PID reuse.
- Race conditions.
- Unix-domain sockets.
- Process authentication.
- Git history investigation.
- Secret exposure.
- Privilege escalation.

### Defensive Perspective

Avoid authenticating processes using PID values alone.

Use kernel-provided peer credentials and securely bind authorisation to the actual process identity.

Also:

- Scan repositories for secrets.
- Rotate credentials exposed in repository history.
- Remove unnecessary access to maintenance services.
- Apply least privilege.
- Monitor privileged maintenance operations.
- Secure local IPC mechanisms.

### 🚩 High Camp BLUE — engineer-blue

```text
THM{peak404_blue_rope_engineer_e30359c97d46}
```

---

## 🏔️ 11. Summit — Aurora Beacon Release

**Vulnerability: Use-After-Free (UAF)**

The final phase required coordination between the two engineer paths.

The summit exposed separate RED and BLUE key-lock components.

| Port | Component     | Role                           |
| ---: | ------------- | ------------------------------ |
| 9400 | RED Key Lock  | RED-side release coordination  |
| 9401 | BLUE Key Lock | BLUE-side release coordination |

Both engineer paths needed to satisfy their respective release conditions.

### Final Investigation

The summit release mechanism contained a Use-After-Free vulnerability.

A Use-After-Free occurs when a program accesses memory through a pointer after the object occupying that memory has already been freed.

The investigation involved understanding:

- Object lifetime.
- Memory ownership.
- Heap allocation and deallocation.
- Stale references.
- The two-sided release mechanism.
- Privileged release behaviour.

The final stage required coordinating the two engineer paths and reaching the summit release condition.

Once the mechanism successfully released, the summit flag became available.

### Technical Concepts

- Heap memory management.
- Use-After-Free.
- Memory ownership.
- Object lifetime.
- Race conditions.
- Multi-stage exploitation.
- Two-party coordination.

### Defensive Perspective

Developers should:

- Maintain clear memory ownership.
- Invalidate references after freeing memory.
- Avoid using stale object references.
- Apply memory-safe programming practices.
- Use appropriate runtime and compiler protections.
- Test sensitive release mechanisms for race conditions.

### 🚩 Summit Flag

```text
THM{peak404_twin_anchor_released_82f673c3aa20}
```

---

## 🚩 12. All Seven Accepted Flags

All seven flags were successfully submitted and accepted by TryHackMe.

|  # | Objective                      | Accepted Flag                                    |
| -: | ------------------------------ | ------------------------------------------------ |
|  1 | RED Base Permit                | `THM{peak404_base_red_9de94c726419}`             |
|  2 | BLUE Base Permit               | `THM{peak404_base_blue_c1d196d682ce}`            |
|  3 | Camp Red                       | `THM{peak404_camp_red_6cdb09b25060}`             |
|  4 | Camp Blue                      | `THM{peak404_camp_blue_3485b9722120}`            |
|  5 | High Camp RED — engineer-red   | `THM{peak404_red_rope_engineer_cb5df9b32072}`    |
|  6 | High Camp BLUE — engineer-blue | `THM{peak404_blue_rope_engineer_e30359c97d46}`   |
|  7 | Summit                         | `THM{peak404_twin_anchor_released_82f673c3aa20}` |

<details>
<summary>🔐 Click to reveal all seven flags</summary>

```text
THM{peak404_base_red_9de94c726419}
THM{peak404_base_blue_c1d196d682ce}
THM{peak404_camp_red_6cdb09b25060}
THM{peak404_camp_blue_3485b9722120}
THM{peak404_red_rope_engineer_cb5df9b32072}
THM{peak404_blue_rope_engineer_e30359c97d46}
THM{peak404_twin_anchor_released_82f673c3aa20}
```

</details>

**Final Result: 7/7 Flags — 100% Completion — 90 Points.**

---

## 🔗 13. Complete Attack-Path Overview

```text
                       PEAK 404
                           |
             +-------------+-------------+
             |                           |
         RED PATH                    BLUE PATH
             |                           |
   Unicode identity issue        MD5 length extension
             |                           |
      RED Base Permit             BLUE Base Permit
             |                           |
    Blind SQL Injection         MST1 Binary Protocol
             |                           |
      RED Camp Permit            Heap Memory Disclosure
             |                           |
  Signed Config Include          PID Reuse / Race Condition
      + Symlink Abuse             + Exposed Signing Key
             |                           |
     Engineer-RED Access          Engineer-BLUE Access
             |                           |
             +-------------+-------------+
                           |
                  Two-Key Coordination
                           |
                   Summit Release
                           |
                     Use-After-Free
                           |
                      SUMMIT FLAG
                           |
                  AURORA BEACON LIT
```

---

## 🛡️ 14. SOC Analyst / Blue Team Perspective

Peak 404 demonstrates how multiple weaknesses across different services can be chained into a larger compromise.

For a SOC analyst, it is important to correlate web requests, application behaviour, file operations, authentication events, and process activity rather than investigating every alert in isolation.

## 14.1 Detection Opportunities

| Vulnerability                   | What to Monitor                                                       |
| ------------------------------- | --------------------------------------------------------------------- |
| Unicode identity collision      | Confusable usernames and unusual identity-normalisation behaviour     |
| MD5 length extension            | Unexpected signature validation failures and modified signed messages |
| Blind SQL injection             | Repeated boolean-like requests and unusual database errors            |
| Integer truncation              | Malformed packet lengths and abnormal protocol messages               |
| Heap disclosure                 | Unexpected response sizes and possible sensitive-memory exposure      |
| File-reference weakness         | Path traversal attempts and unexpected file access                    |
| Symlink abuse                   | Privileged file operations involving unexpected paths                 |
| PID reuse                       | Unusual maintenance requests and process identity mismatches          |
| Git secret exposure             | Secret-scanning alerts and suspicious use of exposed credentials      |
| Use-After-Free                  | Crashes, allocator anomalies, and unexpected service restarts         |
| Service trust-boundary failures | Unexpected connections between internal components                    |

## 14.2 SOC Investigation Checklist

When investigating an incident involving these weakness categories:

1. Identify the affected application and service.
2. Establish the source IP, destination, and investigation time window.
3. Preserve relevant application and system logs.
4. Correlate suspicious HTTP requests with process-creation events.
5. Review privileged file modifications.
6. Investigate changes to SSH authorised-key files.
7. Review unusual maintenance-service activity.
8. Identify exposed credentials or signing material.
9. Check for unexpected service-to-service communication.
10. Document the attack path, impact, and recommended remediation.

## 14.3 Defensive Recommendations

| Area             | Recommended Control                                       |
| ---------------- | --------------------------------------------------------- |
| Authentication   | Consistent identity normalisation                         |
| Cryptography     | HMAC-SHA-256 instead of secret-prefix MD5                 |
| Database         | Parameterised SQL queries                                 |
| Binary Protocol  | Strict packet-length and bounds validation                |
| Memory Security  | Safe object lifetime and initialised buffers              |
| File Operations  | Canonical path validation and safe file handling          |
| SSH              | Secure key management and least privilege                 |
| Process Security | Kernel-based process identity verification                |
| Source Control   | Secret scanning and credential rotation                   |
| Infrastructure   | Network segmentation and least-privilege service accounts |

---

## 🧠 15. Technical Skills Practised

| Domain                  | Concepts Learned                                  |
| ----------------------- | ------------------------------------------------- |
| Web Security            | Authentication weaknesses, blind SQL injection    |
| Identity Security       | Unicode normalisation and homoglyphs              |
| Cryptography            | MD5, length extension, HMAC                       |
| Linux Security          | SSH, file permissions, symlink abuse              |
| Binary Security         | Custom protocol analysis, integer truncation      |
| Memory Security         | Heap disclosure and Use-After-Free                |
| Process Security        | PID reuse, race conditions, Unix sockets          |
| Source Control Security | Git history and exposed secrets                   |
| Infrastructure Security | Service trust boundaries and privilege separation |
| SOC / Blue Team         | Monitoring, investigation, detection, mitigation  |

---

## 📚 16. Key Takeaways

The biggest lesson from Peak 404 was understanding how several independent weaknesses can combine into a complete compromise.

I gained a better understanding of:

1. How inconsistent identity handling can affect authentication.
2. Why custom cryptographic constructions are dangerous.
3. How blind SQL injection can expose database information.
4. Why packet-length validation and integer conversions matter.
5. How heap-memory disclosure can expose sensitive information.
6. Why privileged file operations must handle symbolic links safely.
7. Why a PID alone is not a reliable process identity.
8. How credentials can remain exposed in Git history.
9. How Use-After-Free vulnerabilities affect memory safety.
10. Why secure service boundaries and least privilege are important.

This challenge strengthened my understanding of practical penetration testing, vulnerability analysis, secure development, and defensive security.

---

## ✅ 17. Completion Summary

<p align="center">   <img src="https://img.shields.io/badge/SQ7-Peak%20404-red?style=for-the-badge" alt="SQ7 Peak 404" />   <img src="https://img.shields.io/badge/Completion-100%25-brightgreen?style=for-the-badge" alt="100 percent" />   <img src="https://img.shields.io/badge/Flags-7%2F7-success?style=for-the-badge" alt="7 of 7 flags" />   <img src="https://img.shields.io/badge/Points-90-purple?style=for-the-badge" alt="90 points" /> </p>

| Achievement      | Result     |
| ---------------- | ---------- |
| RED Base Permit  | ✅ Captured |
| BLUE Base Permit | ✅ Captured |
| Camp Red         | ✅ Captured |
| Camp Blue        | ✅ Captured |
| High Camp RED    | ✅ Captured |
| High Camp BLUE   | ✅ Captured |
| Summit           | ✅ Captured |
| Total Flags      | **7/7**    |
| Room Completion  | **100%**   |
| Points Earned    | **90**     |

**Status: COMPLETED ✅**

---

## 📸 18. Screenshots and Lab Evidence

Screenshots should be added from the actual completed lab session.

Recommended directory structure:

```text
side-quests/
└── sq7-peak-404/
    ├── index.md
    └── screenshots/
        ├── room-completed.png
        ├── initial-enumeration.png
        ├── red-base-camp.png
        ├── blue-base-camp.png
        ├── camp-red.png
        ├── camp-blue.png
        ├── high-camp-red.png
        ├── high-camp-blue.png
        └── summit.png
```

Only upload screenshots captured during your own lab session.

Do not publish VPN configuration files, private keys, passwords, session cookies, or other sensitive information.

---

## 🔗 19. References

- [TryHackMe — SQ7: Peak 404](https://tryhackme.com/room/sq7-peak404-hb8ahdfo)
- [TryHackMe](https://tryhackme.com/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

## ⚠️ Disclaimer

This writeup documents an educational exercise completed in the authorised TryHackMe lab environment.

The techniques and vulnerabilities described are intended for cybersecurity education, defensive understanding, and authorised security testing only.

Do not test these techniques against systems without explicit permission.

---

<p align="center">   <b>🏔️ Peak 404 — All Seven Flags Recovered!</b>   <br />   Learn by building. Understand by breaking. Improve by securing. 🔐 </p>

<p align="center">   #TryHackMe #AdventOfCyber2026 #Peak404 #CyberSecurity #EthicalHacking #WebSecurity #LinuxSecurity #Cryptography #BinaryExploitation #SOCAnalyst #BlueTeam </p>

---

## Related write-ups

[Cypher Creek SideQuest index](../../index.md) · [Previous SideQuest: SQ6](../sq6-the-matryoshka/index.md) · [Day 24 final showdown](../../day-24/index.md) · [Next SideQuest: SQ8](../sq8-the-stream/index.md)
