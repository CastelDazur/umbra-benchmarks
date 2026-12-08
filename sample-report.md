# Sample report: OWASP Juice Shop

> **This is a sample.** The target is [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) 20.5.0, an application built to be vulnerable, run on our own machine. It has no owner to notify and is never fixed, so the fix and re-test sections show what a client would receive, not real results. A client report covers every confirmed finding. This sample shows three.

## Audit details

| | |
|---|---|
| Target | OWASP Juice Shop 20.5.0, local copy |
| Type | Black-box web application and API assessment, no login |
| Testing date | 1 December 2026 |
| Auditor | CastelDazur |
| Tooling | UMBRA by CastelDazur, then manual reproduction of each finding |
| Standards | OWASP Top 10:2025, OWASP WSTG 4.2, CWE, CVSS 4.0 (3.1 vector alongside) |

## 1. Summary for decision makers

We tested the shop without an account, the way an outside attacker would see it.

**Overall state: weak.** The most serious problem: the product search passes what a visitor types straight into the database. An attacker could read or change data in it, including customer accounts.

The application also leaves its activity logs open to anyone, and its password-reset feature tells a stranger which email addresses have accounts.

| Severity | CVSS | Shown here |
|---|:---:|:---:|
| Critical | 9.0 to 10.0 | 1 |
| High | 7.0 to 8.9 | 0 |
| Medium | 4.0 to 6.9 | 2 |
| Low | 0.1 to 3.9 | 0 |

## 2. Scope

**In scope:** the Juice Shop web application and its API, without logging in.

**Out of scope:** denial of service, load testing, social engineering, anything after login, the host machine.

## 3. Findings

| ID | Finding | Severity | CVSS 4.0 | OWASP Top 10:2025 | CWE | WSTG |
|---|---|:---:|:---:|---|---|---|
| F-01 | SQL injection in product search | Critical | 9.3 | A05 Injection | CWE-89 | WSTG-INPV-05 |
| F-02 | Activity logs readable without login | Medium | 6.9 | A02 Security Misconfiguration | CWE-548 | WSTG-CONF-04 |
| F-03 | Account enumeration through password reset | Medium | 6.9 | A07 Authentication Failures | CWE-204 | WSTG-IDNT-04 |

## 4. Finding details

### F-01 SQL injection in product search

| | |
|---|---|
| Severity | Critical |
| CVSS 4.0 | 9.3 (`CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N`) |
| CVSS 3.1 | 9.8 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`) |
| OWASP Top 10:2025 | A05:2025 Injection |
| CWE | CWE-89: SQL Injection |
| WSTG | WSTG-INPV-05 |
| Component | `GET /rest/products/search?q=` |

**What is wrong.** The search term is inserted into a database query as text instead of being passed as a parameter.

**What it means for the business.** Anyone on the internet can change what the query does: read other tables, such as user accounts and password hashes, or change data. No account is needed.

**How to reproduce.**

```http
GET /rest/products/search?q=test' HTTP/1.1
Host: <target>
```

A single quote breaks the query: the server answers `500` with an `SQLITE_ERROR` message. A safe application returns an empty result. We stopped at this proof and did not extract data.

**How to fix.** Use parameterised queries in the search handler, for example `WHERE name LIKE ?` with the term bound as a value. Do not return database errors to the client.

**How the fix is checked.** The same request returns `200` with an empty list, and quote and comment characters in the search term no longer change the result.

### F-02 Activity logs readable without login

| | |
|---|---|
| Severity | Medium |
| CVSS 4.0 | 6.9 (`CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:N/SC:N/SI:N/SA:N`) |
| CVSS 3.1 | 5.3 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`) |
| OWASP Top 10:2025 | A02:2025 Security Misconfiguration |
| CWE | CWE-548: Exposure of Information Through Directory Listing |
| WSTG | WSTG-CONF-04 |
| Component | `GET /support/logs` |

**What is wrong.** The log folder is served to the public with a file listing, and the access logs inside can be downloaded.

**What it means for the business.** Logs show who visited, from which addresses, and which pages and API calls exist. That helps an attacker plan the next step and may expose visitors' personal data, which is a GDPR issue.

**How to reproduce.**

```http
GET /support/logs HTTP/1.1
Host: <target>
```

The server answers `200` with a list of log files.

**How to fix.** Remove the route, or put it behind administrator authentication. Store logs outside the web root.

**How the fix is checked.** The same request returns `401`, `403` or `404`.

### F-03 Account enumeration through password reset

| | |
|---|---|
| Severity | Medium |
| CVSS 4.0 | 6.9 (`CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:N/SC:N/SI:N/SA:N`) |
| CVSS 3.1 | 5.3 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`) |
| OWASP Top 10:2025 | A07:2025 Authentication Failures |
| CWE | CWE-204: Observable Response Discrepancy |
| WSTG | WSTG-IDNT-04 |
| Component | `GET /rest/user/security-question?email=` |

**What is wrong.** For a registered email the endpoint returns the account's security question. For an unknown email it returns an empty object.

**What it means for the business.** A stranger can test a list of addresses and learn who your customers are. That list feeds targeted phishing and password guessing.

**How to reproduce.** Request the endpoint with an address you registered for the test, then with one that does not exist, and compare the two answers.

**How to fix.** Return the same response for known and unknown addresses, and send the reset step by email only. Rate-limit the endpoint.

**How the fix is checked.** Both requests return identical responses.

## 5. What was done well

The sample covers only problems. A client report also lists what is set up correctly, so you know what not to touch.

## 6. Disclosure timeline

For a client this section records: ownership verified, testing finished and report sent, fixes deployed and re-tested, and, only if you agree, approval of a published case study.
