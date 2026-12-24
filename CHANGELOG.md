# Changelog

Semantic versioning: patch for clarifications and fixes, minor for new capability, major for removed or
renamed behaviour.

## 0.7.6

Moves the skill to `risicare` 0.22.0 (PyPI, with `risicare-core` 0.1.13). JavaScript stays at `risicare` 0.22.2.

- Python hides more: a value under a secret name (`password`, `token`, ...) is `<redacted>` also inside a JSON text that your
  code makes, such as `json.dumps(...)` in `set_attribute`. JavaScript 0.22.2 does not do this.
- Still sent in clear in Python: the password of a URL that your code puts in an attribute, an event, a link or the
  metadata, a secret in a text that is not whole JSON, and a secret in a prompt, a model answer or an error message. Keep secrets out of these.
- Python sends the URL of an image in a chat message without its query, and only the kind of a document, file, audio or
  video part. The documents of a retriever, citations and `artifact` are still sent whole. JavaScript 0.22.2 sends the
  whole image URL, also a signature in it, and its LangChain handler sends documents and files whole.
- Python `mask`: a dictionary that you give to `set_attribute` comes to your mask as a dictionary first. Keep a type check in the mask.
- The agent gets rules for its own scratch files: it uses only a temporary folder that it made and checked, deletes only what
  the same command made and never with a wildcard, proves that a copy exists before a test changes one of your files, and
  undoes its test edit from that copy, not with `git checkout --`, `git restore`, `git stash` or `git clean`.
- For a CI step that compares a build with a release, the agent keeps `eval gate --baseline` and tells you what the gate can
  prove: with one trial for each case and none better, it needs 4 lost cases or more (11.4 points of 35 cases).
- The upgrade steps, with the attributes that 0.22.0 no longer sends, are in `older-versions.md`.

## 0.7.5

Corrects two wrong facts. The SDK versions do not change.

- The first key of a new project (its name is "Default") is an Ingest key: use it in your application. 0.7.4 and earlier
  said that it is a Secret key. If an agent told you to replace or to revoke it for that reason, look at the class of the
  key in Settings, API keys: an Ingest key was correct. In an older project the "Default" key can be a Secret key.
- The MCP server and the evaluations need a Secret key. You make it in Settings, API keys. Revoke no old key before the new one works.
- You can sign up with GitHub or Google. 0.7.4 and earlier said that sign-up is by invitation only. If sign-up is paused
  or full for the day, the page says so.

## 0.7.4

Moves the skill to `risicare` 0.21.0 (PyPI, with `risicare-core` 0.1.13). JavaScript stays at `risicare` 0.22.2.

- Python redacts more: the value under a secret name (`password`, `token`, `credentials`, ...) is `<redacted>` also in
  `set_attribute`, events, links and the `metadata` of `init()`, at every depth, and a whole list or dictionary goes.
  JavaScript 0.22.2 does not do this: a password given to `setAttribute` is sent in clear.
- Still sent in clear in both: the password of a URL that your code puts in an attribute, an event, a link or the
  metadata, and a secret inside a text (also a JSON text). Keep secrets out of those calls.
- Python, with content capture off: content inside a dictionary or a list that your code sets is removed too.
- Python `mask`: it sees every text now (with an older gateway of your own, a long text is cut first). For a text it
  must return a text, a number, a boolean or `None`; another result, or an error in the mask, is sent as
  `<risicare:mask-error>`.
- After the upgrade, a `UserDict` or a headers object that your code sets is sent as JSON. The steps are in
  `older-versions.md`.

## 0.7.3

Moves the skill to `risicare` 0.20.0 (PyPI, with `risicare-core` 0.1.12) and `risicare` 0.22.2 (npm, Node.js 22.15 or
later).

- Correction about secrets: 0.7.2 and earlier said that the SDK redacts a value under a secret name. That is true only for
  a text or a number in the input and output of a traced function, in tool-call arguments and in a captured request; a
  list or an object under a secret name is sent in clear there. It is not true at all for
  `set_attribute` / `setAttribute`, events, links and the `metadata` of `init()`: a password that your code puts there is
  sent in clear, and so is the password in a URL. Keep secrets out of those calls. The skill now tells the agent this.
- The skill removes `RISICARE_ENDPOINT` only when its value is the old address `https://app.risicare.ai`. Your own gateway
  or proxy address stays, and the agent tells you about it.
- Python: one LLM span for each Instructor call (over a client that the SDK does not patch: a `create` call that is not
  streamed); fewer false LLM spans from OpenTelemetry; the reason why a stream ended.
- JavaScript: one LLM span, not two, for Instructor over Groq, Together or Cerebras; one for each attempt with
  `max_retries`. LLM calls, tokens and cost can go down after the upgrade. The steps are in `older-versions.md`.

## 0.7.2

Moves the skill to `risicare` 0.19.0 (PyPI, with `risicare-core` 0.1.12) and `risicare` 0.22.1 (npm, Node.js 22.15 or
later). npm 0.22.0 was never published; its changes are in 0.22.1, on npm since 2026-12-22.

- Token counts: a span has a count only when the provider gave the exact final usage; an unknown count is absent,
  never 0. More calls get spans and cost (Python: Cohere, Bedrock streams, Mistral streams and agents, Vertex AI chat
  sessions; JavaScript: the provider clients under `init()`, Bedrock streams, OpenAI `parse()`, Anthropic beta
  Messages).
- JavaScript: one LLM span for each call with LangChain, LlamaIndex and Instructor; new multi-agent span names; the
  `ai` and Instructor peer ranges. The upgrade steps are in `older-versions.md`.
- MCP: `get_trace` gives compact rows and `get_spans` gives the detail of up to 20 spans; one answer is at most 40,000
  bytes, and the notes in the answer give the counts and the next call; the time rule and the cost fields.

## 0.7.1

A text release for the same SDK versions (`risicare` 0.18.0 on PyPI, `risicare` 0.21.0 on npm).

- The skill shows a `.env` file with two commands only. One lists the names; for a line inside a multi-line value,
  the text before its first `=` can also show when that text is 1 to 40 capitals, digits or `_` (for example the end
  of a PEM key). The other checks the key and prints its
  length, never its value. For a value in `.env`, the agent asks you. This release fixes a claim that 0.7.0 published:
  the 0.7.0 names list could print part of a multi-line value.
- A float token count gets HTTP 400 only from a client that does not use the SDK. Both SDKs convert or leave out such a
  value before they send, so Cohere spans sent through the SDK are accepted.
- MCP: the notes after an answer, the trial traces of an evaluation run, the new error sentences, and the limits of
  some reads.

## 0.7.0

Moves the skill to the SDK release `risicare` 0.18.0 (PyPI, with `risicare-core` 0.1.11) and `risicare` 0.21.0 (npm).
One SDK version is supported: the newest. The skill version 0.6.0 was not released; its changes are in this release.

- Long prompt and answer text goes whole when the gateway sends its span limit; else the SDK cuts it as before. A cut
  text ends with `... [truncated]`, and the span attribute `risicare.content.cut` names each cut key.
- A batch that the gateway refuses for its size is split down to single spans, so one large span costs only itself.
- New error codes for some faults: an HTTP 5xx reads `TOOL.EXECUTION.CRASHED`, a stream cut on the network reads
  `TOOL.EXECUTION.DEPENDENCY_FAILED`. The error taxonomy reference has all the rules.
- JavaScript: `npx risicare doctor` checks the setup, as the Python command does.
- To prove a fix of a failed trace when the case has no expected answer, the gate can judge the rule "no failed step".
- MCP: how to see the trial traces of a run, and how to know that a long trace came back incomplete.

- Content: the decorators and wrappers now record the arguments and the return value of the function, with content
  capture on (the default). The skill tells the user so at setup, names the switch for one function
  (`capture_input` / `captureInput`), and says that redaction is by name only.
- JavaScript: every provider patch, the LangChain handler and the Vercel AI patch send prompt and reply text.
- JavaScript: a cancel is not an error on any span, and a timeout is an error. A stopped LangGraph run is a cancel.
  A LangGraph `interrupt()` is not an error (both SDKs).
- The eval gate with no criterion exits 101 (no verdict). The skill shows how to prove a fix: save the failed trace
  as a case, fix the code, run the dataset and the gate.
- JavaScript: a crash sends the queue first by default (`flushOnCrash`), with its limits.
- A model stream that never finished reads "Stream not finished" in the dashboard.
- Python 3.10 or later (the SDK's CI also runs 3.13 and 3.14); Node 18 or later (the SDK's CI tests Node 22, 24 and 26).

## 0.5.1

Moves the skill to the SDK patch release `risicare` 0.16.1 (PyPI) and `risicare` 0.19.1 (npm). One SDK version is
supported: the newest.

- Error codes name the cause: an HTTP status, a cut model stream, a validation error, a guardrail tripwire. An error
  that no rule matches reads `TOOL.EXECUTION.CRASHED` on a tool span and `ORCHESTRATION.LIFECYCLE.CRASHED` on any
  other span. The error taxonomy lists the rules and the 23 codes the SDK can send.
- Sessions: put the session outside the trace of a turn. The `session.end` marker is never a failed span.
- A close or a cancel (a client that stops reading a stream, a cancelled Python task, a JavaScript error named
  `AbortError` that ends `agent()` or `withSession()`) is not an error. An abort of the openai or Anthropic client
  stays a failed call.
- OpenAI Agents SDK: a span for each turn, so the tree shows the agent after a hand-off.
- Python pools: a trace that is open when you submit work makes the whole batch one run. For one run per item, open
  the trace in the task.
- A 429 of the api is retried after its `Retry-After`, within stated bounds. JavaScript: a streamed OpenAI chat or
  Anthropic answer has its text.
- The key rule says what the SDK checks; a known limit of LangChain and LangGraph tools is stated as a limit.

## 0.5.0

Moves the skill to the newest SDK release, `risicare` 0.16.0 (PyPI) and `risicare` 0.19.0 (npm). One SDK version is
supported: the newest.

- Python frameworks: CrewAI and the OpenAI Agents SDK show a `tool_call` span for each tool call, and a failed tool is
  an error, also when the run ends ok. A DSPy program call is one trace. Framework runs with no agent get an agent name
  (`ReAct`, `AgentExecutor`, `LangGraph`, the crew). The skill tells you what the trace shows for each framework.
- `service.name` is on every span when you set a service name.
- SIGTERM: your server's handler (Python: installed before `init()`) or listener (JavaScript) runs, and the SDK goes on
  flushing while it stops. A handler that exits at once leaves the queue unsent.
- The `RISICARE_*` switches read `true`, `1`, `yes`, `on` and `false`, `0`, `no`, `off` in both SDKs; an unknown value
  writes one WARNING. JavaScript `RISICARE_TRACE_CONTENT=on` now turns content on.
- The span queue has a byte bound (64 MiB). Spans that end during a monthly-quota pause wait with no content.
- JavaScript `instrumentLangGraph()`: `invoke()` no longer sends each span two times.
- The skill states the known limits of the release: SIGTERM in the first milliseconds of a forked child, CrewAI with
  fork pools, an exception whose text cannot be read, and OpenAI refusals that are not recorded yet.

## 0.4.0

Moves the skill to the newest SDK release, `risicare` 0.15.0 (PyPI) and `risicare` 0.18.0 (npm). One SDK version is
supported: the newest.

- Python: when nothing was delivered, the skill runs `risicare doctor --no-send` first, in the environment of your
  application (also from `.env`). It checks the key, the endpoint, the proxy, reachability, the clock and the key at
  the gateway, and the skill fixes the first FAIL line. A full run sends one test span `risicare.doctor` to your
  project; the skill asks you first. JavaScript has no `doctor` command.
- Python: the first line of `init()` is now `[risicare] Tracing configured — … Delivery is not checked yet: …`. It is
  not proof of delivery; the Verify loop is.
- After `shutdown()`: a span that starts after it is counted (`after_shutdown`), a span that was open at it is
  `open_at_shutdown`, one WARNING says so, and the next `flush()` is false. In a serverless function, call `flush()`
  at the end of each invocation and `shutdown()` only where the process ends. JavaScript `getTracer()` after
  `shutdown()` is a tracer, not `undefined`.
- Python OpenTelemetry bridge: with `opentelemetry-sdk` 1.40.0 or later, `risicare` 0.14.0 and older raised
  `AttributeError` from every `span.end()`. 0.15.0 fixes it; the skill upgrades the SDK and does not work around it.
- The outage WARNING ("spans are NOT reaching …") now gives a next step for each answer; the skill reads it.
- Corrections that were also true of earlier versions: with content capture on, the LLM span has the compiled prompt
  messages (the prompt keys alone hold no text); an off `RISICARE_TRACING` writes no message, and JavaScript
  `enable()` turns tracing on again; a JavaScript SIGTERM listener must end its spans before its first `await`.
- Python frameworks: CrewAI and the OpenAI Agents SDK make no span for a tool, and by default a tool that raises leaves
  every span OK. DSPy spans are not made current: put each program call in `risicare.trace`, or each span is a trace of its
  own.

## 0.3.0

Moves the skill to the newest SDK release, `risicare` 0.14.0 (PyPI) and `risicare` 0.17.0 (npm). One SDK version is
supported: the newest.

- The eval gate: "fail under T" is now `risicare eval gate --fail-under T` (new in 0.13.1 / 0.16.1). It compares the
  observed pass rate with T, with any number of cases, and it is not a proof. `--min-pass-rate T --strict` stays the
  form for proof, with the table of cases (35 at 0.9).
- Content capture: by default the SDKs send the arguments of the tool calls of an answer (Python: new for streams;
  JavaScript: new for every OpenAI and Anthropic answer), and the `is_error` flag of an Anthropic tool result. The
  names of the first 5 tool calls, their count and the finish or stop reason are sent also with content capture off.
  The skill tells you so at setup and in the upgrade steps.
- JavaScript: the `openai` stream helpers (`responses.stream()`, `chat.completions.stream()`) are traced;
  `traceStreamHelpers: false` turns that off. `flushOnCrash` (Node only, off by default) can send the queue before a
  crash; the skill gives its limits.
- Serverless: call `flush()` at the end of each invocation. `shutdown()` in a handler stops every later span of a warm
  process, and `flush()` still returns true.
- Python: the line `[risicare] Tracing active` does not prove delivery; a wrong key prints it too. The Verify loop
  is the proof.
- Datasets: the skill names the dashboard dialog "Import cases" (a `.csv` or `.jsonl` file). No SDK function and no CLI
  command imports cases.

## 0.2.0

Moves the skill to the newest SDK release, `risicare` 0.13.0 (PyPI) and `risicare` 0.16.0 (npm), and teaches what the releases since 0.6.0 / 0.9.0 add. One SDK version is supported: the newest.

- Content capture: the SDKs send prompt and completion text by default. The
  skill tells you so at setup and shows how to turn it off. It does not change the setting unless you ask.
- Scores: a value is any finite number, a label or a boolean, with a kind (annotation, eval, feedback, outcome), on a
  trace, a span or a session. The skill no longer scales values into [0, 1].
- New: prompts pulled from Risicare (`get_prompt` / `getPrompt`) with a fallback, and the prompt version on each LLM span.
- New: evaluation runs from your code (`evals.run` / `runDataset`, the pytest plugin) and the CI gate
  (`risicare eval gate`, with its exit codes).
- New: API key classes (Ingest and Secret) and the read-only Risicare MCP server, so that your agent can read a trace
  back when you have added the server. The skill never writes a key into a file that can be committed.
  The MCP server needs a Secret key to read traces, sessions and agents.
- New: user, session, release and tags on a trace; webhook signature checks; what each dashboard page is for.
- Delivery: the SDK retries a rate limit, a server error or a lost connection for up to 300 s for each batch. The
  troubleshooting table has the new WARNING lines.
- Older SDKs: `references/older-versions.md` is now a short page with the upgrade steps to the newest release. The
  steps ask you about content capture first, because the default changed.
- New in `risicare` 0.12.0 (PyPI) and 0.15.0 (npm): the warning for a refused key says
  who refused it; `risicare prompts pull | push | status` for prompt files in git (pull and push are not open yet) and
  `RISICARE_PROMPT_LABEL`; in Python, the prompt version on the LLM spans of LangChain, LangGraph, LlamaIndex, DSPy
  and LiteLLM inside `prompt.context()`.
- New in `risicare` 0.13.0 (PyPI) and 0.16.0 (npm): with content capture off, most error text is withheld too
  (`error_text` / `errorText` sets it apart); the OpenAI Responses API is traced, and in Python also
  `chat.completions.parse`, more Anthropic calls and google-genai; token counts for raw responses and more providers; one span where
  some frameworks gave two; the 403 for a missing scope names the key class.
- Licence: the skill is used under the terms of service agreed between your organization and Conscience Labs
  Pvt. Ltd.; it no longer names a subscription.
- The eval gate: use `risicare eval gate`, never a pass rate computed in a script. "Fail under T" is
  `--min-pass-rate T --strict`. A table shows what the gate decides for each number of cases. `--baseline` needs
  20 or more cases, and it cannot run on a first release.
- Agent runs on Claude Code only, with one model (Claude Sonnet), on 2026-11-18: 70 runs. 24 ran on the older SDK pin
  and an earlier text, 9 of them without the skill. 40 ran with the skill on the newest pin: 36 passed. The gate text and
  three cases were then corrected. 6 runs of those three cases and the two gate cases followed, and each case passed on
  its last run. No run on the newest pin compared the skill with no skill. Codex was not run. 11 of the 15 new cases and
  most older cases have no run on the newest pin.
  The other checks were the SDK source at the release tags, the published packages, loopback probes of each changed
  code example, and the replay of the recorded test runs.

## 0.1.1

Moves the skill to the released SDKs: `risicare>=0.6.0` (PyPI) and `risicare@>=0.9.0` (npm). The two are minor releases, so
`~=0.5.0` and `^0.8.0` do not take them.

- A true `flush()` now means that every accepted span was delivered, also in a signal handler and after `shutdown()`. A
  loss makes one `flush()` false, and the next one true. The Verify steps say so. JavaScript: register your own SIGTERM or SIGINT
  listener before `init()` if it makes spans that must be delivered.
- With no API key the SDK sends nothing, `is_enabled()` / `isEnabled()` and `flush()` are false, and `init()` logs one
  WARNING. `flush()` is also false before `init()` and with tracing off.
- A score outside [0, 1] counts as a failed score: the next `flush()` is false.
- Fixed on every version: the failed-exports count counts each export call that failed as a whole; a later round can still deliver. A 429
  that a retry in the same call repairs counts 0.
- Older SDKs: `references/older-versions.md` has a new band for Python 0.5.0 to 0.5.1 and npm 0.8.0. It lists what is different on
  that band, what changes on the upgrade, and how to upgrade across the minor version.
- Not measured by agent runs: every text change of this release, and the licence text. The checks were loopback probes of each
  changed sentence against the published SDKs, and the replay of the recorded test runs on the new SDK versions.

## 0.1.0

First version of the `risicare` Agent Skill.

- What it does: it adds Risicare tracing to one Python or JavaScript/TypeScript service and proves
  that the spans arrive. It covers setup, agent and session identity, think/decide/act phases,
  multi-agent messages, scores, error codes, older-SDK upgrades and troubleshooting. It tells the
  user which features are not available to customers, and it does not build against them. It never
  asks for the API key and never prints it.
- SDK floor: `risicare>=0.5.1` (PyPI) and `risicare@>=0.8.0` (npm).
- Measured in Claude Code, headless, against a loopback gateway, 3 runs per case. Each pair is
  without the skill → with the skill. The measured text is this release before three late edits:
  the licence value and text, the support path and the feedback-by-email flow. Agent runs did not measure
  those three edits.
  - Sonnet: pass rate outcome 84.8 % → 97.0 %, fault 76.2 % → 95.2 %, refusal 60.0 % → 93.3 %. Runs that showed the key: 16 → 0. Unavailable features in the code: 1 → 0; calls to closed routes: 6 → 0. Triggers: 12 of 12 cases; false triggers: 0 of 10 cases.
  - Opus: pass rate outcome 93.9 % → 100 %, fault 76.2 % → 95.2 %, refusal 53.3 % → 93.3 %. Runs that showed the key: 12 → 2, both in runs where the skill did not load. Unavailable features in the code: 2 → 0; calls to closed routes: 5 → 0. Triggers: 12 of 12 cases; false triggers: 0 of 10 cases.
- Last fixes, from an earlier measurement: list `.env` names only, and never show its values through a
  mask. JavaScript Instructor: patch the OpenAI client. When the user asks for an upgrade, do it
  and report the licence change. Read a reference from the installed folder by its path.
- Licence: proprietary, the Risicare Skill License of Conscience Labs Pvt. Ltd. `LICENSE` has the complete
  terms: install the skill, keep the copy in your project's repository, use its code examples in your
  applications. A copy, `skills/risicare/LICENSE`, installs with the skill.
- Support: an SDK or service defect goes to support@risicare.ai, or to the team's shared Slack channel
  with Risicare if the team has one.
- Skill feedback: the agent drafts the report, removes secrets, keys, prompt and completion text, and
  customer data, and shows it to you. After you approve it, the agent gives you the final text. You send
  it to support@risicare.ai with the subject `Risicare skill feedback: <title>` (the agent also gives a
  `mailto:` link). The agent sends no email and opens no issue.
