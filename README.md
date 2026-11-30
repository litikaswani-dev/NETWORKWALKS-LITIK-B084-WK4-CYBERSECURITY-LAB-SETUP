# Week 4 — Mediroza Penetration Testing Report

**Networkwalks | Batch B082 | 30 November 2026**  
**Author:** Litik Aswani 
**Classification:** Confidential — instructor review only

## 1. Executive summary

This educational assessment examined the assigned hospital web application and practised document-security analysis using a local copy of the project brief. I configured a Kali Linux testing environment, verified HTTP traffic capture, documented public-facing authentication pages and observed a specific failed-login message. I did not retrieve restricted patient reports or employee records. The subsequently supplied official solution identifies seven findings, including three rated Critical. These are instructor-reported results, not independent exploitation claims.

## 2. Scope and methodology

The initial project brief described a five-day black-box assessment with no denial of service, social engineering or out-of-scope testing. Subsequent instructor instructions limited work to supplied project files and prohibited access to actual patient or employee records. Practical activity stopped at that boundary. The official solution was reviewed as a reference for the remaining milestones. The session recording was supplied but its spoken guidance was not independently reviewed for this report.

| Tool | Use |
| --- | --- |
| Kali Linux / VirtualBox | Isolated working environment |
| Burp Suite Community | HTTP request and response observation |
| QPDF | Local PDF encryption inspection and known-password decryption |
| PDFinfo / PDFtoText | PDF properties and text extraction |
| ExifTool | Document metadata inspection |
| John the Ripper | Installation verified; no cracking results claimed |

## 3. Findings and evidence

### M1 — Initial access

Public navigation and authentication forms were observed. A failed patient login returned `Username not found`, suggesting possible account enumeration. The response was captured in Burp Suite. This observation alone did not independently confirm differential responses or an authentication bypass. The official solution confirms enumeration and reports SQL injection and improper access to protected documents. No restricted records were downloaded by me.

### M2 — Data extraction

A local copy of the assignment brief was encrypted with a known practice password using QPDF. PDFinfo rejected access without a password; encryption inspection reported AESv3 (AES-256). Using the known password, I decrypted the practice copy, verified `Encrypted: no`, and extracted readable text. This demonstrates tool operation, not recovery of the three assigned reports. The official solution reports weak passwords on those reports.

### M3 — Data exposure

ExifTool identified metadata in the local practice document, including author, creation information and producing software. No sensitive backup or personnel information was retrieved. The official solution describes sensitive metadata, an exposed backup directory and plaintext confidential database information. These results are attributed to the instructor.

## 4. Risk ratings

The following ratings follow the official solution (page 4). They are not independently assigned CVSS scores.

| ID | Finding | Rating | Evidence status | Impact |
| --- | --- | --- | --- | --- |
| F01 | Username enumeration | Medium | Specific error observed; confirmed in solution | Account existence disclosure |
| F02 | SQL injection login bypass | Critical | Official solution only | Authentication compromise |
| F03 | Improper access control on patient PDFs | High | Official solution only | Confidential document exposure |
| F04 | Weak PDF passwords | High | Official solution only; local practice separate | Loss of document confidentiality |
| F05 | Sensitive PDF metadata | Medium | Official solution only; local practice separate | Disclosure of internal information |
| F06 | Directory listing and exposed backup | Critical | Official solution only | Exposure of internal files |
| F07 | Plaintext confidential database information | Critical | Official solution only | Exposure of employee and shareholder data |

## 5. Recommendations and remediation

| Finding | Recommended remediation |
| --- | --- |
| F01 | Return uniform authentication errors and apply appropriate rate limits. |
| F02 | Use parameterised queries and avoid exposing database errors to clients. |
| F03 | Enforce server-side authorisation on every document request; store documents outside the public web root. |
| F04 | Use strong unique passwords and appropriate encryption; do not rely on PDF passwords instead of access controls. |
| F05 | Remove unnecessary sensitive metadata and verify sanitised files before distribution. |
| F06 | Disable directory listing and move backups outside publicly accessible locations. |
| F07 | Restrict and encrypt backups; assess potential exposure and follow the organisation's incident-response process. |

## 6. Milestone completion

| Milestone | Independent work | Official solution |
| --- | --- | --- |
| M1 | Reconnaissance and failed-login observation; restricted access not attempted to completion | Reviewed |
| M2 | Local practice only; assigned reports not recovered | Reviewed |
| M3 | Local metadata practice only; confidential data not accessed | Reviewed |
| M4 | Report prepared | Findings and ratings incorporated |

## 7. Screenshot evidence

Screenshots are from my original work. Selected request details and identifiers are masked. Practice screenshots must not be interpreted as evidence of exploitation of the assigned system.


<details>
<summary>SS01 — Installed tools</summary>

![Installed tools](evidence/01_Environment_Setup.png)

</details>

<details>
<summary>SS02 — Burp Suite configuration</summary>

![Burp Suite configuration](evidence/02_Burp_Suite_Setup.png)

</details>

<details>
<summary>SS03 — Successful HTTP capture</summary>

![Successful HTTP capture](evidence/03_HTTP_Traffic_Capture.png)

</details>

<details>
<summary>SS04 — Target homepage</summary>

![Target homepage](evidence/04_Target_Homepage.png)

</details>

<details>
<summary>SS05 — Patient portal</summary>

![Patient portal](evidence/05_Patient_Portal.png)

</details>

<details>
<summary>SS06 — Failed authentication message</summary>

![Failed authentication message](evidence/06_Failed_Authentication.png)

</details>

<details>
<summary>SS07 — Authentication response (redacted)</summary>

![Authentication response (redacted)](evidence/07_Authentication_Response.png)

</details>

<details>
<summary>SS08 — Staff login page</summary>

![Staff login page](evidence/08_Staff_Login.png)

</details>

<details>
<summary>SS09 — Staff login response (redacted)</summary>

![Staff login response (redacted)](evidence/09_Staff_Login_HTTP_Response.png)

</details>

<details>
<summary>SS10 — Site map (redacted)</summary>

![Site map (redacted)](evidence/10_Website_Site_Map.png)

</details>

<details>
<summary>SS11 — Local practice encryption</summary>

![Local practice encryption](evidence/11_Practice_PDF_Encryption.png)

</details>

<details>
<summary>SS12 — Local practice decryption</summary>

![Local practice decryption](evidence/12_Practice_PDF_Decryption.png)

</details>

<details>
<summary>SS13 — Local practice text extraction</summary>

![Local practice text extraction](evidence/13_Practice_PDF_Content_Extraction.png)

</details>

<details>
<summary>SS14 — Local practice metadata</summary>

![Local practice metadata](evidence/14_Practice_PDF_Metadata.png)

</details>

## 8. References and limitations

- Networkwalks, *Week 4 Penetration Testing Project*, pp. 2–7.
- Networkwalks, *Mediroza General Hospital — Pentest Project Solution*, pp. 1–5, especially the findings table on p. 4.
- Instructor clarification, 29 November 2026: submit completed work using provided materials only.

The confidential source documents, credentials, restricted records and exploit instructions are not included. This report is intended for private instructor review, not public distribution.
