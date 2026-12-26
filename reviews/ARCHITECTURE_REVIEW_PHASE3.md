# ARCHITECTURE REVIEW — PHASE 3 (RESEARCH ENGINE)

**Date:** 2026-07-22
**Scope:** Research 13–20 (see [research/](research/))
**Outcome:** Phase 3 closed. Company Bible v0.4 → v0.5. Phase 4 (Reasoning) unblocked. The cognitive cycle is now closed end-to-end.

---

## 1. What Phase 3 Settled

Phase 2 specified *what the platform knows and how it stores it*. Phase 3 specifies *how the platform extends its own knowledge autonomously* — the closed research loop. All eight organs are now designed and mutually composable:

```
                    ┌──────────── central HTN orchestrator (Warded Datalog± plans, STG state) ─────────────┐
                    │            every hand-off wrapped in PCAA/CAVA proof-tree certificates                │
                    ▼                                                                                        │
   R13 PLANNER ──► R14 ORCHESTRATION ──► collectors ──► R9 extraction ──► R8 resolution                     │
   (RDF-star P-Plan/PKO)   (5-level autonomy)                                    │                          │
        ▲                                                                        ▼                          │
   R18 PRIORITIZATION ◄── R17 GAP DETECTION ◄──────────────── ASSERTION substrate (Phase 2)                 │
   (S-VoPI, decision-γ)     (5 gap classes, EVoI goals)                          │                          │
        │                                                                        ▼                          │
        └──────────────► R15 RETRIEVAL ──► R16 VERIFICATION ──► R19 REFLECTION ──► R20 MEMORY ──────────────┘
                         (router+VSA+DRIFT)  (4-gate, Separate-  (difficulty-gated,  (CoALA, Anchor-Delta;
                                              Critic Debate)      EG-VAR Lean4)       decayed → re-learnable gap)
```

The loop literally closes: R20's forgetting (transaction-time closure of a decayed delta) produces an activation-below-threshold fact that R17 re-detects as a gap, which R18 re-prioritizes — the platform stays current without human prompting.

**Four open questions resolved:**
- **OQ-008** (LTM vs KG): the knowledge graph is the objective, bitemporal, auditable System of Record; long-term memory is the decaying associative-access layer + VSA projection over it. Distinct roles, one substrate.
- **OQ-012 / C3** (forgetting vs institutional immunity): the Anchor-Delta model — anchors (UFO-L obligations, safety bounds) are immortal; deltas decay via transaction-time closure, never physical deletion.
- **OQ-017** (VSA↔record consistency): double-buffered dynamic synchronization with SNR-triggered hot-swap.
- **OQ-009** (autonomous research orchestration/prioritization/verification): the whole Phase 3 loop.

## 2. The Recurring Signal: Convergence Held Across a Third Wave

The Phase 2 review flagged four-way independent convergence as the program's strongest evidence. Phase 3 reproduces it a third time, and more broadly: eight independently-prompted documents all built on the *same* Warded Datalog± + Subjective Logic + Opinion Tetrahedron + C5 substrate without contradiction, and several arrived independently at the same non-obvious mechanisms — proof-carrying hand-offs (R13, R14, R16), decision-relevance sensitivity over the proof forest (R17, R18), and the "decayed memory = re-learnable gap" loop closure (R17, R20). Independent rediscovery of the same design is the closest this research phase can come to empirical corroboration. **ADR-028 (reflection) is promoted to Accepted** on the strength of its rigorous, well-cited information-theoretic foundation (R19 is the best-sourced document of the wave); all other Phase-3 ADRs remain Provisional.

## 3. The Central Design Theme: Determinism Wrapping Probabilism

Every Phase-3 organ implements the same architectural pattern, which is now the platform's signature: **a deterministic, auditable spine that gates probabilistic (LLM) organs at its periphery.**
- Orchestration: HTN + Warded Datalog± spine; LLM micro-agents only inside PCAA-certified envelopes.
- Verification: SHACL/Datalog arbitration spine; LLM critics only as adversarial evidence, never as judge.
- Reflection: EIR/ECR control + Lean 4 spine; LLM reflection only in a separated, grounded context.
- Prioritization: proof-forest sensitivity spine; LLM softmax explicitly rejected as a belief source.
This is the concrete, engineering-level realization of R1's First Principle #9 (separation of reasoning and control) and directly answers the manifesto's demand to keep the LLM a replaceable organ, never the skeleton.

## 4. Remaining Unknowns / Weak Spots

- **Scale under sequential reasoning (OQ-023):** the strongest recurring caveat. Warded Datalog± is PTIME but parallelizes only for homomorphically decomposable rules; belief revision and non-decomposable inference force single-node sequential execution. R13, R14, R15, R17 all flag this. It is the leading scalability risk for Phase 5.
- **Combined-logic decidability (OQ-019):** DatalogMTL (dense/metric time) + existential Warded Datalog± are, for now, run as *stratified isolated modes* because their intersection's chase-termination is unproven. This is a deliberate, honest containment, not a solution.
- **Empirical/calibration debt:** difficulty-gated reflection needs zero-shot EIR/ECR estimation (OQ-025); the confidence layer still needs calibration validation (OQ-013); the VSA plane's long-horizon physical limits are open (OQ-026). None are blocking for a research phase, all forbid premature implementation.
- **ZK over recursive reasoning (OQ-021):** still frontier; the high-stakes ZKML path (ADR-019/025) remains the least mature link.

## 5. Conflicting Research

**None.** Phase 3 introduced no new inter-document conflicts and opened no new `C`-series conflict. The prior conflicts (C1 substrate, C2 ontology, C3 forgetting, C5 contradiction) are all now resolved. This is itself notable: adding eight major subsystems without creating a single architectural contradiction indicates the Phase 1–2 foundation is load-bearing.

## 6. Missing Components (after Phase 3)

The *research engine* is complete; the *reasoning/decision engine* is not. Still unspecified: the Reasoning Engine proper (graph/neuro-symbolic/causal reasoning, R21–R23), Decision Theory and planning algorithms (R24–R26), Simulation and Prediction (R27–R28), scenario/counterfactual analysis (R29–R30) — all of Phase 4. The Phase-3 loop *feeds* these engines (it gathers and verifies knowledge) but does not itself *reason toward decisions* beyond retrieval and gap-closure. That is exactly Phase 4's remit.

## 7. Research Priorities & Roadmap Adjustments

- **Proceed to Phase 4 (Reasoning, R21–R30).** The knowledge and research substrate it will reason over is now complete and stable.
- **Elevated standing risk — sequential-scale (OQ-023):** Phase 5 (Infrastructure) must treat parallel/distributed reasoning for non-decomposable rules as a first-order problem, not an afterthought. Consider a dedicated Phase-5 research slot.
- **Verification debt (R-4/OQ-016) unchanged and growing:** the named-system verification pass is now larger (Phase 1–3 systems). Still an implementation gate, not an architecture risk — the strategy rests only on established literature. The internalized self-flagging discipline (several Phase-3 docs flag their own weak citations) is a healthy sign.
- **No roadmap restructuring required.** RM-1 executed; RM-2 partially executed; RM-3 (Human-AI Decision Interaction) becomes more relevant as Phase 4 produces decisions — keep queued for Phase 6/7. Phase 4 begins as planned.

## 8. Confidence

Research-engine layer overall: **Medium-High.** Rationale: a third wave of independent convergence on a contradiction-free substrate; the load-bearing formalisms (Vadalog/Warded Datalog±, DatalogMTL, Subjective Logic/EBSL, Opinion Tetrahedron, PRM/MCTS, ACT-R, CoALA, DeepMind embedding-ceiling, rdf-canon) are all established; the weaknesses are concentrated in named-system citations (do not affect strategy), distributed-scale performance (OQ-023), and empirical calibration — all explicitly tracked. ADR-028 promoted to Accepted; all other Phase-3 ADRs remain Provisional pending the OQ-016 verification pass.
