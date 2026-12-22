# Task 02: verdict engine

Create `src/verdict/engine.ts` and `test/unit/verdict.test.ts`.

The engine is a pure function. It never calls a model, reads a file or looks at the clock.

```ts
export const VERDICTS = ["Skipped", "Setup broken", "Needs detail", "Unproven",
  "Possibly already fixed", "Bigger than labelled", "Ready"] as const;
export type Verdict = (typeof VERDICTS)[number];
export const MAX_FILES = 3;
export const MAX_LINES = 80;
export interface Attempt {
  passed: boolean;            // acceptance test and existing tests pass
  testIntact: boolean;        // acceptance test hash unchanged
  changedFiles: number;       // excludes acceptance-test files
  changedLines: number;       // excludes acceptance-test lines
  minimalRequested: boolean;  // this attempt was asked for the smallest fix
}
export interface Evidence {
  eligibility: { eligible: boolean; reasons: string[] };
  setup?: { ok: boolean; detail: string };
  acceptanceTest?: { valid: boolean; attempts: number; missingInformation: string[] };
  baselineRuns?: ("pass" | "assertion_failure" | "error")[];
  examiner?: { decision: "accept" | "dispute" | "needs_detail"; notes: string[] };
  attempts?: Attempt[];
  quality?: "passed" | "failed" | "unavailable";
  infrastructureFailure?: string;
}
export type Decision =
  | { status: "verdict"; verdict: Verdict; rule: string; reasons: string[] }
  | { status: "incomplete"; reasons: string[] };
export function decide(evidence: Evidence): Decision;
```

Rules, first match wins. "incomplete" is a run status, never a verdict.

1. Not eligible -> `Skipped`, reasons copied from eligibility.
2. `infrastructureFailure` set -> incomplete.
3. `setup` missing -> incomplete. `setup.ok` false -> `Setup broken`.
4. `acceptanceTest` missing -> incomplete. `missingInformation` not empty -> `Needs detail`.
   `valid` false: with `attempts >= 2` -> `Needs detail`, otherwise incomplete.
5. Examiner decision `needs_detail` -> `Needs detail`.
6. `baselineRuns` missing or fewer than 3 -> incomplete. All `pass` -> `Possibly already fixed`.
   Anything other than all `assertion_failure` -> `Unproven` (flaky or invalid baseline).
7. `examiner` missing -> incomplete. Decision `dispute` -> `Unproven`.
8. `attempts` missing or empty -> incomplete. A solution counts only when `passed` and `testIntact`.
   No solution counts -> `Unproven`.
9. `quality` missing or `unavailable` -> incomplete. `failed` -> `Unproven`.
10. An attempt is oversized when `changedFiles > MAX_FILES` or `changedLines > MAX_LINES`.
    If any counting solution is not oversized -> `Ready`.
    Otherwise, if an attempt with `minimalRequested` exists -> `Bigger than labelled`.
    Otherwise incomplete, because the second look is still owed.

The examiner can block `Ready` but its `accept` alone never produces `Ready`.

Tests: every verdict; every incomplete path; exact limits (3 files and 80 lines are allowed, 4 files
or 81 lines are not); examiner `accept` with any other evidence missing or failing is never `Ready`;
the input object is not mutated.
