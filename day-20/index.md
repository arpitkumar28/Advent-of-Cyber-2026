---
title: "Day 20: Nmap Port-Knocking and Network Reconnaissance"
description: "Use TCP and UDP discovery, service banners and a port-knocking sequence to expose a hidden control channel in an authorized lab."
permalink: /day-20/
tags:
- TryHackMe
- Advent of Cyber 2026
- Casing the Joint
- Nmap
- Network Reconnaissance
- TCP
- UDP
- Port Scanning
- Service Detection
- Banner Grabbing
- Netcat
- Port Knocking
- Network Security
- SOC
- Blue Team
---

# Day 20: Nmap Port-Knocking and Network Reconnaissance

## Learning focus

This walkthrough distinguishes service discovery, banner validation and network-state discovery. A hidden TCP control channel is investigated only after the UDP beacon and scan evidence establish which services to examine.

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe Advent of Cyber 2026" />
  <img src="https://img.shields.io/badge/Day-20-blue?style=for-the-badge" alt="Day 20" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Completed" />
</p>

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 20  
**Room:** Casing the Joint  
**Category:** Network Reconnaissance · TCP/UDP Scanning · Service Detection · Port Knocking  
**Environment:** TryHackMe lab machine and AttackBox  
**Primary Focus:** Discover exposed services, follow network clues, identify a UDP beacon, and open a filtered TCP control channel.  
**Room Status:** ✅ Completed — 100%

<p align="center">
  <a href="https://tryhackme.com/room/nmap-aoc2026-qd4d569xun">Open the TryHackMe room</a>
  ·
  <a href="https://www.youtube.com/watch?v=PApJCdDH9_A">Video walkthrough</a>
</p>

---

## 📌 1. Introduction

In Day 20, **Casing the Joint**, Wareville's power-grid control server has been seized by Techo and the GET Bandits. McSkidy needs to identify the services exposed by the server and locate the hidden control channel used to maintain access to the grid.

The investigation follows a chain of network clues rather than relying on one scan:

1. Run a default TCP scan to identify common open ports.
2. Scan all TCP ports to find a filtered service outside the default scan results.
3. Inspect the web dashboard's page source for a UDP clue.
4. Identify the service version on port 8080.
5. Grab the banner from port 3000.
6. Scan the specified UDP port to recover a port-knock sequence.
7. Send the knocks in order and connect to the newly opened control channel.

The room demonstrates why reconnaissance should combine TCP and UDP checks, service identification, web-source inspection, and direct banner grabbing.

## 🎯 2. Learning Objectives

By completing this room, I practised how to:

- Run a basic TCP port scan with Nmap and interpret open, closed, and filtered states.
- Scan all 65,535 TCP ports using `-p-`.
- Detect service names and version strings using `-sV`.
- Grab a raw service banner with Netcat (`nc`).
- Inspect a web page's source for operational clues.
- Scan a specific UDP port with `-sU` and understand why UDP results can be less definitive.
- Perform a port-knock sequence in the exact order required by a firewall rule.
- Verify that a gated TCP port has opened and inspect the service behind it.

---

## 🔎 3. Reconnaissance — Default TCP Scan

The first command scans Nmap's 1,000 most commonly used TCP ports:

```bash
nmap MACHINE_IP
```

The initial scan reports four open TCP ports:

| Port | State | Nmap service guess |
| ----: | ----- | ------------------ |
| 22/tcp | open | ssh |
| 80/tcp | open | http |
| 3000/tcp | open | ppp |
| 8080/tcp | open | http-proxy |

**Answer to Question 1:** `4`

Nmap's service column is a best guess based on port assignments. It does not necessarily identify the application correctly, and it does not provide a software version. Port 3000 is a good example: Nmap labels it `ppp`, but the banner later identifies the actual application as Techo-Relay.

### 3.1 Scan all TCP ports

A default scan does not cover every possible TCP port. I used `-p-` to scan the complete TCP port range:

```bash
nmap -p- MACHINE_IP
```

The full scan reveals an additional entry:

| Port | State | Nmap service guess |
| ----: | ----- | ------------------ |
| 1225/tcp | filtered | slinksearch |

The `filtered` state indicates that Nmap cannot determine whether the port is open because packet filtering prevents a definitive response. In this room, port 1225 is the gated control channel.

**Important distinction:**

- `open`: a service is accepting connections.
- `closed`: the host is reachable, but no service is listening on that port.
- `filtered`: a filter prevents Nmap from determining the port's state.

---

## 🌐 4. Read the Power Grid Dashboard — Port 80

The web dashboard is available over HTTP:

```bash
curl http://MACHINE_IP
```

I also inspected the page source in the browser. The dashboard contains a notice that points to a relay broadcasting over **UDP port 40311**:

```text
grid relay still broadcasting on UDP 40311, kill it later
```

This source-code clue provides the next investigation target. A normal browser view may not show comments or other information embedded in the HTML, so checking the page source is useful during web reconnaissance.

**Next step:** investigate UDP port `40311`.

---

## 🧩 5. Service and Version Detection — Port 8080

The initial scan only gives Nmap's service guess. I used `-sV` to probe port 8080 and identify the running application and version:

```bash
nmap -sV -p 8080 MACHINE_IP
```

The service reports:

| Port | State | Service | Version |
| ----: | ----- | ------- | ------- |
| 8080/tcp | open | http-proxy | GridManager/1.6.1 |

**Answer to Question 2:** `1.6.1`

The version string identifies the grid management software as **GridManager 1.6.1**. Version information is useful during an assessment because it can be checked against vendor advisories and vulnerability databases. A version string alone does not prove that a particular vulnerability is exploitable.

---

## 📡 6. Banner Grabbing — Port 3000

Nmap's service guess for port 3000 is not enough to identify the actual application. I connected directly with Netcat:

```bash
nc MACHINE_IP 3000
```

The service responds with a banner identifying itself as **Techo-Relay v3.1**, a crew-only communications daemon. Its greeting leaks a flag:

```text
THM{b4nd1t_c0mms_l3ak3d}
```

**Answer to Question 3:** `THM{b4nd1t_c0mms_l3ak3d}`

This is an example of information disclosure through an overly revealing service banner. Once the flag is recorded, close the connection with `Ctrl+C`.

---

## 📶 7. UDP Reconnaissance — Port 40311

The dashboard source identified UDP port 40311. Since UDP is connectionless, a scan may take longer and a lack of response does not necessarily mean that a port is closed.

I used Nmap's UDP scan with version detection and default scripts:

```bash
sudo nmap -sUVC -p 40311 MACHINE_IP
```

The response identifies a **Grid Relay Beacon**:

```text
**** GRID RELAY BEACON ****
Wareville Power-Grid Relay Frequency 40311
have found the grid relay broadcast!
control channel is locked down.
```

The beacon provides two essential pieces of information:

| Item | Value |
| ---- | ----- |
| Port-knock sequence | `24, 12, 2026` |
| Gated TCP control port | `1225` |

**Answer to Question 4:** `24,12,2026`

### 7.1 Why UDP scanning behaves differently

TCP uses a connection handshake. UDP does not establish a connection before sending data. Therefore, an unanswered UDP probe can be ambiguous: the service may be open but silent, or the probe may not have reached an active service.

In this room, the beacon's response confirms that UDP port 40311 is open and reveals the next step.

---

## 🚪 8. Port Knocking — Open Port 1225

Port knocking is a firewall technique in which a specific sequence of connection attempts to selected ports triggers a firewall rule. When the correct sequence is received in the expected order, the firewall temporarily permits access to a protected port for the source IP address.

The beacon provides the sequence:

1. `24`
2. `12`
3. `2026`

I sent the knocks in that exact order:

```bash
nmap -Pn -n -p 24 MACHINE_IP && nmap -Pn -n -p 12 MACHINE_IP && nmap -Pn -n -p 2026 MACHINE_IP
```

The `&&` operator ensures that the commands execute in sequence. The options are important:

| Option | Purpose |
| ------ | ------- |
| `-Pn` | Skip host discovery and treat the target as online. |
| `-n` | Disable DNS resolution. |
| `-p` | Specify the single port to probe. |

The knock ports can report as closed; the important part is that the firewall sees the connection attempts in the required order.

### 8.1 Verify the newly opened port

After completing the sequence, I checked the gated port:

```bash
nmap -p 1225 MACHINE_IP
```

Port `1225/tcp` is now open.

**Answer to Question 5:** `1225`

---

## 🔓 9. Connect to the Uncovered Control Channel

With port 1225 open, I connected to the service using Netcat:

```bash
nc MACHINE_IP 1225
```

The service responds with an access confirmation:

```text
*** TECHO'S RELAY UNLOCKED - ACCESS OK ***

You found the way in.
Techo did not expect anyone left
in town to come knocking.
```

The final banner reveals the room's last flag:

```text
THM{f0und_th3_w4y_1n}
```

**Answer to Question 6:** `THM{f0und_th3_w4y_1n}`

The hidden control channel has been reached, and the room's objective is complete.

---

## ✅ 10. Complete Answer Sheet

| # | TryHackMe question | Accepted answer |
| -: | ------------------ | --------------- |
| 1 | How many TCP ports were open on the initial Nmap scan? | `4` |
| 2 | What version string does the service on port 8080 report? | `1.6.1` |
| 3 | What flag does the Techo-Relay service on port 3000 reveal in its banner? | `THM{b4nd1t_c0mms_l3ak3d}` |
| 4 | What is the port-knock sequence broadcast by the Techo-Relay on UDP 40311? | `24,12,2026` |
| 5 | Which TCP port opens after a successful knock? | `1225` |
| 6 | What is the final flag from the uncovered service? | `THM{f0und_th3_w4y_1n}` |

Task 1 requires no answer. Task 2 contains the six questions above.

---

## 🧰 11. Commands Used

```bash
### Default TCP scan
nmap MACHINE_IP

### Scan the full TCP port range
nmap -p- MACHINE_IP

### Inspect the web dashboard
curl http://MACHINE_IP

### Detect the service and version on port 8080
nmap -sV -p 8080 MACHINE_IP

### Grab the service banner on port 3000
nc MACHINE_IP 3000

### Scan the UDP relay beacon
sudo nmap -sUVC -p 40311 MACHINE_IP

### Send the port knocks in the required order
nmap -Pn -n -p 24 MACHINE_IP && nmap -Pn -n -p 12 MACHINE_IP && nmap -Pn -n -p 2026 MACHINE_IP

### Verify the gated port
nmap -p 1225 MACHINE_IP

### Connect to the unlocked service
nc MACHINE_IP 1225
```

`MACHINE_IP` is a placeholder for the target address displayed by the active TryHackMe lab. The address can change between lab sessions.

---

## 🛡️ 12. SOC Analyst and Blue Team Lessons

### 12.1 Enumerate both TCP and UDP

- A default TCP scan covers only common TCP ports.
- A full TCP scan can reveal services on unusual or filtered ports.
- UDP services need separate investigation.
- A host should not be considered fully assessed based on TCP results alone.

### 12.2 Investigate service exposure and version information

- Unexpected services should be identified rather than trusted based only on their port number.
- Version detection can help prioritise software that needs patch review.
- Service banners should disclose only the minimum information necessary.
- Exposed internal management interfaces should be restricted and monitored.

### 12.3 Treat information in banners and web source as evidence

- HTML comments and page source can reveal infrastructure details.
- A service banner can disclose internal software names, versions, or sensitive information.
- Security reviews should include checks for accidental information disclosure.
- Findings should be recorded and validated rather than assumed to be exploitable.

### 12.4 Monitor unusual network behaviour

- Monitor unexpected TCP and UDP listeners.
- Investigate services that appear only after a specific sequence of connection attempts.
- Review firewall rules that dynamically allow access to protected ports.
- Correlate connection attempts with firewall and service logs.
- Restrict sensitive control channels with strong authentication and network access controls.

### 12.5 Defensive view of port knocking

Port knocking can reduce the visibility of a service, but it should not be treated as a replacement for authentication or authorisation. If a sequence is exposed in a banner or broadcast, another party can reproduce it. Sensitive control services still need strong access controls, monitoring, and secure configuration.

---

## 🧠 13. Key Takeaways

1. Nmap's default scan is a starting point, not a complete inventory of TCP services.
2. `-p-` can reveal services on unusual or filtered ports.
3. Nmap's service label may be only a guess; use `-sV` and direct inspection to identify the application.
4. Netcat is useful for reading raw service banners.
5. Web page source can contain clues that are not visible in the rendered page.
6. UDP needs separate scanning and can produce ambiguous results when services do not reply.
7. Port knocking depends on sending the correct sequence in the correct order.
8. A filtered port can become reachable after a firewall rule is triggered.
9. Port knocking does not replace strong authentication or secure network controls.
10. Defenders should monitor exposed services, unexpected UDP traffic, dynamic firewall changes, and information leaked through banners.

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html)

---

## 🏆 14. Day 20 Completion Summary

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe Advent of Cyber 2026" />
  <img src="https://img.shields.io/badge/Day-20-blue?style=for-the-badge" alt="Day 20" />
  <img src="https://img.shields.io/badge/Room-100%25%20Complete-success?style=for-the-badge" alt="Room completed" />
</p>

| Achievement | Result |
| ----------- | ------ |
| Room | Casing the Joint |
| Initial open TCP ports | 4 |
| Identified management software | GridManager 1.6.1 |
| Banner-grabbing service | Techo-Relay v3.1 on port 3000 |
| UDP beacon | Port 40311 |
| Port-knock sequence | `24, 12, 2026` |
| Unlocked control channel | TCP port 1225 |
| Questions answered | 6 / 6 |
| Room progress | 100% |
| Final result | ✅ Completed |

### Skills practised

- TCP port scanning and full-range enumeration.
- Service and version detection with Nmap.
- HTTP page-source inspection.
- Netcat banner grabbing.
- UDP service fingerprinting.
- Port knocking and firewall-state verification.
- Network exposure analysis and defensive monitoring.

---

## ⚠️ Disclaimer

This writeup documents an educational exercise performed in the authorised TryHackMe Advent of Cyber lab. All commands are intended for the assigned training machine. Only scan or test systems for which you have explicit permission, and follow the relevant scope and rules of engagement.

---

<p align="center">
  <b>Keep learning. Keep investigating. Keep securing. 🔐</b>
</p>

---

## Related write-ups

[Day 19 write-up](../day-19/index.md) · [Advent of Cyber homepage](../index.md) · [Day 21 write-up](../day-21/index.md)
