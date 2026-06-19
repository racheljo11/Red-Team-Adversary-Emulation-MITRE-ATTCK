# INITIAL_ACCESS_REPORT.md

# Phase 2 – Initial Access & Execution

## Objective

The objective of this phase was to emulate Initial Access and Execution techniques using MITRE ATT&CK tactics in a controlled lab environment.

---

## T1059.001 – PowerShell

### Description

PowerShell execution was simulated using Atomic Red Team to emulate adversary command execution activity.

### Tool Used

* Atomic Red Team
* PowerShell

### Command Executed

Invoke-AtomicTest T1059.001 -PathToAtomicsFolder C:\AtomicRedTeam\atomics

### Result

Multiple Atomic tests were executed. Some payloads were blocked by Windows Defender while others completed successfully.

### Evidence

* Screenshot: **P2_T1059_PowerShell.png**

---

## T1078 – Valid Accounts

### Description

A local user account was created to simulate the use of valid credentials by an attacker.

### Command Executed

net user attacker1 Password123! /add

### Result

The account was successfully created and verified.

### Evidence

* Screenshot: **P2_T1078_AccountCreation.png**
* Screenshot: **P2_T1078_AccountVerification.png**

---

## T1204 – User Execution

### Description

A text file was manually opened using Notepad to simulate user execution of content.

### Result

The file was successfully opened by the user.

### Evidence

* Screenshot: **P2_T1204_NotepadCommand.png**
* Screenshot: **P2_T1204_NotepadOpen.png**

---

## T1566 – Phishing

### Description

A phishing-style document was created and opened to simulate a malicious email attachment.

### Simulated File

Invoice_2026.docx

### Result

The document was successfully opened by the user.

### Evidence

* Screenshot: **P2_T1566_PhishingFile.png**
* Screenshot: **P2_T1566_PhishingOpened.png**

---

# MITRE ATT&CK Mapping

| Technique ID | Technique      |
| ------------ | -------------- |
| T1059.001    | PowerShell     |
| T1078        | Valid Accounts |
| T1204        | User Execution |
| T1566        | Phishing       |

---

# Summary

This phase successfully simulated Initial Access and Execution techniques using MITRE ATT&CK methodologies. Activities included PowerShell execution, creation of valid accounts, user-driven file execution, and phishing document interaction. The exercise demonstrated common attacker behaviors and provided evidence for defensive monitoring opportunities.
