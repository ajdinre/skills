---
name: repo-onboarding
description: "Read-only map of an unfamiliar repo: components, entry points, data flow, dependencies, config, local setup, conventions, hotspots. Numbered plain-text report."
---

# Repo onboarding

## Rules

- Strictly read-only. Never edit, create or delete files in the repo, never install anything, never commit.
- Never execute code, builds or tests. Read files and git history only. To actually run the tests, point the user to the local-tests skill.
- Never connect to databases, brokers or external services.
- State facts only where the code or docs show them. Anything inferred is marked "inferred". Anything unclear goes under Open questions.
- Plain-text output with numbered sections.

## Step 1: Read

Read in this order: README, `docs/`, CONTRIBUTING, manifests (`go.mod`, `package.json`, `pyproject.toml`, `Cargo.toml`, `pom.xml`, `build.gradle`, `*.csproj`), Makefile and task runners, Dockerfiles, docker-compose, Kubernetes and Helm files, CI config, proto and OpenAPI files, migrations and schema files, config files, entry points (main packages, server setup, app bootstrap).

Then sample the code of each component, starting from its entry point.

## Step 2: Git history

1. Most changed files in the last 6 months (`git log --name-only`).
2. Main contributors per area, and CODEOWNERS if present.
3. Age of the repo and recent activity level.

## Step 3: Report

Plain text, in this structure:

```
REPO ONBOARDING: <repo>
Commit: <sha>
Date: <date>

1. OVERVIEW
   What the system does, in 3 to 5 lines.

2. STACK
   Languages, frameworks, databases, brokers, infrastructure.

3. STRUCTURE
   Top-level directories and what each one holds.

4. COMPONENTS
   For each service, app or library: Responsibility, entry point, exposed APIs (gRPC, REST, events, UI), dependencies on other components.

5. DATA FLOW
   The 2 or 3 most important flows, traced step by step from entry point to storage or response, with file references.

6. EXTERNAL DEPENDENCIES
   Databases, brokers, caches, third-party APIs: what each is used for and where the client is configured.

7. CONFIG AND ENVIRONMENT
   Config files, environment variable names (never values), feature flags, secrets handling.

8. LOCAL SETUP
   How to build, run and test locally, taken from docs and CI. Not executed. Note where docs and CI disagree.

9. CONVENTIONS
   Error handling, logging, layering, naming, testing style, commit and branch conventions, as seen in the code.

10. HOTSPOTS
    Most changed files, largest files, areas without tests, dense TODO or FIXME areas, code that looks risky, with the reason.

11. OWNERSHIP
    CODEOWNERS and main contributors per area.

12. OPEN QUESTIONS
    Things the code and docs do not answer, phrased as questions to ask the team.
```

Save the report outside the repo, default `~/.repo-onboarding/<repo>/<date>.txt`, and show it in the conversation.

## Step 4: Ask

End with:

```
Which section do you want to go deeper on?
Examples: 4   5,10   none
```

For a deeper pass, stay read-only and expand only the selected sections.
