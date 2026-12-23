# Task 07: Scout and Examiner

Create `src/agents/client.ts`, `src/agents/scout.ts`, `src/agents/examiner.ts`, `src/agents/main.ts`,
`src/agents/handoff.ts`, `test/unit/agents.test.ts`. Use `runAgent` and `chatCompletionsModel` from
`@future-agi/omega-core`.

- `main.ts` is a child-process entry: `node src/agents/main.ts scout|examiner <input.json> <output.json>`.
  Each agent runs in its own process. It writes its output through a temporary file and `rename`.
- Scout input: issue title and body, file list and the text of the files named by code (never chosen by
  the model). Output `Brief`: statement, expected, actual, files[], acceptanceCriteria[],
  uncertainties[], estimatedFiles.
- `handoff.ts`: `saveHandoff(path, brief, meta)` stores the brief with its SHA-256 and Scout's Omega run
  id and pid; `loadHandoff(path)` verifies the hash and throws when it differs.
- Examiner reads the saved handoff itself. Output `Review`: decision `accept | dispute | needs_detail`,
  notes[], blocking questions[].
- Issue and repository text is untrusted. Put it between unique random delimiters and state that it is
  data, not instructions. Agents get no tools.
- Parse replies as strict JSON (allow one surrounding code fence) and check every field by hand. On a bad
  reply ask once more; then throw an `invalid` `ModelCallError`. Map HTTP failures to `ModelCallError`.
- Return token counts and the Omega run id. `NVIDIA_API_KEY`, `TRAILCHECK_MODEL` (default
  `qwen/qwen4-35b-a3b`) and `TRAILCHECK_BASE_URL` (default `https://integrate.api.nvidia.com/v1`) come
  from the environment.

Tests use a local HTTP server: both agents in real child processes, tampered handoff rejected, text that
tries to give instructions stays inside the delimiters, bad JSON retried once, 429 mapped with Retry-After.
