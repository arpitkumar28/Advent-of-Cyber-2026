🎄 TryHackMe Advent of Cyber 2026
My hands-on cybersecurity learning journey through TryHackMe Advent of Cyber 2026. This repository documents daily challenges and Cypher Creek SideQuests, including investigation notes, technical concepts, accepted flags, defensive lessons, and connections to my goal of becoming a SOC Analyst L1 / Blue Team professional.
<p align="center">
  <a href="https://tryhackme.com/p/ArpitKumar28"><img src="https://img.shields.io/badge/TryHackMe-ArpitKumar28-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe profile" /></a>
  <a href="https://github.com/arpitkumar28"><img src="https://img.shields.io/badge/GitHub-arpitkumar28-181717?style=for-the-badge&logo=github" alt="GitHub profile" /></a>
  <a href="https://www.linkedin.com/in/arpitkumar0211/"><img src="https://img.shields.io/badge/LinkedIn-Arpit%20Kumar-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn profile" /></a>
</p>📊 Journey Dashboard
Metric	Current Progress
Total Daily Challenges	24
Completed Daily Challenges	15
Remaining Daily Challenges	9
Daily Completion	62.5%
Completed Cypher Creek SideQuests	6/6
SideQuest Completion	100%
Total SideQuest Room Points	390
Latest Completed Daily Challenge	Day 15 — Who Turned Out the Lights?
Latest Completed SideQuest	SQ6 — The Matryoshka
Daily Advent of Cyber Progress
███████████████░░░░░░░░░ 15 / 24 — 62.5%
Cypher Creek SideQuest Progress
████████████████████ 6 / 6 — 100%
Progress counters are separate: SideQuest completions do not increase the 24 daily Advent of Cyber challenge count.

📅 Complete Daily Challenge Tracker
Day	Challenge	Main Topics	Status	Write-up
01	Who's Home?	Windows Security, User Enumeration, Event Logs	✅ Completed	[Read](./day-01/index.md)
02	Key Under the Mat	Password Security, Credential Stuffing, MFA	✅ Completed	[Read](./day-02/index.md)
03	Gone Phishing	Phishing, Social Engineering, Email Security	✅ Completed	[Read](./day-03/index.md)
04	/home Alone	Linux CLI, Filesystem, System Services, Bash	✅ Completed	[Read](./day-04/index.md)
05	Open House	OSINT, Website Enumeration, PDF Metadata	✅ Completed	[Read](./day-05/index.md)
06	hLLM Alone	LLMs, Next-Token Prediction, AI Security	✅ Completed	[Read](./day-06/index.md)
07	Home (Page) Alone	HTML, CSS, JavaScript, DNS, HTTP	✅ Completed	[Read](./day-07/index.md)
08	Behind Every Door	Gobuster, Directory Brute-Forcing, Web Enumeration	✅ Completed	[Read](./day-08/index.md)
09	Next Door Neighbour	IDOR, Broken Access Control, Account Enumeration	✅ Completed	[Read](./day-09/index.md)
10	Let Myself In	SQL Injection, Authentication Bypass, Prepared Statements	✅ Completed	[Read](./day-10/index.md)
11	Say the Magic Words	Prompt Injection, LLM Security, AI Security	✅ Completed	[Read](./day-11/index.md)
12	Last Cookie Standing	Race Conditions, Concurrent Requests, Backend Security	✅ Completed	[Read](./day-12/index.md)
13	Neighbourhood Watch	SOC Fundamentals, SIEM, Log Analysis, Alert Triage	✅ Completed	[Read](./day-13/index.md)
14	The Pickpocket	Malware Awareness, Info Stealers, Password Security, MFA	✅ Completed	[Read](./day-14/index.md)
15	Who Turned Out the Lights?	Wireshark, PCAP Analysis, HTTP, Network Traffic Analysis	✅ Completed	[Read](./day-15/index.md)
16	Upcoming Challenge	To be updated	⏳ Pending	—
17	Upcoming Challenge	To be updated	⏳ Pending	—
18	Upcoming Challenge	To be updated	⏳ Pending	—
19	Upcoming Challenge	To be updated	⏳ Pending	—
20	Upcoming Challenge	To be updated	⏳ Pending	—
21	Upcoming Challenge	To be updated	⏳ Pending	—
22	Upcoming Challenge	To be updated	⏳ Pending	—
23	Upcoming Challenge	To be updated	⏳ Pending	—
24	Upcoming Challenge	To be updated	⏳ Pending	—
Legend: ✅ Completed · 🔄 In Progress · ⏳ Pending
🏔️ Cypher Creek SideQuests
SideQuests are tracked independently from the regular 24-day Advent of Cyber challenges.
SideQuest Tracker
SideQuest	Focus	Category	Difficulty	Points	Status	Write-up
SQ1 — The Unwinnable Game	Client-side validation, command injection, Linux enumeration and privilege escalation	Boot 2 Root	Easy	30	✅ 100%	[Read SQ1](./side-quests/sq1-the-unwinnable-game/index.md)
SQ2 — Box Office	MP4 container inspection, hidden ELF-header recovery and file reconstruction	File Forensics	Medium	30	✅ 100%	[Read SQ2](./side-quests/sq2-box-office/index.md)
SQ3 — Doctors Orders	OSINT, DICOM investigation, command injection and Linux privilege escalation	OSINT + Priv Esc	Medium	60	✅ 100%	[Read SQ3](./side-quests/sq3-doctors-orders/index.md)
SQ4 — Hand-Me-Down	Windows reverse engineering, crash dump analysis, service investigation and handle inheritance	Windows Reverse Engineering	Medium	60	✅ 100%	[Read SQ4](./side-quests/sq4-hand-me-down/index.md)
SQ5 — Silent Night	Windows memory forensics, DLL side-loading, reverse engineering, TLS and RC4 analysis	Forensics	Hard	120	✅ 100%	[Read SQ5](./side-quests/sq5-silent-night/index.md)
SQ6 — The Matryoshka	SSTI, file-ingestion abuse, unsafe YAML, restricted shell, Docker socket and Redis	Boot 2 Root + Nesting	Hard	90	✅ 100%	[Read SQ6](./side-quests/sq6-the-matryoshka/index.md)
SideQuest Summary
Metric	Result
Total SideQuests Completed	6
Total SideQuest Room Points	390
Completed Rooms	6/6
Completion Rate	100%
Latest SideQuest	SQ6 — The Matryoshka
🎮 SQ1 — The Unwinnable Game
Category: Boot 2 Root · Difficulty: Easy · Points: 30 · Status: ✅ Completed — 100%
Objective
Investigate the browser-based game, recover the town's files, gain access to the machine behind the ransom portal, and identify who operates the relay.
Investigation Summary
- Examined the browser-based game's client-side score-validation flow.
- Investigated the file-recovery feature and the path from web input to operating-system command execution.
- Enumerated the relay user's environment and inspected application files and notes.
- Analysed deterministic credential-generation logic.
- Investigated the privileged maintenance workflow and its trust boundary.
Key Technical Concepts
- Client-side trust and validation weaknesses.
- HMAC and exposed application secrets.
- Command injection.
- Linux user enumeration.
- Predictable credential generation.
- Privilege escalation through unsafe maintenance workflows.
<details>
<summary>🔐 Reveal all five SQ1 accepted flags</summary>Objective	Accepted Flag
Claim the prize	THM{never_trust_a_client_side_scoreboard}
First foothold	THM{the_stream_gives_up_its_files}
Relay's notes	THM{the_key_was_hiding_in_the_comments}
Same recipe	THM{same_recipe_every_time}
Who runs the relay	THM{the_yeti_trusted_too_soon}
</details>📖 [Read the full SQ1 technical write-up](./side-quests/sq1-the-unwinnable-game/index.md)
🎟️ SQ2 — Box Office
Category: File Forensics · Difficulty: Medium · Points: 30 · Status: ✅ Completed — 100%
Objective
Recover the code hidden inside the Bandit Yeti's video message.
Investigation Summary
- Inspected the supplied MP4 file and its container structure.
- Located a trailing free box containing a hidden message and hexadecimal data.
- Identified ELF magic bytes (7f 45 4c 46) in the embedded data.
- Recovered the 64-byte ELF header.
- Restored the ELF header at the beginning of the original file while preserving the remaining data.
- Validated the recovered executable using file and readelf.
- Inspected the recovered x86-64 executable.
- Solved the Sokoban-style puzzle.
Key Technical Concepts
- MP4 container structure.
- Binary file inspection.
- ELF file signatures.
- Hexadecimal data recovery.
- File-header reconstruction.
- Linux executable formats.
- File forensics.
<details>
<summary>🔐 Reveal SQ2 accepted answer</summary>BCA-BGHCD
</details>
📖 [Read the full SQ2 technical write-up](./side-quests/sq2-box-office/index.md)
🩺 SQ3 — Doctors Orders
Category: OSINT + Privilege Escalation · Difficulty: Medium · Points: 60 · Status: ✅ Completed — 100%
Objective
Investigate the targeting of Cypher Creek Clinic through OSINT, retrace the attack path into the medical imaging system, and complete the authorised boot-to-root exercise.
Investigation Summary
- Used OSINT to identify the attacker profile and correlate information across Cypher Creek services.
- Traced online activity and investigated clinic-related information.
- Examined DICOM configuration and identified the Called AE Title.
- Investigated the DICOM communication service.
- Analysed the lab's DICOM-based command-injection path.
- Obtained the initial orthanc foothold.
- Investigated the Linux host and its scheduled backup workflow.
- Analysed unsafe tar wildcard handling involved in privilege escalation.
Key Technical Concepts
- Open Source Intelligence and digital footprint analysis.
- DICOM protocol.
- Application command injection.
- Linux service enumeration.
- Cron jobs.
- Tar wildcard injection.
- Linux privilege escalation.
<details>
<summary>🔐 Reveal SQ3 answers and flags</summary>Question	Accepted Answer
DICOM Called AE Title	CCPACS7QK2XM4RT9
User flag	THM{th1s_institut1on_run5_sh3lls}
Root flag	THM{d4shing_thr0ugh_th3_sh3ll}
</details>📖 [Read the full SQ3 technical write-up](./side-quests/sq3-doctors-orders/index.md)
🪟 SQ4 — Hand-Me-Down
Category: Windows Reverse Engineering · Difficulty: Medium · Points: 60 · Status: ✅ Completed — 100%
Objective
Investigate the contractor's Timberline monitoring agent on the isolated Windows jumpbox TBL-JUMP-01.
Investigation Summary
- Investigated the Timberline Device Health monitoring application.
- Examined application files, service configuration and crash dump artefacts.
- Analysed the crash dump to recover the monitoring agent's licence key.
- Investigated the Windows service running with LocalSystem privileges.
- Examined debug-mode functionality and the marker file used to activate it.
- Investigated the tray process and its relationship with the privileged service.
- Examined Windows process handles and identified unsafe handle inheritance.
- Followed the privilege-escalation path involving the inherited handle to the privileged process.
Important Investigation Findings
Area	Finding
Target	TBL-JUMP-01
Application	Timberline Device Health
Initial account	Standard user testuser
Service	TimberlineDHS
Service privilege	LocalSystem
Debug marker	TDHADEBUG.log
Main security weakness	Unsafe inheritance of a privileged process handle
Final privilege level	SYSTEM
Key Technical Concepts
- Windows reverse engineering and crash dump analysis.
- Memory artefact investigation.
- Windows service enumeration and LocalSystem privileges.
- Debug-mode abuse.
- File and directory ACLs.
- Process handles and handle inheritance.
- DuplicateHandle.
- Windows privilege escalation.
<details>
<summary>🔐 Reveal SQ4 licence key / user flag</summary>THM{cr4sh_dump5_n3v3r_f0rg3t}
</details><details>
<summary>🔐 Reveal SQ4 root flag</summary>
THM{4_d00r_k3pt_0p3n_f0r_y}
</details>SOC Analyst / Blue Team Relevance
Investigate unexpected crash dumps, sensitive information exposed in process memory, debug-mode activation, suspicious marker-file creation, unusual child processes launched by privileged services, and unexpected process-access or handle activity.
Defensive Recommendations
- Restrict crash dump access to SYSTEM and authorised administrators.
- Apply appropriate ACLs to application directories.
- Prevent standard users from activating privileged debug functionality.
- Disable handle inheritance unless required.
- Use explicit handle allowlists when creating child processes.
- Grant process handles only the access rights they require.
- Monitor unusual process creation and process-access activity.
📖 [Read the full SQ4 technical write-up](./side-quests/sq4-hand-me-down/index.md)
🌙 SQ5 — Silent Night
Category: Forensics · Difficulty: Hard · Points: 120 · Status: ✅ Completed — 100%
Objective
Investigate Clara Frost's compromised Windows laptop, identify the suspicious depot utility, trace its network communication, recover the protected information and obtain the final flag.
Evidence Locker
artifacts/
├── memory.mem
└── capture.pcapng
- memory.mem — Windows memory capture.
- capture.pcapng — Network traffic capture.
Investigation Summary
- Analysed the Windows memory image using Volatility 3.
- Identified the suspicious process DepotView.exe.
- Investigated its loaded DLLs and identified a suspicious VERSION.dll.
- Investigated DLL side-loading behaviour.
- Reverse engineered the suspicious DLL using Ghidra.
- Examined process environment information.
- Reconstructed the hidden depot token using XOR-based logic.
- Analysed the PCAPNG file using Wireshark.
- Identified the contacted server silent-night.thm (192.168.1.141).
- Investigated the TLS configuration and RSA key weakness.
- Recovered the protected network data.
- Analysed the RC4-encrypted payload.
- Recovered the accepted challenge flag.
Key Investigation Findings
Area	Finding
Suspicious process	DepotView.exe
Process ID	8844
Suspicious DLL	VERSION.dll
Malicious technique	DLL side-loading
Remote hostname	silent-night.thm
Remote IP	192.168.1.141
Memory analysis	Volatility 3
Reverse engineering	Ghidra
Network analysis	Wireshark
Cryptographic analysis	RSA and RC4
Completion	100%
Key Technical Concepts
- Windows memory forensics.
- Volatility 3.
- Process and DLL investigation.
- DLL side-loading and DLL search-order hijacking.
- Reverse engineering with Ghidra.
- Environment variable analysis.
- XOR-based data reconstruction.
- PCAPNG analysis and Wireshark.
- RSA cryptography and TLS inspection.
- Fermat factorisation.
- TLS session decryption.
- RC4 stream cipher.
- Python-based forensic scripting.
<details>
<summary>🔐 Reveal the SQ5 accepted flag</summary>THM{Th3_N1ght_H@s_G0n3_S1l3nt_Th1s_TiMe_Ar0unD}
</details>SOC Analyst / Blue Team Relevance
Investigate unexpected processes executing from user-writable directories, unusual DLLs loaded from application folders, suspicious network connections, unfamiliar hostnames and destination IPs, weak cryptographic configurations, and unexpected encrypted payloads.
Defensive Recommendations
- Install applications in protected directories and restrict write permissions.
- Use secure DLL search configurations and safe DLL-loading APIs.
- Monitor unexpected DLL loads using endpoint telemetry.
- Protect sensitive process environment variables.
- Require modern TLS cipher suites that provide forward secrecy.
- Use properly generated cryptographic keys.
- Disable outdated cryptographic algorithms such as RC4.
- Correlate endpoint and network telemetry during incident investigations.
📖 [Read the full SQ5 technical write-up](./side-quests/sq5-silent-night/index.md)
🪆 SQ6 — The Matryoshka
Category: Boot 2 Root + Nesting · Difficulty: Hard · Points: 90 · Status: ✅ Completed — 100%
Room Information
Field	Details
Platform	TryHackMe
Event	Advent of Cyber 2026
Room	SQ6 — The Matryoshka
Difficulty	Hard
Category	Boot 2 Root + Nesting
Room points	90
Completion	100%
Accepted flags	6/6
TryHackMe reward shown	+33 XP, including +7 XP XP Boost bonus
Room: https://tryhackme.com/room/sq6-the-matryoshka-h34s
Objective
Unravel the nested infrastructure disguised as a civic telemetry node, work through each confinement boundary, and identify the weaknesses connecting the portal, telemetry pipeline, build service, gate, deploy runner, host container runtime, and Redis.

The challenge was built around a chain of services that initially looked like ordinary town infrastructure. The investigation required following data between components instead of trusting the large number of service banners and decoy ports.
Tools Used
Tool	Purpose
Nmap	TCP port scanning and service discovery
curl	HTTP request and endpoint testing
FTP / Python ftplib	FTP enumeration and file ingestion
Python 3	Automation and forensic scripting
SSH	Remote access to the gate
Redis CLI	Redis key and value inspection
Linux utilities	Filesystem, mount and permission investigation
Docker CLI	Container and Docker socket investigation
AppArmor	Understanding Linux mandatory access controls
Attack Chain Overview
External reconnaissance
        |
        v
Operator Portal — Jinja2 SSTI
        |
        v
Anonymous FTP / Collector — path traversal and file placement
        |
        v
Builder — unsafe YAML deserialization
        |
        v
Gate — restricted rbash and SUID helper
        |
        v
Internal deploy runner — host filesystem mounted at /host
        |
        v
Host Docker socket — new container and protected vault

Separate branch:
Redis service — unauthenticated side flag
Phase 1 — Initial Reconnaissance
Start the TryHackMe lab machine and wait for it to become available. Set the target to the Lab Machine IP shown in the room, not the AttackBox IP.
export TARGET="YOUR_LAB_MACHINE_IP"
mkdir -p ~/sq6-matryoshka
cd ~/sq6-matryoshka
Perform a full TCP port scan:
sudo nmap -Pn -n -p- --open -T4 \
  --min-rate 2000 \
  -oN full-port-scan.txt "$TARGET"
Enumerate the discovered ports:
PORTS=$(grep -oE '^[0-9]+/tcp' full-port-scan.txt |
  cut -d/ -f1 | paste -sd,)

echo "$PORTS"

sudo nmap -Pn -n -sC -sV -p "$PORTS" \
  -oN service-scan.txt "$TARGET"
The following ports were relevant in the walkthrough instance. Port mappings can vary, so confirm them against the instance you receive.
Port	Service / role	Finding
5723	Operator Portal	Flask/Jinja2 status endpoint
7319	Anonymous FTP dropbox	Telemetry file-ingestion channel
2341	Redis	Independent side flag
4117	SSH gate	Restricted relay account
Reconnaissance lesson: many exposed services were decoys. The useful path came from understanding how the internal services exchanged data.
Phase 2 — Flag 1: Through the First Wall
Vulnerability: Server-Side Template Injection (SSTI)

The Operator Portal exposed a /status endpoint with a node parameter. A simple arithmetic expression confirmed that the value was being evaluated as a Jinja2 template.

Test:
curl -G --data-urlencode 'node={{7*7}}' \
  "http://$TARGET:5723/status"
A response containing 49 confirmed template evaluation.

The template context could then be abused to execute a command inside the portal container and read:
/app/flag.txt
The foothold also exposed configuration describing the telemetry pipeline and its internal service names.

Accepted Flag 1:
THM{the_portal_was_only_the_first_wall}
Investigation takeaway
A server-side template must never evaluate untrusted user input. Template injection can turn an ordinary diagnostic parameter into code execution inside the application environment.
Phase 3 — Flag 2: Feed the Stream and See What It Builds
Vulnerabilities: Collector path traversal / arbitrary file placement and unsafe YAML deserialization.

The anonymous FTP dropbox accepted telemetry log files. The sample log established this record structure:
timestamp|source|message
The collector processed uploaded .log files and wrote normalised records into a shared volume. Its path handling allowed the source field to influence where records were placed.

The builder watched the normalised manifest directory:
/ingest/normalized/manifests
The observed builder processed files with the .yml extension. Other extensions were not picked up in the same way.
Important findings
- The collector and builder shared a storage volume.
- The collector's source field influenced the destination path.
- The builder watched the manifests directory.
- The .yml extension was significant.
- The builder used unsafe YAML loading through yaml.load(..., Loader=yaml.Loader).
- Python object construction through YAML tags could cause execution during parsing.
- Builder environment information exposed relay deployment configuration for the next stage.
The builder flag was stored at:
/opt/build/flag.txt
A useful troubleshooting observation was that the builder could consume and delete a manifest after processing. An empty inbox did not automatically mean the builder had crashed; processing receipts and the shared volume were important evidence.

Accepted Flag 2:
THM{the_stream_compiles_what_you_feed_it}
Investigation takeaway
File-processing pipelines are security boundaries. An upload accepted by one service can become executable input to another service if paths and file formats are not validated safely.
Phase 4 — Flag 3: A Shell That Isn't a Shell
Vulnerability: Restricted-shell escape and SUID helper investigation.

The previous stage exposed relay configuration for the SSH-accessible gate service.

Connect to the gate:
ssh relay@"$TARGET" -p 4117
Use the relay password recovered from the builder configuration.

The login opened a restricted Bash environment:
rbash
The allowed command set included:
cat
echo
id
ls
pwd
vi
whoami
The editor vi was particularly important because editor shell integration can provide command execution paths that a restricted command allowlist does not properly account for.

The gate also contained a root-owned SUID helper:
/usr/local/bin/relay-token
Inspect its permissions:
ls -la /usr/local/bin/relay-token
Running the helper disclosed the gate's local flag. This was a local privilege boundary inside the gate container; it did not itself provide host-level root access.

The gate was dual-homed and had access to a second internal network:
172.20.0.0/16
This led to the next layer of the infrastructure.

Accepted Flag 3:
THM{a_shell_that_isnt_a_shell}
Investigation takeaway
Restricted shells are not a complete security boundary when escape-capable editors and privileged helper programs remain available.
Phase 5 — Flag 4: Out of the Box
Vulnerability: Unauthenticated deployment runner with a host filesystem mount.

The second internal network contained a Cypher Relay deploy runner at 172.20.0.2:8000 in the observed instance.

Its POST /deploy endpoint accepted a shell command in the request body. The runner executed commands as root inside its sandbox and exposed the host filesystem at:
/host
The host root flag was stored at:
/host/root/host_root.flag
This demonstrated the impact of combining unauthenticated command execution with a host filesystem mount.

Accepted Flag 4:
THM{the_socket_was_the_skeleton_key}
Investigation takeaway
A deployment endpoint that accepts shell commands must be authenticated, authorised, isolated, and restricted to a controlled set of operations.
Phase 6 — Flag 5: Past the Last Wall
Vulnerability: Exposed Docker socket and container security-context weakness.

The deployment sandbox used an AppArmor profile. Although the host filesystem was mounted at /host, direct access to the protected vault path was blocked.

The host Docker socket was also reachable through the mount:
/host/run/docker.sock
Access to a privileged Docker socket grants powerful control over the host's container runtime. A new container could be launched with the host root filesystem mounted inside it, under a different security context.

The protected vault flag was located at:
/opt/relay/vault/flag.txt
The observed Alpine sandbox used musl, while the host Docker client depended on glibc. An apparent not found error when invoking the host binary could therefore indicate a missing dynamic loader rather than a missing executable.

Accepted Flag 5:
THM{root_in_a_box_is_not_root_on_the_mountain}
Investigation takeaway
Root inside a container is not automatically root on the host, but exposure of the host Docker socket can undermine the container isolation boundary.
Phase 7 — Flag 6: The One Service Standing All Alone
Vulnerability: Unauthenticated Redis exposure.

The last flag was independent of the nested shell and container chain.

Redis was available on external port 2341 in the observed instance and did not require authentication.

The relevant key was:
cypher:side_flag
The key could be identified by inspecting the Redis keyspace and then retrieving the corresponding value.

Accepted Flag 6:
THM{nothing_in_this_town_is_where_it_should_be}
Investigation takeaway
Not every useful finding belongs to the main exploitation chain. Independent exposed services must also be enumerated and reviewed.
All Six Accepted Flags
<details>
<summary>🔐 Click to reveal all six SQ6 flags</summary>#	Objective	Accepted Flag
1	Through the first wall	THM{the_portal_was_only_the_first_wall}
2	Feed the stream and see what it builds	THM{the_stream_compiles_what_you_feed_it}
3	A shell that isn't a shell	THM{a_shell_that_isnt_a_shell}
4	Out of the box	THM{the_socket_was_the_skeleton_key}
5	Past the last wall	THM{root_in_a_box_is_not_root_on_the_mountain}
6	The one service standing all alone	THM{nothing_in_this_town_is_where_it_should_be}
</details>Key Technical Concepts
- TCP port enumeration and service validation.
- Jinja2 Server-Side Template Injection.
- Internal service discovery and Docker network mapping.
- Anonymous FTP and file-processing pipelines.
- Path traversal and unsafe file placement.
- YAML deserialization and Python object construction.
- Restricted Bash (rbash) and editor escape behaviour.
- SUID binary investigation.
- Dual-homed container networking.
- Unauthenticated deployment services.
- Host filesystem mounts and Docker socket security.
- AppArmor confinement and container isolation.
- Unauthenticated Redis exposure.
SOC Analyst L1 / Blue Team Relevance
Detection Area	What a Defender Should Investigate
Web application	Template-injection indicators, unexpected template expressions, web-server child processes
File ingestion	Unusual FTP uploads, traversal strings, unexpected manifest extensions, writes outside approved directories
Build pipeline	Unexpected YAML tags, builder process execution, commands spawned by parsers
Linux access	SSH access to service accounts, restricted-shell escape behaviour, unexpected SUID execution
Internal network	Unexpected connections from one container subnet to another
Deployment service	Unauthenticated deployment requests and unusual shell commands
Container runtime	Access to docker.sock, unexpected container creation, host filesystem mounts
Redis	Unauthenticated access, unusual key enumeration, sensitive values in accessible keys
Defensive Recommendations
1. Treat uploaded files and telemetry records as untrusted input. Canonicalise paths and enforce allow-listed destinations.
2. Avoid unsafe YAML loaders. Use safe parsing and validate a strict schema before processing manifests.
3. Keep build workers isolated and remove unnecessary credentials, network access, and filesystem mounts.
4. Do not rely on restricted shells as a security boundary. Remove escape-capable tools and apply least-privilege controls.
5. Do not expose unauthenticated command-execution or deployment endpoints.
6. Protect the Docker socket and avoid mounting it into untrusted workloads.
7. Apply least privilege to host mounts and container capabilities; use AppArmor as defence in depth.
8. Require authentication and network restrictions for Redis.
9. Monitor container creation, Docker socket access, unusual process trees, and unexpected writes to host-mounted paths.
What I Learned
The biggest takeaway from SQ6 was that a system can look like ordinary infrastructure while hiding a chain of weak trust boundaries.

The challenge required more than finding open ports. It required understanding how data moved between the portal, collector, builder, gate, deploy runner, host runtime, and Redis.

Most importantly, I learned to connect offensive findings with the defensive evidence a SOC analyst should monitor.

📖 [Read the full SQ6 technical write-up](./side-quests/sq6-the-matryoshka/index.md)
📚 Daily Write-ups & Learning Notes
Each completed daily room has its own technical write-up with objectives, investigation steps, commands, technical explanations, security lessons, and key takeaways.
Day	Challenge	Learning Highlights	Write-up
01	Who's Home?	Windows user enumeration, local groups, Event Viewer and security events	[Day 01](./day-01/index.md)
02	Key Under the Mat	Weak passwords, credential stuffing, password managers and MFA	[Day 02](./day-02/index.md)
03	Gone Phishing	Phishing indicators, sender verification, suspicious URLs and email headers	[Day 03](./day-03/index.md)
04	/home Alone	Linux filesystem, users, uptime, RAM, disk usage, systemd services and Bash	[Day 04](./day-04/index.md)
05	Open House	OSINT, public websites, robots.txt, PDF metadata and digital footprints	[Day 05](./day-05/index.md)
06	hLLM Alone	LLM fundamentals, next-token prediction, hallucinations and AI-assisted security	[Day 06](./day-06/index.md)
07	Home (Page) Alone	HTML, CSS, JavaScript, DNS, HTTP requests, headers and status codes	[Day 07](./day-07/index.md)
08	Behind Every Door	Gobuster, wordlists, directory enumeration and exposed configuration files	[Day 08](./day-08/index.md)
09	Next Door Neighbour	IDOR, account enumeration, Base64 and server-side access control	[Day 09](./day-09/index.md)
10	Let Myself In	SQL injection, authentication bypass, SQL comments and prepared statements	[Day 10](./day-10/index.md)
11	Say the Magic Words	Direct and indirect prompt injection, context boundaries and output filtering	[Day 11](./day-11/index.md)
12	Last Cookie Standing	Race conditions, concurrent HTTP requests, atomic operations and database locking	[Day 12](./day-12/index.md)
13	Neighbourhood Watch	SOC responsibilities, SIEM, log collection, detection rules and alert triage	[Day 13](./day-13/index.md)
14	The Pickpocket	Info stealers, spyware, browser credential risks, password managers and MFA	[Day 14](./day-14/index.md)
15	Who Turned Out the Lights?	Wireshark, PCAPNG, HTTP filters, Basic Authentication, User-Agent and stream reconstruction	[Day 15](./day-15/index.md)
Day 15 — Verified Network Forensics Findings
The Day 15 investigation used training.pcapng and blackout.pcapng.
Indicator	Finding
HTTP display filter	http
Training page title	welcome
Staff credentials	townhall:gingerbread
Attacker User-Agent	GET-Bandits/1.0
Power-grid endpoint	/admin/blackout
Power-grid credentials	gridops:black0ut
Accepted flag	THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}
Day 15 security lessons:
- Base64 is encoding, not encryption.
- Basic Authentication over unencrypted HTTP can expose credentials.
- Suspicious User-Agent values can help identify related requests.
- Following HTTP streams helps reconstruct communication during an investigation.
- PCAP files provide evidence that can support network incident analysis.
🧠 Skills & Technical Knowledge
Security Domain	Skills and Concepts
Windows Security	User enumeration, account investigation, Event Viewer
Windows Reverse Engineering	Crash dump analysis, memory artefacts, service investigation
Windows Process Security	Process handles, handle inheritance, DuplicateHandle
Windows Privilege Escalation	LocalSystem services, debug-mode abuse, process security
Authentication	Password security, credential stuffing, MFA
Email Security	Phishing detection, URL inspection, sender verification
Linux	CLI, filesystem navigation, services, Bash
Linux Privilege Escalation	Service enumeration, cron jobs, tar wildcard injection, restricted-shell escape, SUID investigation
OSINT	Website investigation, metadata extraction, digital footprints
Artificial Intelligence	LLMs, next-token prediction, prompt engineering
AI Security	Prompt injection, context windows, input classification, output filtering
Web Fundamentals	HTML, CSS, JavaScript, DNS, HTTP, HTTPS
Web Enumeration	Gobuster, directory brute-forcing, wordlists
Web Application Security	IDOR, broken access control, command injection, SSTI
Database Security	SQL injection, authentication bypass, parameterised queries
Deserialization Security	Unsafe YAML loading, Python object construction, manifest validation
Concurrency & Backend Security	Race conditions, concurrent requests, atomic operations, database locking
SOC Operations	SIEM monitoring, log collection, detection rules, alert triage, escalation
Malware Awareness	Info stealers, spyware, browser credential protection, password managers
Network Traffic Analysis	Wireshark, PCAP/PCAPNG inspection, HTTP filters, packet analysis
Network Authentication	HTTP Basic Authentication, Authorization headers, Base64 decoding
Network Forensics	HTTP stream reconstruction, User-Agent analysis, suspicious request investigation
File Forensics	MP4 inspection, ELF header recovery, binary reconstruction
Digital Forensics	Windows memory analysis, process investigation, DLL analysis
Cryptography	XOR, RSA concepts, TLS analysis, RC4
Container Security	Docker socket exposure, host mounts, container isolation, AppArmor
Infrastructure Security	Internal network pivoting, service trust boundaries, Redis exposure
Reverse Engineering	Ghidra, DLL inspection, application behaviour analysis
Defensive Security	Threat identification, security analysis, risk assessment
Documentation	Technical write-ups, investigation notes, reporting
🛠️ Tools & Technologies Explored
Tool / Technology	Application
TryHackMe	Hands-on cybersecurity learning
Nmap	TCP port scanning and service discovery
Windows Event Viewer	Windows account and event investigation
PowerShell	Windows enumeration and system investigation
WinDbg	Windows debugging and crash dump investigation
Sysinternals	Windows process and system investigation
System Informer	Process, handle and service investigation
Process Explorer	Inspecting Windows processes
Windows APIs	Understanding process creation and handle security
Linux Terminal	Command-line investigation
Bash / rbash	Shell interaction and restricted-shell investigation
curl	HTTP request testing and endpoint interaction
FTP / Python ftplib	File-ingestion service investigation
Redis CLI	Redis key and value inspection
Docker CLI	Container and Docker socket investigation
AppArmor	Linux mandatory access-control investigation
ExifTool	File metadata analysis
Gobuster	Web directory and file enumeration
Wordlists	Directory enumeration
Browser / Page Source	Webpage and request investigation
HTTP / DNS	Web communication and domain resolution
SQL	Database query fundamentals
CyberChef / Base64	Encoding and decoding concepts
Python	Automation, scripting and forensic analysis
file	Identifying file types and executable formats
ffprobe	Inspecting MP4 container and media-stream metadata
readelf	Inspecting ELF executable headers and metadata
Requests	Sending HTTP requests
concurrent.futures	Thread-pool execution and concurrent tasks
Wareville Watch	Reviewing host/network records and investigation evidence
SIEM Concepts	Central log collection, detection rules and alert investigation
Wireshark	Packet capture inspection and network traffic analysis
TShark	Command-line packet analysis
Volatility 3	Windows memory forensics
Ghidra	Reverse engineering and binary analysis
OpenSSL	Cryptographic and certificate investigation
RC4 / Python	Understanding and analysing stream-cipher payloads
🎯 Learning Goals
Advent of Cyber Daily Challenge Progress
- [x] Complete Day 01.
- [x] Complete Day 02.
- [x] Complete Day 03.
- [x] Complete Day 04.
- [x] Complete Day 05.
- [x] Complete Day 06.
- [x] Complete Day 07.
- [x] Complete Day 08.
- [x] Complete Day 09.
- [x] Complete Day 10.
- [x] Complete Day 11.
- [x] Complete Day 12.
- [x] Complete Day 13.
- [x] Complete Day 14.
- [x] Complete Day 15.
- [ ] Complete Day 16.
- [ ] Complete Day 17.
- [ ] Complete Day 18.
- [ ] Complete Day 19.
- [ ] Complete Day 20.
- [ ] Complete Day 21.
- [ ] Complete Day 22.
- [ ] Complete Day 23.
- [ ] Complete Day 24.
Cypher Creek SideQuest Progress
- [x] SQ1 — The Unwinnable Game.
- [x] SQ2 — Box Office.
- [x] SQ3 — Doctors Orders.
- [x] SQ4 — Hand-Me-Down.
- [x] SQ5 — Silent Night.
- [x] SQ6 — The Matryoshka.
SideQuest progress: 6/6 — 100%. Total room points: 390.
SideQuest Documentation Goals
- [x] Create a separate write-up structure for SQ1.
- [x] Document SQ2 file-forensics methodology.
- [x] Document SQ3 OSINT and privilege-escalation findings.
- [x] Document SQ4 Windows reverse-engineering findings.
- [x] Document SQ5 memory and network-forensics findings.
- [x] Document SQ6 nested infrastructure and container-security findings.
- [ ] Add original lab screenshots and evidence to each write-up.
- [ ] Review every write-up for technical accuracy and completeness.
Portfolio Goals
- [ ] Complete all 24 Advent of Cyber daily challenges.
- [ ] Publish all 24 detailed GitHub write-ups.
- [ ] Keep the live write-up website updated.
- [ ] Publish cybersecurity learning updates on LinkedIn.
- [ ] Improve practical web application security knowledge.
- [ ] Strengthen AI and application security knowledge.
- [ ] Improve cybersecurity investigation and reporting skills.
- [ ] Develop practical Wireshark and network traffic analysis skills.
- [ ] Connect practical labs with SOC projects.
- [ ] Build a consistent cybersecurity portfolio.
🎯 Connection to My SOC Analyst L1 Goal
My Advent of Cyber journey is helping me build the practical foundations required for a SOC Analyst L1 / Blue Team role.
SOC Skill	Related Advent of Cyber Learning
Windows Event Investigation	Day 01 — Who's Home?
Authentication Monitoring	Day 02 — Key Under the Mat
Phishing Analysis	Day 03 — Gone Phishing
Linux Investigation	Day 04 — /home Alone
OSINT	Day 05 — Open House and SQ3
AI Security Awareness	Day 06 and Day 11
Web Traffic Analysis	Day 07 and Day 15
Web Enumeration	Day 08
Access Control Investigation	Day 09
Application Security	Day 10
Backend Security	Day 12
SIEM and Alert Triage	Day 13 — Neighbourhood Watch
Malware Awareness	Day 14 — The Pickpocket
Network Forensics	Day 15 — Who Turned Out the Lights?
Windows Endpoint Security	SQ4 — Hand-Me-Down
Windows Memory Forensics	SQ5 — Silent Night
DLL Side-Loading Investigation	SQ5 — Silent Night
Linux Privilege Escalation	SQ1 and SQ3
File Forensics	SQ2 — Box Office
Cryptographic Investigation	SQ5 — Silent Night
Web Exploitation / SSTI	SQ6 — The Matryoshka
Secure File Processing / YAML	SQ6 — The Matryoshka
Container and Docker Runtime Security	SQ6 — The Matryoshka
Linux Restricted Shell / SUID	SQ6 — The Matryoshka
Redis Exposure Investigation	SQ6 — The Matryoshka
Practical Career Focus
- Understand how security events and logs are generated.
- Investigate suspicious user and process activity.
- Identify suspicious network traffic.
- Analyse authentication and access-control issues.
- Recognise common attacker techniques.
- Connect technical evidence with security alerts.
- Document investigation findings clearly.
- Develop incident triage and escalation skills.
- Correlate endpoint and network evidence.
- Build practical investigation skills through hands-on labs.
Career Target: SOC Analyst L1 / Blue Team
🌐 Connect & Follow My Journey
Platform	Profile / Project
💻 GitHub	github.com/arpitkumar28
🔐 TryHackMe	ArpitKumar28
💼 LinkedIn	Arpit Kumar
🎄 Advent of Cyber Repository	Advent-of-Cyber-2026
🌍 Live Write-ups	GitHub Pages
📁 Repository Structure
Advent-of-Cyber-2026/
│
├── README.md
├── sitemap.xml
├── robots.txt
│
├── day-01/
│   └── index.md
├── day-02/
│   └── index.md
├── day-03/
│   └── index.md
├── day-04/
│   └── index.md
├── day-05/
│   └── index.md
├── day-06/
│   └── index.md
├── day-07/
│   └── index.md
├── day-08/
│   └── index.md
├── day-09/
│   └── index.md
├── day-10/
│   └── index.md
├── day-11/
│   └── index.md
├── day-12/
│   └── index.md
├── day-13/
│   └── index.md
├── day-14/
│   └── index.md
├── day-15/
│   └── index.md
│
├── side-quests/
│   ├── sq1-the-unwinnable-game/
│   │   └── index.md
│   ├── sq2-box-office/
│   │   └── index.md
│   ├── sq3-doctors-orders/
│   │   └── index.md
│   ├── sq4-hand-me-down/
│   │   └── index.md
│   ├── sq5-silent-night/
│   │   └── index.md
│   └── sq6-the-matryoshka/
│       ├── index.md
│       └── linkedin-post.md
│
└── day-16/ to day-24/
    └── index.md
Naming convention: Every daily write-up follows the same folder structure, from day-01 through day-24. Every completed SideQuest has its own independent directory and index.md technical write-up.
🔄 Daily Documentation Workflow
For every new Advent of Cyber challenge:
1. Complete the TryHackMe room.
2. Verify all accepted answers and challenge flags.
3. Create a detailed write-up in day-XX/index.md.
4. Update the corresponding challenge tracker row.
5. Add the day's topics and key learning points.
6. Update the progress percentage and progress bar.
7. Add the daily write-up section.
8. Update the skills and tools sections where relevant.
9. Mark the corresponding goal as completed.
10. Add the new page to sitemap.xml.
11. Publish a LinkedIn post with the learning summary and relevant links.
12. Update the personal portfolio's Cybersecurity Labs section.
🧭 SideQuest Documentation Workflow
For each Cypher Creek SideQuest:
1. Complete the SideQuest and confirm the room reaches 100%.
2. Record the room objective, scope, category, difficulty and points.
3. Document the investigation steps and verified findings.
4. Add commands and outputs that were actually used or independently verified.
5. Keep challenge codes and flags clearly marked as spoilers.
6. Save the write-up under side-quests/<sidequest-slug>/index.md.
7. Add the SideQuest to the separate tracker without changing the 24-day daily progress.
8. Add original screenshots after removing any personal or sensitive information.
9. Update the portfolio and LinkedIn when the write-up is published.
⚠️ Disclaimer
This repository contains personal learning notes, technical explanations, challenge walkthroughs and observations for educational purposes.

All TryHackMe materials, trademarks and intellectual property belong to their respective owners. These notes document my personal learning journey and should be used in accordance with TryHackMe's room rules.

Practical security testing described here is intended for authorised learning environments and systems where permission has been granted.
<p align="center">
  <strong>15 Daily Challenges Completed. 9 More to Go.</strong>
  <br>
  <strong>6 Cypher Creek SideQuests Completed — 100% (390 points).</strong>
  <br>
  Learning cybersecurity one challenge at a time. 🚀
</p>#TryHackMe #AdventOfCyber2026 #CyberSecurity #InfoSec #EthicalHacking #SOC #BlueTeam #DigitalForensics #MemoryForensics #Wireshark #Volatility3 #WindowsSecurity #NetworkSecurity #ContainerSecurity #LearningJourney
