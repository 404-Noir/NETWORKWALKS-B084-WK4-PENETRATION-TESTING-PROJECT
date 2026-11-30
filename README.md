<div align="center">

# 🏥 Mediroza General Hospital – Penetration Testing & Vulnerability Assessment

<p align="center">
  <img src="https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Tool-Nmap-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Tool-DNSRecon-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Tool-WhatWeb-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Tool-Burp%20Suite-E87500?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Tool-WAFW00F-557C94?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Tool-cURL-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Tool-WHOIS-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-Penetration%20Testing-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Focus-Vulnerability%20Assessment-E87500?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-Web%20Application%20Security-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-SQL%20Injection-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Ethical%20Hacking-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white" />
</p>


</div>

---

**Cybersecurity & Ethical Hacking Internship · Networkwalks · Week 4**

| | |
|---|---|
| **Name** | **Michael Kamau** |
| **Program/Batch** | B084 -- Networkwalks |
| **Milestones successfully completed** | [M1, M2, M3 & M4] |

</div>

## 📌 1. Executive Summary
In this lab, I was given the task of performing a black-box penetration test on Mediroza General Hospital's website at https://medirozahospital.com. This assessment was authorized in writing by the customer. The objective was to find weaknesses, show how they could be exploited in a controlled environment, and offer recommendations for strengthening the organization's security posture.

The most important discovery was that the patient portal login page had a SQL injection vulnerability that let me entirely bypass authentication without knowing any credentials. I was able to see three confidential patient lab report PDFs as a result. I found crucial metadata in one of the files that led to a forgotten database backup stored in a publicly accessible directory on the server after using password cracking software to break the PDF encryption. Ten shareholders' shareholding information and the monthly wages of all thirty-hospital staff were included in this backup.

The target's overall security posture is subpar. With little effort and no specialized equipment, an unauthenticated attacker could access sensitive patient data, employee financial records, and corporation ownership information due to a number of serious vulnerabilities.
 
## 📌 2. Scope and Methodology
### 2.1 Scope
As agreed upon with the client, the assessment was restricted to the following target domain: **https://medirozahospital.com**

Social engineering, denial-of-service attacks or any testing outside the designated domain were not included in the scope.

### 2.2 Methodology
I used a four-phase, organized black-box penetration testing process.

**Reconnaissance:** Passive information collection using web-based resources and publicly accessible data.

**Vulnerability Identification:** Examining the behavior of the program to identify input handling and authentication flaws.

**Exploitation:** Using controlled exploitation to show the true impact of each vulnerability.

**Documentation:** Including all conclusions, supporting data, and recommendations for corrective action in this report.

## 📌 3. Tools Utilized

| Tool used| Function/Purpose |
| :--- | :--- |
| **Kali Linux & Windows** | Operating systems used for reconnaissance activities |
| **Browser developer tools** | To examine the behavior of login forms and page sources |
| **wget** | To download files from the web server. |
| **Networkwalks Hash Calculator** | For extracting password hashes from PDF files. |
| **Networkwalks Password Cracker** | Uses wordlists to crack PDF password hashes. |
| **curl -I** | A command-line utility for reading web server responses and submitting HTTP requests. |
| **gpdf** | To decrypt password-protected PDF files following cracking. |
| **exiftool** | To reading hidden metadata from PDF files. |
| **ChatGPT** | To transform unprocessed SQL data into comprehensible tables. |

## 📌 4. Target Files

| File | Password cracked | Status |
| :--- | :--- | :--- |
| patient_report_1.pdf  | 123456 | Password successfully cracked ✅|
| patient_report_2.pdf | password | Password successfully cracked ✅ |
| patient_report_3.pdf | !@#$%^& | Password successfully cracked ✅ |

## 📌 5. Findings and Proof of Exploitation

### Summary Table
I identified the following vulnerabilities based on the data gathered during reconnaissance and testing activities.

<img width="1180" height="328" alt="image" src="https://github.com/user-attachments/assets/55536166-3483-48e1-909e-b0e52d8a8c27" />


## 📌 6. Conclusion

A full attack chain from the login page to extremely sensitive internal data was discovered during this assessment. There was no need for advanced tool or expertise. Every vulnerability identified in this research is well-known and has established remedies. Before the system is utilized to store or provide actual patient data, I recommend the client to address all Critical and High findings immediately.

Moreover, this lab made it easier for me to comprehend how password cracking works and why it's crucial to use strong passwords for security. I also discovered that short or common passwords are easily cracked, which further highlights the need for strong passwords.

## 📌 7. Evidences
### _Logged in into the patient portal_
<img width="1050" height="560" alt="image" src="https://github.com/user-attachments/assets/e1b422cf-533c-4409-8c69-482890d5e13a" />

### _Milestone 1 successfully achieved._

<img width="479" height="342" alt="image" src="https://github.com/user-attachments/assets/5bd507d1-4d9f-4a9d-ae63-aea99814dab0" />

**_Downloaded the three PDF files with patient records._**

### Results for patient_report_1.pdf
<img width="602" height="377" alt="image" src="https://github.com/user-attachments/assets/664df2ea-90d8-467d-a6e6-ad10d0ea5bac" />

### Results for patient_report_2.pdf
<img width="602" height="373" alt="image" src="https://github.com/user-attachments/assets/b7a1f373-99b2-4a08-ad29-88aadf332785" />

### Results for patient_report_3.pdf
<img width="602" height="360" alt="image" src="https://github.com/user-attachments/assets/eb04c724-546d-417c-ae1f-12d9cfb8eae6" />

### _Milestone 2 successfully achieved._

### Confidential Staff Salaries and Shareholder Data in Plain Text 
<img width="560" height="632" alt="image" src="https://github.com/user-attachments/assets/ad3a3aeb-bfcf-4f96-a64b-4f6c37642f0d" />
<br><br>
<img width="634" height="255" alt="image" src="https://github.com/user-attachments/assets/25a26b0d-d070-4b18-bad0-3daf62325a8f" />

<br><br>

**👤 Michael Kamau** · Batch B084 · Networkwalks

[LinkedIn](https://www.linkedin.com/in/dabon-mikey/) · [GitHub](https://github.com/404-Noir)

</div>
