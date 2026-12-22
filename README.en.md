# 🛡️ Threat Hunting & Critical Alert Triage with Wazuh SIEM

> 🇧🇷 **Versão em Português disponível:** [README.md](README.md)

## 📋 Overview
This project documents a hands-on **Threat Hunting** and **Tier 1 Incident Triage** investigation conducted in the simulated enterprise environment of **CorpBrasil S.A.** using **Wazuh SIEM** integrated with **VirusTotal**.

The objective was to identify, classify, and prioritize maximum-severity events (**Level 15**) in the monitoring queue, correlate raw logs (`full_log`) and Indicators of Compromise (IoCs), and define immediate containment actions.

---

## 🔍 Investigation Methodology
1. **Event Access:** Navigated to `Threat Intelligence > Threat Hunting > Events`.
2. **Severity Prioritization:** Removed default `timestamp` sorting and applied descending sorting on `rule.level` to surface critical threats at the top of the queue.
3. **Artifact Inspection:** Analyzed `rule.id`, `rule.description`, `rule.groups`, `agent.name`, and `full_log` fields for each alert.

![Critical Alerts Sorted by Rule Level in Wazuh](images/01-wazuh-critical-alerts-sorted.png)

---

## 🚨 Critical Alerts Identified (Level 15)

| # | Host (`agent.name`) | Rule (`rule.id`) | Level | Threat Identified | Groups (`rule.groups`) |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **1** | `CORP-WEB-01` | `87105` | **15** | `Linux.Rootkit.Umbreon` Rootkit | `virustotal`, `malware`, `syscheck` |
| **2** | `CORP-WS-JSILVA` | `8000` | **15** | Mass file encryption (Active Ransomware) | `ransomware`, `malware` |
| **3** | `CORP-WS-JSILVA` | `87105` | **15** | `WannaCry` Binary (`invoice.exe`) | `virustotal`, `malware`, `syscheck` |

---

## 🔬 Detailed Analysis & Tier 1 Response Playbook

### 1. Rootkit Compromise on Web Server (`CORP-WEB-01`)
* **Rule:** `87105` (Level 15)
* **Evidence (`full_log`):** `VirusTotal: 58/65 engines detected '/tmp/cache/libssl.so.1' as Linux.Rootkit.Umbreon`
* **Diagnosis:** A malicious binary disguised as a legitimate SSL library (`libssl.so.1`) was detected inside the temporary `/tmp/cache/` directory. It was identified as the *Umbreon* rootkit, designed to hide processes and network connections while maintaining privileged persistence on Linux systems.
* **First Action (Tier 1):** Immediately isolate `CORP-WEB-01` from the network to sever any Command & Control (C2) channel and escalate the incident to Tier 2 / CSIRT.

![Umbreon Rootkit Details on CORP-WEB-01](images/02-corp-web-01-umbreon-rootkit.png)

### 2. Active Ransomware Execution (`CORP-WS-JSILVA`)
* **Rule:** `8000` (Level 15)
* **Evidence (`full_log`):** `MALWARE ALERT: Ransomware behavior detected: mass file encryption in progress — Agent: CORP-WS-JSILVA`
* **Diagnosis:** The Wazuh agent detected rapid, high-volume file modification and encryption on user `joao.silva`'s workstation, indicating active impact (MITRE ATT&CK: *Impact — Data Encrypted for Impact [T1486]*).
* **First Action (Tier 1):** Immediately disconnect `CORP-WS-JSILVA` from the network (via EDR/firewall host isolation or physical disconnection) to prevent network share encryption and notify the Incident Response team.

### 3. WannaCry Infection Vector (`CORP-WS-JSILVA`)
* **Rule:** `87105` (Level 15)
* **Evidence (`full_log`):** `VirusTotal: 65/71 engines detected 'C:\Users\joao.silva\Downloads\invoice.exe' as WannaCry Ransomware`
* **Diagnosis:** Directly correlated with Alert 2. The user downloaded a fake invoice executable (`invoice.exe`) into the `Downloads` folder — a classic *phishing* delivery vector — flagged by 65 antivirus engines as **WannaCry** ransomware, known for automated lateral movement (*worm* behavior) via SMB.
* **First Action (Tier 1):** Keep the host isolated, perform retroactive threat hunting across the environment for `invoice.exe` / file hashes, and escalate for containment and eradication.

![WannaCry Ransomware Details on CORP-WS-JSILVA](images/03-corp-ws-jsilva-wannacry-ransomware.png)

---

## ⚖️ Prioritization Decision & Business Impact Analysis

When facing multiple concurrent Level 15 alerts, the **containment priority order was defined as follows:**

1. **Priority 1 — `CORP-WS-JSILVA` (Alerts 2 & 3 — WannaCry Ransomware):**
   * **Why?** Although it is an end-user workstation, the attack is **actively destroying data in real time** and involves malware capable of automated worm propagation across the internal network. Every second of delay increases the risk of operational downtime for **CorpBrasil S.A.** and lateral spread to file shares and critical servers.
2. **Priority 2 (Immediately Following) — `CORP-WEB-01` (Alert 1 — Umbreon Rootkit):**
   * **Why?** While the web server is a high-value infrastructure asset, the rootkit operates stealthily for persistence and espionage. Immediately after containing the active ransomware spread, `CORP-WEB-01` must be isolated for volatile memory preservation and forensic investigation.

---

## 🛠️ Technical Skills Demonstrated
* Alert triage and severity prioritization in **Wazuh SIEM**.
* Raw log analysis (`full_log`) and multi-event correlation.
* Indicator of Compromise (IoC) enrichment via **VirusTotal**.
* Threat mapping using the **MITRE ATT&CK** framework.
* High-pressure decision-making and **Tier 1 Containment Playbook** execution.
