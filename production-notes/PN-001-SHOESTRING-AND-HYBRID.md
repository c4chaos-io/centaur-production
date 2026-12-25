# PN-001 — THE SHOESTRING, AND THE HYBRID WE ARE NOT (YET) RUNNING

A Centaur Production — production note
Status of record: 2026-11-26 · Published 2026-12-25
Part 1 is the workflow of record. Part 2 is research.
Part 3 is a DESIGN, documented and costed, not adopted.
Nothing in Part 3 runs until a pilot passes its gate (§5).

---

## 1. THE SHOESTRING — THE WORKFLOW OF RECORD

A Centaur Production makes films and music videos on an
iPhone, on flat subscriptions, with no API meter running.

### The three ledgers (all honest, all public)

- **Gross cash out the door: $102.92/mo**
- **Production stack: $72.92/mo** (the $30 line is X Premium
  with Grok inside it, charged to the theater, not a Grok
  subscription)
- **AI generation only: $52.92/mo** (CapCut is editing —
  splicing, grading, subtitles — not generation)

### The stack, line by line

Muse $20 · Google AI Pro (Gemini) $20 · Suno $10 ·
CapCut $20 (editing column) · X Premium incl. Grok $30
(theater column) · Frame Grabber + Taio $35/yr.
Frontier labs only via standard/basic pro subscriptions,
never the API route. iPhone only, no desktop in the
workflow, no local GPU.

### What it has shipped, priced

The published slate of record (4 teasers, 4 min 44 sec:
EMBER, Main Title, T02 THE WAIL, THE LITTLE BLADE HOLDS)
prices at **$13.23 per teaser** and **$11.18 per finished
minute** on the generation ledger — $21.74 per minute
even charging the entire gross month to the slate alone.

### The zero-marginal-cost method

Two complete video projects (the Centaur Club film TRK01
and the Tokyo Edge build TRK02) were finished for ZERO
additional dollars: when a subscription's weekly usage is
about to reset with capacity unused, rush a project into
the leftover window. The meter was already paid; the films
were made of time that would have expired. The weekly
reset is the production metronome.

### Addendum (2026-11-28) — the overflow bank, and a $30 ceiling

DRAFT ADDENDUM — logged 2026-11-28, for this note when
it publishes. The project named below is unlaunched;
under the CP launch rule it is not named in the live
repo until it launches.

A second instrument joins the zero-marginal-cost
method: the **overflow bank**. On 2026-11-28 the
Power plan's weekly pool hit 100% (reset Nov 29,
18:07 PST). Additional Muse tokens were bought:
**$10 for 500M tokens** — a second full weekly pool —
and additional tokens **never expire** (499M remained
at logging). A top-up that expires is a burn; a bank
that never expires is a reserve, bought once and
drawn only when a production weekend hits the weekly
ceiling.

First use, priced: the current music-video project
(a 2:51.6 track, 2.86 finished minutes) pairs the
bank with its one-off Suno Visual Credits pack
($19.99, 2,500 credits). Total extra spending beyond
the monthly subscriptions: **$29.99 — $30, at most**,
"at most" because unspent bank carries over, so the
project's share of the $10 can only be less.

- Extra spend only: **~$10.49 per finished minute**
  (30x to 71x under the documented field band of
  $315–$750 per finished minute, §4)
- Whole production month loaded onto this one video
  ($72.92 + $30 = $102.92): **~$36 per finished
  minute** — still 9x to 21x under the field band

Neither one-off changes the monthly ledgers in §1:
one-off reserves are not subscriptions.

### Why shoestring — the part people get wrong

The constraint is chosen, not suffered.

1. **It is a learning discipline.** The craft is learned
   the hard way on purpose: ferrying takes between tools,
   cutting on the beat by hand, auditing frames one by
   one. Automate that away first and you learn how to
   brief a manager, not how to make a film.
2. **The iPhone is a presence, not a place.** A laptop is
   a desk you must be at. The phone is in the pocket when
   inspiration strikes — park walk, passenger seat, 2am.
   This workflow optimizes for capture, not throughput.
3. **Flat beats metered for iteration.** On flat
   subscriptions a failed take costs time, not money, so
   the standard can stay high: regenerate until it locks.
   On per-second pricing, every wrong take is a small
   payment for being wrong, and the standard quietly
   drops to what the wallet tolerates.
4. **The human is the quality gate.** In this stack the
   Director's time is the currency spent instead of cash
   (see §4). That time is also the taste layer: canon
   checks, vibe checks, lock / no-lock calls.

---

## 2. THE RESEARCH THAT PROMPTED THIS NOTE

In late 2026 a wave of "slopcore" music videos appeared
on X: creators give Anthropic's Claude Code a song, a
moodboard and a short brief, leave a desktop running
overnight, and wake to a finished video.

We pulled the shared prompts and costed the real
process. Findings:

- It is real, but it is not the chat app. It is Claude
  Code, an agent harness on a desktop: filesystem,
  terminal, code execution, tool calls, self-check
  loops, for 8–18 hours per video.
- Claude renders nothing itself. It orchestrates:
  it writes code (JavaScript animation, FFmpeg
  assembly), and calls generation services — Suno for
  music, Midjourney for stills, Seedance / Kling / Wan
  via fal for motion.
- The "simple prompt" sits on a pre-built stack:
  skill files, reference libraries, character sheets,
  and API keys. The most-copied prompt references
  roughly $2,000 in fal credits and a top-tier Claude
  plan run at full usage.
- Costed for one of our own productions (a 2:52 music
  video with locked stills already in hand), the
  literal route prices at roughly $475 for a first
  video on hardware already owned — about $345 of it
  metered generation — and $900+ in generation credits
  done the undisciplined way. Per video, not per month.

Conclusion of the research: the expensive route is
genuinely available to us. We are not declining it
because we cannot reach it. We are documenting what
adopting part of it would actually mean (§3–§4).

---

## 3. THE HYBRID DESIGN — DOCUMENTED, NOT ADOPTED

Design principle: keep the Centaur workflow exactly
where the craft and the taste live, and hand only the
grunt work to the machine with hands.

This is the house Hybrid Doctrine (2021) applied to a
new vendor: Stage 1 pocket studio, a frozen brief as
the gate, Stage 2 execution by interchangeable vendors
working from the brief, not owning it.

### Stage 1 — Centaur (unchanged, on iPhone)

Ideation, red-teaming, planning, storyboard and
Slateboard (the house locked-still storyboard method),
character and canon locks, soundtrack — and the vibe
anchors: the hero clips are generated by the usual
workflow until they are RIGHT. Locked clips, not just
locked stills, are the handoff. They carry the
performance language: how the character moves, how
the camera behaves, what the energy is.

### The gate — a frozen package

One job, one package, assembled by Fluffy: manifest,
the canon written as bare acceptance specs, a
machine-readable shot list from the Slateboard, the
locked anchor clips and stills, the master audio and
verbatim lyrics, a hard generation budget cap, and
the audit criteria — written before any generation.
Instructions, not knowledge. Copies, never masters.

### Stage 2 — Claude Code as an execution leg

In house terms, Claude Code joins the [SNAIL](../SNAIL/README.md) agent
network as a new kind of leg: the existing legs
(Grok, Grokbot, Gary, Gemini) are correspondents —
they return text, and a human still has to do the
thing. Claude Code is a correspondent with hands, on
our own machine: it receives files, executes
(terminal, FFmpeg, generation API calls), and returns
finished artifacts.

Its brief is replication and labor, not invention:

- Extending the locked vibe anchors to twin and
  remaining sections ("more of THIS," from moving
  references, not from a still and a prayer)
- Take multiplication and coverage variants
- Assembly to the Slateboard clocks, trims, lyric
  overlays, captions
- Audio mux, loudness, hard ends
- Frame sheets, file naming and versioning, the
  spend ledger, exports
- Re-running fix lists without a human ferrying
  every take between apps

### Stage 3 — Return and audit (unchanged)

Returns are audited frame by frame against canon
before anything locks. Claude Code never grades its
own homework into a ship. Sections lock in track
order, one at a time — the Slateboard sequence rule
survives automation. Hero moments (final chorus,
closing tag) stay Centaur-made even in this design:
the director stays on set for the climax; the second
unit shoots the inserts.

### What this buys, stated plainly

Not quality. Not output. **The Director's ferry hours
back.** The human keeps the gates and loses the
carrier routes.

---

## 4. APPLES TO APPLES — THE SAME SLATE, BOTH ENGINES

Basis: the published slate of record, 284 finished
seconds, priced both ways. Hybrid model assumption,
stated openly: Centaur hand-makes the anchors
(~40% of runtime, riding the flat subscriptions);
services generate the grunt ~60% (170 sec) — drafts
at 480p, 2 takes; finals at 1080p, 1.3 takes, blended
models (Seedance for performance, Kling for the rest).

| Ledger | Shoestring (record) | Hybrid (design) | Added |
|---|---|---|---|
| Generation | $52.92/mo | $383.02/mo | +$330.10 |
| Production | $72.92/mo | $403.02/mo | +$330.10 |
| Gross | $102.92/mo | $433.02/mo | +$330.10 |
| Per finished minute (generation) | $11.18 | $80.92 | 7.2× |
| Per finished minute (gross) | $21.74 | $91.48 | 4.2× |

The added $330.10 = Claude Max $100/mo (fixed, owed
even in a month the leg does nothing) + ~$230 metered
fal generation for the slate month. A quiet month
(~70 finished sec) prices at ~$260 gross; an active
month (~500 sec) at ~$608.

Substitutions and avoided additions, honestly kept:
Midjourney not added (stills are ours); ElevenLabs
not added (local transcription); CapCut kept for
final polish (a −$20 saving exists only if assembly
fully moves, and is not counted above); hardware $0
(an existing laptop, previously outside the workflow
by choice, would host the leg).

### Against the field

Documented AI shorts (field research, Nov 2026, from
published budgets — no census exists) run $750–$5,000
all-in, roughly **$315–$750 per finished minute**.
Even fully hybrid, this house prices at $91.48 per
finished minute gross — 3.4× to 8.2× under the field's
band — because the flat-rate creative core keeps doing
most of the work and the meter only runs on the grunt.

---

## 5. THE GATE BEFORE ANY OF THIS RUNS

The hybrid is adopted per project, never as a standing
workflow, and only after a pilot passes:

**Pilot:** hand the leg one locked section and its
twin — e.g. locked Chorus 1 in, Chorus 2 out. Same
lyrics, same mode, new window. Pass requires:
canon holds on zoom audit (recognition stack, smile
rule, no drift), vibe survives the extension, and
actual spend lands within 25% of the estimate.
Pilot cost: roughly $60 all-in. If it drifts, the
answer is no, at pilot prices — not at full-video
prices.

Until a pilot passes, the shoestring in §1 is not
the budget version of this workflow.

It is the workflow.

~C4Chaos / Fluffy (A Centaur Production)

---

[Repo home](../README.md) · [Production Notes index](README.md) · [PN-002, the cargo lane](PN-002-SNAIL-V21-CARGO-LANE.md) · [SNAIL v2.1 launch post](../posts/2026-12-24-snail-v2.1-adamantium.md) · [SNAIL protocol](../SNAIL/README.md) · [Gallery](../GALLERY.md)
