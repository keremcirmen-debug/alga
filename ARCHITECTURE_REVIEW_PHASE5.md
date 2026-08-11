# Architecture Review — Phase 5: Decision Intelligence (the DECISION layer)

**Date:** 2026-07-24 · **Bible:** v0.7 · **Docs reviewed:** R26 Decision Theory, R27 Probabilistic Forecasting, R28 Simulation, R29 Optimization, R30 Multi-objective, R31 Scenario+Strategic (capstone), R32 Game Theory, R33 Distributed & Scalable Reasoning.

Mandatory per-phase review (Governance Addendum). Phase 5 designed the **DECISION layer** — the top layer of the four-layer world model. The reasoning kernel (Phase 4) settled *what is true* and *what would happen if*; Phase 5 settles *what we should do*.

---

## 1. The opening fork (OQ-033) — resolved cleanly, first move

R26 opened the phase, as designed, by adjudicating **OQ-033: one unified Decision-IR vs. federated per-engine adapters.** Verdict: **unified Decision-IR** (ADR-042) — all engines compile into one solver-agnostic representation (objectives, decision variables, actions, uncertainty sets, constraints, utilities) projected once from the record; federated adapters rejected (RJ-021) for dissolving the audit boundary and breaking proof-tree provenance. This is the third phase in a row to open on a substrate-fit fork (OQ-010 RDF-star-vs-VSA, OQ-027 same-substrate-vs-causal-layer, now OQ-033 IR-vs-adapters) and resolve it *toward the auditable, projection-based option*. The pattern is now a design reflex, not a coincidence.

## 2. The load-bearing finding: eight-way convergence on γ-pruning

The strongest signal of the phase — comparable to the four-way C5 convergence in Phase 2 — is that **all eight documents independently reached for decision-relevance γ-pruning (ADR-046) as the mechanism that bounds OQ-032 projection blow-up.** R26 proposes it as a structural invariant; R27 as causal-ancestor pruning; R29/R30 as the OQ-032 control; R31 as bounded scenario elaboration; R32 as path-based expectiminimax pruning; R33 as the hard-capped extremal-sparsification variant. None were told to; the shared substrate + the S4 spike's falsified premise forced the same answer. This is the phase's central architectural commitment and its VoI spine (ADR-044, generalizing R18's S-VoPI) is what makes it computable. **γ-pruning is now the universal governor of every projection in the platform.**

## 3. Both signature meta-patterns held a fifth time

- **Determinism wrapping probabilism:** every decision engine is a gated foreign organ — forecaster (ADR-047/048), simulator (ADR-049/050), optimizer (ADR-051/054), game solver (ADR-061) — proposing results the deterministic spine certifies (PCAA/CAVA) before they touch the record. The LET classicality solver-gate (ADR-045) is a sharp new instance: paraconsistent facts are *filtered out* before they can crash a classical solver.
- **Project out of the monotone record:** the Decision-IR (ADR-042), simulation-as-projection (ADR-050), and Causal Nash on the projection layer (ADR-062) are the 4th/5th/6th instances of the VSA-plane / Causal-Projection-Layer pattern. The decision layer never mutates the record; decisions and simulated/strategic worlds are new `gufo:Situation` successors.

## 4. Zero new architectural conflicts; four clean reuses of Phase-4 machinery

No document contradicted a settled decision. Instead, Phase 4's Causal Projection Layer + 3-step counterfactual solver were **reused** four times: R28 (simulation = distribution of counterfactual worlds), R29 (do-conditioned robustness), R31 (scenario opponent-response), R32 (Causal Nash = counterfactual strategies weakly dominating interventional ones). Building the causal layer in Phase 4 paid a compounding dividend here — the reasoning→decision bridge (Pearl's ladder) worked exactly as the RM-4 roadmap split predicted.

## 5. OQ-023 — the leading risk since Phase 3 — is now directly addressed

R33 was commissioned as the dedicated OQ-023 slot and delivered: compile-time homomorphic-decomposability validation (ADR-063) shrinks the irreducibly-sequential core to a minimum and *rejects* rules that would silently force sequential fallback; the decomposable majority distributes via Proof-Carrying CRDTs + Parikh-compartmentalized belief revision (ADR-065) without a global lock. Combined with the S1 spike (raw scan sub-second at 10⁷) and ADR-046/064's projection bounds, OQ-023 moves from "leading open risk" to **"specified, residual = dynamic γ calibration under concurrency" (OQ-039).** It is not *closed* — no distributed run has been measured — but it is no longer an unanswered structural bet.

## 6. Honesty / abstention discipline propagated into every engine

The Refuse-and-Explain rule from R25 is now a decision-layer-wide contract: optimizer on infeasible/large-gap (ADR-054), game solver on equilibrium multiplicity (ADR-061, RJ-025 rejects arbitrary single-equilibrium output), multi-objective on incommensurable trade-offs (ADR-056 → human escalation), strategy on deep-uncertainty horizon (ADR-058). The platform's refusal to fabricate is uniform from causal identification up to strategic choice.

## 7. Standing debt carried into Phase 6

- **OQ-039** (dynamic γ calibration under concurrency) — the residual of the phase's central mechanism; first-order Phase-6 tuning problem.
- **OQ-034** (bimodal solver perf on IR projections), **OQ-041** (VSA fidelity for causal coefficients), **OQ-042** (recursive SNARK proof overhead) — all empirical, all require the distributed substrate Phase 6 builds.
- **OQ-040** (structural deception in repeated games) — an adversarial-safety question that belongs with Phase 6/7 security hardening.
- **Two owed spikes, still unmet, still gating implementation:** real-LLM-API confirmation of the deterministic-spine guarantee (ADR-037 — not runnable in this environment) and the batched OQ-016 citation-verification pass. Phase 5's citations lean on several 2025–2026 preprints (MathOptInterface extension, Martin-Bordini, Proof-Carrying CRDTs, CAVA/PCAA, Causal Nash / Maiti-Bareinboim "under review") — the weakest-citation self-assessments across R26–R33 were candid about this. R-4 stands.

## 8. Verdict

**Phase 5 complete. The four-layer world model (CONTENT→ENTITY→ASSERTION→DECISION) is specified end-to-end.** The cognitive cycle now closes the full loop: perception → knowledge → research → reasoning → counterfactual → **decision → act (CAVA) → observe → revise**. Eight documents, one opening fork resolved, one dominant convergence (γ-pruning), both meta-patterns intact a fifth time, zero conflicts, the leading multi-phase risk (OQ-023) brought to ground. Architecture is coherent and whole.

**Proceed to Phase 6 — Infrastructure** (DIDP substrate, distributed deployment, verifiable-inference/trust hardening [RM-2], authorization), **conditioned on** the two owed empirical spikes before any implementation begins (ADR-003/030 still forbid product build-out). The design phase has produced a complete, auditable, end-to-end architecture for a universal Decision Intelligence Platform.
