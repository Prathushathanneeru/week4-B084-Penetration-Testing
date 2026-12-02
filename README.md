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
  <img width="737" height="307" alt="image" src="https://github.com/user-attachments/assets/e1c51e4e-a35f-49a9-bb87-d5c00c748b53" />


### 2. Patient Login Testing
- Analysed the patient login page.
- Identified username enumeration through different login responses.
- Observed a MySQL error during input testing.
- Identified a reported SQL injection vulnerability that allowed login bypass.
<img width="1248" height="673" alt="image" src="https://github.com/user-attachments/assets/b8941ce4-b52a-44dd-ab7b-d88dc265ba6e" />

<img width="1907" height="967" alt="image" src="https://github.com/user-attachments/assets/fa236f47-c057-48ee-bee6-ab9fff15e728" />


### 3. PDF Password Security Assessment
- Identified three PDF reports accessible through the patient portal.
- Extracted password hashes using Networkwalks Hash Calculator.
- Performed password auditing using Networkwalks Password Cracker.
- Used John the Ripper wordlists to test password strength.
<img width="993" height="837" alt="image" src="https://github.com/user-attachments/assets/638464d5-c1ab-4f09-9bdc-04a59ac2dbf1" />

<img width="991" height="836" alt="image" src="https://github.com/user-attachments/assets/e8e1c6da-a2a8-4d87-909c-976a4e999140" />

<img width="987" height="836" alt="image" src="https://github.com/user-attachments/assets/3812cdb9-5b74-4d74-a5b8-70e79a8795b3" />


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
