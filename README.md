# Conduct Red Teaming & Adversary Emulation Exercises using MITRE ATT&CK Framework

## Project Overview

This project demonstrates a complete red team engagement using the MITRE ATT&CK Framework. The objective was to emulate real-world adversary behavior, document attack techniques, and identify defensive detection opportunities.

## Adversary Profile

APT29 (Cozy Bear)

## Lab Environment

* VMware Workstation
* Kali Linux (Attacker)
* Windows 10 (Victim)
* Atomic Red Team

## MITRE ATT&CK Techniques Demonstrated

### Initial Access & Execution

* T1566 – Phishing
* T1078 – Valid Accounts
* T1059.001 – PowerShell
* T1204 – User Execution

### Persistence & Privilege Escalation

* T1547 – Registry Run Keys
* T1053 – Scheduled Task
* T1136 – Create Account
* T1055 – Process Injection

### Defense Evasion & Credential Access

* T1552 – Unsecured Credentials
* T1036 – Masquerading
* T1027 – Base64 Encoding

### Collection & Lateral Movement

* T1005 – Data from Local System
* T1080 – Shared Content
* T1039 – Network Shared Drive
* T1021 – Remote Services

## Repository Structure

* LAB_SETUP.md
* ADVERSARY_PROFILE.md
* INITIAL_ACCESS_REPORT.md
* PERSISTENCE_PRIVESC_REPORT.md
* DEFENSE_EVASION_CREDENTIAL_ACCESS_REPORT.md
* LATERAL_MOVEMENT_COLLECTION_REPORT.md
* FINAL_RED_TEAM_REPORT.md
* Screenshots/
* PPT/

## Key Outcomes

* Successful adversary emulation based on APT29 tradecraft
* MITRE ATT&CK mapping completed
* Detection opportunities identified
* Security recommendations provided
