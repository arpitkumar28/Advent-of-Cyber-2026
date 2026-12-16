# TryHackMe Advent of Cyber 2026 — Day 15: Who Turned Out the Lights? | Wireshark PCAP Analysis

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 15  
**Room:** Who Turned Out the Lights?  
**Category:** Network Traffic Analysis | SOC & Blue Team  
**Tools:** Wireshark, PCAP Analysis  
**Status:** Investigation in progress

## Introduction

This write-up documents my hands-on investigation of **TryHackMe Advent of Cyber 2026 Day 15 — Who Turned Out the Lights?**

In this challenge, I investigate suspicious network activity surrounding a blackout in Wareville. Using Wireshark, I examine packet captures, filter HTTP traffic, inspect network conversations, investigate authentication requests, and identify suspicious communication patterns.

The exercise demonstrates how network traffic analysis and packet inspection can support security operations, incident investigation, and threat hunting.

## Lab Objectives

By completing this challenge, I aim to develop practical skills in:

- Understanding network packets and PCAP files.
- Reading source and destination IP addresses.
- Filtering HTTP traffic in Wireshark.
- Following HTTP streams to reconstruct conversations.
- Inspecting HTTP request and response headers.
- Understanding Basic Authentication.
- Identifying suspicious User-Agent strings.
- Investigating suspicious network requests.
- Extracting useful indicators from packet captures.

## Lab Environment

| Detail | Information |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Challenge | Day 15 |
| Room | Who Turned Out the Lights? |
| Main tool | Wireshark |
| Capture files | training.pcapng, blackout.pcapng |
| Investigation type | Network Traffic Analysis |

## Task 1 — Introduction

The scenario involves a blackout affecting Wareville. The GET Bandits are suspected of interfering with the town's power grid.

The SOC has preserved a packet capture containing network communications from before the blackout.

My objective is to examine the captured traffic and identify evidence that can help explain the incident.

## Task 2 — What Is Network Traffic?

Before starting the investigation, I learned three fundamental networking concepts.

### 1. Packets

A packet is a small unit of data transmitted across a network.

### 2. IP Addresses

An IP address identifies a device communicating over an IP network. Packet captures use source and destination addresses to show where traffic originates and where it is going.

### 3. PCAP

A PCAP file stores captured network packets for later inspection and investigation.

**Verified learning answers:**

| Question | Answer |
|---|---|
| What is a single envelope of network data called? | Packet |
| What identifies the from and to addresses? | IP address |
| What is a saved recording of network traffic called? | PCAP |

## Task 3 — Getting Started With Wireshark

For this task, I used the `training.pcapng` capture to understand Wireshark's interface and practise HTTP traffic analysis.

### Understanding the Wireshark interface

Wireshark provides three important sections:

1. Packet List — Displays captured packets.
2. Packet Details — Displays the protocol layers and selected packet information.
3. Packet Bytes — Displays the raw packet data.

### Filtering HTTP traffic

I used the following display filter:

```text
http
```

This filter reduces the packet list to HTTP traffic, making relevant web requests and responses easier to investigate.

### Understanding packet destinations

The Destination column identifies the IP address to which a packet is sent.

### Following HTTP streams

I used:

**Right-click HTTP request → Follow → HTTP Stream**

This reconstructs the HTTP conversation, allowing the request and response to be examined together.

### Investigating HTTP login requests

To find requests sent to the login endpoint, I used:

```text
http.request.uri == "/login"
```

The capture contained two requests: one rejected and another successfully authenticated.

The rejected request returned:

```http
HTTP/1.1 401 UNAUTHORIZED
```

The successful request included an HTTP Basic Authentication header:

```http
Authorization: Basic dG93bmhhbGw6Z2luZ2VyYnJlYWQ=
```

The Base64-encoded value decoded to:

```text
townhall:gingerbread
```

The successful request returned:

```http
HTTP/1.1 200 OK
```

This demonstrated that Base64 is an encoding mechanism, not encryption. Credentials transmitted through unencrypted HTTP can be exposed to anyone able to capture the traffic.

**Verified Task 3 answers:**

| Question | Answer |
|---|---|
| HTTP display filter | `http` |
| Destination column | `Destination` |
| Accepted login credentials | `townhall:gingerbread` |

## Task 4 — Practical: Catching the GET Bandits

This task moves from the training capture to the main investigation.

I opened:

```text
blackout.pcapng
```

The objective is to identify the GET Bandits' activity by examining the recorded HTTP traffic.

### Investigation methodology

**Step 1 — Filter HTTP traffic**

```text
http
```

**Step 2 — Inspect suspicious requests**

Examine the following fields:

- Source IP
- Destination IP
- Request URI
- User-Agent
- HTTP method
- Authorization header

**Step 3 — Identify suspicious User-Agent values**

Compare browser-generated requests with unusual application or tool identifiers.

**Step 4 — Follow HTTP streams**

Use:

**Right-click request → Follow → HTTP Stream**

Inspect the reconstructed conversations for evidence of suspicious activity.

**Step 5 — Investigate authentication**

Look for authentication headers and inspect any decoded credentials.

**Step 6 — Extract the investigation evidence**

Record the suspicious request, the authentication information, and the relevant response containing the challenge flag.

### Investigation findings

The following fields will be added after confirming them against the actual `blackout.pcapng` capture:

| Investigation field | Verified finding |
|---|---|
| Attacker User-Agent | Pending capture verification |
| Power-grid request URI | Pending capture verification |
| Power-grid credentials | Pending capture verification |
| Challenge flag | Pending capture verification |

I will only document indicators and credentials that I have confirmed from the packet capture.

## Task 5 — Conclusion

This investigation demonstrates how packet captures can provide valuable evidence during network security incidents.

Wireshark makes it possible to inspect HTTP traffic, reconstruct communication streams, examine authentication headers, and identify suspicious network behaviour.

The exercise strengthened my understanding of:

- Network traffic analysis.
- HTTP request and response inspection.
- Authentication mechanisms.
- Base64 encoding.
- Suspicious User-Agent identification.
- PCAP-based incident investigation.
- Blue-team monitoring and threat hunting.

## Key Skills Practised

- Wireshark
- Network Protocol Analysis
- PCAP Investigation
- HTTP Traffic Inspection
- HTTP Basic Authentication
- Base64 Decoding
- Network Forensics
- Security Operations (SOC)
- Blue Team Fundamentals
- Threat Hunting

## Relevance to SOC Analyst L1

Network traffic analysis is a valuable skill for security operations.

A SOC Analyst may need to investigate suspicious connections, inspect communication patterns, identify unusual client behaviour, and examine available network evidence during security incidents.

This challenge provides practical exposure to those investigation techniques and complements my ongoing SOC-focused learning and security projects.

## References

- TryHackMe Profile: https://tryhackme.com/p/ArpitKumar28
- Advent of Cyber 2026 GitHub Repository: https://github.com/arpitkumar28/Advent-of-Cyber-2026
- Live Cybersecurity Write-ups: https://arpitkumar28.github.io/Advent-of-Cyber-2026/
- Personal Portfolio: https://github.com/arpitkumar28/Portfolio

---

**Author:** Arpit Kumar  
**Learning Focus:** Cybersecurity | SOC Analyst | Blue Team | Network Security

*This write-up is part of my ongoing hands-on cybersecurity learning journey through TryHackMe, Hack The Box, CTFs, and practical security projects.*
