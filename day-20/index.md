---
title: "TryHackMe Advent of Cyber 2026 Day 20: Casing the Joint | Nmap & Port Knocking"
description: "Day 20 walkthrough covering TCP port scanning, Nmap service detection, banner grabbing, UDP discovery, port knocking, and accessing a hidden TCP service."
permalink: /day-20/
tags:
- TryHackMe
- Advent of Cyber 2026
- Casing the Joint
- Nmap
- Port Scanning
- TCP
- UDP
- Banner Grabbing
- Port Knocking
- Network Reconnaissance
- Penetration Testing
---

# 🎄 Advent of Cyber 2026 - Day 20 - Casing the Joint • Dec 16, 2026

**Source:** YouTube  
[This Port Only Opens If You Knock Right | TryHackMe Advent of Cyber 2026 Day 20](https://www.youtube.com/embed/PApJCdDH9_A?autoplay=0&mute=0&controls=1&origin=https%3A%2F%2Ftryhackme.com&playsinline=1&showinfo=0&rel=0&iv_load_policy=3&modestbranding=1&enablejsapi=1&widgetid=3&forigin=https%3A%2F%2Ftryhackme.com%2Froom%2Fnmap-aoc2026-qd4d569xun&aoriginsup=1&vf=3)

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe Advent of Cyber 2026" />
  <img src="https://img.shields.io/badge/Day-20-blue?style=for-the-badge" alt="Day 20" />
  <img src="https://img.shields.io/badge/Status-Success-brightgreen?style=for-the-badge" alt="Success" />
</p>

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Date:** 16 December 2026  
**Day:** 20  
**Room:** Casing the Joint  
**Category:** Network Reconnaissance · Nmap · Port Scanning · Port Knocking  
**Environment:** Kali Linux / TryHackMe AttackBox + target machine  
**Target IP used in this walkthrough:** `10.130.174.58`  
**Primary Focus:** TCP and UDP scanning, service/version detection, banner grabbing, and port knocking  
**Room Status:** In progress until the final flag is retrieved and accepted

> **Note:** TryHackMe target IP addresses are temporary and can change when a machine is restarted. Replace `10.130.174.58` with the IP displayed on your own room connection card.

---

## 📌 1. Introduction

In Day 20, **Casing the Joint**, Wareville is in trouble. Techo has taken control of the town's power-grid control server and restricted access. McSkidy needs to identify the services running on the server and find a hidden control channel being used by the Bandits.

The objective is to perform network reconnaissance, discover open ports, identify services, read service banners, investigate a UDP relay beacon, and use a specific port-knock sequence to open a hidden TCP port.

This room introduces a practical Nmap workflow:

- Run an initial TCP scan.
- Scan all TCP ports to find services outside Nmap's default top 1,000 ports.
- Detect the service and version running on a specific port.
- Grab a raw service banner with Netcat.
- Discover and query a UDP service.
- Use port knocking to trigger a firewall rule.
- Connect to the newly exposed service and retrieve the final flag.

**Core lesson:** A port scan reveals the exposed surface; service detection and banner grabbing explain what is listening; port knocking can reveal a service that is otherwise filtered.

## 🎯 2. Learning Objectives

By completing this room, I practised how to:

- Run a basic TCP scan with Nmap.
- Interpret open, closed, and filtered port states.
- Scan all 65,535 TCP ports using `-p-`.
- Detect service names and version strings using `-sV`.
- Grab a service banner using Netcat (`nc`).
- Perform a UDP scan using `-sU`.
- Understand why UDP scan results can be slower or less conclusive than TCP results.
- Identify a port-knock sequence from a UDP service response.
- Send port knocks in the correct order.
- Verify and connect to a newly opened TCP service.

---

## 🖥️ 3. Lab Setup — Connect to the Target

### 3.1 Start the lab

1. Open the TryHackMe **Casing the Joint** room.
2. Click **Start Lab Machine**.
3. Start the AttackBox, or connect from your own Kali Linux machine using the TryHackMe VPN.
4. Wait until the target machine is fully started.
5. Copy the target IP shown by TryHackMe.

For this walkthrough, the target IP was:

```text
10.130.174.58
```

### 3.2 Prepare the terminal

Check that Nmap and Netcat are installed:

```bash
nmap --version
nc -h
```

If you are using Kali Linux, both tools are normally available. Run privileged scans with `sudo` when required.

Set a shell variable for convenience:

```bash
TARGET=10.130.174.58
```

If your target IP is different, replace the address above.

---

## 🔎 4. Task 1 — Initial TCP Port Scan

Start with a default Nmap scan:

```bash
nmap $TARGET
```

By default, Nmap scans the 1,000 most commonly used TCP ports. The scan identifies which ports are open and displays Nmap's best guess at the service associated with each port.

### 4.1 Scan results

The initial scan returned:

```text
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
3000/tcp open  ppp
8080/tcp open  http-proxy
```

There are **four open TCP ports**:

| Port | State | Nmap service guess |
| ---: | --- | --- |
| `22/tcp` | Open | SSH |
| `80/tcp` | Open | HTTP |
| `3000/tcp` | Open | PPP |
| `8080/tcp` | Open | HTTP proxy |

The service name in the third column is only Nmap's initial guess based on the port number. It does not necessarily identify the actual application.

### 4.2 Scan all TCP ports

The default scan does not cover every possible TCP port. Use `-p-` to scan the full TCP port range:

```bash
nmap -p- $TARGET
```

The full scan also identifies:

```text
1225/tcp filtered
```

Port `1225` is filtered at this stage. It is not yet accessible, but it is an important clue: the hidden control channel is gated by a firewall rule.

### 4.3 Task 1 — Answer

| Question | Answer |
| --- | --- |
| How many TCP ports were open on the initial Nmap scan? | **`4`** |

**Task 1:** ✅ Completed.

---

## 🌐 5. Task 2 — Inspect the Web Dashboard (Port 80)

The target also exposes an HTTP service on port `80`.

Open the dashboard in a browser:

```text
http://10.130.174.58
```

Alternatively, retrieve the page from the terminal:

```bash
curl http://$TARGET
```

Inspect the HTML source. You can use **View Page Source** in the browser or save the response:

```bash
curl -s http://$TARGET -o dashboard.html
```

Search the downloaded page for useful clues:

```bash
grep -inE 'relay|broadcast|UDP|40311|port' dashboard.html
```

The dashboard source contains this notice:

```text
grid relay still broadcasting on UDP 40311, kill it later
```

This reveals that a UDP service is listening on port `40311`.

**Important clue:** The next step is to investigate UDP port `40311`, rather than guessing at random ports.

---

## 🧰 6. Task 3 — Service and Version Detection (Port 8080)

The initial scan identified port `8080` as `http-proxy`, but it did not identify the actual application version.

Use Nmap service detection:

```bash
nmap -sV -p 8080 $TARGET
```

The scan may take a little time.

### 6.1 Scan result

```text
PORT     STATE SERVICE    VERSION
8080/tcp open  http-proxy GridManager/1.6.1
```

The service reports:

```text
GridManager/1.6.1
```

This is the management software identified by the target. The version string is useful information during service enumeration and vulnerability assessment.

### 6.2 Task 3 — Answer

| Question | Answer |
| --- | --- |
| What version string does the service on port 8080 report? | **`GridManager/1.6.1`** |

**Task 3:** ✅ Completed.

---

## 📡 7. Task 4 — Banner Grabbing the Techo-Relay (Port 3000)

Nmap's service detection is useful, but some services reveal information immediately when a client connects. This is called **banner grabbing**.

Connect to TCP port `3000` using Netcat:

```bash
nc -nv $TARGET 3000
```

The service responds with a banner identifying itself as:

```text
+--------------------------------------------------+
|                 Techo-Relay v3.1                 |
+--------------------------------------------------+
|  Crew-only comms daemon.  If you are reading     |
|  this, you are either one of us or you are       |
|  very much not supposed to be here.              |
|                                                  |
|  Credentials dumped from comms relay:            |
|  FLAG: THM{b4nd1t_c0mms_l3ak3d}                  |
|                                                  |
+--------------------------------------------------+
```

The banner exposes a flag.

### 7.1 Flag from port 3000

```text
THM{b4nd1t_c0mms_l3ak3d}
```

Press `Ctrl+C` to close the connection if it remains open.

### 7.2 Task 4 — Answer

| Question | Answer |
| --- | --- |
| What flag does the Techo-relay service on port 3000 reveal in its banner? | **`THM{b4nd1t_c0mms_l3ak3d}`** |

**Task 4:** ✅ Completed.

---

## 📻 8. Task 5 — Discover the UDP Grid Relay Beacon (Port 40311)

The web dashboard revealed that the grid relay is broadcasting on UDP port `40311`.

TCP and UDP behave differently. TCP uses a connection handshake, while UDP is connectionless. As a result, a UDP scan may take longer, and a lack of response does not always mean a port is closed.

### 8.1 Scan the UDP port with Nmap

Run:

```bash
sudo nmap -sUVC -p 40311 $TARGET
```

Options used:

| Option | Meaning |
| --- | --- |
| `-sU` | Perform a UDP scan |
| `-V` | Enable version detection |
| `-C` | Run default Nmap scripts |
| `-p 40311` | Scan only UDP port 40311 |

The scan identifies the UDP service and may display its response in the fingerprint output.

### 8.2 Query the UDP service with Netcat

You can also send a UDP request using Netcat:

```bash
nc -u -nv -w 3 $TARGET 40311
```

The relay responds with:

```text
**** GRID RELAY BEACON ****
Wareville Power-Grid Relay Frequency 40311

You have found the grid relay broadcast!
The control channel is locked down.

To open the control channel (port 1225),
knock in order: 24, 12, 2026

**** END TRANSMISSION ****
```

The beacon reveals two important details:

- The hidden control channel is TCP port `1225`.
- The required knock sequence is `24, 12, 2026`.

### 8.3 Task 5 — Answer

| Question | Answer |
| --- | --- |
| What is the port-knock sequence broadcast by the Techo-relay on UDP 40311? | **`24,12,2026`** |
| Which TCP port opens after a successful knock? | **`1225`** |

**Task 5:** ✅ Completed.

---

## 🚪 9. Task 6 — Port Knocking to Open TCP Port 1225

Port knocking is a firewall technique. A service monitors connection attempts to a specific sequence of ports. When the correct sequence is received in the correct order, the firewall changes its rules and allows access to a protected port.

In this room, the required sequence is:

```text
24 → 12 → 2026
```

The sequence must be sent in order and quickly. The room's walkthrough uses Nmap with `-Pn` and `-n` to avoid host discovery and DNS lookup delays.

### 9.1 Send the knock sequence

Run the commands in one line, preserving the order:

```bash
nmap -Pn -n -p 24 $TARGET && nmap -Pn -n -p 12 $TARGET && nmap -Pn -n -p 2026 $TARGET
```

The `&&` operator ensures that each command runs after the previous command completes successfully.

Options:

| Option | Meaning |
| --- | --- |
| `-Pn` | Skip host discovery |
| `-n` | Disable DNS resolution |
| `-p` | Specify the port to probe |
| `&&` | Run the next command only if the previous command succeeds |

### 9.2 Verify the hidden port

After sending the knock sequence, check TCP port `1225`:

```bash
nmap -Pn -n -p 1225 $TARGET
```

The expected result is:

```text
PORT     STATE SERVICE
1225/tcp open  slinkysearch
```

The important change is that port `1225/tcp` is now **open** instead of filtered.

**Task 6:** ✅ Completed when port `1225` is reported open.

---

## 🔓 10. Task 7 — Connect to the Uncovered Service

Now that the firewall has opened the hidden port, connect to it using Netcat:

```bash
nc -nv $TARGET 1225
```

The service should display a message similar to:

```text
+--------------------------------------------------+
|    *** TECHO'S RELAY UNLOCKED - ACCESS OK ***    |
|                                                  |
|   You found the way in.                          |
|   Techo did not expect anyone left               |
|   in town to come knocking.                      |
|                                                  |
|   Here is your proof of access:                  |
```

Read the rest of the banner. The service displays the final room flag after the proof-of-access message.

### 10.1 Final flag

The final flag value was not included in the terminal output captured for this writeup. Retrieve it directly from the live service:

```bash
nc -nv $TARGET 1225
```

Copy the complete `THM{...}` value displayed after `Here is your proof of access:`.

```text
THM{PASTE_THE_FINAL_FLAG_FROM_THE_SERVICE_HERE}
```

> **Do not submit the placeholder above.** It is not a real flag. Replace it with the exact value returned by the target service, then verify it in TryHackMe.

**Task 7:** ⏳ Pending final flag capture and validation.

---

## 🧾 11. Complete Command Summary

The following commands reproduce the main workflow from the beginning to the final service.

```bash
# Set the target IP
TARGET=10.130.174.58

# 1. Initial TCP scan
nmap $TARGET

# 2. Scan all TCP ports
nmap -p- $TARGET

# 3. Inspect the web dashboard
curl http://$TARGET

# 4. Detect the version on port 8080
nmap -sV -p 8080 $TARGET

# 5. Grab the banner from port 3000
nc -nv $TARGET 3000

# 6. Scan the UDP relay
sudo nmap -sUVC -p 40311 $TARGET

# 7. Query the UDP relay beacon
nc -u -nv -w 3 $TARGET 40311

# 8. Perform the port-knock sequence in order
nmap -Pn -n -p 24 $TARGET && nmap -Pn -n -p 12 $TARGET && nmap -Pn -n -p 2026 $TARGET

# 9. Verify that port 1225 is open
nmap -Pn -n -p 1225 $TARGET

# 10. Connect to the hidden service and read the final flag
nc -nv $TARGET 1225
```

---

## 🏁 12. Accepted Answers and Flags

| # | Question | Answer |
| ---: | --- | --- |
| 1 | How many TCP ports were open on the initial Nmap scan? | `4` |
| 2 | What version string does the service on port 8080 report? | `GridManager/1.6.1` |
| 3 | What flag does the Techo-relay service on port 3000 reveal in its banner? | `THM{b4nd1t_c0mms_l3ak3d}` |
| 4 | What is the port-knock sequence broadcast by the Techo-relay on UDP 40311? | `24,12,2026` |
| 5 | Which TCP port opens after a successful knock? | `1225` |
| 6 | What is the final flag from the uncovered service? | Retrieve from TCP port `1225` |

### Confirmed flag

```text
THM{b4nd1t_c0mms_l3ak3d}
```

### Final flag

```text
THM{PASTE_THE_FINAL_FLAG_FROM_THE_SERVICE_HERE}
```

The second value is deliberately left as a placeholder because it must be copied from the live service banner.

---

## 🧠 13. Key Takeaways

1. Nmap's default TCP scan checks the 1,000 most common TCP ports.
2. The `-p-` option scans the full TCP port range.
3. An open port indicates that a service is accepting connections; a filtered port indicates that filtering prevents Nmap from determining whether it is open.
4. The `-sV` option helps identify the service and version behind a port.
5. Netcat can connect directly to a service and reveal its banner.
6. UDP scanning uses `-sU` and can be less conclusive than TCP scanning.
7. Information exposed by a web page or service banner can guide the next enumeration step.
8. Port knocking depends on sending the correct sequence in the correct order.
9. The hidden port may remain filtered until the firewall receives the correct knock sequence.
10. Always verify the newly opened port and inspect the service response to obtain the final flag.

---

## 🛠️ 14. Skills Practised

| Skill | Practical experience |
| --- | --- |
| Network Reconnaissance | Identified exposed TCP and UDP services |
| Nmap Basics | Performed a default TCP scan |
| Full Port Scanning | Used `-p-` to inspect all TCP ports |
| Service Detection | Identified `GridManager/1.6.1` |
| Banner Grabbing | Retrieved the Techo-Relay banner using Netcat |
| Web Enumeration | Inspected the port 80 dashboard for clues |
| UDP Scanning | Investigated UDP port `40311` |
| Port Knocking | Sent `24, 12, 2026` in the correct order |
| Firewall Behaviour | Observed port `1225` change from filtered to open |
| Service Enumeration | Connected to the hidden TCP service |
| Flag Retrieval | Captured the exposed flag from port 3000; final flag pending |

---

## 🏆 15. Day 20 Completion Summary

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe Advent of Cyber 2026" />
  <img src="https://img.shields.io/badge/Day-20-blue?style=for-the-badge" alt="Day 20" />
  <img src="https://img.shields.io/badge/Progress-5%2F6%20answers%20confirmed-orange?style=for-the-badge" alt="Five of six answers confirmed" />
</p>

| Achievement | Result |
| --- | --- |
| Room | Casing the Joint |
| Target IP used | `10.130.174.58` |
| Initial open TCP ports | 4 |
| Port 8080 service | `GridManager/1.6.1` |
| Techo-Relay banner flag | `THM{b4nd1t_c0mms_l3ak3d}` |
| UDP beacon | `40311` |
| Port-knock sequence | `24, 12, 2026` |
| Hidden TCP port | `1225` |
| Final flag | Pending capture from the hidden service |
| Room progress | Final flag not yet verified |

### What I gained from this room

- Practical experience with Nmap TCP and UDP scans.
- Better understanding of service and version detection.
- Experience inspecting web content for reconnaissance clues.
- Practice retrieving service banners with Netcat.
- Understanding of port knocking and firewall-gated services.
- Experience following a multi-step enumeration path to uncover a hidden service.

---

## ⚠️ Disclaimer

This writeup documents an educational exercise performed in the authorised TryHackMe Advent of Cyber lab. The target IP and services belong to the temporary training environment.

Only scan or interact with systems for which you have explicit permission. Do not apply port scanning, banner grabbing, or port-knocking techniques to third-party systems without authorisation.

---

<p align="center">
  <b>🎄 TryHackMe Advent of Cyber 2026 — Day 20: Casing the Joint</b><br />
  Nmap · TCP & UDP Scanning · Banner Grabbing · Port Knocking<br />
  Enumerate carefully. Follow the clues. Knock in the right order. 🔐
</p>

<p align="center">
  #TryHackMe #AdventOfCyber2026 #Nmap #PortScanning #NetworkReconnaissance #PortKnocking #KaliLinux #CyberSecurity #PenetrationTesting
</p>
