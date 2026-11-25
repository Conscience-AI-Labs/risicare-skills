---
name: older-versions
description: "Read when the installed SDK is older than PyPI 0.16.1 or npm 0.19.1, or when the user asks to upgrade the SDK."
---
# Upgrade to the newest release

One SDK version is supported: the newest release, PyPI `risicare` 0.16.1 and npm `risicare`
0.19.1 today. This skill teaches only that version. An older install is not supported: upgrade it.
Do not teach the API of an old version, and do not use a name that the installed version lacks.

## Read the installed version

Use package metadata, never a constant in the source:
- Python: the lockfile, `python -m pip show risicare`, or (a `uv` venv with no pip)
  `python -c "import importlib.metadata as m; print(m.version('risicare'))"`.
- JavaScript: the lockfile, or `npm ls risicare --depth=0`. Not `require('risicare/package.json')`:
  a release older than 0.19.1 does not export it.

## Tell the user first

Say these in your own words before you change code. They are the user's decisions.

- Content. The newest release sends prompt and completion text by default, and for OpenAI and
  Anthropic calls also the tool definitions, the whole message list, the system prompt and the
  arguments of the tool calls of the answer. Ask
  whether to send it. To keep it in the process: `trace_content=False`, `traceContent: false` or
  `RISICARE_TRACE_CONTENT=false`.
- An upgrade can change what is sent and how it is named, also with that switch set:
  - JavaScript `init({ apiKey: '' })` no longer turns tracing off: it reads `RISICARE_API_KEY`.
    Use `enabled: false`. An empty `RISICARE_TRACING` counts as unset, so tracing runs with a key.
  - Stored names change: Python `environment` at tier 0 is `development` (was `production`);
    JavaScript agent and phase span names. Saved filters and alert rules on old names stop matching.
  - A Python `HttpExporter` with no `api_key` of its own is left out. The exit drain can take 10 s.
  - With content capture off, most error text is now withheld (not all). `error_text=True` /
    `errorText: true` sends it as before. Ask the user first: an error message can repeat the prompt.
  - Python frameworks send fewer LLM spans: LlamaIndex helpers are internal spans, and a Pydantic AI
    `run_sync()` or a CrewAI `kickoff_async()` gives one span. A cancel gets no `error.code`. The spans
    of a framework agent turn carry the agent. Filters and alert rules can change.
  - New spans and cost appear (the Responses API, the Anthropic helpers, `parse`, google-genai; JavaScript:
    the `openai` stream helpers, off with `traceStreamHelpers: false`), so counts also go up. On openai 1.40 the `beta.chat.completions.parse` span is named `parse`, not `create`.
  - From Python 0.14.0 and npm 0.17.0: the arguments of the tool calls of the answer are sent with content on
    (Python: now also of a stream; JavaScript: of every OpenAI chat, Responses and Anthropic answer). The names,
    the count and the finish or stop reason are sent also with content off, and no option turns them off. The
    `is_error` flag of an Anthropic tool result is sent too (content).
  - JavaScript: a second `init()` also warns for `flushOnCrash` and `traceStreamHelpers`.
  - From Python 0.15.0 and npm 0.18.0: a span after `shutdown()` is counted (`after_shutdown`), and a span
    open at `shutdown()` that ends after it is `open_at_shutdown` (was `shutdown_residue`); either makes the
    next `flush()` false. Python: the `init()` line says `Tracing configured`, not `Tracing active`.
    JavaScript: `getTracer()` after `shutdown()` is a tracer, not `undefined`. Log filters, alert rules and
    tests on the old values change.
  - From Python 0.16.0 and npm 0.19.0: a DSPy program call is one trace (DSPy trace counts go down); CrewAI and
    OpenAI Agents tool calls are `tool_call` spans, and a failed tool makes an error trace (diagnosis, the
    `trace.error` webhook) also when the run ends ok; framework runs with no agent get one (`ReAct` and
    `AgentExecutor` become AGENT spans); `service.name` is on every span; each failed span has one exception record (was two on one span).
    Python `report_error()` inside a span is a child step and no longer marks the run as ended in error.
    JavaScript `RISICARE_TRACE_CONTENT=on` now turns content on. Spans that end in a quota pause wait with no content.
    Python `@agent`, `@trace`, `@session` and the phase decorators on a generator (a FastAPI `StreamingResponse`)
    make one span over the whole iteration, with its LLM calls as children (before: a 0 s span, and the body in
    traces of its own), so trace counts, the agent and session of LLM spans, and error traces change.
  - From Python 0.16.1 and npm 0.19.1: the error code names the cause (an HTTP status, a cut stream, a
    validation error, a guardrail); an error that no rule matches is `ORCHESTRATION.LIFECYCLE.CRASHED`, and
    `TOOL.EXECUTION.CRASHED` only on a tool span, so filters and alert rules on `error.code` change. The
    `session.end` marker is never a failed span. A close (`GeneratorExit`) or a cancel of a Python decorator
    or `with risicare.trace`, and an error named `AbortError` that ends a JavaScript `agent()`, phase
    wrapper or `withSession` (not the `APIUserAbortError` of the openai and Anthropic clients) is not an error (`risicare.lifecycle.status` = `cancelled`), so failed-trace counts go down. OpenAI
    Agents: one more span per turn (`openai_agents.agent/<agent>`); its LLM and tool spans are one level
    deeper. JavaScript: a streamed OpenAI chat or Anthropic answer has its completion text (content on).
  - With `RISICARE_STRICT_INSTRUMENTATION=1`, the program stops at boot on anthropic 0.30 or 0.40, or
    on google-genai 0.x (`partially_instrumented`).
  - Python, on `api.openai.com`: code that reads `stream.response.iter_lines()`, `stream._iterator` or
    `copy.copy(stream)` now sees the usage event. Set `stream_usage=False` for such code.
- Licence. Python 0.3.0 and earlier, and npm 0.6.0 and earlier, are MIT. Later releases are
  proprietary. Python 0.16.1, npm 0.19.1 and `risicare-core` 0.1.9 need no paid subscription: the
  terms of service of the user's organization apply. `risicare-core` 0.1.8 asks for a paid
  subscription, and Python 0.16.1 accepts it: install `risicare-core>=0.1.9`.
- If the user did not ask for an upgrade, ask before you do it.

## Upgrade steps

1. Write the answer about content capture in the `init()` call, unless the code sets it already.
2. Python: `pip install -U 'risicare>=0.16.1,<0.17' 'risicare-core>=0.1.9'`. JavaScript:
   `npm install 'risicare@^0.19.1'`. Use the project's package manager. A specifier such as
   `~=0.6.0`, `==0.3.0` or `^0.9.0` does not take the newest release: change it in the dependency
   file, then install.
3. Remove `RISICARE_ENDPOINT=https://app.risicare.ai` and any `endpoint` option with that host.
   Set no other host in its place. A proxy host of the user's own stays; it must serve `/v1/...`
   without `/api`, or the code passes `api_endpoint=` / `apiEndpoint`.
4. Remove any `/api/v1/...` URL that the code builds by hand, and any FixRuntime setting.
5. Fix what the upgrade breaks:
   - Python `init()`: every argument after `api_key` is keyword-only.
   - Scores: use `score(name=, value=, trace_id=)` / `score({ name, value, traceId })`. Remove code
     that scales a value into [0, 1] only for the SDK, if the user agrees.
   - `flush()` returns false after any loss. Do not treat that as a fault of the upgrade.
   - JavaScript: `Span` and `Tracer` are types only (`import type`). With a SIGTERM / SIGINT listener of
     the app, the SDK does not shut down at the signal; `await flush()` before any `process.exit()`.
   - Python pool workers have no SIGTERM flush: add `risicare.flush()` at the end of each task.
6. Run the Verify loop. Report the old version, the new version and each change you made.
