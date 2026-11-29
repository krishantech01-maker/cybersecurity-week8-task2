# Web Application Firewall (WAF) Bypass Techniques (Week 8 - Task 2)

## Overview
This repository contains the deliverables for **Week 8 - Task 2** of the Cyber Security Internship. The project explores how modern Web Application Firewalls (such as ModSecurity CRS, Cloudflare, and AWS WAF) inspect HTTP traffic, analyzes common signature-based detection weaknesses, and demonstrates **Proof-of-Concept (PoC) WAF evasion techniques** alongside defensive hardening recommendations.

## Repository Structure
* `docs/WAF_Bypass_Analysis_Report.md` - Comprehensive report analyzing WAF detection mechanisms, bypass methodologies, effectiveness ratings, and blue-team hardening strategies.
* `poc/waf_bypass_payloads.txt` - Categorized Proof-of-Concept (PoC) evasion payloads for SQL Injection (SQLi), Cross-Site Scripting (XSS), and Path Traversal / Command Injection.

## Tools & References Used
* **Testing & Proxy:** Burp Suite Community Edition (Repeater, Intruder, Decoder), OWASP ZAP
* **WAF Lab Environment:** ModSecurity v3 with OWASP Core Rule Set (CRS)
* **Methodology:** OWASP Web Security Testing Guide (WSTG) & PortSwigger Web Security Academy
