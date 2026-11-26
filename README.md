# 🛡️ BrightLeaf Organics — Cybersecurity Capstone Assessment

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-00D4FF?style=for-the-badge)
![Assessment](https://img.shields.io/badge/Project-Security_Assessment-red?style=for-the-badge)
![Tools](https://img.shields.io/badge/Tools-Nmap%20%7C%20Autopsy%20%7C%20Linux-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📌 Project Overview

This repository contains the final capstone project completed as part of a cybersecurity internship at **Tekloomy**.

The project focuses on conducting a security assessment and investigating a simulated cybersecurity incident involving **BrightLeaf Organics**. The assessment combines network reconnaissance, authentication log analysis, digital forensic investigation, risk assessment, incident reconstruction, and security recommendations.

The objective was to identify potential security weaknesses, analyze available evidence, understand the possible attack progression, and recommend practical measures to improve the organization's security posture.

---

## 🎯 Objectives

- Identify potential network security weaknesses.
- Analyze authentication logs for suspicious activity.
- Investigate possible unauthorized access and persistence.
- Perform digital forensic analysis of provided evidence.
- Recover deleted artifacts where possible.
- Reconstruct the possible incident timeline.
- Evaluate organizational cybersecurity risks.
- Develop prioritized remediation recommendations.
- Prepare a professional security assessment report and presentation.

---

## 🔍 Assessment Scope

The capstone assessment was based on the evidence and tasks provided during the internship.

| Assessment Area | Description |
|---|---|
| Network Reconnaissance | Identification of open ports, exposed services, and potential weaknesses |
| Authentication Analysis | Investigation of SSH login failures and suspicious authentication activity |
| Incident Investigation | Analysis of suspicious account creation and possible persistence |
| Digital Forensics | Evidence integrity verification and deleted-file recovery |
| Risk Assessment | Review and prioritization of organizational cybersecurity risks |
| Incident Reconstruction | Development of an evidence-based incident timeline |
| Remediation | Development of security improvement recommendations |

---

## 🛠️ Tools & Technologies

### Network Reconnaissance
- **Nmap** — Network discovery and service enumeration
- **Linux / Kali Linux** — Security assessment environment

### Log Analysis
- **Linux Authentication Logs (`auth.log`)**
- SSH authentication event analysis
- Sudo activity investigation

### Digital Forensics
- **Autopsy** — Digital forensic analysis
- **SHA-256** — Evidence integrity verification
- Filesystem analysis
- Deleted-file recovery

### Risk Assessment
- Risk register analysis
- Likelihood × Impact scoring
- Risk prioritization
- Security remediation planning

---

## 📂 Project Investigation

### Day 12 — Network Reconnaissance

Network reconnaissance was performed against a provided laboratory environment to identify exposed services and potential security weaknesses.

#### Key Observations

- Multiple open TCP ports
- FTP service with anonymous access
- Legacy SSH service
- Telnet service
- HTTP service running an older Apache version
- SMB/Samba services
- Disabled SMB signing
- Legacy SSL support
- Exposed root shell service
- Additional legacy network services

#### Security Implications

The findings highlighted risks associated with:

- Excessive attack surface
- Insecure services
- Legacy software
- Weak service configurations
- Unnecessary exposed ports
- Potential unauthorized access

> **Environment limitation:** The Day 12 scan was conducted against a Metasploitable laboratory system. The results should not be interpreted as confirmed vulnerabilities within BrightLeaf Organics' production infrastructure.

---

### Day 15 — Authentication Log Investigation

Authentication logs were analyzed to identify suspicious login activity.

#### Key Observations

- Approximately **60 failed SSH login attempts**
- Attempts originating from the same source address
- Targeting the `admin` account
- A subsequent successful login
- Suspicious sudo activity following authentication
- Creation of a new account named `svc_update`
- Password-setting activity associated with the new account

#### Potential Security Implications

The observed activity is consistent with:

- Brute-force authentication attempts
- Possible unauthorized account access
- Privilege-related activity
- Possible persistence through account creation

The newly created `svc_update` account was considered suspicious and required further investigation.

---

### Day 17 — Digital Forensic Investigation

A forensic investigation was conducted on the provided evidence image.

#### Investigation Process

1. Verified evidence integrity using SHA-256 hashing.
2. Examined the evidence using Autopsy.
3. Identified the filesystem.
4. Analyzed available and deleted files.
5. Recovered a deleted artifact.
6. Examined the contents of the recovered artifact.
7. Documented relevant forensic observations.

#### Key Findings

- Filesystem identified as FAT12.
- Deleted-file recovery was performed.
- A deleted artifact displayed as `_ECRET.TXT` was recovered.
- The recovered artifact contained information referring to:
  - An individual identified in the artifact
  - A possible data-staging time
  - A possible upload destination
  - The `svc_update` account

#### Forensic Significance

The recovered artifact contained information consistent with possible data staging and exfiltration activity.

However, artifact contents alone do not independently establish that data was successfully transferred outside the organization.

---

### Day 18 — Risk Register Analysis

The provided risk register was reviewed to identify and prioritize cybersecurity risks.

Risk scoring methodology:

**Risk Score = Likelihood × Impact**

Both likelihood and impact were scored on a scale of 1–5.

| Risk | Likelihood | Impact | Score | Priority |
|---|---:|---:|---:|---|
| Weak/Reused Passwords | 4 | 5 | 20 | 🔴 Critical |
| SSH/VPN Without MFA | 4 | 5 | 20 | 🔴 Critical |
| Phishing/Social Engineering | 5 | 4 | 20 | 🔴 Critical |
| Unpatched Software | 4 | 4 | 16 | 🔴 Critical |
| No Offline Backup | 3 | 5 | 15 | 🔴 Critical |
| No Breach Reporting Plan | 3 | 5 | 15 | 🔴 Critical |
| Inactive Accounts Enabled | 3 | 4 | 12 | 🟠 High |

---

## 🧩 Incident Reconstruction

Based on the available evidence and the incident narrative provided in the capstone brief, the possible sequence of events was reconstructed.

```text
Network Reconnaissance
        │
        ▼
Identification of Potential Weaknesses
        │
        ▼
Repeated SSH Authentication Failures
        │
        ▼
Successful Login Observed
        │
        ▼
Suspicious Sudo Activity
        │
        ▼
Creation of svc_update Account
        │
        ▼
Possible Persistence
        │
        ▼
Deleted Artifact Recovery
        │
        ▼
Information Consistent with Data Staging
and Possible Exfiltration
```

### Incident Summary

The available authentication logs showed repeated failed SSH login attempts followed by a successful login and suspicious account creation activity.

The forensic investigation recovered a deleted artifact containing information consistent with possible data staging and exfiltration.

The capstone brief also reports a ransomware incident during Day 16. However, the Day 16 ransomware evidence was not provided to the team, and therefore the ransomware activity could not be independently verified.

---

## 🚨 Key Security Findings

| Finding | Severity | Description |
|---|---|---|
| Weak Authentication | Critical | Repeated SSH login failures and successful authentication observed |
| Suspicious Account Creation | Critical | New account `svc_update` created following suspicious activity |
| Exposed Legacy Services | High | Lab environment contained multiple legacy and potentially insecure services |
| Excessive Attack Surface | High | Numerous services exposed in the test environment |
| Possible Data Staging | High | Recovered artifact contained information consistent with staging activity |
| Backup Resilience Risk | Critical | Risk register identified lack of offline backups |
| Lack of MFA | Critical | Authentication without MFA identified as a major organizational risk |
| Incident Response Gap | Critical | Risk register identified absence of a formal breach-reporting plan |

---

## 🛡️ Recommendations

### 1. Identity & Authentication Security

- Implement Multi-Factor Authentication (MFA).
- Enforce strong password policies.
- Prevent password reuse.
- Restrict administrative access.
- Disable unauthorized accounts.
- Review privileged accounts regularly.
- Prefer secure authentication mechanisms such as SSH keys where appropriate.

### 2. Network Security

- Disable unnecessary services.
- Restrict exposed ports.
- Implement network segmentation.
- Restrict remote administrative access.
- Remove insecure protocols.
- Harden SMB and other network services.
- Regularly perform authorized vulnerability assessments.

### 3. Patch Management

- Maintain an updated asset inventory.
- Establish a regular patching schedule.
- Prioritize critical vulnerabilities.
- Remove unsupported software.
- Verify patch installation.

### 4. Monitoring & Detection

- Centralize authentication logs.
- Monitor repeated failed logins.
- Detect suspicious account creation.
- Monitor privileged account activity.
- Alert on abnormal authentication patterns.
- Maintain appropriate log retention.

### 5. Backup & Recovery

- Implement the 3-2-1 backup strategy.
- Maintain offline or immutable backups.
- Regularly test restoration procedures.
- Document recovery objectives.
- Protect backup infrastructure from unauthorized access.

### 6. Incident Response

Establish a formal incident response process covering:

- Preparation
- Detection and analysis
- Containment
- Eradication
- Recovery
- Post-incident review

---

## 📊 Risk Prioritization

The highest-priority risks identified in the risk register were:

| Priority | Risk | Score |
|---|---|---:|
| 🔴 Critical | Weak or reused passwords | 20/25 |
| 🔴 Critical | Authentication without MFA | 20/25 |
| 🔴 Critical | Phishing and social engineering | 20/25 |
| 🔴 Critical | Unpatched software | 16/25 |
| 🔴 Critical | No offline backup | 15/25 |
| 🔴 Critical | No breach-reporting plan | 15/25 |

These risks should be addressed through a combination of technical controls, operational processes, and employee awareness.

---

## 📑 Deliverables

This capstone project includes:

- 📄 Security Assessment Report
- 📊 Security Assessment Presentation
- 🔍 Network Reconnaissance Findings
- 📝 Authentication Log Investigation
- 🕵️ Digital Forensic Investigation
- 📋 Risk Register Analysis
- 🧩 Incident Reconstruction
- 🛡️ Security Recommendations

---

## ⚠️ Evidence Limitations

This assessment was conducted using the materials provided during the internship.

- The Day 12 network scan targeted a laboratory system, not confirmed BrightLeaf production infrastructure.
- The Day 15 authentication logs represent the provided training evidence.
- The Day 17 recovered artifact provides evidence of its contents, but not independent proof that exfiltration was completed.
- The Day 16 ransomware evidence was not provided.
- The ransomware family, affected systems, encryption details, and recovery status could not be independently verified.
- The source IP address present in the training evidence is from a documentation IP range and cannot establish real-world attribution.

These limitations were considered throughout the report to avoid unsupported conclusions.

---

## 🧠 Skills Demonstrated

- Network reconnaissance
- Service enumeration
- Security assessment
- Linux security
- Authentication log analysis
- SSH investigation
- Suspicious activity analysis
- Digital forensics
- SHA-256 integrity verification
- Deleted-file recovery
- Autopsy
- Risk assessment
- Risk prioritization
- Incident reconstruction
- Security documentation
- Remediation planning
- Evidence-based reporting

---

## 📈 Project Outcome

This capstone demonstrated the importance of combining technical security investigation with organizational risk management.

By analyzing network reconnaissance results, authentication logs, forensic artifacts, and risk register data, the assessment developed an evidence-based understanding of potential security weaknesses and suspicious activity.

The project also emphasized the importance of documenting evidence limitations, distinguishing verified findings from reported incidents, and avoiding unsupported attribution or conclusions.

---

## 👨‍💻 Author

**Harsh Arya**

Cybersecurity & Ethical Hacking Intern

Interested in:

- Cybersecurity
- Digital Forensics
- SOC Operations
- Threat Detection
- Vulnerability Assessment
- Security Engineering

---

## ⚖️ Disclaimer

This project was conducted as part of a cybersecurity internship and educational capstone exercise.

All security testing and analysis were performed using provided evidence and authorized laboratory environments. The findings should not be interpreted as confirmation of vulnerabilities or incidents within real-world production infrastructure unless independently validated.

---

⭐ If you find this project interesting, feel free to explore the documentation and investigation methodology.
