# Task 08: sandbox and candidate workspaces

Create `src/sandbox/docker.ts`, `src/sandbox/workspace.ts`, `test/unit/sandbox.test.ts`,
`test/integration/docker.test.ts`.

`runInSandbox({ dir, command: string[], timeoutMs, writable?, signal? })` runs `docker run` with an argument array:
`--rm --network none --read-only --tmpfs /tmp:size=128m --cap-drop ALL --security-opt no-new-privileges
--pids-limit 256 --memory 1g --cpus 1 --user <uid>:<gid> --label trailcheck=<run> --name <unique>`,
the workspace mounted at `/work` (read-only unless `writable`), no `--env` taken from the host.
Image constant:
`node:24-slim@sha256:57701ab7c5e907b8a28c043c4ae5dad66156fc2016bc05602f07d688cf2c0202`. On timeout or abort, `docker kill` the container
by name. Return exit code, output capped at 64 KiB per stream, duration, timedOut.
`removeStaleContainers(run)` removes only containers carrying that run's label.

`workspace.ts` uses `git` with argument arrays, hooks disabled and no inherited Git environment:
- `prepareTarget(sourceDir, targetDir)`: copy a fixture project into a fresh standalone repository, one commit.
- `createCandidate(target, dir)`: a detached worktree, removing a leftover one at the same path first.
- `removeCandidate`.
- `diffSize(dir, exclude: string[])`: changed files and added plus deleted lines, untracked files
  included, excluding acceptance-test paths.
- `hashFile(path)`.

The integration test skips with a clear message when Docker is missing. It proves: no network, not root,
host environment absent, read-only root, timeout kills the container.
