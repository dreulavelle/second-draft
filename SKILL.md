---
name: second-draft
description: Revise prose until it reads like a careful human wrote it. Use when writing or editing human-facing prose - READMEs, announcements, essays, emails, docs intros, PR descriptions. Diagnoses the root causes of AI-sounding text instead of pattern-matching phrases. Register-aware - reference docs, commit messages, and UI text follow different rules than essays.
---

# Second Draft

AI output is a first draft that performs writing. This skill is the revision pass that turns it into a second draft.

## Thesis

Slop is a symptom. Banned-phrase lists treat symptoms, and text scrubbed against a ban list becomes evasive rather than good — it dodges "delve" and "moreover" while still saying nothing. Fix the five diseases below and the phrases die on their own.

## The Five Diseases

Every AI tell traces back to one of these:

| # | Disease | Symptoms | Fix |
|---|---------|----------|-----|
| 1 | **No stakes** | Hedges, filler, vague declaratives ("the implications are significant") | Commit to a claim someone could dispute |
| 2 | **Performed emphasis** | "Let that sink in," punchy fragments, "stands as a testament to," trailing "-ing" clauses, bold-everything formatting | Show the evidence; let the reader be impressed on their own |
| 3 | **Symmetry addiction** | Triads everywhere, "not X but Y," metronomic sentence lengths, synonym-cycling to avoid repetition | Break the pattern on purpose; repeat a word when it's the right word |
| 4 | **Missing actor** | Narrative passive voice, "the data shows," "the culture shifted," "people tend to" | Name who did what |
| 5 | **Abstraction** | "Stakeholders," "landscape," "streamlines workflows" | Point at the instance: numbers, names, commands, line counts |

Full symptom catalog mapped to diseases: [references/tells.md](references/tells.md)

## Workflow

1. **Identify the register first.** Reference docs, commit messages, tutorials, essays, and UI text follow different rules. Passive voice is a bug in an essay and a feature in API docs. See [references/registers.md](references/registers.md) before applying anything below to non-essay text.

2. **Draft for content.** Get the claims, evidence, and structure down. Don't style-polish while drafting — polishing a wrong structure wastes the polish.

3. **Run the revision passes** in order: cut, specify, de-symmetrize, verify. Procedure and before/after examples: [references/revision.md](references/revision.md)

## Budgets, Not Bans

Human writing contains em dashes, triads, adverbs, and contrast frames. AI text is marked by their *frequency* — and over-corrected AI text is marked by their total absence. Zero is a fingerprint too.

| Feature | Budget | Notes |
|---------|--------|-------|
| Em dash | ≤2 per 500 words | Never twice in one paragraph |
| Three-item list | ≤1 per section | Vary list lengths: sometimes 2, sometimes 4 |
| "Not X — Y" contrast | ≤1 per piece | Only when readers genuinely believe X |
| Intensifiers (very, really, incredibly, truly) | 0 | Pure filler, no exceptions |
| Manner/scope adverbs (slowly, upstream, twice, only) | No limit | Keep when removing one changes the meaning |
| Rhetorical question | ≤1 per piece | And don't answer it in the next sentence |
| Sentence-initial "However" | ≤1 per page | "But" is shorter and fine |

## Falsifiable Checks

Run these instead of scoring the text (self-assigned 1–10 ratings are noise with a number attached):

1. **Disagreement test** — for each topic sentence: could a reasonable person claim the opposite? If nobody would, it's filler. Sharpen it or cut it.
2. **Pointing test** — for each abstract noun: can you point at the concrete thing it stands for? Replace it with the thing.
3. **Actor test** — in narrative prose: can you say who did each thing? "The decision was made" fails. Name the decider.
4. **Skim test** — read only the first sentence of each paragraph. Does the argument survive? If not, the structure is wrong, not the sentences.
5. **Deletion test** — delete the sentence. If nothing is lost, leave it deleted.
6. **Fingerprint test** — did you scrub any natural feature to exactly zero? Put one back where it earns its place.

## What This Skill Does Not Do

- It does not apply essay rules to reference docs, changelogs, or error messages. Check the register first.
- It does not chase banned words. Words are innocent; the diseases are upstream.
- It does not shorten at all costs. The goal is for every sentence to carry weight — sometimes that means adding the missing specifics, not cutting.
