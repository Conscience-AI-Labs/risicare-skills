---
name: prompt-files
description: "Read when the user wants prompt files in git: `risicare prompts pull`, `push` or `status`."
---
# Prompt files in git (`risicare prompts`)

With npm, write `npx risicare prompts ...`.

`risicare prompts pull | push | status` keeps `prompts/<name>.json` files in step with the
prompts in Risicare. It reads `RISICARE_API_KEY`, calls the api host only and never prints the key.
It waits for the `Retry-After` of a 429 (one wait of at most 60 s, at most 5 retries, 120 s in all).

| Command | What it does | Key |
|---|---|---|
| `risicare prompts status [NAME ...] [--label LABEL]` | Compares the files with the version that the label holds. Writes nothing. Exit 100 when a file differs | Ingest or Secret |
| `risicare prompts pull [NAME ...] [--label LABEL \| --version N]` | Writes the prompts of a label (default `production`) to `prompts/<name>.json`. Keeps a file that has changes of its own (exit 1) unless `--force`. `--version` needs exactly one NAME | Secret or CI |
| `risicare prompts push [NAME ...] (--note TEXT \| --note-from-git)` | Saves each file whose content is not stored yet as a new version (else `unchanged`). It never moves `production` | CI class only |

- `pull` and `push` are HELD on 2026-11-13: the api host does not forward their routes yet, and
  the dashboard does not make a CI key. The command then prints `The edge of the host does not
  forward it`, or `This key does not hold ... Make a key of class ci`. Tell the user that it is
  not open for the project yet. Do not try another host, another route or another key.
  `status` uses the same route as `get_prompt` / `getPrompt`, but while `pull` is held there are no
  files: `status` then exits 2 (`no prompt files`). Do not write a prompt file by hand.
- The host is `RISICARE_API_URL`; else `RISICARE_API_ENDPOINT`, else `RISICARE_ENDPOINT` (when it
  is not the default ingest host), else `https://api.risicare.ai`. An argument of `init()` in the code is not read.
- `--dry-run` (pull, push) writes nothing; a push with it needs no note. `--diff` prints the change. `--json` prints one JSON
  object; a pull that fails prints only the error, on stderr.
- Do not edit `.risicare/prompts.lock.json` by hand. Commit it with the prompt files.
