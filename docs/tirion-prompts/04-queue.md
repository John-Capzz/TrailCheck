# Task 04: model call queue

Create `src/model/queue.ts` and `test/unit/queue.test.ts`.

NVIDIA's free endpoint refuses simultaneous requests with HTTP 429 and sends no limit headers.
All model work, including a whole Tirion session, goes through one queue.

`ModelCallError extends Error` has declared fields `kind: "rate_limited" | "timeout" | "server" |
"connection" | "auth" | "invalid"` and `retryAfterMs: number | undefined`, set in its constructor
`(message, kind, retryAfterMs?)`. Do not use parameter properties.

```ts
export interface QueueOptions {
  minIntervalMs: number;      // default 3500, between starts
  maxRetries: number;         // default 6
  baseBackoffMs: number;      // default 5000, doubles each retry
  maxBackoffMs: number;       // default 120000
  now: () => number; sleep: (ms: number) => Promise<void>; random: () => number;
  onCall: (record: QueueRecord) => void;
  onWait: (wait: { reason: "pacing" | "backoff"; ms: number }) => void;
}
export class ModelQueue {
  constructor(options: Partial<QueueOptions>);
  run<T>(kind: string, task: () => Promise<{ value: T; inputTokens: number | null; outputTokens: number | null }>): Promise<T>;
}
export class QuotaExhaustedError extends Error {}
```

- One task at a time, first in first out. A failing task never blocks the ones after it.
- Retry only `rate_limited`, `timeout`, `server` and `connection`. `auth` and `invalid` fail at once.
- Wait `retryAfterMs` when given, otherwise exponential backoff plus up to 20% jitter, capped.
- After the last retry of a `rate_limited` task throw `QuotaExhaustedError`; otherwise rethrow.
- `onCall` runs once per attempt with kind, startedAt, latencyMs, outcome, tokens and retry number.
- `onWait` lets reports separate waiting from work. Never wait for any other reason.
- `run` takes an optional third argument `signal: AbortSignal`; aborting rejects a queued or waiting
  task at once and starts no further attempt.

Tests use a fake clock and never really sleep: order, one at a time, spacing, backoff sequence and cap,
retry-after, no retry on `auth`, exhaustion, a failure not blocking later tasks, one record per attempt, abort while queued and while backing off.
