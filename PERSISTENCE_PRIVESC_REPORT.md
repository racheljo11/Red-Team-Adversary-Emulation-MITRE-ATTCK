# PERSISTENCE_PRIVESC_REPORT.md

# Phase 3 – Persistence & Privilege Escalation

## Objective

The objective of this phase was to simulate persistence mechanisms and privilege escalation techniques used by adversaries to maintain long-term access within a compromised system.

---

## T1547 – Boot or Logon Autostart Execution

### Description

A registry Run key was created to automatically execute a program at user logon.

### Command Executed

reg add HKCU\Software\Microsoft\Windows\CurrentVersion\Run /v Test /t REG_SZ /d calc.exe

### Result

The registry key was successfully created.

### Evidence

* Screenshot: P3_T1547_RunKey.png

---

## T1053 – Scheduled Task/Job

### Description

A scheduled task was created to execute a program during user logon.

### Command Executed

schtasks /create /tn TestTask /tr calc.exe /sc onlogon

### Result

The scheduled task was successfully created and verified.

### Evidence

* Screenshot: P3_T1053_TaskCreation.png
* Screenshot: P3_T1053_TaskVerification.png

---

## T1136 – Create Account

### Description

A local user account was created to simulate persistence through account creation.

### Command Executed

net user persistence1 Password123! /add

### Result

The account was successfully created and verified.

### Evidence

* Screenshot: P3_T1136_AccountCreation.png
* Screenshot: P3_T1136_AccountVerification.png

---

## T1055 – Process Injection

### Description

Atomic Red Team was used to emulate process injection behavior.

### Tool Used

* Atomic Red Team

### Result

Execution was attempted and monitored. Some actions were blocked by Windows Defender.

### Evidence

* Screenshot: P3_T1055_ProcessInjection.png

---

## T1068 – Exploitation for Privilege Escalation

### Description

An attempt was made to emulate privilege escalation using Atomic Red Team.

### Result

The Atomic test was unavailable in the downloaded repository version.

### Evidence

* Screenshot: P3_T1068_Attempt.png

---

# MITRE ATT&CK Mapping

| Technique ID | Technique                             |
| ------------ | ------------------------------------- |
| T1547        | Boot or Logon Autostart Execution     |
| T1053        | Scheduled Task/Job                    |
| T1136        | Create Account                        |
| T1055        | Process Injection                     |
| T1068        | Exploitation for Privilege Escalation |

---

# Summary

This phase demonstrated persistence and privilege escalation techniques including registry autorun entries, scheduled tasks, account creation, and process injection emulation. Security controls detected and prevented several simulated adversary actions.
