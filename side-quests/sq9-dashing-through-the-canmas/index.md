---
title: "SQ9: CAN-mas PHP, SQL and Automotive Security"
description: "Investigate PHP and SQL weaknesses, WAF handling and CAN-over-TCP diagnostics across a three-stage automotive boot-to-root challenge."
permalink: /side-quests/sq9-dashing-through-the-canmas/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "Cypher Creek"
  - "SideQuest"
  - "Automotive Security"
---

# SQ9: CAN-mas PHP, SQL and Automotive Security

## Learning focus

This three-stage challenge links application, network and diagnostic trust boundaries. CAN, ISO-TP and UDS observations are described in the context of an authorized simulator rather than as real-vehicle effects.

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-SideQuest-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe SideQuest">
  <img src="https://img.shields.io/badge/Difficulty-Insane-critical?style=for-the-badge" alt="Insane difficulty">
  <img src="https://img.shields.io/badge/Category-Boot2Root-blue?style=for-the-badge" alt="Boot2Root">
  <img src="https://img.shields.io/badge/Points-120-purple?style=for-the-badge" alt="120 points">
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Completed">
</p>

## Room information

| Field | Details |
|---|---|
| Platform | TryHackMe |
| Room | SQ9 — Dashing Through the CAN-mas |
| Difficulty | Insane |
| Category | Boot2Root |
| Points | 120 |
| Required flags | 3 |
| Completion | 100% |
| Status | Completed |

**Room:** https://tryhackme.com/room/sq9-dashing-through-the-canmas-gffgrw

## Overview

SQ9 — Dashing Through the CAN-mas is a multi-stage boot-to-root challenge that combines web application exploitation, network segmentation and automotive diagnostic protocols.

The investigation moves through three environments:

1. **PeakBoard:** A PHP dashboard with unsafe SQL handling and a vulnerable report-export mechanism.
2. **Creek Fleet Registry:** A Flask application protected by a WAF that does not inspect all request formats consistently.
3. **CAN Diagnostic Gateway:** A simulated automotive diagnostic environment using CAN-over-TCP, ISO-TP and UDS.

The challenge demonstrates how separate weaknesses can be chained together to cross trust boundaries.

### Evidence boundary

The three stages use simulated and authorised lab services. A database result, HTTP response or CAN frame establishes the behaviour of that stage; it does not prove an effect on a real vehicle or production network. CAN, ISO-TP and UDS terms below describe the diagnostic protocol used by the gateway, while the flags identify the verified checkpoints for this room.

## Answer summary — all three flags

| Question | Flag |
|---|---|
| Flag #1 | `THM{ch41n3d_pr1m1t1v3s_b34t_p0cs}` |
| Flag #2 | `THM{c0nt3nt_typ3_waf_byp4ss3d}` |
| Flag #3 | `THM{d14g_m0dul3_pwn3d_g4t3w4y}` |

<badge color="success">3/3 flags — 100% completed</badge>

---

## 1. Initial reconnaissance

Start the lab machine and scan the target:

```bash
export TARGET="MACHINE_IP"

nmap -Pn -sV -sC -p 80,443 "$TARGET"
```

The exposed web application is called:

```text
PeakBoard
```

It is a custom PHP dashboard for Cypher Creek Mountain Operations.

The application includes:

- Login functionality.
- A dashboard.
- A ticket tracker.
- A report exporter.

The important investigation areas are the login query, the way ticket data is stored and the way the report exporter loads files.

## 2. Stage 1 — PeakBoard

### 2.1 SQL injection in the login form

The login form builds a database query using user-controlled input without safely parameterising the username.

A quote and SQL comment can alter the authentication query.

Example test credentials:

```text
Username: admin' -- -
Password: x
```

The comment causes the remaining password-check portion of the query to be ignored.

A successful login redirects to the dashboard and provides an authenticated session.

**Security issue:** User input is concatenated into SQL instead of being passed through a parameterised query.

### 2.2 Stored PHP code in ticket data

PeakBoard includes a ticket tracker that accepts fields such as:

```text
subject
description
priority
```

The priority field is stored in the SQLite database without sufficient sanitisation.

The security problem becomes more serious when this stored value is combined with the report exporter.

The exporter accepts a template path and passes the resulting file to PHP `include()`.

The vulnerable logic is conceptually:

```php
$sanitizedTemplate = $_GET['template'];

$validatedReportPath =
    __DIR__ . '/templates/reports/' . $sanitizedTemplate;

if (file_exists($validatedReportPath)) {
    include($validatedReportPath);
}
```

There is no effective path allow-list or canonicalisation check.

### 2.3 Path traversal and database inclusion

The exporter can be made to resolve a path outside the intended report-template directory.

The SQLite database itself can be selected:

```text
../../data/peakboard.db
```

Because the database contains the PHP payload stored in the ticket record, including the database as a PHP file causes the embedded PHP block to execute.

The important relationship is:

```text
User-controlled ticket field
        ↓
Stored in SQLite
        ↓
Report exporter accepts a traversed path
        ↓
SQLite database is included by PHP
        ↓
Stored PHP code executes
```

This provides code execution in the context of the PHP application user.

### 2.4 Recover the first flag

The application includes a protected flag file that the normal web user cannot directly read.

The entrypoint script documents a root-owned background process that monitors:

```text
/tmp/pb_cache/readflag.trigger
```

When the correct token is supplied, the process runs the privileged flag-reading utility and writes the result to:

```text
/tmp/pb_cache/flag.out
```

The expected token is calculated using:

```text
SHA256("readflag:" + TRIGGER_SECRET)
```

The PHP-FPM configuration exposes the relevant trigger secret to the PHP worker environment.

The important steps are:

1. Inspect the application entrypoint.
2. Identify the root-owned trigger process.
3. Inspect the PHP-FPM environment configuration.
4. Recover the trigger secret.
5. Calculate the expected SHA-256 value.
6. Write the token to the watched trigger file.
7. Read the resulting `flag.out` file.

The background process removes the trigger file after checking it, so the trigger must be submitted in a way that the process can read.

### Flag #1

```text
THM{ch41n3d_pr1m1t1v3s_b34t_p0cs}
```

### 2.5 Root access and the reused password

The application entrypoint also reveals a password-reuse issue.

The same password is used for the `root` account inside the PeakBoard container and the fleet-sync service account.

The credential identified in the lab is:

```text
Username: svc_waf
Password: Nx_W@F_Acc3ss!_8832
```

This grants root access inside the container when used with the local root account.

Root is important because it provides the network capability needed to install a route to the vehicle diagnostic network.

**Security issue:** Password reuse allows a credential intended for one service to become a privilege-escalation path elsewhere.

## 3. Stage 2 — Creek Fleet Registry

### 3.1 Discover the internal fleet host

The PeakBoard container has access to an internal management network.

The fleet management host is:

```text
10.10.10.2
```

The internal application is the Creek Fleet Registry.

Important services include:

| Port | Service |
|---|---|
| 8080 | Flask application |
| 443 | Nginx with Coraza WAF |

The health-check endpoint is:

```text
/api/v1/healthcheck
```

An unauthenticated request does not provide access.

### 3.2 Recover the health-agent credentials

PeakBoard runs a local fleet-sync health agent:

```text
/usr/local/sbin/pb-fleet-syncd
```

The binary is readable. Inspecting its strings and behaviour reveals:

- The target health-check endpoint.
- The expected request structure.
- An overridable `HEALTH_TARGET` environment variable.
- The account fields sent in its JSON request.

The request body contains a username and password.

By redirecting the health agent's target to a listener under your control in the lab, its outgoing request can be inspected.

The recovered credentials are:

```text
Username: svc_waf
Password: Nx_W@F_Acc3ss!_8832
```

The password matches the root password discovered in the PeakBoard container.

### 3.3 Log in to the registry

Submit the credentials to the registry login endpoint:

```text
POST /login
```

The login returns a session cookie.

The decoded session payload identifies the account as an operator:

```json
{
  "role": "operator",
  "uid": 1,
  "user": "svc_waf"
}
```

The dashboard exposes device information and network-service functionality.

The frontend calls endpoints including:

```text
/api/devices
/api/diagnostics
```

These endpoints are important for the next step.

### 3.4 Understand the WAF bypass

The registry is protected by Nginx and the Coraza WAF.

An obvious SQL injection placed in the URL query string is blocked.

For example, a request containing an injection in:

```text
/api/devices?q=...
```

returns a WAF denial.

However, the Flask application accepts JSON request bodies as well.

The WAF inspects URL-encoded arguments but does not properly inspect the JSON body. The backend then reads a JSON field and uses it in a SQL query without parameterisation.

The mismatch is:

```text
Client request
     ↓
Nginx / Coraza WAF
     ↓
JSON body is not inspected consistently
     ↓
Flask handler parses JSON
     ↓
Unsafe SQLite query
```

The same injection logic can therefore reach the backend through a JSON POST request.

### 3.5 Extract the second flag

The API query returns six columns.

After identifying the query structure, the relevant SQLite table is:

```text
waf_bypass_flags
```

The following JSON payload demonstrates the six-column extraction pattern:

```json
{
  "service": "' AND 1=2 UNION SELECT id, flag, note, 4, 5, 6 FROM waf_bypass_flags--"
}
```

Send the value through the JSON request body to the relevant diagnostics endpoint, using the authenticated session.

The database response contains the second flag.

### Flag #2

```text
THM{c0nt3nt_typ3_waf_byp4ss3d}
```

### 3.6 Enumerate the internal network map

The same database injection reveals information about additional tables.

The important tables include:

```text
network_zones
internal_services
```

The network-zone information identifies the diagnostic bus as a separate vehicle-network segment:

```text
10.10.20.0/24
```

The internal service registry identifies the CAN diagnostic service:

| Field | Value |
|---|---|
| Service | `ccmo-canbus-diag` |
| Address | `10.10.20.3` |
| Port | `29536` |
| Protocol | CAN-over-TCP |
| Frame format | 12-byte records |

This information provides the route to the final stage.

## 4. Stage 3 — CAN Diagnostic Gateway

### 4.1 Route to the vehicle network

The diagnostic network is not directly reachable from the PeakBoard container.

After obtaining the required root-level network capability, install a route through the fleet management host:

```bash
ip route replace 10.10.20.0/24 via 10.10.10.2
```

The CAN diagnostic service is now reachable at:

```text
10.10.20.3:29536
```

The service does not present a conventional banner or interactive login. It expects raw CAN frame data over TCP.

### 4.2 Understand the CAN-over-TCP framing

Each frame is 12 bytes:

| Field | Size |
|---|---:|
| Arbitration ID | 4 bytes |
| CAN data | 8 bytes |
| Total | 12 bytes |

The arbitration ID is stored in big-endian format.

The CAN payload carries ISO-TP messages.

### 4.3 Understand ISO-TP

ISO-TP is used to carry diagnostic messages that may be larger than a single CAN frame.

Important frame types include:

| Frame type | Purpose |
|---|---|
| Single Frame | Carries a short payload |
| First Frame | Starts a multi-frame message |
| Flow Control | Allows the sender to continue |
| Consecutive Frame | Carries the remaining payload |

The receiver may need to send a Flow Control frame before the sender continues with Consecutive Frames.

### 4.4 Identify the diagnostic ECUs

UDS diagnostics run over ISO-TP.

The relevant arbitration IDs are:

| ECU | Transmit ID | Receive ID |
|---|---|---|
| Engine | `0x7E0` | `0x7E8` |
| Gateway | `0x7E7` | `0x7EF` |

The gateway ECU is the target for the final flag.

### 4.5 Enter programming session

UDS service `0x10` is DiagnosticSessionControl.

The default session is:

```text
10 01
```

The programming session is:

```text
10 02
```

The gateway permits the required memory operations in the programming session.

### 4.6 UDS SecurityAccess

UDS service `0x27` implements SecurityAccess.

The gateway uses two security levels:

1. Request seed for level 1.
2. Send the level-1 key.
3. Request seed for level 2.
4. Send the level-2 key.

The weakness is that the key is simply:

```text
CRC32(seed)
```

It is not a secret cryptographic challenge-response algorithm.

The observed sequence is:

| Operation | Request | Response |
|---|---|---|
| Request level-1 seed | `27 01` | `67 01 f3bbe384` |
| Send level-1 key | `27 02 e31a90b2` | `67 02` |
| Request level-2 seed | `27 03` | `67 03 3f69e4d7` |
| Send level-2 key | `27 04 ecafb6db` | `67 04` |

The CRC32 calculation can be reproduced in Python:

```python
import zlib
import struct

seed = bytes.fromhex("f3bbe384")

value = zlib.crc32(seed)
key = struct.pack(">I", value)

print(key.hex())
```

For the second level:

```python
import zlib
import struct

seed = bytes.fromhex("3f69e4d7")

value = zlib.crc32(seed)
key = struct.pack(">I", value)

print(key.hex())
```

The two accepted keys are:

```text
Level 1: e31a90b2
Level 2: ecafb6db
```

Once both levels are unlocked, the gateway accepts the relevant memory-read operation.

### 4.7 Read gateway memory

UDS service `0x23` is ReadMemoryByAddress.

The request format used here is:

```text
23 14 <4-byte address> <1-byte size>
```

The address is supplied in big-endian order.

The gateway configuration begins around:

```text
0x00001000
```

The flag is located around the memory boundary near:

```text
0x00001FF0
0x00002000
```

Read the memory in small chunks. The response may require ISO-TP First Frame, Flow Control and Consecutive Frame handling.

The complete flag appears in the memory response.

### Flag #3

```text
THM{d14g_m0dul3_pwn3d_g4t3w4y}
```

## 5. Final answer sheet

| Question | Correct answer |
|---|---|
| Flag #1 | `THM{ch41n3d_pr1m1t1v3s_b34t_p0cs}` |
| Flag #2 | `THM{c0nt3nt_typ3_waf_byp4ss3d}` |
| Flag #3 | `THM{d14g_m0dul3_pwn3d_g4t3w4y}` |

## 6. Technical skills demonstrated

| Domain | Skills |
|---|---|
| PHP security | SQL injection, stored code execution and unsafe includes |
| Web security | Path traversal and input validation |
| Linux security | Service inspection, privilege boundaries and password reuse |
| Reverse engineering | Inspecting binaries and extracting embedded configuration |
| WAF security | Request parsing and Content-Type mismatch |
| Database security | SQLite schema discovery and UNION-based extraction |
| Network security | Routing and segmented network access |
| Automotive security | CAN communication and ECU discovery |
| Diagnostic protocols | ISO-TP and UDS |
| Cryptography | CRC32 and security-access weakness |

## 7. Defensive lessons

1. Use parameterised SQL queries instead of concatenating user input.
2. Never store executable PHP inside user-controlled database fields.
3. Avoid dynamic `include()` paths based on untrusted input.
4. Do not reuse passwords across service accounts and privileged system accounts.
5. Protect sensitive credentials embedded in binaries and local service configurations.
6. Ensure the WAF and backend interpret all accepted content types consistently.
7. Apply validation in the application itself rather than relying only on a WAF.
8. Segment diagnostic networks and restrict access to CAN gateways.
9. Use strong, secret-based security-access algorithms instead of CRC32.
10. Apply rate limiting and lockout controls to diagnostic authentication.
11. Restrict ReadMemoryByAddress and other sensitive UDS services to authorised diagnostic sessions.
12. Monitor unusual diagnostic traffic and unexpected communication across network zones.

## Completion

**SQ9 — Dashing Through the CAN-mas: Completed**

- 3/3 required flags accepted.
- 100% room completion.
- 120 points earned.
- Insane difficulty.
- Boot2Root category.

## References

- [Official TryHackMe room — SQ9: Dashing Through the CAN-mas](https://tryhackme.com/room/sq9-dashing-through-the-canmas-gffgrw)
- [OWASP — SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP — Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)
- [ISO 15765 — Diagnostic communication over CAN](https://www.iso.org/standard/66574.html)
- [ISO 14229 — Unified Diagnostic Services](https://www.iso.org/standard/72439.html)
- [SQ9: Dashing Through the CAN-mas Walkthrough](https://j0k34.medium.com/sq9-dashing-through-the-can-mas-walkthrough-95918a0d5041)
- [Side Quest 9: Dashing Through the CAN-mas — TryHackMe writeup](https://rewantth.dev/blog/aoc-2026-side-quest-9/)
- [SQ9 — Breaking Trust Boundaries from PHP to a CAN Gateway](https://medium.com/@RajPhantomVector/sq9-dashing-through-the-can-mas-breaking-trust-boundaries-from-php-to-a-can-gateway-5d321d95b9fd)

<p align="center">
  <b>Secure the application. Validate every request. Protect the vehicle network.</b>
</p>

<p align="center">
  <a href="https://tryhackme.com/p/ArpitKumar28">TryHackMe</a> ·
  <a href="https://github.com/arpitkumar28">GitHub</a> ·
  <a href="https://www.linkedin.com/in/arpitkumar0211/">LinkedIn</a>
</p>

---

## Related write-ups

[Cypher Creek SideQuest index](../../index.md) · [Previous SideQuest: SQ8](../sq8-the-stream/index.md) · [Day 24 final showdown](../../day-24/index.md) · [Next SideQuest: SQ10](../sq10-the-scaling-of-mt-ransummit/index.md)
