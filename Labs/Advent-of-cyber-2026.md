# TryHackMe Advent of Cyber 2026

**Event:** [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)  
**Scenario:** Everyone in Wareville took a suspiciously generous paid December vacation, leaving McSkidy and you on call while intruders and the GET Bandits cause trouble across the network.  
**Scope Covered:** Introductory Room (**Snow Trail**), **Day 1 to Day 24**  
**Note:** These are my own summaries. Room answers and flags are left out on purpose.

---
## Intro: Snow Trail
* **Focus:** Incident triage, basic forensics, quishing, and IoT exposure.
* **Key steps:** Assess the environment, recover/inspect media and logs, and isolate risky/connected IoT devices.
* **Takeaway:** Read clues carefully before acting; convenience features (QR codes, smart devices) expand the attack surface.

## Day 1: Who's Home?
* **Focus:** Windows local accounts, groups, and Security Event Viewer logs.
* **Key steps:**
  * Audit **Users** and **Administrators** and flag unexpected members of the admin group.
  * Filter **Event ID `4720`** for account creations and **Event ID `4624`** for logons during the off-hours window (check **Logon Type**, e.g., Type 10 / RemoteInteractive).
  * Verify context/alibis, then **disable** suspicious accounts rather than deleting them right away to preserve artifacts.
* **Takeaway:** Correlate `4720` + `4624` against timelines and lock down anomalous/privileged accounts cleanly.

## Day 2: Key Under the Mat
* **Focus:** Password weaknesses, credential attacks, and MFA.
* **Key attacks:** Brute force, dictionary attacks, and credential stuffing (replaying breached creds across reused passwords).
* **Key defenses:** Long random passphrases, unique passwords via a **password manager**, and **MFA**.
* **Takeaway:** Password reuse lets one breach cascade; unique credentials + MFA stop most opportunistic takeovers.

## Day 3: Gone Phishing
* **Focus:** Social engineering, phishing red flags, and email triage in Wareville Mail.
* **Key steps:**
  * Check the actual sender address (not just the display name) and compare the domain letter by letter against the real one (watch for lookalike domains with a missing letter or extra words).
  * Hover over links to inspect true destinations before clicking, and verify unexpected/urgent requests via a second trusted channel.
  * Separate genuine urgent messages from lures relying on urgency, authority, or tempting offers.
* **Takeaway:** Urgency alone doesn't prove malice. Verify the real sender domain, link target, and context.

## Day 4: Home Alone
* **Focus:** Linux CLI basics, system recon, and auditing a forgotten test host.
* **Key steps:**
  * Orient and inspect system state with `pwd`, `ls`, `whoami`, `hostname`, `uptime -p`, `lsb_release -a`, `df -h /`, and `cat notes.txt`.
  * Check active services via `systemctl status` / `systemctl status apache2` and inspect web content under `/var/www/`.
* **Takeaway:** Forgotten/unpatched boxes act as shadow IT, and scripts or secrets left in web directories expose sensitive logic and data.

## Day 5: Open House
* **Focus:** OSINT discovery via exposed web paths and document metadata.
* **Key steps:**
  * Inspect `robots.txt` for disallowed paths and check unlinked directories such as `/archive/`.
  * Download exposed documents (such as the report PDF) and extract metadata using `exiftool` (checking `Author` and other fields for attribution pivots).
* **Takeaway:** Disallowed paths in `robots.txt` still reveal structure, and file metadata often leaks usernames or author details.

## Day 6: hLLM Alone
* **Focus:** How Large Language Models (LLMs) work, hallucinations, and using AI agents for triage and security research.
* **Key steps:**
  * Understand **next-token prediction** and **transformer** context handling, and watch out for **hallucinations** (fluent output that sounds right but is wrong).
  * Test general prompting with the room's AI helper.
  * Use the room's AI agent to analyse the phishing email (catching typosquatting and suspicious links) and narrow down security guidance for the harbour's sensor.
* **Takeaway:** LLMs predict probable text rather than verifying facts. Pair AI assistants with narrow follow-up prompts and manual verification.

## Day 7: Home (Page) Alone
* **Focus:** Web fundamentals (HTML, CSS, JavaScript), DNS resolution, and HTTP requests/responses behind fake pages.
* **Key steps:**
  * Inspect how **HTML** structures content, **CSS** styles layout/colors, and **JavaScript** adds behavior, and spot credential-harvesting forms asking for unexpected passwords.
  * Trace a fake page's URL through a **DNS** lookup and inspect **HTTP** requests/responses (`GET` vs. `POST`, headers like `User-Agent`, and status codes like `200` vs. `404`).
* **Takeaway:** HTTPS encrypts the transport channel, not the trustworthiness of the destination. Always check what a form actually submits and where it goes.

## Day 8: Behind Every Door
* **Focus:** Web directory brute-forcing and exposed configuration files.
* **Key steps:**
  * Run **Gobuster** with a wordlist against the target web app to discover unlinked paths and interpret HTTP status codes (`200` open, `301` redirect, `403` forbidden).
  * Locate leaked files (such as `.env`) to recover credentials for hidden login/admin panels.
* **Takeaway:** Obscurity isn't security. Enforce proper authentication and keep secrets/config files out of public web roots.

## Day 9: One Number Is All It Takes
* **Focus:** Broken access control and Insecure Direct Object References (IDOR).
* **Key steps:**
  * Inspect URL parameters or object identifiers used to fetch records.
  * Test whether modifying an ID exposes another user's account or private data without authorization checks.
* **Takeaway:** Validate session ownership server-side on every request. Never trust client-supplied IDs alone.

## Day 10: Let Myself In
* **Focus:** SQL Injection (SQLi) authentication bypass and secure queries.
* **Key steps:**
  * Identify unsanitized input in login/database queries that alters SQL logic to bypass authentication.
  * Remediate with **parameterized queries / prepared statements**, input validation, and least-privilege DB accounts.
* **Takeaway:** Separate SQL structure from untrusted user input so payloads cannot execute as commands.

## Day 11: Say the Magic Words
* **Focus:** Direct and indirect prompt injection against LLM chatbots.
* **Key steps:**
  * Probe normal behavior and refusals on the room's chatbot, then test how authoritative/administrative framing can override system constraints.
  * Note indirect prompt injection risks when untrusted external text enters the context window.
* **Takeaway:** System prompts aren't hard security boundaries. Pair strict access controls with output filtering and tool isolation.

## Day 12: Last Cookie Standing
* *Write-up pending. I will add my own notes after reviewing this room again.*

## Day 13: Neighbourhood Watch
* **Focus:** SIEM fundamentals: turning raw events into actionable alerts and clean SOC hand-offs.
* **Key steps:**
  * Correlate events across sources to separate normal noise from suspicious activity.
  * Prioritize alerts by severity and context before escalating.
  * Record clear hand-off notes (scope, indicators, affected hosts, next checks).
* **Takeaway:** Good triage is as much about signal-to-noise and documentation as detection rules.

## Day 14: The Pickpocket
* **Focus:** Info-stealer malware, browser credential exposure, and vault defenses.
* **Key steps:**
  * Inspect quarantined/simulated stealer tooling in a safe lab context without executing untrusted binaries in production.
  * Understand why locally saved browser passwords remain exposed to code running in the same user context.
  * Contrast browser storage with a dedicated encrypted password manager vault protected by a master secret not stored on the machine, plus MFA.
* **Takeaway:** Avoid cracked/untrusted installers, prefer dedicated password vaults over browser autofill for sensitive accounts, and enforce MFA.

## Day 15: Who Turned Out the Lights?
* **Focus:** Network forensics and packet analysis (Wireshark) during a blackout investigation.
* **Key steps:**
  * Filter capture traffic to isolate anomalous sessions, protocols, or control actions.
  * Pivot across timestamps and endpoints to reconstruct who/what triggered the outage.
* **Takeaway:** Packet captures verify what actually crossed the wire when host logs are incomplete or contested.

## Day 16: Footprints in the Snow
* **Focus:** SSH authentication and investigating brute-force attacks in Linux authentication logs.
* **Key steps:**
  * Audit user identity and group membership (such as `id` and log-reading permissions) before inspecting auth records.
  * Filter authentication logs to separate failed attempts from successful logins and identify the attacking source IP.
  * Cross-reference targeted usernames against real system accounts and establish when initial compromise occurred.
* **Takeaway:** Built-in terminal log triage plus key-based SSH authentication and strong access controls quickly expose credential-guessing campaigns.

## Day 17: Unwrap the Evidence
* **Focus:** Digital forensics on an extensionless/damaged artifact containing embedded data and metadata.
* **Key steps:**
  * Work on a copy of the evidence file and inspect headers/bytes (`file`, `xxd`, `hexedit`) to restore damaged signatures.
  * Extract metadata (`exiftool`) and scan for embedded archives or hidden notes (`binwalk`, `strings`, `unzip`).
  * Document C2 indicators and lockout context from the recovered note without altering original artifacts.
* **Takeaway:** Parser warnings and embedded-file checks often uncover the real payload behind an innocent-looking image or dump.

## Day 18: Homemade
* **Focus:** Investigating Living-off-the-Land (LotL) activity and abuse of native binaries.
* **Key steps:**
  * Review command-line and process context to spot legitimate system utilities used for staging, discovery, or execution.
  * Correlate execution chains with parent processes and user context rather than relying on file hashes alone.
* **Takeaway:** LotL techniques blend into normal admin tooling. Behavioral baselines and telemetry context are essential for detection.

## Day 19: Battle Plan
* **Focus:** Authorized security testing discipline: scope, written permission, stop conditions, and safe proof.
* **Key steps:**
  * Verify the signed brief (goal, in-scope vs. out-of-scope assets, permitted routes, and stop conditions) before acting.
  * Keep tests strictly bounded to approved targets and reversible proof windows, restoring state afterward.
  * Report only what evidence supports and refuse out-of-scope pivots even when opportunities appear.
* **Takeaway:** Authorization, scope adherence, and safe remediation separate ethical testing from unauthorized intrusion.

## Day 20: Casing the Joint
* **Focus:** Network reconnaissance, service enumeration, UDP scanning, and port knocking.
* **Key steps:**
  * Run default and full TCP scans (`nmap -p-`) so services on non-standard ports are not missed.
  * Identify versions and grab banners (`-sV`, `nc`) to check for exposed software risks.
  * Scan UDP services (`-sU`) and follow the port-knocking sequence to unlock the gated control channel.
* **Takeaway:** Full-port coverage and UDP/banner checks uncover hidden control paths that default scans overlook.

## Day 21: Top of the Stairs
* **Focus:** Linux privilege escalation enumeration and auditing vulnerable `sudo` versions (CVE-2025-32463).
* **Key steps:**
  * Check installed `sudo` build/version details and local privilege boundaries before attempting escalation.
  * Validate the affected exposure in a lab environment and document the steps.
* **Takeaway:** Timely OS/package patching and least-privilege `sudoers` rules prevent trivial local-to-root pivots.

## Day 22: Booby-Trapped Invite
* **Focus:** Indirect prompt injection and data exfiltration risks in LLM-connected calendar agents.
* **Key steps:**
  * Inspect how untrusted external text (such as calendar invites) enters the model's context window.
  * Test agent tool boundaries to see how instructions can steer outputs or leak live location/schedule data.
* **Takeaway:** Treat external content as untrusted data, enforce strict tool confirmations, and minimize sensitive context in agents.

## Day 23: IAM Home Alone
* **Focus:** Cloud identity and access management (AWS IAM) privilege chaining and over-permissive roles.
* **Key steps:**
  * Map effective permissions from a temporary identity to discover trust relationships and assumable roles.
  * Trace how chained role assumptions reach sensitive control-plane resources.
* **Takeaway:** Least-privilege policies, tight trust conditions, and IAM access reviews stop lateral escalation in cloud accounts.

## Day 24: Merry Christmas, Ya Filthy Animal
* **Focus:** End-of-event recap across all four weeks of Wareville challenges in an interactive finale.
* **Key steps:**
  * Review core concepts from phishing, OSINT, web/network forensics, AI security, cloud IAM, and Linux escalation.
  * Complete each recap round to lock down escape routes and wrap up the incident timeline.
* **Takeaway:** Consistent note-taking across every phase makes cross-domain incident response much faster.
