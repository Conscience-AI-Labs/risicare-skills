---
name: prompts-javascript
description: "Read when the user wants to pull a prompt from Risicare by name and label, or to see which prompt version an LLM call used."
---
# Prompts (JavaScript)

## Prerequisites

- `risicare` 0.19.1 or later, with `RISICARE_API_KEY` set. The key needs the scope
  `prompts:read`. An Ingest key and a Secret key have it.
- The prompt exists on the Prompts page of the dashboard, and the label points to a version.
  The user makes it there. No API key can create a prompt, save a version or move a label while the CI class is held.
- With no `label` and no `version`, `getPrompt` pulls the label in `RISICARE_PROMPT_LABEL` (for
  example `staging`), and `production` when it is not set.
- Prompt files in git (`risicare prompts pull | push | status`): return to the SKILL.md router.

## Steps

1. Ask the user for the prompt name and the label. With no label, the label is `production`.
2. Write a `fallback`: a `new PromptContent({ messages, ... })` with the messages that the code
   uses today. Then a failed pull does not stop the call.
3. `await getPrompt(name, { label, fallback })` at the place of the LLM call, not at module
   load. It returns a Promise; Python's `get_prompt` is a plain function. Give `label` or
   `version`, not both.
4. Build the request with `prompt.openaiBody(values)` or `prompt.anthropicBody(values)`, or
   the messages with `prompt.compile(values)`. Pass the result to a client patched with `patchOpenAI` or `patchAnthropic` as it is:
   only these two patches read it, and the LLM span then has the prompt keys.
5. For another provider (`patchGroq`, `patchMistral`, `patchBedrock`, `patchGoogleAI`, `patchVercelAI` and the rest), or a call path that
   copies the messages (a framework, a spread, `slice`, `map`, `structuredClone`), run the call in `prompt.run(fn)`.
6. Run the Verify loop. Report `prompt.source` and `prompt.version`.

## Code

<!-- checked against risicare 0.19.0 (ESM run against a loopback sink; tsc strict + verbatimModuleSyntax) -->
```ts
import OpenAI from 'openai';
import { init, flush, getTracer, getPrompt, PromptContent } from 'risicare';
import { patchOpenAI } from 'risicare/openai';
init();
const openai = patchOpenAI(new OpenAI());
const fallback = new PromptContent({
  messages: [{ role: 'system', content: 'You answer support questions.' }, { role: 'user', content: '{{question}}' }],
  model: { name: 'gpt-4o' },
});
const run = async () => {
  const prompt = await getPrompt('support', { label: 'production', fallback });
  console.log(prompt.source, prompt.version); // server, cache, stale or fallback
  return openai.chat.completions.create(prompt.openaiBody({ question: 'Where is my order?' }));
};
const tracer = getTracer();
const reply = tracer ? await tracer.startSpan({ name: 'answer' }, run) : await run();
await flush();
```

## If the code shows… add…

| If code shows | Add | Why |
|---|---|---|
| A prompt string in the code that the team wants to change without a deploy | `await getPrompt(name, { label, fallback })` | A label move in the dashboard reaches the code after the cache time (60 s by default) |
| A fixed version for a test or a rollback | `getPrompt(name, { version: 4 })` | A version pin never expires in the cache and has no label |
| `{{name}}` placeholders | `prompt.compile({ name: value })` | A missing value throws `MissingVariable`. A value that is not a string goes in as compact JSON |
| An Anthropic client | `client.messages.create(prompt.anthropicBody(values))`, and set `max_tokens` when the prompt has none | The helper adds no default and never sends `temperature`, `top_p` or `seed` |
| A server that takes only `max_tokens` | Rename `max_completion_tokens` in the object | `openaiBody` writes `max_completion_tokens` |
| A prompt that the code keeps, with a version of its own | `withPrompt('support', '4', fn)` around the LLM call | Writes the name and the version on the span with no pull. `{ hash, label }` is an optional fourth argument |
| The LangChain handler (`RisicareCallbackHandler`) | `prompt.run(fn)` or `withPrompt(...)` around the call | The `chat_model` span gets no keys from a compiled array. Inside `prompt.run` it gets them. Python: a framework span gets the keys inside a prompt block |
| An evaluation run of one prompt version | `runDataset({ ..., prompt })` | Binds the run to the stored version when the hash is equal |

The span keys: `risicare.prompt.name`, `risicare.prompt.version`, `risicare.prompt.hash`,
`risicare.prompt.label`, and `llm.prompt_template.version`. They are sent with content capture
on or off, and hold no template text and no variable value. With content capture on, the LLM span
still has the compiled messages, as content. Only `patchOpenAI` and `patchAnthropic` read a compiled array. A version pin and a fallback have no label.

The cache is in memory, one for each process, at most 500 entries. Only the first call for a
key waits for the network, at most `timeoutMs` (default 1,000, from 100 to 10,000). A label is
fresh for `cacheTtlMs` (default 60,000, from 5,000 to 3,600,000); then the next call gets the
cached value and one background refresh runs. `RISICARE_PROMPT_CACHE_TTL_S` and
`RISICARE_PROMPT_TIMEOUT_S` set the defaults, in SECONDS (the options are in milliseconds).

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| No `fallback` | The Promise rejects with `PromptUnavailable` (`.reason`, `.status`) when the first pull fails | Pass a `fallback` |
| `label` and `version` together | Rejects with `TypeError` | Give one |
| `getPrompt(...)` without `await` | A Promise, not a prompt: `openaiBody is not a function` | `await` it |
| `getPrompt` at module load, kept in a constant | The value never refreshes | Call it at the LLM call. The cache makes it cheap |
| `[...messages]`, `slice`, `map` or `structuredClone` before the call | The span has no prompt keys | Pass the array as it is, or use `prompt.run(fn)` |
| Logging the prompt to check it | `String(prompt)` and `JSON.stringify(prompt)` show the identity, not the text | Read `prompt.source` and `prompt.version` |
| A prompt version with a message placeholder, a pinned reference or provider options (content v2) | The SDK cannot read it: the WARNING names `http_409`, and the call returns the last good value or the fallback | Tell the user. The label must point to a version without these features until an SDK release reads them |
| A fraction, a boolean or an empty value in `withPrompt` | The value is left out, with one WARNING | Use a non-empty string or an integer, at most 200 characters |

## Verification

Run the Verify loop. `prompt.source` is `server` or `cache` after a good pull. `stale` means
that a refresh failed and the last good value is in use: one WARNING for each key each minute.
`fallback` means that the pull failed: read the stderr WARNING. `was refused (HTTP 403)` names
the missing scope; another WARNING names the reason (the name, the label, a timeout, or
`rate_limited`: the api answered 429, and the SDK asks again only after its `Retry-After`). Tell the
user which it was. The prompt keys are on the LLM span of an OpenAI or Anthropic patched call that got the compiled array, and
of an LLM span made inside `prompt.run(fn)`. The dashboard shows them as a chip `name@version`. Docs: [Use a prompt in code](https://risicare.ai/docs/prompts/sdk).
