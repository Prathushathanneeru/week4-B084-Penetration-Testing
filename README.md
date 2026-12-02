# week4-B084-Penetration-Testing
Blackbox pentetration testing on the target website

# 🏥 Mediroza General Hospital – Penetration Testing

## 📌 Project Overview

This project focuses on performing a **Web Application Penetration Testing** assessment on Mediroza General Hospital as part of the Networkwalks Cybersecurity Training Programme (Week 4).

The assessment involved identifying security vulnerabilities in the hospital's web application, analysing authentication mechanisms, testing PDF document security, inspecting metadata, and identifying exposed backup files.

The main objective was to understand how security weaknesses could affect application security and the confidentiality of sensitive information.

## 🎯 Objectives

- Perform web application reconnaissance.
- Identify publicly exposed directories and resources.
- Analyse patient portal authentication mechanisms.
- Identify SQL injection vulnerabilities.
- Assess password protection of PDF documents.
- Examine PDF metadata for sensitive information.
- Identify exposed database backup files.
- Suggest appropriate security recommendations.

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| Web Browser | Web application analysis |
| cURL | Retrieving website information |
| Networkwalks Hash Calculator | PDF password hash extraction |
| Networkwalks Password Cracker | Password auditing |
| John the Ripper (JTR) | Password recovery testing |
| qpdf | PDF document processing |
| ExifTool | PDF metadata analysis |
| wget | File retrieval |
| Text Editor | SQL backup inspection |

## 🔍 Activities Performed

### 1. Reconnaissance
- Examined the website's `robots.txt` file.
- Identified publicly disclosed directories.
- Discovered paths related to the patient portal, staff section and backup directory.

### 2. Patient Login Testing
- Analysed the patient login page.
- Identified username enumeration through different login responses.
- Observed a MySQL error during input testing.
- Identified a reported SQL injection vulnerability that allowed login bypass.

### 3. PDF Password Security Assessment
- Identified three PDF reports accessible through the patient portal.
- Extracted password hashes using Networkwalks Hash Calculator.
- Performed password auditing using Networkwalks Password Cracker.
- Used John the Ripper wordlists to test password strength.

### 4. PDF Metadata Analysis
- Created an unlocked working copy of a PDF for metadata inspection.
- Used ExifTool to examine document metadata.
- Identified internal information that revealed a clue about the database backup directory.

### 5. Database Backup Analysis
- Examined the exposed `/old/` directory.
- Identified a publicly accessible SQL database backup.
- Reviewed the backup structure and identified reported categories of sensitive information, including staff salary and shareholder information.

## 🚨 Vulnerabilities Identified

| S.No | Vulnerability | Severity |
|---|---|---|
| 1 | Username Enumeration | Medium |
| 2 | SQL Injection – Login Bypass | Critical |
| 3 | Unauthorised Access to Patient Reports | High |
| 4 | Weak PDF Passwords | High |
| 5 | Sensitive Information in PDF Metadata | Medium |
| 6 | Exposed Backup Directory | Critical |
| 7 | Sensitive Information in Database Backup | Critical |

## 🛡️ Recommendations

- Implement secure authentication mechanisms.
- Use parameterised SQL queries to prevent SQL injection.
- Apply proper access controls to patient reports.
- Use strong and unique passwords for protected documents.
- Remove unnecessary metadata from PDF files.
- Disable directory listing on web servers.
- Store database backups in secure, restricted locations.
- Regularly conduct vulnerability assessments and security audits.

## 📚 Key Learning Outcomes

- Gained practical exposure to web application penetration testing.
- Understood how reconnaissance helps identify exposed resources.
- Learned how SQL injection can affect authentication security.
- Gained experience with PDF password auditing using JTR and password-cracking tools.
- Understood the importance of metadata analysis in security assessments.
- Learned how exposed backup files can lead to sensitive information disclosure.
- Improved understanding of vulnerability identification, risk assessment and remediation.

## 📂 Project Report

The detailed penetration-testing report includes:

- Introduction and assessment scope
- Tools and methodologies
- Activities performed
- Vulnerability findings and severity ratings
- Risk analysis
- Security recommendations
- Conclusion and evidence register

## ⚠️ Disclaimer

This project was conducted as part of cybersecurity training. The supplied project solution states that authorisation was secured for the assessment. Penetration testing should only be performed on systems with explicit permission.

No confidential patient records, credentials, recovered passwords or database contents should be shared publicly.

---

**Project:** Mediroza General Hospital Penetration Testing  
**Training Programme:** Networkwalks  
**Batch:** B084  
**Week:** 4  
**Pentester:** Thanneeru Prathusha
