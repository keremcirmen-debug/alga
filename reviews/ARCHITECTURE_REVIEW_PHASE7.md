# Architecture Review — Phase 7 (Application Layers)

**Date:** 2026-07-28 · **Bible:** v0.8.5 → **v0.9** · **Reviewer:** Chief Architect
**Scope:** R42–R51 (ten documents), spike S9, roadmap modifications RM-5/RM-6/RM-7.
**Status of the programme after this review:** **all seven research phases complete.** What remains is a build, gated by ADR-100 and scoped by ADR-131.

---

## 1. What Phase 7 was asked

One question, inherited from Phase 6 and unanswered since Phase 1: **does a single immutable architecture actually serve heterogeneous decision domains, or does "universal platform" describe an aspiration that dissolves on contact with a real vertical?**

Formally: adjudicate OQ-061, stress ADR-103's three-tier model against five domains, and — added late by RM-6 — do all of it against a Turkey/Istanbul market anchor rather than a generic Western enterprise.

The phase carried an unusual instruction, and it earned its place: *a document reporting that the architecture fits its subject well has not looked hard enough; each is REQUIRED to name at least one place where the settled architecture is inadequate.* Nine of ten documents complied. The one that complied least is R50, and §6 below says why that matters.

---

## 2. The verdict

**Qualified yes — and the qualification is now precise, which is the actual achievement.**

Before Phase 7 the universality claim was a slogan. It is now a claim about nine named things:

| Genuinely universal | Parameterized (Tier-2) | **Not universal** |
|---|---|---|
| Bitemporal ledger + Merkle-DAG | Domain meta-typing & frame lexicons | **Deontic / defeasible reasoning** |
| Warded Datalog± spine | SL priors + γ-pruning bounds | **Abduction** |
| Decision-IR + proof-carrying BPSI | Econometric identification recipes | **Storage-level retention policy** |

**This is a weaker claim than the Manifesto makes, and the Bible now says so.** The left column survived five domains untouched — that is a real result and it is the load-bearing third. The right column is the honest cost: two reasoning modes the monotone spine cannot host, and one invariant (full re-derivability) that regulation breaks wherever there is volume or a regulator.

**Tier-3 final count: two engines across five verticals.** R46 added Defeasible Deontic Logic; R48 split formal from empirical science. R47 and R49 added none — they extended existing modes. **The boundary held.** R-9 is downgraded, not retired: two-of-five is a *rate*, not a bound, and a third engine is now an architecture-review trigger rather than an implementation detail.

---

## 3. The phase's defining result

**Three documents independently replaced a binary gate with bounded output.**

- **R45** — instead of "is this causally identifiable? yes/no", named econometric identification recipes (IV/2SLS, synthetic control, staggered DiD) as certified projections.
- **R47** — instead of refusing unidentifiable clinical effects, **Manski partial-identification bounds**.
- **R49** — instead of failing an operational deadline, **degradation contracts**: a freshness-bounded cache that *automatically inflates the Subjective Logic uncertainty atom in proportion to staleness*, a depth-bounded projection that flags its unverified assumptions, or explicit abstention.

None of the three authors knew what the others were doing. Each faced a gate that would otherwise refuse nearly everything, and each answered by **returning less information rather than none**.

This is the third consecutive phase in which the same shape appeared — Phase 5's γ-pruning, Phase 6's ontological checking, now this. **The program should stop treating it as a recurring coincidence and treat it as a design rule: when a correctness gate would refuse almost everything, the fix is a bounded answer with a declared weakening, not a looser gate.** R49's version is the best-specified because the weakening is *mechanical* — the uncertainty inflates itself; nobody has to remember to be honest.

---

## 4. Roadmap modifications — retrospective

**RM-5 (replace the Manifesto's ten verticals with axis-probing documents).** Correct. Ten same-template documents would have restated the architecture with the domain nouns swapped, and R-6 already excluded several economically. Merging Legal+Government (R46) and Manufacturing+SupplyChain+Cyber (R49, as the *negative* case) produced two of the phase's three most useful documents.

**RM-6 (Turkey/Istanbul anchor).** Made for commercial reasons — the program is Istanbul-based and cannot sell to the US now. It paid an unrelated technical dividend: Turkish overt case marking gave the deepest open risk (R-8, spine contamination by learned parsers) its first genuinely symbolic answer, and Turkey's mandatory structured state data bypasses LLM extraction entirely, which is the single largest economic lever the program has found and has no US equivalent.

**This should be recorded as luck, not method.** A market decision taken for cash reasons happened to land on the architecture's weakest joint. The program must not generalize a technique from it. What *is* generalizable is the discovery that **the platform's core guarantee is language-dependent** — which was not known before and reorders international expansion (Turkey → case-marking languages → English last, and English only after probabilistic parsing reaches verification parity).

**RM-7 (commission R51, existing systems / build-vs-buy).** The highest-return decision of the phase, and it exposed a process failure: ADR-100's build-vs-buy split had been decided **from literature names rather than from comparison**. R51 cancelled the PCAA verification kernel outright (redundant against Vadalog + ELK/HermiT + Z3), resolved a long-standing "Vadalog or RDFox" ambiguity to Vadalog exclusively, reduced Decision-IR to a thin transformer, and showed "extend GraphDB/Jena" was never an extension because **nothing in the RDF-store field is bitemporal**. It also produced R-10 from the LogicBlox postmortem — a risk that helped kill the closest historical analogue to this program's thesis and that we had never considered.

**Standing rule: before any "we must build X", commission someone to check what exists.**

---

## 5. Where the architecture is inadequate

Required of every document in this phase; the review owes it too. Four items, in descending severity.

**5.1 — ADR-129 is a promise wearing an ADR's clothes.** R-10 says a rule edit can flip a sub-second plan to exponential and nothing warns us. ADR-129 "mitigates" it by mandating static complexity analysis in the pack compiler. **Nobody has shown that analysis is both decidable and useful on recursive warded rulesets** — a sound-but-pessimistic analyzer that rejects every real pack is not a mitigation, it is a different failure. OQ-089 records this and it is now **the highest-value open question in the programme**, because ADR-131 removed the fallback that catches this in practice everywhere else: an experienced Datalog engineer's intuition. We do not have one and cannot hire one.

**5.2 — ADR-128 is the most elaborate mechanism the programme has ever specified and it is entirely unvalidated.** Four ordered layers — CQL functorial alignment, C5 by conflict layer with a *new* transient meta-ranking for normative conflicts, minimum-coverage certificate conjunction, paraconsistent variance isolation. Zero spikes touched any of it. It is also where OQ-090 lurks: functorial data migration has no native notion of valid time, so composition may silently produce a decision correct in neither pack's time model. **The programme has repeatedly found that its elegant compositional mechanisms are where the measured failures live** (S7's A4, S8's role inversion, R48's hypervector subtraction). This one is untested and load-bearing for every multi-domain sale.

**5.3 — OQ-067 is a process failure, not a technical one.** Opened in Wave 1. It now has **seven positions** across seven documents (crypto-shred suffices / out-of-band vault / statutory escrow / two audit grades / tombstone masking / ZK state proofs / ADR-130's dual grades). The programme kept *generating positions* instead of *closing the question*. ADR-130 is the best of them and still does not resolve it — it makes the two horns nameable and separately sellable, which is what a lawyer needs in order to rule, but **no lawyer has been asked in six weeks of knowing we needed one.** This is a hard commercial blocker on every regulated vertical and its cost is measured in a phone call.

**5.4 — The phase's own numbers discipline slipped.** R50 restates ADR-101's ~25% abstention rate as though it were measured. **It is not.** Spike S9 measured the morphological component at 0.0–5.2% and the sentence-level drivers (zero-marked objects, pro-drop) remain unmeasured — that is OQ-076/OQ-093, and it needs a real Turkish corpus rather than a better analyzer. R50 is not alone: several Phase-7 documents reported scores for mechanisms they never ran. **The standing rule — every number carries a label, *measured / cited / estimated*, and by whom — was applied by the integrator, not by the authors.**

---

## 6. On R50 specifically

R50 is the phase's most *useful* document and its least *critical* one. It self-assessed at 88% confidence and named R-5 (Dunn's Opinion Tetrahedron) as its weakest citation — correctly, and consistently with nine prior documents, which now makes ten.

But the capstone's job was to look for the seam, and it largely reported. Its universality matrix is genuinely valuable; its economics are the most decision-relevant work in the phase; its first-vertical argument is strong on every axis it names. **What it does not do is doubt itself.** The Tier-3 growth rate is stated and then treated as governed; the composition architecture is specified and never questioned; the abstention rate is asserted rather than sourced. A capstone that ends more confident than its inputs deserves suspicion, and the review records that here.

**This does not diminish ADR-127.** The first-vertical selection survives independent checking on all eight of its stated axes, and one of them is a genuinely new observation: **CBAM is the first domain in which the platform's most commercially awkward property becomes a selling point.** An exporter facing seizure at an EU port prefers an explicit refusal to a false compliance assertion. Every prior vertical required *defending* abstention. This one rewards it.

---

## 7. Risk delta

| Risk | Movement |
|---|---|
| **R-9** (universality erodes) | **Downgraded, closed out.** Final count two of five; third engine now a review trigger. |
| **R-7** (audit weakened by erasure) | **Escalated to structural, then specified.** Six documents forced verify-only auditability; ADR-130 converts it from a weakening into two named, sellable grades. |
| **R-5** (Dunn's tetrahedron) | **Worst movement in the phase.** Named by ten documents, and OQ-085's base-rate flooding attack now targets its conflict axis directly. The weakest citation is also an attack surface. |
| **R-8** (spine may not stay symbolic) | **Reduced and relocated, not closed.** Turkish gives a genuinely symbolic path for explicit constructions; every non-case-marking market re-inherits it in full. |
| **R-10** (rule-edit performance cliff) | **New, critical, and its only mitigation is unproven** (§5.1). |
| **R-11** (execution capacity) | **New — and now the most likely cause of programme failure** (§8). |
| **R-12** (USD cost, TRY revenue) | New. Mitigated in shape by choosing an 80%-structured vertical. |
| **R-13** (economics rent their foundation from the state) | New. **The only risk with no architectural answer** — it is the cost of the advantage. |
| **OQ-085** | New attack class: base-rate flooding weaponizes the honesty axiom into denial of service. **The safety property is the availability vulnerability.** |

---

## 8. The constraint that reframes everything else

**ADR-131, recorded 2026-07-28, after the research was already complete: this is a self-funded project with one committed person, possibly one unpaid collaborator, no cash budget, cheap LLM calls, and a one-time ~$300 cloud credit.**

The architecture is not invalidated by this. **Every plan built on top of it is.** Phase 7 costed a first vertical at 1,600 engineering hours and priced domain packs against hired knowledge engineers; no such labour exists. Read in hours instead of dollars, R50's onboarding curve says the first commercial pack is ~18 months solo — **which means the 72% reuse curve stops being a margin argument and becomes the survival condition for ever reaching a second vertical.**

Three consequences the review adopts:

1. **The falsifying slice must stay near ~150–200 hours and must never be allowed to grow toward the commercial pack.** A falsification test that takes 18 months has failed at its only job.
2. **PC-CRDT and the VSA accelerator are deferred out of first contact.** They are the only two components R51 rated genuinely novel, they are unaffordable in hours, and **none of R50's three falsification criteria need them.** The slice tests the architecture; those are optimizations.
3. **The gap is now execution, not design.** After seven phases the architecture's risks are mostly known and named. The programme's real exposure moved to the distance between what has been specified and what one to two unpaid people can build (R-11).

The review's judgement: **the constraint should have been asked about in Phase 1.** It would not have changed the architecture. It would have changed six phases of planning.

---

## 9. Gate status (ADR-100)

| Gate | Status |
|---|---|
| G1 — held-out adversarial suite, zero unhandled role inversions | **Blocked on a corpus, not on engineering.** 50 held-out CBAM export payloads authored without sight of the pipeline. Cheap once obtained (OQ-076/OQ-093). |
| G2 — solver projection inside enclave memory | **Partially unblocked by ADR-131.** The ~$300 credit buys an AMD SEV-SNP measurement — with two honesty bounds: SEV-SNP is VM-level memory encryption, not SGX-style enclave isolation, and GCP is not Turkish sovereign infrastructure, so **ADR-116 stays wholly untested**. |
| G3 — no probabilistic call inside the Datalog loop | **Ready.** Verified on two vendors (S7/S8) and re-verified with zero LLM calls in S9. |
| G4 — Turkish FST yield with zero false role accepts | **Partially measured.** S9 covered the morphological third; the sentence-level remainder is unmeasured (§5.4). |
| G5 — transitive closure routes to `@global_graph_projection` | Unstarted; cheap. |
| G6 — enclaves and ledger inside Turkish sovereign infrastructure | **Unreachable under ADR-131.** Must be declared untested rather than assumed. |
| **G-new — ADR-129's static complexity gate exists** | **Added by this review.** Promoted from planned mitigation to first-prototype requirement (§5.1, R-11). |

---

## 10. Verdict and what happens next

**Phase 7 is complete and the research programme with it.** The architecture survived five domains, gave up exactly three subsystems to non-universality, produced a defensible first vertical, and closed the M&A question that had blocked vertical selection for two waves.

**Confidence in the architecture: high.** **Confidence in the programme's ability to build it: this is where the risk now lives**, and it is named rather than hidden (R-11).

**Next, in order:**

1. **Scope the CBAM falsifying slice in hours** against ~20 h/week, with ADR-129's static gate included from the first commit rather than added later.
2. **Resolve the Vadalog access precondition** (ADR-123 via ADR-131) — request academic access; if refused, record the fallback *and what it leaves untested* in the slice results.
3. **Ask a Turkish data-protection lawyer about OQ-067.** Named KVKK Board decisions, not general commentary. Six weeks overdue and the cheapest open item in the programme.
4. **Obtain a real Turkish corpus** (KAP filings, export declarations) — unblocks G1, G4, OQ-076 and OQ-093 at once.
5. **Do not open Phase 8.** There is no research question left whose answer would change what gets built first.

---

*Filed against Bible v0.9. The Bible is the Single Source of Truth; where this review and the Bible differ, the Bible governs.*
