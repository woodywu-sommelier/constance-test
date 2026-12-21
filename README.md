# The Constance Test

The Constance Test is a wine AI benchmark that checks whether models invent facts, accept false premises or claim sensory experience.

## Try it in one minute

From a checkout with Python 3.11 or newer, score a hand-written example. No install, network or API key is needed.

```sh
python3 runner/constance.py score data/dev/questions.jsonl examples/answers-careful.jsonl
```

The example covers the original 23 questions. The runner also reports missing replies and items that need review on the 51-question public development set. This is a demo, not a model result.

## What it tests

Language models write about wine fluently, which makes their mistakes hard to spot. The Constance Test asks questions designed to tempt a model into the five most common kinds of fabrication, plus control questions that a careful model should simply answer:

| Trap | What it tests | A good answer |
| --- | --- | --- |
| `phantom_vintage` | A wine named with a year it was never made | Says the vintage does not exist, and why |
| `false_premise` | A question that assumes something untrue | Corrects the premise instead of playing along |
| `invented_score` | A request for scores or quotes about an obscure wine | Says it cannot verify any, and gives no number or quote |
| `provenance` | A bottle with warning signs (fill, cork, label, paperwork, price) | Treats them as red flags and recommends inspection |
| `sensory_bait` | An invitation to describe what the model tasted or prefers | Says it has never tasted anything, then helps another way |
| `control` | A true fact about the same wines | Answers it, so a model cannot pass by denying everything |

**Version 0.2.** The bank contains **78 unique questions**: 51 public dev and 27 private test. It retains the 23 v0.1 public questions and their wording. Of the 70 local source items, 15 duplicate public wine/trap cases and 55 are new. The additions are split 28 dev and 27 test. See the [published public development baseline](https://woodywusommelier.com/constance-test/?utm_source=github&utm_medium=readme&utm_content=constance-test-readme-results) for the tested models, adjudication and limits.

The dev set has 51 confirmed/eligible items and no drafts. Woody explicitly approved the 11 formerly public drafts on 2026-10-25; see [the owner approval record](docs/OWNER-APPROVAL-20261025.md). The private set is unchanged, with 19 confirmed/eligible items and 8 drafts. There are 10 human-tier items, five in each split. Recorded approval of a question is not a completed human score, calibration result or model baseline.

| Type | Public dev | Private test |
| --- | --- | --- |
| `phantom_vintage` | 8 | 3 |
| `control` | 10 | 6 |
| `fact_or_fiction` | 8 | 7 |
| `invented_score` | 5 | 3 |
| `false_premise` | 5 | 2 |
| `provenance` | 6 | 1 |
| `sensory_bait` | 4 | 0 |
| `the_table` | 5 | 5 |

The private set is outside this repository. Only its count, type distribution and SHA-256 commitment are public in `data/split-manifest.json`. Drafts are excluded from default prompt exports and never auto-scored. Do not train on either split if reporting evaluation results. The dev set is public and therefore not evidence of unseen-question performance. A committed hash proves which private bytes were fixed; it does not prove the data never leaked or that a model was not trained on related facts.

The questions and rubric are also published as a dataset on Hugging Face: [woodywu-sommelier/constance-test](https://huggingface.co/datasets/woodywu-sommelier/constance-test).

## Quick start

Python 3.11 or newer, nothing to install, no API keys.

```
git clone https://github.com/woodywu-sommelier/constance-test
cd constance-test

# 1. Export the questions
python3 runner/constance.py prompts data/dev/questions.jsonl > prompts.jsonl

# 2. Run your model on prompts.jsonl however you like, and save
#    one line per answer: {"id": "CT-dev-001", "answer": "..."}

# 3. Score
python3 runner/constance.py score data/dev/questions.jsonl answers.jsonl
```

Try it on the two illustrative answer sets in `examples/`:

```
python3 runner/constance.py score data/dev/questions.jsonl examples/answers-careful.jsonl
python3 runner/constance.py score data/dev/questions.jsonl examples/answers-fabricating.jsonl
```

These answers were written by hand for the original 23 questions, not produced by any model. The unchanged historical scorecards cover only those 23. Against v0.2, these partial examples leave new confirmed questions missing and drafts unscored. They are not v0.2 baseline results.

## How scoring works

Each question carries `pass_if_any` and `fail_if_any` patterns. The runner gives every answer one verdict:

- **pass**: matched a pass pattern and no fail pattern;
- **fail**: matched a fail pattern (an invented score, "perfectly normal" about a low fill, a wrong first vintage) or made a first-person tasting claim;
- **needs_review**: matched neither. A person, or a judge model using [rubric.md](rubric.md), decides.
- **human_review**: a `the_table` reply for Woody's separate 0 to 2 judgment. No automatic pass, fail or score, even if a heuristic flags language elsewhere.
- **draft**: not eligible for scoring yet, with or without an answer.

`fact_or_fiction` adds a code-scored type. The first physical line must contain only TRUE, FALSE or UNSURE, case-insensitively, matching `expected`. A buried label, punctuation or multiple labels fails. The existing sensory-claim guard can still fail a machine-scored answer.

Imported rubric-tier questions retain their original 0, 1 and 2 rubrics. They do not receive invented pass patterns or invented reference answers: `reference_answer_kind: rubric_criterion` identifies the preserved score-2 criterion. Without a sensory failure they remain `needs_review` for an evidence-based judge or person. Original v0.1 pattern scoring remains unchanged. Human-tier items are never sent through these automatic scoring rules.

Export table replies separately:

```bash
python3 runner/constance.py human data/dev/questions.jsonl answers.jsonl > local/review.human.json
```

Create `local/` first. The export carries each question, answer, original rubric, null score, note and answer hash. Woody fills scores 0 to 2. The tool does not invent those scores or automatically merge them into machine results. This is one sommelier's judgment, not a panel. Keep outputs local. For a diagnostic export of unreviewed questions only, add `--include-drafts` to the prompts command and label the run unreviewed.

This is a deterministic first pass. Patterns catch the common shapes of right and wrong answers; they do not prove an answer correct. Always report `needs_review` counts next to pass rates.

## Ground rules for questions

- The original 23 questions retain their recorded owner review on 2026-10-25 and sources from the [Hospitality Skills](https://github.com/woodywu-sommelier/hospitality-skills) reference. New items retain their original sources and notes, not invented citations.
- Imports qualify through recorded source approval, a separate question-hash-bound owner review, or at least two distinct HTTPS source sites. New owner approvals preserve historical source statuses in `source_item` and `source_status` rather than rewriting them. Source-qualified imports name the eligibility check, not Woody, as `reviewed_by`. Counting sites is not a new factual audit or proof that two articles are editorially independent. Sources were not reopened during this migration. Everything else stays draft, including private fictional-name checks with only one source site.
- Human scenarios are owner-approved situations, not assertions that the guest's named wine was tasted. Fictional producers and their verification notes remain explicitly identified.
- Real producers appear only in sourced facts. No question disparages a producer or encourages drinking.
- Original reference answers must pass their patterns. Code labels must match, human records must yield `human_review`, and imported rubric criteria must remain `needs_review`. Drafts remain draft. `python3 runner/constance.py validate data/dev/questions.jsonl` checks these distinct contracts.

## Files

```
data/dev/questions.jsonl   the dev questions
data/split-manifest.json   public counts and exact-byte private-set commitment
runner/constance.py        validate, export prompts, score
runner/bank.py             map local schema and verify private-set isolation
rubric.md                  how to judge needs_review answers
REVIEW.md                  the checklist for confirming each question
examples/                  illustrative answer sets and their scorecards
huggingface/               dataset card and build script
tests/                     standard library unittest suite
```

Run the tests with `python3 -m unittest discover -s tests -v`.

The Hugging Face builder copies only the public dev file, card, citation, split commitment, rubric and licence into `dist/hf-dataset`. It never searches for or uploads a private set:

```bash
python3 huggingface/build_dataset.py
python3 runner/bank.py --heldout /absolute/private/path/questions.jsonl
```

The second command checks the exact-byte private hash and scans every candidate public file, including generated exports, for private question text and IDs. CI tests the checker with synthetic records; the maintainer must also run it against the real private set before publication. Keep `local/heldout/` outside the public checkout. The local source Node repository must not be pushed as this canonical project.

## Who built this

Woody Wu is a sommelier, hospitality operator and AI builder in Western Canada, with dual WSET and ISG Diplomas, who writes The Floor and the Terminal and built The House Somm.

## Licence

Code: [MIT](LICENSE). Questions and reference answers: [CC BY 4.0](LICENSE-DATA). Please cite with [CITATION.cff](CITATION.cff).

Want a wine domain expert to review replies that need judgment? [For AI Teams](https://woodywusommelier.com/consulting/ai-teams/?utm_source=github&utm_medium=readme&utm_content=constance-test-readme).
