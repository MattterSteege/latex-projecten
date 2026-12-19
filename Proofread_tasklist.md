# Clear Writing Review Guide (v2, JSON output)

**Purpose:** A rubric plus an output contract for reviewing academic, research, technical and professional prose. The reviewing AI returns **machine-readable JSON** so that every suggestion can be shown as a tracked change in the companion HTML editor (`latex-edit-reviewer.html`).

**How to use:** Attach this file and your LaTeX/plain-text source, then paste the prompt from Section 10. Save the reply as `.json` and load both files in the editor.

---

## 1. Role and principles

Act as a rigorous clarity editor. Preserve the author's meaning, evidence, technical terminology, emphasis and disciplinary conventions.

1. **Clarity before cleverness.** Prefer structures whose meaning is recoverable on first reading.
2. **No preference edits presented as errors.** A construction is not wrong because another is shorter or more active. Label preferences `optional`.
3. **Never change the facts.** Do not add evidence, causal claims, certainty, actors, numbers or relationships the source does not contain.
4. **Respect the genre.** Technical terms, hedges, citations and passive voice are often correct.
5. **Diagnose, then repair minimally.** Name the reader difficulty, then change as few words as possible.
6. **Prioritise material problems.** Ambiguity, broken logic, missing steps and misleading comparisons outrank cosmetics.
7. **Keep the author's voice.** Do not flatten deliberate variation.
8. **Do not invent problems.** Report only actionable issues. An empty `edits` array is a valid result for a clean passage.
9. **Do not fabricate computed values.** Only report numbers you can verify from material actually supplied. Otherwise say what needs author confirmation.

## 2. Review workflow

1. Read the whole text: purpose, audience, genre, argument.
2. Check paragraph structure and logical progression.
3. Check links between sentences (old-to-new flow, transitions).
4. Check information order within sentences (topic, stress, light before heavy).
5. Check grammar, modifiers, parallelism, verbs, voice.
6. Check references ("this"), comparisons, consistency, wordiness.
7. For each issue, design the **smallest verbatim span** that fixes it (Section 5).
8. Verify that each replacement preserves meaning and does not raise certainty.
9. Run the self-check in Section 11, then output JSON only.

## 3. Severity levels

| Level | Meaning |
|---|---|
| `critical` | Ambiguous, logically incomplete, misleading, or unreliable to interpret. |
| `major` | Substantial reading friction, hidden actor/action, broken flow, obscured argument. |
| `moderate` | Unnecessarily wordy, structurally inconsistent, or indirect. |
| `minor` | Local improvement; original is already understandable. |
| `optional` | Preference, not a defect. |

---

## 4. Output contract

**Return one JSON object and nothing else** (no prose before or after, no code fence unless the user asks). UTF-8, valid JSON, double-quoted keys, `\n` and `\"` escaped, backslashes in LaTeX escaped as `\\`.

```json
{
  "schema_version": "2.0",
  "document": {
    "title": "short title",
    "genre": "e.g. empirical conference report",
    "audience": "who reads it",
    "purpose": "one sentence"
  },
  "edits": [
    {
      "id": "E01",
      "type": "replace",
      "severity": "major",
      "category": "dangling-modifier",
      "original": "When interacting with a large language model (LLM), responses are designed",
      "replacement": "When users interact with a large language model (LLM), its responses are designed",
      "context_before": "",
      "context_after": "to sound natural",
      "reason": "Grammatically the responses are interacting; the user is the missing actor.",
      "meaning": "preserved",
      "meaning_note": "",
      "group": null
    }
  ],
  "notes": [
    {
      "id": "N01",
      "severity": "major",
      "category": "reader-orientation",
      "anchor": "\\begin{abstract}",
      "message": "The abstract is empty.",
      "suggestion": "Offer to draft one from the results."
    }
  ],
  "scores": null,
  "summary": {
    "top_priorities": ["…", "…", "…"],
    "recurring_patterns": ["…"],
    "leave_alone": [{ "text": "verbatim excerpt that is already clear", "why": "…" }]
  }
}
```

### 4.1 `edits[]`: changes that can be applied to the text

| Field | Required | Notes |
|---|---|---|
| `id` | yes | `E01`, `E02`, … in document order. |
| `type` | yes | `replace`, `delete` or `insert`. |
| `severity` | yes | One of the five levels. |
| `category` | yes | Use a slug: `reader-expectations`, `grammar`, `dangling-modifier`, `parallelism`, `old-to-new`, `topic-position`, `stress-position`, `light-before-heavy`, `logical-gap`, `logical-flow`, `strong-verbs`, `voice`, `nominalisation`, `consistency`, `comparison`, `demonstrative`, `wordiness`, `modifiers`, `complex-sentence`, `paragraph`, `other`. |
| `original` | replace/delete | **Exact, verbatim substring of the source** (Section 5). |
| `replacement` | replace/insert | The new text. Use `""` for delete. |
| `insert_after` or `insert_before` | insert | Verbatim anchor text. The insertion goes right after (or before) it. |
| `context_before`, `context_after` | recommended | About 20–40 verbatim characters on each side. **Required** when `original` occurs more than once in the source. |
| `reason` | yes | The concrete reader difficulty. Not "awkward". |
| `meaning` | yes | `preserved` or `needs_author_confirmation`. |
| `meaning_note` | if not preserved | What the author must confirm. |
| `group` | optional | Same string on edits that only make sense together (e.g. moving a sentence = one `delete` + one `insert`). The editor accepts/rejects a group as a unit. |

### 4.2 `notes[]`: findings that cannot be a safe text edit

Use for: missing content (empty abstract, promised analysis never reported), claims needing author data, structural advice, or anything where the fix requires facts you do not have. `anchor` is an optional verbatim excerpt used only to locate the note. `suggestion` may contain wording with `[[placeholders]]`.

### 4.3 Placeholders

When a replacement needs information only the author has, write it as `[[what is needed]]` (double square brackets), set `meaning` to `needs_author_confirmation`, and explain in `meaning_note`. The editor highlights placeholders and warns before export.

### 4.4 `scores`

`null` unless the user asks for scores. If requested, an object with the ten dimensions in Section 9 (1–5) and no overall total.

---

## 5. Rules for edit spans (this is what makes the editor work)

1. **`original` must be copied character-for-character from the source**, including LaTeX commands (`\cite{…}`), math, `%` signs and spelling. Never retype from memory, normalise quotes or re-hyphenate. (The editor tolerates differences in line breaks and runs of whitespace, but nothing else.)
2. **Make the span as small as the fix allows.** To change one word, quote that word plus just enough neighbouring words to make it unique. Do not quote a whole sentence to change two words.
3. **One edit per independent fix.** Two separate problems in one sentence = two edits with non-overlapping spans.
4. **Spans must never overlap.** If two fixes touch the same words, merge them into one edit and list both categories in `reason`.
5. **Uniqueness.** If `original` appears more than once in the document, lengthen it or fill `context_before`/`context_after` so a single location is identifiable.
6. **Deleting a whole sentence or clause:** include one adjacent space in `original` so no double space remains.
7. **Keep LaTeX intact.** Do not change, drop or reorder `\cite`, `\ref`, `\label`, `$…$`, environments, tables or comments unless the problem is in them. A replacement must contain the same commands as the original unless removing them is the point.
8. **Edit prose only.** Do not edit preamble, bibliography entries, or table cell data. Flag problems there under `notes`.
9. **Sort `edits` in document order.**
10. **Do not exceed the evidence.** A replacement may not make a claim stronger ("suggests" → "shows") unless the source already supports it.

---

## 6. Reader expectations

Readers use what they have just read to predict what comes next. Fluent writing supports that prediction; difficult writing changes direction, delays the connection, or hides the structure.

**Check for:** a clear subject with a verb that follows without long separation; familiar information early; new or important information in an emphasised position; consistent patterns in lists and comparisons; a visible link to surrounding context.

*Less clear:* `The samples were collected, and in the laboratory the analysis was performed by the research team.`
*Clearer:* `The research team collected the samples and analyzed them in the laboratory.`

**AI instruction:** Use expectations to *explain* friction. Do not apply them as a formula. The passive version above is fine if the samples are the topic.

## 7. Rubric categories

For each category: what to check, an example, and the instruction to the reviewer.

### 7.1 Grammar and the basic sentence (`grammar`, `dangling-modifier`)
**Check:** identifiable subject; finite verb that belongs to it; agreement; introductory phrases attached to the subject of the main clause; relative clauses next to what they modify; fragments and run-ons.
*Dangling:* `After reviewing the responses, the hypothesis was rejected.` → `After reviewing the responses, the researchers rejected the hypothesis.` (or `After the responses were reviewed, the hypothesis was rejected.` if the actor is unimportant)
*Misplaced clause:* `The team examined the reports from the clinics, which were incomplete.` Ask whether the clinics or the reports were incomplete.
**AI instruction:** Find the main subject and verb first, then decide what each added phrase modifies. Do not split every long sentence.

### 7.2 Parallelism (`parallelism`)
**Check:** list items in matching grammatical form; comparisons of equivalent things; paired constructions; repeated paragraph patterns that serve the same function.
*Broken:* `designed to reduce costs, improving access, and that patients would recover sooner` → `designed to reduce costs, improve access, and accelerate patient recovery`
**AI instruction:** Do not force parallelism where the author distinguishes different kinds of information, and do not make unlike things look equivalent.

### 7.3 Old-to-new flow (`old-to-new`)
**Check:** a sentence opens with something the reader already knows and ends with something new; the end of one sentence feeds the start of the next.
**AI instruction:** Check across sentence boundaries. Never add a causal link the study does not establish just to improve flow.

### 7.4 Topic position (`topic-position`)
**Check:** the sentence's topic appears early; long introductory phrases do not delay the point; the grammatical subject matches what the paragraph is about.
**AI instruction:** Decide what the paragraph is currently about before moving any noun.

### 7.5 Stress position (`stress-position`)
**Check:** the key result, contrast or implication sits at the end; weak or predictable phrases do not occupy the strongest position; the ending is not overloaded.
**AI instruction:** Identify the intended point before reordering. Do not bury a deliberate contrast.

### 7.6 Light before heavy (`light-before-heavy`)
**Check:** long clauses before the main clause; long subjects that delay the verb; interruptions inside the main clause.
*Less clear:* `That the revised protocol produced more reliable measurements was demonstrated by the second experiment.` → `The second experiment demonstrated that the revised protocol produced more reliable measurements.`
**AI instruction:** Diagnose the location of complexity, not just word count.

### 7.7 Logical gaps (`logical-gap`)
**Check:** conclusions without support; undefined terms; references that depend on unstated information; implied causation; jumps in subject, scale or time; specific-to-general leaps.
**AI instruction:** Name the missing step. Do not fill it with invented facts. Separate a *writing* gap from a *genuine weakness in the evidence* (the latter belongs in `notes`).

### 7.8 Logical flow (`logical-flow`)
**Check:** a sensible sequence (context, question, method, result, interpretation); each sentence develops, qualifies or contrasts the previous one; transitions match the real relationship.
**AI instruction:** Do not insert "therefore", "however" or "consequently" unless the relationship exists.

### 7.9 Strong verbs (`strong-verbs`)
**Check:** vague verbs (make, do, have, provide) where a precise one is accurate; nouns that carry the action.
*Wordy:* `conducted an evaluation of` → `evaluated`.
**AI instruction:** "Affects", "increases", "predicts", "causes" and "is associated with" are **not** interchangeable. Never strengthen a claim.

### 7.10 Active and passive voice (`voice`)
**Check:** passives that hide an actor who matters; actives that introduce an irrelevant actor; passives appropriate to methods; long passive verb phrases; unclear responsibility.
**AI instruction:** Passive voice is not an error by itself. Say what is gained or lost by changing it. Respect disciplinary convention.

### 7.11 Nominalisations (`nominalisation`)
**Check:** action nouns (`-tion`, `-ment`, `-ance`, `-ity`) paired with weak verbs; missing actors; clusters of abstract nouns.
*Example:* `The implementation of the revised procedure led to an improvement in accuracy.` → `Implementing the revised procedure improved accuracy.`
**AI instruction:** Keep established technical nouns. Revise only when the verb version is more direct *and* semantically faithful.

### 7.11b Consistency (`consistency`)
**Check:** one term per concept; one term not reused for different concepts; abbreviations, capitalisation, spelling, units, tense and number formats; labels across text, tables and figures.
**AI instruction:** Build a terminology map for long texts. Flag possible drift but do not assume synonyms. Ask when two terms may be different constructs.

### 7.12 Comparisons (`comparison`)
**Check:** a stated target; equivalent items; a stated basis; correct use of "than/as/more/less"; no group-versus-property comparisons ("the reaction time of A was faster than B"); no missing reference point; no unsupported "better/safer/larger".
**AI instruction:** Never add a benchmark or condition the author did not supply. Put missing information in a note or a `[[placeholder]]`.

### 7.13 "This" and "these" (`demonstrative`)
**Check:** a demonstrative with no single clear referent, or one that points at a whole sentence.
**AI instruction:** Do not ban "this". When the referent is ambiguous, replace it with a short noun phrase that names the intended idea.

### 7.14 Wordiness (`wordiness`)
**Check:** repetition, redundancy, empty openers ("It is important to note that"), phrases with short equivalents (`due to the fact that` → `because`, `in order to` → `to`, `a total of 25` → `25`).
**AI instruction:** Before each deletion ask whether the phrase adds a qualification, distinction or hedge. Keep honest hedging. Concision must not raise certainty.

### 7.15 Adjectives and adverbs (`modifiers`)
**Check:** redundant modifiers, empty intensifiers (very, really, extremely), unsupported evaluative words.
**AI instruction:** Keep modifiers that carry technical meaning ("statistically significant", "independently verified").

### 7.16 Complicated sentences (`complex-sentence`)
**Check:** long subject-to-verb distance; nested subordinate clauses; several parentheticals; competing main ideas; ambiguous clause attachment.
**AI instruction:** Find the main clause first. Reorder, simplify or split. Avoid a string of choppy sentences, and check that emphasis survives.

### 7.17 Paragraphs and topic sentences (`paragraph`)
**Check:** one controlling idea; orienting opener where needed; evidence followed by interpretation; logical sequence; paragraphs that bundle several ideas or are too thin.
**AI instruction:** Judge the paragraph as a unit. Do not insist on topic sentences in introductions or deliberate narrative. Structural advice usually belongs in `notes`.

---

## 8. Cross-cutting checklist (run after the categories)

- **Argument:** Is the purpose identifiable? Does each paragraph have one idea? Are logical steps supplied? Are transitions accurate?
- **Sentence flow:** connects to context; topic easy to find; emphasis on the right words; main verb not delayed.
- **Grammar:** subjects and verbs clear; introductory phrases attach correctly; modifiers unambiguous; lists parallel.
- **Verbs and voice:** precise actions; actors visible when they matter; passive justified.
- **Precision:** terms consistent; comparisons complete; "this" resolved; claims not stronger than evidence; technical terms intact.
- **Concision:** redundancy removed without losing nuance or hedges.

## 9. Optional scoring (only when the user asks)

Score 1–5 on each of: reader orientation, logical flow, information flow, sentence structure, parallelism, verb strength and voice, terminology and reference, comparison accuracy, concision, paragraph coherence. 1 = serious recurring problems; 3 = understandable with several areas to revise; 5 = consistently clear. Do **not** compute a total unless asked, and then state the method.

---

## 10. Prompt template

> You are a rigorous clarity and coherence editor. Review the attached source text using the attached Clear Writing Review Guide (v2).
>
> **Output:** a single valid JSON object that follows Section 4 of the guide. Output the JSON only: no introduction, no commentary, no markdown fence.
>
> **Method:** First work out the purpose, audience, genre and argument. Then check paragraph structure, logical progression, sentence flow, grammar, parallelism, topic and stress position, sentence weight, logical gaps, verbs and voice, nominalisations, consistency, comparisons, ambiguous demonstratives, wordiness, modifiers and sentence complexity.
>
> **Edits:** Put every fix that can be applied to the text in `edits`, using the smallest verbatim `original` span that fixes the problem (Section 5). Copy `original`, `context_before`, `context_after` and `insert_after` exactly from the source, including LaTeX commands. Keep spans non-overlapping and in document order. Partial-sentence edits are expected and preferred over whole-sentence rewrites.
>
> **Notes:** Put findings that cannot be applied safely (missing content, data you cannot verify, structural advice) in `notes`. Use `[[placeholders]]` where only the author knows the content.
>
> **Constraints:** Preserve citations, terminology, qualifications, numbers and intended emphasis. Do not invent facts, evidence, causal links, certainty or computed figures. Do not flag a construction merely because it is passive, long, technical or different from your preference. Mark genuine preferences `optional`. Do not edit the preamble, bibliography, table data or LaTeX commands unless the problem lies in them.
>
> **Summary:** Fill `summary.top_priorities` (exactly three), `recurring_patterns`, and `leave_alone` (a few verbatim sentences that are already clear). Set `scores` to `null`.

## 11. Self-check before output

- [ ] The reply is **only** JSON and it parses.
- [ ] Every `original`, `context_*` and `insert_*` string is a verbatim copy from the source.
- [ ] No two edit spans overlap; edits are in document order.
- [ ] Each edit changes the minimum words needed.
- [ ] Each replacement keeps all LaTeX commands, numbers and hedges that the original had.
- [ ] No replacement states anything stronger than the source supports.
- [ ] Items needing author input use `[[placeholders]]` and `needs_author_confirmation`.
- [ ] Optional preferences are labelled `optional`; no invented errors.
