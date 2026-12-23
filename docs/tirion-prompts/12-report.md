# Task 12: reports

Extend `src/cli/report.ts`; create `src/report/model.ts`, `src/report/markdown.ts`, `src/report/html.ts`,
`test/unit/report.test.ts`. `report --run <id> [--out <dir>]` writes `report.json`, `report.md`, `report.html`
and a redacted `events.jsonl`, all from one `ReportModel` built from the database.

Contents: "Fixture validation, not proof of accuracy on real projects" at the top; start, end and wall time;
active, model, rate-limited and idle time, each computed from records; verdict counts for all seven verdicts and
incomplete items; per issue: verdict, rule, reasons, each stage with status and tries, test outcomes, changed
file and line counts, quality result (gate name, analysis id, status, time), handoff hash and both agent run ids; model calls and tokens; retries,
errors, restarts and recovery events. The header also
shows the gate in use and `GATE_ASSUMPTION`. Never include a diff, solution text or acceptance-test text.
Escape every value in HTML and Markdown. No scripts and no remote resources.

Tests: the three formats agree, HTML escaping, time categories add up to wall time, no candidate text.
