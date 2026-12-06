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

## Day 4: /home Alone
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
