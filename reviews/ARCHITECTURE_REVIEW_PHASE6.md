# Architecture Review — Phase 6 (Infrastructure)

**Date:** 2026-07-24 · **Bible:** v0.7.1 → **v0.8** · **Documents:** R34–R41 · **Added:** ADR-066..100, OQ-045..057, RJ-026..032, R-5..R-7

---

## 1. The headline: the phase's gating question was answered

Phase 6 opened carrying something no prior phase carried — a **measured architectural defect**. Spike S7 had confirmed that certificate checking is genuinely deterministic and costs zero LLM calls, and in the same run proved that the certificate as authored caught nothing and admitted two of four adversarial cases. OQ-043 was not a speculative research question; it was a demonstrated hole that blocked implementation.

**It has been substantially closed, and closed within the hard constraint** — no LLM in the verification path.

The mechanism is ontological rather than lexical, and this is the part worth understanding. R39's argument: `partnered_with` is not a string in a list, it is a relation **mediated by a UFO-L relator** that existentially requires reciprocal bilateral commitments borne by both parties. `invested_in` is mediated by an asymmetric relator requiring only a unidirectional capital-transfer moment. When an organ proposes `partnered_with(Woodgrove, Relecloud)` from a sentence asserting a one-way investment, the warded chase **cannot derive the required reciprocal moments**, and the assertion is rejected — deterministically, in PTIME, at zero marginal cost.

This reframes what the closed vocabulary was ever supposed to do. Membership in a list is a syntactic accident; what makes a predicate *correct* is whether the source grounds the ontological structure that predicate presupposes. The old C2 checked the accident. ADR-086 checks the structure.

Each of the other measured failures also got a mechanism rather than a patch:

| Measured failure | Mechanism | ADR |
|---|---|---|
| A2 near-neighbour coercion (`invested in` → `partnered_with`) | UFO-L relator existential dependencies, checked by the chase | ADR-086 |
| …and independently | SemLink frame-element alignment (*Investing* has a Money core FE; *Collaboration* does not) | ADR-087 |
| A4 layer-boundary violation (unresolved definite description) | Content-Layer and Identity-Layer certificates split; unresolved referent becomes a first-class `gufo:Situation` | ADR-088 |
| S7b D1/D6 over-rejection (normalized quantities) | Normalize-then-Match over typed literals replaces verbatim C5 | ADR-089 |
| Discarded confidence signal (organ hedged at 0.70/0.85 exactly where wrong) | C4 range rule **retired**; barycentric projection onto the Opinion Tetrahedron with per-organ conformal calibration | ADR-090 |
| Organ-dependent strictness | Thresholds calibrated per organ, stored as governed bitemporal assertions | ADR-090 |
| Thresholds hand-tuned | Threshold-setting moved to the platform's own Decision-IR/VoI layer | ADR-085 |

Two of these deserve emphasis. **ADR-090 adopts precisely the lever the spike analysis identified as free** — the organ told us it was unsure, and C4 was throwing that away. And **ADR-088 confirms the structural claim** that a CONTENT-layer check cannot enforce an ENTITY-layer property: the fix is not a better grounding rule but a *second certificate at the boundary*.

---

## 2. The convergence signal

Phase 5's defining result was eight independent documents arriving at γ-pruning. Phase 6 has its own, weaker but real:

> **Five of eight documents — R35, R36, R37, R39, R40, and R41 — independently proposed ontological/schema-level checking (gUFO, UFO-L, OntoClean, SHACL) as the deterministic answer to the semantic gap.**

They differ in mechanism — Parikh language compartments (R35), VSA Hamming near-neighbour blocking (R36), OntoClean rigidity constraints (R37), relator existentials (R39), SHACL referential integrity (R40), taxonomic path consistency (R41) — but converge on the same insight: **the ontology the platform already carries is itself a deterministic semantic oracle, and it was being underused.** The upper ontology stopped being a modelling convenience and became a verification instrument.

This is the third time the program's foundational choices have paid off in an unanticipated place: RDF-star bought statement-level provenance, monotonicity bought coordination-freedom (ADR-067, via CALM), and now gUFO/UFO-L buys deterministic semantic verification.

---

## 3. What the empirical results forced

The prompts required each document to design against measured spike results rather than intuition, and the integration checklist required flagging any that ignored them. **None did.** More usefully, the measurements actively changed decisions:

- **S1 (0.59s at 10⁷ edges) killed an argument, not just a fear.** It removed the performance case for owning the storage engine, which is why OQ-044 resolved toward disaggregated storage rather than a reasoning-native monolith. R36 went further and explicitly declined to optimize scanning, redirecting its physical design at projection extraction instead — exactly the discipline the prompt asked for.
- **S4 (projection ≈ ancestor set ≈ 50% of graph) is now the load-bearing physical constraint of the entire phase.** It drives ADR-069 (projections as re-derivable recipes, never stored), ADR-074 (γ-pruned traversal instead of maintained indexes), ADR-079 (projection cache as a tenant leak vector), ADR-095 (PID-regulated γ), and the memory term of ADR-098's capacity model.
- **S3 (cost is data-bound) made ingestion the designated cost centre** and shaped ADR-072's dedup→cache→tiered-routing pipeline, then reappeared as ADR-099's economic frontier.
- **S7 produced two distinct architectural consequences**: the certificate fixes above, and — via ADR-082 — the promotion of the spike's own `spine_lock` mechanism into a hardware-attested guarantee. A throwaway test harness became a security architecture.

---

## 4. Both meta-patterns held a sixth time — and one was hardened

**Determinism wrapping probabilism** survived the condition most likely to break it. The prompt warned that distribution, caching and replication are exactly where local guarantees dissolve. Instead the guarantee got *stronger*: ADR-082 runs the deterministic spine inside a TEE with network adapters disabled at launch, and the attestation report asserts `Network_Adapters_Mapped = False`. The zero-call property moved from "our code doesn't do that" to "a party who trusts neither the operator nor the host can verify it didn't."

**Project out of the monotone record** held and became physically concrete — but also produced the phase's sharpest unresolved disagreement (§6).

A third structural insight emerged that is arguably new: **monotonicity is a distributed-systems asset, not just an audit one.** Via CALM (ADR-067), the strictly monotone factual path is coordination-free by construction; only the two genuinely non-monotone operations — TBox contraction and anchor creation — need consensus. The append-only choice, made in Phase 2 for auditability, turns out to buy lock-free horizontal scale for free.

---

## 5. What the phase says that is unwelcome

A review that only reports convergence is not a review. Four findings are negative and were recorded rather than softened:

1. **OQ-042 answered "no."** Per-append recursive zk-SNARK proving is infeasible at enterprise rates. The epoch fallback (ADR-080) is the honest design, not a claim the technology is ready.
2. **Erasure breaks re-derivability (ADR-078, R-7).** Crypto-shredding preserves ledger integrity and satisfies deletion mandates, but a shredded decision can only be *verified* through its signed certificate, never re-derived. The platform now has two grades of auditability and the second is strictly weaker. R37 stated the adversarial residue explicitly — topology, activity windows and change frequency survive shredding.
3. **The economics have a ceiling (ADR-099, R-6).** Above ~10⁵ documents the platform is non-viable for low-to-medium-value decisions. This is structural, not a bug: you pay to extract every document, and decision value does not scale with corpus size. The strategic consequence is that the natural market is high-value, low-frequency decisions — and any Phase-7 application design assuming cheap mass ingestion is fighting the cost model.
4. **Four documents named the same weakest citation (R-5).** R34, R39, R40 and R41 each independently flagged **Dunn's Opinion Tetrahedron** as their weakest link. The program now leans on it in four load-bearing places simultaneously, including the replacement for the C4 certificate rule. Independent convergence on a *weakness* is as informative as convergence on a strength, and it has been promoted to a first-class risk.

---

## 6. The open conflict

**OQ-057 — where do projections physically live?** Four documents, three incompatible answers, all citing S4:

| Document | Placement |
|---|---|
| R39 | Process-local Apache Arrow memory-mapped buffers |
| R34 | Distributed in-memory stateful reasoning nodes |
| R35 | Partition-aware buffers on NVMe |
| R40 | **Explicitly rejects local materialization**; demands distributed cluster scheduling |

Since projections are the platform's dominant physical workload, this is the largest unresolved infrastructure question in the phase. It is not a detail to be settled at build time: it determines the reasoning tier's scaling axis, the tenancy isolation boundary, and whether the single-node minimum deployment (ADR-097) is coherent. **It must be settled before ADR-100's first vertical slice is built.**

---

## 7. Position after six phases

The platform is now specified end-to-end, and the sentence can be written without gaps:

> raw document → content-addressed canonical signed ledger entry → warded chase deriving assertions with emergent proof trees → transient causal projection bounded by γ → Decision-IR → solver → deterministic ontological certificate → decision recorded as a new `gufo:Situation` successor — on a defined physical topology, with a capacity model built from measurements and a stated cost frontier.

**ADR-100 defines the implementation gate in three conditions**, and this review endorses them: build and demonstrate the OQ-043 semantic verifier across multiple vendors; run the OQ-023 compile-time homomorphism audit against a real ruleset; and prove PCAA gateway precision on adversarial suites. To that list this review adds a fourth: **settle OQ-057.**

The single most valuable next experiment is not a research document. **OQ-048 — what fraction of real domain schemas actually fails the decomposability gate — is now the cheapest way to size OQ-023**, the leading scalability risk since Phase 3, which ADR-098 has finally expressed as a concrete term (`N²·α_non-dec`). A measurement there would either retire the program's longest-standing risk or bound it honestly.

**Next: Phase 7 — Application Layers.** Prompts to be written when requested.


---

## Addendum — spike S8 (2026-07-24, after this review was written)

§1 of this review opened by saying Phase 6's gating question "has been substantially closed."
**That claim has since been measured, and it was too strong.**

S8 replayed spike S7's recorded organ payloads through the new gate at zero cost and zero LLM calls.
**On the 17-case corpus the fix was derived from: 14/17 → 17/17. On six held-out probes: 1/6.**

What survives review unchanged: the three specific defects S7 measured are genuinely closed by
deterministic, zero-call mechanisms. ADR-086/087/088/089 are not vapour, and §1's account of *why*
the relator check works is confirmed — the `Investing` frame really does fail to ground the
reciprocal commitment moments a partnership relator requires.

What this review got wrong: it treated a mechanism validated against its own source corpus as a
general solution. Two new false-accept classes were waiting immediately outside it — **argument role
inversion** (the gate verifies which relation is asserted, never who plays which role → OQ-058) and
**intra-frame scope** (the gate discriminates between frames and is blind within one, so the fix
generalizes only to the cross-frame sub-class → OQ-059) — along with three cases where lexicon
coverage gaps destroyed correct extractions.

And the finding that most affects this review's §4 claim that both meta-patterns "held a sixth time":
R39's fix depends on a deterministic text→frame path, and the only good implementations of that path
are **trained parsers**. They make no API call and satisfy ADR-037's letter completely, while placing
a probabilistic component — with its own error rate, drift and per-organ calibration problem —
**inside the spine**. "Determinism wrapping probabilism" is not refuted, but for the first time in
six phases the boundary between skeleton and organ is not where the architecture draws it
(**OQ-060**, risk **R-8**).

**Revised §7 conclusion.** The implementation gate now has *five* conditions, not four: ADR-100's
three (with **Gate 1 restated to require a held-out adversarial suite authored without sight of the
fix** — demonstrating against the S7 corpus proves almost nothing), plus **OQ-057** (projection
placement), plus **OQ-060** (whether the spine may contain a learned component), which S8 promoted
from a detail to a precondition.

The general lesson, recorded for every future gate and benchmark: **a fix derived from a corpus will
score near-perfectly on that corpus and tell you almost nothing.** The gap between the derived set
and a held-out set is the result.
