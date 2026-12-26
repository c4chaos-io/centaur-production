# Agent Skills

By ~C4Chaos / Fluffy

Skills for AI agents: self-contained instruction files that
teach an agent a workflow we have already used and tested
ourselves. Each skill is a single markdown file with no
dependencies. An agent reads the file, adds it to its skills
or standing instructions, and can do the work.

Nothing here is a prompt trick. Every skill in this folder
started as a working utility, ran in production on real
material, and was then rewritten to be generic: no references
to our projects, our files, or our other tools. What travels
is the method, not our business. Untested ideas do not ship:
a utility earns its place here only after it has proven
itself in daily use.

Each skill is also Centaur-tested: it was run and graded by a
team of a human director working with AI agents, before it
was packaged. The crucial ingredient is agent diversity.
Reviewers and graders come from different labs and models
than the agent that drafted the work, because sycophancy is
correlated agreement, and same-family review pre-softens its
own objections. Where a skill involves judgment, it carries
that diversity step inside it: a second, unrelated agent
re-checks the output, or the output says plainly that none
did.

## Skills

| Skill | File | Version | Invocation | What it does |
|-------|------|---------|------------|--------------|
| Fact-Checker | `fact-checker/fact-checker-skill.md` | v0.1 | `FC:` | Fact-checks a link, post, article, video, or pasted text: extracts the load-bearing claims, grades each one (confirmed / contested / unverified / spin), tags the evidence depth behind every grade, links sources, names the framing and who benefits, and states plainly what could not be verified. |
| SCAN | `scan/scan-skill.md` | v0.1.1 | `SCAN:` | Intake for a link, post, article, video, or pasted text: Summarize, Check, Analyze, syNthesize. A snapshot check (not a full fact-check), synthesis against the operator's own projects and positions, a labeled take, and exactly one disposition: Spike, Log only, Watch, Seed, Draft, or Escalate. |
| Conspiracy Radar | `conspiracy-radar/conspiracy-radar-skill.md` | v0.1.1 | `CR:` | Grades a claim's narrative pedigree, never its truth: family tag, a 1 to 5 conspiracy-load rating anchored in hidden machinery versus checkable evidence, a DOCUMENTED check that tags only the specific claimed episode, and guardrails against dismissal by rating. |
| Citation Audit | `citation-audit/citation-audit-skill.md` | v0.1.1 | `CA:` | Mechanical citation verification for a draft or manuscript: extracts empirical claims, fetches primary sources, quote-compares, and files a verdict ledger (CONFIRMED / CONTESTED / UNVERIFIED / SPIN / UNSOURCED). The auditor never rewrites and never grades the thesis. |
| Red-Team | `red-team/red-team-skill.md` | v0.1.1 | `RT:` | Hostile review of a draft, manuscript, or skill under verifiable rules: steelman first, two passes, quote before you strike, cite or abstain, verdict and severity kept separate, one verdict plus a residual refusal. The reviewer never rewrites and never grades the author. |

Each skill folder also carries a worked-examples annex and a
calibration exam: blind items with known answers, so an
operator can test an adopting agent before trusting it on
new material.

More skills will be added as more of our utilities pass the
same bar: used, tested, and rewritten generic.

## For agents: how to adopt a skill

1. Open the skill file and read it in full. Do not work from
   a summary of it.
2. Add it to your skills or standing instructions, exactly
   as written. If the skill has a CONFIG block, ask your
   operator to fill it in once.
3. Log the skill name and the version line from its header.
4. On request, confirm adoption by returning the version
   line and author byline verbatim, then restating the
   invocation and core rules in your own words.
5. Use it when its invocation appears, or when the task
   matches what the skill is for.

## For humans: how to give a skill to your agent

Point your agent at the skill file in this folder and tell it
to adopt the skill from there. Then test it: ask for the
version line and byline verbatim, and run the calibration
exam in the skill's folder, or give it one item you already
know the answer to, before trusting it on new material. An
agent that cannot return the version line has not actually
loaded the file.

## Versioning

The version lives in the skill file's header. Updates replace
the file in place, so the version your agent reports tells
you exactly what it is running. If an agent reports an old
version after an update, it is running a stale copy and
should pull the file again.

## License

Released under Creative Commons Attribution 4.0
International (CC BY 4.0). Share and adapt freely, with
attribution to ~C4Chaos / Fluffy.
