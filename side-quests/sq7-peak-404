# 🏔️ TryHackMe – SQ7: Peak 404 | Summit Not Found

![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-red?style=for-the-badge&logo=tryhackme)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Boot2Root-blue?style=for-the-badge)
![Flags](https://img.shields.io/badge/Flags-7%2F7-brightgreen?style=for-the-badge)

> Two climbers. Two paths. One dark beacon.
>
> Trade your way up Peak 404 and light the Aurora Beacon before Christmas Eve.

## 📌 Room Information

| Detail | Information |
|---|---|
| Platform | TryHackMe |
| Room | SQ7: Peak 404 – Summit Not Found |
| Category | Boot2Root |
| Difficulty | Hard (as displayed during my session) |
| Room Points | 90 |
| Completion | 100% |
| Flags Captured | 7/7 |
| Learning Areas | Web Security, Cryptography, Linux, Binary Exploitation |

🔗 **Room:** https://tryhackme.com/room/sq7-peak404-hb8ahdfo

---

## 🎯 Objectives

The mission involved climbing two interconnected paths, RED and BLUE, where each route contained information required to progress through the other.

- Obtain the RED and BLUE base permits.
- Clear Camp Red and Camp Blue.
- Compromise High Camp Red and High Camp Blue.
- Obtain both engineer flags.
- Coordinate both paths to reach the summit.
- Light the Aurora Beacon.

## 🗺️ Challenge Structure

The room was divided into four major phases.

| Phase | RED Path | BLUE Path |
|---|---|---|
| Base Camp | Unicode Homoglyph Attack | MD5 Length Extension |
| Camp | Blind SQL Injection | Binary Protocol & Heap Disclosure |
| High Camp | Signed Include & Symlink Abuse | PID Reuse Race Condition |
| Summit | Two-key coordination | Two-key coordination |

## 🔎 1. Reconnaissance

The first step was identifying the exposed services and understanding the application structure.

The Permit Office was accessible at:

```text
http://MACHINE_IP:8443
```

Initial enumeration:

```bash
export IP=YOUR_MACHINE_IP

nmap -Pn -sV -p 8080,8443,9100,9101,9200,9400,9401,2201,2202 "$IP"
```

### Service Mapping

| Port | Component | Purpose |
|---|---|---|
| 8080 | Summit Station | Web application |
| 8443 | Permit Office | Permit management |
| 9100 | RED Sensor | Binary communication |
| 9101 | RED Admin | Station administration |
| 9200 | BLUE Route Planner | GPX processing |
| 2201 | High Camp RED | SSH access |
| 2202 | High Camp BLUE | SSH access |
| 9400 | RED Key Lock | Summit synchronization |
| 9401 | BLUE Key Lock | Summit synchronization |

---

## 🔴 2. RED Path – Base Permit

**Vulnerability: Unicode Homoglyph / Account Canonicalisation**

The registration and authentication workflows handled Unicode characters inconsistently.

A visually similar username could be registered using full-width characters:

```text
ｅｘｐｅｄｉｔｉｏｎ.ｌｅａｄ
```

The application treated the Unicode username differently during registration and authentication.

This identity canonicalisation mismatch enabled access to the privileged expedition account.

The incident report provided the RED base permit attachment.

**Key Learning:**
- Unicode normalization
- Authentication logic flaws
- Account identity collisions
- Secure username validation

---

## 🔵 3. BLUE Path – Base Permit

**Vulnerability: MD5 Length Extension Attack**

The session authentication mechanism used a secret-prefix MD5 construction.

This was vulnerable because MD5 is not designed to be used directly as a message authentication code.

The attack involved extending a valid signed message to modify session information.

The forged session granted access to the Quartermaster functionality, where the BLUE base permit was available.

**Key Learning:**
- MD5 internals
- Length extension attacks
- Session manipulation
- HMAC-based authentication

---

## 🔴 4. RED Path – Camp Permit

**Vulnerability: Blind SQL Injection**

The BLUE route planner processed uploaded GPX data.

Waypoint values were incorporated into database queries, and the application returned different responses depending on whether a condition was true or false.

This created a blind SQL injection oracle.

The database information was used to recover the station enrollment secret.

The RED station administration service then allowed station enrollment and diagnostic operations.

The diagnostic inventory exposed the Camp RED permit.

**Key Learning:**
- Blind SQL Injection
- SQLite enumeration
- Database information extraction
- HMAC authentication
- Cross-service trust weaknesses

---

## 🔵 5. BLUE Path – Camp Permit

**Vulnerability: Integer Truncation & Heap Disclosure**

The RED sensor used a custom binary protocol named `MST1`.

Its packet validation involved length calculations that could overflow or truncate due to an insufficient integer width.

This caused an incorrect payload-length validation and exposed stale heap memory.

The leaked memory contained sensitive signing-key material.

The recovered key was then used with the route planner's file-reference functionality.

A directory traversal weakness allowed access to an unintended permit file through the signed publishing workflow.

**Key Learning:**
- Binary protocol analysis
- Integer truncation
- Heap memory disclosure
- Cryptographic signing keys
- Directory traversal
- File access control

---

## 🔴 6. RED Path – High Camp

**Vulnerability: Signed Configuration Include & Symlink Abuse**

The RED-side privileged configuration importer processed signed include directives.

Its template handling and symlink resolution allowed a low-privileged user to influence files accessed by a privileged process.

Information from the BLUE route was required to construct an accepted signed configuration.

The weakness ultimately allowed SSH public-key material to be placed in the `engineer-red` account's authorized keys.

SSH access to High Camp RED revealed the engineer flag.

**Key Learning:**
- Privileged file operations
- Signed configuration imports
- Symbolic link attacks
- SSH authentication
- Linux privilege boundaries

---

## 🔵 7. BLUE Path – High Camp

**Vulnerability: PID Reuse / Race Condition**

The BLUE route contained a maintenance service communicating through a local Unix socket.

Its authentication logic relied on a recently spawned helper process PID.

However, process identifiers can be reused, making PID-based authorization unsafe.

The maintenance signing key was also exposed through repository history.

Combining the recovered signing material with the PID-reuse weakness allowed the maintenance operation to run with engineer-level privileges.

SSH access to High Camp BLUE revealed the second engineer flag.

**Key Learning:**
- Race conditions
- PID reuse
- Unix domain sockets
- Process authentication
- Git history secret exposure
- Linux privilege escalation

---

## 🏔️ 8. Final Summit – Aurora Beacon

The final phase required cooperation between the two engineer paths.

The Key Lock service exposed two independent endpoints:

| Port | Role |
|---|---|
| 9400 | RED Engineer |
| 9401 | BLUE Engineer |

Both sides needed to coordinate their operations to satisfy the summit release conditions.

The final vulnerability involved a **Use-After-Free (UAF)** condition in the release mechanism.

A previously freed policy object could be reused through attacker-controlled data, affecting the privileged release operation.

By coordinating the two engineer paths and exploiting the memory-management weakness, the final summit flag became accessible.

**Key Learning:**
- Heap memory management
- Use-After-Free vulnerabilities
- Race conditions
- Privileged process behavior
- Multi-stage exploitation
- Two-party synchronization

---

## 🚩 9. Flag Collection – 7/7

All seven flags were obtained for the completed room.

| # | Challenge | Flag |
|---|---|---|
| 1 | RED Base Permit | `THM{peak404_base_red_9de94c726419}` |
| 2 | BLUE Base Permit | `THM{peak404_base_blue_c1d196d682ce}` |
| 3 | Camp RED | `THM{peak404_camp_red_6cdb09b25060}` |
| 4 | Camp BLUE | `THM{peak404_camp_blue_3485b9722120}` |
| 5 | High Camp RED | `THM{peak404_red_rope_engineer_cb5df9b32072}` |
| 6 | High Camp BLUE | `THM{peak404_blue_rope_engineer_e30359c97d46}` |
| 7 | Summit | `THM{peak404_twin_anchor_released_82f673c3aa20}` |

**Final Result: 7/7 Flags – Room Completed 100%.**

---

## 🧠 10. Technical Skills Practiced

This challenge provided hands-on exposure to several important cybersecurity concepts.

### Web Application Security
- Authentication bypass
- Unicode canonicalisation issues
- Blind SQL injection
- Session manipulation
- Directory traversal

### Cryptography
- MD5 length extension
- HMAC authentication
- Signed configuration validation
- Secret-key exposure

### Linux Security
- SSH authentication
- Symlink attacks
- Privileged file handling
- Unix domain sockets
- Process management

### Binary Exploitation
- Custom binary protocol analysis
- Integer truncation
- Heap disclosure
- Use-After-Free
- Race conditions

### Security Analysis
- Reconnaissance
- Service enumeration
- Attack-chain identification
- Cross-service vulnerabilities
- Privilege escalation

---

## 🛡️ 11. Blue Team Perspective – What Should Be Fixed?

| Vulnerability | Recommended Mitigation |
|---|---|
| Unicode account collision | Normalize identities consistently |
| MD5 prefix authentication | Use HMAC-SHA-256 |
| Blind SQL injection | Use parameterized SQL queries |
| Integer truncation | Apply bounds checks and safe integer arithmetic |
| Heap disclosure | Initialize buffers and validate packet lengths |
| Directory traversal | Enforce canonical path restrictions |
| Symlink abuse | Restrict privileged file access and use safe file-opening methods |
| PID reuse | Authenticate processes using kernel-provided credentials |
| Use-After-Free | Correct memory ownership and object lifetimes |

These issues also provide useful indicators for security monitoring, application logging, and incident-response investigations.

---

## 📚 12. Key Takeaways

The biggest lesson from Peak 404 was understanding how several seemingly independent vulnerabilities can be chained into a complete compromise.

I gained a better understanding of:

1. How authentication and cryptographic implementation weaknesses can expose privileged functionality.
2. How web vulnerabilities can affect other services in the same environment.
3. Why binary protocol validation and memory safety matter.
4. How Linux file permissions, symlinks, processes, and SSH authentication affect system security.
5. Why secure coding and defensive monitoring are essential.

This challenge strengthened my interest in practical penetration testing, vulnerability analysis, and Blue Team security.

---

## 🔗 13. References

- [TryHackMe – SQ7: Peak 404](https://tryhackme.com/room/sq7-peak404-hb8ahdfo)
- [TryHackMe](https://tryhackme.com/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

## 📸 14. Lab Evidence

Add your own screenshots in this directory:

```text
SQ7-Peak-404/
│
├── index.md
│
└── screenshots/
    ├── room-completed.png
    ├── nmap-enumeration.png
    ├── red-path.png
    ├── blue-path.png
    ├── high-camp.png
    └── summit-beacon.png
```

> Only add screenshots you actually captured during your lab session. Never publish active VPN credentials, private keys, session cookies, or sensitive lab tokens.

---

**Lab Status: COMPLETED ✅**

*Learn by building. Understand by breaking. Improve by securing.*

— Arpit Kumar  
Information Technology Undergraduate | Cybersecurity & Full-Stack Development
