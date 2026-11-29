# Web Application Firewall (WAF) Bypass Techniques & Effectiveness Report

**Date:** 29-11-2026  
**Security Researcher:** Krishan Kumar  
**Task:** Week 8 - Task 2 (Web Application Firewall Bypass Techniques)  
**Test Environment:** ModSecurity v3 (OWASP CRS) & Reverse Proxy Lab  

---

## 1. Executive Summary
Web Application Firewalls (WAFs) act as a critical perimeter defense layer, yet signature-based and regex-driven rule sets often fail when there is a **parsing discrepancy** between the WAF and the backend application. In this research task, multiple WAF evasion strategies were tested across **SQL Injection**, **Cross-Site Scripting (XSS)**, and **Command Injection / Path Traversal** vectors. The findings demonstrate that while WAFs effectively block automated commodity scanners, attackers can bypass weak rules using encoding, obfuscation, and protocol-level manipulation—proving that WAFs must complement, rather than replace, secure coding.

---

## 2. How WAFs Detect Attacks & Where They Fail
Modern WAFs inspect HTTP headers, query strings, and request bodies using:
* **Regular Expression (Regex) Signatures:** Matching known attack keywords (`UNION SELECT`, `<script>`, `../`).
* **Anomaly Scoring (e.g., OWASP CRS):** Assigning risk points to suspicious characters until a blocking threshold (e.g., Paranoia Level 1–4) is crossed.

**Root Causes of WAF Bypasses:**
1. **Normalization Mismatch:** The backend web server decodes or normalizes inputs (e.g., double URL decoding, SQL versioned comments) *after* the WAF has already inspected the raw payload.
2. **Incomplete Blacklists:** Blocking `<script>` tags while overlooking newer HTML5 tags (`<svg>`, `<details>`, `<math>`) and event handlers (`ontoggle`, `onpointerover`).
3. **Protocol & Content-Type Confusion:** Switching request formats (e.g., from `application/x-www-form-urlencoded` to `multipart/form-data` or JSON with Unicode escapes) where WAF parsing rules are less strict.

---

## 3. Bypass Techniques & Effectiveness Evaluation

| Bypass Technique | Target Vulnerability | Mechanism | Effectiveness Rating |
| :--- | :--- | :--- | :--- |
| **Inline Versioned Comments (`/*!50000...*/`)** | SQL Injection | Breaks regex keyword matching while MySQL still executes the SQL logic. | **High** |
| **Alternative Whitespace (`%0A`, `%09`, `/**/`)** | SQL Injection | Replaces standard spaces (`%20`) expected by basic regex signatures. | **High** |
| **HTML5 Tags & Backticks (`` `<svg/onload=confirm`1`>` ``)** | Cross-Site Scripting | Evades `<script>` and parentheses `()` filters using ES6 template literals. | **High** |
| **HTML Entity & Hex Encoding (`&#x61;`)** | Cross-Site Scripting | Bypasses string matching; browser decodes entities inside attribute contexts. | **Medium–High** |
| **HTTP Parameter Pollution (HPP)** | SQLi / Access Control | Splits payload across duplicate parameters (`?id=1&id=2`) merged by backend. | **Medium** |
| **Double URL Encoding (`%252e%252e%252f`)** | Path Traversal | Evades single-pass decoding WAFs when backend performs recursive decoding. | **Medium** |
| **Shell Wildcards & Quote Splitting (`c'a't /e?c/p*`)** | OS Command Injection | Breaks static file path signatures while Linux Bash resolves wildcards cleanly. | **High** |

---

## 4. Defensive Recommendations (Hardening WAF & Applications)
1. **Fix Vulnerabilities at the Code Level:** Never rely solely on a WAF. Use **Parameterized Queries (Prepared Statements)** for SQL, **context-aware output encoding** for XSS, and **strict allowlist validation** for file paths.
2. **Increase WAF Paranoia Level & Normalization:** Configure ModSecurity / cloud WAFs to enforce multi-pass URL/HTML normalization *before* rule evaluation and tune Paranoia Levels (PL2/PL3) to catch obfuscated encodings.
3. **Enforce Strict Content-Type & Schema Validation:** Reject unexpected `Content-Type` headers, duplicate HTTP parameters (HPP), and malformed JSON/XML bodies at the API gateway/WAF edge.
4. **Enable Positive Security Model (Allowlisting):** Define strict expected data types (e.g., numeric-only regex `^[0-9]+$` for ID parameters) rather than relying solely on negative signature blacklists.
