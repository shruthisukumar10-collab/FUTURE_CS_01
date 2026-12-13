# FUTURE_CS_01: Vulnerability Assessment Report

**Internship:** Future Interns, Cyber Security Track

**Task:** 1, Vulnerability Assessment Report for a Live Website

**Author:** Shruthi B

## Overview
A passive vulnerability assessment of demo.testfire.net, a
deliberately vulnerable demo banking site published by HCL for
security testing. Findings are rated Low / Medium / High, explained
in simple business language, and paired with clear fixes.

## Contents
- `Vulnerability_Assessment_Report.pdf`: the full report
- `Task 1/`: evidence screenshots (01 to 05)

## Summary of Findings
| Risk | Count |
|---|---|
| High | 0 |
| Medium | 4 |
| Low | 7 |
| Informational | 3 |

Key issues: login page served over HTTP, missing anti-CSRF tokens,
missing browser security headers, exposed API documentation.

Good controls found: HTTPS is available, and most ports are
filtered by a firewall.

## Scope Note
Testing was passive only, on a site built for practice. No attacks,
logins or form submissions were made.

## Tools
Nmap, OWASP ZAP (passive), Firefox, Canva (report design)
