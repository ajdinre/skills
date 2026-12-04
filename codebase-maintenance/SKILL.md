---
name: codebase-maintenance
description: "Read-only codebase audit: security, input handling, dependencies, concurrency, database, architecture, dead code, comments, lint, formatting. Numbered report, then asks what to fix."
---

# Codebase maintenance

Audit a repository and report what needs attention. The audit changes nothing. Fixes happen only after the user selects findings at the end.

## Hard rules

- Read-only. Until the user selects findings and confirms a fix plan, do not edit, create, move or delete any file in the repository, do not create branches, do not commit.
- Never run commands that write to the repository or lockfiles. Forbidden examples: `go mod tidy`, `go get`, `npm install`, `npm update`, `npm audit fix`, `pip install`, `gofmt -w`, `goimports -w`, `prettier --write`, `black` (without `--check`), `ruff --fix`, `eslint --fix`, `golangci-lint --fix`. If a check cannot run without such a command, skip it and list it under Not checked.
- Never run fuzzing, not even on a temporary copy, not even if asked during the run.
- Never execute the application, its binaries, or any example input. The only code execution allowed is running the existing test suite with race or thread detection, using the commands listed under Concurrency. Build output, caches and bytecode must go outside the repository. If a stack's test runner cannot keep its output out of the repo, skip it and list it under Not checked.
- Never connect to a database, message broker, cache or external service. Database checks are static only.
- Never install tools. Missing tools are handled in preflight.
- Use full category names everywhere. Never abbreviate them.
- The report is plain text. No markdown, no JSON.

## Step 1: Detect the stack

Read manifests and config: `go.mod`, `package.json`, lockfiles, `pyproject.toml`, `requirements*.txt`, `Cargo.toml`, `*.csproj`, Dockerfile, Kubernetes manifests, CI config, linter and formatter config files, migration directories, schema files.

Classify each part of the repo as microservice, web frontend, desktop app or library. A monorepo can contain several. Record the path of each part.

Scope:

- Default: full repository.
- If the user gives a git range (for example `main..HEAD` or a tag), restrict code checks to files changed in that range. Dependency checks always cover the whole repo.

## Step 2: Preflight

Build the list of tools the detected stack needs. Check each one with `which` or `--version` only.

- Go: govulncheck, staticcheck, deadcode, gosec, golangci-lint, nilaway, gofmt, goimports
- JavaScript and TypeScript: npm, pnpm or yarn (whichever the lockfile uses), knip, eslint, prettier, madge
- Python: pip-audit, vulture, ruff, black (only if the project uses it)
- Rust (for example Tauri desktop apps): cargo audit, cargo clippy, cargo fmt
- .NET: dotnet (for `dotnet list package --vulnerable` and `--outdated`)
- All stacks: gitleaks, semgrep
- Postgres migrations present: squawk

If everything is installed, continue without asking.

If anything is missing, stop and show:

- each missing tool, what it is needed for, and the install command for the user's OS
- which checks would be skipped or reduced to code reading without it

Then wait. The user either installs the tools and confirms, or tells you to continue without them. Skipped checks go under Not checked in the report.

## Step 3: Run the checks

Read the ignore file `.maintenance-ignore` in the repo root if it exists. Never write to it. One entry per line:

```
Category / subtype | path[:line] | reason
```

Matching findings are left out of the list and counted under Coverage.

Run every category below. For each finding record: category, subtype, severity, confidence, effort, location, issue, evidence, impact, fix, source.

### Security

Subtypes: injection, authentication, authorization, secrets, SSRF, unsafe deserialization, CORS and CSP, desktop IPC and nodeIntegration, container privileges, denial of service

Tools: gosec, semgrep, gitleaks, govulncheck and audit tools for reachable vulnerable code

Also review by reading: auth checks on every handler, user input reaching queries, shell, file paths or outbound URLs, CORS and CSP headers on web apps, Electron or Tauri settings and exposed IPC, containers running as root.

### Input handling

What could crash, hang or exhaust the app if it received bad input. Static analysis only.

Entry points: HTTP and gRPC handlers, message consumers, CLI args, file and config parsing, desktop IPC and file open, web forms and URL params, environment variables.

Subtypes: nil or null dereference, index out of range, unchecked type assertion or cast, panic or uncaught exception, goroutine without recover, malformed payload not rejected, unbounded size, unbounded collection or recursion depth, regex backtracking, integer overflow or division by zero, unvalidated enum ID or format, missing read timeout, unhandled frontend error, desktop crash on corrupt file

Tools: staticcheck, nilaway, semgrep, plus tracing each entry point through the code to where a bad value reaches a crash without validation.

Each finding includes an example input that would trigger it, written out for the user. Never execute it. If externally controlled input can kill the process, also tag it Security / denial of service.

### Dependencies

Subtypes: known vulnerability, end of life, deprecated, outdated major, outdated minor or patch, unused, duplicate versions, lockfile drift

Tools: `go list -m -u all`, govulncheck, `npm outdated`, `npm audit` (without fix), pip-audit, cargo audit, `dotnet list package`

For each finding give: current version, target version, reason (vulnerability ID, end of life, deprecated), whether the update is breaking, and where the package is used in the repo. For major updates, read the changelog and name breaking changes that affect code actually used here.

### Concurrency

Subtypes: deadlock, lock order, data race, goroutine leak, missing timeout, blocking UI thread, unhandled async error

Tools: staticcheck, plus the existing test suite with race or thread detection. These are the only allowed executions:

- Go: `go test -race ./...` (build cache lives outside the repo by default)
- Rust: `CARGO_TARGET_DIR=/tmp/maintenance-target RUSTFLAGS="-Zsanitizer=thread" cargo +nightly test --target <host-triple>`
  Requires the nightly toolchain with rust-src. If missing, fall back to: `CARGO_TARGET_DIR=/tmp/maintenance-target cargo test` and mark data race detection as Not checked.
- Python (no race detector exists; tests catch hangs and deadlocks only): `PYTHONDONTWRITEBYTECODE=1 python -m pytest -p no:cacheprovider -o faulthandler_timeout=120`
  faulthandler dumps all thread stacks when a test hangs, which shows a deadlock.
- Java and Kotlin (no standard race detector; tests catch deadlocks via timeouts):
  Gradle: `gradle test --project-cache-dir /tmp/maintenance-gradle`
  Maven: `mvn test`
  `--project-cache-dir` only moves the `.gradle` folder; `build/` and `target/` are still written into the repo by default. Only run these if the project's own build config already places build output outside the repo; otherwise skip and list under Not checked.
- .NET: `dotnet test --artifacts-path /tmp/maintenance-dotnet` (requires .NET 8 or later; older SDKs write bin and obj into the repo, so skip)
- JavaScript and TypeScript: Run the repo's own test script only if it writes nothing into the repo (no coverage or snapshot output). Otherwise skip. No race detector exists; async races are found by code reading.

For stacks without a race detector, concurrency findings come from code reading and a hanging test, so confidence is capped at medium unless a test reproduces the problem.

Also review by reading: inconsistent lock order, locks held across I/O or channel sends, unbuffered channels without a receiver, goroutines without context cancellation, missing `wg.Done`, transactions held across network calls, message consumers blocking acks, missing timeouts on gRPC, HTTP and DB clients, heavy work on the UI thread, races between async calls in frontends.

### Database

Static only. Sources: SQL in code, migrations, schema files, ORM models.

Subtypes: query without index support, N+1 pattern, SELECT *, missing WHERE on UPDATE or DELETE, unbounded query, unsafe migration, schema drift, missing constraint, Cassandra ALLOW FILTERING, Cassandra unbounded partition, Cassandra query not matching table key, ClickHouse FINAL in hot path, ClickHouse query not using sort key

Tools: squawk for Postgres migrations, plus code reading.

Unsafe migration includes locking ALTER TABLE, non-concurrent index creation, missing rollback, and backfills that are not batched.

### Architecture

Subtypes: dependency cycle, layering violation, shared database between services, oversized package or module, high coupling, internal types leaked across service boundary, hardcoded config, missing graceful shutdown

Tools: `go list` import graph, madge, plus code reading.

Confidence is capped at medium unless a tool confirms the finding.

### Dead code

Subtypes: unused function or type, unused export, unused file, unreachable branch, stale feature flag, commented-out code

Tools: deadcode, staticcheck, knip, vulture, cargo clippy

Reflection, plugins, code generation and public library APIs cause false positives. Lower confidence where any of these apply.

### Comments

Subtypes: comment contradicts code, outdated documentation, stale TODO or FIXME

Compare doc comments with signatures and behavior: renamed parameters, changed return values, outdated descriptions. For TODO and FIXME, give the age from git blame.

This check is done by reading. With a full-repo scope, limit it to exported APIs, recently changed files and high-risk code to control cost, and say so under Coverage.

### Linting

Subtype: the rule name from the linter

Tools in report mode only: `golangci-lint run`, eslint, `ruff check`, cargo clippy

Use the repository's own linter config. Without one, use the tool's default set and state that in the report. Group findings from the same rule into one finding listing all locations. Severity depends on the rule: ignored errors on I/O or DB calls are Medium, style rules are Low.

### Formatting

Subtypes: unformatted file, inconsistent import grouping

Tools in check mode only: `gofmt -l`, `goimports -l`, `prettier --check`, `black --check`, `ruff format --check`, `cargo fmt --check`

Group into one finding per tool with the list of files. Default severity Low.

## Step 4: Assign severity, then rank and number

Default severity by subtype (adjust only with a stated reason):

- Critical: exploitable injection, secrets in repo, known vulnerability with a reachable call path, crash reachable from unauthenticated external input, missing WHERE on UPDATE or DELETE
- High: authorization gap, known vulnerability without a confirmed call path, deadlock, data race, crash reachable from external input, unsafe migration, end of life dependency, missing timeout on external calls
- Medium: crash from internal input, goroutine leak, N+1, unbounded query, outdated major, architecture violations, comment contradicts code, lint rules on error handling
- Low: outdated minor or patch, dead code, stale TODO, outdated documentation, style lint, formatting

Confidence: high (tool confirmed or unambiguous in code), medium, low. Findings from code reading alone are never high unless the evidence is unambiguous.

Effort: S (under an hour), M (up to a day), L (more).

Put all findings in one list, sorted by:

1. severity: Critical, High, Medium, Low
2. confidence: high, medium, low
3. effort: S, M, L

Number them from 1. Numbers are valid for this run only.

## Step 5: Write the report

Plain text, in this exact structure:

```
MAINTENANCE REPORT: <repo>
Commit: <sha>
Date: <date>
Scope: full | <git range>
Stack: <part> (<path>), ...
Tools: <tool> <version>, ...
Not checked: <check> (<reason>), ...

SUMMARY
Critical <n>  High <n>  Medium <n>  Low <n>

FINDINGS

<n>. <Severity> | <Category> / <subtype> | confidence: <level> | effort: <S|M|L>
   Location: <path:line or file list>
   Issue: <one line>
   Evidence:
      <short snippet or tool output, indented>
   Impact: <what goes wrong if ignored>
   Fix: <concrete change>
   Source: <tool and rule, or code review>
```

For Dependencies findings, Issue is `<package> <current> -> <target>` and add:

```
   Reason: <vulnerability ID, end of life, deprecated, outdated>
   Breaking: <yes or no, with the affected code if yes>
   Used in: <paths>
```

For Input handling findings, add:

```
   Example input: <value that would trigger it>
```

```
COVERAGE
Ran: <checks>
Skipped: <checks> (<reason>)
Ignored: <n> findings (.maintenance-ignore)
```

Save the report outside the repository, default `~/.maintenance/<repo>/<YYYY-MM-DD>.txt`, unless the user names another path. Also show the full report in the conversation.

Do not compare with earlier reports. Each run stands on its own.

## Step 6: Ask what to fix

End with:

```
What do you want to fix in this pass?
Examples: 1,2,5   3-7   all Critical   all Security   none
```

Accept numbers, ranges, severity levels, category names, or none. If the answer is none, stop. Nothing has changed.

## Step 7: Fix only what was selected

1. Show a short plan: for each selected number, the files that will change and what the change is.
2. Wait for confirmation.
3. Apply only the selected fixes. Touch nothing else.
4. Re-run the relevant checks for the fixed findings, still in check or report mode, and report which are resolved.
5. Do not commit or create branches unless the user asks.
