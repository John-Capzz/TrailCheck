# Task 03: durable state

Create `src/state/db.ts`, `src/state/journal.ts`, `test/unit/db.test.ts`, `test/unit/journal.test.ts`.

`StateDb` wraps `node:sqlite` `DatabaseSync`. Open with `journal_mode=WAL`, `synchronous=FULL`,
`foreign_keys=ON`, `busy_timeout=5000`. Every time value is an epoch-millisecond argument named `now`;
the class never reads the clock. Use prepared statements with bound values only.

Tables: `runs`, `items` (one per run and issue), `steps` (primary key run, issue, stage, attempt),
`checkpoints` (latest JSON per run and issue), `leases` (one per run), `heartbeats`, `model_calls`,
`records` (append-only: run, nullable issue, type, JSON, time).

```ts
class StateDb {
  constructor(path: string);
  createRun(runId: string, now: number): void;                       // no-op when it exists
  addItem(runId: string, issueId: string, now: number): void;        // no-op when it exists
  listItems(runId: string): { issueId: string; status: string }[];   // insertion order
  finishItem(runId: string, issueId: string, resultJson: string, now: number): void;
  beginStep(key: StepKey, now: number): { action: "run"; tries: number } | { action: "skip"; resultJson: string };
  completeStep(key: StepKey, resultJson: string, now: number): void;
  saveCheckpoint(runId: string, issueId: string, json: string, now: number): void;
  loadCheckpoint(runId: string, issueId: string): string | undefined;
  acquireLease(runId: string, owner: string, ttlMs: number, now: number): boolean;
  renewLease(runId: string, owner: string, ttlMs: number, now: number): boolean;
  releaseLease(runId: string, owner: string): void;
  heartbeat(runId: string, stateJson: string, now: number): void;
  lastHeartbeat(runId: string): { at: number; stateJson: string } | undefined;
  addRecord(runId: string, issueId: string | null, type: RecordType, json: string, now: number): void;
  listRecords(runId: string, type?: RecordType): { issueId: string | null; type: RecordType; json: string; at: number }[];
  listSteps(runId: string): StepRow[];  // key, status, tries, startedAt, finishedAt, resultJson
  recordModelCall(call: ModelCall): void;
  modelCallSummary(runId: string): ModelCallSummary;
  close(): void;
}
```

- `StepKey` is `{ runId, issueId, stage, attempt }`.
- A completed step always returns `skip` with its saved result. An interrupted step returns `run`
  and increases `tries`. Completing a completed step again with the same result is a no-op; with a
  different result it throws. Completing a step that never began throws.
- `acquireLease` is atomic: it succeeds only when there is no lease, it has expired, or the owner
  already holds it. `renewLease` fails when another owner holds it or it has expired.
- `RecordType` is `agent_run | evidence | verdict | error | recovery | wait | process`. Records are never
  updated or deleted.
- `ModelCall`: runId, issueId (nullable), kind, model, endpoint (URL without credentials), startedAt, latencyMs, outcome
  (`ok`, `rate_limited`, `timeout`, `error`), inputTokens, outputTokens (both nullable), retry.
- `ModelCallSummary`: calls, ok, rateLimited, timeouts, errors, inputTokens, outputTokens,
  medianLatencyMs, maxLatencyMs (latencies over `ok` calls, null when there are none).

`Journal` appends one JSON object per line and calls `fsync` for each append.
`new Journal(path, secrets: string[])`; `append(event)` replaces every non-empty secret in the
serialised line with `[REDACTED]`; `Journal.read(path)` returns the parsed events and ignores one
incomplete final line, but throws on a corrupt earlier line. When opening a file that does not end in
a newline, truncate the incomplete final line first.

Tests: reopen the database file and prove completed steps are skipped and interrupted ones run again;
two `StateDb` objects on one file cannot both take the lease; lease expiry; checkpoint replacement;
summary numbers; redaction; torn final line; corrupt middle line.
