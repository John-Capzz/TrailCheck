# Task 11: SonarQube check for a proposed fix

Create `src/sonar/client.ts`, `src/sonar/server.ts`, `src/sonar/quality.ts`, `test/unit/sonar.test.ts`.

SonarQube Cloud analyses TrailCheck's own code in CI. Proposed fixes must never be uploaded there, because the
cloud project is public. They are analysed by a local SonarQube Community Build container instead.

- `server.ts`: start or reuse the container `trailcheck-sonar` (`sonarqube:community` pinned by digest, 3 GB,
  `SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true`, port bound to 127.0.0.1 only, own Docker network). Wait for status `UP`
  for at most 4 minutes. On first start replace the default password with a random one stored with mode 600
  in the data folder. Never print it.
- `quality.ts`: one project per candidate with new-code definition `PREVIOUS_VERSION`. Scan the original code
  as version `base`, then the candidate as version `candidate`, then read
  `/api/qualitygates/project_status`. Scanner container: `sonarsource/sonar-scanner-cli` pinned by digest, 2 GB
  (1 GB hangs), source mounted read-only, `sonar.working.directory` under `/tmp`, a shared cache folder,
  `sonar.scm.disabled=true`, `sonar.qualitygate.wait=true`, `sonar.javascript.node.maxspace=1024`,
  token passed by environment name only. Time limit 180 seconds. Acceptance-test files are excluded.
- The gate name comes from `TRAILCHECK_QUALITY_GATE` and there is NO default. When it is unset, or the server
  has no gate with that name, the result is `unavailable` with the reason. Select that gate for the project and
  confirm that it was used.
- Map `OK` to `passed` and `ERROR` to `failed`. `NONE`, `WARN`, a missing result, a scan failure or a timeout
  is `unavailable`. Never map anything else to `passed`.
- Store the gate name, conditions, `ignoredConditions` and server version as evidence. Delete the candidate's
  project afterwards.

Tests use a local HTTP server and a fake command runner: every status mapping, unset gate, unknown gate, timeout,
the password and token never appear in output or evidence.

Images: `sonarqube@sha256:823d10b1fb7b1524c9abd339f13caefbe52a5d1e26f5b3d436099b0aa7e941dc`, `sonarsource/sonar-scanner-cli@sha256:8bb84373f00346f9a579adb7ccb2999f8cd050ab7167fa9ae08a16069de03c84`.
