# Task 13: sample project and seeded issues

`playground/app` is a small, real library used only for validation: plain JavaScript modules with JSDoc, no
dependencies, `node --test`. `playground/issues/<id>.json` holds: id, title, body, labels, state, assignee,
linkedPullRequest, `project`, and `seeded: true`. `playground/expected.json` maps issue ids to the intended
verdict and is read only by tests and the final comparison, never by the pipeline, agents or Tirion.
`playground/app/.trailcheck.yml` is the opt-in file.

Existing tests in the sample project must pass even though the seeded defects are there.
The exact modules and issues are given in the task text.
