# UMBRA benchmarks

Results of UMBRA by CastelDazur, our AI-assisted security-testing tooling, on two public, intentionally vulnerable applications. December 2026.

| Target | What ran | Result |
|---|---|---|
| [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) | Verification harness | **99 of 118** challenges confirmed |
| [VAmPI](https://github.com/erev0s/VAmPI) | AI agent | **19 findings** reported |

The two numbers measure different things and are not added together.

## OWASP Juice Shop: 99 of 118

The verification harness works through the app's challenges with a library of known techniques. A challenge counts only when Juice Shop's own scoreboard marks it solved, so there is no self-grading.

This shows the breadth of our checks. It is **not** the AI agent finding 99 vulnerabilities on its own.

Severity: 13 critical, 53 high, 20 medium, 13 low. Data: [`data/juice-shop.json`](data/juice-shop.json).

## VAmPI: 19 findings

The AI agent tested a running VAmPI API over HTTP. It reported 19 findings, which cover 10 distinct defects: the agent sometimes reports the same problem twice in different words. Among them: SQL injection, mass assignment to admin, changing another user's password, JWT forgery with a hardcoded key, and an exposed debug console.

What it missed in this run:

- `DELETE /users/v1/{username}` without admin rights
- ReDoS in email validation
- unauthenticated listing of `GET /users/v1`

Data: [`data/vampi.json`](data/vampi.json).

## In a real audit

Every finding that goes into a client report is checked by hand first. How findings are counted: [METHODOLOGY.md](METHODOLOGY.md).

## License

Data and text: [CC BY 4.0](LICENSE).
