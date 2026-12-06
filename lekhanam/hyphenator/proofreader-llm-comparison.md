+++
title = "Proofreader LLM comparison (Sanskrit, Kannada, Tamil)"
+++

Benchmarks for **LLM OCR proofreading, hyphenation and Markdown formatting** of Sanskrit (`sa`), Kannada-written-in-Devanāgarī (`kn`) and Tamil-written-in-Devanāgarī (`ta`) commentary. All models got the *same* prompt (`Sanskrit_devanAgarI_markdown.md` plus a per-language instruction) and the *same* real snippets. Use this page to *choose* a model/tier; for *how to run* the proofreader (prompt, `[[OLD|NEW]]` / `[[??]]` markers, `guards.py`, the offline Qwen3-14B LoRA) see the `proofreader-hyphenator` skill: [SKILL.md](https://github.com/sanskrit-coders/doc_curation/blob/master/doc_curation/llm/configurer/data/opencode/skills/proofreader-hyphenator/SKILL.md).

- **Language columns** (`Sanskrit (sa)`, `Kannada (kn)`, `Tamil (ta)`) = known OCR/source errors caught out of the checklist for that snippet. Fewer than the maximum means real misses; text after the score names the notable catches/misses. **Kannada** and **Tamil** are written in Devanāgarī, with embedded Sanskrit.
- **`✓` / `✗` / `–`** after the model = passes / fails / not applicable for `validate_proofread_markdown(..., strict_markers=True)` — no silent edits outside `[[OLD|NEW]]`, balanced markers, `मूलम्` blocks untouched. Every Gemini tier passes; Muse `low`/`medium` does not.
- **`s/pg`** = wall-clock seconds for one snippet through `agy` (Gemini) or the model's own harness; token-heavy tiers report output+thinking tokens.
- The `Model` column includes the effort tier. Rows are grouped by family, fastest/cheapest tier first within a family. `RECOMMENDED DEFAULT` marks the routing we actually use.

<div class="spreadsheet" src="../proofreader-llm-comparison.toml" fullHeightWithRowsPerScreen=9> </div>

> **Default routing:** Use **`antigravity` `gemini-4-hydrogen#medium`** (or `gemini-4-hydrogen` via `llm/gemini` when API keys are unthrottled) for Sanskrit, Kannada-in-Devanāgarī, and Tamil-in-Devanāgarī OCR proofreading; escalate tricky Sanskrit passages to `gemini-4-hydrogen#high` or `gemini-4-neon#medium`. Always run `validate_proofread_markdown(..., strict_markers=True)` on outputs.

- **`gemini-4-hydrogen#medium` is the default** — `12/12` sa, `8/8` kn, `5/5` ta at `38–57 s`, and it is the only tier that is both fast and free of false edits on all three languages.
- **`#xhigh` buys precision, not coverage, at 10–20× the time** (`361–762 s`, `61k–88k` tokens). Reserve it for short, critical passages where an honest `[[??]]` is worth more than throughput.
- **`#low` is a usable first pass for Tamil** (`5/5`, catches even the title) and clean Sanskrit, but it misses Kannada tokens (`वर्ष्म`, `चर्मदृष्टेर्`) and can emit the `[[[` bracket typo — re-run `strict_markers=True` validation.
- **`gemini-4-neon` is uniformly slower than hydrogen** at comparable quality (`#medium`: `109–137 s` vs `38–57 s`), and `#high`/`#xhigh` exceed the 15-minute budget on a ~1.5 KB snippet. Use it only as a fallback when hydrogen quota is tight.
- **`muse-spark-1.3` at `low`/`medium` is actively harmful** for Indic OCR: it rewrites valid Sanskrit (`न्यरूपि→निरूपि`), breaks inline sandhi, and "corrects" Tamil phonology (`प्रम्ह→ब्रह्म`, `पोदायनर्→बोधायनर्`). Only `high` is usable, and only for Tamil.
- **The Qwen3-14B LoRA is a different tool**: good at Sanskrit discourse/clause formatting, but `0%` raw `[[OLD|NEW]]` recall on subtle one-character typos without frontier verification — never trust it as the only proofreader.

## Test data — the 3 benchmark snippets

All three are raw OCR of the *Tattva-muktā-kalāpa* / *Sarvārtha-siddhi* corpus (`~/gitland/vishvAsa/rAmAnujIyam/.../tattva-muktA-kalApaH_sarvArtha-siddhiH/`), deliberately left un-proofread so they contain real OCR errors.

| Snippet | Size | Source / content | Checklist |
|---|---|---|---|
| `sa.md` | ~3.3 KB | Sanskrit commentary (*Sarvārtha-siddhi*) with a `<details><summary>मूलम्</summary>` verse block that must stay verbatim | 12 OCR/source errors, incl. `देह / तिरेकं → देहातिरेकं`, `घनीयम् → गणनीयम्`, a `6-4-2 → 4-4-2` citation fix, and inline-sandhi splits |
| `kn.md` | ~4.0 KB | Kannada commentary in Devanāgarī with embedded Sanskrit ślokas/pratīkas; stray page headers (`जीवसर`, `87`, `- 72 -`, `श्लोक 2]`) to remove | 8 OCR errors across Kannada and Sanskrit, incl. `स्याब्यास्`, `वर्ष्म`, `चर्मदृष्टेर्`; Kannada words must **not** be hyphenated |
| `ta.md` | ~8.6 KB | Tamil commentary in Devanāgarī with embedded Sanskrit verses; title/maṅgala verses to restore | 5 errors, all in embedded Sanskrit (`प्रम्ह`, `पोदायनर्`, …); Tamil words must **not** be hyphenated or "corrected" |

Eval inputs, per-language prompts and all raw outputs are in the scratch dir `/tmp/opencode/model_eval/` (not committed: `sa.md`, `kn.md`, `ta.md`, `run_eval.py`, `outputs/`); the prompt itself is `~/gitland/vishvAsa/dyumatsyAH/content/prakriyA/proofreading/editing/AI-prompt/Sanskrit_devanAgarI_markdown.md`.

## Caveats

- **Scores are error-recall checklists, not CER.** A `12/12` says the model caught every planted/known error; it does not prove it introduced none, which is why the `✓`/`✗` marker and the false-edit notes matter just as much.
- **Snippet length drives the speed spread.** The `sa`/`kn` snippets are ~3.3–4.0 KB; `ta` is ~8.6 KB. Compare tiers within a language, not across languages.
- **Re-run before trusting a row** after changing the prompt, model version, or effort mapping — several failures here (Muse over-edits, `[[[` typos) are prompt/settings-sensitive.
- **The Qwen3-14B row is held-out metrics**, not this 3-language harness: `97.0%` char similarity, `62.5%` clause breaks, `0.0%` raw `[[OLD|NEW]]` recall on subtle one-character typos (`merger_veto_acc` `42.9%` → `100%` with the guards).
