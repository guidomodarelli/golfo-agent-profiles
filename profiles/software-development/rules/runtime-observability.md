---
trigger: always_on
---

# Runtime Observability

Code that looks right can still fail when it runs. Read what the running application reports before you decide a change works or choose the next fix. Retrying without that signal is guessing.

## Start the application

<!-- rule id=runtime-observability/start-ready-output-documented -->
- The project's `AGENTS.md` says how to start the application locally, which signal says it is ready, and where its runtime output goes.
  - The ready signal is a log line with the URL or port, or a health endpoint that answers.
  - The runtime output is the logs of each process (server, worker, browser console) and how to read them: the terminal, a file, or a command.
  - When the `AGENTS.md` says nothing and you find these out, add them to the `AGENTS.md`, outside the managed block, in the same change.

<!-- rule id=runtime-observability/wait-for-ready-signal -->
- After starting the application, wait for its ready signal instead of a fixed sleep.
  - When the signal does not come, read the startup output before changing anything else.

<!-- rule id=runtime-observability/smoke-before-change -->
- Before changing a flow you will verify by running the application, run that flow once first.
  - A failure that was already there is reported as such, not attributed to your change or fixed in silence.

## Read the runtime while verifying

<!-- rule id=runtime-observability/read-output-during-verification -->
- While running a flow to verify a change, read the runtime output of every process it goes through: server and worker logs, browser console, failed network requests.
  - An unexpected error or warning there is a failed verification, even if the screen or the response looks right.
  - Report which output you read, as part of the evidence that `verify-changes.md` asks for.

<!-- rule id=runtime-observability/signal-before-retry -->
- When a verification fails, read its signal and name the cause it supports before changing code again.
  - The signal is the failing output, the log of the failing request, or the stack trace.
  - When the available signals cannot tell the possible causes apart, first add the signal that is missing, such as a log at the entry, checkpoint, or exit of the path, instead of trying fixes one after another.
  - When the failure started after a change, start from what changed (`git log`, `git diff`, `git bisect`).
  - Keep each discarded hypothesis and the evidence that ruled it out in your report, so nobody tries it again.
  - Remove a log you added only for the diagnosis before finishing, unless it stays as a structured log under `error-handling.md`.

## Signals the code emits

<!-- rule id=runtime-observability/new-service-logs-lifecycle -->
- A new service, worker, or scheduled job logs its lifecycle: starting, ready (with its address or queue), and stopping (with the reason).
  - Its critical operations log their outcome with the identifiers to trace them, in the structured format of `error-handling.md`.

<!-- rule id=runtime-observability/follow-existing-tracing -->
- When the project already uses tracing (OpenTelemetry or another), a new critical operation creates its span and propagates the trace context, following the project's existing conventions.
  - The context also crosses asynchronous boundaries: queued jobs, callbacks, and calls to another service.
  - An error report carries the trace id, so the error leads to its trace.
  - Span attributes follow the same limits as logs in `error-handling.md`: identifiers, never payloads, secrets, or PII.
  - Do not add a tracing library only for a change: propose it to the user, as `established-libraries.md` asks.
