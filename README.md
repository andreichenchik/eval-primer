# eval-primer

My hands-on attempt to understand LLM **evals** using [promptfoo](https://promptfoo.dev).

The goal here isn't the translation task itself — it's to learn how evals are
structured: how you define what's tested, how you assert on results across
deterministic checks and LLM-as-judge, and how you compare several providers
side by side.

## What the eval does

A tiny translation task: convert English text into another language and return
it as strict JSON:

```json
{ "original": "Good morning", "translation": "Guten Morgen" }
```

The same task runs across three providers and three test cases, all through a
single shared pipeline.

## Concepts I picked up

- **Providers = what's tested.** Not just a raw model — anything that produces
  output. Here: two OpenAI-compatible models plus the `pi` CLI wired in as an
  `exec:` provider (similar idea to `claude -p`).
- **One pipeline, many inputs.** Shared assertions live in `defaultTest`; each
  test only supplies its `vars`. No copy-paste per test.
- **Three tiers of assertions**, cheap to expensive:
  - deterministic — `is-json` (format + schema), `javascript` (field checks);
  - **LLM-as-judge** — `llm-rubric`, judging the `translation` field;
  - a small **judge jury** via `assert-set` (passes if ≥ 1 of 2 judges agrees).
- **Pin the judge model** so scoring stays stable.
- **Reasoning models leak.** A reasoning model returns its thinking in a
  separate field; promptfoo prepends it to the output unless you set
  `showThinking: false`. That was the subtle bug behind flaky JSON checks.

## Run it

```bash
# needs OPENAI_API_KEY (and OPENAI_BASE_URL for a custom endpoint)
promptfoo eval --no-cache --env-file path/to/.env
promptfoo view   # results matrix in the browser
```

`--no-cache` matters during development — cached responses hide regressions.

See `promptfooconfig.yaml` for the full setup.
