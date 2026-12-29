# TryHackMe Advent of Cyber 2026 

**Event:** [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)  
**Scenario:** Everyone in Wareville took a suspiciously generous paid December vacation, leaving McSkidy and you on call while intruders and the GET Bandits cause trouble across the network.  
**Scope Covered:** Introductory Room (**Snow Trail**), **Day 1 to Day 24**

---
## Intro: Snow Trail
* **Focus:** Incident triage, basic forensics, quishing, and IoT exposure.
* **Key steps:** Assess the environment, recover/inspect media and logs, and isolate risky/connected IoT devices.
* **Takeaway:** Read clues carefully before acting; convenience features (QR codes, smart devices) expand the attack surface.

## Day 1: Who's Home?
* **Focus:** Windows local accounts, groups, and Security Event Viewer logs.
* **Key steps:**
  * Audit **Users** and **Administrators** (flag unexpected admin members like `betti_user`).
  * Filter **Event ID `4720`** for account creations and **Event ID `4624`** for logons during the **30 Nov 18:00 – 1 Dec 08:00** off-hours window (check **Logon Type**, e.g., Type 10 / RemoteInteractive).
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
  * Check the actual sender address (not just the display name) and compare domains letter-by-letter against `wareville.thm` (watch for lookalikes like `warevile.thm` or added words).
  * Hover over links to inspect true destinations before clicking, and verify unexpected/urgent requests via a second trusted channel.
  * Separate genuine urgent messages from lures relying on urgency, authority, or tempting offers (like the "December off" email).
* **Takeaway:** Urgency alone doesn't prove malice—verify the real sender domain, link target, and context.

## Day 4: Home Alone
* **Focus:** Linux CLI basics, system recon, and auditing a forgotten test host (`ECTO1-WEB`).
* **Key steps:**
  * Orient and inspect system state with `pwd`, `ls`, `whoami`, `hostname`, `uptime -p`, `lsb_release -a`, `df -h /`, and `cat notes.txt`.
  * Check active services via `systemctl status` / `systemctl status apache2` and inspect web content under `/var/www/` (including `ecto1/call-ecto1.sh`).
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
  * Test general prompting with **ELF** ("one token at a time").
  * Use **AIDE** to analyze the phishing email (catching typosquatting like `warevile.thm` and suspicious links like `https://tbfc-holiday-2026.thm/confirm`) and narrow down security guidance for **Wareville Harbour** and its lighthouse sensor (`DHT-058M`).
* **Takeaway:** LLMs predict probable text rather than verifying facts—pair AI assistants with narrow follow-up prompts and manual verification.

## Day 7: Home (Page) Alone
* **Focus:** Web fundamentals (HTML, CSS, JavaScript), DNS resolution, and HTTP requests/responses behind fake pages.
* **Key steps:**
  * Inspect how **HTML** structures content, **CSS** styles layout/colors (such as `#fdf6e3`), and **JavaScript** adds behavior—and spot credential-harvesting forms asking for unexpected passwords.
  * Trace a URL (`https://tbfc-holiday-2026.thm/confirm`) through **DNS** lookup (`10.10.87.42`) and inspect **HTTP** requests/responses (`GET` vs. `POST`, headers like `User-Agent: Mozilla/5.0`, and status codes like `200` vs. `404`).
* **Takeaway:** HTTPS encrypts the transport channel, not the trustworthiness of the destination—always check what a form actually submits and where it goes.

## Day 8: Behind Every Door
* **Focus:** Web directory brute-forcing and exposed configuration files.
* **Key steps:**
  * Run **Gobuster** with a wordlist against the target web app to discover unlinked paths and interpret HTTP status codes (`200` open, `301` redirect, `403` forbidden).
  * Locate leaked files (such as `.env`) to recover credentials for hidden login/admin panels.
* **Takeaway:** Obscurity isn't security—enforce proper authentication and keep secrets/config files out of public web roots.

## Day 9: One Number Is All It Takes
* **Focus:** Broken access control and Insecure Direct Object References (IDOR).
* **Key steps:**
  * Inspect URL parameters or object identifiers used to fetch records.
  * Test whether modifying an ID exposes another user's account or private data without authorization checks.
* **Takeaway:** Validate session ownership server-side on every request—never trust client-supplied IDs alone.

## Day 10: Let Myself In
* **Focus:** SQL Injection (SQLi) authentication bypass and secure queries.
* **Key steps:**
  * Identify unsanitized input in login/database queries that alters SQL logic to bypass authentication.
  * Remediate with **parameterized queries / prepared statements**, input validation, and least-privilege DB accounts.
* **Takeaway:** Separate SQL structure from untrusted user input so payloads cannot execute as commands.

## Day 11: Say the Magic Words
* **Focus:** Direct and indirect prompt injection against LLM chatbots.
* **Key steps:**
  * Probe normal behavior and refusals on **WarevilleBot**, then test how authoritative/administrative framing can override system constraints.
  * Note indirect prompt injection risks when untrusted external text enters the context window.
* **Takeaway:** System prompts aren't hard security boundaries—pair strict access controls with output filtering and tool isolation.

## Day 12: Last Cookie Standing
* **Focus:** Continuation of the Wareville incident response arc (check the official room card for the exact module title).
* **Key steps:**
  * Review room objectives, inspect the provided telemetry/artifacts, and document containment actions without altering evidence.
* **Takeaway:** Keep notes structured so later days build cleanly on earlier timelines.

## Day 13: Neighbourhood Watch
* **Focus:** SIEM fundamentals—turning raw events into actionable alerts and clean SOC hand-offs.
* **Key steps:**
  * Correlate events across sources to separate normal noise from suspicious activity.
  * Prioritize alerts by severity and context before escalating.
  * Record clear hand-off notes (scope, indicators, affected hosts, next checks).
* **Takeaway:** Good triage is as much about signal-to-noise and documentation as detection rules.

## Day 14: The Pickpocket
* **Focus:** Info-stealer malware, browser credential exposure, and vault defenses.
* **Key steps:**
  * Inspect quarantined/simulated stealer tooling in a safe lab context without executing untrusted binaries in production.
  * Understand why locally saved browser passwords remain exposed to code running in the same user context (key material is accessible on-host for autofill).
  * Contrast browser storage with a dedicated encrypted password manager vault protected by a master secret not stored on the machine, plus MFA.
* **Takeaway:** Avoid cracked/untrusted installers, prefer dedicated password vaults over browser autofill for sensitive accounts, and enforce MFA.

## Day 15: Who Turned Out the Lights?
* **Focus:** Network forensics and packet analysis (Wireshark) during a blackout investigation.
* **Key steps:**
  * Filter capture traffic to isolate anomalous sessions, protocols, or control actions.
  * Pivot across timestamps and endpoints to reconstruct who/what triggered the outage.
* **Takeaway:** Packet captures verify what actually crossed the wire when host logs are incomplete or contested.tested.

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
* **Takeaway:** LotL techniques blend into normal admin tooling—behavioral baselines and telemetry context are essential for detection.

## Day 19: Battle Plan
* **Focus:** Authorized security testing discipline—scope, written permission, stop conditions, and safe proof.
* **Key steps:**
  * Verify the signed brief (goal, in-scope vs. out-of-scope assets, permitted routes, and stop conditions) before acting.
  * Keep tests strictly bounded to approved targets and reversible proof windows, restoring state afterward.
  * Report only what evidence supports and refuse out-of-scope pivots even when opportunities appear.
* **Takeaway:** Authorization, scope adherence, and safe remediation separate ethical testing from unauthorized intrusion.
