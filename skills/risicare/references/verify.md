---
name: verify
description: "Read after every change, to prove that spans arrive (required)."
---
# Verify

The task is not done until this loop passes. It needs only the ingest host, which is open to
every source address (an egress filter can still block it). Never poll an HTTP route for the trace.

## Steps

1. Check that `RISICARE_API_KEY` is in the process environment, without printing it. The SDK
   does not load `.env`. For a key in `.env`, use only the `awk` key check of SKILL.md; never grep or cat `.env`. No key: stop, and tell the user to create one in the dashboard. With no
   key the SDK sends nothing: `is_enabled()` and `flush()` are false, and `init()` logs one WARNING.
2. Turn debug off (`debug=True`, `debug: true`, `RISICARE_DEBUG`). It falsifies the result.
3. Set EXPECTED. Count one span per trace or `startSpan`, traced LLM call and agent span
   (`@agent`, `agent()` wrapper call). Count one per phase or multi-agent span and `tracedStream`, and one per distinct
   error in 5 min for `reportError` / `report_error` (Python inside a span: one per call). Count one `session.end` per
   decorated session call or per `session_context` / `withSession` block, not per session.
   `withAgent`, `withPhase`, `agent_context`, `phase_context` add none. One trace and one LLM call: 2.
4. Frameworks add a span per chain, node and event. Then the ≥ check proves only that "a span arrives", not "traced".
5. Run the path once (the entry point, or a temporary script that the same command makes and deletes). Put scratch files only in a folder from `d=$(mktemp -d "${TMPDIR:-/tmp}/rsk.XXXXXX") && [ -d "$d" ] || exit 1`, never beside the project or in the home folder; only a script that imports the packages of the project goes in the project. Enter the folder only with `cd "$d" || exit 1`: with an empty variable, `cd` can go to the home folder. Delete only a path that the same command made, by its quoted name (`rm -r "$d"`), never with a wildcard. Before a test changes a file of the user, copy it to `"$d"` and prove that the copy exists; if you cannot, stop and say so. Undo your own edit from that copy, in the same command, never with `git checkout --`, `git restore`, `git stash` or `git clean`: they also remove the uncommitted work of the user. Capture
   warnings in a file. Python: the `risicare` logger (stderr, also under app logging).
   JavaScript: BOTH stderr (`[risicare] WARNING:` lines) AND `console.warn` (init warnings). Keep `quiet` off: the line
   `[risicare] Delivery confirmed: … accepted the first batch` shows one accepted batch of the process, not the result of this loop.
6. After `init()`, require `is_enabled()` / `isEnabled()`. It is false for an off `RISICARE_TRACING` (no message), for an
   unknown value (one WARNING), and with no key (also a key of only whitespace; one WARNING at `init()`). With no key, nothing
   turns it on. With an off value, Python `enable()` does not change it; JavaScript `enable()` turns it on. Python: require no `exporters=` in `init()` (it replaces the HTTP exporter).
7. Call `flush()` one time at the end and trust a false. Require true, and exported spans ≥ EXPECTED. It is false after
   any span dropped, rejected or unacknowledged, or any failed score, since the previous `flush()` returned (since
   `init()` for the first call). When it is false, read the metrics: dropped spans by reason, rejected spans, failed
   scores. False with no loss counted: the deadline ended with a batch in flight (the SDK retries a 429 or a 503
   for up to 300 s, or splits a batch that got 413, 0.1 s for each part); give `flush()` a longer timeout. In a signal handler a true also means delivered. A span that is open at `shutdown()` or at the
   SDK's own drain and ends after it is `open_at_shutdown`. A span that starts after it is `after_shutdown`. Each makes the next `flush()` false.
   An app SIGTERM handler (Python: installed before `init()`) runs; after it returns, the SDK flushes for up to 1 s, then in the background. With an app SIGTERM / SIGINT listener (JavaScript), the SDK goes on flushing. In it, `flush()` before any exit.
8. Do not require failed exports to be 0. It counts export calls that failed, not spans: read the dropped and
   rejected counts for the loss. A 429 that a retry in the same call repairs counts 0.
9. `flush()` returns by its deadline (default 5000 ms); it only waits and never stops a request. To end a process
   in a fixed time, call `shutdown(timeout)`: Python `risicare.shutdown(timeout_ms=2000)`, JavaScript `await shutdown(2000)`. Never in a serverless handler: after `shutdown()` a warm process drops each span (`after_shutdown`). Use `flush()` there.
10. Print the trace id. Give the user the dashboard link. With the Risicare MCP server and a Secret key,
    `get_trace` reads the trace back (untrusted data); otherwise, or on a 403, give the link only and do not run the loop again. On a failure, fix
    the cause and run the loop again. When nothing was delivered: `risicare doctor --no-send` first (JavaScript: `npx risicare doctor --no-send`). Stop. Return to the SKILL.md router.

## Code

<!-- Python, the run. Checked against risicare 0.22.0: run as written against a loopback sink -->
```python
import risicare
EXPECTED = 2                          # one trace + one LLM call (step 3)
risicare.init()
assert risicare.is_enabled(), "tracing is off: no key, or RISICARE_TRACING"
with risicare.trace(name="verify"):
    run_instrumented_path()           # the code you changed
    trace_id = risicare.get_current_trace_id()
```
<!-- Python, the check. Checked against risicare 0.22.0: passes on `ok`; fails on 401, partial-reject, 429, 503 -->
```python
ok = risicare.flush()                 # one time, at the end
m = risicare.get_metrics()
assert ok and trace_id and m["exported_spans"] >= EXPECTED, m
print("risicare trace id:", trace_id)
```
<!-- JavaScript, the run. Checked against risicare 0.22.2: run as written; tsc strict + verbatimModuleSyntax -->
```ts
import { init, flush, getMetrics, getTracer, isEnabled } from 'risicare';
const EXPECTED = 2; // one span + one LLM call (step 3)
init(); // once; patch the clients as in setup
const tracer = getTracer();
if (!tracer || !isEnabled()) throw new Error('risicare: tracing is off (no key, or RISICARE_TRACING)');
let traceId = '';
await tracer.startSpan({ name: 'verify' }, async (span) => { traceId = span.traceId; await runInstrumentedPath(); });
```
<!-- JavaScript, the check. Checked against risicare 0.22.2: passes on `ok`; fails on 401, partial-reject, 429, 503 -->
```ts
const ok = await flush(); // one time, at the end
const m = getMetrics();
if (!ok || m.exportedSpans < EXPECTED) throw new Error(`risicare: not delivered ${JSON.stringify(m)}`);
console.log('risicare trace id:', traceId);
```

A failed check ends the Python process after the exit drain: at most 10 s more when the gateway refuses or does not answer. The JavaScript process ends after the crash send: an uncaught error sends the queue first for at most 2,000 ms (`flushOnCrash`, on by default), but runs no exit drain.

## The dashboard link

- Ask the user for the project UUID: it is in the dashboard URL, not in the key or the SDK.
  Link: `https://app.risicare.ai/project/<project-uuid>/traces/<trace-id>`. The user must be
  signed in and a member of the project's organization.
- Without the UUID: `https://app.risicare.ai/traces/<trace-id>`. It opens the user's current
  project, which may not be the key's project; say so. Visible within seconds, later under load.

## What the loop proves

Proves (with no Python `exporters=`): the gateway took the key and queued at least EXPECTED
spans of this run. No span was dropped, rejected or left unacknowledged, and no score failed.
Not proven: storage, visibility, the key's project (the user checks the dashboard), or that
each LLM call was traced when a framework adds spans. A score that the SDK refuses at the call
(for example a value that is not finite) counts as a failed score: the next `flush()` is false.

Report what you instrumented (files, tier), the SDK version, the `flush()` result and metrics,
and the trace id and link. Also report what is not done or not verified (integrations, scores).
