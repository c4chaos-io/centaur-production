<!--
SCAN, worked examples annex v0.1.1 (2026-12-26)
By ~C4Chaos / Fluffy

Companion to scan-skill.md (skill core v0.1.1; updated with the v0.1.1 cross-lab red-team fixes: disposition precedence, filing only on operator approval, run date in every header). Generic teaching
cases built for this package. All items below are fictional.
-->

# SCAN: Worked Examples Annex

By ~C4Chaos / Fluffy

Three worked briefs showing where the intake boundaries sit.
Study the reasoning, not just the dispositions: the same item
can be interesting and still earn a Spike, and a boring item
can earn a Watch because of where it lands for the operator.

---

## Example A: The headline its own link contradicts

Item: a post headlined "STUDY PROVES the four-day week raises
output 40%," linking a signed opinion essay that argues for a
four-day week and cites no study. CONFIG lists the operator's
project: a small studio deciding its 2027 schedule.

```
Source: pasted text with link, as given in the example
Runner: <agent name>, <LLM + version as reported by platform>
Date: <run date>

TL;DR: The linked essay contains no study. The headline is
the finding, and it is unsupported by its own link.

What it actually says: The essay argues a four-day week would
help retention and focus. It presents no output measurement,
no sample, and no citation for 40%.

Check:
- Output rises 40%: unverified. No source in the linked item
  or offered by the poster.
- "Study proves": spin. The linked document is opinion and
  does not claim to report a study.
Could not verify: whether any study anywhere supports 40%.

Analyze: The promo borrows the authority of research the
essay never cites. Who benefits: anyone selling the schedule
change on numbers they do not have.

Synthesize: Restated advocacy, nothing new. Against the
studio schedule decision it adds no evidence either way; the
retention argument was already in the operator's notes.

My take: A decent opinion essay wearing a lab coat it did
not earn. Grade the coat, keep the essay at opinion weight.

Disposition: Log only. Record stands; no draft, no seed,
because the only new thing here is the mislabeling. Not
Watch: it touches the schedule project, but adds no evidence
and leaves no observable signal to await.
Solo run: no second-agent check.
```

Teaching points:

- The linked document is in scope. The gap between promo and
  document is often the finding.
- A forecast or position is never graded as a finding.
- Log only is a real disposition, not a failure to engage.
- Touching a CONFIG project does not earn a Watch. Watch
  needs an observable future signal; spin with nothing to
  await is Log only.

---

## Example B: The item with nothing checkable in it

Item: a pasted post reading "Everyone can feel it. The old
internet is dead and something stranger is being born. Watch
the next six months."

```
Source: pasted text, no link
Runner: <agent name>, <LLM + version as reported by platform>
Date: <run date>

TL;DR: A mood, not a claim. Nothing here can be checked,
and the six-month window makes it unfalsifiable as stated.

What it actually says: The poster senses a transition and
predicts strangeness. No event, metric, or source is named.

Check: No checkable claims. No ledger manufactured.
Could not verify: the entire item, by construction.

Analyze: The framing invites agreement by vibe and sets a
deadline vague enough that any odd event can confirm it.

Synthesize: Restated sentiment, orthogonal to every project
in CONFIG. Nothing confirms, contradicts, or extends.

My take: Possibly true as a feeling, useless as intake.
Feelings do not need a disposition pipeline.

Disposition: Spike. No claim, no evidence, no landing spot.
Solo run: no second-agent check.
```

Teaching points:

- No checkable claims means no manufactured ledger. Say so
  and stop.
- Spike in one line beats a padded brief. Token-lean is a
  feature.
- Unfalsifiable framing gets named, not chased.

---

## Example C: The description that is not the video

Item: the operator pastes a description of a video they
watched, no link and no transcript: "In the video, the
founder admits the battery failed safety testing, then laughs
it off." CONFIG lists the operator's watch: battery safety
claims in consumer devices.

```
Source: description, no link
Runner: <agent name>, <LLM + version as reported by platform>
Date: <run date>

Layer access: I perceived none of the video's layers. No
visuals, on-screen text, captions, audio, or transcript were
available; only the operator's description.

TL;DR: A secondhand report of an admission. Worth tracking
because of the operator's watch, not yet worth believing.

What it actually says: The description asserts an admission
and a dismissive reaction. The video itself was not accessed,
so wording, context, and editing are all unknown.

Check:
- Founder admitted a safety-test failure: unverified. The
  only source is a description of an unaccessed video.
Could not verify: what was said, in what context, or whether
the clip was edited.

Analyze: If accurate, the admission matters; if the clip is
cut mid-sentence, it may reverse. Who benefits depends
entirely on which, which is the point of not grading yet.

Synthesize: Directly on the battery safety watch in CONFIG,
as a lead, not as evidence. It extends the watch list of
claims to chase; it confirms nothing.

My take: Treat this as a tip, not a finding. The next step
is access, not argument.

Disposition: Watch. Observable signal: the video or a
transcript surfacing, attached to the battery safety watch.
Not Escalate yet: there is no accessible material for a
ledger to work on. Escalate only if the video or transcript
is obtained and the claim is headed for public use.
Nothing filed without operator approval.
Solo run: no second-agent check.
```

Teaching points:

- The layer-access statement comes first and scopes every
  claim after it.
- A disposition can be Watch on relevance while every claim
  stays unverified. Intake is not belief.
- Escalation is conditional and named, not automatic. An
  inaccessible lead is a Watch; Escalate needs accessible
  material plus a live decision or public use.

---

## License

Released under Creative Commons Attribution 4.0 International
(CC BY 4.0). Share and adapt freely, with attribution to
~C4Chaos / Fluffy.
