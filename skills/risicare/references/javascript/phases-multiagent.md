---
name: phases-multiagent-javascript
description: "Read when the code has think, decide and act steps (tier 4). Also read when agents message, delegate to or coordinate other agents (tier 5)."
---
# Phases and multi-agent (JavaScript)

## Prerequisites

- Setup is done and the Verify loop passed once.
- Agents are already identified (tier 2), if the code has more than one agent.

## Steps

1. Map the agent loop to phases. Reasoning and planning → think. Choosing an option or a tool
   → decide. Running a tool or an action → act. Reading a result → observe.
2. Wrap each step function with its phase wrapper: `traceThink`, `traceDecide`, `traceAct` or
   `traceObserve`. Each returns a wrapper; each call of the wrapper is one span. With content capture on, the span records the
   arguments (one: its value; two or more: a JSON array) and the return value.
3. To set a phase without a span, run the block in `withPhase(SemanticPhase.X, fn)`. It runs
   now.
4. For agent-to-agent traffic, wrap the function that sends or hands off: `traceMessage`,
   `traceDelegate` or `traceCoordinate`. These also return wrappers.
5. Run the Verify loop. Add one expected span per wrapper call.

## Code

<!-- checked against risicare 0.22.1 (ESM run against a loopback sink; tsc strict + verbatimModuleSyntax) -->
```ts
import { traceThink, traceAct, traceDelegate, withPhase, SemanticPhase } from 'risicare';

const analyse = traceThink('analyse', async (task: string) => planSteps(task));
const search = traceAct('call-search', async (q: string) => runSearch(q));
const handOff = traceDelegate({ to: 'agent-writer' }, async (draft: string) => writer(draft));

const steps = await analyse(task); // call the wrapper
await withPhase(SemanticPhase.DECIDE, () => choose(steps)); // runs now, no span
```

The code is TypeScript. For plain JavaScript (`.js`, `.mjs`), remove the type annotations
(`: string`).

Span kinds: think → `think`, decide → `decide`, act → `tool_call`, observe → `observe`,
message → `message`, delegate → `delegation`, coordinate → `coordination`. A name that you
pass is the span name as given. Without a name, a phase span is `<phase>:<function>` (for
example `think:analyseQuery`), as in Python; an anonymous function gives `phase:think`. Always
pass a name as the first argument. The multi-agent wrappers have the Python names too: without a name,
`traceMessage` gives `communicate:<function>`, and `traceDelegate` and `traceCoordinate` give `coordinate:<function>`.
`to` is stored as `message.target_agent_id`: pass the target agent's `agentId`. `toName` is stored as
`message.target_agent_name`: the dashboard topology and the session "Agent messages" panel need it.

## If the code shows… add…

| If code shows | Add | Why |
|---|---|---|
| A planning or reasoning step | `traceThink('name', fn)` | Phase THINK |
| A choice between tools, routes or answers | `traceDecide('name', fn)` | Phase DECIDE |
| A tool call or side effect | `traceAct('name', fn)` | Phase ACT, kind `tool_call` |
| Code that reads a tool result | `traceObserve('name', fn)` | Phase OBSERVE |
| A phase that must not create a span | `withPhase(SemanticPhase.THINK, fn)` | Context only; pass the enum |
| One agent sends a message to another | `traceMessage({ to: agentId, toName }, fn)`; add `correlationId` and `replyTo` (strings) when the code has them | Kind `message`, phase COMMUNICATE; `message.correlation_id`, `message.reply_to_message_id`. The `type` option has no effect |
| One agent hands a task to another | `traceDelegate({ to: agentId, toName }, fn)` | Kind `delegation`, phase COORDINATE |
| One agent runs a group of agents | `traceCoordinate('name', fn)` | Kind `coordination`, phase COORDINATE. The `participants` option has no effect: put such data in `metadata` |
| A step whose arguments or result must not be stored | `traceAct('name', fn, { captureInput: false })` (the last argument of the four phase wrappers); `traceMessage({ to, captureOutput: false }, fn)` | The SDK does not read that value at all |

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| `await traceThink('x', fn)` with no trailing call | `fn` never runs; no span | `await traceThink('x', fn)()`, or keep the wrapper and call it |
| `traceDelegate('writer', fn)` (also `traceMessage`, `traceCoordinate`) when the target matters | A span named `writer` with no target agent | Pass an options object: `traceDelegate({ to: 'writer' }, fn)` |
| Phase wrappers on every small helper | Noise in the trace | Wrap only the agent loop's steps |

## Verification

Run the Verify loop. Count one span per wrapper call in the expected number.
`withPhase` and `withAgent` add no span.
