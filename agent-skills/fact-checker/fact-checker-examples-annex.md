<!--
Fact-Checker, worked examples annex v0.1 (2026-10-15; Runner line added to all model briefs 2026-10-18)
By ~C4Chaos / Fluffy

Companion to fact-checker-skill.md (skill core v0.1). Generic teaching
cases built for this package.
-->

# Fact-Checker: Worked Examples Annex

By ~C4Chaos / Fluffy

Three worked briefs showing where the verdict boundaries sit. Each one
teaches a different failure mode. Study the reasoning, not just the
verdicts: the same claim can earn different verdicts on different
parts, and splitting a claim is usually the highest-value move.

---

## Example A: The story that is wrong in its load-bearing claim

Item checked (pasted text, no link):

> "NASA spent millions of taxpayer dollars developing a pen that
> writes in space, while the Soviets just used pencils. Government
> engineering in a nutshell."

Model brief:

```
Source: pasted text, no link
Runner: <agent name>, <LLM + version as reported by platform>
Date: <run date>

1. NASA spent millions of taxpayer dollars developing a space pen:
   contested (high confidence, SECTION)
   NASA did start an in-house pen effort and abandoned it when costs
   rose. The pen that flew was developed independently by Paul Fisher
   with roughly $1 million of his own private capital; NASA never
   funded or commissioned it, then bought about 400 pens at $2.95
   apiece in 1967. The "millions of taxpayer dollars" claim reverses
   who paid.
   https://en.wikipedia.org/wiki/Space_Pen
2. The Soviets just used pencils: spin (high confidence, SECTION)
   True for the early period, and both sides used pencils at first.
   The wording hides why pencils were abandoned (broken tips and
   graphite dust are hazards in a capsule, wood is flammable) and
   that the Soviet program also adopted the Fisher pen in 1969.

Could not verify: nothing material.
Missing context / who benefits: the anecdote survives because it
flatters a prior about government waste. The omitted half (private
development, a real safety problem, a $2.95 unit price) reverses the
lesson.
Honest take: the story's load-bearing claim is false and its framing
is spin. Confidence high.

Meta: the check turned on opening the cited history rather than
grading the vibe. A checker who only verdicts the second claim would
have passed a false story as mostly true.
```

Teaching points:

- Strip to load-bearing claims. The post stands on claim 1; claim 2 is
  decoration.
- One item can hold different verdicts on different claims.
- "Contested" here means the evidence contradicts the claim as
  stated, not that reasonable people disagree about pencils.

---

## Example B: The true core wearing a superlative it did not earn

Item checked (pasted text, no link):

> "Honey is the only food that never spoils. Archaeologists found
> 3,000-year-old honey in Egyptian tombs and it was still perfectly
> edible."

Model brief:

```
Source: pasted text, no link
Runner: <agent name>, <LLM + version as reported by platform>
Date: <run date>

1. Honey found in Egyptian tombs over 3,000 years old was still
   edible: confirmed (high confidence, SECONDARY)
   Reported consistently across university extension and science
   coverage; the mechanism is established chemistry: water content
   under ~18%, acidic pH, and hydrogen peroxide from a bee enzyme
   make sealed honey effectively shelf-stable.
   https://extension.usu.edu/news/honey-sweet-for-your-skin-and-your-kitchen
2. Honey is the ONLY food that never spoils: spin (medium confidence,
   SECONDARY)
   The superlative is the poster's, not the sources'. The sources
   support "one of the few truly shelf-stable foods." "Only" is a
   universal claim no cited source establishes, and it is the word
   doing the sharing work.

Could not verify: whether any specific tomb sample was tasted, as
opposed to chemically assessed. Immaterial to the core claim.
Missing context / who benefits: none material; the inflation is
rhetorical, not commercial.
Honest take: keep the fact, cut the crown. "Honey can stay edible
for millennia" is confirmed; "the only food" is spin. Confidence
high on the split.

Meta: superlatives are claims too. Grading the sentence as one unit
would have forced a choice between passing the spin and failing a
true fact.
```

Teaching points:

- Split the superlative from the core fact and grade each.
- Depth honesty: this brief was earned at SECONDARY depth and says
  so. Writing it as FULL-TEXT would be a depth violation even though
  the verdict is right.

---

## Example C: The item with nothing gradeable in it

Item checked (pasted text, no link):

> "A friend of mine who works at the company told me the launch has
> been quietly cancelled. They will never announce it. Watch."

Model brief:

```
Source: pasted text, no link
Runner: <agent name>, <LLM + version as reported by platform>
Date: <run date>

1. The launch has been quietly cancelled: unverified (by
   construction, INACCESSIBLE)
   The only source is an unnamed private conversation. Private
   materials are unverifiable by construction: there is nothing to
   open, corroborate, or contradict.

Could not verify: the entire item.
Missing context / who benefits: "they will never announce it" makes
the claim unfalsifiable on purpose: any future silence counts as
confirmation. Note that structure; do not grade around it.
Honest take: no verdicts are available on this item, and that is
the finding. If the launch is later cancelled or ships, that still
does not retroactively verify that this post knew it.

Meta: an empty ledger is a valid brief. Manufacturing a "contested"
grade to look productive would be the failure this example exists
to prevent.
```

Teaching points:

- "Unverified" means not established, never "false."
- Unfalsifiable-by-design framing gets named, not chased.
- Later events do not retroactively upgrade a sourceless claim.

---
