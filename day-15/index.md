---
title: "Day 15: Wireshark PCAP and Network Forensics"
description: "Filter HTTP traffic in Wireshark, follow packet streams and identify authentication evidence in a PCAP investigation of the Wareville blackout."
permalink: /day-15/
tags:
  - TryHackMe
  - Advent of Cyber 2026
  - Wireshark
  - PCAP Analysis
  - Network Traffic Analysis
  - SOC
  - Blue Team
---

# Day 15: Wireshark PCAP and Network Forensics

## Learning focus

This investigation teaches packet-filtering, HTTP stream reconstruction and evidence extraction. HTTP traffic is interpreted as network evidence only within the lab environment where it was captured.

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 15  
**Room:** Who Turned Out the Lights?  
**Category:** Network Traffic Analysis · SOC · Blue Team  
**Primary Tool:** Wireshark  
**Capture Files:** `training.pcapng`, `blackout.pcapng`  
**Status:** ✅ Completed — 100%

---

## 1. Introduction

In Day 15 of TryHackMe Advent of Cyber 2026, I investigated suspicious network activity surrounding a blackout in Wareville.

The GET Bandits are suspected of interfering with the town's power grid. McSkidy's SOC preserved network traffic from the minutes before the blackout in packet-capture files.

My objective was to analyse the captured traffic using Wireshark, identify suspicious HTTP requests, inspect authentication information, follow communication streams, and extract evidence from the investigation.

This challenge provided practical exposure to network traffic analysis, HTTP investigation, packet inspection, and network forensics.

## 2. Learning Objectives

Through this challenge, I practised:

- Understanding network packets and IP addresses.
- Reading source and destination information in Wireshark.
- Analysing PCAP and PCAPNG files.
- Filtering HTTP traffic using display filters.
- Reconstructing conversations using Follow HTTP Stream.
- Inspecting HTTP requests and response headers.
- Understanding HTTP Basic Authentication.
- Decoding Base64-encoded values.
- Identifying suspicious User-Agent strings.
- Investigating suspicious network requests.
- Extracting evidence from packet captures.
- Understanding how network analysis supports SOC investigations.

## 3. Lab Environment

| Detail | Information |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Challenge | Day 15 |
| Room | Who Turned Out the Lights? |
| Main Tool | Wireshark |
| Practice Capture | `training.pcapng` |
| Investigation Capture | `blackout.pcapng` |
| Investigation Type | Network Traffic Analysis |
| Room Status | Completed — 100% |

---

## 4. Task 1 — Introduction

The room introduces a blackout affecting Wareville and the GET Bandits' suspected activity against the town's power grid.

McSkidy's SOC preserved a packet capture containing communications from the network before the incident.

The investigation uses these captured packets to understand the suspicious activity and identify evidence.

The lab environment provides two important files:

- `training.pcapng`
- `blackout.pcapng`

The first file is used to practise Wireshark fundamentals, while the second is used for the main investigation.

---

## 5. Task 2 — What Is Network Traffic?

Before analysing the packet captures, I reviewed three important networking fundamentals.

### 5.1 Packets

A packet is a unit of data transmitted across a network.

Network communication is divided into packets so that information can be transmitted between devices.

### 5.2 IP Addresses

An IP address identifies a device communicating over an IP network.

Packet captures contain source and destination IP addresses, helping an analyst understand which devices are communicating.

### 5.3 PCAP

A PCAP is a saved recording of network packets that can be examined later.

The challenge uses PCAPNG files for packet-capture analysis.

### Task 2 — Answers

| Question | Answer |
|---|---|
| What do we call a single envelope of data sent across a network? | `packet` |
| What information acts like the from and to address? | `IP address` |
| What is the name for a saved recording of network traffic? | `PCAP` |

**Key takeaway:** Packet captures preserve network communication and provide valuable evidence during security investigations.

---

## 6. Task 3 — Getting Started With Wireshark

For this task, I used `training.pcapng` to practise reading the Wireshark interface, filtering HTTP traffic, following streams, and inspecting authentication headers.

### 6.1 Understanding the Wireshark Interface

Wireshark displays three main sections.

**1. Packet List**

Displays captured packets in rows with columns such as:

- No.
- Time.
- Source.
- Destination.
- Protocol.
- Info.

**2. Packet Details**

Displays the protocol layers and fields of the selected packet.

**3. Packet Bytes**

Displays the raw bytes associated with the selected packet.

The Destination column identifies the IP address to which a packet is sent.

### 6.2 Filtering HTTP Traffic

To isolate web traffic, I used the following Wireshark display filter:

```text
http
```

After pressing Enter, Wireshark narrowed the visible packet list to HTTP traffic.

Display filters reduce the number of packets shown without removing packets from the original capture file.

### 6.3 Following HTTP Streams

A single packet may contain only one part of a communication.

To reconstruct an HTTP conversation:

1. Select an HTTP request.
2. Right-click the packet.
3. Select **Follow**.
4. Select **HTTP Stream**.
5. Inspect the reconstructed request and response.

The first HTTP stream in the training capture contained the following HTML title:

```html
<title>welcome</title>
```

**Answer:** `welcome`

**Important distinction:** The successful staff-login response contains a different title, `Town Hall Login`. The question asks for the one-word title from the first HTTP stream.

### 6.4 Investigating Login Requests

To find requests sent to the login endpoint, I used:

```text
http.request.uri == "/login"
```

The training capture contained two login requests:

- One rejected request.
- One successfully authenticated request.

The rejected request returned:

```http
HTTP/1.1 401 UNAUTHORIZED
```

This indicated that authentication was not accepted.

### 6.5 Inspecting the Successful Login Request

The successful request contained an HTTP Basic Authentication header:

```http
GET /login HTTP/1.1
Host: 172.16.99.60
Authorization: Basic dG93bmhhbGw6Z2luZ2VyYnJlYWQ=
```

The Base64-encoded value was:

```text
dG93bmhhbGw6Z2luZ2VyYnJlYWQ=
```

After decoding, the credentials were:

```text
townhall:gingerbread
```

The successful request returned:

```http
HTTP/1.1 200 OK
```

The response contained the HTML title:

```html
<title>Town Hall Login</title>
```

This was different from the title requested in the earlier question.

### Security Lesson — Base64 Is Not Encryption

Base64 is an encoding format, not an encryption mechanism.

HTTP Basic Authentication credentials can be exposed when transmitted through unencrypted HTTP because the Authorization header can be inspected in captured network traffic.

HTTPS provides encryption for data transmitted between the client and server.

### Task 3 — Verified Answers

| Question | Answer |
|---|---|
| Which display filter shows web traffic? | `http` |
| Which column shows the computer a packet was sent to? | `Destination` |
| What single word appears in the first training page title? | `welcome` |
| What credentials does the accepted request use? | `townhall:gingerbread` |

---

## 7. Task 4 — Practical: Catching the GET Bandits

After practising with the training capture, I moved to the main investigation.

Capture file:

```text
blackout.pcapng
```

The objective was to identify the GET Bandits' activity among ordinary network traffic.

### 7.1 Filtering HTTP Traffic

I started with the following display filter:

```text
http
```

This reduced the visible packet list to HTTP requests and responses.

I then inspected:

- Source IP addresses.
- Destination IP addresses.
- HTTP request URIs.
- HTTP methods.
- User-Agent headers.
- Authorization headers.
- HTTP response codes.

### 7.2 Identifying the Attacker's User-Agent

The attacker used a distinctive User-Agent:

```http
User-Agent: GET-Bandits/1.0
```

This differed from the normal browser User-Agent in the capture.

The unusual User-Agent provided a useful indicator for identifying the GET Bandits' requests.

**Finding:**

```text
GET-Bandits/1.0
```

### 7.3 Identifying the Power-Grid Endpoint

The traffic showed an unsuccessful request to the admin endpoint:

```http
GET /admin HTTP/1.1
```

The request was followed by an authenticated POST request to:

```http
POST /admin/blackout HTTP/1.1
```

The requested path associated with the blackout action was:

```text
/admin/blackout
```

**Finding:** `/admin/blackout`

### 7.4 Investigating Power-Grid Authentication

The successful admin request contained an HTTP Basic Authentication header.

The Base64-encoded value was:

```text
Z3JpZG9wczpibGFjazB1dA==
```

After decoding, the credentials were:

```text
gridops:black0ut
```

**Important:** The password contains the number zero (`0`), not the letter `o`.

**Finding:** `gridops:black0ut`

### 7.5 Following HTTP Streams

To inspect complete conversations, I used:

**Right-click packet → Follow → HTTP Stream**

Following HTTP streams helped reconstruct requests and responses that were otherwise spread across multiple packets.

The investigation included check-in requests such as:

```http
GET /checkin?id=6
```

The final check-in response contained JSON data with the challenge flag.

### 7.6 Extracting the Challenge Flag

The final check-in response contained:

```json
{
  "flag": "THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}",
  "status": "ack"
}
```

The extracted challenge flag was:

```text
THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}
```

### Task 4 — Investigation Findings

| Question | Answer |
|---|---|
| What User-Agent is the attacker using? | `GET-Bandits/1.0` |
| What page did the attacker request to cut the power? | `/admin/blackout` |
| What credentials did the attacker use? | `gridops:black0ut` |
| What flag was found in the final check-in response? | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |

---

## 8. Task 5 — Conclusion

The final task concludes the investigation and reinforces the practical concepts covered throughout the challenge.

After completing the room, I strengthened my understanding of:

- Packet inspection.
- HTTP display filters.
- HTTP request and response analysis.
- Following HTTP streams.
- Authentication investigation.
- Base64 encoding.
- Suspicious User-Agent identification.
- Network traffic investigation.
- Evidence collection from packet captures.

**Final room status:** ✅ Completed — 100%

---

## 9. Investigation Timeline

| Evidence | Observation | Security Relevance |
|---|---|---|
| HTTP traffic | HTTP requests isolated using a display filter | Reduced unrelated traffic |
| Failed login | `401 Unauthorized` response | Identified an unsuccessful authentication attempt |
| User-Agent | `GET-Bandits/1.0` | Provided a distinctive indicator |
| Admin request | `GET /admin` | Identified an attempted admin access |
| Blackout request | `POST /admin/blackout` | Identified the simulated blackout endpoint |
| Authorization header | Base64 decoded to `gridops:black0ut` | Demonstrated credential exposure over plaintext HTTP |
| Final check-in response | JSON response contained the challenge flag | Provided the final investigation evidence |

---

## 10. SOC Analyst L1 Skills Practised

This challenge provided practical exposure to network investigation techniques relevant to defensive security operations.

### Network Traffic Analysis

- Understanding packet communication.
- Analysing network endpoints.
- Reading source and destination information.
- Filtering relevant network traffic.

### Wireshark

- Opening PCAPNG files.
- Applying display filters.
- Inspecting packet details.
- Following HTTP streams.

### Authentication Investigation

- Identifying HTTP Basic Authentication.
- Reading Authorization headers.
- Decoding Base64 values.
- Understanding credential exposure over unencrypted HTTP.

### Threat Hunting

- Identifying suspicious User-Agent strings.
- Investigating suspicious HTTP endpoints.
- Correlating related network requests.
- Inspecting request and response sequences.

### Evidence Collection

- Recording network indicators.
- Analysing packet information.
- Reconstructing communication.
- Supporting findings with packet-capture evidence.

---

## 11. Connection to SOC Analyst L1

Network traffic analysis is an important practical skill for security operations.

A SOC Analyst may need to:

1. Identify suspicious network connections.
2. Inspect source and destination IP addresses.
3. Analyse unusual HTTP requests.
4. Investigate authentication failures.
5. Identify suspicious User-Agent values.
6. Reconstruct network conversations.
7. Document indicators and relevant evidence.
8. Escalate findings when additional investigation is required.

This room provided practical exposure to these investigation techniques in a controlled learning environment.

It also complements my SOC-focused practical projects:

- SOC Log Analyzer.
- Phishing Email Analyzer.
- Network security investigations.
- TryHackMe and Hack The Box practical labs.

---

## 12. Key Takeaways

The most important lessons from this challenge:

- Network packets provide useful evidence about communication.
- PCAP and PCAPNG files preserve network traffic for investigation.
- Wireshark display filters help reduce investigation noise.
- Follow HTTP Stream reconstructs complete HTTP conversations.
- Basic Authentication does not encrypt credentials.
- Base64 is encoding, not encryption.
- User-Agent values can help distinguish different clients.
- Suspicious request paths can provide useful investigation leads.
- Network investigations should be evidence-driven.
- Findings should be documented carefully before drawing conclusions.

---

## 13. Final Challenge Summary

| Category | Result |
|---|---|
| TryHackMe Challenge | Day 15 — Who Turned Out the Lights? |
| Main Tool | Wireshark |
| Capture Files | `training.pcapng`, `blackout.pcapng` |
| Main Skill | Network Traffic Analysis |
| Authentication Technique | HTTP Basic Authentication |
| Encoding Technique | Base64 |
| Investigation Method | HTTP Stream Analysis |
| Challenge Flag | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |
| Final Status | ✅ Completed — 100% |

---

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [TryHackMe Profile — ArpitKumar28](https://tryhackme.com/p/ArpitKumar28)
- [GitHub — Advent of Cyber 2026](https://github.com/arpitkumar28/Advent-of-Cyber-2026)
- [Live Cybersecurity Write-ups](https://arpitkumar28.github.io/Advent-of-Cyber-2026/)
- [Personal Portfolio](https://github.com/arpitkumar28/Portfolio)
- [Wireshark Documentation](https://www.wireshark.org/docs/)

---

**Author:** Arpit Kumar  
**Learning Focus:** Cybersecurity · SOC Analyst · Blue Team · Network Security

*Part of my ongoing hands-on cybersecurity learning journey through TryHackMe, Hack The Box, CTFs, and practical security projects.*

**15/24 Advent of Cyber 2026 challenges completed. 9 more to go. 🚀**

---

## Related write-ups

[Day 14 write-up](../day-14/index.md) · [Advent of Cyber homepage](../index.md) · [Day 16 write-up](../day-16/index.md)
