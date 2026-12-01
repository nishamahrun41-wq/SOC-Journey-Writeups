# SOC Fundamentals — Short Notes

A **Security Operations Center (SOC)** continuously monitors, detects, investigates, and responds to cyber threats using **people**, **processes**, and **technology**.

---

## 1. SOC Types & Roles
- **SOC Models:**
  - **In-House:** Internal team and full budget ownership.
  - **Virtual:** Remote analysts without one central office.
  - **Co-Managed:** Internal staff paired with an MSSP.
  - **Command:** Oversees multiple regional SOCs.
- **Pillars:** **People** (trained analysts), **Processes** (playbooks aligned with NIST, PCI, HIPAA), **Technology** (fit-for-purpose security tools).
- **Roles:** **SOC Analyst** (Tiers 1–3 triage & investigation), **Incident Responder** (breach/incident assessment), **Threat Hunter** (proactive threat search), **Security Engineer** (builds & integrates tooling), **SOC Manager** (operations, staffing, strategy).

---

## 2. EDR (Endpoint Detection & Response)
- Monitors endpoint activity in real time with automated response and analysis (e.g., CarbonBlack, SentinelOne, FireEye HX, CrowdStrike).
- Search endpoints or **IOCs** (hashes, IPs, processes) across hosts; inspect browser history, network connections, and process lists; connect live or **isolate** compromised hosts while keeping EDR management access.

---

## 3. SOAR (Security Orchestration, Automation & Response)
- Uses **playbooks**, **orchestration**, and **automation** to standardize workflows, enrich alerts, and cut repetitive manual work across tools.

---

## 4. SIEM (Security Information & Event Management)
- Centralizes real-time logging, correlation rules, and alert triage (**Monitoring**). Analysts take alert ownership and pivot to other tools to validate threats.

---

## 5. Log Management
- Stores, indexes, and searches historical/operational logs (**Log Management**) by IP, port, URL, or event fields alongside EDR data.

---

## 6. Threat Intelligence Feed
- Supplies context and reputation data on known IPs, domains, and hashes (**Threat Intel**) to speed up alert triage.

---

## 7. Core Technical Foundations
- **Operating Systems:** Spot normal vs. anomalous host and process behavior.
- **Networking:** Read traffic, ports, and protocols to trace malicious activity or exfiltration.
- **Malware Analysis:** Inspect suspicious files/behaviors and C2 indicators.

---

## 8. Alert Investigation Workflow
- Monitor alerts -> take ownership -> pivot across **Endpoint Security**, **Log Management**, and **Threat Intel** -> verify scope and close.

---

## 9. Common Analyst Mistakes
- Underusing EDR or delaying host isolation.
- Relying on a single tool (like SIEM alone) without cross-checking logs, endpoints, and threat intel.
- Skipping playbooks or proper documentation.
