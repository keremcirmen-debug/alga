# ARCHITECTURE REVIEW — PHASE 1 (FOUNDATIONS)

**Date:** 2026-07-22
**Scope:** Research 1–5 (see [research/](research/))
**Outcome:** Phase 1 closed. Company Bible advanced v0.1 → v0.2. Phase 2 (Knowledge Representation) unblocked with one mandate change (see §7).

---

## 1. Current Architecture (post-Phase-1 synthesis, "v1")

The flat v0 pipeline is superseded. The working architecture is now a **four-layer world model wrapped in a cognitive cycle**, hosted on an unbundled data platform, queried by a governed reasoning engine:

```
                    ┌────────────────────────────────────────────┐
                    │            COGNITIVE CYCLE                  │
                    ▼                                            │
  Sources ──► CONTENT LAYER (append-only, content-addressed      │
  (internet,      evidence; immutable; cryptographic provenance) │
   telemetry,           │                                        │
   decisions')          ▼                                        │
              ENTITY LAYER (UFO-A: kinds/phases/roles/relators;  │
                  identity resolution scoped to cognitive worlds)│
                        │                                        │
                        ▼                                        │
              ASSERTION LAYER (bitemporal claims; RDF 1.2 triple │
                  terms*; subjective opinions b,d,u,a via EBSL;  │
                  paraconsistent contradiction isolation)        │
                        │                                        │
                        ▼                                        │
              DECISION LAYER (preferences, risk profiles,        │
                  decision traces; branching-time simulation;    │
                  progressive autonomy: advisory→supervised→auto)│
                        │                                        │
                        ▼                                        │
              REASONING ENGINE (triage → test-time compute /     │
                  PRM+MCTS → GraphRAG retrieval → MCP tools →    │
                  SSGM-governed memory writes)                   │
                        │                                        │
                        ▼                                        │
              CONTROL LAYER (deterministic; enforces constraints;│
                  decision record IS the action trigger) ────────┘
                        │           decision outcomes feed back
                        ▼           into the Content Layer
                  Applications / Humans (verification, calibration)
```
\* representation substrate still contested — see §4.

**Physical substrate (provisional):** R3's DIDP — Tulip-style serialization + Brooklin-style CDC + Scribe-style log ingestion; dual row/columnar storage; FoundationDB-style transactional catalog; runtime column lineage; ReBAC authorization; deterministic simulation testing.

**Design constants adopted from R5** (survive to 2040 regardless of substrate): neuro-symbolic cycle, distributed representations, embedded forward-deployed engineering loop, human-centric auditing.

## 2. Current Assumptions (post-Phase 1)

1. Value lives above commodity foundation models (unchanged, reinforced by all five docs).
2. Knowledge must be evidence-grounded, bitemporal, uncertainty-quantified, and contradiction-tolerant (R2).
3. Probabilistic systems advise; deterministic control layers execute (R1 P9, R4 orchestration).
4. Retrieval must be topological (graph), not purely geometric (vectors) — single-vector embeddings have a proven representational ceiling (R4).
5. Multi-agent structures require central orchestration; free choreography compounds errors quadratically (R1, R4).
6. Memory must be governed (SSGM-style ingestion/consolidation/retrieval control), never raw-append (R4, R5).

## 3. Remaining Unknowns

- Whether RDF 1.2 tooling is production-mature enough to carry the Assertion Layer (unverified).
- Cost model of subjective-logic propagation at graph scale (EBSL is algebraically cheap per-op, but fusion cascades are unanalyzed).
- Whether decay-based forgetting (R5) and institutional immunity / "never forget lessons" (R1 P24) can coexist — they pull in opposite directions.
- How the ontology-construction pipeline avoids circular dependence on LLM extraction quality (Bible weakness #2 is mitigated at the architecture level, unresolved at the pipeline level).

## 4. Conflicting Research (must be adjudicated in Phase 2)

| # | Conflict | Positions | Resolution path |
|---|---|---|---|
| C1 | **Knowledge substrate** | R2: RDF 1.2/RDF-star + OWL reasoning. R5: VSA hypervectors + hypergraph neural networks. | OQ-010. Working hypothesis: logical model (R2) and physical/computational encoding (R5) may be layerable — VSA as an index/compute plane over an RDF-star system of record. R6/R7 must test this. |
| C2 | **Ontology engineering stance** | R2: rich foundational ontology (UFO). R5: dismisses "hand-crafted Aristotelian ontology" as Palantir's failure mode. R1 anti-pattern 18 rejects manual knowledge acquisition. | Reconcile as: foundational ontology = small, fixed, hand-built upper level; domain ontology = learned/extracted, never hand-coded. Needs explicit treatment in R6. |
| C3 | **Forgetting** | R5: decay-based selective forgetting for tractability. R1 P24: permanent institutional immunity. | Likely resolution: forget raw episodes (Content-Layer compaction), never forget consolidated lessons (Assertion/Decision layers). Assign to R20. |
| C4 | **Where the LLM sits** | Manifesto v0: end of pipeline. R1/R4: LLM also mid-pipeline (extraction, summarization) but subjugated to the graph. | Resolved in favor of "LLM as replaceable organ at multiple sites, never the skeleton". Recorded as refinement of ADR-002. |

## 5. Weak Components / Weak Evidence

- **Evidence quality of Phase 1 itself (Risk R-1):** all five documents are LLM deep-research outputs. Citation quality is uneven — peer-reviewed work sits next to vendor marketing, Medium posts, Quora, and several very recent preprints that cannot be independently verified from here. R5 is the weakest (speculative by design), R3 the strongest (documented production systems). **No Provisional ADR may be promoted to Accepted without independent verification of its load-bearing citations.** This is itself a pleasing recursion: the project's first governance act is applying its own evidence-layer philosophy to its own inputs.
- Simulation/Prediction engines: still empty (no Phase 1 doc covered them beyond vision level).
- Entity Resolution: R2 gives a 3-stage filter (structural/relational/behavioral) at concept level only; no algorithmic depth until R8.

## 6. Missing Components (roadmap gaps discovered)

1. **Trust/Verification Layer** as a first-class component (ZKML, proof-carrying inference — R5) — not in the original component list.
2. **Authorization model** (ReBAC/Zanzibar — R3) — security was absent from the component list entirely.
3. **Vector-Symbolic substrate research** — needed to adjudicate C1.
4. **Human-AI interaction & uncertainty communication** (R1 P5/P25, anti-pattern 24) — no research slot owns UX of trust.

## 7. Research Priorities & Roadmap Adjustments

- **Proceed to Phase 2** with R6 (Universal Ontology Design) first; R6 must open by adjudicating C1 and C2.
- **Roadmap modification proposal RM-1** — add "Research 12b: Vector-Symbolic Knowledge Substrates" to Phase 2 (or early Phase 4). Reason: conflict C1 is the single largest architectural fork and cannot wait until Phase 4. Impact: decides the storage/compute plane for everything downstream. Dependencies: R6, R7. Priority: High.
- **Roadmap modification proposal RM-2** — add "Verifiable Inference & Trust Infrastructure" (ZKML, proof-carrying decisions) to Phase 5. Reason: R5 moat #2; regulatory trajectory. Priority: Medium.
- **Roadmap modification proposal RM-3** — add "Human-AI Decision Interaction" (uncertainty UX, trust calibration, progressive autonomy interfaces) to Phase 6/7. Reason: §6.4. Priority: Medium.
- **Standing action** — citation verification pass over R1–R5 load-bearing claims before Phase 2 ADR promotions.
