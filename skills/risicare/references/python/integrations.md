---
name: integrations-python
description: "Read when the code uses an LLM provider SDK or an agent framework, to choose how Risicare traces it."
---
# Integrations (Python)

## Prerequisites

- Setup is done. You listed the provider and framework packages from imports and dependencies.

## Steps

1. Find each package in the tables below. "Verified": a span arrived from the real package.
   "Known defects": instrument it and tell the user the defects. "Unverified":
   instrument it, prove it with a span, and tell the user that it is not verified. "Not
   traced": tell the user, and stop for that package.
2. Activation is automatic. `risicare.init()` patches the packages that are already imported,
   and a later import is patched when it returns. The import order does not matter. You write
   no patch call.
3. Bedrock is patched when `botocore.client` loads (`import boto3` does). Vertex AI is patched
   when `vertexai.generative_models` loads. Until then the state is `pending`.
4. Install an extra only when the project does not already depend on the package:
   `pip install 'risicare[langchain]'`.
5. Run the Verify loop. Count one LLM span per provider call, plus the framework spans below.

## Code

<!-- checked against risicare 0.21.0 -->
```python
import risicare
risicare.init()
import anthropic                                    # an import after init() is traced too
state = risicare.get_instrumented_modules()["anthropic"]["state"]   # "instrumented"
```

## If the code shows… add…

| Provider (module) | Status | Notes |
|---|---|---|
| OpenAI (`openai`), also OpenAI-compatible hosts by `base_url` | verified | `chat.completions.create` (also `stream=True` and the `stream()` helper), `chat.completions.parse`, `embeddings.create`, and the Responses API (`responses.create`, `responses.parse`, `responses.stream()`), sync and async. Not images or audio. `with_raw_response` spans have the token counts. A `with_streaming_response` span gets them at your `parse()`, or when you read the body to its end with `read()`, `text()` or `json()` (a stream: `iter_lines()`, `read()` or `text()`); `iter_bytes()`, `iter_text()` and a close before the end give no tokens. A stream to `https://api.openai.com` asks for its counts (`stream_usage`); another host needs `stream_options={"include_usage": True}` or `stream_usage=True`: a host that refuses the field fails that call, with one WARNING, so ask the user first. A refusal of the model is not recorded yet |
| Anthropic (`anthropic`) | verified | `messages.create` (also `stream=True`), the `messages.stream()` helper, `messages.parse`, and `beta.messages` `create`, `stream()` and `parse`, sync and async. anthropic 0.30 and 0.40: state `partially_instrumented` with a WARNING, and the helper span runs from the block's enter to its exit |
| Google Gemini (`google.generativeai`) | verified | A stream keeps `resolve()` and `text` |
| Google Gen AI (`google.genai`, package `google-genai`) | unverified | `models.generate_content` and `generate_content_stream`, sync and async, also chats; the Gemini API and Vertex AI. One LLM span per model request: an automatic function calling loop gives one span per turn. A release without the private methods: one span per call, state `partially_instrumented` with a WARNING. google-genai 2.30.0 and later: a resumed stream gives an error span, but the call succeeds |
| Vertex AI (`vertexai`) | unverified | `generate_content` and chat sessions (`start_chat().send_message`, also async and `stream=True`): one span for each model request. No call was made against it |
| Groq (`groq`), Cerebras (`cerebras`), Together (`together`) | verified | Chat completions, also `with ... create(stream=True) as s:` |
| Cohere (`cohere`) | verified for `Client.chat`; the other paths unverified | `chat` and `chat_stream` of `Client`, `ClientV2`, `AsyncClient` and `AsyncClientV2`, also through `with_raw_response` and for a client made before `init()`. Needs cohere 5.16.0 or later; an older cohere traces only `Client.chat` and `AsyncClient.chat`, with one WARNING. `cohere` 7.x gives float token counts: the SDK sends a whole float (12.0) as 12; a count with a fraction gives the span no token count and no cost |
| Ollama (`ollama`) | verified | Module functions, `Client` and `AsyncClient`. A token count that Ollama does not return is not sent |
| Hugging Face (`huggingface_hub`) | verified | `InferenceClient` `chat_completion` (also `stream=True`) and `text_generation` |
| Bedrock (`botocore`) | verified, except streams | bedrock-runtime `Converse` and `InvokeModel` (counts from the response headers). `ConverseStream` and `InvokeModelWithResponseStream`: the span ends when you read the event stream to its end, close it or drop it, with the counts of the final usage; measured on frames of botocore's own parser, not against Bedrock. An `InvokeModel` call or stream that used the prompt cache has no token count: KNOWN-ISSUE (risicare-sdk #76) |
| Mistral (`mistralai`) | verified, except streams and agents | `chat.complete` and `chat.stream` (one span with the tokens, `mistral.chat.stream/<model>`), sync and async, `mistralai` 1.x and 3.x. Each `agents.complete` and `agents.stream` call: one span `mistral.agents.complete/<agent id>` or `mistral.agents.stream/<agent id>`, with no request model. The beta API (`client.beta`) is not traced |

| Framework (module) | Status | Notes |
|---|---|---|
| LangChain (`langchain`, `langchain_core`) | verified | One LLM span per model call. Its spans join the enclosing trace, session and agent. `stream()` and `astream()` work; with the `langchain-openai` defaults their LLM spans have no token counts. A classic `AgentExecutor` run (`langchain-classic`) is one trace, with the executor span as its root; with no agent current, it is an AGENT span named `AgentExecutor`. A `break` out of a stream is not an error. A known limit (LangGraph too): inside a tool, a `report_error()` step, a provider call or a decorator span is a child of the span around the graph or chain, not of the tool span; name the tool in the `report_error` message. A tool that raises still marks its own tool span failed. Manual handler: `from risicare.integrations.langchain import RisicareCallbackHandler` |
| LangGraph (`langgraph`) | verified | As LangChain, plus one graph span per `invoke()`, `stream()` or `astream()`. With no agent current, an unnamed graph is the agent `LangGraph`. Each failed span (the graph span, its chain span, the failed node) has one exception record. An `interrupt()` (human in the loop), `NodeInterrupt` or `ParentCommand` ends its spans ok, with no record: the SDK does not mark a pause. A drain stop (`GraphDrained`) gets the cancel marker. A `break` out of `graph.stream()` is not an error, but it has no cancel marker yet: the graph span ends with no status |
| LlamaIndex (`llama_index`) | verified | Its spans join the enclosing trace, session and agent. Outside a trace, each top-level step (index build, query) is its own trace. One `llamaindex.llm` span per model request, with the tokens. A helper around the call (`predict`, `structured_predict`) is an internal `llamaindex.component/...` span. Suppresses the provider span, also in a stream. A stream span ends when the stream ends |
| Instructor (`instructor`) | verified with `openai` | One LLM span per model call, the provider span with the tokens, under an internal `instructor.create/<Model>` span (`from_provider()` gives two of them; `patch()` and `create_with_completion` none). With a client that the SDK does not patch (`writer-sdk`, `fireworks-ai`), `instructor.create/<Model>` is the LLM span, with the sum of the tokens of the retries; there `create_with_completion`, `create_iterable` and a partial or streamed answer have no LLM span |
| Pydantic AI (`pydantic_ai`) | known defect | One agent span per `run()`, `run_sync()` or `run_stream()`, plus the provider spans. The tokens are on the span of each model call, not on the run span. Tools have no span: KNOWN-ISSUE (risicare-sdk #123). With an Anthropic model: not measured |
| CrewAI (`crewai`) | known defect | `Crew.kickoff`, `kickoff_async`, `akickoff` and agent task runs: one crew span (with no agent current, the agent is the crew, often `crew`), one agent span per task (CrewAI retries a task after a failed LLM call: one nested agent span per try), one `tool_call` span per tool call, plus the provider spans with their token counts. With the Anthropic provider, install `crewai[anthropic]`: CrewAI 1.15.44 pins `anthropic~=0.73.0` there, so do not add anthropic 2.x beside it. With content capture on, a tool span has `tool.input` and `tool.output`. A tool that fails is an error span, so the trace has an error also when the crew ends ok. No span for a task or a delegation. A crew restored from a checkpoint gives two nested crew spans: KNOWN-ISSUE (risicare-sdk #184). With CrewAI (1.15.41) in the parent process, a forked worker can fail to end on SIGTERM: a reading of CrewAI's code (a lock held across fork in its own signal handler), not reproduced; a supervisor that escalates to SIGKILL is not affected |
| AutoGen (`autogen_agentchat`) | verified | `team.run()` gives one `autogen.agent/<name>/turn` span per turn. A bare `import autogen_agentchat` logs an `attached-inert` WARNING until `autogen_agentchat.agents` is imported |
| OpenAI Agents SDK (`agents`) | verified | Any module named `agents`, also the user's own, triggers it. One run span `openai_agents.run/<starting agent>` per run (also `run_streamed`; with no agent current, the run span has the agent). Under it, one turn span `openai_agents.agent/<agent>` per turn (kind agent too): after a hand-off, the next turn span names the new agent. The LLM and `tool_call` spans of a turn are its children. With content capture on, a tool span has `tool.input` and `tool.output`. A tool that fails is an error span, so the trace has an error also when the run ends ok; an error that passes through a turn fails that turn span, then the run span; a tool error that the Agents SDK gives to the model fails only the tool span. No span for a hand-off or a guardrail: `framework.openai_agents.handoffs` names the hand-off agents; a guardrail tripwire makes the run span an error whose `error.message` names the guardrail and its kind. Count runs by the `openai_agents.run/` spans, not by agent spans. Its default model calls the Responses API |
| LiteLLM (`litellm`) | verified | Suppresses the provider span. A fallback gives one error span and one ok span, in one trace. A stream read to its end is in the next `flush()`. Its token counts need `stream_options={"include_usage": True}` |
| DSPy (`dspy`) | verified | One call of a program is one trace: module, LM and tool spans are children of the module that called them. One `dspy.lm` span per LM call. With no agent current, `ReAct` is an AGENT span named `ReAct`. With content capture on, a tool span has `tool.input` and `tool.output`; a tool that raises is an error span. A WARNING that the `litellm` hooks are `attached-inert` is expected |
| OpenTelemetry bridge (`init(otel_bridge=True)`) | verified | Set the SDK `TracerProvider` before `init()`; without one, nothing is bridged. `opentelemetry-sdk` 1.20.0 or later. When another OpenTelemetry instrumentation and the SDK patch both trace one call, two spans can carry its tokens. A span whose `gen_ai.operation.name` is not a model call (`invoke_agent`, `execute_tool`, `retrieval`) is not an LLM span |

In a multi-agent run, OpenAI Agents, Pydantic AI, CrewAI, AutoGen, LangGraph (a named graph) and
LlamaIndex workflow agents put the agent of each turn on its spans. With `service_name` set, every span has `service.name`.

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| `from ollama import chat` before `init()` | That bound name stays untraced | Call `ollama.chat(...)` through the module |
| Reading `get_instrumented_modules()` as proof | `instrumented` means that a patch landed. `attempted` means that the SDK cannot tell. `pending` and `attached-inert` mean no hook is on the call path yet. `partially_instrumented` (with a WARNING) means a fallback patch | Prove tracing only by a span that arrives |
| Prompt text is in spans, and the user did not expect it | Content capture is on by default: provider and framework spans carry prompt and completion text | Tell the user. `trace_content=False` turns it off; the project content setting can drop it too |
| User data in a tool name | Tool-call names, the count and the finish or stop reason are sent also with content off, also for a stream | Keep user data out of tool names |
| A generator that holds an open Risicare block (trace, session, agent, phase), not read to its end (`async for ... break`) | Later spans in that task join one trace: KNOWN-ISSUE (risicare-sdk #64) | Read it to its end inside the span, or close it there (`contextlib.aclosing`) |
| A provider stream not read to its end and not closed (`for ... break`) | Its LLM span is exported only at `shutdown()` or at exit, with `stream.end_reason` = `shutdown` and no status; a `flush()` before that does not have it. The dashboard shows that step as "Stream not finished": not ok and not an error. A stream object that is dropped and collected ends ok, with `stream.end_reason` = `garbage`; a stream that you close early, ok with `return`; one read to its end, `done` | Read the stream to its end, or call `stream.close()` |

## Verification

Run the Verify loop. A provider is traced only when its LLM span arrives. Count one LLM span
per provider call, plus the framework spans in the table. Wrap a LlamaIndex run in a trace to
get one trace, and report the known defects.
