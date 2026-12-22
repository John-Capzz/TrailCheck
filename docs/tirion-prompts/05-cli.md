# Task 05: command line

Create `bin/trailcheck.ts`, `src/cli/main.ts`, `src/cli/doctor.ts`, `src/cli/report.ts`,
`test/unit/cli.test.ts`.

`bin/trailcheck.ts` starts with `#!/usr/bin/env node`, calls `main(process.argv.slice(2), io)` and sets
`process.exitCode`. `main` returns the exit code and writes only through `io` (`out`, `err`, `env`, `cwd`).

- `trailcheck doctor`: checks Node >= 24, `git`, `docker` daemon, `tirion` on PATH, whether
  `NVIDIA_API_KEY` is set (only "set" or "not set", never the value), and that `.trailcheck/` is
  writable. Commands run through an injected `exec` using an argument array, never a shell. Prints one
  line per check with `ok` or `FAIL`; exit 0 only when all pass.
- `trailcheck report --run <id>`: reads `.trailcheck/state.db` and prints a Markdown summary: items by
  status and the model-call summary. Unknown run or missing database: message on stderr, exit 1. Never
  create a database when none exists.
- `trailcheck run`, `resume` and `demo`: print `not available until milestone M2` on stderr, exit 3.
- `--help` or no arguments: usage, exit 0. Unknown command: usage on stderr, exit 2.

Tests cover each command, exit codes, and that a fake key value never appears in any output.
