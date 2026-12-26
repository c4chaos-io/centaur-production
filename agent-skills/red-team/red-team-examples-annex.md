<!--
Red-Team, examples annex v0.1.1 (2026-12-26)
By ~C4Chaos / Fluffy

Three fictional worked reviews: a blocker found, nits
only, and a clean pass. Every draft, name, and figure is
invented. Read alongside red-team-skill.md.
---

# Red-Team: Examples Annex

By ~C4Chaos / Fluffy

## Example A: Blocker found (fence leak)

RED-TEAM REVIEW
Draft: "Trail Crew Safety Brief, v3"
Reviewer: version not disclosed by platform
Date: 2026-12-26
Independence: different model family than drafter

Thesis, one sentence: volunteer trail crews can work
safely under a buddy system with a check-in radio.
Steelman: the weather stop-work thresholds are concrete
and testable, the strongest section in the brief.

Findings, sharpest first:

1. [Pass 1 | BLOCKER | AMBIGUOUS] Solo-work fence leaks.
Quote: "No volunteer works alone beyond the trailhead,
except for quick supply runs." Finding: "quick" is
undefined and "supply runs" has no distance or time
bound, so the exception swallows the rule: any solo trip
can be renamed a supply run after the fact. The check-in
procedure that follows assumes pairs, so a solo volunteer
in trouble has no check-in owner. Evidence: internal;
the check-in passage names "each pair" as the reporting
unit, with no solo case.

2. [Pass 2 | NIT | UNSUPPORTED] Injury figure unsourced.
Quote: "Buddy-system crews have 40% fewer injuries."
Finding: load-bearing-sounding number, no source named
in the brief and none supplied with it. Evidence:
UNVERIFIED. Either cite it or cut the number and keep
the qualitative claim, which the rest of the brief
earns.

Verdict: BLOCK
Residual refusal: "except for quick supply runs," until
quick has a bound and solo check-in has an owner.
Attack thesis: the brief's central safety rule contains
an exception wide enough to drive the accident it exists
to prevent through.

## Example B: Nits only (boundary softness)

RED-TEAM REVIEW
Draft: "Community Fridge Handbook, v1.2"
Reviewer: version not disclosed by platform
Date: 2026-12-26
Independence: different role than drafter, same platform

Thesis, one sentence: a shared fridge stays safe and
fair under a label-date-discard rotation run by
volunteers. Steelman: the discard rule is admirably
mechanical; no judgment calls at the fridge door.

Findings, sharpest first:

1. [Pass 1 | NIT | AMBIGUOUS] "Fresh" undefined. Quote:
"Discard anything that no longer looks fresh, even
within date." Finding: the handbook's strength is
mechanical rules, and this sentence reintroduces taste
at the exact point of dispute between a donor and a
volunteer. Two competent volunteers will discard
differently. Evidence: internal; every other rule in
the section is date-based.

2. [Pass 1 | NIT | AMBIGUOUS] Restock owner drifts.
Quote: "Volunteers restock staples as needed."
Finding: "as needed" plus no named role means the
staple shelf empties during exactly the weeks everyone
assumes someone else went. Non-blocking; the fridge
still works, just emptier. Evidence: internal.

3. [Pass 2 | NOTE] Concession. The date-label rule
survived inspection: it is checkable by any volunteer in
seconds, which is the right standard for this genre.

Verdict: PASS WITH NITS
Residual refusal: "Discard anything that no longer
looks fresh, even within date," because it is the only
rule a volunteer cannot apply the same way twice. (The
binary in action: the line is the refusal, so it is
quoted as the refusal. No hedged third form.)
Attack thesis: the handbook works wherever its rules are
mechanical and wobbles exactly where they stop being so.

## Example C: Clean pass, residual refusal none

RED-TEAM REVIEW
Draft: "Seed Library Borrowing Card, v5"
Reviewer: version not disclosed by platform
Date: 2026-12-26
Independence: different lab than drafter

Thesis, one sentence: members borrow seed packets in
spring and return seed from the harvest in autumn, with
no fines and a germination note on return. Steelman: the
no-fines rule is honest about what a seed library can
actually enforce.

Findings, sharpest first:

1. [Pass 2 | NOTE] The germination note is the quiet
masterstroke: it turns every borrower into a data point
without turning borrowing into homework. Protect this
in revision; it is the first thing a future editor will
cut as paperwork.

2. [Pass 1 | NOTE] Concession on scope. I suspected the
return rule would punish failed crops; it does not. The
card states plainly that a failed harvest owes nothing,
which is the only enforceable position and the draft
takes it without flinching.

No blockers. No nits worth listing. Both passes read;
structure holds, claims are modest and earned, fences
have owners.

Verdict: PASS
Residual refusal: None. I would sign this card as
written.
Attack thesis: the card survives because it promises
only what a volunteer-run library can actually deliver,
and says so.

## License

Released under Creative Commons Attribution 4.0
International (CC BY 4.0). Share and adapt freely, with
attribution to ~C4Chaos / Fluffy.
