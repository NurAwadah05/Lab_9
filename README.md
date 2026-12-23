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

