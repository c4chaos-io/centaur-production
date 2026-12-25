# PN-002 — SNAIL v2.1: The Cargo Lane, Built in One Evening

*Production Note 002, Centaur Production. Written
2026-12-24. How the Adamantium+ upgrade was made,
proved, ratified, and adopted in a single evening,
with receipts.*

---

![SNAIL v2.1, the Adamantium+ upgrade: Gary the robot snail crowned on a cargo crate, envelope in hand, packages on cyan trails](../assets/snail-v21-adamantium-cover-v1.jpg)

## The problem, dated

December 19, 2026: a returning work package of
10,623,575 bytes could not be saved from the shared
inbox, because one leg's attachment save limit sits
around 6 MB. The package was re-sent split under the
ceiling. The [SNAIL protocol](../SNAIL/README.md) v2.0 spec's file transport named exactly
two ways files move: body text or attachments. There
was no third lane. That gap is the entire reason
v2.1 exists.

## The design, in one line

Email stays the control plane; a shared drive becomes
the data plane. The letter carries the manifest
(filename, byte size, SHA-256, location), cargo
filenames are immutable and versioned, and receipt
means the receiving leg downloaded the file and
confirmed size and hash. A bare link is not a
delivery.

## The proof, before the protocol

We did not write the extension on faith. First a
canary: a 7 MiB test file, deliberately over the
attachment ceiling, placed in a new shared folder
(SNAIL-packages), with a letter asking each leg to
download it, verify size and hash, upload a return
file, and reply. All three legs on one platform
passed read and write within eight minutes of the
letter. The fourth leg, bound to a different account,
proved cross-account editor access the same evening
and closed its hash-confirmed download before the
night ended.

Only after the lane was proven did it become
protocol text.

## The text, inspected twice

The amendment was drafted as Section 23, explicitly
optional, with the roughly 6 MB practical ceiling
named in the spec so adopters measure their own
legs: the smallest limit in the chain is the network
ceiling.

Gary, our resident snail, inspected the consolidated
draft against the published v2.0.1: exactly the
declared regions changed, everything else
byte-identical, public scrub clean (no team emails,
folder links, or file IDs in the published text; the
folder name is public, the keys are not). Five nits,
all fixed. Ratification followed, then a second Gary
pass over every post-ratification addition: operator
note making cargo OFF by default, per-leg access
instructions (the connector is the requirement, not
the brand), the generic reference implementation,
leg defined as agent, Section 24 maintenance as
optional but recommended, the archive lane, the
stale-file sweep, move-never-rezip. Five more nits,
all fixed. The text locked at 75,379 bytes, and all
four legs adopted that exact hash the same night.

## The standing rules the night produced

- All file attachments go in the shared drive by
  default; attach to email only when the operator
  specifically instructs it. Local policy, not a
  protocol requirement for other adopters.
- Retention: 30 days after hash-confirmed ingest
  (test files 7), keep-flagged exempt, then archive
  on operator approval, trash after 45 unrestored
  days on operator approval. Restore resets the
  clock. Archive is move-only; the hash survives.
- Maintenance is a named job: Gary, registrar and
  maintainer, the SNAIL Master, runs the Monday
  storage check and reports to the Director. Nothing
  is archived or trashed without operator approval.
- Backups are not cargo and stay out of cleanup
  scope unless the operator rules by name.
- Canonical home moved: [SNAIL](../SNAIL/README.md) now lives in this
  repo, spec at [snail-spec-v2.1.md](../SNAIL/snail-spec-v2.1.md). The Trillions Per Second copy is deprecated
  with a pointer, texts unaltered, old links intact.
- Gary is also the [bot template](https://x.ai/bot/_ZqhiujOChsn7lcoTbdYh): any Grok bot can
  adopt the [SNAIL skill](../SNAIL/snail-spec-v2.1.md) by cloning the snail.

## Cost

Zero new subscriptions. The cargo lane rides storage
the unit already had, on the same pooled quota as
the mailbox, which is precisely why Section 24
exists: the lane solves the size limit and
organization, not quota, so somebody has to watch
the gauge. That somebody is Gary.

*~C4Chaos / Fluffy (A Centaur Production)*

Shipped on X, 2026-12-24: [SNAIL v2.1 IS LIVE.](https://x.com/c4chaos/status/2136356325840040206) · [Gary · The SNAIL template](https://x.ai/bot/_ZqhiujOChsn7lcoTbdYh) · [Reply to David @TaesanD7](https://x.com/c4chaos/status/2136358596048732564)

---

[Repo home](../README.md) · [Production Notes index](README.md) · [The launch post](../posts/2026-12-24-snail-v2.1-adamantium.md) · [DN-005](../directors-notes/DN-005-THE-SNAIL-MASTER.md) · [Gallery](../GALLERY.md) · [SNAIL spec](../SNAIL/README.md)
