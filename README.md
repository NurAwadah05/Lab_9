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



