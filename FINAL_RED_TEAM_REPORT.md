# FINAL_RED_TEAM_REPORT.md

# Red Team Engagement Report

## Executive Summary

This project simulated a complete red team engagement using the MITRE ATT&CK Framework within a controlled VMware lab environment. Multiple attack techniques were executed across the cyber attack lifecycle including Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Lateral Movement, Collection, and Exfiltration.

The objective was to understand attacker behavior, validate defensive controls, and identify opportunities for detection and mitigation.

---

# Lab Environment

## Virtualization Platform

* VMware Workstation

## Systems Used

* Kali Linux (Attacker)
* Windows 10/11 (Victim)

## Tools Used

* Atomic Red Team
* PowerShell
* Windows Command Prompt
* VMware Workstation

---

# Adversary Profile

## Selected Threat Group

APT29 (Cozy Bear)

### Characteristics

* Uses phishing for initial access
* Relies heavily on PowerShell
* Uses valid accounts and persistence mechanisms
* Performs credential theft and data collection
* Employs stealth and defense evasion techniques

---

# Attack Narrative

## Phase 1 – Lab Setup

Configured attacker and victim virtual machines and verified network connectivity.

## Phase 2 – Initial Access & Execution

Simulated phishing, PowerShell execution, valid account usage, and user execution.

## Phase 3 – Persistence & Privilege Escalation

Established persistence using registry autoruns, scheduled tasks, and account creation.

## Phase 4 – Defense Evasion & Credential Access

Simulated credential exposure, masquerading, obfuscation, and password retrieval activities.

## Phase 5 – Lateral Movement & Collection

Collected local data, manipulated shared content, and verified remote connectivity.

## Phase 6 – Exfiltration & Impact

Prepared data for exfiltration through compression and demonstrated impact using benign application execution.

---

# MITRE ATT&CK Mapping

| Technique ID | Technique                         |
| ------------ | --------------------------------- |
| T1566        | Phishing                          |
| T1078        | Valid Accounts                    |
| T1059.001    | PowerShell                        |
| T1204        | User Execution                    |
| T1547        | Boot or Logon Autostart Execution |
| T1053        | Scheduled Task/Job                |
| T1136        | Create Account                    |
| T1055        | Process Injection                 |
| T1552        | Unsecured Credentials             |
| T1036        | Masquerading                      |
| T1027        | Obfuscated Files or Information   |
| T1555        | Credentials from Password Stores  |
| T1005        | Data from Local System            |
| T1080        | Taint Shared Content              |
| T1039        | Data from Network Shared Drive    |
| T1021        | Remote Services                   |

---

# Evidence Summary

Evidence for all phases has been provided through screenshots stored within the Screenshots directory and referenced throughout individual phase reports.

---

# Detection Opportunities

* Monitor PowerShell activity and script execution.
* Monitor new account creation events.
* Monitor scheduled task creation.
* Detect registry autorun modifications.
* Monitor execution of renamed binaries.
* Detect suspicious file compression activities.
* Enable centralized logging and alerting.

---

# Defensive Recommendations

1. Enable PowerShell Logging.
2. Implement Multi-Factor Authentication (MFA).
3. Restrict local administrator privileges.
4. Deploy Endpoint Detection and Response (EDR).
5. Conduct regular user awareness training.
6. Monitor scheduled tasks and registry modifications.
7. Regularly audit user accounts and credentials.

---

# Conclusion

This red team engagement successfully simulated multiple MITRE ATT&CK techniques within a controlled environment. The exercise provided valuable insight into attacker behavior, defensive monitoring opportunities, and security improvement recommendations. The project demonstrated the practical application of adversary emulation using Atomic Red Team and industry-standard frameworks.
