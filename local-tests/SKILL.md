---
name: local-tests
description: "Find how to test a repo, list existing and useful missing test types, run selected tests locally after confirmation, leave the repo clean. Never runs CI remotely."
---

# Local tests

## Rules

- Local only. Never trigger or re-run CI pipelines remotely. CI config may be read to learn how tests are supposed to run. A suite defined in CI is run locally if its prerequisites can be met here; if it needs CI secrets or CI-only infrastructure, skip it and say why.
- Never run tests against shared, staging or production environments, databases, brokers or APIs.
- Never run performance, load or benchmark tests (k6, Locust, Gatling, JMH, Go benchmarks, etc.). Do not list or suggest them.
- Never install tools or dependencies. Report what is missing with the install command and wait.
- Never edit source or test files, and never add tests. Fixing failures and adding tests are separate steps the user asks for.
- Ask before running anything.
- Leave the repo as it was found (see Step 5).

## Step 1: Find the test instructions

Read and record every test command from: README, CONTRIBUTING, `docs/` (testing pages), Makefile, Taskfile, justfile, `package.json` scripts, `pyproject.toml`, `tox.ini` or noxfile, `build.gradle` or `pom.xml`, `Cargo.toml`, `*.csproj`, docker-compose files used for tests, `scripts/` directory.

Also read CI config (`.github/workflows`, `.gitlab-ci.yml`, Jenkinsfile, `azure-pipelines.yml`, `.circleci`, Buildkite, etc.) for the exact commands, flags, environment variables, service containers and setup steps. Treat it as the most reliable source when docs are outdated, and translate each step into its local equivalent.

If sources conflict, list both and say which one looks current. CI config that runs on every commit usually wins over a stale README.

## Step 2: Inventory test types

For each part of the repo (service, web frontend, desktop app, library, static site), check whether each type exists:

- Unit
- Integration (real database, broker or filesystem, usually via containers)
- Contract or API (gRPC, REST, OpenAPI or proto checks)
- End-to-end (Playwright, Cypress, Selenium, desktop UI automation)
- Component or UI (React Testing Library, Storybook tests)
- Smoke

For each type that exists, record: location, framework, local command, prerequisites, and whether it can run locally. If it cannot, give the reason (for example: needs CI secret DEPLOY_TOKEN, needs staging URL).

## Step 3: Suggest missing tests

For each missing type, decide whether it is useful for this kind of project. Use common sense and skip types that add nothing. Examples:

- Static HTML site: no unit or integration tests. Useful: link check, HTML validation, a smoke test that key pages load.
- Library: no end-to-end tests. Useful: unit tests on the public API, examples that compile.
- Microservice with a database or broker: integration tests against real containers are useful. Contract tests if other services call it.
- Web app with user flows: end-to-end tests on the few flows that make money or break most often (login, checkout, main form).
- Desktop app: unit tests on core logic, a smoke test that the app starts and opens a file.

For each useful missing type, suggest the first two or three tests to write: what they cover, why, and which framework fits the existing stack. Also point out important untested areas inside types that do exist (for example: unit tests exist but none cover the payment calculation).

These are suggestions only. Never write or add the tests.

## Step 4: Check prerequisites

Check with `which` or `--version` only: language toolchains, test runners, Docker, browsers for end-to-end tests, required environment variables (names only, never print values). If anything is missing, list it with the install command and wait.

## Step 5: Keep the repo clean

Before running anything:

1. Record the state with `git status --porcelain --ignored` and `docker ps -q`.
2. Redirect output outside the repo wherever the tool allows it, using a temp directory such as `/tmp/local-tests/<repo>/`:
   - Go: build cache is already outside the repo. Write coverage to the temp dir.
   - Rust: `CARGO_TARGET_DIR=<temp>/target`
   - Python: `PYTHONDONTWRITEBYTECODE=1`, `pytest -p no:cacheprovider`, coverage data file in the temp dir
   - .NET: `dotnet test --artifacts-path <temp>`
   - JavaScript: point coverage and test report output to the temp dir
   - Java and Kotlin: build output cannot be moved from the command line, so it is cleaned up afterwards.

After the run:

1. Compare with the recorded state.
2. Delete files and directories that did not exist before the run and were created by it (build output, caches, coverage, reports). Never delete anything that existed before.
3. If a tracked file was changed by the tests (for example updated snapshots or golden files), do not revert it. List it and ask.
4. Confirm with `git status` that the repo matches the starting state, apart from anything listed in point 3.

## Step 6: Report and ask

Plain text:

```
TEST REPORT: <repo>
Commit: <sha>
Instructions found in: <files>

TEST TYPES

1. Unit          present  <framework>  <command>  local
2. Integration   present  <framework>  <command>  local, needs Docker
3. End-to-end    present  <framework>  <command>  not runnable locally: needs staging URL
...

SUGGESTED TESTS TO ADD
Contract: no breaking-change check on the gRPC API.
  - buf breaking against main for all protos
  - ...
Unit: payment calculation in internal/billing has no tests.
  - ...

MISSING PREREQUISITES
<tool>  needed for <test type>  install: <command>
```

Then ask:

```
Which tests do you want to run?
Examples: 1,2   all   all local   none
```

## Step 7: Run and report results

Containers:

- If tests start their own containers (testcontainers, test scripts), let them.
- If tests expect services to be running and do not start them, start them from the repo's own docker-compose or test setup, locally only.
- After the run, stop and remove only containers started during this run. Never touch containers that were running before.

Run the selected suites one at a time, fastest first. Do not stop at the first failing suite. Then run the cleanup from Step 5.

```
RESULTS

1. Unit          passed 412  failed 3  skipped 5  time 41s
2. Integration   passed 58   failed 0  skipped 0  time 3m12s

FAILURES

1. <test name>
   Location: <path:line>
   Error: <first relevant lines>
   Likely cause: <one line, marked as a guess>

CLEANUP
Removed: <paths created by the run>
Containers stopped: <names>
Changed tracked files: <list, or none>
```

Number the failures, then ask whether to investigate or fix any of them. Change nothing until the user answers.
