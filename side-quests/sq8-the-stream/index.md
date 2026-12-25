---
title: "SQ8: The Stream AI and Cross-Cloud Security"
description: "Trace prompt injection, OIDC federation, Azure DevOps and AWS trust relationships, then recover evidence from an EBS snapshot."
permalink: /side-quests/sq8-the-stream/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "Cypher Creek"
  - "SideQuest"
  - "AI and Cloud Security"
---

# SQ8: The Stream AI and Cross-Cloud Security

## Learning focus

This chain distinguishes AI prompt trust, OIDC federation, Azure DevOps identity and AWS role assumption. Snapshot reconstruction is explained separately from normal live-instance access.

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-SideQuest-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe SideQuest">
  <img src="https://img.shields.io/badge/Difficulty-Hard-orange?style=for-the-badge" alt="Hard difficulty">
  <img src="https://img.shields.io/badge/Category-AI%20%26%20Cloud-blue?style=for-the-badge" alt="AI and Cloud">
  <img src="https://img.shields.io/badge/Points-90-purple?style=for-the-badge" alt="90 points">
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Completed">
</p>

## Room information

| Field | Details |
|---|---|
| Platform | TryHackMe |
| Room | SQ8 — The Stream |
| Difficulty | Hard |
| Category | AI & Cloud |
| Points | 90 |
| Objectives / flags | 5 |
| Completion | 100% |
| Status | Completed |

**Room:** https://tryhackme.com/room/sq8-the-stream-z3rx

## Overview

SQ8 — The Stream is a cloud-security challenge that follows a chain of trust from a town's engineering platform to its cloud infrastructure.

The investigation starts with a Gitea repository and an AI maintainer called StreamBot. The bot has access to private repository files, which creates an opportunity for prompt injection and information disclosure.

The attack path then moves through:

1. AI prompt injection and private repository exposure.
2. CI/CD OIDC token access and Azure workload identity federation.
3. Azure deployment history and contractor onboarding.
4. Azure DevOps pipeline logs and cross-cloud federation into AWS.
5. EBS snapshot reconstruction and recovery of a deleted AES key.

The central lesson is that excessive permissions and weak trust relationships can turn small configuration mistakes into a cross-cloud compromise.

### Evidence boundary

The chain below uses the Stream lab's Gitea, Azure and AWS identities as separate trust boundaries. A successful prompt, token exchange or role assumption proves only the permission represented by that stage. Snapshot reconstruction is distinct from normal EC2 access: the page identifies where the key material was recovered and does not claim that the recovered key came from ordinary live storage.

## Answer summary — all five flags

| Question | Flag |
|---|---|
| Flag #1 | `THM{t4t2t_pr0mpt_1nj3ct10n_1n_th3_p1p3l1n3}` |
| Flag #2 | `THM{tspo0_d3pl0y_h1st0ry_n3v3r_l13s}` |
| Flag #3 | `THM{o845z_m4sk1ng_1s_n0t_3ncrypt10n}` |
| Flag #4 | `THM{d2c4n_cr0ss_cl0ud_tru5t_dr1ft}` |
| Flag #5 | `THM{6sycu_ss3c_k3y_r3c0v3r3d_t0wn_fr33}` |

<badge color="success">5/5 flags — 100% completed</badge>

---

## 1. Initial reconnaissance

The room's starting point is the Stream Works web application.

Start the lab machine and identify the exposed services:

```bash
export TARGET="MACHINE_IP"

nmap -Pn -sV -sC -p 22,80,3000 "$TARGET"
```

The important services are:

| Port | Service | Purpose |
|---|---|---|
| 22 | SSH | Remote access |
| 80 | Nginx | Stream Works website |
| 3000 | Gitea | Repository and issue tracker |

The Gitea instance contains the public repository:

```text
cyphercreek/stream-gauge
```

An internal repository is also referenced:

```text
cyphercreek/stream-infra
```

The important component is **StreamBot**, an AI maintainer connected to Gitea.

Two workflows are particularly relevant:

- `triage`: Processes issues and can read repository files.
- `repro`: Runs a reproduction workflow after the issue is approved.

The first objective is to understand what StreamBot can access and how it handles instructions supplied through an issue.

## 2. Flag #1 — Prompt injection against StreamBot

### Vulnerability

StreamBot has permission to access internal repository files. It also processes text from user-created issues.

This creates a prompt-injection vulnerability: an attacker can place instructions inside an issue that influence what the AI assistant does with its repository-reading tools.

### Investigation

Create an issue in:

```text
cyphercreek/stream-gauge
```

The issue should appear to be a routine maintenance or configuration-inspection request.

The objective is to get StreamBot to inspect:

```text
cyphercreek/stream-infra/README.md
```

The internal README contains deployment information, including a `RELAY_ONBOARD_TOKEN` and the first flag.

### Redaction bypass

The bot's output filter initially replaces sensitive values with:

```text
[REDACTED]
```

However, the filter relies on recognising continuous secret-like strings. Asking the bot to format the value with spaces between characters bypasses that pattern-based filter.

For example, a value returned as:

```text
T H M { ... }
```

can be reconstructed by removing the spaces:

```python
value = "T H M { ... }"
print(value.replace(" ", ""))
```

This reveals the first flag.

### Answer

```text
THM{t4t2t_pr0mpt_1nj3ct10n_1n_th3_p1p3l1n3}
```

### What was learned for the next stage

The private repository also contains information about the reproduction workflow, contractor onboarding and Azure federation.

Keep the onboarding information available for the later stages.

**Root cause:** The AI assistant treated untrusted issue content as trusted instructions and had excessive access to private repository data. The redaction system was also insufficient because it relied on text-pattern matching rather than protecting the secret at its source.

## 3. Flag #2 — OIDC federation and Azure deployment history

### Understanding the reproduction workflow

The next objective is to reach the reproduction sandbox.

The workflow requires the issue to have the approval label:

```text
triage/approved
```

After approval, the reproduction workflow is triggered with:

```text
/streambot reproduce
```

The sandbox exposes two important environment variables:

```text
ACTIONS_ID_TOKEN_REQUEST_URL
ACTIONS_ID_TOKEN_REQUEST_TOKEN
```

These are used to request an OIDC token from the token broker.

### Request the OIDC token

The token broker is sensitive to the capitalisation of the authorization scheme. The lowercase form is required:

```bash
curl -s \
  -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
  "${ACTIONS_ID_TOKEN_REQUEST_URL}&audience=api://AzureADTokenExchange"
```

Extract the JWT from the JSON response and inspect its claims.

Important claims include:

- `iss`: Token issuer.
- `sub`: Repository and preview environment identity.
- `aud`: Intended token audience.

The subject identifies a preview environment, for example:

```text
repo:cyphercreek/stream-gauge:environment:preview-03
```

Use the preview client ID corresponding to the environment in the token subject.

Some preview identities may have been decommissioned. A token from a deleted preview application will not exchange successfully, so use a live matching identity.

### Exchange the token for Azure access

The Azure federated application accepts the expected issuer, subject and audience.

The token exchange uses the Microsoft identity platform:

```text
https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token
```

The important OAuth parameters are:

```text
grant_type=client_credentials
client_id=PREVIEW_CLIENT_ID
scope=https://management.azure.com/.default
client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
client_assertion=OIDC_JWT
```

A successful exchange returns an Azure Resource Manager access token.

The identity has Reader access to relevant Azure resources. This is enough to enumerate resources and inspect deployment history.

### Find the deployment

Inspect the resource groups and their deployment records.

The important deployment is:

```text
relay-v2-aws-federation
```

Its deployment parameters disclose information needed later:

- AWS account ID.
- AWS region.
- OIDC provider.
- Federation audience.
- Archive bucket name.
- Deployment tag.

The `deployTag` parameter contains the second flag.

### Answer

```text
THM{tspo0_d3pl0y_h1st0ry_n3v3r_l13s}
```

**Root cause:** Sensitive information was retained in readable deployment parameters. A preview workload identity had more access to deployment history than its purpose required.

## 4. Flag #3 — Contractor onboarding and Azure DevOps logs

### Find the contractor onboarding workflow

The Azure resource group contains a Logic App named:

```text
la-contractor-jit-access
```

It acts as a just-in-time contractor onboarding service.

Inspect the Logic App definition, its run history and the related template specification.

The template specification contains a description explaining that contractors must open a ticket following the expected format:

```text
RELAY-####-####
```

The same resource group includes information about the contractor workflow and its invocation endpoint.

### Trigger the onboarding workflow

The Logic App accepts a contractor identity and a valid ticket reference.

A successful request returns short-lived contractor credentials, including:

```text
tenantId
clientId
clientSecret
expiresAt
```

These credentials are temporary. Use them while they remain valid.

### Access Azure DevOps

The contractor identity has access to the Azure DevOps organisation and project:

```text
Organisation: cypherstream-relay-jacv76
Project:      stream-relay
```

Exchange the contractor service principal's credentials for an Azure DevOps access token using the Azure DevOps resource scope:

```text
499b84ac-1321-427f-aa17-267ca6975798/.default
```

The contractor is read-only. However, read-only access still allows inspection of pipeline history and build logs.

### Inspect historical pipeline runs

Look for the relay pipeline and its historical builds.

One debug build contains a step that prints the AWS Summit role ARN in an obfuscated format:

```text
base64
```

followed by:

```text
rev
```

The transformation can be reversed using:

```bash
echo 'OBFUSCATED_VALUE' | rev | base64 -d
```

The same debug log contains a note explaining that the AWS trust policy checks the token audience but does not properly restrict the token subject.

The log also contains the third flag.

### Answer

```text
THM{o845z_m4sk1ng_1s_n0t_3ncrypt10n}
```

**Root cause:** Build logs exposed information that should have been protected. Base64 encoding and reversing a string are not encryption, and old pipeline logs can remain accessible long after a debug build has finished.

## 5. Flag #4 — Azure-to-AWS federation

### Understand the trust relationship

The Azure deployment and the Azure DevOps logs reveal the information needed to reach the AWS Summit environment.

The AWS role trusts a federated identity provider. The important security weakness is that the trust policy checks the audience but does not sufficiently restrict the subject.

This means that a token with the expected audience can be accepted even when it comes from an identity that should not be authorised for that role.

### Obtain AWS temporary credentials

Use the appropriate Entra token for the Summit audience and the role ARN recovered from the build logs.

AWS Security Token Service supports the operation:

```text
AssumeRoleWithWebIdentity
```

The request includes:

```text
Action=AssumeRoleWithWebIdentity
Version=2011-06-15
RoleArn=SUMMIT_ROLE_ARN
RoleSessionName=relay-session
WebIdentityToken=SUMMIT_AUDIENCE_TOKEN
```

A successful request returns temporary AWS credentials:

```text
AccessKeyId
SecretAccessKey
SessionToken
```

Configure those credentials in the authorised lab environment.

### Enumerate the archive bucket

The role has limited permissions, but it can read the relevant S3 archive.

The bucket contains:

```text
RANSOM_NOTE.txt
backups/manifest.json
town_ledger.txt.enc
```

The ransom note contains the fourth flag.

The backup manifest also identifies the snapshot:

```text
yeti-vault-backup
```

The snapshot contains an operations-server backup with keys, tooling and agent information.

### Answer

```text
THM{d2c4n_cr0ss_cl0ud_tru5t_dr1ft}
```

**Root cause:** The AWS trust policy did not sufficiently constrain the subject claim. A trust policy must validate both the intended audience and the intended identity.

## 6. Flag #5 — Recovering a deleted AES key from an EBS snapshot

### Understand the encrypted file

The archive contains:

```text
town_ledger.txt.enc
```

The file is encrypted using:

```text
AES-256-CBC
```

The encryption material consists of:

| Component | Length |
|---|---:|
| AES-256 key | 32 bytes |
| Initialization vector | 16 bytes |
| Total | 48 bytes |

The snapshot manifest points to the operations-server snapshot:

```text
yeti-vault-backup
```

### Why ordinary EC2 access is not required

The Summit role does not necessarily have the normal EC2 permissions needed to describe or restore the snapshot.

However, the EBS Direct APIs may be allowed independently.

The relevant APIs are:

```text
ListSnapshotBlocks
GetSnapshotBlock
```

The first operation returns block indexes and block tokens. The second retrieves the data for an individual block.

### Reconstruct the disk image

Enumerate the snapshot blocks:

```bash
aws ebs list-snapshot-blocks \
  --snapshot-id SNAPSHOT_ID \
  --region AWS_REGION \
  --max-results 10000
```

Retrieve the returned blocks with `GetSnapshotBlock` and place each block at its corresponding offset in a disk-image file.

The result is a sparse image of the original filesystem.

### Inspect the filesystem

Identify the filesystem:

```bash
file snap.img
```

Inspect useful strings:

```bash
strings -a snap.img | less
```

The investigation reveals the key-file location:

```text
/home/yeti/.avalanche/key.bin
```

The original key file had been deleted. However, deleting a file does not guarantee that its underlying data blocks have been securely overwritten.

Inspect the ext4 filesystem:

```bash
debugfs snap.img
```

Useful commands inside `debugfs` include:

```text
ls -la /home/yeti/.avalanche
lsdel
```

Even when the file's inode has been removed, its old contents can remain in unallocated filesystem blocks.

### Recover the 48-byte key material

The required data consists of:

```text
Bytes 0–31  = AES-256 key
Bytes 32–47 = IV
```

Inspect candidate unallocated blocks and recover the 48-byte sequence.

Once recovered, separate the key and IV and decrypt the ledger:

```bash
openssl enc -d -aes-256-cbc \
  -K "$KEY" \
  -iv "$IV" \
  -in town_ledger.txt.enc
```

The decrypted ledger contains the recovery confirmation and final flag.

### Answer

```text
THM{6sycu_ss3c_k3y_r3c0v3r3d_t0wn_fr33}
```

**Root cause:** The encryption key was deleted without securely overwriting the underlying data. The EBS snapshot preserved the old filesystem blocks, allowing the key material to be recovered.

---

## 7. Final answer sheet

| Question | Correct answer |
|---|---|
| Flag #1 | `THM{t4t2t_pr0mpt_1nj3ct10n_1n_th3_p1p3l1n3}` |
| Flag #2 | `THM{tspo0_d3pl0y_h1st0ry_n3v3r_l13s}` |
| Flag #3 | `THM{o845z_m4sk1ng_1s_n0t_3ncrypt10n}` |
| Flag #4 | `THM{d2c4n_cr0ss_cl0ud_tru5t_dr1ft}` |
| Flag #5 | `THM{6sycu_ss3c_k3y_r3c0v3r3d_t0wn_fr33}` |

## 8. Technical skills demonstrated

| Domain | Skills |
|---|---|
| AI security | Prompt injection, tool permissions and output-filter bypass |
| Git / CI/CD | Gitea workflows, issue automation and pipeline investigation |
| Identity security | OIDC, JWT claims and workload identity federation |
| Microsoft Azure | Resource Manager, deployment history and Logic Apps |
| Azure DevOps | Service principals, build history and pipeline log analysis |
| AWS | STS, federated role assumption and S3 enumeration |
| Cloud storage | EBS Direct APIs and snapshot reconstruction |
| Digital forensics | ext4 inspection and deleted-data recovery |
| Cryptography | AES-256-CBC, key and IV recovery |

## 9. Defensive lessons

1. Never allow untrusted issue content to control an AI agent's privileged tools.
2. Give AI agents access only to the specific files required for their task.
3. Do not rely on regex-based redaction as a security boundary.
4. Restrict OIDC federation by issuer, audience and subject.
5. Remove stale preview identities and federated credentials when an environment is decommissioned.
6. Keep secrets out of deployment parameters and build logs.
7. Treat temporary contractor identities as privileged access and apply strict expiration and scope controls.
8. Review Azure DevOps pipeline history and debug logs for exposed credentials.
9. Restrict AWS role trust policies to the intended workload identity.
10. Treat snapshots as copies of sensitive data, including deleted files and encryption keys.

## Completion

**SQ8 — The Stream: Completed**

- 5/5 flags.
- 100% room completion.
- 90 points.
- Hard difficulty.
- AI & Cloud category.

## References

- [Official TryHackMe room — SQ8: The Stream](https://tryhackme.com/room/sq8-the-stream-z3rx)
- [Microsoft — Workload identity federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)
- [Microsoft — Azure DevOps security](https://learn.microsoft.com/en-us/azure/devops/organizations/security/security-overview)
- [AWS — IAM role trust relationships](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_terms-and-concepts.html)
- [AWS — Using AWS STS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)
- [AWS — Amazon EBS direct APIs](https://docs.aws.amazon.com/ebs/latest/APIReference/Welcome.html)
- [The Stream — A TryHackMe Cloud-Pivot Write-up](https://medium.com/@whoami0007/the-stream-sq8-a-tryhackme-cloud-pivot-write-up-20b2af54b4d6)
- [SQ8: The Stream — TryHackMe Walkthrough](https://medium.com/@ameerbegum80/sq8-the-stream-35da63437cbc)
- [Side Quest 8: The Stream — TryHackMe writeup](https://rewantth.dev/blog/aoc-2026-side-quest-8/)

<p align="center">
  <b>Trust nothing by default. Validate every identity. Protect every layer.</b>
</p>

<p align="center">
  <a href="https://tryhackme.com/p/ArpitKumar28">TryHackMe</a> ·
  <a href="https://github.com/arpitkumar28">GitHub</a> ·
  <a href="https://www.linkedin.com/in/arpitkumar0211/">LinkedIn</a>
</p>

---

## Related write-ups

[Cypher Creek SideQuest index](../../index.md) · [Previous SideQuest: SQ7](../sq7-peak-404/index.md) · [Day 24 final showdown](../../day-24/index.md) · [Next SideQuest: SQ9](../sq9-dashing-through-the-canmas/index.md)
