# 🛡️ Threat Hunting & Critical Alert Triage with Wazuh SIEM

> 🇧🇷 **Versão em Português:** [README.md](README.md)

## 📋 Overview
This project documents a hands-on **Threat Hunting** and **SOC Tier 1 Incident Triage** investigation conducted in the simulated corporate environment of **CorpBrasil S.A.** using **Wazuh SIEM**.

The objective of the investigation was to identify, classify, and prioritize maximum-severity events (**Level 15**) across the infrastructure by correlating raw log evidence, Threat Intelligence integrations (VirusTotal), and defining immediate containment actions.

---

## 🔍 Investigation Methodology
1. **Event Access:** Navigated to `Threat Intelligence > Threat Hunting > Events`.
2. **Severity Prioritization:** Removed the default `timestamp` sorting and applied descending order on `rule.level` to bring critical threats to the top of the queue.
3. **Artifact Inspection:** Examined key alert fields (`rule.id`, `rule.description`, `rule.groups`, `agent.name`, and `full_log`) for each high-severity event.

---

## 🚨 Critical Alerts Identified (Level 15)

| # | Host (`agent.name`) | Rule (`rule.id`) | Level | Identified Threat | Groups (`rule.groups`) |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **1** | `CORP-WEB-01` | `87105` | **15** | `Linux.Rootkit.Umbreon` Rootkit | `virustotal`, `malware`, `syscheck` |
| **2** | `CORP-WS-JSILVA` | `8000` | **15** | Active Mass File Encryption (Ransomware) | `ransomware`, `malware` |
| **3** | `CORP-WS-JSILVA` | `87105` | **15** | `WannaCry` Binary (`invoice.exe`) | `virustotal`, `malware`, `syscheck` |

---

## 🔬 Detailed Analysis & Tier 1 Response Playbook

### 1. Web Server Rootkit Compromise (`CORP-WEB-01`)
* **Rule:** `87105` (Level 15)
* **Evidence (`full_log`):** `VirusTotal: 58/65 engines detected '/tmp/cache/libssl.so.1' as Linux.Rootkit.Umbreon`
* **Diagnosis:** A malicious binary disguised as a legitimate SSL library (`libssl.so.1`) was detected inside the `/tmp/cache/` temporary directory. It was flagged as the *Umbreon* rootkit, designed to hide processes and network connections while maintaining stealthy privileged persistence on the Linux web server.
* **First Action (Tier 1):** Immediately isolate `CORP-WEB-01` from the network to sever any Command & Control (C2) communication and escalate the incident to Tier 2 / CSIRT for forensic investigation.

### 2. Active Ransomware Execution (`CORP-WS-JSILVA`)
* **Rule:** `8000` (Level 15)
* **Evidence (`full_log`):** `MALWARE ALERT: Ransomware behavior detected: mass file encryption in progress — Agent: CORP-WS-JSILVA`
* **Diagnosis:** The Wazuh agent detected rapid, high-volume file modification and encryption on user `joao.silva`'s workstation, indicating active impact (MITRE ATT&CK: *Impact — Data Encrypted for Impact [T1486]*).
* **First Action (Tier 1):** Immediately disconnect `CORP-WS-JSILVA` from the network (host isolation via EDR/firewall or physical disconnection) to prevent network share encryption and notify the Incident Response team.

### 3. WannaCry Infection Vector (`CORP-WS-JSILVA`)
* **Rule:** `87105` (Level 15)
* **Evidence (`full_log`):** `VirusTotal: 65/71 engines detected 'C:\Users\joao.silva\Downloads\invoice.exe' as WannaCry Ransomware`
* **Diagnosis:** Directly correlated with Alert #2. The user downloaded a fake invoice (`invoice.exe`) into the `Downloads` folder—a classic *phishing* delivery vector—confirmed by 65 AV engines as **WannaCry** ransomware, known for its automated SMB worm-like lateral propagation capabilities.
* **First Action (Tier 1):** Keep the endpoint isolated, perform retroactive threat hunting across the environment for the `invoice.exe` hash/filename, and escalate for full containment and eradication.

---

## ⚖️ Prioritization Decision & Business Impact Analysis

Faced with simultaneous maximum-severity alerts, the **immediate containment order was prioritized as follows:**

1. **Priority 1 — `CORP-WS-JSILVA` (Alerts #2 & #3 — WannaCry Ransomware):**
   * **Why?** Although it is an end-user workstation, the attack is **actively destroying data in real time** and involves a worm-capable ransomware that can automatically spread across the internal network. Every second of delay increases the risk of business disruption for **CorpBrasil S.A.** and lateral spread to shared drives and servers.
2. **Priority 2 (Immediately Following) — `CORP-WEB-01` (Alert #1 — Umbreon Rootkit):**
   * **Why?** While `CORP-WEB-01` is a critical infrastructure server, the rootkit operates stealthily for persistence and espionage. Immediately after containing the active ransomware spread, the web server must be isolated for memory preservation and forensic analysis.

---

## 🛠️ Technical Skills Demonstrated
* Alert triage and severity prioritization in **Wazuh SIEM**.
* Raw log analysis (`full_log`) and multi-alert event correlation.
* Indicator of Compromise (IoC) enrichment via **VirusTotal**.
* Adversary behavior mapping with **MITRE ATT&CK**.
* Incident prioritization under pressure and **Tier 1 Containment Playbook** execution.
