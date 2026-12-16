---
title: "TryHackMe Advent of Cyber 2026 Day 15: Who Turned Out the Lights? — Wireshark PCAP Analysis"
description: "TryHackMe Advent of Cyber 2026 Day 15 walkthrough covering Wireshark, PCAP analysis, HTTP filtering, Basic Authentication, suspicious User-Agent identification, and network traffic investigation."
permalink: /day-15/
---

# TryHackMe Advent of Cyber 2026 — Day 15: Who Turned Out the Lights? (Wireshark PCAP Analysis)

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 15  
**Room:** Who Turned Out the Lights?  
**Category:** Network Traffic Analysis · Blue Team · SOC  
**Primary Tool:** Wireshark  
**Capture Files:** `training.pcapng`, `blackout.pcapng`  
**Status:** In Progress at the time of documentation

> This write-up documents my hands-on investigation of the Day 15 TryHackMe challenge. The network addresses, credentials and indicators discussed here belong to the authorised training environment.

---

## 1. Introduction

In Advent of Cyber 2026 Day 15, I investigated suspicious network activity surrounding a blackout in Wareville.

The GET Bandits are suspected of interfering with the town's power grid. McSkidy's SOC preserved a packet capture containing network communications from the minutes before the incident.

My objective was to analyse the captured traffic using Wireshark, identify suspicious HTTP requests, inspect authentication information, and follow the communication trail to recover the challenge evidence.

This exercise introduced practical network traffic analysis techniques that are useful for SOC operations, threat hunting, and incident investigation.

## 2. Learning Objectives

Through this challenge, I practised:

- Understanding packets and network traffic.
- Analysing PCAP and PCAPNG files.
- Reading source and destination IP addresses.
- Filtering HTTP traffic using Wireshark.
- Following HTTP streams.
- Analysing HTTP request and response headers.
- Understanding HTTP Basic Authentication.
- Decoding Base64-encoded values.
- Identifying suspicious User-Agent strings.
- Investigating suspicious network requests.
- Extracting evidence from packet captures.

## 3. Lab Environment

| Detail | Information |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Challenge | Day 15 |
| Room | Who Turned Out the Lights? |
| Main Tool | Wireshark |
| Training Capture | `training.pcapng` |
| Investigation Capture | `blackout.pcapng` |
| Investigation Type | Network Traffic Analysis |

## 4. Task 2 — What Is Network Traffic?

Before analysing the packet capture, I reviewed three fundamental networking concepts.

### Packets

A packet is a unit of data transmitted across a network.

### IP Addresses

An IP address identifies a device communicating over an IP network.

A packet contains source and destination IP information that helps identify the communicating endpoints.

### PCAP

A PCAP is a saved recording of network packets that can be reviewed during an investigation.

The lab also uses the PCAPNG capture format.

### Verified Answers

| Question | Answer |
|---|---|
| What do we call a single envelope of data sent across a network? | `packet` |
| What identifies the from and to addresses? | `IP address` |
| What is a saved recording of network traffic called? | `PCAP` |

## 5. Task 3 — Getting Started With Wireshark

For this task, I used `training.pcapng` to understand the Wireshark interface and practise HTTP traffic analysis.

### 5.1 Understanding the Wireshark Interface

Wireshark provides three main sections:

**1. Packet List**

Displays captured packets in rows, with columns such as:

- No.
- Time
- Source
- Destination
- Protocol
- Info

**2. Packet Details**

Displays the protocol layers and fields of the selected packet.

**3. Packet Bytes**

Displays the raw packet data.

The Destination column identifies the IP address to which a packet is sent.

### 5.2 Filtering HTTP Traffic

To isolate web traffic, I used this Wireshark display filter:

```text
http
```

After pressing Enter, Wireshark displayed HTTP requests and responses.

Display filters reduce visible noise without deleting packets from the original capture.

### 5.3 Following HTTP Streams

A single packet may contain only part of a communication exchange.

To reconstruct the complete conversation:

1. Select an HTTP request.
2. Right-click the packet.
3. Select Follow.
4. Select HTTP Stream.
5. Inspect the reconstructed request and response.

The first training HTTP stream contained the following page title:

```html
<title>welcome</title>
```

**Answer:** `welcome`

### 5.4 Investigating Login Requests

To isolate requests sent to the login endpoint, I used:

```text
http.request.uri == "/login"
```

The training capture contained two requests:

- One rejected request.
- One successfully authenticated request.

The rejected request returned:

```http
HTTP/1.1 401 UNAUTHORIZED
```

This indicated that authentication had not been accepted.

The successful request contained an Authorization header:

```http
GET /login HTTP/1.1
Host: 172.16.99.60
Authorization: Basic dG93bmhhbGw6Z2luZ2VyYnJlYWQ=
```

### 5.5 Base64 Credential Decoding

The Authorization header contained a Base64-encoded value:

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

This confirmed that the accepted login request was successful.

**Important Security Lesson:**

Base64 is an encoding mechanism, not encryption.

When HTTP Basic Authentication is transmitted over unencrypted HTTP, captured network traffic may expose the credentials.

HTTPS helps protect authentication data while it is transmitted.

### Task 3 — Verified Answers

| Question | Answer |
|---|---|
| Display filter for web traffic | `http` |
| Column showing the destination computer | `Destination` |
| Page title from the first training HTTP stream | `welcome` |
| Accepted staff login credentials | `townhall:gingerbread` |

---

## 6. Task 4 — Practical: Catching the GET Bandits

After practising with the training capture, I moved to the main investigation.

Capture file:

```text
blackout.pcapng
```

The objective was to identify the GET Bandits' activity among ordinary network traffic.

### 6.1 Filtering HTTP Traffic

I started with:

```text
http
```

This reduced the visible packet list to HTTP traffic.

I then inspected:

- Source IP addresses.
- Destination IP addresses.
- Request URIs.
- HTTP methods.
- User-Agent headers.
- Authorization headers.
- HTTP response codes.

### 6.2 Identifying the Attacker's User-Agent

The attacker used a distinctive User-Agent:

```http
User-Agent: GET-Bandits/1.0
```

This differed from the normal browser User-Agent in the capture.

An unusual and repeated User-Agent can be used as an indicator when identifying related requests.

**Finding:**

```text
GET-Bandits/1.0
```

### 6.3 Identifying the Power-Grid Endpoint

The investigation showed an unsuccessful request to:

```http
GET /admin HTTP/1.1
```

This was followed by an authenticated POST request to:

```http
POST /admin/blackout HTTP/1.1
```

The relevant requested path was:

```text
/admin/blackout
```

This was the endpoint associated with the simulated blackout action.

### 6.4 Investigating Power-Grid Authentication

The successful request contained an HTTP Basic Authentication header.

The Base64-encoded value was:

```text
Z3JpZG9wczpibGFjazB1dA==
```

After decoding, the credentials were:

```text
gridops:black0ut
```

**Important:** The password contains the number zero (`0`), not the letter `o`.

This demonstrates why inspecting the actual decoded value matters during an investigation.

### 6.5 Following HTTP Streams

To inspect complete conversations, I used:

**Right-click packet → Follow → HTTP Stream**

Following HTTP streams helped reconstruct the sequence of requests and responses.

The investigation included check-in requests such as:

```http
GET /checkin?id=6
```

The response to the final check-in contained JSON with the challenge flag.

### 6.6 Extracting the Challenge Flag

The final check-in response contained:

```json
{
  "flag": "THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}",
  "status": "ack"
}
```

The extracted flag was:

```text
THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}
```

### Task 4 — Investigation Findings

| Question | Answer |
|---|---|
| Attacker User-Agent | `GET-Bandits/1.0` |
| Page requested to cut the power | `/admin/blackout` |
| Power Grid admin credentials | `gridops:black0ut` |
| Challenge flag | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |

---

## 7. Investigation Timeline

| Evidence | Observation | Security Relevance |
|---|---|---|
| HTTP traffic | HTTP requests isolated with a display filter | Reduced unrelated network traffic |
| Failed admin request | `GET /admin` returned `401 Unauthorized` | Identified an unsuccessful authentication attempt |
| User-Agent | `GET-Bandits/1.0` | Provided a distinctive traffic indicator |
| Authenticated request | `POST /admin/blackout` | Identified the simulated blackout endpoint |
| Authentication header | Base64 value decoded to `gridops:black0ut` | Demonstrated credential exposure over plaintext HTTP |
| Final check-in response | JSON response contained the challenge flag | Provided the final investigation evidence |

---

## 8. SOC Analyst L1 Skills Practised

This challenge provided hands-on exposure to several network investigation techniques.

### Network Traffic Analysis

- Understanding packet communication.
- Analysing network endpoints.
- Reading source and destination information.
- Filtering relevant traffic.

### Wireshark

- Opening PCAPNG files.
- Applying display filters.
- Inspecting packet details.
- Following HTTP streams.

### Authentication Investigation

- Identifying Basic Authentication.
- Reading Authorization headers.
- Decoding Base64 values.
- Understanding credential exposure.

### Threat Hunting

- Identifying suspicious User-Agent strings.
- Investigating suspicious HTTP endpoints.
- Correlating repeated network requests.
- Inspecting complete request and response sequences.

### Evidence Collection

- Recording indicators.
- Analysing packet information.
- Reconstructing communication.
- Supporting findings with captured evidence.

## 9. Connection to SOC Analyst L1

Network traffic analysis is useful during security monitoring and incident investigation.

A SOC Analyst may need to:

1. Identify suspicious network connections.
2. Inspect source and destination IP addresses.
3. Analyse unusual HTTP requests.
4. Investigate authentication failures.
5. Identify suspicious User-Agent values.
6. Reconstruct network conversations.
7. Document indicators and relevant evidence.
8. Escalate findings when further investigation is required.

This challenge helped me practise these investigation techniques in a controlled environment.

It also complements my ongoing SOC-focused projects, including:

- SOC Log Analyzer.
- Phishing Email Analyzer.
- Network and security investigation labs.

## 10. Key Takeaways

The most important lessons from this challenge:

- Network packets provide useful evidence about communication.
- PCAP files allow investigators to examine recorded network traffic.
- Wireshark display filters help reduce investigation noise.
- Follow HTTP Stream reconstructs complete HTTP conversations.
- Basic Authentication does not encrypt credentials.
- Base64 is encoding, not encryption.
- Unusual User-Agent values can help identify suspicious traffic.
- Network investigation should be evidence-driven.
- Findings should be documented carefully before drawing conclusions.

## 11. Task 5 — Conclusion

The Day 15 challenge demonstrated how network traffic analysis can reveal suspicious activities that may not be obvious from a high-level alert.

By using Wireshark, HTTP display filters, packet inspection, and Follow HTTP Stream, I investigated the simulated blackout and extracted important evidence from the packet captures.

This exercise strengthened my practical understanding of:

- Wireshark.
- PCAP analysis.
- HTTP investigation.
- Authentication mechanisms.
- Network threat hunting.
- SOC investigation fundamentals.

**Learning status:** The room should be marked completed in this repository only after all TryHackMe tasks have been submitted and the room displays 100% completion.

---

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [TryHackMe Profile — ArpitKumar28](https://tryhackme.com/p/ArpitKumar28)
- [GitHub — Advent of Cyber 2026](https://github.com/arpitkumar28/Advent-of-Cyber-2026)
- [Live Cybersecurity Write-ups](https://arpitkumar28.github.io/Advent-of-Cyber-2026/)
- [Personal Portfolio](https://github.com/arpitkumar28/Portfolio)

---

**Author:** Arpit Kumar  
**Focus:** Cybersecurity · SOC Analyst · Blue Team · Network Security

*Part of my continuous hands-on cybersecurity learning journey through TryHackMe, Hack The Box, CTFs, and practical security projects.*
