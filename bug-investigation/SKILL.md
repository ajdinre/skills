---
name: bug-investigation
description: "Investigate a bug from a symptom: locate the code path, rank numbered hypotheses, confirm with a local repro or bisect in a temp worktree, then ask which fix to apply."
---

# Bug investigation

## Rules

- No changes to the working tree until the user selects a fix and confirms the plan.
- Reproduction tests and git bisect run only in a temporary git worktree outside the repo (for example `/tmp/bug-investigation/<repo>-<timestamp>`), removed when done.
- Never connect to production, staging or shared systems. Use only logs, traces and data the user provides.
- Never run fuzzing or performance tests. Never install tools; list what is missing and wait.
- Ask before running anything that executes code.
- Plain-text output. Hypotheses, fix options and questions are numbered.

## Step 1: Understand the symptom

Input can be an error message, stack trace, log lines, failing test, ticket text or a description.

Restate in plain text:

```
Expected: <what should happen>
Actual: <what happens>
Where: <service, endpoint, screen, job>
Since: <version, commit or date, if known>
Frequency: <always, intermittent, under load, specific input>
```

If an essential detail is missing (for example which version or exact steps), ask once, in one message, then continue with what is known.

## Step 2: Locate the code path

1. Search for error strings, log messages, error codes and stack frame symbols.
2. Trace the path from the entry point (handler, consumer, CLI command, UI event) to the failure point.
3. Note every input, dependency and shared state the path touches.

## Step 3: Check recent changes

1. `git log` and `git blame` on the files in the path, focused on the period before the symptom started.
2. Recent dependency, config, schema and migration changes that affect the path.

## Step 4: Hypotheses

List numbered hypotheses, most likely first:

```
1. <one-line cause> | likelihood: high | effort to confirm: S
   Evidence for: <code, log or commit references>
   Evidence against: <what does not fit>
   How to confirm: <test, bisect, log check, question for the user>
```

Include at least one hypothesis outside the code (config, environment, data, dependency version) when the evidence allows it.

Then ask:

```
Which hypotheses do you want me to confirm?
Examples: 1   1,3   all   none
```

## Step 5: Confirm

For each selected hypothesis, in the temporary worktree:

1. Write a minimal reproduction test and run it.
2. If a known-good ref exists, offer git bisect between it and the bad ref, using the reproduction test as the check. Ask before starting.

Remove the worktree after confirmation. The user's working tree is never touched in this step.

## Step 6: Report

```
ROOT CAUSE
Hypothesis: <number and title>
Confidence: high | medium | low
Evidence: <reproduction result, bisect result, code references>
Introduced: <commit, if found>
Affected: <other code paths, services or data with the same problem>

FIX OPTIONS

1. <fix> | effort: S | risk: <what could break>
   Change: <files and what changes>
2. ...

Regression test: <what the test checks and where it would live>
```

Then ask:

```
Which fix do you want to apply? Include the regression test?
Examples: 1   2 with test   none
```

## Step 7: Fix only what was selected

1. Show the plan: files and changes.
2. Wait for confirmation.
3. Apply only the selected fix, and the regression test if selected.
4. Run the reproduction test and the tests covering the changed files.
5. Do not commit or create branches unless the user asks.
