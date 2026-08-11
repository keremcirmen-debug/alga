# ARCHITECTURE REVIEW — PHASE 2 (KNOWLEDGE REPRESENTATION)

**Date:** 2026-07-22
**Scope:** Research 6–12 + R12b (see [research/](research/))
**Outcome:** Phase 2 closed. Company Bible v0.3 → v0.4. Phase 3 (Research Engine) unblocked. No blocking conflicts remain in the representation layer.

---

## 1. What Phase 2 Settled

Phase 2 turned the Phase-1 conceptual world model into a **fully specified knowledge-representation stack**. Every layer of the four-layer model now has a concrete, mutually consistent design:

```
CONTENT     Merkle DAG (Blake3) · rdf-canon + Ed25519 signing · rdf:reifies provenance
   │        hybrid neuro-symbolic extraction → R6 gates → 3-tier degradation
   ▼
ENTITY      gUFO + UFO-L fixed core (wt 1.0) · learned domain layer (meta-typing/OntoClean/
   │        confidence gates) · three-stage matcher → SL/CBF · bitemporal revisable identity
   ▼
ASSERTION   RDF-star Recursive Worlds · bitemporal (Anchor+Delta+Merkle, SirixDB, MAP21+R*-tree)
   │        · Warded Datalog± + DatalogMTL + SHACL + PSL · paraconsistent (Belnap-Dunn/LET)
   │        · VSA compute plane (retrieve-and-rerank) · proof-tree provenance · TOKI writes
   ▼
DECISION    SL/EBSL confidence (Opinion Tetrahedron b,d,u,conflict) · CBF/ABF/BCF fusion
            · e-CBF calibration → progressive-autonomy thresholds · ZKML/TEE/signature trust
```

**Two forks closed, both decisively:**
- **OQ-010 / C1 (substrate):** RDF-star = System of Record, VSA = projected compute/index plane. Layered, not competing.
- **C5 (contradiction strategy):** the Separation Rule — schema conflicts → belief revision, fact conflicts → paraconsistent isolation.

**One long-standing question resolved:** OQ-015 (provenance for emergent knowledge) → proof-tree extraction from the Warded Datalog± chase.

## 2. The Strongest Signal: Independent Convergence

The most important finding of this review is **not any single design choice — it is that five independently-generated research documents converged without contradiction.** R8, R9, R10, and R11 were each prompted separately, yet all four independently derived the *same* C5 Separation Rule (schema→belief-revision, fact→paraconsistency), the *same* EBSL discounting operator (⊘, replacing classical SL discounting for distributivity), and the *same* RDF-star + Warded Datalog± + Subjective Logic substrate. R10 and R12 independently arrived at the Opinion Tetrahedron / high-uncertainty mapping of Belnap "Both." Four-way independent convergence on a non-obvious design is far stronger evidence than any single document's internal argument. Confidence in the representation layer is correspondingly high.

## 3. Current Assumptions (post-Phase 2)

Carried forward from Phase 1, now with representation-layer detail:
1. Value lives above commodity models (unchanged).
2. The record is symbolic, exact, auditable (RDF-star); speed comes from a *rebuildable* lossy projection (VSA), never at the cost of the record.
3. Contradiction is signal, not error — but *where* it lives dictates *how* it is handled (C5).
4. Every claim is evidence-grounded, bitemporal, uncertainty-quantified, and cryptographically provenanced back to immutable content.
5. The foundational ontology is small, fixed, and hand-built (weight 1.0); everything else is learned and governed.
6. LLMs are confined to the extraction periphery with a deterministic degradation path; the core correctness never depends on a single model.

## 4. Remaining Unknowns / Weak Spots

- **Confidence-layer calibration (R12)** is the weakest link: the SL/EBSL *math* is solid (~90%) but *calibration* and PSL↔(b,d,u) integration are ~60–70% and need empirical validation (OQ-013, OQ-022). R12 is also the thinnest-cited document of the wave.
- **Decidability under compounding features (OQ-019):** Warded Datalog± is PTIME in isolation, but its behavior over *simultaneously* bitemporal + paraconsistent + dense-time structures is unproven; dense-time chase termination is an open theoretical risk.
- **VSA↔record consistency (OQ-017)** and **VSA→opinion mapping (OQ-018)** remain unspecified engineering gaps.
- **ZK over recursive reasoning (OQ-021)** is genuinely research-frontier; ADR-019's high-stakes ZKML path is the least mature component (self-reported 65%).

## 5. Conflicting Research

**None blocking.** The only prior open conflict, C5, is resolved by ADR-015. Two minor tensions were reconciled rather than left open:
- **Provenance packaging:** R9 used a nanopublication envelope; R11 argued for rdf:reifies over named-graph nanopublications. Reconciled (ADR-017): rdf:reifies for *statement-level* metadata, nanopublication kept as the *publication envelope*, named graphs for cognitive worlds. (→ RJ-016)
- **"Both" → opinion mapping:** R12 maps Belnap "Both" to high-uncertainty (b≈d, u↑); R10 gives the richer Opinion Tetrahedron with a separate conflict axis. Adopted R10's tetrahedron as the formal model, with R12's mapping as the degenerate 3-D projection. (ADR-021)

## 6. Missing Components (still unspecified after Phase 2)

The *representation* layer is complete; the *cognition* layer is not. Still placeholder: Planner (R13), Research Engine (Phase 3), Reasoning/Simulation/Prediction engines (Phase 4), full Memory System (R20), Infrastructure hardening (Phase 5). These are correctly deferred, not gaps.

## 7. Research Priorities & Roadmap Adjustments

- **Proceed to Phase 3 (Research Engine, R13–R20).** The representation substrate it will orchestrate is now stable.
- **Standing verification debt (R-4/OQ-016):** before *any* Phase 5 implementation, run a citation-verification pass over the named systems (WorldDB, LogosKG, CLAUSE, PathHD, HygHD, Sutra, TOKI, Jolt Atlas, MINE, RL-CURATE-KG, SOT-CAM). Each must be confirmed real or swapped for its established equivalent. The strategic architecture already rests only on established literature, so this is an implementation gate, not an architecture risk.
- **Empirical debt:** the confidence-layer calibration (OQ-013/022) and Warded-Datalog±-under-dense-time (OQ-019) questions should get dedicated experiments once the research phase permits (still forbidden under ADR-003).
- **No roadmap restructuring needed.** RM-1 executed; RM-2 partially executed (ADR-019); RM-3 still queued for Phase 6/7. Phase 3 begins as planned.

## 8. Confidence

Representation layer overall: **Medium-High.** Rationale: four-way independent convergence (§2); the load-bearing formalisms are all established peer-reviewed work; the weaknesses are concentrated in (a) named-system citations that don't affect the strategy and (b) the confidence-layer calibration, both explicitly tracked. All Phase-2 ADRs remain **Provisional** except ADR-015 (C5), promoted to **Accepted** on the strength of independent convergence.
