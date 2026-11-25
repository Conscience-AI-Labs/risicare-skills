---
name: setup-javascript
description: "Read when adding Risicare to a service for the first time: install, API key, `init()`, first traced call, flush."
---
# Setup (JavaScript)

## Prerequisites

- Node 18 or later. Node 18 is the stated floor and is not tested: KNOWN-ISSUE (risicare-sdk #60).
  The SDK is for the Node runtime only; no edge build exists.
- The user has a project API key from the Risicare dashboard. Sign-up is by invitation only.
- You output the detection summary.

## Steps

1. Read the installed version with `npm ls risicare --depth=0` (exit 1 and `(empty)` means "not
   installed") or from the lockfile. Not `require('risicare/package.json')`: a release older than
   0.19.1 does not export it. If the version is older than 0.19.1: Stop. Return to the SKILL.md router.
2. Add `risicare` with the project's package manager. Example: `npm install 'risicare@^0.19.1'`
   (npm writes `^0.19.1`).
3. Tell the user to set `RISICARE_API_KEY` in the environment or a secret store. The SDK reads
   the process environment only; it does not load `.env`. For a `.env` file, start Node with
   `node --env-file=.env`. Check the key without printing it:
   `node -e "console.log(process.env.RISICARE_API_KEY ? 'set' : 'missing')"`.
4. Set no endpoint. Remove `RISICARE_ENDPOINT=https://app.risicare.ai` if it is present.
5. In the entry point, call `init()` once, before any other Risicare call. It is synchronous,
   returns nothing and reads the key from the environment.
6. Nothing is traced automatically. Wrap each LLM client with its `patchX` function and use the
   returned object. OpenAI is below. For other clients: Stop. Return to the SKILL.md router.
7. Group each unit of work in a span, with a guard that always runs the work (code below).
   Never write `getTracer()?.startSpan(...)`: before `init()` it skips the callback, and so
   the user's own work. An LLM call outside a span is its own trace.
8. In a short-lived process, `await flush()` before exit. It waits at most 5000 ms by default
   (`flush(timeoutMs)`). It only waits: it never stops a request that is already sent.
9. Tell the user that `patchOpenAI` and `patchAnthropic` send prompt and completion text by
   default, with the tool definitions, the whole message list and the arguments of the tool calls
   of the answer (also of a stream and of the `openai` stream helpers). Tool-call names, their count
   and the finish or stop reason are sent also with content off. To keep text in the process:
   `init({ traceContent: false })` or `RISICARE_TRACE_CONTENT=false`. Do not turn it off unasked.
   With it off, the SDK withholds most error text, not all of it.
10. Run the Verify loop.

## Code

<!-- checked against risicare 0.19.0 (ESM run against a loopback sink; tsc strict + verbatimModuleSyntax) -->
```ts
import OpenAI from 'openai';
import { init, flush, getTracer } from 'risicare';
import { patchOpenAI } from 'risicare/openai';
init(); // reads RISICARE_API_KEY; set nothing else
const openai = patchOpenAI(new OpenAI()); // use the returned proxy
const run = () => openai.chat.completions.create({ model: 'gpt-4o', messages: [{ role: 'user', content: 'Hi' }] });
const tracer = getTracer(); // undefined before init()
const reply = tracer ? await tracer.startSpan({ name: 'first-call' }, run) : await run();
await flush(); // short-lived process: deliver before exit
```

ESM with top-level `await` is shown. CommonJS works too: `const { init } = require('risicare')`.
Pass only the `init()` options that the user asks for, for example `environment: 'production'`
or `serviceName: 'checkout'`. The default `environment` is `'development'`. Take the trace id
inside a span (`span.traceId` in the callback). Do not take it from `getTraceContext()` outside
a `withSession`, `withAgent` or `withPhase` callback: the next span does not use that id.

## If the code shows… add…

| If code shows | Add | Why |
|---|---|---|
| A serverless handler (Lambda, a Vercel Node function) | `init()` once at module level, and `await flush()` before each invocation returns. Never `shutdown()` in the handler | `flush()` returns within its timeout (default 5000 ms). A warm process runs the next invocation with the same SDK. After `shutdown()` each span is dropped (`after_shutdown`, one WARNING), and the next `flush()` is `false` |
| `process.exit()`, or a crash path | `await flush()` or `await shutdown()` before it | `process.exit()` skips the exit drain. By default an uncaught exception, or an unhandled rejection that ends the process, sends no spans. `init({ flushOnCrash: true })` or `RISICARE_FLUSH_ON_CRASH=true` (Node only, off by default) tries to send the queue first: set it only when the user asks. It sends only to an IP endpoint, or to a host name after one successful export (plain `http`: only a loopback address), so a crash before the first export can send nothing. It waits at most 2,000 ms when no other code handles the error; when other code (Sentry, PM2, a listener) handles it, it does not wait. With a policy that allows only the private path (an `/etc/hosts` or `hostAliases` entry), keep it off: KNOWN-ISSUE (risicare-sdk #228) |
| A process that must stop in a fixed time | `await shutdown(timeoutMs)` | Only `shutdown()` stops an export. After `flush()` returned `false`, a stalled export kept Node alive for up to about 20 s |
| Its own `SIGTERM` or `SIGINT` listener (a graceful `server.close()`) | Keep it, before or after `init()`. In it, `await flush()` before any `process.exit()` | The SDK does not shut down at the signal: it flushes at once and every 250 ms while the server stops, drains at `beforeExit`, and shuts down at `shutdownTimeoutS` after the signal if the process still runs. `isEnabled()` is `true` in the listener. A listener that calls `process.exit()` at once leaves the queue unsent; one WARNING at exit names the spans that were queued or in an export |
| Next.js, Cloudflare Workers, Vercel Edge, Deno Deploy | Ask the user; Node runtime only | No test or doc covers these runtimes |
| A request handler or an agent loop | The guarded span from the code above around the unit of work | Groups its LLM calls into one trace |
| Named agents, sessions, phases | Stop. Return to the SKILL.md router | Tiers 2 to 5. JavaScript has no tier 0 |

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| No `RISICARE_API_KEY` (also: key only in `.env`) | Nothing is sent; one stderr WARNING `Risicare found no API key`; `isEnabled()` and `flush()` are `false`; trace id is 32 zeros | Set the key; `node --env-file=.env`. The WARNING says `Pass apiKey to init()`: do not. The environment variable wins; never write the key in code |
| Calls on the original client | Not traced | Use the object that `patchOpenAI(...)` returns |
| `import risicare from 'risicare'` | `SyntaxError` at load (ESM); `tsc` error TS1192 | Use named imports, or `import * as risicare` |
| `import { Span, Tracer } from 'risicare'` | `tsc` error TS1484 with `verbatimModuleSyntax`. Plain JavaScript: `SyntaxError` at load (ESM), `undefined` (CommonJS) | Always `import type { Span, Tracer } from 'risicare'` |
| `flush()` without `await` before a serverless return, or `flush()` / `shutdown()` without `await` before `process.exit()` | The last spans are lost | `await` it |
| `await shutdown()` in a serverless handler | Only the first invocation of a warm process is traced. Each later span is `after_shutdown`, with one WARNING (`a span started after shutdown()`), and `flush()` is `false` | `await flush()` at the end of each invocation. `shutdown()` only where the process ends |
| A short `flush(timeoutMs)` to end the process fast | `false`, and a stalled export keeps Node alive | `await shutdown(timeoutMs)` |
| A boolean `RISICARE_*` switch with a value other than `true 1 yes on false 0 no off` | One stderr WARNING. An unknown `RISICARE_TRACING` is off; an empty `RISICARE_TRACE_CONTENT` or `RISICARE_TRACE_STREAM_HELPERS` is off, with one WARNING | Use those words (trimmed, any case). Leave `RISICARE_TRACING` unset |
| A second `init()` with other options | The first call wins. A `console.warn` only when `apiKey`, `endpoint`, `environment`, `serviceName`, `serviceVersion`, `sampleRate`, `traceContent`, `errorText`, `flushOnCrash` or `traceStreamHelpers` differ; other options are ignored silently | Keep one `init()` at process start |
| `exporters: [...]` passed to `init()` | Ignored without a message | Remove it |

## Verification

Run the Verify loop. Call `await flush()` one time at the end and trust its boolean. When it is
`false`, read `getMetrics()`: `droppedSpansByReason`, `rejectedSpans`, `failedScores`. None raised
means that the deadline ended with a batch in flight. `failedExports` is not a loss counter.
The trace id is `span.traceId` in the `startSpan` callback, or `getCurrentTraceId()` inside that
span. WARNINGs (`[risicare] WARNING:`) go to `process.stderr.write`. The init conflict warning
goes to `console.warn`. Capture both.
