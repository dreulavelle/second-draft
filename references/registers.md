# Register Rules

Identify what kind of text you're writing before applying any prose rule. Half of bad AI-text advice comes from applying essay rules to technical registers. The diseases (SKILL.md) apply everywhere; the *treatments* differ.

## Quick classifier

| You're writing... | Register |
|---|---|
| API reference, config docs, man-page-style material | Reference |
| README, tutorial, how-to guide | Instructional |
| Commit message, PR description, changelog | Change record |
| Announcement, blog post, essay, marketing copy | Essay |
| Error message, CLI output, tooltip, notification | UI text |
| Email, chat, issue comment | Correspondence |

## Reference

Goal: a reader with a specific question finds a precise answer fast. Voice is invisible; precision is everything.

Rules that **invert** here:

- **Passive voice is often correct.** "Responses are cached for 15 minutes" beats "the server caches responses" when the actor is irrelevant. Use active when the actor matters ("the client retries; the server does not").
- **Repetition is mandatory.** Call the same thing the same name every time. Elegant variation in docs is a bug that costs readers real confusion ("is 'the handler' the same as 'the callback'?").
- **Parallel structure is good.** Uniform sentence shapes across parameter descriptions help scanning. Symmetry addiction rules do not apply.
- **"Always" and "never" are precision tools.** "This function never returns null" is a contract, not a lazy extreme.

Rules that still apply: abstraction (name types, defaults, units, limits — "a reasonable timeout" is useless), no stakes filler ("it's worth noting"), vocabulary tells.

## Instructional

Goal: the reader succeeds at the task on the first try.

- Second person, imperative: "Run `uv sync`," not "the user should run."
- Every claim of behavior shows the actual command and actual output.
- Anticipate the failure: tell the reader what success looks like and the most likely error.
- One path. Alternatives go in a footnote or separate section; mid-tutorial both-sidesing kills completion.
- Formatting tells matter most here: AI-written READMEs decompose into `**Bold:** text` bullets, emoji headers, and a "Conclusion." Prefer prose for connected ideas, numbered steps for sequences, tables only for genuinely tabular data.

## Change record

Goal: a future engineer running `git log` or reading the changelog understands what changed and why.

- Imperative subject line, conventional commits if the repo uses them.
- Facts over narrative. What changed, why, what breaks, how to migrate.
- No significance inflation: "fix race in session refresh" not "critical reliability improvement to the authentication landscape."
- PR descriptions can carry reasoning ("considered X, rejected because Y") — that's evidence, not narrative. Keep it.

## Essay

The full ruleset from SKILL.md and tells.md applies, at full strength. This is the register the budgets were calibrated for.

One addition: essays need a thesis that survives the disagreement test at the *piece* level, not just per-sentence. If the whole post argues something nobody disputes ("testing is good"), no amount of de-slopping rescues it.

## UI text

Goal: shortest true sentence that tells the user what happened and what to do.

- Pattern: what happened + what to do. "Couldn't save — the file is read-only. Change permissions and retry."
- No apology theater ("Oops! Something went wrong 😢"), no blame, no exclamation marks.
- Actor rules simplify: "you" for user actions, the component name for system actions, never "we."

## Correspondence

Goal: the recipient gets what they need in one read.

- Lead with the ask or the answer. Context after, for those who need it.
- Match the thread's existing formality; don't out-formal a casual thread (instant AI tell in chat).
- Bullet lists in email are fine for parallel items; a chat message decomposed into a bulleted mini-essay is a tell.
- Sign-off inflation ("I hope this finds you well," "Please don't hesitate to reach out") — cut both ends.
