# Lab 9 – Vulnerability Assessment
## Lab 1: Foundation – Host-Based Vulnerability Assessment

### 1. Objective

To identify, classify and prioritize security vulnerabilities on Metasploitable 2 using Nessus Essentials.

### 2. Tools and Environment

| Component | Details |
|---|---|
| Virtualization | Oracle VirtualBox |
| Scanner OS | Kali Linux |
| Target Machine | Metasploitable 2 |
| Vulnerability Scanner | Nessus Essentials 10.12.7 |
| Scanner IP | 192.168.56.103 |
| Target IP | 192.168.56.104 |
| Scan Type | Basic Network Scan |

### 3. Network Connectivity Test

The connectivity between Kali Linux and Metasploitable 2 was tested using the following command:

```bash
ping -c 4 192.168.56.104
```

The target was successfully reached with 0% packet loss.

<img width="527" height="202" alt="image" src="https://github.com/user-attachments/assets/8cb2058c-73de-4f0d-acb4-6366c158be79" />


### 4. Scan Configuration

A Basic Network Scan was created using Nessus Essentials. The scan was configured to assess the Metasploitable 2 virtual machine.

<img width="726" height="367" alt="image" src="https://github.com/user-attachments/assets/c1e30073-8ae3-4113-bed3-9a844e53e199" />


### 5. Vulnerability Scanning

The vulnerability scan was launched to identify security weaknesses on the target machine.

<img width="937" height="443" alt="image" src="https://github.com/user-attachments/assets/fd2b6121-b17c-4769-94af-f57e3e3b485e" />

### 6. Scan Results

The vulnerability scan was successfully completed in 20 minutes.

| Severity | Number of Findings |
|---|---:|
| Critical | 10 |
| High | 6 |
| Medium | 25 |
| Low | 8 |
| Informational | 140 |
| **Total** | **189** |

### 7. Top 5 Selected Vulnerabilities

<img width="690" height="611" alt="image" src="https://github.com/user-attachments/assets/d53634ec-dfce-4306-a971-6e52d4e0d296" />



| No. | Vulnerability | CVE ID | CVSS | Severity | Port |
|---|---|---|---|---|---|
| 1 | Canonical Ubuntu Linux SEoL (8.04.x) | N/A | 10.0 (v3) | Critical | 80 |
| 2 | VNC Server Weak Password | N/A | 10.0 (v2) | Critical | 5900 |
| 3 | SSL Version 2 and 3 Protocol Detection | Not listed | 9.8 (v3) | Critical | 25, 5432 |
| 4 | Bind Shell Backdoor Detection | N/A | 9.8 (v3) | Critical | 1524 |
| 5 | Debian OpenSSH/OpenSSL RNG Weakness | CVE-2008-0166 | 10.0 (v2) | Critical | 25, 5432 |

#### 7.1 Canonical Ubuntu Linux SEoL

The target uses an outdated operating system that no longer receives security updates.

**Recommendation:** Upgrade to a supported operating system.

<img width="965" height="522" alt="image" src="https://github.com/user-attachments/assets/8d3557fa-adcd-4db2-a07c-40e4815f2e4b" />


#### 7.2 VNC Server Weak Password

The VNC service uses a weak password that could allow unauthorized access.

**Recommendation:** Use a strong password and restrict remote access.


<img width="957" height="475" alt="image" src="https://github.com/user-attachments/assets/498dafbd-6194-4f6e-8767-3fde4569df70" />


#### 7.3 SSL Version 2 and 3 Protocol Detection

The target supports outdated and insecure SSL protocols.

**Recommendation:** Disable SSLv2 and SSLv3 and use TLS 1.2 or higher.
<img width="953" height="647" alt="image" src="https://github.com/user-attachments/assets/7d70ac4f-f027-4bfb-bf86-79b46752b5e1" />

<img width="706" height="547" alt="image" src="https://github.com/user-attachments/assets/d8697ee5-facd-4f27-834c-c73b6a7edc77" />

#### 7.4 Bind Shell Backdoor Detection

An unauthenticated bind shell backdoor was detected on the target machine.

**Recommendation:** Remove the backdoor and investigate the compromised system.

<img width="950" height="507" alt="image" src="https://github.com/user-attachments/assets/36f69d6c-fc9a-4cd1-a0c3-9decf94f8236" />

#### 7.5 Debian OpenSSH/OpenSSL RNG Weakness

Weak cryptographic key generation was detected on the target machine.

**Recommendation:** Update the affected packages and regenerate cryptographic keys.

<img width="942" height="692" alt="image" src="https://github.com/user-attachments/assets/f29a1379-f582-4c7e-b2e7-c4986ae25415" />


# Lab 2 – CVE, CVSS & CWE Correlation Lab

## Objective

To understand and analyse vulnerabilities identified in Lab 1 through CVE identification, CVSS calculation, CWE mapping and exploitability assessment.

## Step 1: Selection of Vulnerabilities from Lab 1

Three vulnerabilities were selected from the previous vulnerability assessment conducted using Nessus Essentials on Metasploitable 2.

| No. | Vulnerability | Category | CVSS Score | Severity |
|---|---|---|---|---|
| 1 | VNC Server 'password' Password | Service / Authentication | 10.0 (v2) | Critical |
| 2 | SSL Version 2 and 3 Protocol Detection | Network Protocol | 9.8 (v3.0) | Critical |
| 3 | Debian OpenSSH/OpenSSL Package Random Number Generator Weakness (SSL) | Cryptography | 10.0 (v2) | Critical |

These vulnerabilities represent three different types of security weaknesses: weak authentication, insecure communication protocols and cryptographic weaknesses.

## Step 2: CVE Identification and Verification

### 2.1 VNC Server 'password' Password

- CVE ID: N/A
- CVE.org Verification: N/A
- NVD Verification: N/A
- Nessus Plugin ID: 61708

No specific CVE ID is associated with this finding because it is related to weak password configuration.

Reference: https://www.tenable.com/plugins/nessus/61708

### 2.2 SSL Version 2 and 3 Protocol Detection

- CVE ID: N/A
- CVE.org Verification: N/A
- NVD Verification: N/A
- Nessus Plugin ID: 20007

No specific CVE ID was listed in the Nessus scan result. This finding identifies the use of outdated and insecure SSL protocols, which are affected by multiple cryptographic weaknesses.

<img width="712" height="481" alt="image" src="https://github.com/user-attachments/assets/eef1f1ef-5041-451f-b080-dd5973ea5035" />

<img width="1176" height="736" alt="image" src="https://github.com/user-attachments/assets/34de9ba2-3b60-447e-8c13-1b40e30dbb81" />

### 2.3 Debian OpenSSH/OpenSSL Package Random Number Generator Weakness (SSL)

- CVE ID: CVE-2008-0166
- CVE Status: Published
- CVE.org Verification: Verified
- NVD Verification: Verified
- Nessus Plugin ID: 32321
- CWE ID: CWE-338
- CWE Name: Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG)

The vulnerability was verified using CVE.org and cross-checked with the National Vulnerability Database (NVD). The affected OpenSSL versions generate predictable random numbers, resulting in weak cryptographic keys.

| Source | CVSS Version | Base Score | Severity |
|---|---|---|---|
| Nessus | 2.0 | 10.0 | Critical |
| NVD | 3.1 | 7.5 | High |

The scores differ because they use different CVSS versions and scoring assessments.

#### References

- CVE.org: https://www.cve.org/CVERecord?id=CVE-2008-0166
- NVD: https://nvd.nist.gov/vuln/detail/CVE-2008-0166

#### Evidence
<img width="712" height="481" alt="image" src="https://github.com/user-attachments/assets/eef1f1ef-5041-451f-b080-dd5973ea5035" />

<img width="1176" height="736" alt="image" src="https://github.com/user-attachments/assets/34de9ba2-3b60-447e-8c13-1b40e30dbb81" />

<img width="858" height="207" alt="image" src="https://github.com/user-attachments/assets/8c2b08a0-e91c-4e6b-afd6-94b2283d028c" />

## Step 3: CVSS Calculation and Vector Analysis

### 3.1 VNC Server Weak Password

**Professional Finding Name:** VNC Service Protected by a Weak Default Password

The VNC service is protected by a weak default password, potentially allowing unauthorized remote access to the affected system.

#### CVSS v3.1 Metric Analysis

| Metric | Value | Justification |
|---|---|---|
| Attack Vector (AV) | Network (N) | Accessible through the network. |
| Attack Complexity (AC) | Low (L) | No special conditions are required. |
| Privileges Required (PR) | None (N) | No prior authorized privileges are required. |
| User Interaction (UI) | None (N) | No victim interaction is required. |
| Scope (S) | Unchanged (U) | Impact remains within the affected security authority. |
| Confidentiality (C) | High (H) | Sensitive information could be accessed. |
| Integrity (I) | High (H) | System information could be modified. |
| Availability (A) | High (H) | System operations could be disrupted. |

#### CVSS Calculation

- Impact Score: 5.8731
- Exploitability Score: 3.8870
- Base Score: Roundup(5.8731 + 3.8870)
- Final CVSS v3.1 Score: 9.8
- Severity: Critical

**CVSS Vector String:**

`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`

#### CVE and CWE Identification

- CVE ID: N/A
- CWE ID: CWE-1392
- CWE Name: Use of Default Credentials


<img width="1528" height="482" alt="Screenshot 2026-12-23 212449" src="https://github.com/user-attachments/assets/e357d6c8-a7e5-4fc0-a274-0d0235c7d2c5" />


### 3.2 SSL Version 2 and 3 Protocol Detection

**Professional Finding Name:** Use of Deprecated and Insecure SSL Protocols (SSLv2 and SSLv3)

The affected services support outdated SSL protocols containing cryptographic weaknesses that could expose sensitive communications.

#### CVSS v3.1 Metric Analysis

| Metric | Value | Justification |
|---|---|---|
| Attack Vector (AV) | Network (N) | Accessible through the network. |
| Attack Complexity (AC) | High (H) | Requires specific protocol and traffic interception conditions. |
| Privileges Required (PR) | None (N) | No prior authorized privileges are required. |
| User Interaction (UI) | None (N) | No explicit victim action is assumed. |
| Scope (S) | Unchanged (U) | Impact is assessed within the affected security authority. |
| Confidentiality (C) | High (H) | Sensitive communications could be exposed. |
| Integrity (I) | None (N) | Direct data modification has not been established. |
| Availability (A) | None (N) | Service disruption has not been established. |

#### CVSS Calculation

- Impact Score: 3.5952
- Exploitability Score: 2.2212
- Base Score: Roundup(3.5952 + 2.2212)
- Final CVSS v3.1 Score: 5.9
- Severity: Medium

**CVSS Vector String:**

`CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N`

#### CVE and CWE Identification

- CVE ID: N/A
- CWE ID: CWE-327
- CWE Name: Use of a Broken or Risky Cryptographic Algorithm

#### Score Comparison

| Source | CVSS Version | Score | Severity |
|---|---|---|---|
| Nessus | 3.0 | 9.8 | Critical |
| Manual Calculation | 3.1 | 5.9 | Medium |

<img width="1530" height="510" alt="Screenshot 2026-12-23 212854" src="https://github.com/user-attachments/assets/51c367b1-a4d3-4924-a853-2ab83a26ce8c" />


### 3.3 Debian OpenSSH/OpenSSL Package Random Number Generator Weakness (SSL)

**Professional Finding Name:** Predictable Cryptographic Key Generation in Debian OpenSSL

The affected OpenSSL versions use a predictable random number generator, resulting in weak cryptographic keys that could compromise sensitive encrypted information.

#### CVSS v3.1 Metric Analysis

| Metric | Value | Justification |
|---|---|---|
| Attack Vector (AV) | Network (N) | The vulnerability can be exploited remotely. |
| Attack Complexity (AC) | Low (L) | Predictable key generation reduces attack complexity. |
| Privileges Required (PR) | None (N) | No prior authorized privileges are required. |
| User Interaction (UI) | None (N) | No victim interaction is required. |
| Scope (S) | Unchanged (U) | Impact remains within the affected security authority. |
| Confidentiality (C) | High (H) | Sensitive encrypted information could be exposed. |
| Integrity (I) | None (N) | No integrity impact is assigned by NVD. |
| Availability (A) | None (N) | No availability impact is assigned by NVD. |

#### CVSS Calculation

- Impact Score: 3.5952
- Exploitability Score: 3.8870
- Base Score: Roundup(3.5952 + 3.8870)
- Final CVSS v3.1 Score: 7.5
- Severity: High

**CVSS Vector String:**

`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`

#### CVE and CWE Identification

- CVE ID: CVE-2008-0166
- CWE ID: CWE-338
- CWE Name: Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG)

#### Score Comparison

| Source | CVSS Version | Score | Severity |
|---|---|---|---|
| Nessus | 2.0 | 10.0 | Critical |
| NVD | 3.1 | 7.5 | High |
| Manual Calculation | 3.1 | 7.5 | High |


<img width="1532" height="507" alt="image" src="https://github.com/user-attachments/assets/29e09aab-03af-4097-9dd3-61c3f314a274" />


## Step 4: CWE Mapping

The three selected vulnerabilities were mapped to their corresponding Common Weakness Enumeration (CWE) categories to identify their underlying security weaknesses.

| Vulnerability | CWE ID | CWE Name | Justification |
|---|---|---|---|
| VNC Server Weak Password | CWE-1392 | Use of Default Credentials | The service uses a weak default password that may allow unauthorized access. |
| SSL Version 2 and 3 Protocol Detection | CWE-327 | Use of a Broken or Risky Cryptographic Algorithm | The service supports outdated SSL protocols containing insecure cryptographic mechanisms. |
| Debian OpenSSH/OpenSSL RNG Weakness | CWE-338 | Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) | The affected OpenSSL versions generate predictable cryptographic keys. |

The first two CWE mappings were selected through manual analysis. CWE-338 was confirmed through NVD for CVE-2008-0166.

### References

<img width="1842" height="476" alt="image" src="https://github.com/user-attachments/assets/66f512ee-fdfa-45fd-8d77-d664c24ab0ee" />

- https://cwe.mitre.org/data/definitions/1392.html

  
<img width="1797" height="667" alt="image" src="https://github.com/user-attachments/assets/8394e319-c871-4ee9-aedf-7705d49c9fef" />

- https://cwe.mitre.org/data/definitions/327.html

  <img width="1788" height="695" alt="image" src="https://github.com/user-attachments/assets/988c5806-605d-43d3-b62a-41ae77ca85b6" />

- https://cwe.mitre.org/data/definitions/338.html

## Step 5: Lab Environment Verification

### 5.1 Network Connectivity Verification

The connectivity between Kali Linux and Metasploitable 2 was verified using the following command:

`ping -c 4 192.168.56.104`

| Parameter | Result |
|---|---|
| Target IP | 192.168.56.104 |
| Packets Transmitted | 4 |
| Packets Received | 4 |
| Packet Loss | 0% |
| Average Response Time | 2.934 ms |
| Connectivity | Successful |

The target host was successfully reached without packet loss.

<img width="542" height="191" alt="image" src="https://github.com/user-attachments/assets/6af3fc8d-2744-4b39-9313-b13b0f5d987a" />

### 5.2 Service and Port Availability Verification

The following Nmap command was executed to verify the availability of the affected services:

`nmap -sV -p 25,5432,5900 192.168.56.104`

| Port | State | Service | Version |
|---|---|---|---|
| 25/TCP | Open | SMTP | Postfix smtpd |
| 5432/TCP | Open | PostgreSQL | 8.3.0 - 8.3.7 |
| 5900/TCP | Open | VNC | Protocol 3.3 |

All three ports were open and accessible from Kali Linux.

The results confirm that the affected services identified in Lab 1 are still running and reachable within the lab environment. However, open ports alone do not confirm successful exploitation.

<img width="627" height="277" alt="Screenshot 2026-12-23 214510" src="https://github.com/user-attachments/assets/7383301c-cce1-4b64-9813-2e30a58d840d" />

## Step 6: Exploitability Assessment

The exploitability of the three selected vulnerabilities was assessed based on the Nessus findings, CVE information, CVSS calculations, CWE mappings and lab environment verification.

### 6.1 Exploitability Summary

| Vulnerability | Port | Service Reachable | Exploitability |
|---|---|---|---|
| VNC Server Weak Password | 5900 | Yes | Likely Exploitable |
| SSL Version 2 and 3 Protocol Detection | 25, 5432 | Yes | Conditionally Exploitable |
| Debian OpenSSH/OpenSSL RNG Weakness | 25, 5432 | Yes | Potentially Exploitable |

### 6.2 VNC Server Weak Password

**Conclusion: Likely Exploitable**

The VNC service is running on port 5900 and is accessible from Kali Linux. Nessus detected a weak password, indicating that unauthorized access may be possible.

### 6.3 SSL Version 2 and 3 Protocol Detection

**Conclusion: Conditionally Exploitable**

The affected SMTP and PostgreSQL services are accessible on ports 25 and 5432. Nessus confirmed that outdated SSL protocols are enabled. Exploitation depends on specific protocol, cipher and traffic interception conditions.

### 6.4 Debian OpenSSH/OpenSSL RNG Weakness

**Conclusion: Potentially Exploitable**

The affected services are accessible within the lab network. Nessus identified the cryptographic weakness associated with CVE-2008-0166. Exploitability depends on whether vulnerable cryptographic keys are still being used.


# Lab 3 – False Positive Validation Exercise

## Objective

To manually validate vulnerability scanner findings and determine whether each finding is a True Positive, False Positive or Accepted Risk based on technical evidence.

## Step 1: SSL Weak Cipher Validation

### Scanner Finding

- Vulnerability: SSL Version 2 and 3 Protocol Detection
- Target IP: 192.168.56.104
- Affected Ports: 25/TCP and 5432/TCP
- Scanner: Nessus Essentials

### Manual Validation

The following Nmap command was executed to identify supported SSL/TLS protocols and cipher suites:

`nmap --script ssl-enum-ciphers -p 25,5432 192.168.56.104`

### Validation Results

| Parameter | SMTP (Port 25) | PostgreSQL (Port 5432) |
|---|---|---|
| Port Status | Open | Open |
| SSLv3 | Enabled | Enabled |
| Weak Ciphers | Detected | Detected |
| 3DES | Supported | Supported |
| RC4 | Supported | Supported |
| Observed Cipher Grade | F | F |

### Verdict: True Positive (TP)

### Technical Reasoning

The Nmap results independently confirmed that both services support outdated SSLv3 and insecure cipher suites, including 3DES and RC4.

The manual validation supports the original Nessus finding. Therefore, the SSL weak cipher finding is classified as a True Positive.

SSLv2 was not independently confirmed by the captured Nmap output.

<img width="596" height="812" alt="image" src="https://github.com/user-attachments/assets/df16ca53-d340-4951-9810-5752833a3731" />

<img width="531" height="775" alt="image" src="https://github.com/user-attachments/assets/6604b247-8bf2-4370-8e7f-739d12a84f15" />


## Step 2: Open Port with No Authentication Validation

### Scanner Finding

- Vulnerability: Bind Shell Backdoor Detection
- Nessus Plugin ID: 51988
- Target IP: 192.168.56.104
- Affected Port: 1524/TCP
- Severity: Critical

### Manual Validation

The following Nmap command was executed to verify the affected port and service:

`nmap -sV -p 1524 192.168.56.104`

### Validation Results

| Parameter | Result |
|---|---|
| Port Status | Open |
| Service | Bindshell |
| Service Version | Metasploitable root shell |
| Authentication | No authentication reported by Nessus |
| Access Privilege | Root (UID 0) |

### Verdict: True Positive (TP)

### Technical Reasoning

The Nmap scan confirmed that port 1524 was open and running a Metasploitable root shell service.

The original Nessus output showed that the scanner successfully executed the identity command and obtained root-level privileges.

The Nmap results and existing Nessus evidence support the classification of this finding as a True Positive.

No additional interactive shell access was performed during this validation exercise. Authentication status was assessed using the existing Nessus evidence rather than an independent login test.



<img width="730" height="231" alt="image" src="https://github.com/user-attachments/assets/e60a8323-8064-4c0a-8376-3ab8662e3dd6" />


<img width="640" height="285" alt="image" src="https://github.com/user-attachments/assets/5127e725-ed5c-443e-be10-fb62948a7187" />


## Step 3: Outdated Service Validation

### Scanner Finding

- Finding: PostgreSQL Server Detection
- Nessus Plugin ID: 26024
- Target IP: 192.168.56.104
- Port: 5432/TCP
- Severity: Informational
- Version: Unknown

### Manual Validation

The following Nmap command was executed to identify the service version:

`nmap -sV -p 5432 192.168.56.104`

### Validation Results

| Parameter | Result |
|---|---|
| Port Status | Open |
| Service | PostgreSQL |
| Detected Version | 8.3.0 - 8.3.7 |
| Final Release | 8.3.23 |
| Vendor Support | No |
| End-of-Life Date | 7 February 2013 |

### Verdict: True Positive (Outdated Service)

### Technical Reasoning

Nessus detected the PostgreSQL service but did not identify its version.

Manual validation using Nmap identified PostgreSQL version 8.3.0 - 8.3.7. The official PostgreSQL versioning policy confirmed that version 8.3 reached its end of life on 7 February 2013.

Therefore, the outdated service condition is confirmed. However, this is an additional weakness identified through manual validation rather than a specific outdated service finding reported by Nessus.

### Reference

https://www.postgresql.org/support/versioning/



<img width="722" height="232" alt="image" src="https://github.com/user-attachments/assets/bda25885-3cec-4699-b4fd-cbf2272b72af" />

PostgreSQL Service Version Detection using Nmap.

<img width="812" height="208" alt="image" src="https://github.com/user-attachments/assets/081b2d2a-c728-478c-aa41-c48493b1ca6b" />

PostgreSQL End-of-Life Verification from Official Vendor Website.

<img width="877" height="401" alt="image" src="https://github.com/user-attachments/assets/b37c4c66-e93f-411f-bec7-5fa32303db64" />

PostgreSQL Server Detection in Nessus.

## Step 4: Final Verdict and Conclusion

### 4.1 Validation Summary

| No. | Finding | Validation Method | Verdict |
|---|---|---|---|
| 1 | SSL Weak Cipher | Nmap SSL Cipher Enumeration | True Positive |
| 2 | Open Port with No Authentication | Nmap Service Detection and Nessus Evidence | True Positive |
| 3 | Outdated PostgreSQL Service | Nmap Version Detection and Vendor Verification | Confirmed Additional Weakness |

### 4.2 Technical Justification

**SSL Weak Cipher**

Nmap confirmed that SMTP and PostgreSQL services support outdated SSLv3 protocols and insecure cipher suites, including RC4 and 3DES.

**Open Port with No Authentication**

Nmap confirmed that port 1524 was open and running a root shell service. Existing Nessus evidence showed successful command execution with root privileges.

**Outdated PostgreSQL Service**

Nmap identified PostgreSQL version 8.3.0 - 8.3.7. The official vendor website confirmed that PostgreSQL 8.3 reached its end of life on 7 February 2013.

### 4.3 Assessment Limitations

- SSLv2 was not independently confirmed by Nmap.
- No additional interactive authentication test was performed.
- The outdated PostgreSQL version was identified through manual validation rather than a specific Nessus vulnerability finding.
- No False Positive or Accepted Risk verdict was assigned because the available evidence did not support these classifications.


# Lab 4 – Risk-Based Vulnerability Prioritisation

## Objective

To prioritise vulnerabilities based on actual risk rather than relying solely on CVSS severity scores by considering exploitability, impact and exposure.

## Step 1: Risk Scoring Table

Five vulnerabilities from Lab 1 were selected and assessed using the risk scoring criteria.

| No. | Vulnerability | Original CVSS | Exploitability (1-5) | Impact (1-5) | Exposure (1-5) | Total Score (/15) | Risk Level |
|---|---|---|---|---|---|---|---|
| 1 | Bind Shell Backdoor Detection | 9.8 (v3.0) | 5 | 5 | 3 | 13 | Critical |
| 2 | VNC Server Weak Password | 10.0 (v2.0) | 5 | 5 | 3 | 13 | Critical |
| 3 | Ubuntu Linux 8.04 End of Life | 10.0 (v3.0) | 4 | 5 | 3 | 12 | High |
| 4 | Debian OpenSSH/OpenSSL RNG Weakness | 10.0 (v2.0) | 4 | 4 | 3 | 11 | High |
| 5 | SSL Version 2 and 3 Protocol Detection | 9.8 (v3.0) | 3 | 4 | 3 | 10 | High |

### Environmental Context

Metasploitable 2 (192.168.56.104) is reachable from Kali Linux through an internal virtual network.

This increases the exposure of the vulnerable services within the lab environment because they can be accessed directly from Kali Linux.

Therefore, all five vulnerabilities were assigned an exposure score of 3/5. A higher score was not assigned because internet-facing exposure was not established.

## Step 2: Risk Ranking and Justification

### Rank 1: Bind Shell Backdoor Detection

**Risk Score: 13/15 (Critical)**

The bind shell service allows unauthorized root-level access without authentication, as indicated by the Nessus evidence. It is ranked first because it presents an immediate risk of complete system compromise.

### Rank 2: VNC Server Weak Password

**Risk Score: 13/15 (Critical)**

The VNC service uses a weak default password that may allow unauthorized remote access. It is ranked below the bind shell because authentication is still required and the actual level of system access has not been independently verified.

### Rank 3: Ubuntu Linux 8.04 End of Life

**Risk Score: 12/15 (High)**

The operating system no longer receives security updates, leaving it exposed to known vulnerabilities. It is ranked third because multiple security weaknesses may remain unpatched across the system.

### Rank 4: Debian OpenSSH/OpenSSL RNG Weakness

**Risk Score: 11/15 (High)**

Predictable cryptographic key generation may compromise sensitive encrypted information. Exploitability depends on whether vulnerable cryptographic keys are still being used.

### Rank 5: SSL Version 2 and 3 Protocol Detection

**Risk Score: 10/15 (High)**

The affected services support outdated SSL protocols and insecure cipher suites. It is ranked fifth because exploitation generally depends on specific communication and traffic interception conditions.

## Step 3: Highlight One Example

**Example: Unauthenticated Information Disclosure**

- CVSS Score: 5.3 (Medium)
- Exposure: Internet-facing
- Authentication: Not required

Although this vulnerability has a Medium CVSS score, it is accessible from the Internet and does not require authentication. This increases the likelihood of exploitation by external attackers.

Therefore, this Medium CVSS vulnerability may have a higher remediation priority than a High CVSS vulnerability that is only accessible within an internal network.

This hypothetical example demonstrates that actual risk depends on exploitability, impact and exposure rather than CVSS severity alone.
