# Task 01: scaffold

Create exactly these files:

1. `package.json`: name `trailcheck`, version `0.1.0`, `private: true`, `type: module`, license MIT,
   `engines.node` `>=24`, bin `trailcheck` -> `./bin/trailcheck.ts`. Scripts:
   - `typecheck`: `tsc --noEmit`
   - `test`: `node --test "test/**/*.test.ts"`
   - `test:coverage`: `node --test --experimental-test-coverage --test-coverage-include="src/**/*.ts"
     --test-reporter=spec --test-reporter-destination=stdout --test-reporter=lcov
     --test-reporter-destination=coverage/lcov.info "test/**/*.test.ts"` (one line)
   - `trailcheck`: `node bin/trailcheck.ts`
   Leave out `dependencies` and `devDependencies`; they are installed separately.
2. `tsconfig.json`: strict, target and lib ES2024, module and moduleResolution NodeNext, noEmit,
   allowImportingTsExtensions, erasableSyntaxOnly, verbatimModuleSyntax, noUnusedLocals,
   noUnusedParameters, noUncheckedIndexedAccess, types `["node"]`, include `bin`, `src`, `test`.
3. `.env.example`: comments explaining that `NVIDIA_API_KEY` belongs in the shell or a file outside
   the repository, with an empty value.

Append to `.gitignore`: `node_modules/`, `coverage/`, `.trailcheck/`, `key.env`.
