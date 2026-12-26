# Phase 5 — Decision Intelligence: Research Prompts (R26–R33)

**Created:** 2026-07-23 · **Bible:** v0.6.1 · **Roadmap:** RM-4 (Phase 5 = Decision Intelligence, the DECISION layer of the four-layer world model).

Phase 4 (the Reasoning Kernel) settled *what is true* and *what would happen if* (Pearl rungs 1–3). Phase 5 settles **what we should do**: objectives, value of information, forecasting, simulation, optimization, trade-offs, scenarios, strategy, and strategic interaction. The reasoning-vs-decision line R24 drew is now load-bearing: **the kernel decides what is TRUE; Phase 5 decides what is BEST.**

## Dependency & wave plan

- **R26 opens the phase alone.** It adjudicates the Phase-5 opening fork (OQ-033: unified Decision-Model IR vs. federated per-engine adapters) and defines the utility / value-of-information spine that every downstream engine plugs into. It builds ON R18 (S-VoPI), it does not re-derive it.
- **Only the capstone (R31) truly depends on the others.** The four compute engines (R27–R30) depend on R26's IR verdict the way R25 depended on R23 — a *minor integration-contract* tweak at worst, not a rewrite — so they may run in parallel with R26 at low re-work risk. Game Theory (R32) and the Scale slot (R33) are cross-cutting and independent. The Scenario+Strategic capstone (R31) consumes all of them and runs **last**, mirroring R25.

**Recommended waves:**
- **Wave 1:** R26 alone (adjudicate OQ-033; fix the utility/VoI spine).
- **Wave 2 (parallel):** R27 Forecasting, R28 Simulation, R29 Optimization, R30 Multi-objective.
- **Wave 3 (parallel):** R32 Game Theory, R33 Distributed & Scalable Reasoning (the dedicated OQ-023 slot).
- **Wave 4:** R31 Scenario & Strategic Planning (capstone — synthesizes R27–R30 + R32).

R27–R30, R32, R33 carry no mutual re-work risk and may all run alongside R26; only R31 must wait.

**ADR numbering continues at ADR-042+; new open questions at OQ-033+.** Source documents habitually self-number ADRs/OQs into ranges already occupied (Phase 4 collided on 009/010/015/016/026/027) — **renumber on integration**, do not trust the doc's numbers.

---

## SHARED PREAMBLE (prepend to EACH prompt below)

```
You are a Chief Scientist contributing one research document to an ongoing program that is
designing a universal Decision Intelligence Platform. This is a RESEARCH document, not an
implementation guide. Cite established, verifiable literature (venue + year + authors);
explicitly flag any citation you cannot anchor. Compare architectures and give a reasoned
verdict — avoid generic startup advice.

You are designing the DECISION layer. The layers beneath you are SETTLED. Do not re-litigate
them; build ON them.

SETTLED SUBSTRATE (System of Record + Reasoning Kernel):
- System of Record: RDF-star + OWL, bitemporal Anchor+Delta ledger, APPEND-ONLY (no physical
  deletion; deltas close by transaction-time, anchors are immortal). Content is Merkle-DAG +
  rdf-canon + Ed25519 signed. The record is strictly MONOTONE and is NEVER mutated.
- Deductive spine: Warded Datalog± (PTIME, existential rules) + SHACL + PSL; DatalogMTL for
  metric/dense time. Provenance is emergent proof trees from the warded chase.
- Compute/index plane: VSA/HDC as a retrieve-and-rerank ACCELERATOR over the record (WardedRewrite
  query rewriting, Binary Spatter Codes), never source of truth.
- Upper ontology: gUFO (OWL 2 DL) + UFO-L, ~100 fixed weight-1.0 classes + a governed learned
  domain layer (meta-typing + OntoClean + non-prioritized belief-base revision).
- Uncertainty: Subjective Logic / EBSL (belief,disbelief,uncertainty,base-rate) + Dunn's Opinion
  Tetrahedron (adds conflict); paraconsistent facts via Belnap-Dunn/LET. Contradiction handling is
  the C5 Separation Rule: schema/TBox conflict -> belief revision (kernel contraction); fact/ABox
  conflict -> paraconsistent isolation.
- Reasoning Kernel (Phase 4, SETTLED): a dual-process neuro-symbolic loop (System-1 neural
  proposal / System-2 symbolic verification via C-ABL + ABL-Refl); bimodal constraint solving that
  hands hard sub-problems to dedicated solvers (SMT/Z3-class, ASP/clingo-class) and returns
  certified assertions; and a DEDICATED CAUSAL PROJECTION LAYER for Pearl rungs 2-3 — do-calculus
  graph surgery and a 3-step symbolic counterfactual solver (abduction-action-prediction) run on a
  TRANSIENT sub-graph projected from the record, interventions recorded as new gufo:Situation
  successors, results sealed back via certificate. The kernel answers "what is TRUE / what WOULD
  happen if." You answer "what we SHOULD do." (Boundary from ADR-038: reasoning != optimization.)

TWO SIGNATURE META-PATTERNS you must honour (both already confirmed 4x across Phases 1-4):
1. "Determinism wrapping probabilism": a deterministic, auditable spine (Datalog/SHACL/Lean) gates
   probabilistic (LLM/neural/statistical) organs at its periphery; every hand-off is wrapped in a
   PCAA/CAVA proof-carrying certificate. The optimizer, forecaster, simulator, and game solver are
   replaceable ORGANS, never the skeleton.
2. "Project out of the monotone record for a foreign compute regime": heavy specialized computation
   (VSA plane, Causal Projection Layer) runs on a transient projection FROM the record, never on the
   record itself, and hands results back as certified new assertions. A DECISION ENGINE IS ANOTHER
   SUCH FOREIGN REGIME. Your default: project the decision model out, solve it in the foreign
   solver, seal the result back as a certificate, and record the resulting decision as a new
   DECISION-layer assertion / gufo:Situation successor — never as a mutation.

KNOWN OPEN RISKS you inherit (address, do not ignore):
- OQ-023 (LEADING scalability risk): Warded Datalog± + belief revision parallelize only for
  homomorphically decomposable rules; non-decomposable inference forces sequential execution. A
  spike showed raw SCAN is sub-second at 10^7 edges, so the risk lives in the SEMANTIC reasoning
  layer, not storage. R33 owns this directly; every other doc must flag where its engine inherits it.
- OQ-032: a spike FALSIFIED the "few-hundred-node" causal-projection premise — the projected
  sub-graph is the ancestor set (~50% of a sparse graph, growing with N). Any decision engine that
  projects out of the record inherits the same unbounded-projection risk and needs a bounding
  invariant (decision-relevance gamma-pruning from R18 / horizon caps / sparsification).

MANDATORY CLOSING SECTION titled "PROJECT UPDATE" containing: (1) key decisions with rationale;
(2) any conflicts with the settled substrate above and how you resolve or flag them; (3) new open
questions raised; (4) proposed ADR entries; (5) a self-assessed confidence rating with the weakest
citation named.
```

---

## R26 — Decision Theory + Decision-Substrate Fork  *(Wave 1, alone, FIRST)*

```
Topic: Decision Theory for the Decision Intelligence Platform — and the substrate-fit
adjudication that OPENS Phase 5 (the "Decision layer").

OPEN THE DOCUMENT with the decisive fork (call it OQ-033), analogous to the earlier RDF-star-vs-VSA
(OQ-010) and same-substrate-vs-causal-layer (OQ-027) forks:

  Should every Phase-5 decision engine (forecasting, simulation, optimization, multi-objective,
  game theory) compile into ONE unified, solver-agnostic Decision-Model intermediate representation
  (a "Decision IR": objectives, decision variables, actions, uncertainties, constraints, utilities)
  projected once from the record — OR should each engine get its own bespoke projection/adapter with
  no shared IR? Weigh auditability, provenance uniformity, and the "project out of the monotone
  record" meta-pattern against the impedance mismatch of forcing MILP, Monte-Carlo, and game solvers
  through one representation.

Adjudicate this first and commit to a verdict, then design the decision-theoretic spine around it.

Cover:
1. Utility representation on the substrate: von Neumann-Morgenstern / multi-attribute utility;
   where utilities and preferences LIVE (gUFO:Quality / DECISION-layer assertions), how they are
   governed and revised (belief revision over preferences), and how they carry EBSL/Opinion-
   Tetrahedron uncertainty rather than crisp scalars.
2. Value of Information as the spine: BUILD ON R18's S-VoPI (do not re-derive it) — generalize it to
   value of information / value of computation / value of experimentation that decides WHICH
   forecast, simulation, or causal query (Phase-4 kernel) is worth running next. This is the control
   signal that ties the decision layer back to the reasoning kernel and to OQ-023/OQ-032 budgeting.
3. Decisions under the four-layer model: a decision as a first-class DECISION-layer object; the act
   of deciding recorded as a new gufo:Situation successor (never a mutation); decision provenance as
   proof trees linking the chosen action to the evidence, utilities, and kernel outputs that
   justified it.
4. Sequential decisions & the autonomy loop: MDP/POMDP framing over the Recursive Worlds model;
   how progressive-autonomy gating and the refuse-and-explain rule (from R25) apply when the
   decision itself is unidentifiable or under-determined; bounded rationality and satisficing as
   first-class, not failure.
5. Normative vs. descriptive vs. prescriptive stance: where the platform is strictly normative
   (auditable expected-utility maximization) and where it must model human/organizational
   descriptive biases as DATA about the deciders without adopting them.

Deliverable: a verdict on OQ-033 (unified Decision IR vs. federated adapters, with deciding
criteria), the utility + VoI spine, the decision-as-Situation recording model, and an explicit
statement of what this decision forces onto R27-R32 (the engines and the capstone).
```

---

## R27 — Probabilistic Forecasting  *(Wave 2, parallel)*

```
Topic: Probabilistic Forecasting for the platform — quantified, calibrated belief about future
states that feeds the decision spine. (Named "Forecasting," NOT "Prediction": the deliverable is a
calibrated distribution with uncertainty, never a point estimate.)

Cover:
1. The forecaster as a foreign compute organ under "determinism wrapping probabilism": statistical/
   ML/foundation-model forecasters propose distributions; the deterministic spine gates them; the
   forecast enters the record only as a certified DECISION-layer assertion carrying its own EBSL
   opinion and calibration evidence — never as ground truth.
2. Calibration as a hard contract: conformal prediction / calibrated intervals, proper scoring
   rules, and how a forecast's Subjective-Logic uncertainty is derived from its empirical
   calibration rather than asserted; back-testing and drift detection over the bitemporal ledger
   (transaction-time-honest "what did we believe then").
3. Fusing forecasts with the causal kernel: reconciling associational forecasts (rung 1) with
   interventional/counterfactual estimates (Phase-4 Causal Projection Layer) — when a forecast must
   be a do-conditioned forecast (policy forecasting) rather than a purely observational one, and how
   the two are kept distinct in provenance.
4. Hierarchical / multi-horizon / multi-entity forecasts over the graph: coherence and
   reconciliation across the entity hierarchy; propagating forecast uncertainty into VoI (R26) so
   the decision layer knows when a forecast is too uncertain to act on.
5. Cost, latency, and OQ-023 exposure: which forecasting workloads project cleanly out of the record
   and which inherit the unbounded-projection (OQ-032) and sequential-scale (OQ-023) risks;
   streaming/incremental re-forecasting under the append-only Anchor-Delta ledger.

Deliverable: the forecasting architecture, the calibration-to-EBSL contract, the observational-vs-
interventional forecast separation, and the VoI hand-off to R26.
```

---

## R28 — Simulation  *(Wave 2, parallel)*

```
Topic: Simulation for the platform — generating and evaluating possible futures/worlds to support
decisions, and the choice of simulation MODEL FAMILY.

OPEN by committing to a simulation model-family strategy: discrete-event, system-dynamics,
agent-based, and Monte-Carlo over Structural Causal Models — which are first-class, which are
adapters, and how the platform picks per problem. Justify the choice; avoid "support everything."

Cover:
1. Simulation as projection (meta-pattern 2): a simulation is a transient projected world (a
   gufo:Situation branch of the Recursive Worlds model), NEVER a mutation of the record; simulated
   trajectories seal back as certified DECISION-layer evidence, clearly tagged simulated-not-actual
   (reuse R25's factual-vs-counterfactual provenance isolation so simulated worlds cannot contaminate
   the monotone record).
2. SCM-driven simulation: reusing the Phase-4 Causal Projection Layer's structural equations to run
   Monte-Carlo over interventions and counterfactual policies; the relationship between a
   counterfactual (R25, single alternative world) and a simulation (a DISTRIBUTION over alternative
   worlds); shared machinery and where they diverge.
3. Calibration & validity: how a simulation is validated against the record's history (bitemporal
   back-simulation), how its output uncertainty becomes an EBSL opinion, and how model-form
   uncertainty (wrong model family) is represented honestly rather than hidden.
4. Feeding the decision spine: simulation as a VoI-priced information source (R26) and as the
   evaluation engine for candidate actions from optimization (R29) and strategies (R31); digital-
   twin-style what-if loops governed by progressive-autonomy gating.
5. Scale & fidelity trade-offs: variance reduction, surrogate/emulator models (with the VSA plane
   as a candidate accelerator, re-verified symbolically), and OQ-023/OQ-032 exposure for large-scale
   agent-based or high-dimensional Monte-Carlo runs.

Deliverable: the simulation architecture, the committed model-family strategy, the simulated-world
provenance-isolation contract, and the counterfactual-vs-simulation boundary with R25.
```

---

## R29 — Optimization  *(Wave 2, parallel)*

```
Topic: Optimization for the platform — the "what is BEST" engine that turns a decision model into a
recommended action. Draw the reasoning-vs-optimization boundary explicitly (R24/ADR-038 put
constraint SOLVING in the kernel to establish what is FEASIBLE/TRUE; optimization here selects the
BEST feasible action).

Cover:
1. The optimization engine as a foreign solver under both meta-patterns: MILP/MINLP/convex/global
   and metaheuristic solvers as gated organs; the decision model projects out of the record (per
   R26's IR verdict), the solver runs externally, and the recommended action returns as a certified
   DECISION-layer assertion with an optimality/gap certificate — never a silent black-box output.
2. Optimization UNDER uncertainty: stochastic programming, robust and distributionally-robust
   optimization, and chance constraints driven by R27's calibrated forecasts and R28's simulations;
   how EBSL uncertainty on inputs becomes a robustness requirement on the solution, not an ignored
   assumption.
3. Hard vs. soft constraints at decision time: UFO-L obligations and immortal safety anchors as
   INVIOLABLE constraints the optimizer may never trade away (tie to R24's hard-constraint model and
   the C5 Separation Rule); soft/preference constraints as penalized objectives; certified
   infeasibility and repair when no action satisfies the hard set.
4. Provenance & auditability of a recommendation: proof/optimality certificates, sensitivity/shadow-
   price analysis exposed as explanation, and the refuse-and-explain path when the problem is
   unbounded, infeasible, or the optimality gap is too large to act on.
5. Decidability, worst-case complexity, and OQ-023/OQ-032 exposure: which problems stay tractable,
   when to precompute vs. solve at decision time, warm-starting from the append-only history, and
   how projection size (OQ-032) bounds solvable model size.

Deliverable: the optimization architecture, the reasoning-vs-optimization boundary, the
optimization-under-uncertainty pipeline fed by R27/R28, the hard-constraint inviolability model, and
the recommendation-certificate contract.
```

---

## R30 — Multi-Objective Decision-Making  *(Wave 2, parallel)*

```
Topic: Multi-objective and multi-stakeholder decision-making — reconciling conflicting objectives
into a defensible, auditable choice. (This is the preference/trade-off counterpart to R29's solving;
keep the boundary with R26's utility spine explicit.)

Cover:
1. Pareto reasoning on the substrate: representing objectives, the Pareto frontier, and dominance as
   first-class DECISION-layer objects; scalarization (weighted-sum, Chebyshev, epsilon-constraint)
   vs. interactive/a-posteriori methods, and which the platform commits to; carrying EBSL
   uncertainty so the frontier itself is uncertain, not a crisp curve.
2. Preference elicitation & governance: eliciting and revising stakeholder weights/preferences as
   governed, versioned assertions (belief revision over preferences, tie to R26); distinguishing a
   preference (a deciderside DATA point) from a fact; auditable provenance of "why this weighting."
3. Multi-stakeholder aggregation & fairness: social-choice/aggregation methods, their impossibility
   results (state them honestly), fairness/equity constraints as hard vs. soft, and how conflict
   among stakeholders maps onto the Opinion-Tetrahedron conflict dimension and the C5 Separation
   Rule rather than being averaged away.
4. Trade-off transparency & abstention: presenting the frontier and the chosen point with a
   defensible rationale; refuse-and-explain / progressive-autonomy gating when objectives are
   incommensurable or the choice is value-laden beyond the platform's mandate.
5. Interaction with R29 and R31: how multi-objective structure enters the optimizer (R29) and how a
   chosen frontier point feeds strategy selection (R31); OQ-023/OQ-032 exposure of frontier
   enumeration at scale.

Deliverable: the multi-objective architecture, the committed scalarization/interaction strategy, the
preference-as-governed-assertion model, the aggregation+fairness treatment, and the abstention rule
for incommensurable trade-offs.
```

---

## R32 — Game Theory & Strategic Interaction  *(Wave 3, parallel)*

```
Topic: Game theory and multi-agent strategic interaction — deciding when other decision-makers
react to our decisions, so the "best action" is an equilibrium/strategy, not a fixed optimum.

Cover:
1. Representing games on the substrate: players, information sets, strategies, and payoffs as
   DECISION-layer objects projected from the record; when a decision problem must be modelled as a
   game (strategic interdependence) rather than a single-agent optimization (R29) — the decision
   test that routes a problem to R32 vs. R29.
2. Solution concepts & their honesty limits: Nash / correlated / Bayesian / sequential equilibria,
   their existence and multiplicity problems (state them), and how equilibrium UNCERTAINTY and
   selection ambiguity map onto EBSL/Opinion-Tetrahedron and the refuse-and-explain rule rather than
   a false single answer.
3. Games with uncertainty & causality: incomplete-information games fed by R27 forecasts about
   opponents; using the Causal Projection Layer (Phase 4) to model how opponents respond to our
   interventions (mechanism design / strategic do-reasoning); opponent models as governed, revisable
   beliefs, not fixed assumptions.
4. Dynamic & repeated interaction: repeated games, reputation, and commitment over the bitemporal
   ledger (history is preserved, so credible commitment and reputation are auditable); tie to the
   sequential-decision/MDP framing from R26.
5. Adversarial robustness & safety: strategic manipulation of the platform's own inputs as a threat
   model; UFO-L obligations and safety anchors as inviolable even against a strategic adversary;
   OQ-023/OQ-032 exposure of large game trees / equilibrium computation.

Deliverable: the game-theoretic architecture, the single-agent-vs-game routing test, the
equilibrium-uncertainty honesty model, the causal/opponent-response integration with Phase 4, and
the adversarial-safety treatment.
```

---

## R33 — Distributed & Scalable Reasoning  *(Wave 3, parallel — the dedicated OQ-023 slot)*

```
Topic: Distributed and scalable execution of the reasoning kernel and the decision engines — the
dedicated resolution track for OQ-023 (and OQ-032), the platform's leading standing risk. This is a
SCALABILITY-architecture document, not a new reasoning mode: take the settled kernel + decision
layer as given and make them run at scale without breaking their guarantees.

SETTLED PREMISE (do not re-open): Warded Datalog± + belief revision parallelize cleanly ONLY for
homomorphically decomposable rules; non-decomposable inference and belief-revision cascades force
sequential execution. A spike confirmed raw graph SCAN is sub-second at 10^7 edges, so the bottleneck
is the SEMANTIC layer (chase termination, non-decomposable rules, belief revision, causal projection),
NOT storage. A second spike FALSIFIED the "few-hundred-node" causal-projection premise (projection =
ancestor set, ~50% of a sparse graph, growing with N -> OQ-032).

Cover:
1. A decomposability taxonomy: classify the kernel's and decision engines' workloads (chase,
   belief revision, SHACL/PSL, causal projection, optimization, simulation) by whether they are
   homomorphically decomposable / embarrassingly parallel / irreducibly sequential; make the
   sequential core as small as possible.
2. Distribution strategies for the decomposable majority: graph partitioning, the VSA plane as a
   distributed retrieve-and-rerank index, incremental/streaming maintenance under the append-only
   Anchor-Delta ledger (DRedMTL-style), and query-time vs. materialization trade-offs at scale —
   WITHOUT violating monotonicity or provenance.
3. Bounding the sequential core & projections (OQ-032): decision-relevance gamma-pruning (from R18),
   ancestor-horizon caps, and SCM/graph sparsification to keep causal and decision projections
   bounded; approximate-then-verify schemes where an approximate distributed pass is re-certified by
   a smaller exact sequential pass (determinism wrapping probabilism, applied to scale).
4. Consistency, provenance, and certificates under distribution: how proof trees and CAVA/PCAA
   certificates compose across partitions/nodes; bitemporal consistency and belief-revision
   cascades across a distributed record without a global lock; failure/partition semantics.
5. Honest limits: where the platform must degrade gracefully or refuse rather than silently return a
   stale/partial answer at scale; the residual sequential floor that cannot be parallelized and its
   practical size envelope.

Deliverable: the distributed-execution architecture, the decomposability taxonomy, the OQ-032/OQ-023
bounding-and-certification strategy, and an explicit statement of the residual sequential floor —
i.e. how far this de-risks the platform's leading scalability bet and what remains for Phase 6 infra.
```

---

## R31 — Scenario & Strategic Planning  *(Wave 4, FINAL — capstone, consumes R27–R30 + R32)*

```
Topic: Scenario planning and strategic planning — the capstone that composes forecasting (R27),
simulation (R28), optimization (R29), multi-objective trade-offs (R30), and strategic interaction
(R32) into a coherent, revisable strategy over time. This closes the DECISION layer.

SETTLED PREMISE (build ON, do not re-open): R26 fixed the utility + Value-of-Information spine and
the OQ-033 Decision-IR verdict; R27-R30 and R32 are the engines; you orchestrate them. A strategy is
a governed, versioned DECISION-layer object recorded as gufo:Situation successors on the monotone
record — never a mutation.

Cover:
1. Scenario construction over the Recursive Worlds model: generating a small, decision-relevant set
   of coherent future scenarios (driven by R27 forecasts + R28 simulations + R32 opponent responses)
   rather than an intractable world-enumeration; how scenarios are represented as gufo:Situation
   branches and priced by VoI (R26) so only decision-relevant scenarios are elaborated (a direct
   OQ-032 bounding mechanism at the strategy layer).
2. Robust & adaptive strategy: strategies that are robust across scenarios (tie to R29's robust
   optimization) and adaptive strategies with real-options / contingent decision points; how the
   plan encodes "what we will do IF" as first-class branch commitments auditable over the bitemporal
   ledger.
3. Strategy as a closed loop with the autonomy cycle: plan -> act -> observe -> revise, where
   observation updates the record, belief revision updates the beliefs, and the strategy is re-
   evaluated; how progressive-autonomy gating decides which strategic moves execute autonomously vs.
   escalate, and where refuse-and-explain fires on an ungroundable strategic choice.
4. Consistency & provenance across the composition: keeping forecasts, simulations, optimizations,
   trade-offs, and game analyses mutually consistent and jointly auditable inside one strategy; a
   strategy's proof tree linking every commitment back to the kernel evidence and decision certificates
   that justified it; how conflict among the engines (Opinion-Tetrahedron conflict) is surfaced, not
   averaged away.
5. Long-horizon honesty & OQ-023/OQ-032 exposure: deep-uncertainty methods (assumption-based
   planning, exploratory modelling) where probabilities are not credibly known; explicitly marking
   the horizon beyond which the platform will not assert a strategy; the compute envelope of full
   strategic composition at scale.

Deliverable: the scenario+strategic-planning architecture composing R27-R30+R32, the strategy-as-
governed-Situation model, the adaptive closed-loop with the autonomy cycle, and the cross-engine
consistency+provenance contract. CLOSE by stating what the Phase 5 Architecture Review must check:
loop closure across R26-R33, the DECISION layer now complete atop the four-layer world model, and
readiness to enter Phase 6 (Infrastructure).
```
