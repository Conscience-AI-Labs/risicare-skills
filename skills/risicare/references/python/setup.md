---
name: setup-python
description: "Read when adding Risicare to a service for the first time: install, API key, `init()`, first traced call, flush."
---
# Setup (Python)

## Prerequisites

- CPython 3.10 or later. The package lists 3.10 to 3.12; the SDK's CI also runs 3.13 and 3.14, not as a claim of support. On 3.14 pip refuses the extras `crewai`, `frameworks` and `all` (crewai declares Python < 3.14); uv installs that crewai anyway: CrewAI on 3.14 is not tested.
- The user has a project API key from the Risicare dashboard. With no account, the user can sign up at `https://app.risicare.ai` with GitHub or Google; if sign-up is paused or full for the day, the page says so. A person with an invitation signs in with the address of the invitation.
- You output the detection summary.

## Steps

1. Read the installed version from the lockfile, `python -m pip show risicare`, or (no pip in
   the venv) `python -c "import importlib.metadata as m; print(m.version('risicare'))"`. A
   `PackageNotFoundError` means "not installed". If it is older than 0.22.0: Stop. Return to
   the SKILL.md router.
2. Add `risicare>=0.22.0,<0.23` and `risicare-core>=0.1.13` to the project's dependency file with its own package manager.
   Example: `pip install 'risicare>=0.22.0,<0.23' 'risicare-core>=0.1.13'`. Do not pin
   `risicare-core` lower. Quote every version range and every extra: `pip install 'risicare[langchain]'`.
3. Do not add an extra for a package that the project already depends on. An extra only pulls
   the third-party package. Extras do not exist for `openai`, `anthropic`, `cohere`,
   `google-generativeai`, `google-genai` and `mistralai`.
4. Tell the user to set `RISICARE_API_KEY` in the environment or a secret store. The SDK reads
   the process environment only; it does not load `.env`. For a `.env` file, load it with
   `python-dotenv` (`load_dotenv()`) before `risicare.init()`. Check the key without printing it:
   `python -c "import os; print('set' if os.environ.get('RISICARE_API_KEY','').strip() else 'missing')"`. For a key in `.env`, use only the `awk` key check of SKILL.md; never grep or cat `.env`.
5. Set no endpoint. Remove `RISICARE_ENDPOINT` only when its value is `https://app.risicare.ai`, the old address. In `.env`, names only (`awk -F= '/^(export )?[A-Z_][A-Z0-9_]*=/{sub(/^export /,"",$1); if(length($1)<=40)print $1}' .env`); a listed `RISICARE_ENDPOINT` is not proof of the old address. This command removes only the old address, and prints the number of lines it removed and no value: `sed -E -i.rsk '\#^RISICARE_ENDPOINT=.?https://app\.risicare\.ai([^.:[:alnum:]-]|$)#d' .env && echo ".env: $(($(grep -c '' .env.rsk) - $(grep -c '' .env))) line(s) removed" && rm .env.rsk`. If the names still list it, leave it and tell the user that it is still set. In any other file (another `.env` file, a compose file, a start script), change no endpoint line before you tell the user which line and why. If you removed one there, name the file and the line in your final message. Say what the command reported; say nothing else about what a variable holds or does not hold.
6. In the entry point, `import risicare` and call `risicare.init()` once. The import order of
   provider and framework packages does not matter.
7. Group each unit of work in `@risicare.trace` or `with risicare.trace(name=...)`. An LLM call
   outside a trace becomes its own trace.
8. In a short-lived process, call `risicare.flush()` once before exit.
9. Tell the user that the SDK sends prompt and completion text by default, with the tool definitions, the whole message list and the
   tool-call arguments of OpenAI and Anthropic calls (also streams), and the arguments and return value of each decorated function. It
   redacts only secret-NAMED values and URL credentials there, and in `set_attribute`, an event, a link or `metadata=` only secret-NAMED values: the password of a URL and a secret inside a text that is not whole JSON are sent, and so is a secret in a prompt, a model answer or an error message: put no secret in those. To keep text in the process: `risicare.init(trace_content=False)` or
   `RISICARE_TRACE_CONTENT=false`. Do not turn it off unasked. With it off, the SDK withholds most error text, not all of it.
10. Run the Verify loop. `[risicare] Tracing configured — endpoint: …, service: …. Delivery is not checked yet: …`
    is not delivery: a wrong key prints it too, then the 401 WARNING. `[risicare] Delivery confirmed: <endpoint> accepted the first batch (N spans).`
    comes once per process, after the first accepted batch. `quiet=True` or `RISICARE_QUIET=true` turns off these two lines, never a WARNING. The proof is the Verify loop.

## Code

<!-- checked against risicare 0.22.0 -->
```python
import openai
import risicare

risicare.init()                   # reads RISICARE_API_KEY; set nothing else
client = openai.OpenAI()
with risicare.trace(name="first-call"):
    client.chat.completions.create(model="gpt-4o", messages=[{"role": "user", "content": "Hi"}])
    trace_id = risicare.get_current_trace_id()
delivered = risicare.flush()      # short-lived process: deliver before exit
```

`init()` takes `api_key` by position and every other argument by keyword. A call with two or
more positional arguments raises `TypeError`. Pass only what the user asks for, for example
`environment="production"` or `service_name="checkout"`. The default `environment` is
`"development"`.

## If the code shows… add…

| If code shows | Add | Why |
|---|---|---|
| A script, a CLI or a job | `risicare.flush()` before exit | `os._exit`, SIGKILL and an OOM kill skip the exit drain |
| A serverless handler (AWS Lambda, Cloud Functions) | `risicare.init()` once at module level, and `risicare.flush()` at the end of each invocation. Never `shutdown()` in the handler | A warm process runs the next invocation with the same SDK. After `shutdown()` each span is dropped (`after_shutdown`, one WARNING), and the next `flush()` is `False` |
| `multiprocessing` fork, gunicorn `--preload`, celery prefork | `risicare.flush()` at the end of the child's work | A forked child has no SIGTERM flush and can exit with `os._exit`. A SIGTERM in its first milliseconds can be lost (CPython clears it before the fork hooks run); gunicorn, systemd, Kubernetes and `docker stop` send SIGTERM again or SIGKILL. A SIGTERM handler installed after `init()` that calls the handler it found (CrewAI's telemetry does) makes a forked worker that never called `init()` drain the parent's client, then die, within `shutdown_timeout_s` |
| `multiprocessing` spawn or forkserver | `risicare.init()` inside the child | A spawned child has no SDK state |
| `multiprocessing.Pool` or `ProcessPoolExecutor` | `risicare.flush()` at the end of each task. With spawn (the default on macOS and Windows), also `initializer=risicare.init`. For one run per item, submit with no trace open and open the trace in the task | A `Pool` stops its workers with SIGTERM, and a fork worker has no exit drain. A spawn worker without `init()` sends nothing. With `auto_patch` (the default), a `ThreadPoolExecutor` or `ProcessPoolExecutor` task continues the trace that is open at submit: a trace around the batch makes the batch ONE run, and one failed task makes it read failed. A `multiprocessing.Pool` is not patched: its tasks never continue the parent's trace |
| A request handler or an agent loop; named agents, sessions, phases | `@risicare.trace` around the unit of work. For named agents, sessions and phases (tiers 2 to 5): Stop. Return to the SKILL.md router | The trace groups its LLM calls; tiers 2 to 5 are in other references |
| Its own SIGTERM handler (gunicorn sync worker, uvicorn) | Keep it, installed before `init()` | Your handler runs first. Then the SDK flushes for at most 1 s and goes on in the background while the server stops. A handler that calls `os._exit` at once leaves the queue unsent; a span that ends in the last instant before uvicorn re-raises the signal can be lost |
| `RISICARE_TRACING=true`, `RISICARE_API_KEY` set, and no `init()` call | Keep it: this is tier 0, auto-init on `import risicare`. In `.env`: names only; for a value in `.env`, ask the user. | Same defaults as `init()`: `environment="development"`, no `service.name` |
| `RISICARE_TRACING=true` and an `init(service_name=..., environment=...)` call | Unset the variable. In `.env`: names only; for a value in `.env`, ask the user. | `init()` with arguments replaces the import-time client. Spans made before `init()` keep the defaults |

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| No `RISICARE_API_KEY` | One WARNING `no API key is set. The SDK sends nothing to Risicare`; `is_enabled()` and `flush()` are `False` | Tell the user to set `RISICARE_API_KEY`. Never write the key in code |
| Key only in a `.env` file | The same WARNING: the SDK does not read `.env` | Load it with `python-dotenv` before `init()` |
| A second `init()` with other arguments | The new arguments are ignored without an error | Keep one `init()` at process start |
| A boolean `RISICARE_*` switch with a value other than `true 1 yes on false 0 no off` | One WARNING. An unknown `RISICARE_TRACING`, or another switch that sends data when it is on, is off; the others keep their default. An empty `RISICARE_TRACE_CONTENT` is off, with one WARNING | Use those words (trimmed, any case). Leave `RISICARE_TRACING` unset. In `.env`: names only; for a value in `.env`, ask the user. |
| `debug=True` | Whole span payloads printed to stdout, unredacted, with the prompt text | Remove it |
| A process that must stop fast (`docker stop` waits 10 s) | The exit drain takes up to 10 s (`shutdown_timeout_s`) when the gateway does not answer | `init(shutdown_timeout_s=...)` with a lower value, only when the user asks |
| `exporters=[...]` passed to `init()` | WARNING `Custom exporters provided — automatic HttpExporter disabled`; nothing reaches Risicare | Remove it |
| `flush()` returned `True`, so "spans arrived" | `True` means every accepted span was delivered. It is also `True` when the code made no span | Require exported spans ≥ EXPECTED, and a trace id that is not `None` |
| `init(key, endpoint, project_id)` from old docs | `TypeError: init() takes from 0 to 1 positional arguments` | Pass keywords |

## Verification

Run the Verify loop. Call `risicare.flush()` one time at the end and trust its boolean. When
it is `False`, read `risicare.get_metrics()`: `exported_spans` (accepted spans only),
`rejected_spans`, `failed_scores`, `queue_size`, `dropped_spans` and `dropped_spans_by_reason`
(`queue_full`, `transport_refused`, `retry_exhausted`, `too_large`, `quota_exceeded`,
`shutdown_residue`, `unacknowledged`, `after_shutdown`, `open_at_shutdown`). `failed_exports` is
not a loss counter. `risicare.get_current_trace_id()` inside the trace gives the id. It is `None` when tracing is
off (`RISICARE_TRACING` off, `enabled=False`, or after `shutdown()`); with no key it still gives an id, so
require `is_enabled()`.
