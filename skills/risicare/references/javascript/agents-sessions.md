---
name: agents-sessions-javascript
description: "Read when the code has named agents or multi-turn conversations: agent identity (tier 2) and sessions (tier 3). Also read to put a user, a release or tags on a trace."
---
# Agents and sessions (JavaScript)

## Prerequisites

- Setup is done and the Verify loop passed once.
- The code has a function or class that acts as an agent. Or it has a conversation id, chat id
  or user id that spans several calls.

## Steps

1. Choose the form. `withAgent` and `withSession` run the callback now. `agent()` and
   `session()` return a wrapper and run nothing until you call the wrapper. Python has
   decorators and context managers instead; do not carry that habit across.
2. To trace one agent as a span, wrap its function once at module scope with
   `agent({ name, role }, fn)` and call the wrapper. It opens an agent span `agent:<name>`. With content capture on,
   the span records the arguments as the user message (`gen_ai.input.messages`) and the return value (`gen_ai.output.messages`).
   Always pass `name`. Without it, the agent takes the function's name, and an anonymous
   function gives `agent:agent`, one shared identity.
3. To set agent identity without a span, use `withAgent({ agentId, name, role }, fn)`. Always
   pass `name`: without it the name is `agent`. Pass `agentId`: without it each call is a new
   agent.
4. For a conversation turn, run the handler in `withSession({ sessionId, userId }, fn)`. Open a
   span inside it (guarded, as in setup), so the turn is one trace and has a trace id. Without
   the span, each call is its own trace and `getCurrentTraceId()` returns `undefined`.
5. Run the Verify loop. Each `withSession` call (or `session()` wrapper call) adds one
   `session.end` marker span, also for the same session id: count each one. The marker is never
   a failed span: `risicare.lifecycle.status` (`ok`, `error` or `cancelled`) holds how the session
   ended. With the session outside the span, the marker is sent as a one-span trace of its own:
   count it in a loopback sink. The dashboard does not show a trace that holds only the marker:
   no extra trace row, not in the trace count or the error rate, and no `trace.error` webhook.
   It is still one span of the quota.

## Code

<!-- checked against risicare 0.22.2 (ESM run against a loopback sink; tsc strict + verbatimModuleSyntax) -->
```ts
import { agent, withAgent, withSession, getTracer } from 'risicare';
const plan = agent({ name: 'planner', role: 'planner' }, async (task: string) => runPlanner(task));
const turn = async () => {
  await withAgent({ agentId: 'agent-1', name: 'researcher', role: 'worker' }, () => research());
  await plan('draft an answer'); // call the wrapper
};
const tracer = getTracer(); // the guard runs the turn also when tracing is off
await withSession({ sessionId: conversationId, userId }, () => (tracer ? tracer.startSpan({ name: 'turn' }, turn) : turn()));
```

The code is TypeScript. For plain JavaScript (`.js`, `.mjs`), remove the type annotations
(`: string`).

## If the code shows… add…

| If code shows | Add | Why |
|---|---|---|
| A function that runs one agent | `const run = agent({ name, role }, fn)` at module scope, then `run(...)` | One agent span per call; the id is fixed when you wrap |
| An agent id from config or a database | `withAgent({ agentId, name, role }, fn)` | Context only, no span. Without `agentId` each call gets a new id `<name>-<16 hex>` |
| A step that is not an agent and should be one span | `const step = trace(fn, { name })` at module scope (0.22.x; read, not run), or `trace('name', (span) => ...)` to run it now | One generic span, the twin of Python `@trace`; the name is the option, else the function name |
| A conversation or chat id in a handler | `withSession({ sessionId, userId }, fn)` | Runs now; emits one `session.end` marker per call |
| A handler that receives the id as an argument | `session((id: string) => ({ sessionId: id }), fn)` | The resolver derives the options from the call arguments |
| A user id known inside the trace, with no session | `setUser(userId)` | Writes `user.id` on the spans of the current trace. `setSession(id)` does the same for `session.id`; `withSession` wins over both |
| A release or build version | `setRelease('2.4.1')` inside the trace, or `init({ serviceVersion })` for every span | The Releases page groups traces by it |
| Labels to filter by | `addTags(['beta', 'eu'])` inside the trace | Writes `tag.tags`. Keep to 50 tags of 200 characters at most: the SDK names this limit and does not enforce it |
| Work that an `AbortSignal` can stop | Nothing | A cancel is not an error, on every span (`agent()`, a phase wrapper, `withSession()`, `startSpan`, a provider call): an abort with no reason or an `AbortError` reason, also the `APIUserAbortError` of the `openai` and Anthropic clients. The span gets `risicare.cancelled` and `risicare.cancel_type`, and no error status, no `exceptions[]` record, no `error.code`; the `session.end` marker gets `risicare.lifecycle.status` = `cancelled`. A timeout (`AbortSignal.timeout()`) or a failure reason (`abort(new Error('guardrail tripped'))`) IS an error, with `error.code` (`TOOL.EXECUTION.TIMEOUT` for a timeout). On the `openai` and Anthropic clients a failure reason is lost: the span says `Request was aborted.` and reads `TOOL.EXECUTION.TIMEOUT`. `reportError()` of a cancel keeps the error status. The plain `abort()` of Cohere `chat()`, Mistral `chat.complete()`, `@google/generative-ai` and an Ollama stream reads as an error |
| `role` values | `orchestrator`, `worker`, `supervisor`, `specialist`, `router`, `aggregator`, `broadcaster`, `critic`, `planner`, `executor`, `retriever`, `validator`, `reviewer`, `custom` | `AgentRole` members; `coordinator` is not one |

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| `await session({ sessionId }, () => work())` | The callback never runs; no error | `withSession({ sessionId }, () => work())` |
| `agent()` with no `name` | The function's name becomes the agent name; an anonymous function gives `agent:agent` | Always pass `name` |
| `withAgent` with no `name` | All such agents have the name `agent` | Always pass `name` |
| `agent(...)` called per request | A new agent id per request | Wrap once at module scope |
| `agentRole` in the options | Ignored; the option is `role` | Use `role` |
| Expecting the `metadata`, `version`, `turnNumber` or `parentSessionId` of a session on spans | Stored in context only | Do not rely on them in the dashboard. For a label on every span: `init({ metadata: { team: 'search' } })` gives `metadata.team` |
| `setUser`, `setSession`, `setRelease` or `addTags` outside a span | It sets nothing, returns `false` and writes one WARNING (with tracing off: no WARNING) | Call it inside the span |

## Verification

Run the Verify loop. Expect one more span per `agent()` wrapper call and one `session.end`
marker span per `withSession` call (two turns of one session give two). `withAgent` adds no span.
