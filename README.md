# Inbound Firewall Incident Investigation Using Cortex XSOAR

## Project Overview

This project demonstrates a hands-on SOC Analyst L1 investigation of an inbound firewall alert using **Cortex XSOAR** and **VirusTotal API v3**.

The alert involved multiple blocked inbound connection attempts from a suspicious public IP address. The investigation included reviewing incident details, extracting indicators, performing automated entity enrichment, checking IP reputation using VirusTotal, reviewing the playbook workflow, and documenting the investigation.

**Project Type:** SOC Analyst L1 – Lab Exercise  
**Platform:** Cortex XSOAR  
**Threat Intelligence:** VirusTotal API v3  
**Firewall:** Fortinet Firewall  
**Incident ID:** 9465  
**Incident Severity:** Medium

---

## 1. Incident Overview

The alert was titled:

`10+ Inbound Blocked Connections from 77.239.124.252: Excessive Inbound Blocked Connections`

The detection logic identified 10 or more blocked inbound IPv4 connections from a single public IP address within one minute.

### Incident Details

| Attribute | Details |
|---|---|
| Incident ID | 9465 |
| Alert Type | Splunk Notable Generic |
| Source Brand | SplunkPy |
| Source Instance | SplunkPy_instance_1 |
| Firewall | Fortinet Firewall |
| Source IP | 77.239.124.252 |
| Severity | Medium |
| Playbook | Splunk Generic |
| Investigation Platform | Cortex XSOAR |

### Incident Overview Screenshot

![Incident Overview](screenshots/01-Incident-Overview-and-Closure.png)

---

## 2. Alert Detection Details

The alert description indicated repeated blocked inbound IPv4 connection attempts from the same public IP address within a one-minute window.

The alert was generated based on the configured detection threshold of 10 or more blocked connections.

![Alert Detection Details](screenshots/02-Alert-Detection-Details.png)

---

## 3. Playbook Workflow

The Splunk Generic playbook was used to process the incident.

The workflow included:

- Indicator extraction
- Entity enrichment
- Severity calculation
- Remediation SLA timer
- Incident investigation
- Analyst assignment
- Manual investigation
- Investigation summary generation
- Incident closure

![Playbook Workflow](screenshots/03-Playbook-Workflow.png)

---

## 4. Indicator Extraction

The playbook automatically extracted indicators from the incident.

The main indicator reviewed during this investigation was:

| Indicator Type | Value |
|---|---|
| IP Address | 77.239.124.252 |

Indicator extraction helps identify relevant IP addresses and other observables for further investigation.

![Indicator Extraction](screenshots/04-Indicator-Extraction.png)

---

## 5. Entity Enrichment

The Entity Enrichment - Generic v2 sub-playbook was executed to enrich the extracted indicators.

The enrichment process retrieved available information about the IP address using the configured threat intelligence integration.

The enrichment output included:

- IP address
- Whether the IP belongs to an internal range
- Available VirusTotal reputation information

Entity enrichment helps analysts gather additional context about suspicious indicators without manually searching every source.

![Entity Enrichment](screenshots/05-Entity-Enrichment.png)

---

## 6. VirusTotal IP Reputation Analysis

The source IP address `77.239.124.252` was investigated using VirusTotal API v3.

### VirusTotal Findings

- IP Address: `77.239.124.252`
- Country: United States
- ASN: 198364
- AS Owner: Banatsync Srl
- Detection Result: 5 out of 92 security vendors flagged the IP as malicious in the captured report.
- Community Score: -4

### Crowdsourced Context

VirusTotal displayed historical reports associating this IP address with:

- SSH brute-force activity
- TCP port scanning and network reconnaissance
- Web interaction activity

Several security vendors classified the IP as malicious, phishing-related, or suspicious.

These findings indicate suspicious historical activity associated with the IP. They do not independently prove that the source successfully accessed or compromised the investigated environment.

![VirusTotal IP Analysis](screenshots/06-VirusTotal-IP-Analysis.png)

---

## 7. Severity Calculation

The playbook included a severity calculation step.

The Calculate Severity - Standard sub-playbook evaluated the available incident and indicator information.

The incident severity was set to **Medium**.

Severity calculation helps maintain consistent prioritization of security incidents and supports SOC analysts in deciding which alerts require attention.

![Severity Calculation](screenshots/07-Severity-Calculation.png)

---

## 8. Manual Investigation

The manual investigation task was completed with investigation notes.

The investigation considered:

- The alert description and detection threshold
- The source IP address
- The blocked inbound connection attempts
- VirusTotal reputation results
- Historical suspicious activity associated with the IP

The source Splunk environment that generated the original alert was not accessible during this lab exercise. Therefore, the original firewall events, destination ports, and connection-level details could not be independently verified.

![Manual Investigation](screenshots/08-Manual-Investigation.png)

### Investigation Notes

The alert detected 10 or more blocked inbound connection attempts from source IP `77.239.124.252` within one minute.

VirusTotal reported suspicious and malicious detections for this IP address, including historical SSH brute-force and network scanning activity.

The available evidence supports treating the alert as suspicious and a true positive for this lab exercise. The blocked connection attempts do not establish successful access or compromise.

![Full Investigation Notes](screenshots/08B-Full-Investigation-Notes.png)

---

## 9. Investigation Summary Generation

After the investigation notes were documented, the playbook generated an investigation summary report automatically.

This step demonstrates how SOAR automation can help reduce manual documentation effort.

![Investigation Summary Generation](screenshots/09-Investigation-Summary-Generation.png)

---

## 10. Investigation Summary Report

Cortex XSOAR generated a PDF investigation summary report containing the incident information and available investigation details.

The report was reviewed as part of the lab exercise.

![Investigation Summary Report](screenshots/10-Investigation-Summary-Report.png)

---

## Final Conclusion

This lab exercise provided practical experience investigating an inbound firewall alert using Cortex XSOAR.

The investigation demonstrated how a SOC analyst can:

1. Review an inbound firewall alert.
2. Understand detection logic and blocked connection attempts.
3. Extract indicators automatically.
4. Enrich indicators using threat intelligence integrations.
5. Analyze IP reputation using VirusTotal.
6. Understand automated severity calculation.
7. Document investigation findings.
8. Generate an investigation summary report.

**Final Lab Classification:** True Positive

The alert correctly identified the configured pattern of blocked inbound connection attempts. The source IP had suspicious historical reputation information. However, successful access or compromise was not established by the available lab evidence.

---

## Tools and Technologies

- Cortex XSOAR
- VirusTotal API v3
- Fortinet Firewall
- SplunkPy
- Threat Intelligence
- Incident Response
- Security Operations Center (SOC)

## Disclaimer

This project was performed in a training/lab environment for educational purposes. The investigation was based on the information available in the lab incident and VirusTotal report. No production firewall changes, IP blocking actions, or containment actions are claimed.

