User ID Controlled by Request Parameter

1. Laboratory Information

- Platform: PortSwigger Web Security Academy
- Category: Access Control Vulnerabilities
- Vulnerability: Insecure Direct Object Reference (IDOR) / Broken Object Level Authorization (BOLA)
- Difficulty: Apprentice
- Tool: Burp Suite – Repeater
- Status: Solved independently

2. Objective

Understand how manipulating a user identifier in an HTTP request can allow an authenticated user to access another user's resources without proper authorization.

3. Vulnerability Overview

The application uses a user-controlled identifier to determine which user's information should be returned.

The vulnerability occurs when the server authenticates the requesting user but fails to verify whether that user is authorized to access the requested resource.

4. Testing Methodology

1. Authenticate using my own account.
2. Observe the HTTP requests using Burp Suite.
3. Identify the request containing the user identifier.
4. Send the request to Burp Suite Repeater.
5. Replace my user ID with another user's ID.
6. Preserve my original session cookie.
7. Resend the modified request.
8. Analyze the server response.

5. Security Impact

An attacker could potentially access information belonging to other users without authorization.

Depending on the exposed resources, this could result in:

- Unauthorized access to personal information.
- Privacy violations.
- Exposure of sensitive account data.

6. Root Cause

The server does not properly enforce object-level authorization.

Authentication establishes the identity of the user, but the application fails to verify whether that identity has permission to access the requested object.

7. Remediation

- Implement server-side authorization checks for every sensitive resource.
- Verify resource ownership or permissions before returning data.
- Apply authorization checks to read, update and delete operations.
- Never rely exclusively on client-side restrictions.

8. Key Lessons

This laboratory helped me understand the difference between authentication and authorization.

A valid session does not automatically grant access to every resource.

User-controlled identifiers must always be checked against the authenticated user's permissions.

9. Evidence

Screenshots and HTTP request/response evidence will be added here.