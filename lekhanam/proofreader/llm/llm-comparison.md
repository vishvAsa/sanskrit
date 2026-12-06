+++
title = "Proofreader LLM comparison (Sanskrit, Kannada, Tamil, Telugu, Kane)"
+++

Benchmarks for **LLM OCR proofreading, hyphenation and Markdown formatting** across **6 real OCR inputs**: Sanskrit (`sa`), Kannada-in-Devanāgarī (`kn(D)`), Tamil-in-Devanāgarī (`ta(D)`), Kannada script (`kn`), Telugu script (`te`, testing old curled nakāra-pollu like `అథచాస్యాద ర్శా౯` → `అథచాస్యాదర్శాన్`), and hard Kane *History of Dharmaśāstra* pages (`Kane`). All models received the same prompt (`Sanskrit_devanAgarI_markdown.md` plus a per-language instruction). Use this page to *choose* a model/tier; for *how to run* the proofreader see the `proofreader-hyphenator` skill: [SKILL.md](https://github.com/sanskrit-coders/doc_curation/blob/master/doc_curation/llm/configurer/data/opencode/skills/proofreader-hyphenator/SKILL.md).

- **Language columns** = known OCR/source errors caught out of the checklist (`12/12` `sa`, `8/8` `kn(D)`, `5/5` `ta(D)`, `10/10` `kn`, `10/10` `te`, `10/10` `Kane`). An asterisk `*` on `kn`/`te`/`Kane` means the model fixed the content but used an `[[OLD|]]` deletion or nested `[[??]]` that `strict_markers=True` flags for review.
- **`✓` / `✗` / `–`** after the model = passes / fails / not applicable for `validate_proofread_markdown(..., strict_markers=True)` on the core TMK eval — no silent edits outside `[[OLD|NEW]]`, balanced markers, `मूलम्` blocks untouched.
- **`s/pg`** = wall-clock seconds for one snippet through `agy` (Gemini), Kaggle T4 (`Qwen3-14B` LoRA), or local CPU (`hyphene` ONNX).

<div class="spreadsheet" src="../llm-comparison.toml" fullHeightWithRowsPerScreen=11> </div>

> **Default routing:** Use **`antigravity` `gemini-4-hydrogen#medium`** (or `gemini-4-hydrogen` via `llm/gemini` when API keys are unthrottled) for Sanskrit, Kannada, Tamil, and Telugu OCR proofreading; escalate severely degraded Sanskrit/Kane footnotes to `gemini-4-neon#medium` or `gemini-4-hydrogen#high`. Always run `validate_proofread_markdown(..., strict_markers=True)` on outputs.

- **`gemini-4-hydrogen#medium` is the default** — `12/12` sa, `8/8` kn(D), `5/5` ta(D), **`9/10` kn** (catches `Louie was.` → `ವೆಂಬುದೇ ಭಾವನೆ.` and archaic `ಮಹಾವಿರ್ದ್ಯಾ` → `ಮಹಾವಿದ್ವಾನ್`), **`10/10` te** (`అథచాస్యాదర్శాన్`, `అస్మిన్`, `పుత్రీయన్`, `సన్`), and **`7/10` Kane** (honestly marks severely smudged `विष्फद्विकारश्च` as `[[??]]`).
- **`gemini-4-neon#medium` wins on hard Kane footnotes** (`10/10` Kane: recovers `स्विष्टकृद्-विकारश् च` and `सङ्कर्षे वक्ष्यते` from smudged BORI-stamped Devanāgarī, `10/10` te) at ~2× the latency of `hydrogen#medium`.
- **`#xhigh` buys precision, not coverage, at 10–20× the time** (`361–762 s`, `61k–88k` tokens). Reserve it for short critical passages where `[[??]]` honesty matters most.
- **`#low` is a fast first pass for `te`/`ta(D)`/`sa`** (`10/10` te, `5/5` ta(D), `12/12` sa in `20–33 s`), but misses Kannada (`6/8` kn(D), `7/10` kn — keeps `ವರದಾಚಾರರು`, misses `ವಾಜಿವಕ್ತ್ರ`).
- **`muse-spark-1.3` at `low`/`medium` is actively harmful** for Indic OCR: rewrites valid Sanskrit (`न्यरूपि→निरूपि`), breaks inline sandhi, and "corrects" Tamil phonology (`प्रम्ह→ब्रह्म`, `पोदायनर्→बोधायनर्`).
- **Open-weights `Qwen3-14B` LoRA (live Kaggle T4 eval `vishvasvasuki/qwen3-14b-sanskrit-proofreader-infer`)**: `97.0%` char sim on clean held-out Sanskrit, clean hyphenation on `sa` (`191 s`), **but `0/12` / `0/8` / `0/5` live OCR typo proposals** (misses `देह / तिरेकं`, `घनीयम्`, `Louie was.`), leaves `kn(D)` headers (`300 s`), and corrupts Tamil prose (`532 s`). Use **`distill 7.95M ONNX`** (`60/60` clean Sanskrit hyphenation in `~10 ms`/sentence on CPU) when OCR repair is not needed.

## Test data — the 6 benchmark snippets

All inputs, per-language prompts, scoring script (`score_eval.py`), and raw outputs live in **[`sanskrit-coders/llm-eval/proofreading/`](https://github.com/sanskrit-coders/llm-eval/tree/master/proofreading)**; the base system prompt is [`Sanskrit_devanAgarI_markdown.md`](https://github.com/vishvAsa/sanskrit/blob/content/content/lekhanam/proofreader/llm/prompt/Sanskrit_devanAgarI_markdown.md).

| Snippet | Size | Source / content | Checklist |
|---|---|---|---|
| `sa.md` | ~3.3 KB | Sanskrit commentary (*Sarvārtha-siddhi*) with a `<details><summary>मूलम्</summary>` verse block kept verbatim | 12 OCR/source errors (`देह / तिरेकं → देहातिरेकं`, `घनीयम् → गणनीयम्`, `6-4-2 → 4-4-2`, inline sandhi) |
| `kn_deva.md` | ~4.0 KB | Kannada commentary in Devanāgarī + embedded Sanskrit; stray page headers (`जीवसर`, `87`, `- 72 -`, `श्लोक 2]`) | 8 OCR errors (`स्याब्यास्`, `वर्ष्म`, `चर्मदृष्टेर्`); Kannada words must **not** be hyphenated |
| `ta_deva.md` | ~8.6 KB | Tamil commentary in Devanāgarī + embedded Sanskrit ślokas; Tamil prose must stay intact | 5 embedded-Sanskrit errors (`वेङ्गडनादार्य`, `कविदार्गिग`, `ह्रुदि`, …); `0` Tamil over-edits |
| `kn.md` | ~2.0 KB | Real Drive OCR in **Kannada script** (*Haṃsasandeśa* `xi` + *Rahasyatrayasāra* ślokas) | 10 errors: `Louie was.` → `ವೆಂಬುದೇ ಭಾವನೆ.`, archaic `ಮಹಾವಿರ್ದ್ಯಾ` → `ಮಹಾವಿದ್ವಾನ್`, broken Sanskrit ślokas; Kannada prose unhyphenated |
| `te.md` | ~3.4 KB | Real Drive OCR in **Telugu script** (*Pañcakālaprakāśa* 1904 preface + *Campū-Rāmāyaṇa* commentary) | 10 errors: **`అథచాస్యాద ర్శా౯` → `అథచాస్యాదర్శాన్`**, `అస్మిక్` → `అస్మిన్`, `పుత్త్రియ౯` → `పుత్రీయన్`, `కారస్సక్` → `కారస్సన్` |
| `kane.md` | ~4.8 KB | Raw OCR of Kane *History of Dharmaśāstra* (`v5p2` p. 1158 + `v4` p. 722) | 10 errors: smudged Devanāgarī footnotes (`विष्फद्विकारश्च`, `सावल्यते`, `घातिक 4400`), IAST, BORI stamp noise (`Irof`, `diw. Bodo`, `ISO OZI`), `[[Pnnn]]` preserved |

## Caveats

- **Scores are error-recall checklists, not CER.** Check `✓`/`✗` (`strict_markers=True`) and false-edit notes alongside recall — e.g. `hydrogen#medium` and `neon#medium` emit `[[OLD|]]` empty-right deletions for stamp noise on `kane.md` / `te.md`, which `strict_markers=True` flags for review.
- **Snippet length drives speed.** `ta_deva.md` (~8.6 KB) and `kane.md` (~4.8 KB) take longer than `kn.md` (~2.0 KB); compare tiers within the same language.
- **`Qwen3-14B` base metrics** (`92.9%` char sim, `25.0%` clause breaks, `18.6%` padapatha) are from `eval_report.json`; `distill 7.95M ONNX` (`60/60`) is from `distill_eval_report.json`.
