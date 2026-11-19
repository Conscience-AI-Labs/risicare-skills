---
name: evals-javascript
description: "Read when the user wants to run a dataset through the code with checks and trials, or to block a release in CI with the eval gate."
---
# Evaluation runs and the gate (JavaScript)

## Prerequisites

- `risicare` 0.16.x. A SECRET key in `RISICARE_API_KEY`: an Ingest key gets a 403 that names the scope. The user makes the key in the dashboard and keeps it in the CI secret store.
- A dataset exists in the project. The user makes it in the dashboard (Datasets, or Add to dataset on a trace). The SDK has no function and no command that makes a dataset or adds a case. The dashboard exports cases as a `.jsonl` file, one case on each line.
- Tracing is on, with no `sampleRate` below 1. Each trial is one trace.
- The helper runs the user's function and checks in the user's process. It runs no model and no judge of its own. With content capture off it still sends the error of a trial and the message of a check that raises: KNOWN-ISSUE (risicare-sdk #210).

## Steps

1. Ask the user for the dataset name (an exact match) or id, and what a pass means.
2. Write the function under test: it takes a `Case` (`id`, `input`, `expected`, `metadata`, `failureClass`, `split`) and returns the output. It may be async.
3. Write the checks: `defineCheck({ name, fn })`. `fn(case, output, traceId)` returns `true` or `false` (not 1 or 0): the default `valueType`. A number or a label needs `valueType` (see the table), or the check gives no result and a required check then fails each trial.
4. `await runDataset({ dataset, fn, checks, trials })` from `risicare/evals` (Python: `evals.run(function=...)`). Add `release` with the build version: the gate compares releases.
5. In CI, run `npx risicare eval gate` after the run, in the same directory. It reads `risicare-run.json`, which the run wrote. Use the gate. Never compute a pass rate in a script, and never decide on `pass_rate` from `--json`. Give the gate a criterion: with none it passes every closed run, and prints a WARNING on stderr (the exit code does not change). The api judges a line by the 95 % interval of the rate over the cases, not by the rate (the table of cases is below):
   - `--min-pass-rate T` fails (exit 100) only a rate that is proven under T. A rate that is not proven either way is `unclear`, and it passes (exit 0).
   - If the user asks the step to fail under T, write `--min-pass-rate T --strict`. It passes only a rate that is proven at T or over (an `unclear` line exits 101), so a good run that the cases cannot prove fails too. Then tell the user how many cases it needs, all passing (35 at 0.9; the table of cases below); with fewer cases, it fails every run.
   - `--baseline release:LABEL` (or a run id) fails a proven drop. It compares the cases that both runs decided and whose content did not change, and it needs 20 or more of them. With fewer it gives no verdict (exit 101 `too_few_cases`), but a line that is missed with proof still fails (exit 100), unless the run lost more than 10 % of its trials or is not closed. On the first release no completed run of LABEL is on the dataset: the api answers 404 `baseline_not_found`, and the gate exits 1, also with `--allow-no-verdict`. Gate the first release with a line only, and add `--baseline` from the next release on.
6. Ask the user before you execute a run: it calls the user's model for each case and trial and writes a run and scores into the project. Report the run id, `run.summary` and the gate code, and compute no pass rate yourself.

## Code

<!-- checked against risicare 0.16.0: tsc strict + verbatimModuleSyntax; run against a loopback sink with a Secret key; the `--baseline` line is not run (no loopback server serves it) -->
```ts
import { runDataset, defineCheck } from 'risicare/evals';
import type { Case } from 'risicare/evals';

const correct = defineCheck({ name: 'correct', fn: (c: Case, output: unknown) => output === c.expected });
const run = await runDataset({
  dataset: 'support-regressions',
  fn: (c: Case) => myAgent(c.input),
  checks: [correct],
  trials: 4,
  release: '2.4.1',
});
console.log(run.id, run.summary['pass_rate'], run.summary.scorePostFailed);
```
```
npx risicare eval gate --min-pass-rate 0.9 --strict                  # passes only from 35 cases that all pass (the table)
npx risicare eval gate --baseline release:2.4.0 --min-pass-rate 0.9  # 20 or more cases: blocks a proven drop or a proven miss only
```

## If the code shows… add…

| If code shows | Add | Why |
|---|---|---|
| A numeric grader | `defineCheck({ name: 'tone', fn, valueType: 'numeric', threshold: 0.7 })` | A required numeric check needs a threshold |
| A label, not a pass or fail | `valueType: 'categorical', required: false` | A categorical check never decides a trial |
| A judge model in the check | `judge: { model, version, promptHash }` | The identity goes on each score |
| A check that could not decide (judge error, timeout) | Return `{ failed: true, comment }` | When the check is required, the trial counts as failed, out of every rate. It is not a 0 |
| A result that the user's system knows | `scoreKind: 'outcome'` on the check | The default kind is `eval` |
| A prompt pulled with `getPrompt` | `runDataset({ ..., prompt })` | Binds the run to that version. A 422 `prompt_hash_mismatch` stops the run: pull again |
| vitest or jest in the project | One `runDataset` call in `beforeAll`, then assertions on `run.results` | No test-runner plugin exists for JavaScript. Python has a pytest plugin |
| A CI step that can retry inside one attempt | `externalId`: the CI run id AND the attempt number (GitHub: `GITHUB_RUN_ID` and `GITHUB_RUN_ATTEMPT`) | A repeat gives the first run back while it runs. A repeat for a closed run stops with `exists and is completed. A run closes once.` So the run id alone makes a re-run of a finished job fail |
| A run that the caller must be able to stop | `signal` (an `AbortSignal`) | The run closes as `cancelled` and rejects with `RisicareEvalError` |
| The final check before a release | `split: 'holdout'`, and `--require-holdout` on the gate | A key reads holdout cases only while that run is open |

Gate options: `--run ID`, `--baseline RUN_ID|release:LABEL`, `--max-drop X`, `--min-pass-rate T`, `--min-pass-all T`, `--require-holdout`, `--strict`, `--allow-no-verdict`, `--json`. The numbers are from 0 to 1. The api computes the verdict; the command prints it. Help: `npx risicare eval gate --help` (`npx risicare --help` names the two commands).

| Exit code | Meaning | In CI |
|---|---|---|
| 0 | The gate passed | Go on |
| 1 | Could not decide: no key, a network error, 401, 403, a 5xx, an unknown run, a `--baseline` release with no completed run | Fix the job. It is not a regression |
| 2 | Usage error: a bad option, or no `--run` and no usable `risicare-run.json` | Fix the command |
| 100 | A criterion is missed, with proof (also beside a reason such as `too_few_cases`) | Block the release |
| 101 | No verdict (for example `too_few_cases`), or an unclear criterion under `--strict` | Not a pass. Tell the user the reason that the command prints |

The table of cases: `--min-pass-rate 0.9`, one trial for each case, and the number of cases that pass for each result. The interval depends on the rate and the number of cases only: more trials do not narrow it. Before `--strict` can pass, a line needs this many cases, all passing: 16 at 0.8, 35 at 0.9, 73 at 0.95. With fewer cases no line both fails a run under T and passes a good run: `--strict` fails every run, and without it the gate blocks only a proven miss. Tell the user, and offer more cases or a lower line: with n cases that all pass, the highest line that is met is n / (n + 1.96²): 0.565 for 5 cases, 0.722 for 10, 0.838 for 20.

| Cases | Missed: exit 100 | Unclear: exit 0, with `--strict` 101 | Met: exit 0 |
|---|---|---|---|
| 3 | 0–1 | 2–3 | — |
| 10 | 0–7 | 8–10 | — |
| 20 | 0–15 | 16–20 | — |
| 35 | 0–28 | 29–34 | 35 |
| 50 | 0–40 | 41–49 | 50 |
| 100 | 0–84 | 85–95 | 96–100 |

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| An Ingest key | `RisicareEvalError`: `answered 403: This key does not hold …`. The run stops before it writes `risicare-run.json`: a gate after it exits 2, or reads an OLDER run file when one is in the directory. With a run id it exits 1 | A Secret key. The message also names a CI key: the CI class is held, so make a Secret key |
| `import { runDataset } from 'risicare'` | No such export | Import from `risicare/evals` |
| `function:` in the options, as in Python | `TypeError` before any request | The option is `fn` |
| `init({ sampleRate: 0.5 })` | The run is refused: sampling would drop trial traces | Run with the rate at 1 |
| A pass rate that a script computes or compares, `|| true` after the gate, or exit 1 or 101 read as a pass | A regression ships, or a dip in the noise blocks a release | Use the exit code of the gate. Let the job fail on every code that is not 0 |
| Different required checks in two runs | The gate gives no verdict: the pass rules differ | Keep the same required checks for a dataset |
| Committing `risicare-run.json` | A stale run id for the next gate | Add it to `.gitignore`. It holds no key |
| Looking for trial traces in the trace list | They are hidden | The filter `experiment:any` |

## Verification

`runDataset` resolves after it closed the run as `completed`. An error closes it as `failed` and rejects; the `signal` or SIGINT closes it as `cancelled`. Require `run.summary.scorePostFailed === 0`. Then run the gate line and read its exit code. Give the user the run id; the run page is in the dashboard under Runs. Docs: [run from code](https://risicare.ai/docs/evaluations/run-from-code), [the gate](https://risicare.ai/docs/evaluations/gate).
