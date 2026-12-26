# Alga — a verified research and analysis engine

**Most AI systems answer. This one is designed to answer, prove the answer against its sources,
and say "I don't know" when it cannot — and to reproduce any finding, identically, years
later.**

This repository is not code. It is the **decision record of a design program**: seven research
phases, fifty-three research documents, seven adversarial architecture reviews, nine
throwaway technical experiments, and a single governing document that holds every decision,
every open question, every risk, and every idea that was rejected along with the reason it was
rejected.

---

## What the system does

Documents, data and records go in. A machine *proposes* a finding; a gate built from rules
*verifies* that finding against the source; and everything that passes is *written* to an
append-only ledger together with its justification. The system does not merely produce an
answer — it produces the answer with its proof, abstains when it cannot prove, and can
re-derive any finding it has ever produced.

The unit of output is deliberately not a decision. It is **a claim: tied to its source, passed
through a rule gate, reproducible afterwards.** What that claim is used for belongs to the
buyer, not to us.

That makes the audience anyone whose job is *to read evidence and produce a defensible
conclusion*: research desks at quantitative funds, analysis units at sports clubs, in-house
strategy and research departments, investigative and data journalism, consultancies,
regulators, and high-stakes corporate decisions. **The list is open by design** — the
architecture is organised around the shape of the work, not around one industry, and each new
domain is added as a **data pack, not new code**.

## Where the program stands

**The architecture stage is the deliberate stage.** Implementation is gated: the governing
document forbids building until the architecture is settled, and the gate conditions are
written down (ADR-100). Seven phases of that work are complete.

The first revenue gate is **targeted and costed**: signed, auditable CBAM compliance
certificates for Turkish industrial exporters to the EU, generated from the structured records
those companies already file with the state — e-Fatura, e-İrsaliye, customs codes, MERSİS.
Where the system cannot verify something it does not issue a certificate; it names the missing
evidence. The exporter receives a document defensible against EU customs, not a report.

Six candidate verticals were screened on economics in Phase 7 and CBAM came out on top on
three measures at once. The commercial case is in [`URUN_RAPORU.md`](URUN_RAPORU.md), and it is
a defensible plan, not a sales promise.

## Why the record is worth reading

The engineering content is in the documents. What this repository actually demonstrates is a
**method**, and the method is visible in four places:

**Claims are marked as measured or estimated, one by one.** A figure that was never measured
says so next to itself. Where a research document reported an operational number it had not
measured, the record flags the document.

**Experiments are allowed to destroy their own conclusions.** Spike S8 scored 17/17 on the
corpus its fix was derived from and **1 out of 6 on held-out probes**, exposing two new unsafe
failure classes. That result is recorded as a downgrade, not buried. Spike S9 measured the cost
of an earlier decision at roughly one fifth of what had been predicted — and was still reported
with the part it does not settle listed explicitly, because its adversarial probes had been
written in the same file as the thing they tested, which the program's own standard calls
worthless as validation.

**Rejected ideas are kept.** Sixty-three of them, each with the reason. A design record without
its rejections cannot be audited, because nobody can tell what was considered.

**Conflicts between documents are adjudicated in the open**, and when adjudication requires
expertise the program does not have — Turkish data-protection counsel, in one case — the
conflict is recorded as unresolved and parked rather than settled by assertion.

The scoreboard, as of Bible v0.20: **132 architecture decisions, 226 open-question entries, 63
recorded rejections, 9 spikes.**

## Reading order

| # | Document | What it is for |
|---|---|---|
| 1 | [SISTEM_GENEL_BAKIS.md](SISTEM_GENEL_BAKIS.md) | What the system is, in plain Turkish, written for a non-engineer. **Start here.** |
| 2 | [URUN_RAPORU.md](URUN_RAPORU.md) | The first revenue gate (CBAM) and the commercial plan |
| 3 | [MANIFESTO.md](MANIFESTO.md) | How the program governs itself: rules of work, versioning, review obligations |
| 4 | [COMPANY_BIBLE.md](COMPANY_BIBLE.md) | **The single source of truth.** Every decision, open question, risk and rejection. Long. |
| 5 | [`reviews/`](reviews) | The adversarial review written at the close of each phase |
| 6 | [`research/`](research) | The 53 raw research documents. Reference material, not read end to end. |

**Where documents disagree, `COMPANY_BIBLE.md` governs.** Every other document is a summary of
it.

## Repository map

```
COMPANY_BIBLE.md        the governing record: decisions, open questions, risks, rejections
MANIFESTO.md            how the program is run
SISTEM_GENEL_BAKIS.md   the system explained for a commercial partner (Turkish)
URUN_RAPORU.md          the first revenue gate and its economics (Turkish)
research/               the research documents, R1–R51 across 53 files (English)
reviews/                one adversarial architecture review per phase
prompts/                the research briefs each phase was commissioned with
WORKING_LOG.md          the uncurated working log, mistakes included, deliberately unpolished
archive/                superseded documents, kept and marked
```

A note on languages: the research is in English, the two commercial documents are in Turkish
because they were written for a Turkish commercial partner and the first market is Turkey.

## Scope of this repository

Measurements referenced in the record — the 28-million-record ingestion run, the verification
gate timings, the nine spikes — were carried out in a separate working environment and the
raw logs are not included here. Research documents R52–R56 and the spike result summaries are
referenced by the record and live outside this repository.

---

© 2026 Kerem Cirmen. Published for review. All rights reserved; no licence is granted for
reuse of these documents.
