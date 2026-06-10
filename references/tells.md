# Tell Catalog

Every entry maps to one of the five diseases in SKILL.md. When you find a tell, fix the disease, not just the phrase — otherwise the same disease resurfaces wearing different words.

Severity levels:

- **CUT** — delete on sight, no judgment required
- **BUDGET** — natural in small doses; a tell at high frequency (see budgets in SKILL.md)
- **CONTEXT** — correct or wrong depending on register (see registers.md)

## Disease 1: No Stakes

The text won't commit to a claim. Filler and hedging are how a sentence avoids being wrong by avoiding saying anything.

| Tell | Severity | Fix |
|------|----------|-----|
| "It's worth noting that" | CUT | If it's worth noting, note it |
| "It's important to remember" | CUT | Same |
| "In today's [X] landscape/world" | CUT | Start with the claim |
| "At the end of the day" | CUT | Delete |
| "The implications are significant" | CUT | State the implication |
| "The reasons are structural/complex" | CUT | Name one reason |
| "can help to", "serves to", "acts to" | CUT | Use the bare verb: "reduces", not "can help to reduce" |
| "somewhat", "fairly", "relatively", "arguably" | BUDGET | Keep only when the comparison is real ("relatively" needs a relative-to) |
| "may", "might", "could potentially" stacking | BUDGET | One hedge max per claim; pick the honest one |
| Both-sides paragraphs ("there are pros and cons") | CUT | Take a position or present a decision rule |
| Weasel attribution ("experts argue", "observers note", "many believe") | CUT | Name the source or own the claim yourself |
| Optimistic closer ("Despite these challenges, X continues to...") | CUT | The despite-challenges-bright-future arc is a documented AI template. End on the actual state of things |

**Root fix:** apply the disagreement test. A sentence nobody could dispute is either a fact doing setup work (fine, briefly) or filler (cut).

## Disease 2: Performed Emphasis

The text announces that something is important instead of demonstrating it. This happens when there's no evidence on hand, so drama substitutes.

| Tell | Severity | Fix |
|------|----------|-----|
| "Let that sink in." / "Full stop." / "Period." | CUT | The reader decides what sinks in |
| "Here's the thing:" / "Here's why that matters:" | CUT | State the thing |
| "Make no mistake" / "Let me be clear" | CUT | Just be clear |
| "This is huge." / "Game-changer" | CUT | Show the before/after numbers instead |
| One-word paragraph. ("Exactly.") | CUT | Manufactured profundity |
| "X. That's it. That's the whole trick." | CUT | Performative simplicity |
| Punchy fragment stacks ("No config. No setup. No excuses.") | BUDGET | One per piece, if it earns it |
| Every paragraph ending on a zinger | BUDGET | Vary endings; some paragraphs should just stop |
| Pull-quote sentences (sounds like it wants to be tweeted) | BUDGET | Rewrite as a working sentence |
| "Let that be a lesson" / moral-of-the-story closers | CUT | Trust the reader to extract the lesson |
| Copula avoidance ("serves as", "stands as", "represents", "boasts", "features" where "is/has" fits) | BUDGET | Corpus studies show "is/are" usage dropped >10% in LLM-era academic text. "Is" is not a weak verb |
| "a testament to" / "a reminder that" | CUT | Pure significance-performing |
| Trailing participle clause ("..., highlighting the importance of X", "..., underscoring its role") | CUT | Smuggles in unearned analysis. If the point matters, give it its own sentence with evidence |
| Significance framing ("pivotal moment", "marks a shift", "enduring legacy", "broader trends") | CUT | Generic importance-claims that fit any topic fit no topic |

**Formatting as performed emphasis** (especially relevant for READMEs and docs):

| Tell | Severity | Fix |
|------|----------|-----|
| Bold scattered through prose for emphasis | BUDGET | Bold marks structure (terms being defined, list leads), not excitement |
| `**Header:** text` bullet lists as the default structure | BUDGET | Fine for genuine enumerations; a tell when every section decomposes into one. Write paragraphs when ideas connect |
| Emoji as section bullets (🚀 ✨ 🔥) | BUDGET | One or two in a README is convention; one per line is decoration substituting for content |
| Title Case in every heading | CONTEXT | Match the project's existing convention; sentence case is the safer default |
| Horizontal rules between every section | CUT | Headings already separate sections |
| "Conclusion" / "Key Takeaways" recap sections in short docs | CUT | A 500-word document does not need a summary of itself |

**Root fix:** find the evidence the drama is substituting for. "This changes everything" becomes "this cuts the build from 9 minutes to 40 seconds." If no such evidence exists, the claim was inflated — deflate it.

## Disease 3: Symmetry Addiction

LLMs optimize local rhythm, which produces suspiciously regular structure: triads, balanced clauses, telegraphed reversals, uniform sentence length.

| Tell | Severity | Fix |
|------|----------|-----|
| "Not because X, but because Y" | BUDGET | Usually: state Y directly. Keep only if readers actually believe X |
| "X isn't the problem. Y is." | BUDGET | Same — the reversal must correct a real misconception |
| "It's not about X. It's about Y." | CUT | Almost never corrects a real belief |
| Negative listing ("Not a tool. Not a framework. A philosophy.") | CUT | State what it is |
| Three parallel clauses ("fast, simple, and reliable") | BUDGET | One triad per section; vary list lengths elsewhere |
| Three consecutive sentences of similar length | BUDGET | Break one: make it very short, or fold two together |
| "Whether you're a beginner or an expert" | CUT | Empty range-spanning |
| "From X to Y" range constructions | BUDGET | Fine once; a tell when every paragraph spans a range |
| Balanced antithesis ("less X, more Y") | BUDGET | One per piece |
| Question immediately answered ("Why? Because...") | BUDGET | Either let the question stand a moment or cut it |
| Elegant variation (synonym-cycling: "the tool... the utility... the application... the solution") | CUT | Caused by repetition penalties, not style. Call the same thing by the same name — mandatory in technical writing, good practice everywhere |

**Root fix:** read the piece aloud (or simulate it). Anywhere the rhythm becomes predictable, break it asymmetrically — a 4-word sentence after two long ones, a 2-item list where a triad was forming.

## Disease 4: Missing Actor

The text hides who did what, because the model often doesn't know who did what. Agency leaks out of the prose and abstractions start performing verbs.

| Tell | Severity | Fix |
|------|----------|-----|
| "The decision was made to..." | CUT (narrative) | Name the decider |
| "Mistakes were made" | CUT (narrative) | Name the maker |
| "The data tells us / shows that" | BUDGET | Data sits there. "We measured X and concluded Y" |
| "The culture shifted" / "the conversation moved" | CUT | People changed behavior; say which people |
| "A complaint becomes a fix" | CUT | Someone read the complaint and fixed the bug |
| "The market rewards X" | CUT | Buyers pay for X |
| "People tend to..." / "Nobody designed this" | BUDGET | Armchair-sociologist voice; prefer "you" or a named group |
| Passive voice in narrative or persuasive prose | CONTEXT | Activate it. BUT: passive is correct in reference docs when the actor is irrelevant ("responses are cached") — see registers.md |
| Nominalizations ("the implementation of", "the utilization of") | BUDGET | Use the verb: "implementing", "using" |

**Root fix:** apply the actor test. If you genuinely don't know who did the thing, that's a research gap, not a style choice — find out or mark it as unknown. Don't paper over it with passive voice.

## Disease 5: Abstraction

Category words where instances belong. This is the model averaging over its training data instead of looking at the specific thing in front of it.

| Tell | Severity | Fix |
|------|----------|-----|
| "stakeholders", "leverage", "utilize", "facilitate" | CUT | People/teams; use; use; help |
| "streamlines the workflow" | CUT | Says nothing. What got faster, by how much? |
| "enhances the developer experience" | CUT | Name the enhancement: fewer steps? better errors? |
| "robust", "seamless", "powerful", "cutting-edge" | CUT | Adjectives that describe no property. Replace with the property |
| "various", "numerous", "a number of" | CUT | Give the number or drop the quantifier |
| "in many cases", "often", "typically" with no example | BUDGET | Attach one concrete case |
| Lazy extremes ("everyone knows", "always", "never") | BUDGET | Specifics beat sweep. Keep "always/never" only for actual invariants — they're correct in technical docs ("this function never returns null") |
| "things", "aspects", "factors", "elements" | BUDGET | Name two of them and drop the category word |

**Root fix:** apply the pointing test. For each abstract noun, ask "which one, specifically?" If the answer exists, write it. If it doesn't, the sentence was decorative.

## Vocabulary Tells (cross-cutting)

Words that mark text as machine-generated mostly through frequency. None is wrong in isolation — corpus research (Kobak et al., Science Advances 2025) identified 319 "excess vocabulary" style words by measuring frequency jumps in 15M biomedical abstracts after ChatGPT's release. The strongest markers:

| Word | Severity | Notes |
|------|----------|-------|
| "delve" | CUT | The canonical marker; rare in human prose, ubiquitous in LLM output |
| "intricate", "intricacies" | BUDGET | Top-tier corpus marker; usually "complex" or name the parts |
| "meticulous(ly)" | BUDGET | Corpus marker; usually "careful" or show the care |
| "showcase", "showcasing" | CUT | Corpus marker; "show" |
| "pivotal", "crucial", "vital" | BUDGET | One per piece; usually "important", or show why it matters |
| "underscore", "garner", "bolster" | BUDGET | Corpus markers; emphasize/get/support |
| "realm", "landscape", "ecosystem" (as domain words) | BUDGET | One per piece |
| "testament", "tapestry", "symphony" (as metaphors) | CUT | AI shibboleths now |
| "moreover", "furthermore", "additionally" | BUDGET | One per page; usually "and" or nothing |
| "comprehensive", "holistic", "seamless", "robust" | BUDGET | Usually decorative; replace with the property |
| "navigate" (challenges), "unpack" (ideas), "lean into" | CUT | Handle; explain; accept |
| "fostering", "empowering", "unlocking", "elevating" | CUT | Name the mechanism instead |
| "It turns out" | BUDGET | Fine once, when something genuinely surprised you |

The signal is *clustering*: one of these words is coincidence, four in a paragraph is a fingerprint. Replacing each with a thesaurus synonym does not help — the disease produces another marker. Fix the sentence's job instead.

## Sources

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) — field guide from editors cleaning up AI text at scale; source for copula avoidance, trailing participles, weasel attribution, formatting tells, and the false-positive caveats
- [Kobak et al., "Delving into LLM-assisted writing in biomedical publications through excess vocabulary," Science Advances (2025)](https://www.science.org/doi/10.1126/sciadv.adt3813) — 319 excess style words measured across 15M PubMed abstracts; ≥13.5% of 2024 abstracts show LLM fingerprints
- [Juzek & Ward, "Why Does ChatGPT 'Delve' So Much?" (2024)](https://arxiv.org/html/2412.11385v1) — traces lexical overrepresentation to RLHF rather than pretraining data

## Caveats (from the Wikipedia false-positives research)

- Humans distinguish AI from human text at roughly chance (~50%); heavy LLM users reach ~90%. Trust the catalog over gut feel, but trust clustering over single hits.
- Non-native English writers trained to avoid repetition produce elegant variation honestly. The tell is evidence, not proof.
- Human writing is drifting toward LLM patterns through exposure. The catalog needs periodic re-validation; what's a tell in 2026 may be baseline by 2028.
