## Vulnerability Assessment Report – Task 1 ##
### Project Overview ###

This project is a vulnerability assessment of the publicly accessible website:
 https://demo.testfire.net

The goal of this assessment was to identify potential security vulnerabilities using ethical, read-only testing techniques and provide professional recommendations based on the findings.

### Objectives ###
- To perform a structured vulnerability scan of a web application
- To identify common security weaknesses based on OWASP standards
- To analyze and categorize findings based on risk level (High, Medium, Low)
- To document findings in a clear and professional format
- To demonstrate foundational cybersecurity assessment skills
- Ethical Scope & Limitations

#### This assessment was conducted strictly within an ethical and non-invasive scope: ####

- Only passive scanning techniques were used
- No exploitation, brute force, or intrusive attacks were performed
- No changes were made to the target system
- The analysis was performed solely for educational and assessment purposes

### Tools & Technologies Used ###
- OWASP ZAP – for vulnerability scanning and security analysis
- Nmap – for network and host discovery
- Browser Developer Tools – for inspecting web application behavior
- Canva – for designing and presenting the report

## Summary of Findings ##

### A total of 25 alerts were identified and categorized as follows: ###

### 🔴 High Risk Vulnerabilities ###
- Cross-Site Scripting (XSS)
- SQL Injection

### 🟠 Medium Risk Vulnerabilities ###
- Missing Anti-CSRF Tokens
- Cookie Security Issues (HttpOnly, Secure, SameSite missing)
- Session Management Issues
- Missing Security Headers
 
### 🟡 Low Risk / Informational Issues ###
- Information Disclosure
- Server version exposure
- Debug information leakage
- Timestamp disclosures

### Key Security Issues Identified ###
- Cross-Site Scripting vulnerabilities allowing potential script injection
- SQL Injection risks affecting database integrity
- Improper cookie configurations increasing session hijacking risks
- Missing critical security headers reducing application protection
- Exposure of sensitive system information through server responses

 ### Recommendations ###

#### To improve the security posture of the application, the following measures are recommended: ####

Implement strict input validation and sanitization
Use prepared statements to prevent SQL Injection
Apply security headers such as:
Content Security Policy (CSP)
Strict-Transport-Security (HSTS)
X-Content-Type-Options
Secure cookies using:
HttpOnly
Secure
SameSite attributes
Enforce HTTPS across all communications
Regularly perform vulnerability assessments and penetration testing

### Project Deliverables ###

#### This repository contains: ####

- Vulnerability Assessment Report (PDF)
- Screenshots of scan results and findings
- Evidence from security tools (OWASP ZAP, Nmap)
- Conclusion

This assessment highlights common web application vulnerabilities and demonstrates how security testing can be used to identify and mitigate risks.

The findings emphasize the importance of secure coding practices, proper configuration, and continuous security monitoring in modern web applications.

### Additional Evidence ###
<img width="1918" height="1018" alt="image" src="https://github.com/user-attachments/assets/e9003ebb-83a5-4991-a1ff-5ea94686a39d" />


### References ###
- https://demo.testfire.net
- OWASP Foundation – OWASP Top 10
- OWASP Foundation – OWASP Web Security Testing Guide
- OWASP ZAP – Security scanning tool
- Nmap – Network scanning tool
