# Phase 4 — Reasoning Kernel: Research Prompts (R21–R25)

**Created:** 2026-07-22 · **Bible:** v0.5.3 · **Roadmap:** RM-4 (Phase 4 = Reasoning Kernel).

## Dependency & wave plan

- **Only R25 depends on R23.** R21, R22, R24 are independent of R23's verdict — they build on the already-settled substrate and can run anytime, in parallel.
- **R23 opens the phase** because its OQ-027 verdict (does causal/do-calculus semantics fit on the append-only RDF-star record, or need a dedicated causal layer?) shapes **R25 only**.
  - If R23 → "same substrate": R25 prompt runs as-is.
  - If R23 → "dedicated causal layer": R25's target representation gets revised (minor, not a rewrite).

**Recommended waves:**
- **Wave 1:** R23 alone (adjudicate the fork).
- **Wave 2 (parallel):** R21, R22, R24.
- **Wave 3:** R25 (after R23's verdict).

R21/R22/R24 may also run in parallel *with* R23 — they carry no re-work risk. Only R25 should wait.

---

## SHARED PREAMBLE (prepend to EACH prompt below)

```
You are a Chief Scientist contributing one research document to an ongoing program that is
designing a universal Decision Intelligence Platform. This is a RESEARCH document, not an
implementation guide. Cite established, verifiable literature (venue + year + authors);
explicitly flag any citation you cannot anchor. Compare architectures and give a reasoned
verdict — avoid generic startup advice.

The platform's SETTLED substrate (do not re-litigate; build ON it):
- System of Record: RDF-star + OWL, bitemporal Anchor+Delta ledger, APPEND-ONLY (no physical
  deletion; deltas are closed by transaction-time, anchors are immortal). Content is
  Merkle-DAG + rdf-canon + Ed25519 signed.
- Deductive engine: Warded Datalog± (PTIME, existential rules) + SHACL validation + PSL;
  DatalogMTL for metric/dense time. OWL-DL is NOT used as a live engine.
- Compute/index plane: VSA/HDC (hyperdimensional), used as a retrieve-and-rerank ACCELERATOR
  over the record, never as source of truth (single-vector representational ceiling accepted).
- Upper ontology: gUFO (OWL 2 DL) + UFO-L, ~100 fixed weight-1.0 classes + a governed
  machine-learned domain layer (meta-typing + OntoClean + non-prioritized belief-base revision).
- Uncertainty: Subjective Logic / EBSL (belief,disbelief,uncertainty,base-rate) + Dunn's
  Opinion Tetrahedron (adds conflict); paraconsistent facts via Belnap-Dunn/LET.
- Contradiction handling (C5 Separation Rule): schema/TBox conflict → belief revision (kernel
  contraction); fact/ABox conflict → paraconsistent isolation.
- Provenance: emergent as proof trees extracted from the Warded Datalog± chase / warded forest.
- SIGNATURE PATTERN ("determinism wrapping probabilism"): a deterministic, auditable spine
  (Datalog/SHACL/Lean) gates probabilistic (LLM/neural) organs at its periphery; every hand-off
  is wrapped in a PCAA/CAVA proof-carrying certificate. The LLM is a replaceable organ, never
  the skeleton.
- KNOWN LEADING RISK (OQ-023): Warded Datalog± parallelizes only for homomorphically
  decomposable rules; belief revision and non-decomposable inference force sequential execution.
  A recent spike showed raw graph SCAN is sub-second at 10^7 edges — so this risk lives in the
  SEMANTIC reasoning layer (chase termination, non-decomposable rules, belief-revision cascades),
  NOT storage. Address scale at this semantic level.

MANDATORY CLOSING SECTION titled "PROJECT UPDATE" containing: (1) key decisions with rationale;
(2) any conflicts with the settled substrate above and how you resolve or flag them; (3) new
open questions raised; (4) proposed ADR entries; (5) a self-assessed confidence rating with the
weakest citation named.
```

---

## R23 — Causal Reasoning + Substrate-Fit Fork  *(Wave 1, alone, FIRST)*

```
Topic: Causal Reasoning for the Decision Intelligence Platform — and the substrate-fit
adjudication that opens Phase 4 (the "Reasoning Kernel").

OPEN THE DOCUMENT with the decisive fork (call it OQ-027), analogous to the earlier
RDF-star-vs-VSA substrate fork:

  Can Pearl's causal hierarchy — associational (rung 1), interventional / do-calculus (rung 2),
  and the Structural Causal Model (SCM) machinery needed for rung 3 — be represented and
  computed DIRECTLY on our append-only, monotonic, bitemporal Warded Datalog± record; or does
  it require a DEDICATED causal representation/layer projected from the record?

Adjudicate this first and commit to a verdict, then design the causal-reasoning layer around it.

Cover:
1. Representing SCMs / causal DAGs and the do-operator in RDF-star; whether interventions
   (graph surgery / mutilation) can be expressed without violating append-only monotonicity
   (e.g., as new asserted worlds vs. mutation) — connect to the platform's "Recursive Worlds"
   model and gUFO:Situation.
2. Causal discovery from observational + interventional + temporal data (constraint-based,
   score-based, and functional/ANM methods); how DatalogMTL time and bitemporality help or hurt.
3. Identifiability, confounding, back-door/front-door, and how missing-at-random vs. audit-trail
   completeness interacts with our provenance (proof trees).
4. Propagating Subjective-Logic/EBSL uncertainty through causal estimates; causal claims as
   paraconsistent, revisable assertions under the C5 Separation Rule.
5. Complexity/decidability of causal query answering over Warded Datalog±, and its effect on the
   OQ-023 sequential-scale risk (causal inference is heavier than the chase).

Deliverable: a verdict on OQ-027 (same-substrate vs. dedicated-layer, with the deciding
criteria), the chosen causal representation, and the discovery + inference pipeline. Note
explicitly what this decision forces onto R25 (Counterfactual Reasoning).
```

---

## R21 — Graph Reasoning  *(Wave 2, parallel)*

```
Topic: Graph Reasoning over the RDF-star knowledge graph — the deductive/inferential core of
the Reasoning Kernel.

Cover:
1. Multi-hop / path reasoning and ontology-mediated query answering (OMQA) under Warded
   Datalog± existential rules; the "Recursive Worlds" RDF-star model as the reasoning domain.
2. The division of labour between the deterministic Datalog± chase (source of truth) and the
   VSA/HDC plane as a retrieve-and-rerank accelerator for candidate paths/subgraphs — including
   graph-neural reasoning (GNN / relational) strictly as an approximate index, re-verified by the
   symbolic engine. Address the single-vector representational ceiling.
3. Reasoning in the presence of paraconsistent (Belnap-Dunn/LET) facts and Opinion-Tetrahedron
   conflict — how deduction proceeds without explosion.
4. Provenance as proof trees from the chase for every derived edge; how to keep derivations
   auditable and cacheable.
5. Scale under OQ-023: which reasoning patterns are homomorphically decomposable (parallelizable)
   vs. sequential; materialization vs. query-time trade-offs; incremental/streaming maintenance
   under the append-only Anchor-Delta ledger.

Deliverable: the graph-reasoning architecture, the symbolic/VSA/neural boundary with re-
verification contract, and a decomposability analysis mapped to OQ-023.
```

---

## R22 — Neuro-Symbolic Full-Loop Reasoning  *(Wave 2, parallel)*

```
Topic: The full neuro-symbolic REASONING loop — how neural/LLM organs and the symbolic
Datalog/SHACL/Lean spine interleave to reason (beyond extraction), governed by
"determinism wrapping probabilism."

Cover:
1. Integrating the three inference modes — deduction (Datalog± chase), induction (learning
   rules/patterns for the governed domain layer), and abduction (hypothesis generation) — into
   one loop; which organ owns which mode and where LLMs sit.
2. Certified hand-offs: how a neural proposal becomes an admissible symbolic assertion only
   through a PCAA/CAVA proof-carrying certificate; failure/rejection paths; preventing
   compounding error across iterated neuro-symbolic steps.
3. Differentiable/soft reasoning vs. hard symbolic reasoning: when each is appropriate, and how
   learned rules are compiled INTO the governed layer (with OntoClean + non-prioritized belief
   revision gating), never bypassing it.
4. Neuro-symbolic verification: LLM critics as adversarial evidence only, never as judge; Lean 4
   / SHACL as the arbiter; interaction with Subjective-Logic confidence.
5. The reasoning loop's cost/latency profile and its dependence on the deterministic-spine
   assumption (that certificate checks are deterministic and never silently invoke an LLM).

Deliverable: the neuro-symbolic control architecture, the deduction/induction/abduction
assignment, the certified hand-off contract, and the rule-compilation governance path.
```

---

## R24 — Constraint Solving & Constraint-Based Reasoning  *(Wave 2, parallel)*

```
Topic: Constraint Solving as a reasoning mode in the Reasoning Kernel (this is reasoning-layer,
NOT the Phase-5 optimization engine — draw that boundary explicitly).

Cover:
1. Integrating constraint reasoning — CP, SMT (e.g., Z3-class), and Answer Set Programming
   (clingo-class) — with the Warded Datalog± deductive spine: which problems stay in Datalog±
   vs. hand off to a dedicated solver, and how results return as certified assertions.
2. Enforcing HARD constraints at reasoning time: UFO-L obligations and immortal safety anchors
   as inviolable constraints; how the C5 Separation Rule interacts (a constraint violation is a
   schema conflict → belief revision, or a fact conflict → isolation?).
3. Constraint-based abduction and consistency/repair (minimal repairs under SHACL), and their
   relationship to non-prioritized belief-base revision.
4. Decidability, termination, and worst-case complexity of the combined Datalog± + solver
   setup; effect on OQ-023; when to precompile constraints vs. solve at query time.
5. Carrying Subjective-Logic uncertainty and provenance (proof trees) through constraint
   results.

Deliverable: the constraint-reasoning architecture, the Datalog±-vs-dedicated-solver boundary
rule, the hard-constraint enforcement model, and the reasoning-vs-optimization line for Phase 5.
```

---

## R25 — Counterfactual Reasoning  *(Wave 3, FINAL — locked to R23's Option B verdict)*

```
Topic: Counterfactual Reasoning (Pearl's rung 3) for the platform.

SETTLED PREMISE (from R23 / ADR-031 / ADR-032 — do not re-open; build ON it):
R23 resolved OQ-027 in favour of a DEDICATED CAUSAL PROJECTION LAYER (Option B). The append-only
bitemporal Warded Datalog± record is strictly monotone and is NEVER mutated. Causal/counterfactual
computation runs on a TRANSIENT, in-memory "mutilated" causal sub-graph projected from the record
(a few hundred nodes filtered from the proof forest), and results are handed back through
CAVA/PCAA certificates. SCM variables are gUFO:Quality/IntrinsicMode; causal edges are RDF-star
embedded triples carrying EBSL tensors + structural equations; interventions are recorded as new
gufo:Situation successors (gufo:historicallyDependsOn), never as deletions.

R23 already fixed the mechanism skeleton: R25 is a purely SYMBOLIC three-step solver over the
projection layer with ZERO database write load —
  (1) Abduction: query factual observations over the bitemporal record; use the extracted proof
      trees to update the EBSL opinions of the exogenous noise variables U.
  (2) Action: in the projected graph, suspend all structural equations feeding X and force X := x'.
  (3) Deduction: propagate the updated U and the new X forward through the acyclic projected
      equations to obtain the counterfactual EBSL distribution over the target Y.

Your job is to fully specify this solver and its guarantees. Cover:
1. The three-step solver in depth: twin-network formulation vs. abduction-action-prediction over
   the projection layer; how the projected "possible world" is represented as a gUFO:Situation
   branch of the Recursive Worlds model; nested and path-specific counterfactuals; how multiple
   counterfactual queries reuse or invalidate a projection.
2. Exploiting the bitemporal Anchor-Delta ledger: which counterfactual queries ("had delta X been
   closed at transaction-time T…", "had the valid-time interval differed…") become natural because
   history is preserved and never deleted; precisely what the transaction-time vs. valid-time
   distinction enables (retrospective counterfactuals) and forbids (no retroactive mutation).
3. Counterfactual provenance: proof trees for counterfactual conclusions that live in the
   projection layer; how the audit trail distinguishes FACTUAL derivations (on the record) from
   COUNTERFACTUAL ones (on a projection), and how the projection's result is sealed back with a
   CAVA/PCAA certificate WITHOUT contaminating the monotone record.
4. Interaction with paraconsistency (Belnap-Dunn/LET) and EBSL/Opinion-Tetrahedron uncertainty:
   propagating belief/disbelief/uncertainty/conflict through the abduction and deduction steps
   (Subjective Bayes' Theorem for the backward step); counterfactuals over conflicting or missing
   evidence (tie to R23's m-graph recoverability) without logical explosion.
5. Identifiability and honesty limits: when a counterfactual is NOT identifiable (unobserved
   confounding, non-recoverable missingness, unidentified functional form); the abstention rule
   that routes an ungroundable counterfactual to progressive-autonomy gating (refuse-and-explain)
   rather than emitting an overconfident answer; how this reads off the ID-algorithm FAIL / hedge
   signal from R23.

Deliverable: the full counterfactual-reasoning specification over the Causal Projection Layer —
the three-step symbolic solver with its EBSL propagation, the bitemporal-ledger query model, the
factual-vs-counterfactual provenance separation, and the abstention/gating rules for
ungroundable counterfactuals. Close by stating what Phase 4's Architecture Review must check
(loop closure between R21–R24 and R25).
```
