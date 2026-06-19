# Adversary Profile – APT29 (Cozy Bear)

## Overview

APT29, also known as Cozy Bear, is a sophisticated threat group believed to conduct cyber espionage operations. The group is known for using stealthy techniques, legitimate tools, and credential theft to gain and maintain access to target environments.

## Objectives

* Obtain unauthorized access to target systems
* Collect sensitive information
* Maintain persistence within victim networks
* Evade detection by security controls

## Common MITRE ATT&CK Techniques

| Technique ID | Technique Name                    |
| ------------ | --------------------------------- |
| T1566        | Phishing                          |
| T1078        | Valid Accounts                    |
| T1059.001    | PowerShell                        |
| T1547        | Boot or Logon Autostart Execution |
| T1053        | Scheduled Task/Job                |
| T1552        | Unsecured Credentials             |
| T1036        | Masquerading                      |
| T1005        | Data from Local System            |
| T1021        | Remote Services                   |

## Relevance to This Project

The red team exercise emulated several techniques commonly associated with APT29. Techniques including PowerShell execution, account creation, scheduled tasks, credential exposure, masquerading, and data collection were simulated and mapped to the MITRE ATT&CK framework.

## Defensive Recommendations

* Enable PowerShell logging
* Monitor account creation events
* Restrict administrative privileges
* Deploy endpoint detection and response (EDR)
* Conduct user awareness training against phishing attacks
* Monitor scheduled task creation
