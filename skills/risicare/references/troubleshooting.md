---
name: troubleshooting
description: "Read when traces do not appear, a `risicare` WARNING appears, or a call is not traced."
---
# Troubleshooting

Find the symptom. Do the check before the fix. Never print the API key while you check. Each
export WARNING names the HTTP status or the error class. For more detail in one run: Python
`logging.getLogger("risicare").setLevel(logging.DEBUG)` (with a handler, for example
`logging.basicConfig(level=logging.WARNING)`); JavaScript `RISICARE_DEBUG=true` with the key
set. Never raise the root logger to DEBUG: a provider SDK's own logger can then print prompt
text. Never use `debug=True` for this. Remove the change after the run.

## No spans at all

| Symptom | Cause | Check | Fix |
|---|---|---|---|
| Python WARNING `no API key is set. The SDK sends nothing to Risicare`; `is_enabled()` and `flush()` are false | No API key in the process (also a key of only spaces) | Is `RISICARE_API_KEY` in the process environment? The SDK does not load `.env` | User sets the key. For `.env`: `python-dotenv`, or `node --env-file=.env` |
| JavaScript stderr WARNING `Risicare found no API key`; trace id is 32 zeros | No API key: tracing is off without one, also with `RISICARE_TRACING=true` | `isEnabled()` returns `false` | As above |
| Nothing traced | `RISICARE_TRACING` is `false`, `0`, `no` or `off` (no message), or an unknown value (WARNING `is not a recognised value, so tracing is OFF`) | Read the variable | Unset it, or set `true` |
| New `init()` options have no effect | A second `init()`: the first one wins. JavaScript warns only when `apiKey`, `endpoint`, `environment`, `serviceName`, `serviceVersion`, `sampleRate`, `traceContent` or `errorText` differ. Python warns only for `trace_content` and `error_text` | Search for every `init(` call | Keep one `init()`, at process start |
| Python WARNING `Custom exporters provided — automatic HttpExporter disabled` | `init(exporters=[...])` replaced the HTTP exporter | Search for `exporters=` | Remove it |
| Python WARNING `HttpExporter(s) with no API key were left out` (`add_exporter()`: `an HttpExporter with no API key was not added`) | An `HttpExporter` that you built has no `api_key=`, also one that points at your own relay. Nothing is sent | Search for `HttpExporter(` | Pass `api_key=` to it, or remove it |
| Spans of the last seconds are missing | The process exits before the queue drains (`os._exit`, SIGKILL, `process.exit()`, serverless freeze). JavaScript: an uncaught exception or rejection sends no spans: KNOWN-ISSUE (risicare-sdk #66) | How does the process end? | Python `risicare.flush()`; JavaScript `await flush()` before exit, also in a top-level `catch` |
| Python child or pool-worker spans missing | A forked child and a pool worker have no SIGTERM flush; a fork child can exit with `os._exit`. A spawn child or worker without `init()` sends nothing (spawn is the default on macOS and Windows) | `multiprocessing`, `Pool`, `ProcessPoolExecutor`, gunicorn `--preload`, celery prefork | `risicare.flush()` at the end of each task; spawn children call `init()`, spawn pools take `initializer=risicare.init` |

## WARNING lines from the SDK

| Symptom | Cause | Check | Fix |
|---|---|---|---|
| `spans are NOT reaching <host>` with HTTP 307, an HTML 200, or "not a Risicare ack" | `RISICARE_ENDPOINT` or `endpoint` points at a host that is not the gateway | Read the variable and the `init()` call | Remove it; set no endpoint |
| `score … failed: HTTP 307`, and `RISICARE_ENDPOINT=https://app.risicare.ai` is set | Spans pass through a temporary route; scores go to the dashboard host and fail. After the route is removed, spans fail too | Read the variable | Remove it |
| `spans are NOT reaching <host>: it answered HTTP 401` (or a 403 without one of the two texts below): `The endpoint refused the API key` | Refused key. The batch is sent one time and dropped. A 401 adds `A CI key cannot send spans` | — | User checks the key in the dashboard and sets it again. Do not print it. The application needs an Ingest key or a Secret key |
| HTTP 403: `this host does not forward spans` (scores: `does not forward scores`) | Spans went to a host whose edge does not forward `/v1/spans` (for example the API host). Scores went to a host whose edge does not forward `/v1/scores` | `RISICARE_ENDPOINT`, `RISICARE_API_ENDPOINT` and the `init()` arguments | Remove the endpoint settings so that the SDK uses its default hosts. Set one only when the user has a host of their own |
| HTTP 403: `this key cannot write spans` (or `scores`) | The key does not hold the scope | The class of the key in Settings, API keys, and the role of the person who made it (a viewer's key holds no write scope) | An owner or an admin makes an Ingest key or a Secret key. Do not print it |
| `spans are NOT reaching <host>: it answered HTTP <408, 429, 500, 502, 503 or 504>` or `no answer`: `The SDK sends each batch again with a growing wait` | A server error, a rate limit, or no network path. The SDK retries for up to 300 s (`retry_horizon_s` / `retryHorizonS`) | Is it constant? Check network egress to `ingest.risicare.ai` | Rare: no action. `flush()` can return false while a batch waits: run again, or give `flush()` more time |
| `span(s) DISCARDED (reason=transport_refused)`: `A retry cannot change that answer, so the batch was sent once` | A 401, 403, 404, 422, a redirect or an answer that is not an ack | Read the WARNING before it for the status | Fix the key or remove the endpoint setting |
| `span(s) DISCARDED (reason=retry_exhausted)` | The gateway did not take the batch within the retry horizon (300 s). An outage longer than that loses spans | Read the last answer in the line | Report it to the user. Raise `retry_horizon_s` / `retryHorizonS` only when the user asks |
| `span(s) DISCARDED (reason=too_large)` | HTTP 413 for a batch and again for a half of it | Span attribute sizes | Make the span attributes smaller |
| `the monthly event quota is used up (monthly_quota_exceeded)` | The organisation used its monthly quota. The batch that the gateway discarded is lost (`quota_exceeded`), and each later probe batch too. The export pauses between probes; other spans wait in the queue and are lost only when it overflows | — | Tell the user: the plan or a pack is a dashboard matter |
| `the backend rejected N of M span(s)` | The gateway refused some spans; they are lost | Read the detail at the end of the line | Report it to the user with the detail |
| `the backend accepted 0 of N span(s)`, or `acknowledged 0 of N` | The gateway refused or did not count the whole batch. It is not sent again | Read the detail | Report it to the user with the detail |
| `the API key does not look like a Risicare key` | The key has no known prefix. Tracing continues with this key | Is the variable set from the project key in the dashboard? Do not print it | Tell the user to copy the full key from the dashboard again. Do not edit the key |
| `Span queue full` | More than 10,000 spans wait in memory. The oldest queued span is dropped (`queue_full`) | Span rate against export rate | Lower the span count, or fix the export failure first |
| Python `shutdown() stopped with …`; JavaScript `shutdown() gave up with …`: "not confirmed as delivered" | The exit drain ran out of time (default 10 s, `shutdown_timeout_s` / `shutdownTimeoutS`), or the gateway refused | Container stop grace period | Give the process more time to stop; `shutdown(timeout)` sets the bound |
| `a span ended after shutdown()` (Python: `or the SDK's drain`), `reason=shutdown_residue` | A span ended after the SDK stopped taking spans, for example in your own SIGTERM handler. It is not sent. One `flush()` is false | `get_metrics()` / `getMetrics()`: `shutdown_residue` | End the span before the signal. JavaScript: register the listener before `init()` |
| Python `Fix load failed`; JavaScript `Fix loader circuit breaker opened`; both `FixRuntime initialization failed` | FixRuntime is on, or the SDK is an old one | `fix_runtime`, `fixRuntime`, `RISICARE_FIX_RUNTIME`, the version | Turn it off; upgrade an old SDK |

## A call is not traced, or traced wrongly

| Symptom | Cause | Check | Fix |
|---|---|---|---|
| Python AutoGen: `attached-inert` WARNING | Bare `import autogen_agentchat` | The import line | `from autogen_agentchat.agents import ...` |
| Python `cohere` 7.x: an export WARNING with HTTP 400 (`expected u32`); the whole batch is lost | The v1 client sends token counts as floats (known defect) | `cohere` version | Tell the user; the other spans of that batch are lost too |
| Python: every OpenTelemetry span end raises `AttributeError` | `init(otel_bridge=True)` with `opentelemetry-sdk` 1.45 and an SDK `TracerProvider` (known defect). Without a `TracerProvider`, nothing is bridged | `otel_bridge=` | Remove it; tell the user |
| Python: Instructor sends two `instructor.create` spans for one call | Known defect, measured on 0.6.0 and not measured again since | — | Tell the user |
| JavaScript LangGraph `graph.invoke()`: each LangChain span two times (tokens double) | Known defect; `graph.stream()` sends each one time | — | Tell the user. Do not add a `RisicareCallbackHandler` too |
| JavaScript: two LLM spans per call | Two `RisicareCallbackHandler` instances; `patchInstructor` over a patched client | Search for each handler and for `patchInstructor` | Pass one handler. Instructor: keep `patchOpenAI`; remove `patchInstructor`, or accept the second span |
| JavaScript: no LLM span | The original client or graph is called, not the returned object | Search for the variable | Use what `patchX(...)` or `instrumentLangGraph(...)` returns |
| JavaScript: `does not provide an export named 'Span'` (or `'Tracer'`) | Value import of a type | The import line | `import type { Span, Tracer } from 'risicare'` |
| JavaScript: `does not provide an export named 'patchGoogle'` | Wrong name from old docs | The import line | `patchGoogleAI` |
| JavaScript: the callback never runs | `session()`, `agent()` or `traceThink()` returns a wrapper; or `getTracer()?.startSpan(...)` ran before `init()` or after `shutdown()` | Is the result called? Is `init()` first? | Call the wrapper, or use `withSession` / `withAgent` / `withPhase`; guard the tracer so the work always runs |
| Each LLM call is its own trace | No enclosing trace | Is the call inside `trace` / `startSpan`? | Wrap the unit of work |
| Python: later, unrelated spans are children of an ended span, in one trace | A generator that holds an open Risicare block (trace, session, agent, phase) was not read to its end: KNOWN-ISSUE (risicare-sdk #64) | `async for ... break` over such a generator | Read it to its end inside the span, or close it there (`contextlib.aclosing`) |
| Python: the LLM span of a stream call arrives only at exit | The provider stream was not read to its end and not closed. The SDK ends its span at `shutdown()` or at exit, with `stream.end_reason` = `shutdown` | `break` in the stream loop | Read it to its end, or call `stream.close()` |
| No prompt text in spans, or `<risicare:content-omitted>` (also in an error message or a stack) | The SDK switch is off (`trace_content=False`, `traceContent: false`, or `RISICARE_TRACE_CONTENT` set to a value that is not an on value), or the project setting is off: then the gateway writes the placeholder. With the SDK switch off, the SDK also withholds most error text (not a trial error of the evaluation helper, a frame-shaped line and the source line after a Python frame, an attribute under another key, or any of it when `RISICARE_ERROR_TEXT=true` is in the environment). The type, `error.code`, the status and the stack frames stay. `error_text` / `errorText` (`RISICARE_ERROR_TEXT`: `auto`, `true`, `false`) sets it apart. JavaScript: only `patchOpenAI` and `patchAnthropic` record text | The `init()` call, the variables, the project setting | Change them only if the user asks. Before you set `error_text=True`, tell the user that an error message can repeat the prompt |
| Prompt text is in spans and the user did not expect it | Content capture is on by default | The `init()` call | `init(trace_content=False)` / `init({ traceContent: false })`, or `RISICARE_TRACE_CONTENT=false`. A second `init()` does not change it |
| `get_prompt` / `getPrompt`: WARNING `was refused (HTTP 403)`, or `PromptUnavailable` | `was refused (HTTP 403) by the edge` means that the api host does not open the path: an endpoint variable names another host, or the path is not public there. An Ingest key and a Secret key both hold `prompts:read`. `could not be pulled` names the reason: the prompt or the label does not exist, or the api did not answer in time. The call returns the last good value or the fallback | `prompt.source`; the `reason` and `status` of the error; the endpoint variables | For the edge: remove the endpoint variables, then report it to the user. For a name or a label: the user checks the Prompts page. Always pass a `fallback` |

## The eval gate

Use the gate. Never compute a pass rate in a script, and never decide on `pass_rate` from `--json`: the api judges a line by the 95 % interval of the rate over the cases.

| Symptom | Cause | Check | Fix |
|---|---|---|---|
| `risicare eval gate --min-pass-rate T` exits 0 with a pass rate under T, or exits 101 under `--strict` with a pass rate over T | With few cases the interval holds the line: the line is `unclear`. An unclear line passes, and `--strict` makes it 101 | The line `-> unclear` in the gate output; the number of cases | If the user asks the step to fail under T, write `--min-pass-rate T --strict`. It passes only a rate that is proven at T or over, so a good run that the cases cannot prove fails too. Then tell the user how many cases it needs, all passing (35 at 0.9; the table of cases is in the evals reference: return to the SKILL.md router); with fewer cases, it fails every run. Offer more cases or a lower line |
| `--baseline`: exit 101, `No verdict: Fewer than 20 cases can be compared.` | The comparison needs 20 or more cases that both runs decided and whose content did not change. Under 20 it gives no verdict, also with `--strict`. A line that is missed with proof still fails (exit 100), unless the run lost more than 10 % of its trials or is not closed | The number of cases in the dataset | Gate with a line only until the dataset has 20 cases. `--allow-no-verdict` makes a no verdict exit 0; a proven miss stays exit 100 |
| `--baseline release:LABEL`: exit 1, `could not decide: … answered 404 … (baseline_not_found)` | The first release: no completed run of LABEL is on the dataset and split | Runs in the dashboard: a completed run of LABEL | Gate the first release with a line only. Add `--baseline` from the next release on. `--allow-no-verdict` does not change exit 1 |
| `evals.run` / `runDataset` or `risicare eval gate`: `answered 403: This key does not hold …` (the gate exits 1 when it has a run id. `no --run given and no usable risicare-run.json` is exit 2: the run made no file) | An Ingest key. The helper needs a Secret key. The SDK text also names "a CI key in a pipeline that sends no spans": the CI class is held, so make a Secret key | The class badge of the key in Settings, API keys | User makes a Secret key and sets it for the run only |

## Scores, error codes and cost

| Symptom | Cause | Check | Fix |
|---|---|---|---|
| A score does not appear | WARNING `score … failed: <reason>`: an endpoint setting, a non-hex trace id (422), an unknown `failure_class` (422), or a short `flush(timeout)`: KNOWN-ISSUE (risicare-sdk #55). WARNING `score: … The SDK does not send this score.`: a value that is not a finite number, a string or a boolean, a judge field without `kind` `eval`, no trace and no session; counted in failed scores, so the next `flush()` is false. No WARNING: no key, tracing off, or JavaScript `process.exit()` right after `score()`. Over 3,000 requests per 5 min per IP | `flush()` result, failed scores, the WARNING lines | Set no endpoint; fix the call; use the default `flush()` timeout; `await flush()` before exit |
| Many errors read `TOOL.EXECUTION.CRASHED`, severity 5 | No SDK rule matches the error; this is the fallback code | — | Tell the user that the code is coarse |
| Dashboard cost differs from the provider bill | The cost comes from the server price table, not from the invoice. Cached and reasoning token counts are sent for OpenAI, Anthropic, Gemini, Bedrock Converse and Groq (Python: LiteLLM too), when the provider gives them. Gemini thinking tokens and a 1-hour cache write (Anthropic, Bedrock) are not priced yet: that cost is too low | The provider | Tell the user |
| Cost marked "estimated" | The server table does not know the model id: Bedrock (`us.anthropic.…`, ARNs), Vertex (`…@…`), `provider/model` (LiteLLM, OpenRouter), some new models | The span's model name | Tell the user that it is the fallback price |
| A call has no cost | No LLM span or no token counts. An OpenAI stream sends counts only when the request asks. Python asks on `https://api.openai.com` (`stream_usage`). Another host and JavaScript need `stream_options` `include_usage`, or `stream_usage=True` / `streamUsage: true`: a host that refuses the field fails that call, with one WARNING, so ask the user first. A LiteLLM stream needs `include_usage` in the LiteLLM call. No counts: Bedrock `ConverseStream`, Python Bedrock `InvokeModel`. JavaScript `responses.stream()` has no span: use `responses.create({ stream: true })` | Does its LLM span have token counts? | Tell the user |
