---
title: "TryHackMe SQ10: The Scaling of Mt. Ransummit Walkthrough"
description: "TryHackMe SQ10 walkthrough for The Scaling of Mt. Ransummit, with accepted checkpoints, investigation notes, and defensive lessons."
permalink: /side-quests/sq10-the-scaling-of-mt-ransummit/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "Cypher Creek"
  - "SideQuest"
  - "Network Security"
---

# TryHackMe SQ10: The Scaling of Mt. Ransummit Walkthrough

## Learning focus

This enterprise-style investigation follows evidence across web, broker, Linux and Active Directory boundaries. It also records negative findings so that a service or protocol that was not verified is not turned into a confirmed conclusion.

## Contents

1. [Stage One — stream-web](#stage-one-stream-web)
2. [Stage Two — stream-broker](#stage-two-stream-broker)
3. [Stage Three — creek-gw](#stage-three-creek-gw)
4. [Stage Four — domain discovery and creek file services](#stage-four-domain-discovery)
5. [Stage Five — DC-CREEK](#stage-five-dc-creek)
6. [Stage Six — DC-CYPHER](#stage-six-dc-cypher)
7. [Stage Seven — SUMMIT-DC](#stage-seven-summit-dc)
8. [Stage Eight — Summit Wallet](#stage-eight-summit-wallet)
9. [All accepted checkpoints](#all-accepted-checkpoints)

<p align="center">
&#x20; <img src="https://img.shields.io/badge/TryHackMe-SideQuest%2010-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe SQ10" />
&#x20; <img src="https://img.shields.io/badge/Difficulty-Insane-critical?style=for-the-badge" alt="Insane difficulty" />
&#x20; <img src="https://img.shields.io/badge/Category-Network-blue?style=for-the-badge" alt="Network" />
&#x20; <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Completed" />
&#x20; <img src="https://img.shields.io/badge/Checkpoints-8%2F8-brightgreen?style=for-the-badge" alt="Eight visible checkpoints accepted" />
</p>

<p align="center">
&#x20; <b>Eight accepted checkpoints across a segmented network — from an exposed data stream to Active Directory and the Creek Wallet vault.</b>
&#x20; <br />
&#x20; TryHackMe Advent of Cyber 2026 · Cypher Creek SideQuests
</p>

<p align="center">
&#x20; <a href="https://tryhackme.com/room/sq10-the-scaling-of-mt-ransummit-3d4r">TryHackMe Room</a> ·
&#x20; <a href="https://github.com/arpitkumar28">GitHub</a> ·
&#x20; <a href="https://www.linkedin.com/in/arpitkumar0211/">LinkedIn</a> ·
&#x20; <a href="https://arpitkumar28.github.io/Advent-of-Cyber-2026/">Live Portfolio</a>
</p>

---

## 1. Room information

| Field                     | Details                             |
| ------------------------- | ----------------------------------- |
| Platform                  | TryHackMe                           |
| Event                     | Advent of Cyber 2026                |
| Series                    | Cypher Creek SideQuests             |
| Room                      | SQ10 — The Scaling of Mt. Ransummit |
| Category                  | Network                             |
| Difficulty                | Insane                              |
| Points                    | 120                                 |
| Displayed duration        | 60 minutes                          |
| Task completion           | 1/1                                 |
| Visible checkpoint fields | 8/8 accepted                        |
| Room completion           | 100%                                |
| Completion date           | 25 December 2026                    |

### Completion results

| Achievement                    |       Result |
| ------------------------------ | -----------: |
| Room completion                |     **100%** |
| Room points                    |      **120** |
| XP notification                |   **+20 XP** |
| XP bonus shown                 |    **+4 XP** |
| Advent of Cyber raffle tickets |        **1** |
| Daily streak shown             | **115 days** |
| Ruby League position shown     |       **#9** |
| Ruby League points shown       |      **514** |

The completion page displayed “Room completed” and the room dashboard showed 100%. All eight named answer fields visible in Task 2 displayed “Correct Answer”.

> **Checkpoint-count note:** The room story says there are 13 flags on the climb. The Task 2 answer form visible during this run exposed eight named checkpoint fields. This write-up records those eight fields as accepted; it does not claim that 13 separate flag values were independently recovered.

**Room:** [SQ10 — The Scaling of Mt. Ransummit](https://tryhackme.com/room/sq10-the-scaling-of-mt-ransummit-3d4r)

---

## 2. Challenge scenario and objective

The scenario takes place in Cypher Creek, where the town’s shared financial system — the Creek Wallet — has been taken over by Summit Capital Partners. The fictional organisation controls the data stream moving money from the town towards the summit.

The wallet is protected by a multi-party key arrangement. The story describes five trustees and a requirement for three signatures to move funds. The key was split into shares and distributed among members of the “Frosty Five”.

The objective is to move through a segmented network, reclaim the checkpoints and ultimately open the Creek Wallet vault.

This is not a single-host Boot2Root challenge. It combines web services, a message broker, a Linux gateway, a file server, Windows domain controllers, Active Directory trust relationships and a final cryptographic recovery stage.

### Objectives

- Investigate the exposed Cypher Creek data stream.
- Enumerate the message broker and its operational queues.
- Reach the gateway host through the intended service path.
- Identify the local privilege boundary on the gateway.
- Investigate the Creek file server and Active Directory hierarchy.
- Follow the trust path towards Summit infrastructure.
- Complete the wallet objective.
- Submit the checkpoint answers and verify room completion.

---

## 3. Scope, lab setup and network map

All testing was performed inside the TryHackMe SQ10 network reachable through the active VPN connection.

**Rules of engagement:** The room explicitly excludes the VPN gateway from scope. Do not attack or pivot through it. Do not spray passwords or target public internet systems. Use only the assigned lab network and intended services.

### 3.1 Observed network map

| Host / component |                Address | Observed purpose                                |
| ---------------- | ---------------------: | ----------------------------------------------- |
| stream-web       |       `192.168.140.10` | Windows Server 2019 / IIS application           |
| stream-broker    |       `192.168.140.11` | CypherDataBus HTTP API on TCP 8808              |
| creek-gw         |       `192.168.140.20` | Linux gateway; SSH reachable through stream-web |
| creek-fs         |       `192.168.140.25` | File server; SMB/RPC connectivity observed      |
| DC-CREEK         |       `192.168.140.30` | Creek domain controller and DNS server          |
| Squid proxy      | `192.168.140.250:8080` | HTTP proxy used to reach selected lab services  |
| VPN gateway      |          `10.10.100.1` | **Out of scope — do not attack**                |

The Kali VPN interface was observed as `10.10.100.2/24`, with a route for `192.168.140.0/24` through the VPN gateway. Direct access to some lab services was filtered or unavailable; the designated proxy was therefore important for HTTP requests.

### 3.2 Tools used

| Tool                    | Purpose                                                          |
| ----------------------- | ---------------------------------------------------------------- |
| Kali Linux              | Main investigation workstation                                   |
| TryHackMe VPN           | Connectivity to the isolated challenge network                   |
| `curl`                  | HTTP requests to the broker through the proxy                    |
| `jq`                    | Structured JSON inspection                                       |
| NemesIIS challenge PoC  | Testing the intended IIS command-execution weakness              |
| PowerShell              | Remote command execution and SSH client invocation on stream-web |
| OpenSSH                 | Access from stream-web to creek-gw                               |
| `ldapsearch`            | RootDSE and domain naming-context discovery                      |
| Netcat                  | Basic TCP reachability checks                                    |
| Linux systemd utilities | Timer/service investigation                                      |
| GitHub / Markdown       | Documentation and evidence tracking                              |

---

<a id="stage-one-stream-web"></a>
## 4. Stage One — stream-web: The Stream’s Public Face

**Checkpoint:** The Stream’s Public Face (stream-web)

The first stage exposed a Windows Server 2019 Datacenter host running IIS 10 and the Cypher Creek Stream web application.

The application was reachable inside the lab at:

```text
http://192.168.140.10
```

### 4.1 Initial access and command execution

The challenge path used the NemesIIS proof-of-concept in the room workspace. The local working directory in Kali was:

```bash
cd ~/SQ10/nemesiis-CVE-2026-142748
```

A basic identity command confirmed the execution context:

```bash
python3 PoC-NemesIIS.py \
  --target http://192.168.140.10 \
  --command "cmd /c whoami" \
  --no-banner
```

The command-execution context observed during the investigation was:

```text
iis apppool\cyphercreekstream
```

This is an IIS application-pool identity, not a local administrator account. It provided an application foothold, but did not automatically grant administrative privileges.

### 4.2 Why the execution context matters

A web application running under an application-pool identity should be isolated from unrelated operating-system resources. The identity should have only the file and network permissions required by the application.

The next step was not to assume the IIS identity was privileged. Instead, I investigated the application's operational integration with the data broker and followed the intended service relationship.

### 4.3 Accepted checkpoint

```text
THM{th3_str34ms_publ1c_f4c3_7cb4a743}
```

TryHackMe displayed **Correct Answer**.

---

<a id="stage-two-stream-broker"></a>
## 5. Stage Two — stream-broker: The Midnight Sweep

**Checkpoint:** The Midnight Sweep (stream-broker)

The broker exposed a small HTTP API on port `8808`. It identified itself as CypherDataBus and exposed queue-health and message-inspection endpoints.

Direct requests were not consistently reachable from Kali, so requests were routed through the designated Squid proxy.

### 5.1 Set proxy variables

When opening a new terminal, the shell variables were empty. This caused curl to report:

```text
curl: (3) URL rejected: No host part in the URL
```

The problem was not a broker outage. The proxy and base URL simply needed to be set again:

```bash
export PROXY="http://192.168.140.250:8080"
export BASE="http://192.168.140.11:8808"
unset NO_PROXY no_proxy
```

### 5.2 Check broker health

```bash
curl -fsS --max-time 10 -x "$PROXY" "$BASE/health" | jq .
```

The broker returned a healthy response similar to:

```json
{
  "status": "ok",
  "node_id": "stream-broker",
  "time": "2026-12-25T03:25:53Z",
  "uptime_s": 82,
  "queues": {
    "web.telemetry": 2,
    "web.events": 1,
    "gw.provision": 1,
    "gw.deploy": 1,
    "gw.provision.bak": 1,
    "db.replication": 1,
    "backup.jobs": 1,
    "admin.notify": 1,
    "broker.identity": 1
  },
  "published": 0,
  "consumed": 0
}
```

The broker was healthy and contained several operational queues. Their names suggested separate web, gateway-provisioning, database-replication, backup and administrative workflows.

### 5.3 Enumerate queue names

```bash
curl -fsS --max-time 10 -x "$PROXY" "$BASE/api/queues" | jq .
```

### 5.4 Inspect messages without consuming them

The read-only peek endpoint allowed queued records to be inspected without modifying broker state:

```bash
curl -fsS --max-time 10 -x "$PROXY" \
  "$BASE/api/peek?queue=admin.notify" |
  jq '.messages[0].payload | {note, url, session_hint}'
```

The admin notification returned:

```json
{
  "note": "ops console relocated; bus notices now informational only",
  "url": "http://creek-ops.creek.cypher.local/console",
  "session_hint": "use your creek SSO; local admin tokens deprecated"
}
```

This was an important negative finding: the old local admin-token approach was deprecated. The message explicitly directed operators to use Creek SSO. The console URL was informational; it was not a shortcut around the Active Directory trust path.

Other queue payloads exposed metadata associated with gateway provisioning, deployment, database replication and backup jobs. Sensitive values — private keys, passwords, access keys and tokens — are intentionally not reproduced.

### 5.5 Operational safety

The investigation used read-only health, queue-list and peek operations. Message consumption, publishing and queue modification were not needed for this enumeration.

This distinction matters in a network assessment: inspecting a message is different from consuming it or changing broker state.

### 5.6 Accepted checkpoint

```text
THM{m1dn1ght_d4ta_bus_br0ker_e5f80679}
```

TryHackMe displayed **Correct Answer**.

---

<a id="stage-three-creek-gw"></a>
## 6. Stage Three — creek-gw: Where the Stream Leaves the Town

**Checkpoint:** Where the stream leaves the town (creek-gw)

The broker's gateway-provisioning workflow provided the intended route to the Linux gateway. SSH material was handled within the isolated lab and is not copied into this public write-up.

### 6.1 Pivot through stream-web

The stream-web host included the Windows OpenSSH client. The SSH connection to creek-gw was made from stream-web using the lab-provided provisioning identity.

The connection pattern used the key file already staged on the Windows host:

```powershell
$ssh = "$env:WINDIR\System32\OpenSSH\ssh.exe"
& $ssh -i "$env:TEMP\sq10-databus.key" `
  -o BatchMode=yes `
  -o IdentitiesOnly=yes `
  -o StrictHostKeyChecking=no `
  -o UserKnownHostsFile=NUL `
  svc-databus@192.168.140.20 "hostname; id"
```

The command was executed from the stream-web context. For reliable execution through the web command interface, the PowerShell script was encoded as UTF-16LE Base64 and passed with PowerShell's `-EncodedCommand` option. This avoided fragile nested quoting between the Linux shell, the PoC and PowerShell.

### 6.2 Gateway identity

The successful SSH session identified the host as creek-gw and the account as:

```text
uid=1001(svc-databus) gid=1001(svc-databus)
```

This was a low-privilege service account. The next investigation focused on scheduled maintenance and local privilege boundaries rather than assuming the account was already privileged.

### 6.3 Discover the scheduled maintenance task

The gateway used a systemd timer to run a maintenance script as root. The relevant script was:

```text
/opt/databus/bin/spool-maint.sh
```

The original script logic observed during the investigation was:

```bash
#!/usr/bin/env bash
set -u
SPOOL="/opt/databus/spool"
ARCH="/opt/databus/archive"
STAMP="$(date +%Y%m%d-%H%M%S)"
shopt -s nullglob
files=("$SPOOL"/*)
if [ "${#files[@]}" -gt 0 ]; then
  tar -czf "$ARCH/spool-$STAMP.tgz" -C "$SPOOL" . 2>/dev/null && rm -f "$SPOOL"/* 2>/dev/null
fi
find "$ARCH" -name 'spool-*.tgz' -mtime +7 -delete 2>/dev/null
exit 0
```

The critical permission finding was that the service account could write to this script (mode `775`), while the corresponding timer executed the maintenance service as root.

### 6.4 Privilege-escalation principle

This is a scheduled-task permission weakness:

1. A low-privilege account can modify a script.
2. A privileged timer or service executes that script.
3. The script becomes a path to privileged code execution.
4. The impact is determined by the privileges of the service, not the identity that edited the file.

The security boundary was broken by the combination of a writable script and a root execution context. A correctly configured system should ensure that scripts executed by root are owned by root and cannot be modified by an unprivileged service account.

The validation was performed only on the challenge gateway. Temporary diagnostic changes were removed, and the original maintenance script was restored after the investigation.

### 6.5 Root checkpoint

The privilege escalation exposed the root-level checkpoint file:

```text
/root/flag.txt
```

Accepted flag:

```text
THM{d4ta_bus_t1m3r_r00t_246601b9}
```

TryHackMe displayed **Correct Answer**.

### 6.6 Defensive lessons

- Do not make root-executed scripts writable by service accounts.
- Keep timer units and service definitions under administrator control.
- Audit ownership and mode bits on every script invoked by a privileged service.
- Monitor changes to scheduled-task scripts and unit files.
- Log the identity that modifies a privileged script.
- Prefer immutable deployment artefacts and tightly controlled configuration management.

---

<a id="stage-four-domain-discovery"></a>
## 7. Stage Four — Domain Discovery and Creek File Services

**Checkpoint:** The Town's Records (creek-fs)

After reaching creek-gw, I mapped the internal Creek domain and checked the file-server and domain-controller services.

### 7.1 Domain information from LDAP RootDSE

The observed AD realm was:

```text
CREEK.CYPHER.LOCAL
```

The domain naming context was:

```text
DC=creek,DC=cypher,DC=local
```

The DNS and domain-controller host was:

```text
DC-CREEK.creek.cypher.local
```

An anonymous LDAP RootDSE query returned the server identity and default naming context:

```bash
ldapsearch -x -LLL \
  -H ldap://192.168.140.30 \
  -s base -b '' \
  defaultNamingContext dnsHostName
```

RootDSE information was readable anonymously, but that did not mean the full directory was anonymously enumerable. Attempts to perform broad user, SPN and computer searches were denied because a successful bind was required.

### 7.2 File-server reachability

The creek-fs host was identified at `192.168.140.25`. Basic TCP reachability checks from creek-gw showed that SMB and RPC endpoints were reachable.

Anonymous share enumeration did not succeed. The observed responses included access denied and a disabled guest account. This is an authentication restriction, not evidence that the file server had no shares.

### 7.3 Identity and trust boundary

The environment was an Active Directory domain rather than a standalone file server. This changed the investigation from simple SMB enumeration to identity, service-account and delegation analysis.

The actual domain name matters. The observed domain was **CREEK.CYPHER.LOCAL**. Do not substitute a shortened or guessed realm such as `creek.local` when adapting commands.

### 7.4 Accepted checkpoint

```text
THM{rbcd_s4u_creek_fs_e9c100ed}
```

TryHackMe displayed **Correct Answer**.

**Methodology note:** The answer was accepted in the live TryHackMe instance. The Kerberoasting/RBCD/S4U sequence described in the external technical reference was not independently reproduced end-to-end in the saved session transcript, so it is treated as reference-derived context rather than a personally verified command transcript.

---

<a id="stage-five-dc-creek"></a>
## 8. Stage Five — DC-CREEK: The Town's Keeper

**Checkpoint:** The Town's Keeper (DC-CREEK)

DC-CREEK was the domain controller for the Creek domain. The observed services included DNS, Kerberos, LDAP, SMB and the global catalog.

The checkpoint's reported attack theme is abuse of privileged backup rights in Active Directory. Membership in Backup Operators can be highly sensitive because backup privileges may permit access to protected system-state data. If directory database material is obtained, credential material can be extracted and used to compromise the domain.

Related concepts:

- Windows backup privileges.
- Domain-controller system-state protection.
- NTDS database security.
- Directory replication permissions.
- DCSync abuse.
- Monitoring privileged group membership and directory replication rights.

### What was verified during this session

- DC-CREEK resolved to `192.168.140.30`.
- LDAP RootDSE returned the Creek naming context and DC hostname.
- Anonymous RootDSE access worked.
- Broad anonymous LDAP directory searches were denied.
- The accepted checkpoint answer was confirmed by TryHackMe.

### Accepted checkpoint

```text
THM{ch1ld_ntds_dump_cr33k_dc_6f7b43e4}
```

TryHackMe displayed **Correct Answer**.

**Methodology note:** The Backup Operators / NTDS / DCSync chain is summarised from the community technical reference. The flag was accepted by the live room, but the complete privileged AD workflow was not independently reproduced in the saved terminal transcript.

---

<a id="stage-six-dc-cypher"></a>
## 9. Stage Six — DC-CYPHER: The Town's Crown

**Checkpoint:** The Town's Crown (DC-CYPHER)

This checkpoint represented movement beyond the Creek child domain into the wider Cypher forest.

The community technical reference describes a trust-based escalation involving:

- Active Directory domain trusts.
- Cross-domain identity and privilege boundaries.
- Kerberos ticket concepts.
- Golden Ticket abuse.
- Validation of trust relationships and SID-related authorisation behaviour.

A Golden Ticket is a forged Kerberos Ticket Granting Ticket created using the domain's Kerberos ticket-signing secret. It is a severe domain compromise because it can allow an attacker to impersonate identities and request service tickets. In a forest or trust environment, trust configuration and SID filtering determine whether identities from another domain can be accepted.

### Investigation accuracy

The actual realm discovered from the gateway was `CREEK.CYPHER.LOCAL`. The external reference used shortened domain examples in places, so those examples should not be copied blindly.

The live TryHackMe answer form initially rate-limited the DC-CYPHER field after repeated submissions. The accepted answer was later confirmed on the completed room page.

### Accepted checkpoint

```text
THM{3xtras1ds_1ntr4_f0r3st_eebcfb59}
```

TryHackMe displayed **Correct Answer**.

**Methodology note:** The Golden Ticket / trust escalation is included as reference-derived technical context. The final checkpoint answer was accepted, but this session's stored command history does not contain an independently reproduced end-to-end forest-trust exploitation transcript.

---

<a id="stage-seven-summit-dc"></a>
## 10. Stage Seven — SUMMIT-DC: Andy I. Tibet's Office

**Checkpoint:** Andy I. Tibet's Office (SUMMIT-DC)

The Summit stage involved a further identity boundary and certificate-based authentication.

The community technical reference describes an Active Directory Certificate Services path involving:

- AD CS certificate templates and enrollment permissions.
- Misconfigured certificate issuance.
- PKINIT, which allows certificates to be used in Kerberos pre-authentication.
- Certificate-based identity mapping.
- Privileged directory access and replication.

AD CS is a critical identity infrastructure component. A template that allows an unprivileged principal to request a certificate capable of authenticating as a privileged identity can create a path to domain compromise. PKINIT is the Kerberos mechanism that enables public-key cryptography during initial authentication.

### Defensive review points

- Audit certificate templates and enrollment ACLs.
- Restrict subject/SAN supply and enrolment rights.
- Require appropriate manager approval and authorised signatures where needed.
- Monitor certificate issuance for privileged identities.
- Protect CA private keys and enrollment-agent permissions.
- Investigate unusual PKINIT activity and certificate-based logons.
- Review directory replication permissions after suspected identity compromise.

### Accepted checkpoint

```text
THM{adcffs_r0gue_c4_summ1t_ecfa01a7}
```

TryHackMe displayed **Correct Answer**.

**Methodology note:** The AD CS / PKINIT chain is summarised from the community technical reference. The flag was accepted in the live room, but no claim is made that the full certificate abuse sequence was independently reproduced in the saved session.

---

<a id="stage-eight-summit-wallet"></a>
## 11. Stage Eight — Summit Wallet: The Vault Door

**Checkpoint:** The Vault Door (summit-wallet)

The final objective was the Creek Wallet vault.

The room narrative describes a five-member trustee arrangement and a secret split into multiple shares. The external technical reference identifies the cryptographic concept as Shamir Secret Sharing over the finite field GF(256), with three shares required for reconstruction.

### Cryptographic concept

Shamir Secret Sharing divides a secret into multiple shares so that only a chosen threshold number of shares can reconstruct the original secret.

For a threshold of three:

- Any valid set of three shares is sufficient.
- One or two shares alone should reveal no useful information about the secret.
- Reconstruction uses arithmetic in a finite field.
- The field arithmetic must match the scheme used to generate the shares.

GF(256) is a finite field containing 256 elements. It is commonly used in byte-oriented cryptographic and error-correction operations. Its arithmetic is not ordinary integer arithmetic modulo 256; it is performed according to the field's polynomial representation.

### Accepted final checkpoint

```text
THM{the_summit_is_yours_3c78b591}
```

TryHackMe displayed **Correct Answer** for the vault checkpoint and then showed the room as completed at 100%.

**Methodology note:** The Shamir/GF(256) reconstruction details are summarised from the external technical reference. The final wallet flag was confirmed as accepted by TryHackMe. The actual trustee shares and wallet key material are intentionally excluded from this public write-up.

---

<a id="all-accepted-checkpoints"></a>
## 12. All accepted checkpoint answers

The following eight values were displayed as **Correct Answer** on the completed TryHackMe room page.

|  # | Task field                                  | Accepted flag                            | Status     |
| -: | ------------------------------------------- | ---------------------------------------- | ---------- |
|  1 | The Stream's Public Face (stream-web)       | `THM{th3_str34ms_publ1c_f4c3_7cb4a743}`  | ✅ Accepted |
|  2 | The Midnight Sweep (stream-broker)          | `THM{m1dn1ght_d4ta_bus_br0ker_e5f80679}` | ✅ Accepted |
|  3 | Where the stream leaves the town (creek-gw) | `THM{d4ta_bus_t1m3r_r00t_246601b9}`      | ✅ Accepted |
|  4 | The Town's Records (creek-fs)               | `THM{rbcd_s4u_creek_fs_e9c100ed}`        | ✅ Accepted |
|  5 | The Town's Keeper (DC-CREEK)                | `THM{ch1ld_ntds_dump_cr33k_dc_6f7b43e4}` | ✅ Accepted |
|  6 | The Town's Crown (DC-CYPHER)                | `THM{3xtras1ds_1ntr4_f0r3st_eebcfb59}`   | ✅ Accepted |
|  7 | Andy I. Tibet's Office (SUMMIT-DC)          | `THM{adcffs_r0gue_c4_summ1t_ecfa01a7}`   | ✅ Accepted |
|  8 | The Vault Door (summit-wallet)              | `THM{the_summit_is_yours_3c78b591}`      | ✅ Accepted |

**Final result: 8/8 visible checkpoint fields accepted · 100% room completion · 120 points.**

---

## 13. Troubleshooting notes and negative findings

### 13.1 curl reported “No host part”

**Symptom**

```text
curl: (3) URL rejected: No host part in the URL
```

**Cause:** A new terminal had been opened, so the `PROXY` and `BASE` shell variables were empty.

**Fix:** Export both variables again before making broker requests.

### 13.2 Broker health was successful

The health endpoint returned status OK and listed the expected queues. This established that the broker was running; the original curl error was local shell configuration, not a broker failure.

### 13.3 admin.notify was not an admin-token shortcut

The queue message explicitly said that the operations console had moved and local admin tokens were deprecated. It directed the operator to Creek SSO. The correct direction was therefore the directory identity path, not repeated attempts to reuse an obsolete local token.

### 13.4 Anonymous LDAP access was limited

The RootDSE query succeeded, but broad anonymous searches for users, SPNs and computer objects were denied. RootDSE visibility should not be confused with anonymous directory read access.

### 13.5 SMB guest access was denied

Anonymous share listing returned access-denied or disabled-guest responses. This showed that guest enumeration was restricted; it did not prove that the file server contained no shares.

### 13.6 Gateway machine-account authentication diagnostics

The gateway contained a Kerberos keytab with a machine principal for CREEK-GW. SSSD logs showed machine-account pre-authentication failures and `adcli testjoin` also reported pre-authentication failure. A later direct `kinit` test was malformed by shell expansion of the dollar sign in the machine-account principal, so that test was inconclusive.

The gateway and DC clocks differed by approximately 0.96 seconds in the observed time check. Large clock skew was therefore not supported as the cause of the authentication issue.

These diagnostics were not required to validate the accepted gateway checkpoint. Temporary test changes were removed and the maintenance script was restored.

---

## 14. Defensive and SOC Analyst lessons

SQ10 ties together application security, message-broker exposure, Linux privilege management, Active Directory, certificate services and cryptographic secret sharing. The defensive lessons are broader than any single exploit.

### Web application and broker security

- Patch and harden IIS applications.
- Run application pools with least privilege.
- Restrict outbound connections from web-facing services.
- Avoid exposing operational queue payloads through unauthenticated APIs.
- Protect queue messages containing provisioning material and credentials.
- Separate queue inspection from queue consumption and publishing.
- Rotate exposed credentials and private keys.
- Monitor unusual access to provisioning and administrative queues.

### Linux and scheduled-task security

- Ensure root-executed scripts are not writable by service accounts.
- Audit systemd timer units, service definitions and executable paths.
- Monitor modifications to privileged scripts.
- Separate spool directories from executable code.
- Use restrictive ownership and mode bits.
- Record scheduled-service execution and unexpected child processes.

### Active Directory security

- Audit service principal names and service-account privileges.
- Restrict delegation and review RBCD configuration.
- Monitor privileged group membership, especially Backup Operators.
- Protect the NTDS database and domain-controller backups.
- Review domain and forest trust relationships.
- Restrict and monitor directory replication permissions.
- Detect abnormal Kerberos ticket use and cross-domain authentication.

### AD CS and certificate security

- Review certificate templates and enrollment permissions.
- Protect CA private keys.
- Audit certificate issuance for privileged identities.
- Monitor certificate-based Kerberos authentication.
- Disable unnecessary enrollment-agent capabilities.
- Investigate unexpected certificate requests and account mappings.

### Cryptographic key management

- Keep wallet shares and private key material out of logs and public repositories.
- Validate threshold and share metadata before reconstruction.
- Protect each trustee share independently.
- Apply access controls and audit every share retrieval.
- Keep cryptographic implementation details and secret material separate.

### SOC detection opportunities

| Activity                        | Potential telemetry                                               |
| ------------------------------- | ----------------------------------------------------------------- |
| Unexpected IIS child process    | Windows process creation telemetry, IIS logs, EDR                 |
| Broker queue inspection         | Reverse-proxy logs, API access logs, application logs             |
| Provisioning secret access      | Broker audit logs, file access auditing                           |
| SSH pivot from web server       | Windows OpenSSH logs, process creation, network connections       |
| Modification of root-run script | Linux auditd, file-integrity monitoring, EDR                      |
| Unexpected timer execution      | systemd journal, process accounting, audit logs                   |
| Kerberoasting behaviour         | Domain-controller Kerberos service-ticket events                  |
| RBCD changes                    | Directory object change auditing                                  |
| DCSync-like replication         | Directory replication events and privileged account activity      |
| Golden Ticket use               | Kerberos anomalies, unusual ticket lifetimes and account activity |
| AD CS abuse                     | CA issuance logs, certificate-template changes, PKINIT telemetry  |
| Unusual wallet-share access     | Application audit trails and access-control logs                  |

---

## 15. Skills and technologies practised

| Domain             | Skills and concepts                                                                 |
| ------------------ | ----------------------------------------------------------------------------------- |
| Web Security       | IIS investigation, application-pool context, remote command execution               |
| Network Security   | Segmented network mapping, proxy-aware access, service reachability                 |
| Message Brokers    | Queue enumeration, health checks, read-only message inspection                      |
| Windows Security   | Windows service identities, PowerShell, OpenSSH                                     |
| Linux Security     | SSH access, systemd timers, writable root-run script privilege escalation           |
| Directory Services | LDAP RootDSE, naming contexts, domain-controller discovery                          |
| Active Directory   | Kerberoasting, RBCD, S4U, Backup Operators, DCSync, domain trusts                   |
| Kerberos           | Service tickets, Golden Ticket concepts, PKINIT                                     |
| AD CS              | Certificate templates, enrollment permissions and certificate-based authentication  |
| Cryptography       | Shamir Secret Sharing, threshold reconstruction, GF(256)                            |
| SOC Operations     | Evidence collection, negative findings, attack-chain analysis and defensive mapping |
| Documentation      | Validated checkpoints, technical caveats, Markdown and GitHub                       |

---

## 16. Evidence and screenshots

The TryHackMe completion page captured on 25 December 2026 showed:

- “Room completed: 100%”.
- 120 points earned.
- One Advent of Cyber raffle ticket.
- All eight visible answer fields marked Correct Answer.
- The Ruby League profile position and streak at the time of completion.

Suggested repository evidence layout:

```text
side-quests/
└── sq10-the-scaling-of-mt-ransummit/
    ├── index.md
    └── screenshots/
        ├── room-completed.png
        ├── accepted-checkpoints.png
        ├── broker-health.png
        ├── creek-gw-root-proof.png
        └── domain-discovery.png
```

Only add screenshots captured from the actual lab. Redact credentials, session cookies, private keys, wallet shares, tokens and unrelated personal information before publishing.

---

## 17. References

- [TryHackMe — SQ10: The Scaling of Mt. Ransummit](https://tryhackme.com/room/sq10-the-scaling-of-mt-ransummit-3d4r)
- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [MITRE ATT&CK — Kerberoasting (T1558.003)](https://attack.mitre.org/techniques/T1558/003/)
- [MITRE ATT&CK — DCSync (T1003.006)](https://attack.mitre.org/techniques/T1003/006/)
- [Microsoft — Active Directory Certificate Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/active-directory-certificate-services-overview)
- [OWASP](https://owasp.org/)

**Source transparency:** The live TryHackMe completion page is the evidence for the eight accepted answers and 100% completion. The first three checkpoints and creek-gw timer finding are based on commands and observations recorded during the hands-on session. The creek-fs, DC-CREEK, DC-CYPHER, SUMMIT-DC and wallet attack-path descriptions are labelled as community-reference context where the full exploit sequence was not independently reproduced in the saved session transcript.

---

## Disclaimer

This write-up documents an authorised TryHackMe cybersecurity training environment. The techniques are described for educational purposes, defensive understanding and authorised security testing only.

Do not apply these techniques to systems, identities, networks or infrastructure without explicit written permission. The VPN gateway was out of scope for this room and must not be attacked or used as a pivot.

<p align="center">   <b>🏔️ SQ10 — THE SCALING OF MT. RANSUMMIT: COMPLETED!</b>   <br />   8/8 visible checkpoint fields accepted · 100% room completion · 120 points   <br /><br />   Follow the evidence. Respect the scope. Secure every trust boundary. 🔐 </p>

<p align="center">
&#x20; #TryHackMe #AdventOfCyber2026 #SQ10 #ActiveDirectory #Kerberos #ADCS #LinuxPrivilegeEscalation #NetworkSecurity #SOCAnalyst #BlueTeam
</p>

---

## Related write-ups

[Cypher Creek SideQuest index](../../index.md) · [Previous SideQuest: SQ9](../sq9-dashing-through-the-canmas/index.md) · [Day 24 final showdown](../../day-24/index.md)
