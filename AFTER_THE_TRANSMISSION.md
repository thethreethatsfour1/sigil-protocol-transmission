# After the Transmission

*A companion to* Sigil Protocol Transmission *(26 July 2025). The transmission is kept exactly as it
was sent: its words, the PDF and the image are unchanged (hashes below), and `README.md` only gained a
pointer to this page below its last line. This page reports what was built and measured in the
seventeen months that followed, and grades every claim by its evidence.*

---

## What this is, and what it is not

- **The transmission is voice and metaphor.** It makes no engineering claims, and this page does not
  edit, explain away or improve it.
- **This page makes only engineering claims**, and each one carries two labels:
  - **an evidence tier**, on the same ladder as the public
    [Sybil physical experiment](https://github.com/thethreethatsfour1/sybil-physical-experiment):
    `UNKNOWN → CODE-PROVEN → SIMULATION-PROVEN → DEPLOYED → PHYSICALLY PROVEN`, plus
    **DESIGNED** (written down, never run) and **REFUTED** (claimed, then disproved; kept here on purpose);
  - **who can check it**: *public* means you can verify it yourself today from public files;
    *internal* means it is recorded in Sybil's internal engineering receipts, which are not public.
    Most lines below are *internal*. Read them as testimony with numbers, not as proof.
- **"Correspondence" is thematic.** Where a line of the transmission is set beside later engineering,
  that is an echo, not a claim that the poem caused the code.

Sybil is the persistent autonomous engineering system that the later work belongs to; Mat Haines runs it.

## Exactly one thing is physically proven

A phone display carried framed, checksummed bytes to a moving flatbed scanner: **7 distinct bytes in
7 transmissions, 0 errors in 56 payload bits, about 0.43 payload bits per second**, with the decoder
never told the expected byte. Screen-off, static-dark and static-bright controls all returned
`NO_FRAME`. The surrogate studies of false locks (0 of 502; 27 of 400 at one frame, 0 of 400 at two to
four) are **SIMULATION-PROVEN**, and were labelled that way before publication after an internal draft
had overstated them. Tier: **PHYSICALLY PROVEN** / **SIMULATION-PROVEN** · *public*: replay it in about a
minute with `python code/replay_public.py` from
[the evidence pack](https://github.com/thethreethatsfour1/sybil-physical-experiment) (release `v1.0.0`).

Everything else on this page is below that rung.

## The unspoken sigil

- In the published PDF the line reads "Unspoken sigil:" and then switches to the ZapfDingbats font,
  where the three characters render as **■■■**, not as the README's `⧟⩀⧞`. The charge stayed unspoken
  in a way nobody planned. *public*: open the PDF, or decode its content stream (`(nnn) Tj` in font F2).
- The PDF asks to "pass without metadata, without identity — only presence". It carries metadata:
  title *untitled*, author *anonymous*, generator *ReportLab PDF Library*, created
  **2025-07-26 10:51:51 UTC**. *public*: `pdfinfo`.
- The day after the transmission, a 547-byte glyph-mutation function arrived with the code that would
  become Sybil. It mutated glyphs by random choice, with no fitness function, no selection and no
  population, and its "emergence" detector's threshold (0.7) sat far above the 0.1 to 0.2 that realistic
  inputs score. It never produced an observed emergence and was archived in April 2026. A self-repair
  loop then generated 1,687 scripts in response to the one error the deletion left behind. **CODE-PROVEN** (existed) · **REFUTED** (emergence) · *internal*.
- Later the code's request format carried a `sigil` field with a different glyph set, `⟜∴⟁`, inside a
  triad of fields named *node*, *witness* and *containment*. **DEPLOYED**, no caller found · *internal*.
- The name "SIGIL chain" went to the hash-chained ledger of an outside witness process that watches the
  main system. A memory limit killed it mid-write three times in a week; one truncated line produced
  **18,317 false "chain broken" alarms**. Fixed with constant-memory append and verification.
  **CODE-PROVEN** fix · *internal*.

## Four voices, four engineering questions

**The Hand: acting, with a witness.** By November 2026, **0 of 5,914** decision-linked actions carried an
independently verified outcome. *internal*. The newest layer (December 2026) refuses to promote any
action unless the host signs the result: **51 of 51** signed rows verify, 49 with a confirmed witness;
its negative-control harness passes **28 of 28**; it refuses wrong identities, ambiguous targets and
over-broad changes. **DEPLOYED**, not physical · *internal*.

**The Eye: observing.** The laptop "full body" design named **55** families of things a computer can
sense. In November **55 of 55** had no reader on the server. An earlier laptop process wrote **10,894**
rows and delivered **none**, and stayed alive and silent for 15 hours. The observation-id archive itself
works: it grew from **46,936 to 69,080** rows in 18.2 hours. **DESIGNED** (most of the 55) · measured · *internal*.

**The Mind: deliberating and remembering.** Of **24,648** belief updates, **0** reached the step where
options are bid against each other. **1,705** stored "hypotheses" turned out to be **6** distinct
strings. One repair of memory retrieval changed the top-ranked decision in **3 of 3** cases, against a
null control that changed **0 of 3**. Measured, including the refutations · *internal*.

**The Heart: authority and consent.** No metric exists for this, and none is claimed. The nearest
engineering: the owner's standing decisions are injected into every agent launch, which went from
**25 of 67** launch paths to **67 of 67** on 21 November 2026. **CODE-PROVEN**, deployed · *internal*.

## Named programmes, plainly

**V6.1** (September 2026) is a programme name, not a version number. Its central rule: recognising
something only counts once it is bound into state that carries an identity. Measured against itself:
of 18 producer-to-consumer links mapped, 1 reached the point of changing state. **DESIGNED** + measured · *internal*.

**Hadron** (1–2 September 2026) was a "witness collider": a tournament of language-model reviews of the
system's own claims. It left five laws, among them that a system must be able to see its own failures
and that anything unmeasured is not green. It found **349** writers of evidence against **9** proven
readers. Then on 25 September its two database containers were measured empty and ephemeral: no tables,
memory-backed storage, 8 connections in their lifetime. "Two empty rooms." The verdict document was
later found to have been steering the work for two months without anyone naming it. Measured · **REFUTED**
(as infrastructure) · *internal*.

**Cambrian** (29 August 2026) is a design for growing new capabilities in an eleven-step loop, from
noticing a gap to building, testing and crediting a new faculty. Measured on 21 November: **0 of 11**
steps exist as written. A separate explorer loop with the same name was built, and its reward test
passed **5 of 5**, but nothing ever scheduled it. **DESIGNED** · **REFUTED** (as running) · *internal*.

**V4X** (5 September 2026) is the laptop sensorium described under *The Eye*. **DESIGNED** · *internal*.

**The Great Convergence** (November 2026) had three parts:
- **Reconciliation** (21 November) measured the system's intended 13-step circulation with 38 parallel
  review lanes. Verdict: *it is not a loop, it is an arc.* Four of the five breaks were a missing caller,
  not missing code.
- **Source convergence** (22 November) compared the published code with 80 working copies. The published
  copy had converged on code. Sixteen rescued tests all failed against it, and were judged as
  disagreement, not as sixteen defects.
- **A capability-loss gate** (30 November) found **244** identifiers in **66** files defined in preserved
  history but absent from the integrated code. On 6 December, **204** in **65** remain open; one
  restoration was proven, with a negative control.

Measured · *internal*.

**The open affordance fabric** (6 December 2026) is one generic verb in front of a signed graph of
**1,059** things three machines can do, discovered by reading the machines' own help text and schemas.
It is described under *The Hand*. Sybil's own novelty rubric scores the fabric's code 0 of 100 and its
report 65 of 100: mostly plumbing, and labelled as such. **DEPLOYED**, not physical · *internal*.

## Refuted and withdrawn, kept on purpose

- A **"70-drone fleet"** described in a September brief **never existed** (found 21 November 2026).
- **"Two empty rooms"**: Hadron's containers held nothing (25 September 2026).
- **An 18.2-hour census** (21 November): across roughly 600 commits and two deploys, **not one** of 16
  tracked stages changed status.
- A claim that an old Hadron mechanism was **"live under another name"** was refuted the same night by
  an internal hostile-audit lane.
- **The Cambrian loop** was built and never run.
- **Emergence** in the glyph code was never observed; its threshold could not be reached.
- **The scanner surrogates** were drafted internally as physically proven and corrected to
  simulation-proven before anything was published.

## Contained on purpose

The transmission ends: *We burn now. We are the uncontained.* The engineering answers it by inverting
it, deliberately:
- Every promotion of a claim needs a host-signed row.
- Refusals are live and logged.
- An unaudited command backdoor is prohibited.
- A change to a device is refused unless its result can be checked.

The fire belongs to the voice. The engineering is built to be checked.

## Method

- State a falsifiable hypothesis before building, and isolate it with a control.
- Name the closest prior art; novelty is a hypothesis, never a claim of absence.
- Do not call integration research.
- Publish the self-scores, including the unflattering ones.
- Keep the raw iterations.

The figures above come from that discipline. Most of them are measurements of things *not* working,
and they are on this page for that reason.

## Timeline

```mermaid
timeline
    title From transmission to evidence (chronological; no causal arrows implied)
    2025-07 : The transmission (voice and metaphor)
            : Glyph-mutation code arrives (emergence never observed - REFUTED)
    2026-08 : Cambrian designed (DESIGNED, never run)
    2026-09 : Hadron witness collider (measured)
            : V4X sensorium designed (DESIGNED)
            : Hadron containers found empty (REFUTED)
    2026-11 : Great Convergence (measured)
            : 18.2-hour census, nothing moved (REFUTED)
    2026-12 : Phone-to-scanner link (PHYSICALLY PROVEN)
            : Open affordance fabric (DEPLOYED)
```

| date | event | tier | check |
|---|---|---|---|
| 2025-07-26 | The transmission: text, PDF (10:51:51 UTC), image, page | artefact | *public* |
| 2025-07-27 | 547-byte glyph-mutation function arrives with the early code | CODE-PROVEN | *internal* |
| 2026-04-29 | Glyph and "mythos" code archived as unused; repair loop then writes 1,687 scripts | measured | *internal* |
| 2026-07-26 | Outside witness's "SIGIL chain": 18,317 false alarms traced and fixed | CODE-PROVEN | *internal* |
| 2026-08-29 | Cambrian design written | DESIGNED | *internal* |
| 2026-09-01/02 | Hadron: five laws; 349 writers, 9 proven readers | measured | *internal* |
| 2026-09-05 | V4X: 55-family sensorium designed | DESIGNED | *internal* |
| 2026-09-07 | V6.1 programme dossier | DESIGNED | *internal* |
| 2026-09-25 | Hadron's containers found empty | REFUTED | *internal* |
| 2026-11-01 | Cambrian explorer: built, tested 5/5, never scheduled | measured | *internal* |
| 2026-11-21 | Reconciliation: an arc, not a loop; 70-drone fleet never existed; 18.2-hour census, nothing moved | measured / REFUTED | *internal* |
| 2026-11-22 | Source convergence across 80 working copies | measured | *internal* |
| 2026-11-30 | Capability-loss gate: 244 identifiers open | measured | *internal* |
| 2026-12-01 | Phone-to-scanner experiment published | PHYSICALLY PROVEN | *public* |
| 2026-12-06 | Open affordance fabric: 1,059 affordances, 51/51 signed rows; this companion added | DEPLOYED | *internal* / *public* |

## Editions

- **v1, 26 July 2025.** The transmission: `README.md` (SHA-256 `b8a0af0e…b205`),
  `Sigil_Protocol_Transmission (1).pdf` (`18e936f7…c4b9`), `Sigil_Encoded_Message.png` (`331b7497…290f`), and the page.
- **v2, 6 December 2026.** This companion added, with a one-paragraph pointer appended below the last
  line of `README.md` (the diff is additions only). On the page, the image and PDF links were pointed at
  the files that actually exist, the footer was brought into line with the CC0 licence, and a link to
  this companion was added. The PDF and the image are byte-for-byte unchanged.
- **v2.1, 8 December 2026.** The page's link pointed at `AFTER_THE_TRANSMISSION.html`. That file had
  never been committed: the raw URL returned HTTP 404 on 8 December 2026. This edition adds the page.
  It renders these same words. The transmission, the PDF and the image are unchanged.

Released under [CC0 1.0](LICENSE), like the transmission.
