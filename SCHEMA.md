# Evan Practice – file formats

Two JSON formats are used by `evan_practice.html`:

1. **Practice set** (`evan-practice/1`) – what you *import* with the **导入新练习 / Import practice** button. See `example_practice.json` for a working example (2 sections, 7 questions).
2. **Results** (`evan-results/1`) – what the **导出结果给爸爸 / Export results** button *downloads* as `evan_results_YYYYMMDD-HHMM.json`. Use its `summary.weakest_skills` and the `attempts` list to write the next remediation set.

HTML inside strings: allowed tags are `b i u em strong br p span div sup sub ul ol li table thead tbody tr td th h3 h4 small` plus basic SVG (`svg g path line rect circle ellipse polygon polyline text tspan`). Everything else (scripts, events, links, images) is stripped on import. Escape `<`, `>`, `&` as `&lt; &gt; &amp;` when you mean the characters.
Fractions: write `{3/4}` or a mixed number `{2 3/8}` in any HTML string and the app draws a stacked fraction. A figure can be referenced as `[[NAME]]` if it is defined in the top-level `figures` map.

## 1. Practice set (import)

```jsonc
{
  "schema": "evan-practice/1",                 // required (must start with "evan-practice/")
  "description": "free text, ignored by the app",
  "figures": { "MYFIG": "<svg viewBox='0 0 100 50'>…</svg>" },   // optional, name = letters/digits/_ ; built-in names (BARS, PV, RECT, SPLIT, SYM, PROT65, PROT140) are reserved
  "sections": [ SECTION, … ]                    // 1 or more. (A single SECTION object with "questions" at top level is also accepted.)
}
```

### SECTION
| field | req | meaning |
|---|---|---|
| `id` | yes | unique, `[A-Za-z0-9_.-]`, ≤60 chars. Not the built-in ids `R1-R3, M1-M8`. Importing a file again with the same section id **replaces** that section (saved results are kept). |
| `title` | yes | English title on the card. |
| `title_cn`, `subtitle`, `subtitle_cn` | no | short Chinese label / tag line on the card. |
| `kind` | no | `"math"`, `"reading"` or anything else (=practice). Only changes the icon. |
| `std`, `time` | no | Common Core standard(s) and estimated time (shown / exported). |
| `explain`, `gloss`, `example` | no | a collapsible "Learn first" panel: `explain` (HTML), `gloss` (Chinese note), `example: {"q": html, "steps": [html,…], "fig": "[[NAME]]"}`. |
| `passage` | no | HTML passage; shown beside (landscape iPad/Mac) or above (portrait) the questions. |
| `questions` | yes | non-empty array of QUESTION. |

### QUESTION
| field | req | meaning |
|---|---|---|
| `id` | yes | **globally unique** (also across files). Convention: `REM-<topic>-NN`. This is the `question_id` in the results export. |
| `prompt` | yes | HTML question text. |
| `parts` | yes | array of PART (≥1). The question is correct only if **every graded part** is correct. |
| `skill` | no (recommended) | skill tag; the weakest-skills summary groups by this exact string. Re-use the packet's tags, e.g. `Subtracting mixed numbers (regrouping)`. |
| `std` | no | Common Core standard for this question, e.g. `4.NF.B.3c`. |
| `note` | no | ✔ use this when a **specific answer form** is needed ("Write as a mixed number…"). Shown in a blue box under the prompt. |
| `hint` | no | shown (💡) only **after a wrong first try**; the first line of `guide` is shown under it. |
| `answer` | no | HTML explanation revealed after a correct answer ("See the solution") or after the second miss. |
| `guide`, `mistake` | no | guiding questions / common mistake (for you; `mistake` is copied into the export when he misses the item). |
| `figure` | no | inline SVG/HTML shown under the prompt (or use `[[NAME]]` inside `prompt`). |
| `addresses` | no | list of original question ids this item remediates (kept for your bookkeeping). |

Flow for graded questions: wrong → 💡 hint + one retry → second wrong reveals the answer + `answer`. The app records first-try correctness, number of attempts, final answers and time.
A question whose parts are **all** `text` is never auto-graded; it is saved and marked **待复查 / needs review**. A `text` part next to graded parts is saved and the question is also flagged needs-review.

### PART (`t` = type). Every part may have `label` (HTML shown before the input) and `suffix` (shown after).

| `t` | fields | what Evan sees / how it is graded |
|---|---|---|
| `num` | `answer` string or array of accepted strings (`"5"`, `"0.75"`, `"3/4"`, `"2 1/4"`); `equivalent` bool (default **false**); `form`; `units`; `unitRequired` | one text box. Input is normalised: whitespace, case, thousands commas, a leading `$`, and decimals (`0.50 = .5 = 0.5`). **equivalent=false**: the typed form must match one listed answer: fractions literally (`5/7` ≠ `10/14`, `2 1/2` ≠ `5/2`), integers/decimals by value. **equivalent=true**: any form with the same value is accepted (`2/4` for `1/2`), restricted by `form`: `any` (default), `fraction` (must be a/b), `mixed` (proper mixed number such as `2 3/5` or a whole number), `decimal`, `integer`. Right value but wrong form → "right amount, write it the way asked" and counts as a miss. `units`: accepted unit words (`["ft","feet"]`, `["sq cm","cm2"]`); plurals/"square"/"²"/"°" are normalised; a missing unit is fine (add `unitRequired: true` to nudge him), a wrong unit is a miss. |
| `sym` | `answer`: `">"`, `"<"` or `"="` | three big buttons. |
| `choice` | `options`: array of HTML strings; `answer`: **0-based index**; `letters`: true shows A/B/C/D | tap one option (use for multiple choice, Yes/No, "which is bigger"). |
| `multi` | `options`; `answer`: array of 0-based indexes | toggle buttons – "tap all that apply". All and only the right ones. |
| `word` | `answer`: string or array of accepted strings | one text box; case, punctuation and a leading a/an/the are ignored. |
| `order` | `answer`: array of values in the correct order (`["0.09","0.35","0.8"]`) | one box, typed as a comma-separated list. Equivalent values are fine (`8/12` for `2/3`). |
| `set` | `target` (`"3/5"`), `count`, optional `reveal` (text shown as the answer) | `count` boxes; each must be a fraction equal to `target`, written differently from the target and from each other. |
| `pair` | `answer`: array of 2 strings; `ordered` bool; `join` (symbol between boxes, default ×) | two boxes, matched literally (`1/6` must be `1/6`); any order unless `ordered`. |
| `decomp` | `target` (`"5/6"`), `denominator` (6), `count`, optional `reveal` | `count` boxes, each a sum like `1/6 + 4/6`: ≥2 terms, all with that denominator, numerators add up to the target's; the sums must differ as multisets. |
| `text` | `lines` (box height) | free text, saved, **not graded** → 待复查 / needs review. |

Validation: the whole file is rejected (nothing imported) with a readable list of problems if an id is missing/duplicated/reserved, a part type is unknown, an `answer` is missing or unparsable, a `choice` index is out of range, etc.

### Minimal example
```json
{ "schema": "evan-practice/1",
  "sections": [ { "id": "REM-demo", "title": "Demo", "questions": [
    { "id": "REM-demo-01", "skill": "Adding like fractions", "std": "4.NF.B.3a",
      "prompt": "{3/8} + {2/8} = ____", "note": "Write it as a fraction a/b.",
      "hint": "Add the top numbers only.",
      "parts": [ { "t": "num", "answer": "5/8" } ],
      "answer": "<b>5/8</b>" } ] } ] }
```

## 2. Results export (`evan-results/1`)

```jsonc
{
  "schema": "evan-results/1", "student": "Evan", "app": "evan_practice", "app_version": "1.0",
  "exported_at": "2026-12-14T22:18:03.000Z", "exported_at_local": "...", "run_started": "...",
  "summary": {
    "total_questions_in_app": 72, "questions_attempted": 8,
    "graded_questions_done": 6, "first_try_correct": 3, "eventually_correct": 4, "answer_revealed": 1,
    "first_try_accuracy": 0.5, "needs_review": 1, "total_time_sec": 412,
    "weakest_skills": [            // worst first-try accuracy first (max 5; only skills with a miss)
      { "skill": "Decomposing fractions", "standards": ["4.NF.B.3b"], "first_try_correct": 0, "graded": 1,
        "first_try_accuracy": 0, "answer_revealed": 1, "missed_question_ids": ["M2-P3"] } ],
    "by_skill":   [ { "skill", "standards", "questions", "graded", "first_try_correct", "eventually_correct", "answer_revealed", "needs_review", "time_sec", "first_try_accuracy" } ],
    "by_section": [ { "section_id", "topic", "answered", "graded", "first_try_correct", "needs_review", "time_sec" } ]
  },
  "attempts": [                    // one entry per question attempted (earlier runs of a "Redo" are included too, see "run")
    { "question_id": "M2-P1", "section_id": "M2", "topic": "Adding & Subtracting Fractions …", "section_kind": "math", "imported": false,
      "skill": "Adding like fractions", "standard": "4.NF.B.3a",
      "prompt": "plain-text question",
      "your_answers": [ { "label": "3/7 + 2/7 =", "type": "num", "value": "5/7" } ],
      "final_answer": "3/7 + 2/7 = 5/7",
      "graded": true, "correct": true, "first_try_correct": false, "attempts": 2,
      "hint_shown": true, "answer_revealed": false, "needs_review": false,
      "status": "correct_after_retry",    // correct_first_try | correct_after_retry | incorrect_answer_revealed | needs_review | in_progress | in_progress_retry
      "time_spent_sec": 41, "run": 1, "first_seen": "ISO", "timestamp": "ISO of last attempt",
      "attempt_log": [ { "attempt": 1, "at": "ISO", "answers": ["5/14"], "parts_correct": [false], "correct": false }, { "attempt": 2, … } ],
      "written_answer": "…",             // only when the question has a text part
      "reference_answer": "…",           // only for needs_review / missed items: the answer key text
      "common_mistake": "…" }            // only for missed items
  ]
}
```

* `standard` is per question. For math it is the Common Core code assigned by the builder (hand-mapped; the source packet only listed standards per topic). For reading it is mapped from the skill (e.g. Theme → RL.4.2). For imported sets it is whatever the file says (falls back to the section's `std`).
* `time_spent_sec` counts only while the question is open, the tab is visible and there was a touch/key in the last 60 s.
* `first_try_correct` is `null` for written (not graded) questions.

## Workflow for remediation sets
1. Ask Evan to tap **Export results** and send you `evan_results_*.json`.
2. Read `summary.weakest_skills` and the matching `attempts` (wrong answers are in `your_answers`/`attempt_log`).
3. Write a new file in the format above (use `example_practice.json` as the template; keep the same `skill` strings so progress lines up), and have Evan tap **Import practice**. The new sections appear under **✨ 新练习 New practice**.
