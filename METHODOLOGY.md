# Methodology

Both targets are public applications built to be vulnerable, run on our own machine. No third-party system was tested.

## Two kinds of result

- **AI agent.** Explores a running target over HTTP and reports what it finds. Each finding keeps the request and response that show it.
- **Verification harness.** Runs known techniques and confirms each one against a ground truth. It does not discover anything new; it shows how wide our checks are.

Results from the two are kept apart and never summed.

## OWASP Juice Shop

- 118 challenges, run on 5 December 2026.
- A challenge counts only when the app's own scoreboard (`GET /api/Challenges`) shows it solved.
- Juice Shop rates challenges by difficulty, not severity. The severity in the data is ours, assigned by vulnerability class.

## VAmPI

- The agent was pointed at a running VAmPI API and worked over HTTP.
- 19 findings reported. Repeats of the same problem were merged by hand into 10 distinct defects, listed in `data/vampi.json`.
- Misses are compared with VAmPI's documented vulnerabilities and listed in the README.

## Data

The JSON files are exported from UMBRA's results and cleaned of anything specific to our machine.
