Evidence

This directory contains the technical evidence collected during the PortSwigger Web Security Academy lab "User ID controlled by request parameter."

Lab: https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter

Evidence 1 — Original HTTP Request

Shows the initial authenticated request containing the legitimate user's identifier (Wiener).

Evidence 2 — Modified HTTP Request

Shows the modification of the "id" parameter to target another user's account (Carlos), while preserving the original authenticated session.

Evidence 3 — Server Response

Demonstrates that the server returns Carlos's account information despite the request being sent using Wiener's authenticated session.

Security and Disclosure Precautions

Session cookie values and the exposed API key have been redacted to prevent the disclosure of sensitive information in this public portfolio.
