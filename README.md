API Security Research 

Independent Technical Research | Web & API Security

About This Project 

This repository documents my practical research and technical investigations into modern Web API security.

My objective is to develop the ability to investigate unfamiliar applications, identify security weaknesses, validate their impact, and document reproducible findings.

The research focuses primarily on access control vulnerabilities and business logic flaws.

Research Focus 1. API Broken Access Control Broken Object Level Authorization (BOLA) Insecure Direct Object References (IDOR) Broken Function Level Authorization (BFLA) Privilege Escalation Authorization Bypass 2. Business Logic Vulnerabilities Workflow manipulation Trust boundary weaknesses Inconsistent application logic Abuse of legitimate business functions 3. API Security Testing HTTP request and response analysis Authentication and authorization testing API endpoint investigation Security behavior analysis Methodology 

Each investigation follows a structured approach:

Understand the application's normal behavior. Map relevant endpoints and application workflows. Observe HTTP requests and responses. Formulate security hypotheses. Design and perform controlled tests. Validate vulnerabilities and assess their impact. Document evidence and remediation recommendations. Tools & Technologies Burp Suite Community Edition Browser Developer Tools HTTP / HTTPS cURL Python / Requests Git & GitHub Research Documentation 

Each documented investigation aims to include:

Research objective Application behavior Technical observations Security hypothesis Testing procedure Evidence and results Impact assessment Remediation recommendations Learning Resources PortSwigger Web Security Academy OWASP API Security Top 10 HackerOne Bugcrowd Ethical Scope 

All practical testing is conducted in authorized environments, including intentionally vulnerable applications and permitted security testing programs.

No unauthorized testing is intended.

Current Status 

Actively developing.

This repository is a continuous record of my technical learning, experiments, and progress in Web and API security research.

Understand the application. Question its assumptions. Validate its security.

