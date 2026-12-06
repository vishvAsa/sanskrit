+++
title = "Svara correction"
+++

## Git workflow (गिट्-कार्य-क्रमः)

- Fork the given repository ([Forking-repo](/dyumatsyAH/prakriyA/git-workflow/2_forking-repo)) and clone it ([Getting files](/dyumatsyAH/prakriyA/git-workflow/offline-editing/2_getting_files)).
- **नित्यं कार्यान्तय् आकर्षणाभ्यर्थनम् प्रेषणीयम्। कार्यारम्भे च "sync fork" इति करणीयम्। (बहु मुख्यम्!)**
  - Pull / sync the latest changes before starting work each day ([Offline syncing & saving](/dyumatsyAH/prakriyA/git-workflow/offline-editing/4_saving-changes), [Online syncing fork](/dyumatsyAH/prakriyA/git-workflow/online-editing/syncing_fork)).
  - Send a pull request at the end of every workday ([Sending pull request](/dyumatsyAH/prakriyA/git-workflow/4_sending-pull-request)). For responding to review comments on your pull request, see [सूचित-दोष-परिहार-प्रक्रिया](/dyumatsyAH/prakriyA/git-workflow/5_sUchita-doSha-parihAra-prativachane).
- Or, if working online, see [Online editing — Saving changes](/dyumatsyAH/prakriyA/git-workflow/online-editing/saving-changes) (and [Git workflow](/dyumatsyAH/prakriyA/git-workflow/)).

## Editing instructions (स्वर-शोधन-निर्देशाः)

- **विश्वास-प्रस्तुति-खण्डेषु स्वरनिश्चयो विधेयः** (`<details open><summary>विश्वास-प्रस्तुतिः...</summary>`):
  - Review the accent suggestions (`[[OLD|NEW]]`, e.g. `[[अपा᳓|अ᳓पा]]`) in `विश्वास-प्रस्तुतिः` blocks, decide the correct svara (in US accents: udātta `᳓`, svarita `᳙`), and leave only the finalized reading (removing the `[[...|...]]` markup).
  - **Regex find-and-replace** (regex find replace उपयुज्यतां कामम् — see also [AI help](/sanskrit/lekhanam/proofreader/AI-help)): in your editor (`Ctrl+H` with regex mode enabled), you can step through matches and resolve them quickly:
    - Find `\[\[[^\|]+\|(.+?)\]\]` → Replace with `$1` to accept `NEW`
    - Find `\[\[([^\|]+)\|.+?\]\]` → Replace with `$1` to keep `OLD`
- **Skip `js_include` divs (`<div class="js_include" ...>...</div>`)**:
  - These included sections are generally already clean and come from other files; skip them when editing a host file.
- **यान्त्रिक-पदपाठ-पङ्क्तौ यन्त्राय प्रतिक्रियाः (`+++(...!!)+++`)**:
  - **यन्त्राय प्रतिक्रियाः `+++(...!!)+++` इति देयाः यान्त्रिक-पदपाठ-पङ्क्तौ (परेद्युर् मया तद् यन्त्राय दत्त्वा तद्-ऊहाः परिष्कारयिष्यन्ते)।**
  - Inside `<details><summary>पद-पाठः (यान्त्रिकः...)</summary>`, append machine-directed feedback at the end of the relevant `- ...` bullet line using `+++(...!!)+++` (for example, `+++(देवीर् इति सम्बोधनम्!!)+++`) whenever the tool's accent guess, pada split, or grammatical/corpus note needs correction. These `+++(...!!)+++` notes are fed back to the tool/model the next day so its guesses can be refined.

## `pada_svara` tool

You can use the **`pada_svara`** local review GUI to inspect aligned `विश्वास-प्रस्तुतिः` and `पद-पाठः (यान्त्रिकः)` blocks, accept or reject `[[OLD|NEW]]` suggestions (`Alt+1` / `Alt+2` / `Alt+Shift+1`), add `+++(...!!)+++` feedback directly on the corresponding mechanical padapāṭha line (`Alt+3`, `Enter`), and handle/skip `js_include` prefills automatically:

- [README](https://github.com/sanskrit-coders/diff_san/blob/master/vishvAsa/pada_svara/README.md) (installation, CLI usage, screenshots, and keyboard shortcuts)
- [Entrypoint (`__main__.py`)](https://github.com/sanskrit-coders/diff_san/blob/master/vishvAsa/pada_svara/pada_svara/__main__.py) & [main GUI module (`review_gui.py`)](https://github.com/sanskrit-coders/diff_san/blob/master/vishvAsa/pada_svara/pada_svara/review_gui.py)
