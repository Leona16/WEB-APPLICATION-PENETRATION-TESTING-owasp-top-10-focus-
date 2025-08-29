Introduction

In this project, we will perform a penetration test on the OWASP Juice Shop, a deliberately insecure web application. The objective is to identify vulnerabilities from the OWASP Top 10, understand their impact, and explore mitigation strategies in a safe environment.

Pre-requisites

* Basic knowledge of web applications (login forms, input fields, HTTP requests).
* Familiarity with penetration testing tools.
* A Linux-based system (Kali Linux recommended).
* Lab Set-up and Tools
* Target Application: OWASP Juice Shop (Docker or Node.js installation).
* Operating System: Kali Linux.

Tools Used:

* Web browser (Chrome/Firefox)
* Burp Suite Community Edition
* OWASP ZAP
* Nmap

Exercises
Exercise 1: Setting Up OWASP Juice Shop

Steps:

Install Docker or Node.js on your system.

Run Juice Shop locally:

docker pull bkimminich/juice-shop
docker run -d -p 3000:3000 bkimminich/juice-shop

Access Juice Shop in a browser at http://localhost:3000.

Expected Output:
The Juice Shop homepage loads successfully and is ready for testing.

Exercise 2: Reconnaissance

Steps:

Use Nmap to scan the local system for open ports:

nmap -sV localhost

Open Burp Suite and configure the browser to route traffic through it.

Navigate through the Juice Shop application (login, signup, search, feedback).

Expected Output:

Identified endpoints such as /login, /search, /api/Users.

Intercepted requests visible in Burp Suite.

Exercise 3: Testing for SQL Injection

Steps:

Go to the login page.

Intercept the login request using Burp Suite.

Insert test payloads in the email or password fields.

Observe application responses.

Expected Output:
Unauthorized login is possible, demonstrating SQL Injection.
(Figure 1 & Figure 2 from report can be placed here).

Exercise 4: Testing for Cross-Site Scripting (XSS)

Steps:

Navigate to the feedback form or search bar.

Enter a script payload such as <script>alert(1)</script>.

Submit the input.

Expected Output:
A JavaScript alert box pops up, confirming XSS.
(Figure 4 from report).

Exercise 5: Testing for Broken Authentication

Steps:

Use Burp Suite Intruder to brute-force weak passwords.

Test account lockout policies.

Expected Output:
Weak accounts are accessible, proving Broken Authentication vulnerabilities.

Exercise 6: Testing for Sensitive Data Exposure & Misconfiguration

Steps:

Review API responses for sensitive data (e.g., credit card info in plain text).

Trigger errors by entering invalid input and observe stack traces.

Expected Output:

Sensitive data is revealed in API responses.

Debug information and error stack traces are visible (security misconfiguration).

Expected Outputs Summary

SQL Injection allows bypassing login.

XSS payload executes in browser.

Weak authentication policies enable brute force.

Sensitive data is exposed.

Error messages disclose server details.

Remediation

Use parameterized queries to prevent SQL Injection.

Apply input validation and output encoding for XSS.

Enforce strong password policies and enable MFA.

Encrypt sensitive data in storage and transit.

Disable debug mode and hide error stack traces.

Conclusion

This penetration testing project demonstrated multiple vulnerabilities in OWASP Juice Shop, closely aligned with OWASP Top 10 categories. It highlights the importance of secure coding practices, strong authentication, encryption, and continuous security testing to protect real-world applications