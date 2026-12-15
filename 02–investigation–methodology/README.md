API Investigation Methodology

1. Purpose

This document defines a structured methodology for investigating unfamiliar Web applications and APIs.

The objective is to understand application behavior, identify security weaknesses, validate their impact, and produce reproducible security findings.

2. Investigation Phases

Phase 1 — Application Mapping

- Understand the application's purpose.
- Identify user roles.
- Explore available functionalities.
- Observe normal application behavior.

Phase 2 — Endpoint Discovery

- Identify API endpoints.
- Examine HTTP methods.
- Identify parameters and resources.
- Observe endpoint relationships.

Phase 3 — HTTP Traffic Analysis

- Inspect HTTP requests and responses.
- Analyze headers, cookies and parameters.
- Identify relevant application state.
- Compare normal and modified requests.

Phase 4 — Authentication Analysis

- Understand authentication mechanisms.
- Identify session management behavior.
- Examine token handling.
- Observe authentication boundaries.

Phase 5 — Authorization Testing

- Compare access between different user roles.
- Test object-level authorization.
- Test function-level authorization.
- Investigate possible privilege escalation.

Phase 6 — Vulnerability Validation

- Formulate security hypotheses.
- Design controlled test cases.
- Reproduce suspicious behavior.
- Verify whether the weakness is exploitable.

Phase 7 — Impact Assessment and Reporting

- Determine security impact.
- Collect reproducible evidence.
- Explain exploitation conditions.
- Recommend appropriate remediation.

3. Core Tools

- Burp Suite Community Edition
- Browser Developer Tools
- cURL
- Python Requests
- Git and GitHub

4. Research Principles

- Observe before testing.
- Understand before exploiting.
- Validate before reporting.
- Never confuse an unexpected response with a confirmed vulnerability.
- Conduct testing only in authorized environments.

5. Current Status

Methodology under development.
