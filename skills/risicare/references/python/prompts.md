---
name: prompts-python
description: "Read when the user wants to pull a prompt from Risicare by name and label, or to see which prompt version an LLM call used."
---
# Prompts (Python)

## Prerequisites

- `risicare` 0.18.0 or later, with `RISICARE_API_KEY` set. The key needs the scope
  `prompts:read`. An Ingest key and a Secret key have it.
- The prompt exists on the Prompts page of the dashboard, and the label points to a version.
  The user makes it there. No API key can create a prompt, save a version or move a label while the CI class is held.
- With no `label` and no `version`, `get_prompt` pulls the label in `RISICARE_PROMPT_LABEL` (for
  example `staging`), and `production` when it is not set.
- Prompt files in git (`risicare prompts pull | push | status`): return to the SKILL.md router.

## Steps

1. Ask the user for the prompt name and the label. With no label, the label is `production`.
2. Write a `fallback`: a `risicare.PromptContent` with the messages that the code uses today.
   Then a failed pull does not stop the call.
3. Call `risicare.get_prompt(name, label=..., fallback=...)` at the place of the LLM call, not
   at import. Give `label` or `version`, not both.
4. Build the request with `prompt.openai_body(**values)` or `prompt.anthropic_body(**values)`,
   or the messages with `prompt.compile(**values)`. Pass the result to an OpenAI or Anthropic
   client as it is: only these two patches read it, and the LLM span then has the prompt keys.
5. For another provider's own SDK (`groq`, `mistralai`, boto3 Bedrock, `google-genai` and the rest; an OpenAI client with another base URL does read the list), or a call that gets a copy of the messages (a slice,
   `list(messages)`), wrap the call in `with prompt.context():` or use `prompt.run(fn, *args)`. For a framework call, see the table.
6. Run the Verify loop. Report `prompt.source` and `prompt.version`.

## Code

<!-- checked against risicare 0.18.0 -->
```python
import openai, risicare
risicare.init()
client = openai.OpenAI()
fallback = risicare.PromptContent(
    messages=[{"role": "system", "content": "You answer support questions."},
              {"role": "user", "content": "{{question}}"}],
    model={"name": "gpt-4o"})
with risicare.trace(name="answer"):
    prompt = risicare.get_prompt("support", label="production", fallback=fallback)
    reply = client.chat.completions.create(**prompt.openai_body(question="Where is my order?"))
print(prompt.source, prompt.version)   # server, cache, stale or fallback
```

## If the code shows… add…

| If code shows | Add | Why |
|---|---|---|
| A prompt string in the code that the team wants to change without a deploy | `get_prompt(name, label=..., fallback=PromptContent(...))` | A label move in the dashboard reaches the code after the cache time (60 s by default) |
| A fixed version for a test or a rollback | `get_prompt(name, version=4)` | A version pin never expires in the cache and has no label |
| `{{name}}` placeholders | `prompt.compile(name=value)` | A missing value raises `risicare.MissingVariable`. A value that is not a string goes in as compact JSON |
| An Anthropic client | `client.messages.create(**prompt.anthropic_body(...))`, and set `body["max_tokens"]` when the prompt has none | The helper adds no default and never sends `temperature`, `top_p` or `seed` |
| A server that takes only `max_tokens` | Rename `max_completion_tokens` in the dict | `openai_body` writes `max_completion_tokens` |
| A prompt that the code keeps, with a version of its own | `with risicare.prompt_context("support", "4"):` around the LLM call | Writes the name and the version on the span with no pull. `hash=` and `label=` are optional |
| LangChain, LangGraph, LlamaIndex, DSPy or LiteLLM makes the model call | Run the call inside `with prompt.context():` (or `prompt_context(...)`); the LLM span then has the prompt keys | Outside a block these LLM spans are not linked to the prompt version. Do not report them as linked |
| The span comes from the OpenTelemetry bridge | Nothing puts the prompt keys on that span | Tell the user that these spans are not linked to the prompt version |
| An evaluation run of one prompt version | `evals.run(..., prompt=prompt)` | Binds the run to the stored version when the hash is equal |

The span keys: `risicare.prompt.name`, `risicare.prompt.version`, `risicare.prompt.hash`,
`risicare.prompt.label`, and `llm.prompt_template.version`. They are sent with content capture
on or off, and hold no template text and no variable value. With content capture on, the LLM span
still has the compiled messages, as content. Only LLM spans get the keys. A
version pin and a fallback have no label.

The cache is in memory, one for each process, at most 500 entries. Only the first call for a
key waits for the network, at most `timeout_s` (default 1, from 0.1 to 10). A label is fresh
for `cache_ttl_s` (default 60, from 5 to 3,600); then the next call gets the cached value and
one background refresh runs. `RISICARE_PROMPT_CACHE_TTL_S` and `RISICARE_PROMPT_TIMEOUT_S` set
the defaults, in seconds.

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| No `fallback` | `risicare.PromptUnavailable` (`.reason`, `.status`) when the first pull fails | Pass a `fallback` |
| `label=` and `version=` together | `ValueError` | Give one |
| `get_prompt` at import time or in a module constant | The value never refreshes | Call it at the LLM call. The cache makes it cheap |
| `list(messages)`, a slice or a new list before the call, or a provider that is not OpenAI or Anthropic | The span has no prompt keys | Pass the list as it is (OpenAI, Anthropic), or use `prompt.context()` |
| A prompt version with a message placeholder, a pinned reference or provider options (content v2) | The SDK cannot read it: `could not be pulled (http_409, HTTP 409)`, and the call returns the last good value or the fallback | Tell the user. The label must point to a version without these features until an SDK release reads them |
| Printing the prompt to check it | `repr(prompt)` shows the identity, not the text | Read `prompt.source` and `prompt.version` |
| Expecting a new label target at once | The old version for up to the cache time | Wait, or lower `cache_ttl_s` (not below 5) |
| A float, a bool or an empty value in `prompt_context` | The value is left out, with one WARNING | Use a non-empty string or an integer, at most 200 characters |

## Verification

Run the Verify loop. `prompt.source` is `server` or `cache` after a good pull. `stale` means
that a refresh failed and the last good value is in use: one WARNING for each key each minute.
`fallback` means that the pull failed: read the WARNING. `was refused (HTTP 403)` names the
missing scope; `could not be pulled` names the reason (the name, the label, a timeout, or
`rate_limited`: the api answered 429, and the SDK asks again only after its `Retry-After`). Tell
the user which it was. The prompt keys are on the LLM span of an OpenAI or Anthropic call that got the compiled list, and of another
provider's call inside `prompt.context()` or `prompt.run(fn, *args)`; on a framework LLM span only inside the block. The dashboard shows them as a chip `name@version`. Docs: [Use a prompt in code](https://risicare.ai/docs/prompts/sdk).
