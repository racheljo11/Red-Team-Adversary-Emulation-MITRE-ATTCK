# LATERAL_MOVEMENT_COLLECTION_REPORT.md

# Phase 5 – Lateral Movement & Collection

## Objective

The objective of this phase was to emulate lateral movement and data collection activities commonly performed by adversaries after gaining access to a target environment.

---

## T1005 – Data from Local System

### Description

Local system directories were enumerated to identify accessible data.

### Commands Executed

dir C:\Users

dir C:\Users\Public

### Result

User directories and accessible files were successfully enumerated.

### Evidence

* Screenshot: P5_T1005_UsersDirectory.png
* Screenshot: P5_T1005_PublicDirectory.png

---

## T1080 – Taint Shared Content

### Description

A file was created in a shared location to simulate modification of shared content.

### Commands Executed

echo ProjectData > C:\Users\Public\shared.txt

type C:\Users\Public\shared.txt

### Result

The shared file was successfully created and verified.

### Evidence

* Screenshot: P5_T1080_SharedFileCreation.png
* Screenshot: P5_T1080_SharedFileView.png

---

## T1039 – Data from Network Shared Drive

### Description

A simulated shared drive was created and data was copied into it.

### Commands Executed

mkdir C:\SharedDrive

copy C:\Users\Public\shared.txt C:\SharedDrive\

dir C:\SharedDrive

### Result

Data was successfully staged within the simulated shared drive.

### Evidence

* Screenshot: P5_T1039_SharedDriveCreation.png
* Screenshot: P5_T1039_SharedDriveContents.png

---

## T1021 – Remote Services

### Description

Connectivity between the attacker (Kali Linux) and victim (Windows) systems was verified.

### Commands Executed

ipconfig

ping <Target-IP>

### Result

Successful communication was established between both virtual machines.

### Evidence

* Screenshot: P5_T1021_WindowsIP.png
* Screenshot: P5_T1021_KaliPing.png

---

# MITRE ATT&CK Mapping

| Technique ID | Technique                      |
| ------------ | ------------------------------ |
| T1005        | Data from Local System         |
| T1080        | Taint Shared Content           |
| T1039        | Data from Network Shared Drive |
| T1021        | Remote Services                |

---

# Summary

This phase demonstrated lateral movement preparation and data collection techniques. Connectivity between systems was verified, local data was collected, and information was staged in shared locations to simulate adversary behavior.
