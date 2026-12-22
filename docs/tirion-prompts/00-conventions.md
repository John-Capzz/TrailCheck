# Conventions for every Tirion task

TrailCheck checks whether beginner-labelled issues are really suitable for newcomers.

- Node 24, ES modules, TypeScript run directly by Node (type stripping). No build step.
- Only erasable TypeScript syntax: no `enum`, no parameter properties, no namespaces.
- Relative imports include the `.ts` extension. Use `import type` for types.
- Use Node built-ins (`node:sqlite`, `node:test`, `node:assert/strict`, `node:fs`). Add no dependency.
- Small functions, explicit return types on exports, no `any`, no unused code.
- Tests use `node:test`, live in `test/unit/`, are named `*.test.ts`, need no network,
  use temporary directories, and clean up after themselves.
- Never print, store or log an environment variable's value that could be a credential.
- Change only the files the task names. Before finishing, run the tests the task names.
