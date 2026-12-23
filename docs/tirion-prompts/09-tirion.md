# Task 09: Tirion worker

Create `src/workers/tirion.ts` and `test/unit/tirion.test.ts`. Launch Tirion through Omega's
`SubagentSupervisor`, `createShellSubagentProfile` and `LocalSandbox` with `inheritEnv: false`.

- Arguments: `--cd <dir> --prompt - --access workspace --prompt-permission-mode fail-on-ask
  --shell-sandbox required --allow-network=deny --no-subagents --max-model-requests 40
  --timeout <s> --format result-json`. The task goes to stdin.
- Environment: only `PATH`, `HOME`, `TIRION_HOME` and `NVIDIA_API_KEY` (through `secretEnv`).
- `writeAcceptanceTest(...)`: session 1. May create only `test/acceptance.test.js` and must state
  missing information in its final JSON answer instead of guessing.
- `attemptFix(...)`: session 2. Gets the issue and Scout's brief. It must never receive the acceptance
  test, its path or its text. A retry gets only the failure message of the acceptance run.
- Result: status, tirionSession, omegaSession, input and output tokens, duration, changed files. Exit 75 and
  provider failures become `ModelCallError` (`connection`, or `rate_limited` when stderr shows 429).
- Issue text is untrusted: same delimiter rule as Task 07.
- Never store the diff or the answer in reports; return them only to the caller.

Tests use a stand-in executable script: environment is limited, prompt arrives on stdin, the fix prompt
does not contain the acceptance test, exit codes are mapped, changed files outside the allowed set are flagged.
