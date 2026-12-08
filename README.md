# UMBRA benchmarks

We check websites and APIs for security problems. Our tool is **UMBRA by CastelDazur**, AI-assisted security-testing software that runs on our own machine. Every finding is checked by hand before it reaches you.

Below are its results on two public applications built to be vulnerable, so you can judge it before you talk to us.

**Want your site, shop or API checked? [Start with a free express check](https://castel.studio/services/c/security-check/?utm_source=github&utm_medium=readme&utm_campaign=umbra-benchmarks)**

## Results, December 2026

| Target | What ran | Result |
|---|---|---|
| [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) | Verification harness | **99 of 118** challenges confirmed |
| [VAmPI](https://github.com/erev0s/VAmPI) | AI agent | **19 findings** reported |

The two numbers measure different things and are not added together.

### OWASP Juice Shop: 99 of 118

The verification harness works through the app's challenges with a library of known techniques. A challenge counts only when Juice Shop's own scoreboard marks it solved, so there is no self-grading.

This shows the breadth of our checks. It is **not** the AI agent finding 99 vulnerabilities on its own.

Severity: 13 critical, 53 high, 20 medium, 13 low. Data: [`data/juice-shop.json`](data/juice-shop.json).

### VAmPI: 19 findings

The AI agent tested a running VAmPI API over HTTP. It reported 19 findings, which cover 10 distinct defects: the agent sometimes reports the same problem twice in different words. Among them: SQL injection, mass assignment to admin, changing another user's password, JWT forgery with a hardcoded key, and an exposed debug console.

What it missed in this run:

- `DELETE /users/v1/{username}` without admin rights
- ReDoS in email validation
- unauthenticated listing of `GET /users/v1`

We list misses on purpose. A report that only shows wins tells you little about what was not checked.

Data: [`data/vampi.json`](data/vampi.json).

## What you get from an audit

- **A summary for decision makers.** What is at risk, in plain words: customer data, accounts, payments, downtime.
- **Details for developers.** For each problem: where it is, how to reproduce it, how serious it is, and a concrete fix.
- **A re-test.** After you fix, we check the fixes and update the report.

Findings are described in the terms security teams use: CWE, OWASP Top 10:2025, OWASP WSTG test IDs and CVSS 4.0 scores.

See a **[sample report](sample-report.md)**, written from a run on OWASP Juice Shop.

## How we work

- **Active testing only with written permission** from the owner of the site, within an agreed list of targets and an agreed time window. The outside check looks only at what is already public.
- **Nothing destructive.** No denial of service, no deleting or changing data, no social engineering, no testing of third-party platforms you do not control.
- **Your data stays with us.** Testing runs on our machine in France (EU). A second AI model double-checks findings, and before anything is sent to it, personal data, credentials and tokens are masked on our machine.
- **Every finding is reproduced by hand.** If we cannot reproduce it, it is not in your report.
- **Confidential by default.** The report goes only to you. Nothing is published without your written consent.

## Services

| Service | Price |
|---|---|
| **[External website security check](https://castel.studio/services/c/security-check/?utm_source=github&utm_medium=readme&utm_campaign=umbra-benchmarks).** Your site through an attacker's eyes, looking only at what is public | express check free, full external diagnosis from 390 € |
| **[Penetration test, with your written permission](https://castel.studio/services/c/pentest/?utm_source=github&utm_medium=readme&utm_campaign=umbra-benchmarks).** 1 domain, up to 3 subdomains and 1 test account; re-test included | from 990 € |
| **[Website security monitoring](https://castel.studio/services/c/security-monitoring/?utm_source=github&utm_medium=readme&utm_campaign=umbra-benchmarks)** | from 49 € / month |

Exact scope and price depend on your site; current details are on each service page. Results summary on our site: [security benchmarks case](https://castel.studio/cases/security-benchmarks/?utm_source=github&utm_medium=readme&utm_campaign=umbra-benchmarks).

**[Get in touch](https://castel.studio/services/c/security-check/?utm_source=github&utm_medium=readme&utm_campaign=umbra-benchmarks)** and tell us what you want checked. Please do not send passwords or details of a suspected weakness in the first message.

## Further reading

- [Website security check: what it covers](https://castel.studio/blog/website-security-check/?utm_source=github&utm_medium=readme&utm_campaign=umbra-benchmarks)
- [OWASP Top 10 for small businesses](https://castel.studio/blog/owasp-top-10-small-business/?utm_source=github&utm_medium=readme&utm_campaign=umbra-benchmarks)
- [Penetration test vs vulnerability scan: which one you need](https://castel.studio/blog/penetration-test-vs-vulnerability-scan/?utm_source=github&utm_medium=readme&utm_campaign=umbra-benchmarks)
- [Security headers: what they are and how to check yours](https://castel.studio/blog/security-headers-website/?utm_source=github&utm_medium=readme&utm_campaign=umbra-benchmarks)
- [Website hacked? Signs and what to do in the first hours](https://castel.studio/blog/website-hacked-what-to-do/?utm_source=github&utm_medium=readme&utm_campaign=umbra-benchmarks)

## Repository

| File | What it is |
|---|---|
| [`sample-report.md`](sample-report.md) | Sample audit report (Juice Shop, three findings) |
| [`METHODOLOGY.md`](METHODOLOGY.md) | How the benchmark numbers were measured |
| [`data/`](data/) | Raw results as JSON |

Data and text: [CC BY 4.0](LICENSE).
