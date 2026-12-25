---
title: "Day 23: AWS IAM Role Escalation and Cloud Security"
description: "Enumerate AWS IAM users and policies, assume roles, inspect S3 objects and trace Lambda permissions in a cloud privilege-escalation lab."
permalink: /day-23/
tags:
  - TryHackMe
  - Advent of Cyber 2026
  - IAM Home Alone
  - AWS
  - Cloud Security
  - AWS IAM
  - IAM Enumeration
  - STS
  - AssumeRole
  - S3
  - AWS Lambda
  - Privilege Escalation
  - Least Privilege
  - SOC
  - Blue Team
---

# Day 23: AWS IAM Role Escalation and Cloud Security

## Learning focus

This walkthrough separates identity, trust and application authorization. It explains which IAM permissions allowed role assumption, how S3 supplied the next evidence and why Lambda then enforced a separate access-code check.

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe Advent of Cyber 2026" />
  <img src="https://img.shields.io/badge/Day-23-blue?style=for-the-badge" alt="Day 23" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Completed" />
</p>


**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 23 — December 23, 2026  
**Room:** IAM Home Alone  
**Category:** Cloud Security · AWS IAM · Role Assumption · S3 · Lambda  
**Environment:** AWS Console — US East (N. Virginia), `us-east-1`  
**Primary Focus:** AWS IAM enumeration, role assumption, S3 object discovery, and Lambda-based Power Plant unlock.  
**Room Status:** ✅ Completed — 100%

<p align="center">
  <a href="https://tryhackme.com/room/iamhomealone">Open TryHackMe Room</a>
  ·
  <a href="https://youtu.be/vOn7yOr_7hQ">Watch My YouTube Walkthrough</a>
</p>

---

## 📌 1. Introduction

Day 23, **IAM Home Alone**, takes the Advent of Cyber investigation into Amazon Web Services (AWS).

McSkidy and Echo discover that Techo has taken control of the Power Plant. The plant's controls are hosted in a cloud account, and the normal user accounts have been locked out.

However, an overlooked temporary IAM account provides a possible way forward.

The objective is to investigate the available AWS permissions, identify an authorised IAM role, access an S3 vault, discover another role, and finally execute a Lambda function to unlock the Power Plant.

This challenge focuses on how AWS identities, policies, roles, trust relationships, and permission boundaries work together.

**Core lesson:** Cloud access is not determined only by an IAM user's permissions. Role trust relationships and permission boundaries also determine what an identity can do.

## 🎯 2. Learning Objectives

By completing this room, I practised how to:

- Enumerate IAM users in an AWS account.
- Inspect attached IAM policies.
- Identify `sts:AssumeRole` permissions.
- Understand the difference between IAM users and IAM roles.
- Investigate IAM role permissions and trust relationships.
- Use AWS Console Switch Role functionality.
- Access S3 buckets and retrieve objects.
- Discover additional roles through cloud resource enumeration.
- Use AWS Lambda's Test feature to execute a function.
- Understand the importance of least privilege in cloud environments.

---

## ☁️ 3. Task 1 — Introduction and Environment Setup

### 3.1 Generate the AWS Environment

The room provides an AWS cloud environment through TryHackMe.

Steps:

1. Open the **IAM Home Alone** room.
2. Click **Cloud Details**.
3. Select **Generate Environment**.
4. Wait until the environment state becomes `Ready`.
5. Open the **Credentials** tab.
6. Retrieve the AWS Console login URL and provided credentials.

### 3.2 Login to AWS Console

1. Open the AWS Console login URL.
2. Enter the provided username and password.
3. Sign in to the AWS Management Console.
4. Select the correct AWS region.

<badge>Required region</badge>

```text
US East (N. Virginia)
us-east-1
```

The room requires this region because its resources are deployed there.

**Task 1:** ✅ Environment successfully generated and AWS Console accessed.

---

## 🔎 4. Task 2 — Enumeration

The first objective is to investigate the AWS account and understand which identities and permissions are available.

### 4.1 Open IAM

1. Search for `IAM` in the AWS Console search bar.
2. Open **Identity and Access Management (IAM)**.
3. Select **IAM users** from the left sidebar.

The IAM Users page displays the identities available in the account.

### 4.2 Enumerate IAM Users

The AWS Console showed a total of **6 IAM users**.

The observed users were:

| Username | Description |
|---|---|
| `000000000000` | Additional lab identity |
| `111111111111` | Additional lab identity |
| Temporary account user | Starting identity |
| `echo` | Echo |
| `mcskidy` | McSkidy |
| `techo` | Techo |

The starting IAM user had a directly attached customer-managed policy.

### 4.3 Task 2 Answer

**Question:** How many IAM users are there in total in this account?

```text
6
```

### 4.4 Inspect the Temporary User

1. Click the temporary IAM user.
2. Open the **Permissions** tab.
3. Locate the attached customer-managed policy.
4. Open the policy named:

```text
TempUserPolicy
```

The user also had a permissions boundary:

```text
Room9923-LearnerBoundary
```

A permissions boundary defines the maximum permissions an identity can receive.

### 4.5 Inspect TempUserPolicy

Open:

```text
IAM → Policies → TempUserPolicy → JSON
```

The policy contained several important permissions.

| Permission category | Actions |
|---|---|
| IAM enumeration | `iam:ListUsers`, `iam:GetUser` |
| User information | `iam:ListGroupsForUser`, `iam:ListMFADevices`, `iam:GetLoginProfile` |
| Access key inspection | `iam:ListAccessKeys`, `iam:GetAccessKeyLastUsed` |
| Policy inspection | `iam:GetPolicy`, `iam:GetPolicyVersion`, `iam:ListPolicies` |
| Role enumeration | `iam:ListRoles` |
| Role inspection | `iam:GetRole`, `iam:ListRolePolicies`, `iam:GetRolePolicy` |
| Role assumption | `sts:AssumeRole` |
| Caller identity | `sts:GetCallerIdentity` |
| CloudShell | `cloudshell:*` |

The most important permission was:

```json
{
  "Action": "sts:AssumeRole",
  "Effect": "Allow",
  "Resource": "arn:aws:iam::<ACCOUNT_ID>:role/PowerPlantAuditRole"
}
```

The policy also contained a second role-assumption permission for `PowerPlantOpsRole`.

This revealed that the temporary identity could move into specific authorised roles.

### 4.6 Optional AWS CloudShell Enumeration

The following AWS CLI command can enumerate IAM users:

```bash
aws iam list-users \
  --query "length(Users)" \
  --output text
```

To inspect attached policies:

```bash
aws iam list-attached-user-policies \
  --user-name <TEMP_USER>
```

To check the current identity:

```bash
aws sts get-caller-identity
```

These commands require the corresponding permissions and must be run using the appropriate lab identity.

**Task 2:** ✅ Completed.

---

## 🧩 5. Task 3 — Finding A Way

The next objective is to understand IAM roles and discover the first role that the temporary user can assume.

### 5.1 What Is an IAM Role?

An IAM role is an AWS identity that has a set of permissions but does not have its own long-term password or access keys in the same way as a normal IAM user.

A trusted identity can assume the role and receive temporary credentials.

The role's permissions then determine what actions the new session can perform.

### 5.2 Identify the First Role

From `TempUserPolicy`, inspect the first statement containing:

```json
"Action": "sts:AssumeRole"
```

The Resource ARN was:

```text
arn:aws:iam::<ACCOUNT_ID>:role/PowerPlantAuditRole
```

The first role name was:

```text
PowerPlantAuditRole
```

### 5.3 Inspect the Role

Navigate to:

```text
IAM → Roles
```

Search for:

```text
PowerPlantAuditRole
```

Open the role and review:

**Permissions tab**

Inspect the policies attached to the role to understand what resources and services it can access.

**Trust relationships tab**

Inspect the trusted entities.

A role's trust policy determines which users, roles, or AWS services are allowed to assume it.

Two important checks must succeed:

1. The caller must have permission to perform `sts:AssumeRole` on the target role.
2. The target role's trust relationship must permit the caller.

The role transition is not authorised simply because the caller has an AssumeRole statement.

### 5.4 Task 3 Answer

**Question:** What is the name of the first role you found?

```text
PowerPlantAuditRole
```

**Task 3:** ✅ Completed.

---

## 🔐 6. Task 4 — Escalation

Now that the first role has been identified, the next step is to assume it and investigate the available S3 resources.

### 6.1 Switch Role in AWS Console

The AWS Console provides a feature called **Switch Role**.

It performs the console equivalent of the STS `AssumeRole` operation.

Steps:

1. Click the account/role menu in the top-right corner.
2. Select **Switch Role**.
3. Enter the AWS account ID from Cloud Details.
4. Enter the role name:

```text
PowerPlantAuditRole
```

5. Optionally configure a display name and colour.
6. Click **Switch Role**.

After successfully switching, the AWS header displayed:

```text
PowerPlantAuditRole @ <ACCOUNT_ID>
```

### 6.2 Verify the Active Role

CloudShell can verify the active identity:

```bash
aws sts get-caller-identity
```

The returned ARN should contain:

```text
assumed-role/PowerPlantAuditRole/
```

This is important because permissions change when the active role changes.

### 6.3 Enumerate S3 Buckets

Now investigate Amazon S3.

1. Search for `S3` in AWS Console.
2. Open the Amazon S3 service.
3. Select **General purpose buckets**.
4. Identify the available bucket.

The bucket found in the lab was:

```text
wareville-powerplant-vault-<ACCOUNT_ID>
```

### 6.4 Inspect S3 Objects

Open the bucket.

Two important objects were discovered:

| File | Purpose |
|---|---|
| `password.txt` | Contains the Power Plant access code |
| `ops-access.txt` | Contains the operations role information |

### 6.5 Retrieve the Files

Open `password.txt` and select **Download**.

Then repeat the same process for `ops-access.txt`.

The following AWS CLI commands provide an alternative way to read the objects, when the role has the necessary permissions:

```bash
aws s3 ls s3://wareville-powerplant-vault-<ACCOUNT_ID>/ \
  --region us-east-1
```

Read the password file:

```bash
aws s3 cp \
  s3://wareville-powerplant-vault-<ACCOUNT_ID>/password.txt \
  - \
  --region us-east-1
```

Read the operations-role file:

```bash
aws s3 cp \
  s3://wareville-powerplant-vault-<ACCOUNT_ID>/ops-access.txt \
  - \
  --region us-east-1
```

### 6.6 Read password.txt

The recovered access code was:

```text
TechoWasHere99
```

### 6.7 Read ops-access.txt

The contents identified the second role:

```text
Ops role for PowerPlant systems: PowerPlantOpsRole
Assume it if you actually need to touch the controls.
```

This revealed the next role required to operate the Power Plant.

### 6.8 Task 4 Answers

**Question 1:** What is the access code found inside the vault?

```text
TechoWasHere99
```

**Question 2:** What is the name of the second role found in the vault file?

```text
PowerPlantOpsRole
```

**Task 4:** ✅ Completed.

---

## ⚙️ 7. Task 5 — Unlock

The audit role provided access to the S3 vault. However, the operations role was required to interact with the Power Plant controls.

### 7.1 Assume PowerPlantOpsRole

Open the AWS account menu again.

Select **Switch Role**.

Enter:

| Field | Value |
|---|---|
| Account ID | Account ID from Cloud Details |
| Role name | `PowerPlantOpsRole` |
| Display name | `PowerPlantOps` |

Click **Switch Role**.

The AWS Console header confirmed:

```text
PowerPlantOpsRole @ <ACCOUNT_ID>
```

### 7.2 Verify the Ops Identity

Run this command in CloudShell:

```bash
aws sts get-caller-identity
```

The ARN should contain:

```text
assumed-role/PowerPlantOpsRole/
```

This verifies that the operations role is active.

### 7.3 Open AWS Lambda

With the correct role active:

1. Search for `Lambda` in AWS Console.
2. Open AWS Lambda.
3. Confirm the region is `us-east-1`.
4. Select **Event Functions**.
5. Search for the function:

```text
PowerPlantUnlock
```

6. Open the function.

The function details observed in the lab were:

| Property | Value |
|---|---|
| Function name | `PowerPlantUnlock` |
| Package type | Zip |
| Runtime | Python 3.14 |
| Handler | `index.handler` |
| Architecture | x86_64 |
| Region | `us-east-1` |

### 7.4 Create a Lambda Test Event

1. Open the function's **Test** tab.
2. Select **Create new event**.
3. Enter the event name:

```text
unlock-test
```

4. Clear the sample JSON.
5. Enter an empty JSON object.

```json
{}
```

6. Click **Save**.
7. Click **Test** to invoke the function.

### 7.5 First Lambda Execution — Access Denied

The initial Lambda invocation returned:

```json
{
  "status": "ACCESS DENIED",
  "message": "Invalid or missing access code. PowerPlant systems remain locked.",
  "components": [
    "[ ] Reactor Core - LOCKED",
    "[ ] Cooling System - LOCKED",
    "[ ] Turbine Control - LOCKED",
    "[ ] Main Gate - LOCKED",
    "[ ] Security Doors - LOCKED"
  ]
}
```

The Lambda execution status was:

```text
Status: Succeeded
```

However, the function returned an application-level `ACCESS DENIED` response.

This distinction is important.

The Lambda function executed successfully, but the supplied event did not contain the required access code.

### 7.6 Provide the Recovered Access Code

The next step was to modify the saved test event.

Replace the empty JSON object with:

```json
{
  "password": "TechoWasHere99"
}
```

Important:

- The field name must be `password`.
- The access code is case-sensitive.
- The value must match exactly.

Save the event and click **Test** again.

### 7.7 Second Lambda Execution — Access Granted

The second invocation succeeded.

The Lambda response was:

```json
{
  "status": "ACCESS GRANTED",
  "components": [
    "[X] Reactor Core - UNLOCKED",
    "[X] Cooling System - UNLOCKED",
    "[X] Turbine Control - UNLOCKED",
    "[X] Main Gate - UNLOCKED",
    "[X] Security Doors - UNLOCKED"
  ],
  "flag": "THM{th3_f1n4l_sh0wd0wn}"
}
```

All five Power Plant components were successfully unlocked.

This sequence matters because identity, permission and application logic are separate controls. Switching to an IAM role changes the AWS principal and its effective policy; reading `ops-access.txt` provides application data; the Lambda function then decides whether the recovered code authorises the action. A successful role assumption was not, by itself, the final flag.

### 7.8 Final Flag

```text
THM{th3_f1n4l_sh0wd0wn}
```

**Task 5:** ✅ Completed.

---

## 🧯 8. Troubleshooting and Observations

Several Access Denied messages appeared during the exercise.

These were useful reminders that permissions change when the active identity changes.

| Observation | Explanation |
|---|---|
| `iam:GetPolicy` denied under `PowerPlantAuditRole` | The audit role did not have permission to inspect the original temporary user's policy. |
| `lambda:GetAccountSettings` denied under the Audit role | The audit role was not intended for the Lambda operation. |
| AWS Console showed the original IAM user | The console had switched back to the starting user instead of the Ops role. |
| `lambda:GetRuntimeManagementConfig` denied under the Ops role | This optional configuration read was not required to invoke the challenge function. |
| Lambda showed `ACCESS DENIED` | The initial test event contained `{}` and therefore lacked the required password field. |

### Important Troubleshooting Lesson

When an AWS action fails:

1. Identify the currently active IAM user or role.
2. Check the exact denied action.
3. Check the resource involved.
4. Review the identity-based permissions.
5. Consider applicable permissions boundaries.
6. Check whether the task requires a different authorised role.

Do not assume that every Access Denied message means the environment is broken.

Sometimes the correct solution is to use the appropriate role rather than attempt to expand the current identity's permissions.

---

## 🛡️ 9. Security Analysis and Defensive Lessons

The room's story highlights a common cloud security problem: excessive permissions and poorly controlled identities.

### 9.1 Least Privilege

Every IAM identity should receive only the permissions necessary for its intended responsibilities.

Recommended practices:

- Avoid unnecessary wildcard permissions.
- Separate audit and operational identities.
- Review customer-managed IAM policies.
- Remove unused permissions and stale identities.
- Use permissions boundaries where appropriate.
- Regularly review access keys and long-lived credentials.

### 9.2 IAM Role Security

Role assumption provides a controlled way to delegate permissions.

Defensive considerations:

- Restrict trusted principals.
- Scope `sts:AssumeRole` to specific roles.
- Review trust policies regularly.
- Monitor unexpected role assumptions.
- Avoid unnecessary cross-account trust.
- Use short-lived role sessions instead of distributing long-term credentials.

### 9.3 S3 Bucket Security

S3 buckets may contain sensitive application data and operational information.

Recommended controls:

- Keep buckets private by default.
- Restrict access to approved identities.
- Use encryption for sensitive objects.
- Avoid storing reusable passwords in plaintext objects.
- Enable appropriate data-access logging.
- Monitor unexpected object downloads and reads.
- Review bucket policies and public-access settings.

### 9.4 Lambda Function Security

Lambda functions may execute sensitive operations based on supplied event data.

Recommended controls:

- Restrict `lambda:InvokeFunction` permissions.
- Validate event inputs.
- Avoid storing reusable secrets directly in source code.
- Use AWS Secrets Manager or an appropriate secret-management service.
- Log invocation activity.
- Separate permission to invoke a function from permission to modify its code or configuration.

### 9.5 Cloud Audit and Monitoring

Defenders should monitor:

- IAM user and role creation.
- Policy attachments and modifications.
- Permissions boundary changes.
- `sts:AssumeRole` activity.
- S3 object access.
- Lambda invocations.
- Lambda configuration and code changes.
- Unusual Access Denied events.
- Unused or unexpected access keys.

AWS CloudTrail can provide useful evidence for investigating these activities.

---

## 🔍 10. SOC Analyst and Blue Team Relevance

This challenge has practical relevance to cloud security monitoring and SOC investigations.

| Security area | What defenders should monitor |
|---|---|
| IAM enumeration | Unexpected listing or inspection of users, roles, and policies |
| Privilege escalation | Unusual `sts:AssumeRole` activity |
| Trust relationships | Unexpected changes to trusted principals |
| Permissions boundaries | Boundary removal or modification |
| S3 security | Unexpected object reads and downloads |
| Lambda security | Unusual function invocations and configuration changes |
| Credential security | Long-lived keys and exposed credentials |
| Incident response | Correlation of user, role session, resource, and API activity |

### Example SOC Investigation Workflow

1. Identify the principal responsible for the activity.
2. Examine its IAM identity and permissions.
3. Determine whether another role was assumed.
4. Inspect the role's trust relationship.
5. Correlate subsequent S3 and Lambda activity with that role session.
6. Identify the affected resources.
7. Preserve CloudTrail and application evidence.
8. Recommend least-privilege changes and credential remediation.

**SOC Takeaway:** Cloud activity should be attributed to the effective role session, not just the original IAM user. A role transition can change the permissions available to every subsequent AWS request.

---

## 🧰 11. Tools and Technologies Practised

| Tool / Service | Purpose |
|---|---|
| TryHackMe | Cloud security lab environment |
| AWS Management Console | AWS service navigation and role switching |
| AWS IAM | User, policy, and role enumeration |
| AWS STS | Identity verification and role assumption |
| Amazon S3 | Bucket enumeration and object retrieval |
| AWS Lambda | Function testing and execution |
| AWS CloudShell | AWS CLI access from the console |
| AWS CLI | IAM and S3 enumeration |
| CloudTrail concepts | Cloud activity auditing |

---

## 📚 12. Key Takeaways

- IAM users and IAM roles represent different identity types.
- IAM policies determine which actions an identity may perform.
- Role trust policies determine who may assume a role.
- Permissions boundaries limit the maximum permissions available to an identity.
- `sts:AssumeRole` provides temporary access to another identity's permissions.
- The currently active role determines which AWS actions are available.
- S3 objects can expose information required for later stages of an attack path.
- AWS Lambda's Test feature allows functions to be invoked with custom JSON events.
- A successful Lambda invocation does not necessarily mean that the function's business logic granted access.
- Least privilege, restrictive trust relationships, and activity monitoring help reduce cloud compromise risk.

## References

- [AWS — What is IAM?](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [AWS — Temporary security credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)

---

## 🏁 13. Completion Summary

| Item | Result |
|---|---|
| TryHackMe Room | IAM Home Alone |
| Advent of Cyber Day | 23 |
| Room Completion | ✅ 100% |
| IAM Users Enumerated | 6 |
| First Role | `PowerPlantAuditRole` |
| S3 Vault | `wareville-powerplant-vault-<ACCOUNT_ID>` |
| Recovered Access Code | `TechoWasHere99` |
| Second Role | `PowerPlantOpsRole` |
| Lambda Function | `PowerPlantUnlock` |
| Power Plant Components | 5 / 5 Unlocked |
| Final Flag | `THM{th3_f1n4l_sh0wd0wn}` |

**Final Result:** ✅ Day 23 — IAM Home Alone successfully completed.

**All six room tasks completed. Power Plant successfully unlocked.**

---

## 🎥 14. Video Walkthrough

Watch my complete Day 23 walkthrough:

<p align="center">
  <a href="https://youtu.be/vOn7yOr_7hQ">
    <img src="https://img.shields.io/badge/YouTube-Watch%20Day%2023%20Walkthrough-red?style=for-the-badge&logo=youtube" alt="Watch Day 23 YouTube Walkthrough" />
  </a>
</p>

**Video:** https://youtu.be/vOn7yOr_7hQ

---

## ⚠️ Disclaimer

This writeup documents a controlled TryHackMe educational lab.

All testing was conducted inside the intended TryHackMe AWS environment. The techniques are intended for cybersecurity education, cloud security awareness, defensive understanding, and authorised testing only.

Never attempt role assumption, bucket access, or Lambda invocation against an AWS account without explicit permission.

---

<p align="center">
  <b>Keep learning. Keep investigating. Keep securing. 🔐</b>
</p>

<p align="center">
  #TryHackMe #AdventOfCyber2026 #CyberSecurity #AWS #CloudSecurity #IAM #AWSIAM #PrivilegeEscalation #S3 #Lambda #SOC #BlueTeam #EthicalHacking #LearningJourney
</p>

---

## Related write-ups

[Day 22 write-up](../day-22/index.md) · [Advent of Cyber homepage](../index.md) · [Day 24 write-up](../day-24/index.md)
