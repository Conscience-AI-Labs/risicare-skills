---
name: older-versions
description: "Read when the installed SDK is older than PyPI 0.22.0 or npm 0.22.2, or when the user asks to upgrade the SDK."
---
# Upgrade to the newest release

One SDK version is supported: the newest release, PyPI `risicare` 0.22.0 and npm `risicare`
0.22.2 today. This skill teaches only that version. An older install is not supported: upgrade it.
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
  arguments of the tool calls of the answer, and the arguments and return value of decorated or wrapped
  functions. It redacts only secret-NAMED values and URL credentials. Ask whether to send it. To keep it in the process: `trace_content=False`, `traceContent: false` or
  `RISICARE_TRACE_CONTENT=false`.
- An upgrade can change what is sent and how it is named, also with that switch set:
  - JavaScript `init({ apiKey: '' })` no longer turns tracing off: it reads `RISICARE_API_KEY`.
    Use `enabled: false`. An empty `RISICARE_TRACING` counts as unset, so tracing runs with a key. A second `init()` also warns for `flushOnCrash` and `traceStreamHelpers`.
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
  - From Python 0.17.0 and npm 0.20.0: the decorators and wrappers record the arguments and the return value (content on); a secret-named value and URL credentials are `<redacted>`; `risicare eval gate` with no criterion exits 101 (was 0); a LangGraph `interrupt()` is ok, not an error; a status message is cut at 500 code points; `init(metadata=...)` is on every span; `restore_trace_context()` does not adopt the session of a header; with content off a stack has no source line; a trial has one more span for each check (`risicare.eval.check`); tool-call arguments are compact JSON; a trace that lost spans has `risicare.trace.dropped_spans`; a stderr line follows the first accepted batch (`quiet` turns it off).
    JavaScript also: the crash send is on by default; the `exception` event is gone (read `exceptions[]`); a cancel on any span is not an error, a timeout is one; a LangGraph node span is `langchain.chain/<node>` and a stopped graph run is a cancel; a class instance in content is `<unserializable TypeName>`; `extractTraceContext()` gives both ids or neither. Filters, alert rules and scripts on the old values change.
  - From Python 0.18.0 and npm 0.21.0: eight faults get a new `error.code` (an HTTP 5xx other than 504: `TOOL.EXECUTION.CRASHED`; a gateway timeout: `TOOL.EXECUTION.TIMEOUT`; a stream cut on the network: `TOOL.EXECUTION.DEPENDENCY_FAILED`; a JSON parse failure gets a JSON code only when its text names the origin; all rules: `error-taxonomy.md`). Against an endpoint that sends the header `X-Risicare-Max-Span-Bytes`, long prompt and answer text goes whole. Text that the SDK cuts ends with `... [truncated]`, and `risicare.content.cut` names the key. A body above 65,536 bytes goes with gzip (`compress` is `auto`). Filters, alert rules and scripts on the old codes change.
  - From Python 0.19.0 and npm 0.22.1 (npm 0.22.0 was never published): a span has a token count only when it is the exact final usage of the provider. A value that is not a count removes every count of that usage and its cost, and a count that the provider did not give is absent, never 0 (Python: a Pydantic AI run span has no tokens, so doubled totals go down). More calls get spans and cost (Python: Mistral streams and agents, each Cohere chat path, Vertex AI chat sessions, Bedrock streams; JavaScript: the provider clients under `init()` with no patch call, Bedrock streams, OpenAI `parse()` and `runTools()`, Anthropic beta Messages), so counts go up. Python: a setting that is not valid (the sample rate, a batch setting) gets one WARNING and the default; a WARNING names the error type, and the text is at DEBUG.
    JavaScript also: Node.js 22.15.0 or later; the `ai` peer is `>=3.2.27`; the Instructor peer is `@instructor-ai/instructor` `>=1.0.0` (0.0.1 to 0.0.7 stop `npm install` with `ERESOLVE`: upgrade it, or ask the user about `--legacy-peer-deps`); one LLM call gives one LLM span with the LangChain and LlamaIndex handlers and `patchInstructor()` (`instructor.create` is `internal` over an `openai` client); `traceMessage` is `communicate:<fn>`, `traceDelegate` and `traceCoordinate` are `coordinate:<fn>`, and `message.to`, `delegate.to`, `message.type` and `coordinate.participants` are gone; LlamaIndex spans are `llamaindex.llm/<model>`; the provider of a Vercel AI span is the provider of the model, and of Claude on Vertex AI or Bedrock `vertexai` or `bedrock`; a Google model has no `models/` prefix; `getTracer()` is never `undefined`; `reportError()` inside a span makes a span for each call. 0.21.0 throws `Cannot read private member` on an untraced method or `withOptions()` of a patched client, and 0.21.x hangs on an `asResponse()` body of 120 KiB or more with openai 4.x or Cerebras 1.x. Filters, alert rules and scripts on the old values change.
  - From Python 0.20.0 and npm 0.22.2: in Python, Instructor over a client that the SDK does not patch has an LLM span with its tokens, so calls, tokens and cost go up; an OpenTelemetry bridge span that is not a model call is not an LLM span, so LLM calls go down. `max_input_messages_bytes` acts as given: above 65,535 it sends more, and exactly 49,152 now cuts the list. The finish reason of `google-generativeai` and `vertexai` is a word (`STOP`), not a number. `gen_ai.request.temperature` and `max_tokens` are absent when the call does not give them. New: `risicare.usage.incomplete`, `gen_ai.response.finish_reasons`, and `stream.end_reason` on each provider stream. JavaScript, from npm 0.22.2: one LLM span, not two, for a call with `init()` and a `patchX(client)` on a client whose resource is a subclass, and for `patchInstructor` over a traced Groq, Together or Cerebras client, so LLM calls, tokens and cost can fall by half there; `risicare.usage.incomplete` is new there too. Filters and alert rules on the old values change.
  - From Python 0.21.0: the value under a secret name (`password`, `token`, `credentials`, `jwt`, ...) is `<redacted>` also in `set_attribute`, events, links and `init(metadata=...)`, and a whole list or dictionary goes, there and in the input and output of a function and in tool-call arguments (`{"credentials": {"user": "bob"}}` loses the user too): use another name for a value that is not a secret. With content off, content inside a dictionary or a list there is removed. A mapping that is no `dict` (a `UserDict`, the headers of `requests`) is JSON of its entries, and a `deque` or a `set` is a list (before, each was its Python text): if its entries must stay in the process, do not set the object. JSON text that the SDK writes is compact, with the characters themselves (`{"n":"山田"}`). A `mask` that returns a dictionary, a list or an object for a text now gives `<risicare:mask-error>`: return a text. The mask gets more calls. Filters, alert rules and scripts on the old values change.
  - From Python 0.22.0: a secret-named value inside a JSON text (`json.dumps(...)`) in an attribute, an event, a link, `init(metadata=...)`, or the input and output of a function or a tool is `<redacted>`. An image in a chat message loses the query and the fragment of its URL, and a document, file, audio or video part there leaves only its kind (not the documents of a retriever, citations or `artifact`). A `mask` gets a dictionary of `set_attribute` as a dictionary first: a mask that takes every value as a text (`re.sub(..., value)`) raises, and the value is `<risicare:mask-error>`. Spans with a headers object in an event or a link are no longer lost, so counts can go up. An embeddings span has `gen_ai.operation.name` = `embeddings`, not `gen_ai.operation`. No longer sent: `gen_ai.latency_ms` (use the start and end of the span), `gen_ai.response.stream`, `.chunks`, `.events`, `.choices` and `.content_blocks`, `gen_ai.response.bedrock.latency_ms`, `gen_ai.request.bedrock.operation`, `gen_ai.prompt.history_count`, `framework.span_kind`, `framework.llamaindex.component`, most `framework.langchain.*`, `framework.langgraph.*` and `framework.instructor.*` names, `retriever.name`, `retriever.document_count`, `agent.action.tool`. A decorated function keeps its type, so mypy or Pyright can report a wrong call. Filters, alert rules and scripts on the old names change.
  - With `RISICARE_STRICT_INSTRUMENTATION=1`, the program stops at boot on anthropic 0.30 or 0.40, or on google-genai 0.x (`partially_instrumented`). Python, on `api.openai.com`: code that reads `stream.response.iter_lines()`, `stream._iterator` or `copy.copy(stream)` now sees the usage event. Set `stream_usage=False` for such code.
- Licence. Python 0.3.0 and earlier, and npm 0.6.0 and earlier, are MIT. Later releases are
  proprietary. Python 0.22.0, npm 0.22.2 and `risicare-core` 0.1.13 need no paid subscription: the
  terms of service of the user's organization apply. Python 0.22.0 needs `risicare-core>=0.1.13`.
- If the user did not ask for an upgrade, ask before you do it.

## Upgrade steps

1. Write the answer about content capture in the `init()` call, unless the code sets it already.
2. Python: `pip install -U 'risicare>=0.22.0,<0.23' 'risicare-core>=0.1.13'`. JavaScript (Node.js 22.15 or later):
   `npm install 'risicare@^0.22.2'`. Use the project's package manager. A specifier such as
   `~=0.6.0`, `==0.3.0` or `^0.9.0` does not take the newest release: change it in the dependency
   file, then install.
3. Remove `RISICARE_ENDPOINT=https://app.risicare.ai` and any `endpoint` option with that host. In `.env`, names only (`awk -F= '/^(export )?[A-Z_][A-Z0-9_]*=/{sub(/^export /,"",$1); if(length($1)<=40)print $1}' .env`); a listed `RISICARE_ENDPOINT` is not proof of the old address. This command removes only the old address, and prints the number of lines it removed and no value: `sed -E -i.rsk '\#^RISICARE_ENDPOINT=.?https://app\.risicare\.ai([^.:[:alnum:]-]|$)#d' .env && echo ".env: $(($(grep -c '' .env.rsk) - $(grep -c '' .env))) line(s) removed" && rm .env.rsk`. If the names still list it, leave it and tell the user that it is still set. In any other file (another `.env` file, a compose file, a start script), change no endpoint line before you tell the user which line and why. If you removed one there, name the file and the line in your final message. Say what the command reported; say nothing else about what a variable holds or does not hold.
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
