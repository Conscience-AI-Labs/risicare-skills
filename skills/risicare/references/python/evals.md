---
name: evals-python
description: "Read when the user wants to run a dataset through the code with checks and trials, to prove a fix of a failed trace, or to block a release in CI with the eval gate."
---
# Evaluation runs and the gate (Python)

## Prerequisites

- `risicare` 0.22.0 or later (0.22.x). A SECRET key in `RISICARE_API_KEY`: an Ingest key gets a 403 that names the scope. The user makes the key in the dashboard and keeps it in the CI secret store.
- A dataset exists in the project. The user makes it in the dashboard (Datasets, Save as a case on a trace, or Import cases with a `.csv` or `.jsonl` file). The SDK has no function and no command that makes a dataset or adds a case. The dashboard exports cases as a `.jsonl` file, one case on each line.
- Tracing is on, with no `sample_rate` below 1.0. Each trial is one trace, with one more span for each check (`risicare.eval.check`). The helper runs the user's function and checks in the user's process. It runs no model and no judge of its own. With content capture off, a trial error and the comment of a failed check are `Type: <risicare:content-omitted>`. A 429 of the api is retried after its `Retry-After` (one wait of at most 60 s, at most 5 retries, 120 s in all); a longer wait fails the call at once, and the error says why.

## Steps

1. Ask the user for the dataset name (an exact match) or id, and what a pass means. To prove a fix of a failed trace: the user saves that trace as a case (the first user message of the run is its input; with content capture on, a root `@risicare.agent` function records its argument as that message; with two or more, their JSON text). The saved case has no expected answer: the user sets it in the case editor, or you give ONE check, named exactly `function_returned`, that returns `True`. Then `risicare eval gate --fail-under 1` judges the rule "no failed step" from the trial traces (`gate.evidence` `no_failed_step`): exit 0 when no trial has a failed step. The gate waits about 2 minutes for the traces. The function must send at least one span of its own (measured: an `@risicare.agent` function that calls one `@risicare.trace` step): with none, the gate gives 101 `trials_not_proven`, and that is final. Fix the code, run the dataset, and read the result of that case in the run: the gate judges the whole dataset.
2. Write the function under test: it takes a `Case` (`id`, `input`, `expected`, `metadata`, `failure_class`, `split`) and returns the output. It may be async.
3. Write the checks: `evals.Check(name, fn)`. `fn(case, output)` returns an exact `bool` (not 1 or 0, not a NumPy bool): the default `value_type`. A number or a label needs `value_type=` (see the table), or the check gives no result and a required check then fails each trial.
4. Call `evals.run(dataset=..., function=..., checks=[...], trials=k)`. All arguments are keywords. Add `release=` with the build version, so that the gate can compare releases.
5. In CI, run `risicare eval gate` after the run, in the same directory. It reads `risicare-run.json`, which the run wrote. Use the gate. Never compute a pass rate in a script, and never decide on `pass_rate` from `--json`. Give the gate a criterion: with none it exits 101 (no verdict) and prints `risicare: no verdict: no criterion was given` on stderr. `--allow-no-verdict` keeps the code of the api, also 0 for a run that judged nothing: do not add it unasked. Choose the criterion:
   - If the user asks the step to fail under T, write `--fail-under T`. It compares the observed pass rate of the run with T: exit 100 under T, exit 0 on T or over it, with any number of cases. The rate is the passed trials over all the planned trials, so a trial with no result counts as not passed. A run that is not closed gives 101, and so does a dev run with `--require-holdout` when the rate is not under T. It is an observed result, not a proof: tell the user so. T is a decimal from 0 to 1, with no sign and at most 9 decimals. With `--min-pass-rate`, `--min-pass-all`, `--baseline`, `--max-drop`, `--strict` or `--allow-no-verdict` it exits 2 and sends no request.
   - If the user asks for proof, write `--min-pass-rate T --strict`. The api judges the line by the 95 % interval of the rate over the cases, not by the rate. It passes only a rate that is proven at T or over (an `unclear` line exits 101). So a good run that the cases cannot prove fails too. Tell the user how many cases it needs, all passing (35 at 0.9; the table of cases below). Without `--strict`, it fails (exit 100) only a rate that is proven under T, and an `unclear` line passes (exit 0).
   - `--baseline release:LABEL` (or a run id) fails a proven drop. It compares the cases that both runs decided and whose content did not change, and it needs 20 or more of them. With fewer it gives no verdict (exit 101 `too_few_cases`), but a line that is missed with proof still fails (exit 100), unless the run lost more than 10 % of its trials or is not closed. On the first release no completed run of LABEL is on the dataset: the api answers 404 `baseline_not_found`, and the gate exits 1, also with `--allow-no-verdict`. Gate the first release with `--fail-under T` or a line only, and add `--baseline` from the next release on. If the user asks for a comparison with a release, write `--baseline release:LABEL --max-drop X` and keep it: a fixed `--fail-under` line does not follow the release or the dataset. Tell the user what they asked for and what the gate does: "you asked for a fail at X points; the gate fails only a drop over X that is also larger than its noise band". With one trial for each case and no case that got better, that needs 4 lost cases or more, so 4 / N of the N on the `Cases` line of the gate (11.4 points of 35 cases). In any other run give the `Noise band` line that the gate prints (0.0 means only that no case changed), not a number of your own. Offer more cases.
6. Ask the user before you execute a run: it calls the user's model for each case and trial and writes a run and scores into the project. Report the run id, `run.summary` and the gate code, and compute no pass rate yourself. With `--fail-under`, report the value of the `fail_under` line that the gate prints, not `pass_rate`: `pass_rate` is over the decided cases only.

## Code

<!-- checked against risicare 0.22.0: run against a loopback sink with a Secret key; the `--baseline` line is not run (no loopback server serves it) -->
```python
import risicare
from risicare import evals

def exact_match(case, output):
    return output == case.expected

run = evals.run(
    dataset="support-regressions",
    function=lambda case: my_agent(case.input),
    checks=[evals.Check("correct", exact_match)],
    trials=4,
    release="2.4.1",
)
print(run.id, run.summary.get("pass_rate"), run.summary.score_post_failed)
```
```
risicare eval gate --fail-under 0.9                              # observed: fails under 0.9 at any number of cases
risicare eval gate --min-pass-rate 0.9 --strict                  # passes only from 35 cases that all pass (the table)
risicare eval gate --baseline release:2.4.0 --min-pass-rate 0.9  # 20 or more cases: blocks a proven drop or a proven miss only
```

## If the code shows… add…

| If code shows | Add | Why |
|---|---|---|
| A numeric grader | `evals.Check("tone", fn, value_type="numeric", threshold=0.7)` | A required numeric check needs a threshold |
| A label, not a pass or fail | `value_type="categorical", required=False` | A categorical check never decides a trial |
| A judge model in the check | `judge=evals.Judge(model=..., version=..., prompt_hash=...)` | The identity goes on each score |
| A check that could not decide (judge error, timeout) | Return `evals.CheckResult(failed=True, comment=...)` | When the check is required, the trial counts as failed: it is out of `pass_rate` and the proof lines, and `--fail-under` counts it as not passed. It is not a 0 |
| A result that the user's system knows | `score_kind="outcome"` on the check | The default kind is `eval` |
| A prompt pulled with `get_prompt` | `evals.run(..., prompt=prompt)` | Binds the run to that version. A 422 `prompt_hash_mismatch` stops the run: pull again |
| pytest already in the project | A test with the arguments `risicare_case` and `risicare_eval`, and `res = risicare_eval.run_case(risicare_case, function, checks)`, then an assert: `res.assert_passed_all()`, or `assert res.pass_fraction is not None and res.pass_fraction >= 0.5`. A test with no assert passes at 0 %. When such a test did not read the result, the plugin prints a WARNING at the end; the exit code of pytest does not change. Run `pytest --risicare-dataset NAME --risicare-trials 4 --risicare-release 2.4.1` | The plugin is installed with the package. It does nothing without `--risicare-dataset` (or `RISICARE_EVAL_DATASET`): such tests are skipped |
| A CI step that can retry inside one attempt | `external_id=`: the CI run id AND the attempt number (GitHub: `GITHUB_RUN_ID` and `GITHUB_RUN_ATTEMPT`) | A repeat gives the first run back while it runs. A repeat for a closed run stops with `exists and is completed. A run closes once.` So the run id alone makes a re-run of a finished job fail |
| The final check before a release | `split="holdout"`, and `--require-holdout` on the gate | A key reads holdout cases only while that run is open |

Gate options: `--run ID`, `--fail-under T`, `--baseline RUN_ID|release:LABEL`, `--max-drop X`, `--min-pass-rate T`, `--min-pass-all T`, `--require-holdout`, `--strict`, `--allow-no-verdict`, `--json`. The numbers are from 0 to 1. The api computes the verdict; the command prints it.

| Exit code | Meaning | In CI |
|---|---|---|
| 0 | The gate passed | Go on |
| 1 | Could not decide: no key, a network error, 401, 403, a 5xx, an unknown run, a `--baseline` release with no completed run, a `--fail-under` answer that the command cannot use | Fix the job. It is not a regression |
| 2 | Usage error: a bad option, `--fail-under` with a proof option, or no `--run` and no usable `risicare-run.json` | Fix the command |
| 100 | A criterion is missed: with proof (also beside a reason such as `too_few_cases`), or observed under `--fail-under` | Block the release |
| 101 | No verdict (no criterion, `too_few_cases`, or a run that is not closed), or an unclear criterion under `--strict` | Not a pass. Tell the user the reason that the command prints |

The table of cases: `--min-pass-rate 0.9`, one trial for each case, and the number of cases that pass for each result. The interval depends on the rate and the number of cases only: more trials do not narrow it. Before `--strict` can pass, a line needs this many cases, all passing: 16 at 0.8, 35 at 0.9, 73 at 0.95. With fewer cases no proof line both fails a run under T and passes a good run: `--strict` fails every run, and without it the gate blocks only a proven miss. Tell the user, and offer `--fail-under T` (observed, not proven), more cases or a lower line: with n cases that all pass, the highest line that is met is n / (n + 1.96²): 0.565 for 5 cases, 0.722 for 10, 0.838 for 20.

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
| `evals.run(dataset, fn, checks)` by position | `TypeError` | Keywords only. The argument is `function=`, not `fn=` |
| `init(sample_rate=0.5)` | `RisicareEvalError`: sampling would drop trial traces | Run with the rate at 1.0 |
| A pass rate that a script computes or compares, `|| true` after the gate, or exit 1 or 101 read as a pass | A regression ships, or a dip in the noise blocks a release | Use the exit code of the gate. Let the job fail on every code that is not 0 |
| Different required checks in two runs | The gate gives no verdict: the pass rules differ | Keep the same required checks for a dataset |
| Committing `risicare-run.json` | A stale run id for the next gate | Add it to `.gitignore`. It holds no key |
| `pytest -n` (pytest-xdist) | Not supported | Run without xdist |
| Looking for trial traces in the trace list | They are hidden | The filter `experiment:any` |

## Verification

`evals.run` returns after it closed the run as `completed`. An exception closes it as `failed` and raises again; Ctrl+C closes it as `cancelled`. Require `run.summary.score_post_failed == 0`. Then run the gate line and read its exit code. Give the user the run id; the run page is in the dashboard under Runs. Docs: [run from code](https://risicare.ai/docs/evaluations/run-from-code), [the gate](https://risicare.ai/docs/evaluations/gate).
