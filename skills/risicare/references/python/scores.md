---
name: scores-python
description: "Read when the user wants to record a score, user feedback, an outcome or a judge result on a trace or a session, or report a caught exception."
---
# Scores and errors (Python)

## Prerequisites

- Setup is done, with `RISICARE_API_KEY` set. `score()` sends nothing without a key. An Ingest
  key can send scores.
- The api host limits scores to 3,000 requests per 5 min per IP address. The SDK sends a score
  again after the `Retry-After` of a 429 (one wait of at most 10 s, at most 2 retries, 20 s in
  all, in the background); a longer wait fails the score at once, with a WARNING.
- The code has a point where a judgment is known, or an `except` block that handles an error
  and continues.

## Steps

1. Inside the trace, read the trace id: `trace_id = risicare.get_current_trace_id()`. It is
   32 lowercase hex characters. Never make up an id such as `"trace-abc123"`: the api refuses
   it (HTTP 422).
2. Call `risicare.score(name=..., value=..., trace_id=...)` with keywords. `value` is a finite
   number (any range), a string of 1 to 256 characters, or `True` / `False`. Do not rescale a
   number into [0, 1].
3. Set `kind=`: `"annotation"` (a person's judgment, the default), `"eval"` (an evaluator, a
   model or a rule), `"feedback"` (the end user's reaction) or `"outcome"` (a result that the
   user's system knows, such as resolved or refunded).
4. Give `trace_id`, `session_id` (1 to 255 characters) or both. `span_id=` needs `trace_id`.
5. In an `except` block that does not re-raise, call `risicare.report_error(exc)`.
6. Call `risicare.flush()` one time before the process ends. It waits for the score requests
   and returns `False` when a score failed. A normal exit also waits, at most 2.5 s.
7. When `flush()` returned `True`, tell the user that the api accepted the score. Never say
   that it shows in the dashboard.

## Code

<!-- checked against risicare 0.22.0 -->
```python
with risicare.trace(name="answer-question"):
    answer = run_agent(question)
    trace_id = risicare.get_current_trace_id()
risicare.score(name="factual_accuracy", value=0.9, trace_id=trace_id, kind="eval",
               comment="checked against source")
risicare.score(name="resolved", value=True, session_id="conv-7", kind="outcome")
try:
    fetch_docs()
except TimeoutError as exc:
    risicare.report_error(exc)
if not risicare.flush():                    # waits for the score requests
    print(risicare.get_metrics()["failed_scores"])
```

## If the code shows… add…

| If code shows | Add | Why |
|---|---|---|
| An evaluator or a grader with a value | `score(..., kind="eval")` | The default kind `annotation` stores it as the label of a person |
| A thumbs-up, a rating or a survey answer of the end user | `score(..., kind="feedback")` | Keeps user feedback apart from evaluator results |
| A business result (resolved, refunded, goal met) | `score(..., kind="outcome")`, often with `session_id=` | A session score needs no trace |
| A judge model | `kind="eval"` with `judge_model=`, `judge_version=` (at most 64 characters), `judge_prompt_hash=` (64 lowercase hex) | The dashboard compares each judge identity with the labels of people. These fields need `kind="eval"` |
| A judge that gave no result (error, timeout, refusal) | `kind="eval", judge_failed=True`, and no `value` | The row counts as failed. It is never read as 0 or 1 |
| A failure category of the project | `failure_class=` (2 to 63 lowercase letters, digits, underscores) | The api answers 422 for a class that the project does not have |
| A score that belongs to one step | `span_id=` of that span, with `trace_id=` | Ties the score to the span |
| Free text with the score | `comment=` (at most 4,096 characters) | It passes through `mask=` under the key `score.comment`. It is sent also with content capture off: KNOWN-ISSUE (risicare-sdk #68) |
| An exception that is caught and not re-raised | `risicare.report_error(exc)` | Records it with an `error.code` (the rules of the error taxonomy). A cancel (`CancelledError`, `KeyboardInterrupt`, `SystemExit`) makes an error span with no code. Outside a span, the same error makes at most one span per 5 min. Inside a span, each call is a child step `error:<Type>`, and the span is not marked as ended in error |
| An exception that propagates out of a traced function | Nothing | The trace span records it and sets `error.code` |

`trial=` (1 to 1,000) needs `experiment_id=` (1 to 128 characters). `evals.run` sets both; do
not set them by hand for a run that it makes. An error that no rule matches gets
`TOOL.EXECUTION.CRASHED` on a tool span and `ORCHESTRATION.LIFECYCLE.CRASHED` on any other span
(a `report_error` span is not a tool span), severity 5. `report_error(exc, *, name=None, attributes=None)`
makes a span `error:{ExceptionType}`: inside a span, as its child step. It never raises.

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| `score(trace_id, name, value)` by position | It is sent. The first such call logs one WARNING | Use keywords |
| A value scaled into [0, 1] "because the SDK needs it" | Lost information. The SDK has no such limit | Send the real number, a label or a boolean |
| NaN, infinity, a list or a dict as the value | WARNING `score: … The SDK does not send this score.`; counts in `failed_scores` | Send a finite number, a string or a boolean |
| A judge field with the default kind | WARNING that names `judge_fields_need_eval`; not sent | Pass `kind="eval"` |
| A made-up trace id | Not 32 hex: HTTP 422 and a WARNING `score '<name>' failed`. 32 hex: accepted, but it attaches to no trace | Use `get_current_trace_id()` inside the trace |
| No `trace_id` and no `session_id` | WARNING `score: give trace_id or session_id (or both)`; not sent | Give one |
| `RISICARE_API_ENDPOINT`, `api_endpoint=`, `RISICARE_ENDPOINT` alone, or `endpoint=` set to a host that is not the default ingest host | Scores go to that host. A redirect is not followed. Each failure logs `score '<name>' failed: HTTP <status>` | Remove only the old address `https://app.risicare.ai`; any other address is the user's own: tell the user, and change it only on their word |
| Reading `score()`'s return value | It returns `None` | Read `flush()`, then `get_metrics()["failed_scores"]` |
| Telling the user "the score is recorded" | The SDK proves only that the api accepted it | Say "accepted by the api" |

## Verification

Call `risicare.flush()` one time at the end. When it is `False`, read
`risicare.get_metrics()["failed_scores"]` and the WARNING `score '<name>' failed: <reason>`, or
`score: …` for a score that the SDK refused at the call. A refused score counts as a failed
score. Later failures within 10 s share one WARNING: `N more scores failed after the last
warning`. Run the Verify loop for the spans.
