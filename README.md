# Penetration Testing Report: Mediroza Hospital Domain Analysis

## 01 Executive Summary

### 1.1 Engagement Overview
A web application security assessment was conducted against the domain of Mediroza General Hospital (`medirozahospital.com`). The objective of this engagement was to evaluate the target's external security posture, identify potential vulnerabilities, assess defense mechanisms, and document security findings.

The assessment was performed using a black-box security testing methodology, simulating an external security review of Mediroza General Hospital's web perimeter.

### 1.2 Summary of Key Findings
The assessment revealed critical security vulnerabilities across Mediroza General Hospital's web application perimeter and data hosting architecture:
*   **Sensitive Information Disclosure via Backup Directory**: An unlinked `/old/` directory exposed a database backup file (`mediroza_db_backup_2019.sql`), containing 30 full internal staff records (including ID numbers, emails, phone numbers, and salary data) as well as corporate shareholder ownership structures.
*   **Authentication Bypass via SQL Vulnerability**: The staff portal login endpoint (`/staff/login.php`) suffered from improper input handling, allowing authentication bypass into the staff portal via boolean SQL input parameters.
*   **Insecure Access Control in Patient Portal**: The patient portal (`/patient/portal.php`) exposed direct static download links for confidential patient pathology laboratory reports (`patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`) without enforcing authentication or authorization tokens.
*   **Weak Document Encryption & Password Recovery**: Downloaded PDF pathology lab reports relied on weak encryption schemes and simple passwords (`123456`, `password`), exposing Protected Health Information (PHI) including patient diagnoses, lab test metrics, and physician details.

### 1.3 Overall Risk Posture
The overall security risk to Mediroza General Hospital is rated as **CRITICAL**. 

The combination of exposed employee records, staff portal login bypass, and exposure of patient health records presents severe operational, regulatory, and reputational risks. The exposure of sensitive medical records violates health privacy regulations (such as POPIA and HIPAA), exposing the institution to legal penalties and compliance sanctions.


---

## 02 Scope and Methodology

### 2.1 Target Scope
The assessment was scoped to the primary web domain, associated endpoints, and hosting infrastructure of Mediroza General Hospital.

The primary target parameters analyzed during the engagement are detailed below:

| Parameter | Target Details |
| :--- | :--- |
| **Target Organization** | Mediroza General Hospital |
| **Primary Domain** | `medirozahospital.com` |
| **Resolved IPv4 Address** | `199.188.201.16` |
| **Hosting Infrastructure** | NameCheap Hosting / LiteSpeed Web Server |
| **Application Layer / CMS** | Mediroza CMS 1.4.2 (PHP 8.2.36 runtime) |
| **Testing Type** | External Web Security Assessment (Black-Box) |

### 2.2 Methodology and Approach
The assessment followed standard industry frameworks, aligning with the OWASP Web Security Testing Guide (WSTG) and PTES. The engagement progressed sequentially through four structured phases:

1.  **Passive & Active Reconnaissance**: Gathering DNS records, WHOIS data, web server HTTP response headers, technology stacks, and WAF fingerprints.
2.  **Infrastructure & Application Enumeration**: Brute-forcing directory structures, analyzing administrative comments, inspecting `robots.txt`, and probing sensitive paths.
3.  **Vulnerability Analysis & Assessment**: Identifying input validation flaws, access control flaws, and sensitive data leakage.
4.  **Post-Assessment & Cryptographic Analysis**: Analyzing retrieved artifacts, extracting PDF hash strings, and executing offline password recovery to verify data impact.

### 2.3 Tools Employed
A specialized suite of tools within Kali Linux was utilized throughout the engagement:

*   **WHOIS (`whois`)**: Domain registration and registrar contact discovery.
*   **NSLookup (`nslookup`)**: Authoritative DNS resolution and IP address mapping.
*   **WhatWeb (`whatweb`)**: Web technology stack identification and server header analysis.
*   **cURL (`curl`)**: Custom HTTP header crafting, method probing, and page inspection.
*   **WAFW00F (`wafw00f`)**: Web Application Firewall (WAF) fingerprinting.
*   **DNSRecon (`dnsrecon`)**: DNS record enumeration (SOA, NS, MX, TXT, SRV).
*   **FFUF (`ffuf`)**: Fast web directory and file fuzzing using wordlists (`dirb/common.txt`).
*   **Burp Suite Community Edition (v2026.3.2)**: Interception proxy and HTTP request analysis.
*   **SVN Extractor (`svn_extractor.py`)**: Subversion metadata probing.
*   **John the Ripper (`john`) & `pdf2john`**: PDF encryption hash extraction and password verification.

### 2.4 Limitations Encountered
*   **Subversion Repository Access**: Direct extraction of source code via `.svn/wc.db` was attempted using `svn_extractor.py` and `wget`, but was blocked by a server HTTP `403 Forbidden` response.
*   **Scope Restrictions**: Social engineering, physical intrusion, and Denial of Service (DoS/DDoS) testing were explicitly excluded from the scope of work.


---

## 03 Findings and Proof of Assessment

### 3.3 Milestone 3: Vulnerability 1 — Information Disclosure in Public Directory (`/old/`)

Navigating directly to `https://medirozahospital.com/old/` demonstrated that directory indexing was enabled on the LiteSpeed Web Server. The web page displayed a direct directory listing (`Index of /old/`) containing an unencrypted SQL database backup file: `mediroza_db_backup_2019.sql` (File size: 7 KB, Last Modified: 2026-09-04 02:02).

Inspecting `mediroza_db_backup_2019.sql` confirmed it contained a complete database backup generated by Mediroza CMS 1.4.2. The database contained confidential internal hospital tables:

#### Staff Personnel Information
The database backup contained the complete `staff` table structure and 30 active internal personnel records. Disclosed data fields included full names, job titles, departments, corporate email addresses, phone numbers, South African National ID numbers, monthly ZAR salaries, and start dates.

Key employee records identified in `mediroza_db_backup_2019.sql` are summarized in the table below:

| ID | Full Name | Job Title | Department | Email Address | National ID Number | Monthly Salary (ZAR) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Dr. Rajesh Naidoo | Chief Pathologist | Diagnostics Lab | `r.naidoo@medirozahospital.com` | `85021013011081` | R138,000 |
| 2 | Sarah Botha | Chief Financial Officer | Finance | `s.botha@medirozahospital.com` | `85031023022082` | R152,000 |
| 3 | Dr. Johan van der Merwe | Medical Director | Management | `j.merwe@medirozahospital.com` | `85041033033083` | R160,000 |
| 4 | Dr. Anita Naicker | Consultant Cardiologist | Cardiology | `a.naicker@medirozahospital.com` | `85051043044084` | R132,000 |
| 5 | Dr. Ahmed Kara | Consultant Physician | Internal Medicine | `a.kara@medirozahospital.com` | `85061053055085` | R128,000 |
| 6 | Dr. Yusuf Cassim | Senior Registrar | Emergency & Trauma | `y.cassim@medirozahospital.com` | `85071063066086` | R74,000 |
| 7 | Michael Roberts | HR Director | Human Resources | `m.roberts@medirozahospital.com` | `85081073077087` | R96,000 |
| 9 | Jameel Malik | IT Systems Administrator | IT | `j.malik@medirozahospital.com` | `85101093099088` | R58,000 |

#### Shareholder Ownership Structure
The database dump also contained the `shareholders` table, disclosing corporate equity structures, shareholder entity names, share percentages, total share counts, and share classes:

| Shareholder ID | Shareholder Name | Share Percentage | Shares Held | Share Class |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Dr. Rajesh Naidoo | 18.0% | 180,000 | Ordinary |
| 2 | Cedar Health Holdings (Pty) Ltd | 15.0% | 150,000 | Ordinary |
| 3 | Dr. Johan van der Merwe | 12.0% | 120,000 | Ordinary |
| 4 | Naledi Trust | 11.0% | 110,000 | Ordinary |
| 5 | Thabo Holele | 10.0% | 100,000 | Ordinary |
| 6 | Sarah Botha | 9.0% | 90,000 | Ordinary |
| 7 | Dr. Ahmed Kara | 8.0% | 80,000 | Preferential |
| 8 | Naledi Zulu | 7.0% | 70,000 | Ordinary |
| 9 | Michael Roberts | 6.0% | 60,000 | Ordinary |
| 10 | Dr. Vikram Chetty | 4.0% | 40,000 | Preferential |


### 3.4 Milestone 4: Vulnerability 2 — SQL Input Handling Flaw in Staff Login (`/staff/login.php`)

Accessing the staff portal login form at `https://medirozahospital.com/staff/login.php` presents authentication fields for Staff ID and Password. 

Testing input validation on the login form via HTTP POST parameters demonstrated unescaped input evaluation:

```http
POST /staff/login.php HTTP/2
Host: medirozahospital.com
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:140.0) Gecko/20100101 Firefox/140.0
Content-Type: application/x-www-form-urlencoded

username=' OR 1=1 -- -&password=test
```

Submitting a boolean SQL condition into the `username` parameter modified backend query logic (`SELECT * FROM staff WHERE username = '' OR 1=1 -- -' AND password = ...`). Because the boolean condition evaluates to true and trailing verification is commented out, authentication was bypassed. The server returned `HTTP/2 200 OK` and rendered the staff portal session content (`Mediroza CMS 1.4.2`).


### 3.5 Milestone 5: Vulnerability 3 & 4 — Unrestricted Access Control and PDF Password Analysis (Patient Medical Reports)

#### Access Control Mechanics in Patient Portal
Navigating to `https://medirozahospital.com/patient/portal.php` rendered the lab reports interface. The interface presented direct download options for patient pathology laboratory reports:
*   `Pathology Report - S. Dlamini` (Lab Ref `LR-2024-1187`)
*   `Pathology Report - P. Reddy` (Lab Ref `LR-2024-1192`)
*   `Pathology Report - E. Thompson` (Lab Ref `LR-2024-1205`)

Inspection of download link attributes revealed files were served via static paths without authorization controls: `patient_report_1.pdf`, `patient_report_2.pdf`, and `patient_report_3.pdf`. Requests could download these PDF reports directly without active portal authentication.

#### Cryptographic Analysis and Password Verification
Opening downloaded PDF files prompted for a password. To evaluate the encryption strength protecting these medical records, hash extraction was performed using `pdf2john` tools.

The command executed to extract hash signatures was:
`perl /usr/share/john/pdf2john.pl ~/Downloads/patient_report_1.pdf > ~/PDF-Audit/pdf.hash`

An offline dictionary check was performed using John the Ripper (`john`) against the hash file:
`john --wordlist=/usr/share/john/password.lst ~/PDF-Audit/pdf.hash`

The password verification process identified the document passwords:
*   `patient_report_1.pdf`: Password = `123456`
*   `patient_report_2.pdf`: Password = `password`
*   `patient_report_3.pdf`: Password = `!@#$%^&`

#### Decrypted Medical Report Information
Unlocking the PDF documents revealed Pathology Laboratory Reports from Mediroza General Hospital (14 Cedar Avenue, Johannesburg, South Africa).

The specific medical data identified in the decrypted reports is detailed below:

| Report File | Patient Name | Patient ID & DOB | Lab Reference | Referring Physician | Diagnostic Metrics Identified |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`patient_report_1.pdf`** | Sipho Dlamini | ID: `MG-P-10231`<br>DOB: `1984-06-12` (Male) | `LR-2024-1187` | Dr. Anita Naicker | **White Cell Count**: 11.8 x10^9/L (**HIGH**, Ref: 4.0-11.0). Haemoglobin 13.9, Platelet 245, Fasting Glucose 5.4. |
| **`patient_report_2.pdf`** | Priya Reddy | ID: `MG-P-10244`<br>DOB: `1991-02-28` (Female) | `LR-2024-1192` | Dr. Johan van der Merwe | **Total Cholesterol**: 6.4 mmol/L (**HIGH**). **LDL Cholesterol**: 4.1 mmol/L (**HIGH**). **Triglycerides**: 1.8 mmol/L (**HIGH**). |
| **`patient_report_3.pdf`** | Emily Thompson | ID: `MG-P-10258`<br>DOB: `1978-09-03` (Female) | `LR-2024-1205` | Dr. Ahmed Kara | Serum Pathology Laboratory Panel and medical reference diagnostic entries. |


---

## 04 Risk Rating

To prioritize remediation efforts, each identified vulnerability has been evaluated and assigned a risk rating based on the Common Vulnerability Scoring System (CVSS v3.1) standard.

The risk matrix and technical justifications for each finding are detailed below:

| Vulnerability Title | CVSS v3.1 Score | Severity Rating | Primary CVSS Vector | Justification & Impact Analysis |
| :--- | :--- | :--- | :--- | :--- |
| **SQL Input Handling in Staff Portal Login** | **9.8** | **CRITICAL** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` | Allows unauthenticated remote actors to bypass login security completely, access internal CMS administrative interfaces, and potentially view, modify, or delete backend database contents. |
| **Broken Access Control in Patient Portal** | **8.6** | **HIGH** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` | Allows unauthenticated external actors to enumerate and download confidential medical laboratory reports in bulk without session verification. Presents severe breach of patient medical privacy. |
| **Public Database Backup Exposure (`/old/`)** | **7.5** | **HIGH** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` | Exposes internal staff personnel records (National ID numbers, salaries, phone numbers) and corporate shareholder structures. High risk of identity theft, targeted social engineering, and financial fraud. |
| **Weak PDF Encryption & Predictable Passwords** | **7.5** | **HIGH** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` | Enables rapid offline password recovery of encrypted patient reports due to weak user passwords (`123456`, `password`), neutralizing document-level protection mechanisms. |
| **DMARC Policy Misconfiguration (`p=none`)** | **5.3** | **MEDIUM** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N` | Lacks email spoofing enforcement, allowing external actors to send email communications appearing to originate from `@medirozahospital.com`. |


---

## 05 Recommendations and Remediation

### 5.1 Remediation Roadmap
To mitigate the security risks identified during this assessment, Mediroza General Hospital should implement technical remediations categorized by urgency:

*   **Immediate Action (0-48 Hours)**:
    1. Remove public `/old/` directory and SQL backup files from web host.
    2. Implement Parameterized Queries on `/staff/login.php`.
    3. Restrict access to direct PDF downloads in Patient Portal.

*   **Short-Term Remediation (1-2 Weeks)**:
    4. Enforce session authentication and role-based access controls for patient reports.
    5. Mandate strong PDF encryption (AES-256) and complex passphrases.
    6. Disable web server directory indexing across all hosts.

*   **Long-Term Hardening (1 Month)**:
    7. Update DMARC policy from monitoring mode (`p=none`) to enforcement mode (`p=reject`).
    8. Implement Web Application Firewall inspection rules.
    9. Establish automated vulnerability scanning and security maintenance procedures.

### 5.2 Actionable Technical Remediation Steps

#### 1. Fix SQL Input Handling in Staff Login (`/staff/login.php`)
*   **Action**: Replace dynamic SQL string concatenation with prepared statements using Parameterized Queries (PDO or MySQLi in PHP).
*   **Implementation Example (PHP PDO)**:
    ```php
    $stmt = $pdo->prepare("SELECT id, full_name, password_hash FROM staff WHERE email = :email");
    $stmt->execute(["email" => $userInputEmail]);
    $user = $stmt->fetch();

    if ($user && password_verify($userInputPassword, $user["password_hash"])) {
        // Authenticate session securely
    }
    ```

#### 2. Remediate Directory Listing and Secure Backup Storage
*   **Action**: Immediately delete the public `/old/` directory and remove all `.sql` backup files from web-accessible locations.
*   **Action**: Disable web server directory indexing in LiteSpeed / Apache `.htaccess`:
    ```apache
    Options -Indexes
    ```
*   **Action**: Store system and database backups in encrypted, offline, or dedicated secure storage buckets located completely outside the web server document root (`/var/www/html/`).

#### 3. Implement Robust Access Control Protections (`/patient/portal.php`)
*   **Action**: Remove static file paths for PDF document access. Implement a secure server-side controller script that validates user session state and enforces Role-Based Access Control (RBAC).
*   **Action**: Ensure patient user accounts can only request and download lab reports associated with their verified User ID.
*   **Action**: Utilize cryptographically secure, short-lived random tokens (UUID v4) for download authorization rather than sequential static file names (`patient_report_1.pdf`).

#### 4. Upgrade PDF Encryption Standards & Password Complexity
*   **Action**: Upgrade PDF document protection algorithms to AES-256 bit encryption.
*   **Action**: Eliminate predictable standard passwords (`123456`, `password`). Generate random, high-entropy passphrases for document encryption, or deliver reports via secure, authenticated web portals rather than password-protected attachments.

#### 5. Enforce Email Security (DMARC Policy Upgrade)
*   **Action**: Update the DMARC TXT record for the domain from monitoring (`p=none`) to an active enforcement policy (`p=quarantine` initially, progressing to `p=reject`).
*   **Implementation**: Configure the `_dmarc` TXT record with `v=DMARC1; p=reject;`.

## Evidence
![alt text](<Screenshot (252)-1.png>) ![alt text](<Screenshot (253)-1.png>) ![alt text](<Screenshot (255)-1.png>) ![alt text](<Screenshot (256)-1.png>) ![alt text](<Screenshot (257)-1.png>) ![alt text](<Screenshot (258)-1.png>) ![alt text](<Screenshot (259)-1.png>) ![alt text](<Screenshot (260)-1.png>) ![alt text](<Screenshot (261)-1.png>) ![alt text](<Screenshot (262)-1.png>) ![alt text](<Screenshot (263)-1.png>) ![alt text](<Screenshot (264)-1.png>) ![alt text](<Screenshot (265)-1.png>) ![alt text](<Screenshot (266)-1.png>) ![alt text](<Screenshot (267)-1.png>) ![alt text](<Screenshot (268)-1.png>) ![alt text](<Screenshot (269)-1.png>) ![alt text](<Screenshot (279)-1.png>) ![alt text](<Screenshot (281)-1.png>) ![alt text](<Screenshot (282)-1.png>) ![alt text](<Screenshot (283)-1.png>) ![alt text](<Screenshot (284)-1.png>) ![alt text](<Screenshot (285)-1.png>) ![alt text](<Screenshot (286)-1.png>) ![alt text](<Screenshot (287)-1.png>) ![alt text](<Screenshot (288)-1.png>) ![alt text](<Screenshot (289)-1.png>) ![alt text](<Screenshot (290)-1.png>) ![alt text](<Screenshot (291)-1.png>) ![alt text](<Screenshot (292)-1.png>) ![alt text](<Screenshot (293)-1.png>) ![alt text](<Screenshot (294)-1.png>) ![alt text](<Screenshot (295)-1.png>) ![alt text](<Screenshot (296)-1.png>) ![alt text](<Screenshot (297)-1.png>) ![alt text](<Screenshot (298)-1.png>) ![alt text](<Screenshot (299)-1.png>) ![alt text](<Screenshot (300)-1.png>) ![alt text](<Screenshot (301)-1.png>) ![alt text](<Screenshot (302)-1.png>) ![alt text](<Screenshot (305)-1.png>) ![alt text](<Screenshot (306)-1.png>) ![alt text](<Screenshot (307)-1.png>) ![alt text](<Screenshot (308)-1.png>) ![alt text](<Screenshot (310)-1.png>) ![alt text](<Screenshot (311)-1.png>) ![alt text](<Screenshot (312)-1.png>) ![alt text](<Screenshot (313)-1.png>) ![alt text](<Screenshot (314)-1.png>) ![alt text](<Screenshot (315)-1.png>) ![alt text](<Screenshot (316)-1.png>) ![alt text](<Screenshot (317)-1.png>) ![alt text](<Screenshot (318)-1.png>) ![alt text](<Screenshot (319)-1.png>) ![alt text](<Screenshot (320)-1.png>) ![alt text](<Screenshot (321)-1.png>) ![alt text](<Screenshot (322)-1.png>) ![alt text](<Screenshot (324)-1.png>) ![alt text](<Screenshot (325)-1.png>) ![alt text](<Screenshot (327)-1.png>) ![alt text](<Screenshot (328)-1.png>) ![alt text](<Screenshot 2026-11-24 100500-1.png>)