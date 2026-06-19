# DEFENSE_EVASION_CREDENTIAL_ACCESS_REPORT.md

# Phase 4 – Defense Evasion & Credential Access

## Objective

The objective of this phase was to emulate techniques used by attackers to evade defenses and access credentials stored on compromised systems.

---

## T1552 – Unsecured Credentials

### Description

A file containing plaintext credentials was created to simulate insecure credential storage.

### Command Executed

echo username=admin password=Password123! > C:\Users\Public\passwords.txt

### Result

The credentials file was successfully created and accessed.

### Evidence

* Screenshot: P4_T1552_CredentialsFile.png
* Screenshot: P4_T1552_CredentialsView.png

---

## T1036 – Masquerading

### Description

A legitimate executable was renamed to resemble a trusted Windows process.

### Command Executed

copy C:\Windows\System32\calc.exe C:\Users\Public\svchost.exe

### Result

The file was successfully copied and renamed.

### Evidence

* Screenshot: P4_T1036_Masquerading.png
* Screenshot: P4_T1036_Verification.png

---

## T1027 – Obfuscated Files or Information

### Description

PowerShell was used to generate a Base64-encoded command to simulate obfuscation.

### Result

The encoded string was successfully generated.

### Evidence

* Screenshot: P4_T1027_Base64Encoding.png

---

## T1555 – Credentials from Password Stores

### Description

A simulated browser credential file was created and accessed.

### Command Executed

echo BrowserPassword=Password123! > C:\Users\Public\browser_credentials.txt

### Result

The file was successfully created and viewed.

### Evidence

* Screenshot: P4_T1555_BrowserCredentials.png
* Screenshot: P4_T1555_CredentialsView.png

---

# MITRE ATT&CK Mapping

| Technique ID | Technique                        |
| ------------ | -------------------------------- |
| T1552        | Unsecured Credentials            |
| T1036        | Masquerading                     |
| T1027        | Obfuscated Files or Information  |
| T1555        | Credentials from Password Stores |

---

# Summary

This phase demonstrated credential exposure and defense evasion techniques commonly used by attackers. The activities highlighted risks associated with insecure credential storage, obfuscation, and masquerading.

