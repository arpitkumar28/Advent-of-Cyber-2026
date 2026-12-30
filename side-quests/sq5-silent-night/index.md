---
title: "TryHackMe SQ5 Silent Night Walkthrough: Memory & Network Forensics"
description: "Follow the TryHackMe Silent Night SideQuest walkthrough: analyze Windows memory, DLL side-loading and PCAP evidence, then investigate TLS decryption."
permalink: /side-quests/sq5-silent-night/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "Cypher Creek"
  - "SideQuest"
  - "Digital Forensics"
---

# SQ5: Silent Night Memory and Network Forensics

## Learning focus

This investigation correlates memory, a DLL, TLS traffic and encrypted application data. The page distinguishes observed process evidence from key recovery and decryption steps reconstructed during the lab.

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026 — Cypher Creek SideQuests  
**Category:** Digital Forensics  
**Difficulty:** Hard  
**Room Points:** 120  
**Status:** Completed — 100%  
**Target:** Clara Frost's Windows laptop  
**Primary Focus:** Memory forensics, DLL side-loading, reverse engineering, TLS decryption and RC4.

---

## 1. Overview

In SQ5 — Silent Night, Sheriff Hashley asks us to investigate a compromised laptop belonging to `clara.frost`.

The laptop executed a small depot utility and later connected to an unknown server. Two forensic artifacts were preserved:

- `memory.mem` — Windows memory capture.
- `capture.pcapng` — Network traffic capture.

The objective was to identify the suspicious program, investigate the malicious activity, locate the contacted server, recover the encrypted information and obtain the final flag.

This challenge combines memory forensics, reverse engineering, cryptographic analysis and network forensics.

## 2. Objectives

- Identify the suspicious program running on Clara's laptop.
- Find the malicious DLL loaded by the program.
- Investigate how the program generates its hidden token.
- Identify the remote server contacted by the laptop.
- Investigate the server's weak TLS configuration.
- Recover and decrypt the protected manifest.
- Reconstruct the complete challenge flag.

## 3. Lab Environment

**RDP credentials provided by TryHackMe:**

```text
Username: Administrator
Password: Provided in the room
```

**Evidence directory:**

```text
C:\Users\Administrator\Desktop\artifacts
```

**Evidence files:**

```text
artifacts/
├── memory.mem
└── capture.pcapng
```

### Important Tools

- Volatility 3
- Wireshark
- TShark
- Ghidra
- Python 3
- CyberChef
- OpenSSL
- Windows PowerShell

## 4. Investigation Methodology

The investigation can be divided into six stages:

1. Memory image triage.
2. Suspicious process identification.
3. DLL side-loading investigation.
4. Reverse engineering and token reconstruction.
5. Network traffic and TLS investigation.
6. RC4 decryption and flag recovery.

---

## 5. Stage 1 — Memory Forensics

The first artifact is `memory.mem`, a memory image of Clara's Windows laptop.

Memory analysis helps identify:

- Running processes.
- Process command lines.
- Loaded DLLs.
- Environment variables.
- Suspicious modules.
- Application artefacts.

### Step 1.1 — Identify Suspicious Processes

Use Volatility 3 to inspect the Windows process list.

```powershell
py C:\Users\Administrator\Desktop\tools\volatility3-2.28.2\vol.py -f C:\Users\Administrator\Desktop\artifacts\memory.mem windows.pslist
```

Filter for the depot utility:

```powershell
py C:\Users\Administrator\Desktop\tools\volatility3-2.28.2\vol.py -f C:\Users\Administrator\Desktop\artifacts\memory.mem windows.pslist | findstr /i depot
```

**Finding:**

```text
Process: DepotView.exe
PID: 8844
```

The process was running from Clara's user profile:

```text
C:\Users\clara.frost\AppData\Local\CypherCreek\DepotView\DepotView.exe
```

A program running from a user-writable application directory deserves further investigation, especially when it is associated with unexpected external network activity.

### Step 1.2 — Investigate the Process Command Line

```powershell
py C:\Users\Administrator\Desktop\tools\volatility3-2.28.2\vol.py -f C:\Users\Administrator\Desktop\artifacts\memory.mem windows.cmdline
```

The process information helps establish how the application was launched and which user session was involved.

### Step 1.3 — Identify Loaded DLLs

Inspect the modules loaded by the suspicious process:

```powershell
py C:\Users\Administrator\Desktop\tools\volatility3-2.28.2\vol.py -f C:\Users\Administrator\Desktop\artifacts\memory.mem windows.dlllist --pid 8844
```

**Important finding:**

Two versions of `VERSION.dll` were loaded.

```text
C:\Users\clara.frost\AppData\Local\CypherCreek\DepotView\VERSION.dll

C:\Windows\System32\version.dll
```

The first DLL is located beside the depot utility rather than in the normal Windows System32 directory.

This indicates suspicious DLL loading behaviour.

---

## 6. Stage 2 — DLL Side-Loading

The suspicious DLL is:

```text
VERSION.dll
```

The application loads a DLL with this name from its application directory, allowing the planted DLL to be loaded before the legitimate Windows library.

This is an example of **DLL side-loading / DLL search-order hijacking**.

### Why Is This Dangerous?

A legitimate executable can load a malicious DLL placed in a location searched before the trusted system directory.

This allows malicious code to execute inside an otherwise ordinary application process.

### Key Indicators

| Indicator | Finding |
|---|---|
| Executable | `DepotView.exe` |
| Process ID | `8844` |
| Suspicious DLL | `VERSION.dll` |
| Suspicious location | Clara's application directory |
| Legitimate library | `C:\Windows\System32\version.dll` |
| Technique | DLL side-loading |

### Step 2.1 — Inspect the DLL

The suspicious module can be dumped using Volatility:

```powershell
py C:\Users\Administrator\Desktop\tools\volatility3-2.28.2\vol.py -o C:\Users\Administrator\Desktop\out -f C:\Users\Administrator\Desktop\artifacts\memory.mem windows.dlllist --pid 8844 --dump
```

The extracted DLL can then be investigated using Ghidra.

### Step 2.2 — Reverse Engineer the DLL

The DLL acts as a proxy for the legitimate Windows version-information library.

The important exported function is:

```text
VerQueryValueW
```

The suspicious implementation intercepts a particular version-resource query:

```text
\StringFileInfo\040904b0\DepotToken
```

Instead of simply returning the normal version resource, the DLL generates a custom token.

The code obtains an environment variable named:

```text
DEPOT_SESSION
```

It then combines that value with an embedded byte table using XOR.

### Main Observation

The token is not stored as a normal readable string in the process.

It is reconstructed when the application requests the custom `DepotToken` resource.

---

## 7. Stage 3 — Recover the Environment Variable

Use Volatility to inspect the environment variables belonging to `DepotView.exe`.

```powershell
py C:\Users\Administrator\Desktop\tools\volatility3-2.28.2\vol.py -f C:\Users\Administrator\Desktop\artifacts\memory.mem windows.envars --pid 8844 | findstr DEPOT
```

**Recovered environment variable:**

```text
DEPOT_SESSION=CC7F-4E2A-91D3
```

This is not the final RC4 key by itself.

It is one input used by the malicious DLL to construct the token.

---

## 8. Stage 4 — Reconstruct the Depot Token

Reverse engineering the DLL reveals the following operation:

```text
token[i] = DEPOT_SESSION[i % length] XOR TABLE[i]
```

The operation is repeated for 23 bytes.

### Embedded Byte Table

The embedded table recovered from the DLL is:

```text
170b7a3d795c766d0f1c5e59306c0b0344196a042b011e
```

### Token Reconstruction Script

Create a Python file named:

```text
recover_token.py
```

Use:

```python
env = b"CC7F-4E2A-91D3"

table = bytes.fromhex(
    "170b7a3d795c766d0f1c5e59306c0b0344196a042b011e"
)

token = bytes(
    env[i % len(env)] ^ table[i]
    for i in range(23)
)

print("Recovered token:")
print(token.decode())
```

Run:

```bash
python3 recover_token.py
```

**Recovered token:**

```text
THM{Th3_N1ght_H@s_G0n3_
```

This is the first part of the final flag and also the key used in the later RC4 decryption.

---

## 9. Stage 5 — Network Forensics

The second artifact is:

```text
capture.pcapng
```

Open it in Wireshark.

The goal is to identify the external server contacted by Clara's laptop and investigate the TLS communication.

### Step 5.1 — Inspect TLS Traffic

Use this Wireshark display filter:

```text
tls
```

To identify TLS ClientHello packets containing the server name:

```text
tls.handshake.extensions_server_name
```

The suspicious server name is:

```text
silent-night.thm
```

### Step 5.2 — Identify the Server

**Recovered server details:**

| Field | Finding |
|---|---|
| Hostname | `silent-night.thm` |
| Server IP | `192.168.1.141` |
| Protocol | TLS |
| Service | HTTPS |
| Client application | `DepotView.exe` |

The network capture contains a short TLS communication with this server.

The capture does not show a matching DNS lookup for this hostname, which is an important investigative observation.

### Step 5.3 — Inspect the TLS Certificate

The server's certificate uses a 1024-bit RSA public key.

Further inspection identifies a weakness: the RSA prime factors are unusually close to one another.

This makes the RSA modulus vulnerable to Fermat factorisation.

### Step 5.4 — Identify the Cipher Suite

The server uses:

```text
TLS_RSA_WITH_AES_128_GCM_SHA256
```

This is a static RSA key-exchange cipher suite.

It does not provide forward secrecy.

Consequently, recovering the server's RSA private key can allow an analyst to decrypt the captured TLS session.

---

## 10. Stage 6 — RSA Key Recovery and TLS Decryption

The server's weak RSA modulus can be investigated using Fermat factorisation.

The mathematical idea is:

```text
N = p × q
```

When the two prime factors are very close, Fermat's method can efficiently search for:

```text
N = a² - b²
```

Therefore:

```text
N = (a - b)(a + b)
```

Recovering the factors makes it possible to derive the private RSA key.

The resulting private key can be used in the authorised forensic analysis of the captured TLS session.

### Why TLS Decryption Is Possible

The captured communication uses static RSA key exchange instead of an ephemeral Diffie-Hellman exchange.

This means the server's private RSA key is sufficient to recover the session's premaster secret from the recorded handshake.

With the recovered key, Wireshark can decrypt the applicable captured TLS session.

### Investigation Result

The decrypted HTTPS traffic exposes a request to:

```text
GET /manifest/latest
```

The server response contains a manifest describing the encrypted payload.

The relevant fields indicate:

```text
Cipher: RC4
Key: depot token
Sealed: dc1d91063867819b6ed4940a6eba2dede7b7a87c35058190
```

The important point is that the manifest identifies the previously reconstructed depot token as the RC4 key.

---

## 11. Stage 7 — RC4 Decryption

The recovered token is used to decrypt the sealed manifest payload.

### Encrypted Data

```text
dc1d91063867819b6ed4940a6eba2dede7b7a87c35058190
```

### Python RC4 Implementation

Create:

```text
decrypt_payload.py
```

Use:

```python
def rc4(key: bytes, data: bytes) -> bytes:
    if not key:
        raise ValueError("RC4 key cannot be empty")

    S = list(range(256))
    j = 0

    # Key Scheduling Algorithm
    for i in range(256):
        j = (j + S[i] + key[i % len(key)]) % 256
        S[i], S[j] = S[j], S[i]

    # Pseudo-Random Generation Algorithm
    i = 0
    j = 0
    output = bytearray()

    for byte in data:
        i = (i + 1) % 256
        j = (j + S[i]) % 256

        S[i], S[j] = S[j], S[i]

        k = S[(S[i] + S[j]) % 256]
        output.append(byte ^ k)

    return bytes(output)


token = b"THM{Th3_N1ght_H@s_G0n3_"

sealed = bytes.fromhex(
    "dc1d91063867819b6ed4940a6eba2dede7b7a87c35058190"
)

decrypted = rc4(token, sealed)

print("Decrypted payload:")
print(decrypted.decode())
```

Run:

```bash
python3 decrypt_payload.py
```

**Recovered payload:**

```text
S1l3nt_Th1s_TiMe_Ar0unD}
```

Combine the reconstructed token with the decrypted payload to obtain the complete flag.

---

## 12. Final Accepted Flag

<details>
<summary>🔐 Reveal the SQ5 flag</summary>

```text
THM{Th3_N1ght_H@s_G0n3_S1l3nt_Th1s_TiMe_Ar0unD}
```

</details>

**Room:** SQ5 — Silent Night

**Final Status:** Completed — 100%

---

## 13. Complete Attack and Investigation Chain

```text
Clara's Windows Laptop
          |
          v
  Memory and PCAP Evidence
          |
          v
  Volatility 3 Analysis
          |
          v
  Identify DepotView.exe
          |
          v
  Investigate Loaded DLLs
          |
          v
  Discover Malicious VERSION.dll
          |
          v
  Reverse Engineer VerQueryValueW
          |
          v
  Recover DEPOT_SESSION
          |
          v
  Reconstruct Depot Token
          |
          v
  Wireshark Network Analysis
          |
          v
  Identify silent-night.thm
          |
          v
  Investigate Weak RSA Configuration
          |
          v
  Fermat Factorisation
          |
          v
  Decrypt Captured TLS Traffic
          |
          v
  Recover RC4 Encrypted Manifest
          |
          v
  Decrypt Payload Using Depot Token
          |
          v
     Recover Final Flag
```

---

## 14. Key Technical Concepts Learned

| Concept | What I Learned |
|---|---|
| Memory Forensics | Investigating running processes, loaded modules and environment variables |
| Volatility 3 | Analysing Windows memory images |
| DLL Side-Loading | How malicious DLLs can be loaded through application DLL search behaviour |
| DLL Proxying | How a malicious DLL can forward normal calls to a legitimate library |
| Reverse Engineering | Understanding suspicious application logic using Ghidra |
| Windows Environment Variables | Investigating process-specific runtime configuration |
| XOR | Reconstructing data from an embedded byte table and a known input |
| Network Forensics | Identifying suspicious connections in PCAPNG files |
| TLS | Understanding encrypted client-server communication |
| RSA | Understanding public-key encryption and private-key recovery |
| Fermat Factorisation | Exploiting RSA moduli whose prime factors are unusually close |
| Forward Secrecy | Understanding why static RSA key exchange is weaker than ephemeral key exchange |
| Wireshark | Inspecting TLS handshakes and decrypted application traffic |
| RC4 | Understanding a stream cipher and its key scheduling process |
| Python | Automating token reconstruction and payload decryption |

---

## 15. SOC Analyst / Blue Team Relevance

This challenge is especially useful for endpoint and network forensic investigations.

### Endpoint Investigation

A SOC Analyst should investigate:

- Unexpected processes executing from user-writable directories.
- Unusual DLLs loaded from application folders.
- Duplicate DLL names loaded from different locations.
- Suspicious environment variables.
- Applications making unexpected network connections.
- Unusual process activity associated with a user session.

### Network Investigation

A SOC Analyst should investigate:

- Connections to unfamiliar hostnames and IP addresses.
- TLS sessions using weak or outdated cryptographic configurations.
- Suspicious server certificates.
- HTTP requests recovered from decrypted traffic.
- Unexpected encrypted payloads.
- Traffic that lacks an expected DNS resolution event.

### Detection Opportunities

| Indicator | Investigation |
|---|---|
| `DepotView.exe` | Review execution path, parent process and user |
| Unexpected `VERSION.dll` | Investigate DLL location and signature |
| Duplicate DLL module names | Correlate loaded module paths |
| `silent-night.thm` | Review DNS, hosts-file and TLS evidence |
| `192.168.1.141` | Investigate the connection and destination context |
| RC4 | Identify use of outdated cryptographic algorithms |
| Weak RSA certificate | Review key size and cryptographic configuration |

### Defensive Recommendations

1. Install applications in protected directories.
2. Restrict write permissions on application directories.
3. Use secure DLL search configurations and safe DLL-loading APIs.
4. Monitor unexpected DLL loads using endpoint telemetry.
5. Protect sensitive process environment variables.
6. Avoid storing reusable secrets in process memory where possible.
7. Require modern TLS cipher suites that provide forward secrecy.
8. Use properly generated RSA keys of at least 2048 bits when RSA is required.
9. Disable outdated cryptographic algorithms such as RC4.
10. Correlate endpoint and network telemetry during incident investigations.

---

## 16. Lessons Learned

- A legitimate-looking executable does not guarantee legitimate behaviour.
- DLL side-loading can hide malicious functionality inside an ordinary application.
- Memory captures can preserve important evidence even after a malicious process has finished.
- Reverse engineering can reveal how hidden tokens and configuration values are generated.
- Environment variables can expose important security information.
- Weak RSA key generation can compromise recorded encrypted communications.
- Static RSA key exchange does not provide forward secrecy.
- Encryption does not make an unsafe application or protocol secure.
- RC4 and simple XOR-based obfuscation should not be treated as modern security controls.
- Combining memory forensics with network forensics gives investigators a more complete picture.

---

## 17. Completion Record

| Item | Result |
|---|---|
| Room | SQ5 — Silent Night |
| Category | Forensics |
| Difficulty | Hard |
| Room Points | 120 |
| Room Progress | 100% |
| Suspicious Program Identified | `DepotView.exe` |
| Malicious DLL Identified | `VERSION.dll` |
| Server Identified | `silent-night.thm` |
| Server IP | `192.168.1.141` |
| Token Recovered | Yes |
| TLS Traffic Investigated | Yes |
| RC4 Payload Decrypted | Yes |
| Flag | Accepted |
| Final Status | Completed |

---

## 18. Screenshot Evidence

Add original screenshots from the completed investigation where available.

```text
screenshots/
├── sq5-room-completed.png
├── sq5-evidence-files.png
├── sq5-process-investigation.png
├── sq5-dll-side-loading.png
├── sq5-environment-variable.png
├── sq5-token-reconstruction.png
├── sq5-network-investigation.png
├── sq5-tls-analysis.png
├── sq5-rc4-decryption.png
└── sq5-final-flag.png
```

The TryHackMe completion screenshot confirms the room reached 100%. Add other evidence screenshots only after capturing them from your own lab session.

---

## 19. References

- [TryHackMe — SQ5: Silent Night](https://tryhackme.com/room/sq5-silent-night-h2rt6drm)
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/)
- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [Ghidra Documentation](https://ghidra-sre.org/)
- [MITRE ATT&CK — DLL Search Order Hijacking (T1574.001)](https://attack.mitre.org/techniques/T1574/001/)
- [Microsoft — Dynamic-Link Library Search Order](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order)
- [SQ5 Technical Walkthrough — Silent Night](https://exploitnotes.hashnode.dev/sq5-silent-night)

---

**Author:** Arpit Kumar  
**Learning Focus:** Digital Forensics | Windows Security | Network Forensics | Blue Team | SOC Analyst L1

*Learning by doing. Investigating evidence. Building practical cybersecurity skills.*

---

## Related write-ups

[Cypher Creek SideQuest index](../../index.md) · [Previous SideQuest: SQ4](../sq4-hand-me-down/index.md) · [Day 24 final showdown](../../day-24/index.md) · [Next SideQuest: SQ6](../sq6-the-matryoshka/index.md)
