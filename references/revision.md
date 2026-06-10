# Revision Procedure

Four passes, in order. Order matters: cutting first means you don't polish sentences that won't survive; verifying last catches what the middle passes introduced.

## Pass 1: Cut

Remove everything that doesn't survive the deletion test.

- Throat-clearing openers, meta-commentary ("In this section we'll..."), recap closers.
- Every sentence that fails the disagreement test and isn't doing setup work.
- Hedge stacks: keep the one honest hedge, delete the rest.
- CUT-severity tells from the catalog.

Expect to lose 15–30% of an AI first draft in this pass. If you lost nothing, you weren't cutting.

## Pass 2: Specify

Replace abstractions with instances. This pass usually *adds* words — that's correct.

- Each abstract noun: pointing test. "Improves performance" → "drops p95 latency from 800ms to 120ms."
- Each missing actor: actor test. "It was decided" → who decided, and when.
- Each weasel attribution: name the source or own the claim.
- If the specific fact doesn't exist, that's a research gap. Go find it or honestly mark it unknown. Do not decorate the gap.

## Pass 3: De-symmetrize

Break the rhythm the model optimized for.

- Sentence lengths: if three in a row match, shorten one hard or merge two.
- Lists: vary lengths across the piece. Not every enumeration has three items.
- Contrast frames: keep at most one "not X, Y," and only if readers truly believe X.
- Synonym cycling: pick the right word and repeat it.
- Paragraph endings: some land, some just stop.

## Pass 4: Verify

- Skim test: first sentences only — does the argument survive?
- Read-aloud check: anywhere you can predict the next sentence's shape, break it.
- Budget check against the SKILL.md table.
- Fingerprint test: any natural feature scrubbed to zero? Restore one instance where it earns its place.

---

# Before / After

## 1. Performed emphasis + throat-clearing

**Before:**
> Here's the thing: database migrations are hard. Not because the tooling is bad, but because state lives in two places at once. Let that sink in.

**After:**
> Database migrations are hard because state lives in two places at once: the schema your code expects and the schema the database has. Between deploy and migration, every request gambles on which one it gets.

What happened: throat-clearer cut, contrast frame collapsed into a direct causal claim, fake emphasis replaced by the actual mechanism (the deploy-window race).

## 2. Missing actor

**Before:**
> The decision was made to deprecate the v1 API. A migration path emerged through community feedback, and the culture around versioning shifted as a result.

**After:**
> We deprecated the v1 API in March. Forum users told us the v2 auth flow broke their CI setups, so we added token auth before the shutdown. Since then the team cuts a versioned release branch for every breaking change.

What happened: three actorless constructions ("decision was made," "path emerged," "culture shifted") each got a named actor and a concrete event.

## 3. Abstraction

**Before:**
> This library streamlines the developer experience by reducing boilerplate and seamlessly integrating with your existing workflow.

**After:**
> Setup drops from 40 lines to 6. You define the schema; the library generates the client, the validators, and the TypeScript types. It reads your existing `drizzle.config.ts`, so nothing else changes.

What happened: "streamlines," "boilerplate," "seamlessly," and "workflow" each replaced by the measurable thing they gestured at.

## 4. Trailing participles + significance framing

**Before:**
> The team adopted trunk-based development in 2024, marking a pivotal shift in their engineering culture and underscoring the importance of continuous integration.

**After:**
> The team switched to trunk-based development in 2024. Merge conflicts that used to eat the Friday before each release mostly disappeared, and CI time per change dropped by half.

What happened: the two participle clauses asserted unearned significance; both were replaced with the observable consequences that would justify it.

## 5. The over-correction trap

**Before (scrubbed against a ban list — still slop, new flavor):**
> Migrations break things. State splits. Two schemas. One database. You ship. You pray.

**After:**
> Migrations break things because state splits across two schemas — the one your code expects and the one the database has. You can shrink the window with expand-contract deploys, but you can't close it: some request always lands in the gap.

What happened: the "before" obeys every ban (no em dashes, no adverbs, no triads, all-active fragments) and reads like a different robot. The fix wasn't more deletion; it was restoring connected reasoning, including one em dash where it earns its place. Zero is a fingerprint too.

## 6. Register mismatch

**Before (essay rules wrongly applied to reference docs):**
> You cache the response. The system holds it for fifteen minutes. You make the request again and the cache serves you.

**After:**
> Responses are cached for 15 minutes. Repeated requests within that window return the cached response; pass `Cache-Control: no-cache` to bypass.

What happened: forced-active voice and forced "you" made the reference text worse. Passive with precise values is the correct register here. Check the register before applying any rule.
