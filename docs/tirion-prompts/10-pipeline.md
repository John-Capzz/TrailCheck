# Task 10: pipeline, recovery and commands

Create `src/pipeline/stages.ts`, `src/pipeline/workflow.ts`, `src/pipeline/runner.ts`,
`src/state/supervisor.ts`, tests in `test/unit/pipeline.test.ts` and `test/integration/recovery.test.ts`;
replace the `run` and `resume` placeholders.

Stages per issue, in order: `eligibility`, `setup`, `scout`, `acceptance_test` (two tries), `baseline` (three
runs), `examiner`, `implement`, `verify`, `quality`, `verdict`. When the first solution is oversized, one more
`implement`/`verify` with a request for the smallest fix. One retry after a failed `verify`.

- `workflow.ts` builds one Omega workflow per issue with `defineWorkflow` and `toolStep`, run by
  `AgentWorkflowRunner`. Every checkpoint event is saved with `StateDb.saveCheckpoint` before the next stage.
- Every stage goes through `beginStep`/`completeStep`, so a finished stage is never repeated. An
  interrupted stage starts again in a new candidate workspace.
- A stage that no longer matters because the verdict is already settled is stored as `not_needed` with
  the reason, never as passed.
- Baseline: assertion failures and other errors are told apart from the test runner's own report.
- Verify: restore the acceptance test from the private copy, compare its hash, run it, then the existing suite.
- The verdict stage only calls `decide`. Its result is stored with `finishItem` and a `verdict` record.
- `QuotaExhaustedError` leaves the item unfinished for a later pass in the same run; the final report
  shows it as incomplete.
- The worker holds the lease, renews it, and writes a heartbeat every 15 seconds with issue, stage, last
  completed step and time since progress. The heartbeat line is also printed.
- `run` starts a supervisor that starts the worker, and restarts it at most five times after a crash,
  recording each restart as a `recovery` record. `resume --run <id>` takes over an expired lease, removes that
  run's stale containers and continues. Both refuse to run beside a live worker.
- SIGINT and SIGTERM stop cleanly after recording state.
- Candidate changes and private tests stay in the data folder and never enter reports.

Recovery test: with fake model, Tirion and SonarQube adapters, kill the worker with SIGKILL during every
stage, resume, and prove no completed stage ran twice and the final verdicts match an uninterrupted run.
