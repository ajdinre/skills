---
name: observability-check
description: "Read-only audit of logging, metrics, tracing, health checks and alerting in a codebase. Numbered plain-text report ranked by importance, then asks what to fix."
---

# Observability check

Find the gaps that make incidents slow to detect and debug. The audit changes nothing. Fixes happen only after the user selects findings at the end.

## Hard rules

- Read-only. Until the user selects findings and confirms a fix plan, do not edit, create or delete any file in the repo, do not create branches, do not commit.
- Never execute the application or its tests.
- Never connect to logging, metrics, tracing or alerting backends, or to any external service. The check is static: code and config in the repo only.
- Never install tools. Missing tools are handled in preflight.
- Use full category names everywhere. Never abbreviate them.
- The report is plain text. No markdown, no JSON.

## Step 1: Detect the stack

From manifests and imports, identify: logging libraries (zap, zerolog, slog, logrus, structlog, logback, winston, pino, tracing), metrics (Prometheus client, OpenTelemetry, StatsD, Micrometer), tracing (OpenTelemetry, Jaeger, Datadog), error reporting (Sentry and similar), health endpoints, Kubernetes probes, alert rules and dashboards stored in the repo.

Classify each part of the repo as microservice, web frontend, desktop app or library.

## Step 2: Preflight

Tools: semgrep (pattern checks for logging, metrics and tracing calls). Secrets and personal data in log statements are found by reading the code.

Check with `which` or `--version` only. If missing, list them with install commands and what is lost without them, then wait. The user installs them or tells you to continue; skipped checks go under Not checked.

## Step 3: Checks

### Logging

Subtypes: error path without log, swallowed error, error logged and returned (double logging), unstructured log, missing request or correlation ID, wrong log level, secrets in logs, personal data in logs, logging in hot loop, inconsistent logger usage

Personal data in logs is also tagged Security. Treat tax IDs, names, addresses, emails and financial amounts tied to a person as personal data.

### Metrics

Subtypes: handler without request count, latency or error metrics, consumer without processing or lag metrics, outbound call without metrics, high-cardinality label (user IDs, raw URLs, error messages as labels), missing business metric on a critical flow, metric defined but never updated, inconsistent naming

### Tracing

Subtypes: context not propagated across gRPC, context not propagated across HTTP, context not propagated across message broker (headers not injected or extracted), async work or goroutine losing trace context, database call without span, missing span attributes on errors, no sampling config

### Health checks

Subtypes: missing liveness endpoint, missing readiness endpoint, readiness not checking critical dependencies, liveness checking external dependencies (causes restart cascades), Kubernetes probes missing or misconfigured, no graceful shutdown signal to readiness

### Alerting

Only if alert rules or dashboards live in the repo.

Subtypes: alert on a metric that does not exist, critical flow without an alert, alert without runbook link, dashboard referencing removed metrics

### Error reporting

Subtypes: frontend uncaught errors not reported, desktop crashes not reported, unhandled promise rejections not reported, panics or exceptions not reported

## Step 4: Severity, ranking and numbering

Default severity:

- Critical: secrets or personal data in logs, no logging or reporting at all on a critical flow
- High: swallowed errors on critical paths, trace context lost across service boundaries, missing readiness, liveness checking external dependencies, high-cardinality labels
- Medium: handlers or consumers without metrics, missing correlation IDs, database calls without spans, alert gaps
- Low: unstructured logs, wrong log level, naming inconsistency

Confidence: high, medium, low. Findings from code reading alone are never high unless the evidence is unambiguous.

Effort: S, M, L.

One list sorted by severity, then confidence, then effort. Numbered from 1. Numbers are valid for this run only.

## Step 5: Report

```
OBSERVABILITY REPORT: <repo>
Commit: <sha>
Date: <date>
Stack: <part> (<path>), ...
Libraries: logging <lib>, metrics <lib>, tracing <lib>, error reporting <lib or none>
Not checked: <check> (<reason>), ...

SUMMARY
Critical <n>  High <n>  Medium <n>  Low <n>

FINDINGS

<n>. <Severity> | <Category> / <subtype> | confidence: <level> | effort: <S|M|L>
   Location: <path:line or file list>
   Issue: <one line>
   Evidence:
      <short snippet, indented>
   Impact: <what you cannot see or debug during an incident>
   Fix: <concrete change>

COVERAGE
Ran: <checks>
Skipped: <checks> (<reason>)
```

Save outside the repo, default `~/.observability-check/<repo>/<date>.txt`, and show the full report in the conversation.

## Step 6: Ask what to fix

```
What do you want to fix in this pass?
Examples: 1,2,5   3-7   all Critical   all Logging   none
```

If none, stop. Otherwise show a plan per selected number, wait for confirmation, apply only the selected fixes, and do not commit unless the user asks.
