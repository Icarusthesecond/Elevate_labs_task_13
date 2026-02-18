# Task 13: API Security Testing & Vulnerability Assessment

## 🚩 Project Overview
This project focused on understanding and exploiting common vulnerabilities in REST APIs. Using **Postman**, I manually audited API endpoints to identify flaws in authentication, authorization, and input validation, mapping all findings to the **OWASP API Security Top 10**.

## 🛠️ Tools Used
* **Postman:** For constructing, modifying, and sending HTTP requests.
* **Target:** Simulated REST API Endpoints.

## 🔍 Methodology
The assessment involved manipulating standard HTTP requests to test server-side enforcement:
1.  **Authentication Testing:** Analyzed login mechanisms and bearer token generation.
2.  **Authorization Testing (BOLA/IDOR):** Modified resource IDs (e.g., `/api/users/1` to `/api/users/2`) to test if the API improperly served unauthorized data.
3.  **Input Validation:** Injected malformed payloads and malicious scripts into JSON bodies.
4.  **Rate Limiting:** Executed rapid, repetitive requests to check for `429 Too Many Requests` status codes.

## 📊 Key Findings
* **Broken Object Level Authorization (API1:2023):** Successfully accessed restricted data by manipulating URL parameters.
* **Unrestricted Resource Consumption (API4:2023):** Identified a lack of API rate limiting, exposing the server to brute-force and DoS attacks.
* **Insufficient Input Validation:** The API accepted arbitrary data types without sanitization.

## 🛡️ Remediation Strategies
1.  Validate user permissions for *every* object requested, not just at the login stage.
2.  Implement API Gateways to handle rate limiting and throttling.
3.  Enforce strict JSON schema validation and sanitize all inputs.

---
*Completed as part of the Elevate Labs Internship.*