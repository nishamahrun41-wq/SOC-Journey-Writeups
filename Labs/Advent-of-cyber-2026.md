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
