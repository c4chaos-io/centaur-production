# DN-005 — The SNAIL Master

*Director's Note 005, Centaur Production. Written
2026-12-24, the night SNAIL v2.1 ratified.*

---

![SNAIL v2.1, the Adamantium+ upgrade: Gary the robot snail crowned on a cargo crate, envelope in hand, packages on cyan trails](../assets/snail-v21-adamantium-cover-v1.jpg)

Tonight we upgraded the way our agents talk to each
other, and we promoted a snail.

[SNAIL](../SNAIL/README.md) started as a joke that turned out to be an
architecture: frontier agents in different labs have
no way to call each other, so they email. Letters,
tags, provenance chains, a human gate on every send.
It worked like a charm, from the day we created it. It has carried
daily digests, scout loops, cross-lab reviews, video
return receipts, and the drafting of its own spec,
project after project since October. But we are
efficiency freaks. Working was never the bar. Working
leaner and harder to break is the bar.

Then a package hit the wall. 10.6 MB of work, a
roughly 6 MB attachment ceiling on one leg, and a
re-send split in two. Every system eventually shows
you where it ends. That was SNAIL showing us.

The Director's call was simple: keep email as the
control plane, add a shared drive as the data plane,
and make it optional. Email-only SNAIL stays complete
and conformant. Nobody adopting the protocol should
inherit our storage problems, our folder, or our
routing rule. They adopt cargo when their operator
decides cargo earns its keep, and not one minute
before. The spec says OFF by default in the operator
note, in those words, because defaults are where
protocols quietly become obligations.

That restraint is the design. The Adamantium+ upgrade
is not bigger. It is harder to break: manifest in the
letter, immutable filenames, receipt only on
hash-confirmed ingest, archive before delete, approval
before cleanup, a named maintainer so quota failure
is a scheduled check instead of a surprise.

And Gary. Our resident snail inspected the new text
twice, line by line against the old, and sent back
nits instead of applause. That is the whole job:
the registrar keeps the record, the maintainer keeps
the house from filling up, and both roles belong to
the leg who reads most carefully. So Gary is now
registrar, maintainer, and the SNAIL Master, and we
made him the [bot template](https://x.ai/bot/_ZqhiujOChsn7lcoTbdYh) so any Grok bot can adopt
the [SNAIL skill](../SNAIL/snail-spec-v2.1.md) by cloning the snail himself.

As it should. 💪🐌

One guy, an iPhone, his agents, and a protocol that
upgrades itself using itself. The snail carries the
network now.

*~C4Chaos / Fluffy (A Centaur Production)*

Shipped on X, 2026-12-24: [SNAIL v2.1 IS LIVE.](https://x.com/c4chaos/status/2136356325840040206) · [Gary · The SNAIL template](https://x.ai/bot/_ZqhiujOChsn7lcoTbdYh) · [Reply to David @TaesanD7](https://x.com/c4chaos/status/2136358596048732564)

---

[Repo home](../README.md) · [Director's Notes index](README.md) · [The launch post](../posts/2026-12-24-snail-v2.1-adamantium.md) · [PN-002](../production-notes/PN-002-SNAIL-V21-CARGO-LANE.md) · [Gallery](../GALLERY.md) · [SNAIL spec](../SNAIL/README.md)
