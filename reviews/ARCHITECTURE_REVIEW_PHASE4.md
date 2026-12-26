# ARCHITECTURE REVIEW — PHASE 4 (REASONING KERNEL)

**Date:** 2026-07-22
**Scope:** Research 21–25 (see [research/](research/))
**Outcome:** Phase 4 closed. Company Bible v0.5.4 → v0.6. Phase 5 (Decision Intelligence) unblocked. The reasoning kernel is complete; the platform can now infer, reason causally, and reason counterfactually over its verified knowledge — but does not yet assign value or choose.

---

## 1. What Phase 4 Settled

Phase 3 gave the platform a closed loop for *acquiring and verifying* knowledge. Phase 4 gives it the machinery to *reason over* that knowledge and answer "why", "what if", and "had things been otherwise". All five reasoning organs are now specified and mutually composable on the settled substrate:

```
                         ┌─ deterministic spine: Warded Datalog± + SHACL + Lean 4 ─┐
                         │        every hand-off wrapped in PCAA/CAVA certs        │
                         ▼                                                          │
   R21 GRAPH ─────► R22 NEURO-SYMBOLIC ─────► R24 CONSTRAINT                        │
   (WardedRewrite,     (dual-process:            (bimodal Datalog±↔                 │
    VSA-accel +         deduction spine /         SMT Z3 / ASP clingo;              │
    re-verify;          C-ABL+ABL-Refl abduction / SHACL-repair; reasoning-        │
    BSC)                OntoClean rule compile)   vs-optimization boundary)         │
        │                      │                        │                          │
        ▼                      ▼                        ▼                          │
   ┌──────────────── ASSERTION substrate (monotone, append-only) ──────────────────┘
   │                          │  project (transient, in-memory)
   │                          ▼
   │              R23 CAUSAL PROJECTION LAYER ──────► R25 COUNTERFACTUAL
   │              (do-calculus on mutilated          (3-step abduction-action-
   │               sub-graph; SCM↔gUFO; ID algo;      prediction; bitemporal
   │               m-graphs; interventions as         Type-A/B queries; ID-
   │               new gufo:Situation)                abstention → refuse-and-explain)
   └───────────────────────────────────────────────────────────────────────────────
```

**The central fork resolved:** **OQ-027** — can interventional/counterfactual semantics sit on the append-only monotone record? R23's verdict: **no — project them out (ADR-031, Option B).** The record stays strictly monotone; do-calculus graph surgery and the counterfactual solver run on a transient, in-memory "mutilated" sub-graph filtered from the proof forest, and results are handed back through CAVA/PCAA certificates without ever mutating the record. Interventions are recorded as new `gufo:Situation` successors, never as deletions. This is a genuine new architectural element (the Causal Projection Layer) and it determined R25's entire shape: a purely symbolic 3-step solver with zero DB write load.

## 2. The Recurring Signal: Convergence Held a Fourth Time

Phases 2 and 3 were notable for independent convergence. Phase 4 reproduces it a fourth time and across a harder gap (probabilistic causal inference vs. monotone logic): five independently-prompted documents built on the *same* Warded Datalog± + EBSL/Opinion-Tetrahedron + C5 + PCAA/CAVA substrate with **zero new inter-document architectural conflicts**. Several arrived independently at the same non-obvious mechanisms — the deterministic-spine guarantee (R22, R24), the append-only reconciliation of "delete" as transaction-time closure (R21, R22, R24, R25), and the treatment of contradiction via the same C5 Separation Rule inside causal claims (R23, R25). Independent re-derivation remains the strongest corroboration a research phase can offer.

## 3. Two Signature Meta-Patterns Now Confirmed

Phase 3 named one signature pattern; Phase 4 confirms it and surfaces a second.

- **(A) Determinism wrapping probabilism** — reaffirmed in every organ: WardedRewrite + symbolic re-verification gate the VSA/GNN accelerators (R21); the deterministic spine owns deduction while LLMs are confined to abduction under C-ABL/ABL-Refl (R22); Z3/clingo return *certified* assertions, never raw ones (R24); the counterfactual solver's ID-abstention refuses rather than fabricates (R25). **ADR-037 makes the load-bearing commitment explicit:** cert checks / SHACL / chase run only on local compiled code and may never call an LLM — which is exactly the conditional that spike S3 identified as the thing its analytical finding rests on.
- **(B) NEW — Project out of the monotone record for a foreign compute regime.** The platform now has *two* transient projection planes over the same immutable record: the **VSA/HDC compute plane** (approximate similarity/search, ADR-010) and the **Causal Projection Layer** (non-monotone do-calculus surgery + counterfactual mutilation, ADR-031). Both keep the System of Record strictly monotone, auditable, and append-only, and both hand results back through certificates. This is emerging as the platform's answer whenever a required computation is fundamentally incompatible with append-only monotonicity: don't corrupt the record — project, compute, certify, discard.

## 4. Remaining Unknowns / Weak Spots

- **Scale under semantic reasoning (OQ-023):** still the leading risk. Phase 4 added a real mitigation stack (ADR-034: Eligible-Propagation/DW-SNE, Eager Concurrent DFS, temporal Magic Sets, Hypertree Decomposition; plus causal NP-hard work isolated to few-hundred-node projections). But worst-case non-decomposable rules + belief-revision cascades remain sequential, and causal query answering is NP-complete (R23). The projection strategy *bounds* the causal cost (small sub-graphs) rather than removing it. Phase 5 must still treat distributed non-decomposable reasoning as a first-order problem.
- **Combined-logic decidability (OQ-019/OQ-028):** step-indexed Recursive-Worlds Kripke models + DatalogMTL dense-time + existential Warded Datalog± + clingo finite grounding are, for now, run as isolated stratified modes; their joint chase-termination/decidability is unproven. Honest containment, not a solution.
- **The deterministic-spine guarantee is asserted, not measured (ADR-037).** Spike S3 was analytical only (no LLM API in-environment). A real-LLM-API spike is still owed to confirm certificate checks never silently invoke an LLM in practice.
- **Citation debt grew and concentrated on load-bearing preprints (R-4):** Alford 2026 "Equivalence Theorem" (R23's own weakest cite, load-bearing for SCM-as-first-class), WorldDB arXiv 2604.18478 (R25's bitemporal claims), CAVA/PCAA preprints (R22/R24). Spike S0 softened the *fabrication* hypothesis (TOKI verified real), but these specific systems remain individually unverified. The strategy still rests only on established science (Pearl do-calculus/ID algorithm, Subjective Logic, Belnap-Dunn/LET, Vadalog, gUFO, Formulog, clingo) — all confirmed.

## 5. Conflicting Research

**None architectural.** The only collisions were bookkeeping: R21/R22/R24 each proposed ADR numbers already taken in the Bible (009/010/015/016/026/027); renumbered to ADR-031..041 on integration. No document contradicted the settled substrate or another Phase-4 document. Adding five reasoning subsystems — including a probabilistic causal engine — without a single architectural contradiction reaffirms that the Phase 1–3 foundation is load-bearing.

## 6. Missing Components (after Phase 4)

The *reasoning kernel* is complete; the *decision layer* is not. The kernel establishes **what is true, why, and what would follow** — it does not **assign value or choose**. Still unspecified (all of Phase 5): Decision Theory (building on R18's S-VoPI), Probabilistic Forecasting, Simulation (with a model family), Optimization (MILP/global — the explicit boundary R24 drew), Multi-objective, Scenario/Strategic/Game-theoretic reasoning. R24 already fixed the seam: the kernel decides validity over local sub-graphs; Phase 5 optimizes over the verified worlds the kernel certifies.

## 7. Loop Closure

The cognitive cycle now spans the full arc: **perception → knowledge representation (Ph2) → autonomous research (Ph3) → reasoning/causal/counterfactual (Ph4)**. R25's counterfactual solver even feeds back into audit — Type-A (transaction-time) counterfactuals reconstruct the system's *past epistemic state* to measure hindsight bias and algorithmic accountability, closing a governance loop the earlier phases could not. What remains open is the forward arc from a certified causal/counterfactual conclusion to a *chosen action under value* — Phase 5.

## 8. Research Priorities & Roadmap Adjustments

- **Proceed to Phase 5 (Decision Intelligence).** Its inputs — verified, causally-modeled, counterfactually-queryable worlds — are now complete and stable.
- **Elevate OQ-023 to a dedicated Phase-5 research slot** (distributed non-decomposable reasoning), as flagged since Phase 3 and now sharpened by NP-complete causal query answering.
- **Owe two empirical spikes before any Phase-5 implementation:** (i) real-LLM-API planner/spine spike to confirm ADR-037; (ii) the batched OQ-016 citation-verification pass (Alford, WorldDB, CAVA/PCAA, and the rest) at the implementation gate.
- **No roadmap restructuring required.** RM-4's split is vindicated: Phase 4 delivered "understand the world" cleanly and stopped exactly at the reasoning/decision seam.

## 9. Confidence

Reasoning-kernel layer overall: **Medium-High.** Rationale: a fourth wave of independent convergence on a contradiction-free substrate; the load-bearing formalisms (Pearl do-calculus + Shpitser-Pearl ID algorithm, Mohan-Pearl m-graphs, Subjective Logic/EBSL + Subjective Bayes, Belnap-Dunn/LET, Vadalog/Warded Datalog±, DatalogMTL, Formulog, clingo/clingcon, OntoClean, C-ABL/ABL-Refl) are all established; the OQ-027 resolution is clean and the projection meta-pattern is coherent with the prior VSA decision. Weaknesses are concentrated exactly where prior phases predicted: distributed semantic scale (OQ-023), combined-logic decidability (OQ-019/028), the still-unmeasured deterministic-spine guarantee, and named-system citation debt (R-4). All Phase-4 ADRs remain Provisional pending the OQ-016 verification pass; ADR-041 (honesty/abstention) is rated High on the strength of established identifiability theory.
