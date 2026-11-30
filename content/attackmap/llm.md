---
title: "AI review (LLM)"
description: "Review, hunt, verify, triage, and remediate modes; Claude and OpenAI providers; how credentials resolve."
weight: 50
group: "Guide"
---

AttackMap can hand its structured evidence pack to an LLM. Every claim must cite
real surface/asset/control IDs, so the model reasons over grounded evidence
rather than inventing findings. All LLM modes are **opt-in**.

## Modes

| Flag | What it produces |
| --- | --- |
| `--llm` | A narrative defensive review (`defensive-review-llm.md`). |
| `--hunt` | Ranked, human-verifiable **exploit-chain hypotheses** — leads, not detections (`vulnerability-hypotheses.md`). |
| `--hunt --verify` | Adjudicates each hypothesis against the cited source: CONFIRMED / REFUTED / NEEDS REVIEW. |
| `--triage` | Clusters, de-duplicates, and ranks the *existing* findings into a prioritized shortlist (`triage.md`); degrades to a deterministic score-ordered fallback when no LLM backend is available. |
| `--remediate` | Review-first fix suggestions per finding (`remediation.md`). |

{{< callout type="warn" title="Hunt output is hypotheses, not detections" >}}
`--hunt` produces leads a human must confirm. It won't assign CVEs or emit
exploit code, and each lead lists exactly what to verify.
{{< /callout >}}

### The verify jury

`--verify` scales from a single adjudication pass into a jury, so a plausible-
but-wrong lead doesn't survive on one model's say-so:

| Flag | Effect |
| --- | --- |
| `--verify-votes <n>` | N independent skeptics adjudicate each lead; CONFIRMED only on a strict majority (default 3; 1 = single pass). |
| `--hunt-lenses <n>` | N generation passes, each specialised in a distinct failure mode (auth-bypass, TOCTOU, IDOR, deserialization, SSRF, secret-misuse), deduped before verifying. |
| `--hunt-rounds <n>` | Loop generation for up to N rounds, accumulating new leads while a **completeness critic** seeds each round with untried angles; stops early once a round finds nothing new. |
| `--hunt-budget <tokens>` | Cap total hunt output tokens across all rounds. |

These compose — e.g. `--hunt --verify --verify-votes 3 --hunt-lenses 4 --hunt-rounds 3`.
They also adjudicate the **speculative** reach that [`--recall`](scanning.md#recall-mode)
and [cross-repo analysis](scanning.md#cross-repo-fleet-analysis) surface.

## Providers

Choose with `--llm-provider`:

- **`claude`** (default) — Anthropic. Default model `claude-opus-5-5`.
- **`openai`** — OpenAI / Codex. Unless you pass `--llm-model`, the `codex` CLI uses
  its own default model; the API backend defaults to `gpt-6.2-sol`.

Before 1.1.0 the defaults were `claude-opus-4-8` and `gpt-5-codex`.

`--llm-model` passes any model ID through verbatim, so you're never limited to a
hardcoded list.

## Backends & credentials

Each provider resolves a backend automatically (`--llm-backend auto`), or you can
force `api` / `cli`:

{{< tabs >}}
{{< tab name="Claude" >}}
1. `ANTHROPIC_API_KEY` → API (per-token billing)
2. `ANTHROPIC_AUTH_TOKEN` → API (OAuth bearer)
3. the `claude` CLI → your Claude subscription (`claude login`)
{{< /tab >}}
{{< tab name="OpenAI" >}}
1. `OPENAI_API_KEY` → the Responses API
2. the `codex` CLI → your Codex subscription (`codex login`)
{{< /tab >}}
{{< /tabs >}}

The API backends need the LLM extra (`pip install "attackmap[llm]"`); the CLI
backends just need `claude` / `codex` on your `PATH`.

### Running on untrusted repositories

The evidence pack is built from the repository you scan, so it can contain
prompt-injection text. From 0.4.31 the CLI backends are isolated from that
repository:

- `claude` and `codex` run in an empty temporary directory. They never use the
  scan root or your shell's working directory, so a scanned repo's
  `.claude/settings.json` (hooks, permissions), `.mcp.json`, `CLAUDE.md` and
  `AGENTS.md` are never loaded.
- `claude` runs with **no tools**, user-level settings only, no MCP servers and
  no saved session.
- `codex` runs in a read-only sandbox rooted at that temp dir, without
  execpolicy rules and with an ephemeral session. Codex has no tool-less mode,
  so its model can still run *read-only* commands as you. For the strongest
  isolation with OpenAI, use `--llm-backend api`.
- Credentials the provider doesn't need (`GITHUB_TOKEN`, `AWS_*`,
  `SSH_AUTH_SOCK`, `*_PASSWORD`, …) are not passed to the CLI.
- If your `claude`/`codex` is too old to support these flags, AttackMap refuses
  the CLI backend instead of running it unhardened. Upgrade the CLI or use
  `--llm-backend api`.

The API backends send only the evidence pack and never run tools.

## Tuning

- `--llm-effort {low,medium,high,xhigh,max}` — reasoning effort (default `high`). A Claude
  model without the level gets the nearest lower one it supports (the 4.6 models have no
  `xhigh`; Haiku 4.5 runs without effort). For OpenAI, `xhigh`/`max` clamp to `high`.
- `--llm-speed {standard,fast}` — Fast mode (up to 2.5× output) via the Claude API backend
  on Opus 5.5 and Fable 5.2, and on Opus 5 as a research preview; ignored elsewhere.

## Refusals and fallback

A model's safeguards can decline a request. AttackMap reports that as a refusal with its
category and explanation (1.1.0+), and the scan continues without that LLM output.

On the Claude API backend, `--llm-fallback` (on by default) lets the API rerun a declined
request on a fallback model chosen for the refusal category, in the same call. It applies
to Fable 5.2/5.1, Opus 5.5/5 and Sonnet 5.5, and the result names the model that answered.
Turn it off with `--no-llm-fallback`.

## Extension options

Installed LLM extensions can declare settings of their own, passed with
`--llm-option KEY=VALUE` (repeatable). `attackmap capabilities` lists the keys and their
allowed values, and an unknown key or value stops the run before the scan starts. The
[macOS app](gui.md) shows them as pickers next to the model. See
[Extending AttackMap](sdk.md#extending-the-cli-and-llm-runs).

## Example

```bash
# Claude, subscription CLI, hunt + verify:
attackmap analyze . --hunt --verify

# OpenAI Codex via API, remediation:
export OPENAI_API_KEY=sk-...
attackmap analyze . --remediate --llm-provider openai --llm-model gpt-5-codex
```
