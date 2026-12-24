---
name: architecture
description: "Read when you need the hosts, what a customer can reach or the ingest answer. Also read for the content and PII rules, or for when a trace becomes visible."
---
# Architecture

## Hosts

| Host | What the SDK sends there | Customer with a project key |
|---|---|---|
| `ingest.risicare.ai` | Spans: `POST /v1/spans`. The gateway also takes `/v1/spans/batch`, `/v1/traces` and `/v1/otlp/v1/traces` | Yes |
| `api.risicare.ai` | Scores: `POST /v1/scores` (limit: 3,000 requests per 5 min per IP address). Prompt pulls: `GET /v1/prompts/resolve`. Evaluation runs: `/v1/evaluations*`, `/v1/datasets*`. FixRuntime: `GET /v1/fixes/active` | Yes, for these paths, with a key that holds the scope. Without a key they answer 401. The read routes `/v1/traces*`, `/v1/sessions*` and `/v1/agents*` are not public |
| `app.risicare.ai` | Nothing. It is the dashboard, and it serves the MCP server at `/api/mcp` | Signed-in people. `/api/mcp` takes an API key. `/api/v1/*` answers 401 to an API key |

The SDK defaults are `https://ingest.risicare.ai` (spans) and `https://api.risicare.ai` (the rest).
Set no endpoint. Scores, prompt pulls and runs go to the first of: the `api_endpoint` / `apiEndpoint` argument; the
`endpoint` argument; `RISICARE_API_ENDPOINT`; `RISICARE_ENDPOINT` when no `endpoint` argument is
given; `https://api.risicare.ai`. The two `endpoint` settings are skipped when they name the
default ingest host. So a leftover `RISICARE_ENDPOINT=https://app.risicare.ai` sends scores to
the dashboard. It answers 307 to its login page. The SDK follows no redirect, and logs
`score … failed: HTTP 307`. Remove it.
`app.risicare.ai` still takes `POST /v1/spans` through a temporary route. Its removal is
scheduled; then spans sent there fail, with an export WARNING. Do not send new code there.

## What a customer can and cannot do

- An Ingest key writes spans and scores and pulls a prompt version. A
  Secret key also runs evaluations and reads the verdict (`risicare eval gate`, the whole CLI).
- Reads are in the dashboard or through the read-only MCP server. Trace delete is not built.
- Fix application and diagnosis are held. Never enable FixRuntime.

## Authentication

- The gateway reads only `Authorization: Bearer <key>`; the SDK sends it on every call. A
  request with only `X-API-Key` gets 401.
- The key is opaque. Do not judge the key by its prefix, length or format. Do not print or log it.

## The ingest answer

| Answer | Meaning |
|---|---|
| 200 `{accepted, rejected}`, plus `errors: [{index, error}]` and `ignored` only when they are not empty | The accepted spans are in the queue. A 200 does not mean they are stored yet |
| 200 with `rejected > 0` | The rejected spans are lost (all of them when `accepted` is 0). The SDK counts them in rejected spans and does not retry |
| 200 `{accepted: 0, rejected: 0}` | The SDK counts the batch as not delivered (`transport_refused`) and does not send it again |
| 200 with `reason: monthly_quota_exceeded` | The organisation used its monthly event quota. The gateway stores nothing. The SDK pauses the export (300 s), keeps the spans in its queue (a span that ends in the pause has no content) and then sends one batch as a probe. A span is lost (`quota_exceeded`) only when the queue overflows or a probe is discarded |
| 401; 429 `RATE_LIMIT_EXCEEDED` | 401: missing or refused key. 429: gateway rate limit, by default: 10,000 requests/s per project, 100 requests/s per IP. Has `Retry-After`. The edge's 429 has none |
| 413 `TOO_MANY_SPANS`, `TOO_MANY_ATTRIBUTES` | Over the per-request cap: 10,000 spans or 24,000 attribute pairs. Permanent for that payload. The SDK splits the batch, as for any 413 |
| 413 `PAYLOAD_TOO_LARGE`, `DECOMPRESSED_PAYLOAD_TOO_LARGE` | Request body over 10 MB, or a gzip body that inflates past it. The SDK splits the batch in two, and each part again, down to one span (0.1 s apart); it splits a body over 8 MiB before the send. It sends a single span that gets 413 one more time with only its facts (ids, name, status, times, error, model, usage); a 413 to that drops it (`too_large`) |
| 503 `QUEUE_NEAR_CAPACITY`, `REDIS_MEMORY_HIGH`, `BUFFER_FULL`, `ENQUEUE_UNCONFIRMED` | The spans were not queued (load shedding or a queue failure); retry later |

The SDK reads this answer for you. It retries 408, 429, 500, 502, 503, 504, a connection error
and a timeout, with backoff (it reads `Retry-After`), for up to 300 s for each batch
(`retry_horizon_s` / `retryHorizonS`). Then it drops the batch: `retry_exhausted`. An outage
longer than that loses spans. Every other answer (401, 403, 404, 422, a redirect, a 2xx that is
not an ack) is sent one time and dropped as `transport_refused`. Each drop writes a WARNING.
The metrics give the counts: exported spans (accepted only), rejected spans, and dropped spans
by reason (`unacknowledged`: the answer does not account for the span), and spans sent again with only their facts (`facts_resent_spans` / `factsResentSpans`).

## Content and PII

- Prompt and completion text is sent BY DEFAULT: the SDK switch
  `trace_content` / `traceContent` is on. It reaches storage unless the project's content
  setting is off; then the gateway replaces it with `<risicare:content-omitted>`.
- With capture on, an OpenAI or Anthropic call also sends the tool definitions, the system
  instructions and the whole message list (`gen_ai.tool.definitions`,
  `gen_ai.system_instructions`, `gen_ai.input.messages`; with no span-limit header (below) the list is cut at 49,152 bytes,
  `max_input_messages_bytes` / `maxInputMessagesBytes`; else it follows the span limit. A value that you set is a cap: Python from 1,024 up to the span limit, or 65,535 with no header; JavaScript 1,024 to 65,535, and exactly 49,152 counts as not set). The `is_error` flag of an Anthropic tool
  result stays in that list. The arguments of the tool calls of the answer, also of a stream, are content too
  (`gen_ai.completion.0.tool_calls.{j}.arguments`, after `mask`; the two SDKs can write the same
  arguments with other spacing and other escapes, so parse them, do not compare the text).
  The framework integrations send text too (a tool span: `tool.input` and `tool.output`). Images in these messages: Python sends the URL without the query and the fragment (a signed link is dead; a public image that needs its query does not load in the trace), and of a document, file, audio or video part only the kind (the documents of a retriever, citations and `artifact` are sent whole); JavaScript sends the whole image URL, also a signature in it, and its LangChain handler also sends the text and the URL of documents and files. In both, a message list given to your own traced function, and a link in a plain text, go with the whole URL. JavaScript: every provider patch, the LangChain handler and the Vercel AI patch send the text that the Python SDK sends for the same call; the integrations reference names the gaps.
- The decorators and wrappers (Python `@agent`, `@trace`, the phase decorators; JavaScript `agent()`, the phase wrappers) record the arguments and the return value of the function: an agent span has `gen_ai.input.messages` (role `user`) and `gen_ai.output.messages`, another span `input.value` and `output.value`. `capture_input=False` / `capture_output=False` (JavaScript `captureInput: false` / `captureOutput: false`) turn it off for one function.
- How much text goes: a 2xx answer of the gateway carries its limit for one span, `X-Risicare-Max-Span-Bytes` (the Risicare gateway sends 5,242,880; measured 2026-12-19). Before the first answer of a process, and while the newest answer has the header, the SDK sends each text whole while the span fits (the header value, else 5 MiB; `max_span_bytes` / `maxSpanBytes` / `RISICARE_MAX_SPAN_BYTES` sets a lower cap, 16,384 to 5 MiB). After an answer with no header, it cuts as before: 10,000 characters for one message or answer, the first 10 messages and the first 5 tool calls, 131,072 bytes of text for one span; it writes one INFO line `the endpoint does not take full content`. A cut text ends with `... [truncated]`, and the span attribute `risicare.content.cut` names each cut key with its reason (`value_cap`, `item_count`, `span_budget`, ...; key names and sizes only). A value that JSON cannot write (NaN, infinity; JavaScript also a BigInt or a cycle) is `<risicare:content-omitted>` (`value_unreadable`), and the span is still sent; a Python value that holds itself is `... [truncated]` (`value_cap`). A body above 65,536 bytes goes with gzip (`compress` / `RISICARE_COMPRESS`, default `auto`); a 415 answer turns gzip off with one WARNING.
- To keep text in the process: `init(trace_content=False)`, `init({ traceContent: false })` or
  `RISICARE_TRACE_CONTENT=false`. The argument wins over the variable. Then provider spans
  carry no text, and a content attribute set by hand becomes `<risicare:content-omitted>`. Python also removes it at every depth of a dictionary or a list given to `set_attribute`, an event, a link or `init(metadata=...)` (`{"step": {"content": "..."}}`). Known limit of JavaScript: content inside an object given to `setAttribute`, an event, a link or the `metadata` of `init()` is still sent. In both, a text that you put under another key (`prompt`, `messages`) is sent.
  The project setting acts after the text has left the process.
- With content off, the SDK withholds most error text: the status message, the exception messages and their copies in a stack, `error.message`, `exception.message` and `error.stack`. The type, `error.code`, the status and the stack frames stay. `error_text=True` / `errorText: true` sends the text, which can repeat the prompt: set it only when the user asks.
- Sent also with content off: the names of the tool calls (the first 5 with no span-limit header), the tool count and the finish or stop reason (also of a stream; no option turns them off), the request parameters, the prompt keys (`risicare.prompt.*`) and a score comment: KNOWN-ISSUE (risicare-sdk #68). With content off, a stack keeps its frame lines and loses the source lines, and the eval runner sends `Type: <risicare:content-omitted>` for an error. Error text that still leaves the process: a line with the exact shape of a stack frame; the attributes `error`, `error.details` and `exception`: KNOWN-ISSUE (risicare-sdk #206); an attribute that the code sets under another key; and all of it when `RISICARE_ERROR_TEXT=true` is in the environment and the code sets only `trace_content=False`. Keep user data out of tool names and error messages.
- The SDK redacts by NAME only, best effort: in a traced function's input and output, in tool-call arguments and in a captured request, the value under a secret name (`api_key`, `password`, `secret`, `credentials`, `authorization`, `cookie`, `access_token`, `private_key`; `token` and `auth` only as the whole name) is `<redacted>`, and so are the user and password of a URL. Python: the whole value goes, also a list or a dictionary (a boolean and `None` stay), and the name rule also acts in `set_attribute`, events, links and `init(metadata=...)`, at every depth. JavaScript: only a text or a number goes; a list or an object under such a name is sent in clear, and nothing is redacted in `setAttribute`, events, links and `init({ metadata })`: `setAttribute('password', 'x')` is sent in clear. In both, the password of a URL in an attribute, an event, a link or the metadata is sent in clear, and so is a secret under another name, in a plain string return value, or inside a text that you set (JavaScript: also a JSON text). Python reads a JSON text too, at every depth (`json.dumps({"password": "x"})` is sent with `<redacted>`), but not a text that does not parse (single quotes, a cut text, JSON inside a sentence), and not a prompt, a model answer, an error message, a stack or a status message. Python does not find a secret in a pair (`("password", "x")`), in a `namedtuple` in an attribute, or in the text of an object of your own class. Do not give the SDK such a value. In a traced function, JavaScript writes a class instance as `<unserializable TypeName>`, and Python sends a dataclass, an attrs class, a `NamedTuple`, a `SimpleNamespace` and a pydantic model field by field (a secret-named field is `<redacted>`); only another object becomes `<unserializable TypeName>` (the SDK does not call its `str()`). For more, use the `mask=` / `mask` callback or turn capture off. Python: a mask that changes only text sees every text (a dictionary as one JSON text, where a quote is `\"` and a line break `\n`; a list item by item). A dictionary given to `set_attribute`, an event or a link comes to the mask as a dictionary first, inside a list with the list; in `init(metadata=...)` only its text comes. With an endpoint that states no span limit (an older gateway), a long text is cut first, so a part of a match can be sent. Keep the type check: `return re.sub(...) if isinstance(value, str) else value`. For a text, return a text, a number, a boolean or `None`: a list, a dictionary or an error in the mask gives `<risicare:mask-error>`. Known limit of the JavaScript `mask`: a mask that changes only text does not see the text inside an object or an array given to `setAttribute`, an event or a link, and that text is sent: give such a value as `JSON.stringify(value)`. The server does PII redaction.
- At a first setup, tell the user that text is sent by default, and how to turn it off. Turn
  it off when the user asks. A Secret key can read stored text back through the MCP server.

## Cost

- The server calculates the cost of each LLM span from its price table. For a model that the
  table knows, the server price wins over a cost that the span carries. For an unknown model, a
  sent cost is kept; with none, the fallback price applies, marked "estimated".
- Cached and reasoning token counts are sent for OpenAI, Anthropic, Gemini, Bedrock Converse, Groq, Cerebras and Together (Python: LiteLLM too), when the provider gives them. Other providers send no cache counts. A span has a token count only when it is the exact final usage of the provider: a count that the provider did not give is absent (never 0), and one value that is not a count (a fraction, text, a negative number) removes every count of that usage. An LLM span that ends with no count says why in `risicare.usage.incomplete`: `stream_incomplete` (the stream did not reach its end) or `no_usage`; a call that failed before any answer has only its error.
- An OpenAI stream sends counts only when the request asks. Python asks on `https://api.openai.com` (`stream_usage`), but not for a `with_raw_response` or `with_streaming_response` stream, and not under a framework that holds the LLM span, except a LlamaIndex stream. Another host and JavaScript need `stream_options` `include_usage`, or `stream_usage=True` / `streamUsage: true`: a host that refuses the field fails that call, with one WARNING. Ask the user first. `streamUsage` does not change the request of a JavaScript stream helper. A LiteLLM stream needs `include_usage` in the LiteLLM call.
- Bedrock, Vertex and `provider/model` ids get the fallback price. Batch discounts and priority,
  regional or long-context tiers are not applied. A call with no LLM span or no token counts
  has no cost. Never present the dashboard cost as the price or the bill.

## Visibility

A span is usually visible in the dashboard within seconds of the 200, later under load. Give
the user the dashboard link. With the MCP server and a Secret key, `get_trace` can
read the trace back; on a 403 give the link only. Never poll an HTTP route for it.
