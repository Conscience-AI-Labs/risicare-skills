---
name: integrations-javascript
description: "Read when the code uses an LLM provider SDK or an agent framework, to choose how Risicare traces it."
---
# Integrations (JavaScript)

## Prerequisites

- Setup is done. You listed the provider and framework packages from imports and `package.json`.

## Steps

1. Find each package in the tables below. "Known defects": instrument it and tell the user the
   defects. "Unverified": instrument it, prove it with a span, and tell the user that Risicare
   does not yet test it.
2. `init()` traces the clients of `openai`, `@anthropic-ai/sdk`, `@google/generative-ai`, `@mistralai/mistralai`, `groq-sdk`,
   `cohere-ai`, `together-ai`, `ollama`, `@cerebras/cerebras_cloud_sdk` and `@aws-sdk/client-bedrock-runtime`, also a client made
   before `init()`. It does not trace: a bundled app (webpack, esbuild, a Next.js server bundle), `@huggingface/inference`, `ai`,
   and, on Node.js 22.15 to 22.22, 23.x, 24.0 to 24.11 and 25.0 (one WARNING at `init()`), a library that ESM loads or a CommonJS
   library that loads after `init()`.
3. Still wrap each client instance with its `patchX` function from its subpath, one time, and use the object that it returns
   everywhere: that traces on every supported Node.js and in a bundle. A client that `init()` and `patchX` both trace gives one span.
4. You can wrap before or after `init()`. A call made before `init()` is not traced.
5. Frameworks use a callback handler or a proxy, as in the framework table.
6. Run the Verify loop. Count one LLM span per provider call, plus the framework spans below.

## Code

<!-- checked against risicare 0.22.2 (ESM run against a loopback sink; tsc strict + verbatimModuleSyntax) -->
```ts
import Anthropic from '@anthropic-ai/sdk';
import { patchAnthropic } from 'risicare/anthropic';
import { RisicareCallbackHandler } from 'risicare/langchain';

const anthropic = patchAnthropic(new Anthropic()); // call `anthropic`, never the original
const handler = new RisicareCallbackHandler(); // one instance for each call
await chain.invoke(input, { callbacks: [handler] });
```

## If the code shows… add…

| Provider (subpath) | Call | Status | Notes |
|---|---|---|---|
| OpenAI (`risicare/openai`) | `patchOpenAI(new OpenAI())` | verified | `chat.completions.create` (also streams, `withResponse()`, and `asResponse()`: token counts for a body up to 1 MiB), `embeddings.create`, `responses.create` (also `stream: true`), `responses.parse`, and `chat.completions.parse()` and `runTools()` (one span for each request). `responses.stream()` and `chat.completions.stream()` (openai 4.x: also `beta.chat.completions.stream()`): one span, the `create` call of the helper; `traceStreamHelpers: false` turns off the span of `stream()` and `runTools()`. No span: the other `beta.*` members, images, audio. A refusal of the model is not recorded yet |
| Anthropic (`risicare/anthropic`) | `patchAnthropic(new Anthropic())` | verified | `messages.create`, `messages.stream()`, and `beta.messages` `create`, `stream()` and `parse()`. Each round of `beta.messages.toolRunner()` is traced by `init()` only, not by `patchAnthropic()` alone. `toolRunner({ stream: true })`: its rounds have no token count and no cost: KNOWN-ISSUE (risicare-sdk #416). A client of `@anthropic-ai/vertex-sdk` gives the provider `vertexai`, of `@anthropic-ai/bedrock-sdk` `bedrock` |
| Google (`risicare/google`) | `patchGoogleAI(genAI.getGenerativeModel({ model }))` (`@google/generative-ai`); `patchGoogleAI(ai.models)` (`@google/genai`) | verified (`@google/generative-ai`); `@google/genai` unverified | `@google/generative-ai`: wraps the model; `generateContent`, `generateContentStream`, and `sendMessage()` / `sendMessageStream()` of its `startChat()`; text for a string prompt (a list of parts gives only its count); a plain `abort()` reads as an error. `@google/genai`: changes `ai.models` in place; one span for each request (automatic function calling: one for each turn), streams, and `ai.chats`. The span model has no `models/` prefix |
| Vercel AI SDK (`risicare/vercel-ai`) | `const { tracedGenerateText } = patchVercelAI(); tracedGenerateText(generateText)(args)` | known defects | Needs `ai` 3.2.27 or later. Pass the function in (the type comment in the package shows another call form: do not follow it). Tokens and cost arrive (`ai` 7.x). The span provider is the provider of the model (`anthropic`, `openai`, `google`, `bedrock`, `vertexai`); a model given as a string keeps `vercel-ai`. `ai` 3.2.27 to 3.3.31 send no cache count. With content on, the call span has the system prompt, the messages and the answer text. Each run of a tool's `execute` is a `tool_call` span `vercel-ai.tool/<name>` under the call span, with `tool.input` and `tool.output`. A failed `tracedStreamText` (for example a 401 or a 500 of the model) is an error span with one record; your `onError` still runs. Not detected: a network drop in the middle of the answer, and a stream that your code never reads (the span then ends ok at `shutdown()`). `streamObject` is not traced. TypeScript strict: TS2345; write `tracedGenerateText(generateText as never) as unknown as typeof generateText` |
| Mistral (`risicare/mistral`) | `patchMistral(new Mistral({...}))` | verified | `chat.complete`, `chat.stream`. Text: `chat.complete` only. A plain `abort()` of `chat.complete()` reads as an error |
| Groq, Together, Cerebras (`risicare/groq`, `/together`, `/cerebras`) | `patchGroq(client)`, `patchTogether(client)`, `patchCerebras(client)` | verified | `chat.completions.create`, also streams and `withResponse()` |
| Cohere (`risicare/cohere`) | `patchCohere(new CohereClientV2({...}))` | verified | `chat`, `chatStream`, also through the `.v2` client of a patched `CohereClient`. Text: the v1 `chat` call only; `chatStream` and the v2 client send none. A plain `abort()` of `chat()` reads as an error |
| Ollama (`risicare/ollama`) | `patchOllama(new Ollama({...}))` | verified | `chat`, `generate`, also with `stream: true`, with text. The client takes no `signal`: the SDK sees no abort reason, and an Ollama `stream.abort()` reads as an error |
| Hugging Face (`risicare/huggingface`) | `patchHuggingFace(new InferenceClient(...))` | verified | `chatCompletion`, `chatCompletionStream`, `textGeneration`, also on the client that `endpoint(url)` returns. Pass `model`: without it, the span's model is the endpoint URL |
| Bedrock (`risicare/bedrock`) | `const client = patchBedrock(new BedrockRuntimeClient({...}))`, then `client.send(new ConverseCommand({...}))` | unverified | Call `send` on the returned proxy. `Converse`, `InvokeModel`, `ConverseStream` and `InvokeModelWithResponseStream`: a stream span ends when the stream ends, with the counts of the final usage; an invoke stream with a cache count above 0 has no count. Read `response.stream` from the response itself, not from a copy (`{ ...response }`): then the span has no count. Text: the `Converse` and `ConverseStream` prompt and answer; no text for `InvokeModel` |

| Framework (subpath) | Call | Status | Notes |
|---|---|---|---|
| LangChain (`risicare/langchain`) | `new RisicareCallbackHandler()` in `callbacks` | known defects | One LLM span `chat_model` per model call (also over a patched client: the provider span is not made), with tokens and the model name (`gen_ai.request.model`); with content on, the prompt and the answer text. A tool span has the real `tool.name`, `tool.input` and `tool.output`. A retriever span has no `retriever.name`. A failed `.withRetry` attempt is an error span. Inside a span, one trace. Two handler instances on one call give two LLM spans; outside a span, also two traces. A known limit (LangGraph too): a `reportError()` step inside a tool attaches to the span around the graph, not to the tool's span; name the tool in the message. A tool that throws still marks its own tool span failed |
| LangGraph (`risicare/langgraph`) | `const graph = instrumentLangGraph(compiled)`, then `graph.invoke(input)` | known defects | Tested on `@langchain/core` 1.5.x and `@langchain/langgraph` 1.7.x. Use the returned object: the original graph traces nothing, and a copy from `graph.withConfig()` is not instrumented (pass it to `instrumentLangGraph` again). `invoke()`, `stream()`, `streamEvents` (also `version: 'v3'`) and `RemoteGraph` give spans. A node span is `langchain.chain/<node name>`. `langgraph.stream` lasts until the stream ends. A stop (a `break` out of the stream, an `abort()` with no reason) is a cancel: the cancel marker, no error; a `streamEvents` v3 run that you leave early ends ok, with no marker. A timeout or a failure reason is an error. An `interrupt()` ends its spans ok, with no record. The outer graph span has `agent.name` only when the graph has a name (`compile({ name })`). Its LLM spans are those of the LangChain row. Do not add a `RisicareCallbackHandler` too: then a stopped run reads as an error "Abort" |
| LlamaIndex (`risicare/llamaindex`) | `new RisicareLlamaIndexHandler()` (it registers itself on each copy of `@llamaindex/core`) | known defects | One LLM span `llamaindex.llm/<model>` per call (an embedding: `llamaindex.embedding/<model>`), with the model and the tokens; a failed call is an error span. The first call of an LLM class can give two LLM spans. When it finds no copy, one WARNING says where to register it: `Settings.callbackManager.on(name, (e) => handler.onEvent(e))` for each name in `RisicareLlamaIndexHandler.EVENT_NAMES`. Outside a span, each step is its own trace: run the query in a span |
| Instructor (`risicare/instructor`) | `Instructor({ client: patchOpenAI(new OpenAI()), mode: 'TOOLS' })` | known defects | The peer is `@instructor-ai/instructor` 1.0.0 or later (`instructor` on npm is a placeholder package). One LLM span per call: the OpenAI span, with the tokens and the response id. `patchInstructor(client)` adds an internal `instructor.create` span; pass it the client, not the factory. Over a Groq, Together or Cerebras client that `init()` or its own patch traces, the span of that client is the one LLM span. Over a client that nothing traces, `instructor.create` is the LLM span, with one WARNING and no text: patch that client. With `max_retries`, each attempt is an LLM span with its tokens; over a client that nothing traces, one LLM span has the tokens of the last attempt only |

Streaming: the caller gets the provider's own stream object. The span ends when the stream ends,
with `stream.end_reason` and `stream.chunk_count`. A stream that your code drops unread ends at garbage collection
(`garbage`) or at `shutdown()` (`shutdown`), with status ok: the dashboard shows that step as "Stream not finished". OpenAI, Groq, Together and Cerebras streams
give tokens only with `stream_options: { include_usage: true }`. For `patchOpenAI`, `init({ streamUsage: true })`
adds it when the call does not set `stream_options` (not to a stream helper: pass `stream_options` in the helper call); then `asResponse()`, `toReadableStream()` and `tee()` show the usage chunk, and a host that refuses the field fails that call, with one WARNING. Ask the user first. Wrap another async iterator in
`tracedStream(source, 'name')`; it adds one span to the count. The SDK does not observe the
stream handles of Stainless `parse()`, Cohere `iterMessages` and Ollama `itr`: KNOWN-ISSUE (risicare-sdk #72). A `break` out of an `openai` stream helper loop, or its `abort()`, marks the span
cancelled, with no error status. A helper of another shape (openai 4.15 to 4.18, or a future version) runs with no span.

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| `init()` only, in a bundled app, on Node.js 22.15 to 22.22, 23.x, 24.0 to 24.11 or 25.0 (one WARNING; an ESM import or a CommonJS library loaded after `init()`), or with `@huggingface/inference` or `ai` | No LLM spans | Wrap each client with `patchX` |
| A method that the code adds to a provider client's prototype | With `patchX` alone it runs on the unwrapped client, untraced | Define it in a subclass of the client |
| Calls on the original graph after wrapping, or on the original client where `init()` does not trace its package (the first row) | Not traced | Replace every use with the returned object |
| Expecting prompt text from every call | Capture is on by default. The provider patches, the LangChain handler and the Vercel AI patch send the prompt and the answer text (whole, or cut as the architecture reference says), except the calls that the provider rows name. With `traceContent: false` they send only counts, tool-call names and the finish reason | Tell the user. `traceContent: false` turns it off; the project setting must also allow content |
| `patchInstructor(Instructor)` (the factory). The npm README shows `patchInstructor(instructor)` and does not say what `instructor` is | Accepted, nothing traced | Patch the OpenAI client, as in the Instructor row |
| A second `RisicareCallbackHandler` on the same call | Two LLM spans; outside a span, also two traces | Pass one handler |

## Verification

Run the Verify loop. A client is traced only when its LLM span arrives: `exportedSpans`
reaches the count that includes one span per provider call. For the four framework helpers,
report the known defects with the result.
