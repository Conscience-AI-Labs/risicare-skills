---
name: scores-javascript
description: "Read when the user wants to record a score, user feedback, an outcome or a judge result on a trace or a session, or report a caught exception."
---
# Scores and errors (JavaScript)

## Prerequisites

- Setup is done, with `RISICARE_API_KEY` set. `score()` sends nothing without a key, or when
  tracing is off. An Ingest key can send scores.
- The api host limits scores to 3,000 requests per 5 min per IP address. The SDK sends a score
  again after the `Retry-After` of a 429 (one wait of at most 10 s, at most 2 retries, 20 s in
  all); at exit the process waits for a score retry, as for a score in flight. A longer wait fails the score at once, with a WARNING.
- The code has a point where a judgment is known, or a `catch` block that handles an error
  and continues.

## Steps

1. Read the trace id inside a span: `span.traceId` in a `startSpan` callback, or
   `getCurrentTraceId()` inside that span. Outside a span it is `undefined`, also inside
   `withSession`. Never take it from `getTraceContext()` at the top level or in a plain
   function: the next span does not use that id. Never make up an id.
2. Call `score({ name, value, traceId })` with one object. `value` is a finite number (any
   range), a string of 1 to 256 characters, or a boolean. Do not rescale a number into [0, 1].
   Python passes the same fields as keywords, in snake_case.
3. Set `kind`: `'annotation'` (a person's judgment, the default), `'eval'` (an evaluator, a
   model or a rule), `'feedback'` (the end user's reaction) or `'outcome'` (a result that the
   user's system knows, such as resolved or refunded).
4. Give `traceId`, `sessionId` (1 to 255 characters) or both. `spanId` needs `traceId`.
5. `score()` returns `void`, not a Promise. Do not `await` it and do not read a result.
6. In a `catch` block that does not re-throw, call `reportError(err)`.
7. `await flush()` waits for pending scores. It returns `false` after a failed score. When it
   returns `true`, say "accepted by the api". Never say that the score is in the dashboard.

## Code

<!-- checked against risicare 0.22.2 (ESM run against a loopback sink; tsc strict + verbatimModuleSyntax) -->
```ts
import { getTracer, score, reportError, flush, getMetrics } from 'risicare';
const tracer = getTracer(); // a tracer at any time: before init() the work runs untraced
const answer = tracer
  ? await tracer.startSpan({ name: 'answer-question' }, async (span) => {
      const a = await runAgent(question);
      score({ name: 'factual_accuracy', value: 0.9, traceId: span.traceId, kind: 'eval', comment: 'checked against source' });
      return a;
    }) : await runAgent(question);
score({ name: 'resolved', value: true, sessionId: 'conv-7', kind: 'outcome' });
try { await fetchDocs(); } catch (err) { reportError(err); }
if (!(await flush())) console.warn('risicare: not delivered', getMetrics().failedScores);
```

## If the code shows… add…

| If code shows | Add | Why |
|---|---|---|
| An evaluator or a grader with a value | `score({ ..., kind: 'eval' })` | The default kind `annotation` stores it as the label of a person |
| A thumbs-up, a rating or a survey answer of the end user | `score({ ..., kind: 'feedback' })` | Keeps user feedback apart from evaluator results |
| A business result (resolved, refunded, goal met) | `score({ ..., kind: 'outcome' })`, often with `sessionId` | A session score needs no trace |
| A judge model | `kind: 'eval'` with `judgeModel`, `judgeVersion` (at most 64 characters), `judgePromptHash` (64 lowercase hex) | The dashboard compares each judge identity with the labels of people. These fields need `kind: 'eval'` |
| A judge that gave no result (error, timeout, refusal) | `kind: 'eval', judgeFailed: true`, and no `value` | The row counts as failed. It is never read as 0 or 1 |
| A failure category of the project | `failureClass` (2 to 63 lowercase letters, digits, underscores) | The api answers 422 for a class that the project does not have |
| A score that belongs to one step | `spanId` of that span, with `traceId` | Ties the score to the span |
| Free text with the score | `comment` (at most 4,096 characters) | It passes through `mask` under the key `score.comment`. It is sent also with content capture off: KNOWN-ISSUE (risicare-sdk #68) |
| An error that is caught and not re-thrown | `reportError(err)` | Makes an error span with an `error.code` (a cancel keeps the error status, gets the cancel marker and no code); inside a span each call makes its span; outside a span the same error makes at most one span per 5 min |
| An error thrown inside `startSpan` | Nothing | The span records it and sets `error.code` |

`trial` (1 to 1,000) needs `experimentId` (1 to 128 characters). `runDataset` sets both; do not
set them by hand for a run that it makes. An error that no rule matches gets
`TOOL.EXECUTION.CRASHED` on a tool span and `ORCHESTRATION.LIFECYCLE.CRASHED` on any other span
(a `reportError` span is not a tool span). `reportError(error, { name, attributes })` makes an error span
`error:<ClassName>` unless you pass `name`. It never throws, and it does nothing before `init()`.

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| `score(traceId, name, value, { spanId, comment })` by position | It is sent. The first such call writes one WARNING. It takes a number only | Use the object form |
| A value scaled into [0, 1] "because the SDK needs it" | Lost information. The SDK has no such limit | Send the real number, a label or a boolean |
| NaN, infinity, an array or an object as the value | Stderr WARNING `score: … The SDK does not send this score.`; counts in `failedScores` | Send a finite number, a string or a boolean |
| A judge field with the default kind | WARNING that names `judge_fields_need_eval`; not sent | Pass `kind: 'eval'` |
| `await score(...)` or `.then()` on it | It returns `void`; `.then()` throws `TypeError` | Call it and continue |
| A made-up trace id | Not 32 hex: HTTP 422 and a stderr WARNING `score "<name>" failed: HTTP 422`. 32 hex: accepted, but it attaches to no trace | Use `span.traceId` inside the span |
| `process.exit()` right after `score()` | The score is lost | `await flush()` before the exit, or let the process end on its own |
| `endpoint` set to the user's own host and `RISICARE_API_ENDPOINT` to another | Scores go to the `endpoint` host: the option comes first | Pass `apiEndpoint` to `init()`; leave the user's `endpoint` |
| Telling the user "the score is recorded" | Not provable from the SDK | Say "accepted by the api" only when `flush()` returned `true` |

## Verification

Run the Verify loop. `await flush()` covers the scores. When it returns `false` and
`failedScores` is above 0, read the stderr WARNING `score "<name>" failed:` for the HTTP status
or the error, or `score: …` for a score that the SDK refused at the call. A refused score counts
as a failed score. A score request stops after 2000 ms and follows no redirect. Later failures
within 10 s share one WARNING: `N more scores failed after the last warning`.
