# Phase 6 — Infrastructure: Research Prompts (R34–R41)

**Created:** 2026-07-24 · **Bible:** v0.7.1 · **Roadmap:** Phase 6 (was Phase 5 pre-RM-4). Deepens RM-2 ("Verifiable Inference & Trust Infrastructure", partially executed as ADR-019).

Phases 1–5 specified **what the system knows, how it reasons, and how it decides** — the four-layer world model is complete end-to-end (CONTENT→ENTITY→ASSERTION→DECISION). Every one of those layers has been designed against an *assumed* substrate. Phase 6 settles the substrate itself: **how this actually runs — physically, distributedly, securely, verifiably, and at what cost.**

This phase differs from every prior one in a way that must shape the prompts: **it inherits empirical results, not just open questions.** Spikes S1–S7b have already falsified two premises (S4's projection size, S7's certificate sufficiency) and confirmed two mechanisms (S1's sub-second scan, S7's 0-call deterministic spine). Phase 6 documents are held to those measurements.

## Dependency & wave plan

- **R34 opens the phase alone.** It adjudicates the Phase-6 opening fork (OQ-044: reasoning-native engine vs. disaggregated lakehouse) and fixes the distribution/consistency model. Every physical-layer document downstream inherits its verdict — a bespoke storage engine and a commodity-lakehouse deployment are not the same research problem.
- **Wave 2 (R35–R38) are the four substrate pillars** — ingestion, storage/execution, security, verifiability. They are mutually independent and each depends on R34 only through an integration contract, so they may run in parallel with R34 at low re-work risk (same relationship R27–R30 had to R26).
- **Wave 3 (R39, R40) are cross-cutting and empirically anchored.** R39 is the dedicated **OQ-043** slot (certificate authoring), exactly as R33 was the dedicated OQ-023 slot — it is the one document with hard spike data to answer to. R40 (observability/evaluation) needs to know what the pillars emit, so it runs after Wave 2 rather than alongside it.
- **R41 is the capstone and runs LAST.** It synthesizes all seven into a reference deployment, a capacity model, and a cost-per-decision economic argument.

**Recommended waves:**
- **Wave 1:** R34 alone (adjudicate OQ-044; fix the distribution/consistency model).
- **Wave 2 (parallel):** R35 Streaming & Ingestion, R36 Storage Engines & Query Execution, R37 Security/Authorization/Multi-Tenancy, R38 Verifiable Inference & Trust.
- **Wave 3 (parallel):** R39 Certificate Engineering (the dedicated OQ-043 slot), R40 Observability, Evaluation & Operations.
- **Wave 4:** R41 Deployment, Elasticity & Cost Architecture (capstone).

**ADR numbering continues at ADR-066+; new open questions at OQ-044+.** Source documents habitually self-number ADRs/OQs into ranges already occupied — this has happened in *every* prior wave (Phase 4 collided on 009/010/015/016/026/027; Phase 5 collided on 041-042, 044-046, 049-050 with two documents claiming the same range). **Renumber on integration; do not trust the doc's numbers.**

---

## SHARED PREAMBLE (prepend to EACH prompt below)

```
You are a Chief Scientist contributing one research document to an ongoing program that is
designing a universal Decision Intelligence Platform. This is a RESEARCH document, not an
implementation guide. Cite established, verifiable literature (venue + year + authors);
explicitly flag any citation you cannot anchor. Compare architectures and give a reasoned
verdict -- avoid generic startup advice and vendor marketing narratives.

You are designing the INFRASTRUCTURE layer. Everything above you is SETTLED across five completed
research phases. Do not re-litigate it; make it RUN.

SETTLED SUBSTRATE (do not redesign; your job is to physically realize it):
- System of Record: RDF-star + OWL, bitemporal Anchor+Delta ledger, APPEND-ONLY (no physical
  deletion; deltas close by transaction-time, anchors are immortal). Content is Merkle-DAG +
  rdf-canon + Ed25519 signed. The record is strictly MONOTONE and is NEVER mutated. Every
  architectural choice you make must preserve monotonicity and auditability.
- Deductive spine: Warded Datalog+- (PTIME, existential rules) + SHACL + PSL; DatalogMTL for
  metric/dense time, with DRed/DRedMTL incremental view maintenance. Provenance is emergent proof
  trees from the warded chase -- it is not a separate log to be bolted on.
- Compute/index plane: VSA/HDC as a retrieve-and-rerank ACCELERATOR over the record (WardedRewrite
  query rewriting, Binary Spatter Codes), never source of truth. Capacity cliff measured at
  D=10k => ~250-500 items/bundle; double-buffered hot-swap fires on live-set-size-vs-D.
- Upper ontology: gUFO (OWL 2 DL) + UFO-L, ~100 fixed weight-1.0 classes + a governed learned
  domain layer (meta-typing + OntoClean + non-prioritized belief-base revision).
- Uncertainty: Subjective Logic / EBSL + Dunn's Opinion Tetrahedron (adds conflict); paraconsistent
  facts via Belnap-Dunn/LET. Contradiction handling is the C5 Separation Rule: schema/TBox conflict
  -> belief revision (kernel contraction); fact/ABox conflict -> paraconsistent isolation.
- Reasoning Kernel (Phase 4): dual-process neuro-symbolic loop (System-1 neural proposal /
  System-2 symbolic verification via C-ABL + ABL-Refl); bimodal constraint solving handing hard
  sub-problems to SMT/Z3-class and ASP/clingo-class solvers; a DEDICATED CAUSAL PROJECTION LAYER
  where do-calculus surgery and a 3-step counterfactual solver run on a TRANSIENT projected
  sub-graph, sealed back by certificate.
- Decision Layer (Phase 5): ALL decision engines (forecasting, simulation, optimization,
  multi-objective, scenario, game theory) compile into ONE solver-agnostic DECISION-IR projected
  once from the record (MathOptInterface-inspired, extended to uncertainty sets / SL belief masses /
  MCDA utilities / game payoffs). Federated per-engine adapters were REJECTED. A Value-of-
  Information / Computation / Experimentation spine is the control signal that decides what is
  worth computing next, and DECISION-RELEVANCE GAMMA-PRUNING is the universal governor bounding
  every projection. Decisions are recorded as new gufo:Situation successors, never as mutations.
- Distributed substrate already chosen at the ledger level: Proof-Carrying CRDTs for a lock-free
  append path, with Parikh-compartmentalized (relevance-sensitive) belief revision so revision does
  not require global coordination.

TWO SIGNATURE META-PATTERNS you must honour (confirmed 5x across Phases 1-5, and the first was
directly measured in spike S7 -- see EMPIRICAL RESULTS below):
1. "Determinism wrapping probabilism": a deterministic, auditable spine (Datalog/SHACL/Lean) gates
   probabilistic (LLM/neural/statistical) organs at its periphery; every hand-off is wrapped in a
   PCAA/CAVA proof-carrying certificate. Solvers and models are replaceable ORGANS, never the
   skeleton. INFRASTRUCTURE COROLLARY: the skeleton's guarantees must survive being distributed,
   cached, replicated, and scheduled. A guarantee that holds on one node and dissolves under
   replication is not a guarantee.
2. "Project out of the monotone record for a foreign compute regime": heavy specialized computation
   runs on a transient projection FROM the record and hands results back as certified new
   assertions. INFRASTRUCTURE COROLLARY: projections are the platform's dominant physical workload.
   Their materialization, caching, invalidation, placement, and lifecycle are YOUR problem.

EMPIRICAL RESULTS you must design against (these are measurements from executed spikes, not
assumptions -- do not contradict them without argument):
- S1 (10^7-edge decision-shaped graph, DuckDB): worst recursive query 0.59s. RAW SCAN/JOIN IS NOT
  THE BOTTLENECK. The "too slow to scan" fear is dead. The scalability risk (OQ-023) lives in the
  SEMANTIC layer -- chase termination, non-decomposable rules, belief revision -- not in storage.
  Do not propose exotic storage to solve a problem that measurement located elsewhere.
- S2 (VSA): capacity cliff at D=10k ~ 250-500 items/bundle (SNR proportional to sqrt(D/K)); churn
  drift EXACTLY ZERO over 200k cycles. Hot-swap is a capacity trigger, not a numerical-drift one.
- S3 (analytical): LLM calls per research goal ~19/98/484 (low/expected/high), DOMINATED BY DATA
  VOLUME (docs x extraction, claims x critics), not planner structure. Cost levers are corpus size
  and critic count.
- S4: the "few-hundred-node causal projection" premise was FALSIFIED -- the projection is the
  ancestor set, ~50% of a sparse graph, growing with N; counterfactual solve ~320ms at 10^5 nodes
  even for trivial linear-Gaussian models. Projections are BIG. Plan physically for that.
- S7/S7b (real LLM APIs, two vendors, byte-identical deterministic spine): ADR-037's MECHANISM IS
  CONFIRMED -- zero violations across 15+13 certificate-checker invocations; certificate checking
  really is deterministic and really costs 0 LLM calls, on both vendors. But the certificate's
  SUFFICIENCY WAS REFUTED: the C1-C5 gate caught ZERO violations and FALSE-ACCEPTED 2 of 4
  adversarial tasks. Two named failure modes: (i) closed vocabularies break on SEMANTIC
  NEAR-NEIGHBOURS ("invested in" coerced to "partnered_with", while distant verbs like "sued" and
  "terminated" correctly abstained -- so WIDENING a controlled vocabulary makes this WORSE by
  increasing neighbour density); (ii) verbatim-grounding cannot enforce a LAYER BOUNDARY (a definite
  description with no resolved referent passes a CONTENT-level presence check, because identity is
  an ENTITY-level property). Cross-organ, the spine invariants transferred but CERTIFICATE
  STRICTNESS DID NOT -- the same fixed certificate was too tight on one vendor and too loose on
  another. Structural conclusion: C1-C5 are SOUND on syntax and provenance but INCOMPLETE on
  semantics; every rule constrains an assertion's FORM and ATTRIBUTION, none constrains whether the
  asserted relation HOLDS.

KNOWN OPEN RISKS you inherit (address, do not ignore):
- OQ-023 (LEADING scalability risk): Warded Datalog+- and belief revision parallelize only for
  homomorphically decomposable rules; non-decomposable inference forces sequential execution.
  Mitigated by compile-time decomposability validation (ADR-063) but NOT closed. Every
  infrastructure choice must state where it inherits this.
- OQ-032 / OQ-039: projection blow-up is governed by decision-relevance gamma-pruning, but gamma
  itself must be calibrated DYNAMICALLY under concurrency and compute budgets. This is a runtime
  control problem, i.e. YOURS.
- OQ-043 (opened by S7/S7b, GATES ANY PCAA/CAVA IMPLEMENTATION): certificate authoring -- how to
  author gates that are sound WITHOUT over-rejecting recoverable correct answers or under-rejecting
  well-formed wrong ones. Three spikes fail in two opposite directions (S5 over-abstained, S7b
  over-rejected, S7 under-rejected). Hard constraint: any additional semantic check MUST NOT be an
  LLM call, or ADR-037's just-confirmed 0-call guarantee collapses. R39 owns this directly; every
  other document must flag where it depends on certificates being adequate.

MANDATORY CLOSING SECTION titled "PROJECT UPDATE" containing: (1) key decisions with rationale;
(2) any conflicts with the settled substrate or the empirical results above, and how you resolve or
flag them; (3) new open questions raised; (4) proposed ADR entries; (5) a self-assessed confidence
rating with the weakest citation named.
```

---

## R34 — Distributed Architecture + the Infrastructure Fork  *(Wave 1, alone, FIRST)*

```
Topic: Distributed systems architecture for the Decision Intelligence Platform -- and the
substrate-fit adjudication that OPENS Phase 6 (the "Infrastructure layer").

OPEN THE DOCUMENT with the decisive fork (call it OQ-044), analogous to the earlier
RDF-star-vs-VSA (OQ-010), same-substrate-vs-causal-layer (OQ-027), and unified-IR (OQ-033) forks:

  Should the platform be a REASONING-NATIVE ENGINE -- a purpose-built system where the warded
  chase, the bitemporal ledger, and the VSA plane are co-located in one storage/compute engine we
  control end-to-end -- OR a DISAGGREGATED ARCHITECTURE where the record lives in an open
  table/graph format on commodity object storage (lakehouse-style) and reasoning runs as
  elastic, separable compute over it?

  Weigh: the warded chase is ITERATIVE and latency-sensitive (fixpoint computation over many
  passes), which argues for co-location and pushes against object-storage round-trips; but spike S1
  measured raw scan/join at 0.59s worst-case on 10^7 edges, which weakens the "we must own the
  storage engine for speed" argument considerably. Weigh also: elasticity and cost (projections are
  bursty and, per S4, LARGE); operational maturity and ecosystem; the ability to preserve
  Merkle-DAG + rdf-canon + Ed25519 integrity guarantees through a storage layer we do not control;
  multi-tenancy; and whether an open format is a strategic asset (auditability, customer trust,
  no lock-in) or a strategic liability (we cannot enforce our invariants below our own API).

  Consider explicitly whether a HYBRID is principled rather than a compromise -- e.g. the immutable
  anchor/delta ledger on open commodity storage, with a co-located reasoning tier holding only the
  working set and projections. If you propose a hybrid, you must name the SEAM precisely and state
  which invariants are enforced on which side of it.

Adjudicate this first and commit to a verdict, then design the distribution model around it.

Cover:
1. Consistency and coordination model. What consistency does an APPEND-ONLY, strictly MONOTONE,
   bitemporal record actually need? Argue precisely, because monotonicity is a much stronger
   structural gift than most systems have: relate it to CALM / CRDT theory (Hellerstein-Alvaro),
   PACELC, and the already-chosen Proof-Carrying CRDT append path (ADR-065). State which operations
   genuinely require consensus (schema/TBox belief revision? anchor creation? nothing?) and which
   are coordination-free. Where consensus IS needed, choose a protocol and justify it.
2. Partitioning and placement. How do you shard an RDF-star bitemporal graph without destroying the
   locality that the warded chase and proof-tree construction depend on? Compare hash/range/
   ontology-aware/workload-aware partitioning; address cross-partition recursive queries and
   distributed fixpoint; state the effect on OQ-023's non-decomposable rules -- note that
   partitioning can CREATE non-decomposability that did not exist logically.
3. Distributed belief revision and paraconsistency. The C5 Separation Rule sends schema conflicts to
   belief revision and fact conflicts to paraconsistent isolation. Belief revision is
   non-monotone-flavoured (it contracts) and Parikh-compartmentalized -- how does that behave across
   partitions and replicas? Can a contraction be made coordination-free within a compartment, and
   what is the observable semantics when two replicas revise overlapping compartments concurrently?
4. Projection lifecycle as the dominant workload. Per S4, projections are large (ancestor-set
   scale) and per Phase 5 they are constant (Decision-IR, causal, VSA). Design their placement,
   materialization, reuse/caching, invalidation against an append-only source, and eviction. Is a
   projection itself a first-class recorded artifact (contentless, hash-identified, reproducible) or
   pure ephemera? Argue -- this affects auditability of every decision the platform makes.
5. Geo-distribution, tenancy, and failure. Multi-region placement under data-residency constraints;
   what a partition/failover means for a system whose correctness story is proof-carrying; recovery
   and reproducibility (can any historical decision be re-derived bit-exactly, and what does that
   demand of the infrastructure?).

Deliverable: a verdict on OQ-044 with deciding criteria, the consistency/coordination model, the
partitioning scheme, the projection lifecycle design, and an explicit statement of what this
decision FORCES onto R35-R41 (ingestion, storage, security, verifiability, operations, deployment).
```

---

## R35 — Streaming, Ingestion & Temporal Materialization  *(Wave 2, parallel)*

```
Topic: Streaming and real-time ingestion architecture for a bitemporal, append-only,
proof-carrying knowledge platform.

The platform's CONTENT->ENTITY->ASSERTION pipeline must run continuously over live sources, not as
a batch import. This document designs that path and its temporal semantics.

Cover:
1. Ingestion topology and delivery semantics. Log-structured ingestion (Kafka-class) into the
   Anchor+Delta ledger. Resolve carefully: an APPEND-ONLY MONOTONE record interacts unusually with
   delivery guarantees -- at-least-once delivery normally implies duplicates, but content-addressed
   Merkle-DAG + rdf-canon canonicalization means a duplicate is IDEMPOTENT BY CONSTRUCTION. State
   precisely when exactly-once is genuinely required versus when content-addressing already gives it
   for free, and where the remaining true hazards are (non-deterministic extraction producing
   different content from the same source on retry -- a probabilistic ORGAN behind a deterministic
   spine, per the meta-pattern).
2. Bitemporality under streaming. Valid-time vs transaction-time assignment at ingest; out-of-order
   and LATE-ARRIVING data against a record whose transaction-time ordering is definitional;
   watermarks; retroactive corrections that must be expressed as new deltas rather than edits. What
   does "the state of the world as we believed it at time T" mean when ingestion is continuous and
   asynchronous, and how is that query answered efficiently?
3. Incremental reasoning at ingest rate. DRed / DRedMTL incremental view maintenance over the warded
   chase: what actually has to be re-derived when a delta lands, and how is that bounded? Address
   MeTeoR-style DatalogMTL automata materialization rate versus stream rate (this is OQ-029's
   infrastructure half). State the back-pressure design: when reasoning cannot keep up with
   ingestion, what degrades -- and per the platform's honesty axiom, how does the system REPORT
   that it is behind rather than silently serving stale derivations?
4. Extraction pipeline economics and placement. Per S3, LLM cost is DOMINATED by docs x extraction,
   not planner structure -- so ingestion is the platform's dominant LLM cost centre. Design for
   that: batching, caching by content hash, deduplication before extraction, model-tier routing,
   and where the deterministic certificate gate sits relative to the expensive probabilistic step.
   Note S7's finding that the gate as authored catches little -- so do NOT assume a cheap gate makes
   a cheap organ safe.
5. Stream/record consistency and the VSA plane. Keeping the VSA/HDC index current under continuous
   append, given S2's measured capacity cliff (~250-500 items/bundle at D=10k) and the
   double-buffered hot-swap that fires on live-set size. What is the index-staleness contract, and
   how is it surfaced to callers rather than hidden?

Deliverable: an ingestion architecture with explicit delivery-semantics reasoning, the bitemporal
streaming model, the incremental-materialization and back-pressure design, and the extraction cost
architecture -- each with a named failure mode and its honest degradation behaviour.
```

---

## R36 — Storage Engines, Indexing & Query Execution  *(Wave 2, parallel)*

```
Topic: The physical storage and query-execution layer for an RDF-star bitemporal graph with a
warded-Datalog reasoning tier and a VSA acceleration plane.

Note the empirical starting point and do not argue against it without evidence: spike S1 measured a
worst-case recursive query at 0.59s over a 10^7-edge decision-shaped graph on a commodity columnar
engine. The bottleneck is NOT raw scan. Your job is not to make scanning faster; it is to make
SEMANTIC reasoning and PROJECTION EXTRACTION fast, and to say honestly where physical design is
irrelevant to the real constraint.

Cover:
1. Physical representation of RDF-star + bitemporal Anchor+Delta. Compare native triple/quad stores,
   property-graph engines, and columnar/relational encodings (including the quad-with-statement-id
   and named-graph reification strategies for RDF-star). Address bitemporal indexing (interval
   indexing, temporal clustering) and the cost of "as-of" queries, which are not exotic here but
   routine.
2. Join and recursion execution. Worst-case-optimal joins (Ngo-Re-Rudra, Leapfrog Triejoin) versus
   binary join plans for graph patterns; hypertree/tree decomposition for cyclic queries (this is
   OQ-030's physical half); semi-naive evaluation and the physical realization of the warded chase;
   vectorized/columnar execution versus pointer-chasing graph traversal. State which query shapes in
   THIS platform (proof-tree construction, ancestor-set extraction, gamma-pruned projection) are
   served best by which, since they differ.
3. Projection extraction as a first-class physical operator. Per S4, the dominant extraction is an
   ANCESTOR-SET computation, ~50% of a sparse graph -- this is a recursive reachability workload,
   not a point lookup, and it happens constantly. Should ancestor sets be materialized, indexed
   (transitive-closure/2-hop/reachability labelling schemes), or recomputed? Analyse the tension:
   maintenance cost of reachability indexes under continuous append versus recomputation cost, and
   how gamma-pruning changes the calculus by bounding the frontier.
4. The VSA plane's physical home. Where do hypervectors live (memory, disk, dedicated store); ANN
   index choice; the memory budget implied by S2's capacity result; batch re-encoding under the
   double-buffered hot-swap. Address whether the VSA plane is co-resident with the record or a
   separate service, consistent with R34's fork verdict.
5. Hardware. Assess -- with sober, evidence-weighted judgement rather than enthusiasm -- what
   near-term hardware actually changes here: NVMe/storage-class memory for the ledger, GPU
   acceleration for VSA operations and neural organs, and the processing-in-memory (FeFET/RRAM) and
   neuromorphic (Loihi-class) directions that appear in the platform's cited literature. For each,
   state whether it is a real near-term lever or a research curiosity for this workload, and say so
   plainly.

Deliverable: a physical-layer verdict per concern, the projection-extraction strategy (the
load-bearing one), the VSA plane's physical placement, and an explicit statement of which proposed
optimizations are irrelevant given S1 -- naming what you are deliberately NOT optimizing.
```

---

## R37 — Security, Authorization & Multi-Tenancy  *(Wave 2, parallel)*

```
Topic: Authorization, confidentiality, and multi-tenancy for an append-only, immutable,
proof-carrying knowledge record.

This document confronts a genuine architectural tension the platform has so far deferred: the
record is APPEND-ONLY and IMMUTABLE by design, and immutability is in direct conflict with
access revocation, data deletion rights, and confidentiality boundaries. Do not paper over this.
Resolve it explicitly.

Cover:
1. The authorization model. Per-assertion, per-anchor, and per-projection access control over a
   graph where the unit of truth is a statement, not a row or a document. Compare RBAC, ABAC, and
   relationship-based (Zanzibar-style) authorization; argue for expressing policy in the platform's
   OWN deductive spine (policy as Warded Datalog+- rules over gUFO/UFO-L types) versus an external
   policy engine -- including whether policy-as-Datalog inherits OQ-023's decomposability problem
   and whether authorization decisions must themselves be PTIME-bounded.
2. Inference-channel leakage -- the hard problem. In a REASONING system, access control on base
   facts is insufficient: a derived assertion can disclose facts the caller cannot read, and a
   PROOF TREE (the platform's provenance mechanism) is by construction a disclosure of its
   premises. Address query-level inference control, whether proofs must be redactable (and what a
   redacted proof is still worth as evidence), and the classic tension between explainability and
   confidentiality. Take a position on whether the platform can offer both simultaneously or must
   choose per-context.
3. Immutability versus erasure. GDPR/right-to-be-forgotten and contractual deletion against an
   immortal-anchor ledger. Evaluate crypto-shredding (encrypt-per-subject, destroy the key),
   content/anchor separation (delete content, retain hash-identified structure), and tombstoning.
   For each, state honestly what an adversary with the historical ledger can still infer, and
   whether the platform's Merkle-DAG integrity and re-derivability survive it -- because if a
   historical decision can no longer be re-derived, the audit story is weakened and that must be
   acknowledged, not hidden.
4. Multi-tenancy and isolation. Shared-ontology / separate-record versus fully shared substrate;
   where the isolation boundary sits relative to the upper ontology, the learned domain layer, the
   VSA plane, and cached projections (a cached projection is a cross-tenant leak vector). Address
   noisy-neighbour effects on a workload whose cost is dominated by bursty large projections.
5. Adversarial integrity. Threat-model the ingestion path: poisoned sources, adversarial content
   engineered to survive extraction certificates, and Sybil-style corroboration attacks against
   EBSL base-rates. Connect to OQ-040 (can a strategic actor manipulate the epistemic conflict
   metric without triggering Refuse-and-Explain?) and to S7's demonstrated false accepts -- an
   attacker who knows the certificate's rules can target its near-neighbour and layer-boundary
   blind spots deliberately. Propose defences that do not require an LLM in the verification path.

Deliverable: the authorization model with a verdict on policy-as-Datalog, a position on inference
channels and proof redaction, an explicit resolution of immutability-versus-erasure with its
honest residue, the tenancy boundary, and the adversarial-ingestion threat model with defences.
```

---

## R38 — Verifiable Inference & Trust Infrastructure  *(Wave 2, parallel)*

```
Topic: Making the platform's correctness claims verifiable by a party who does not trust the
platform -- the deepening of roadmap item RM-2 (partially executed as ADR-019).

The platform's entire value proposition is that its outputs are AUDITABLE and PROOF-CARRYING.
Phase 6 must make that claim mechanically checkable rather than merely architectural. Note the
empirical anchor: spike S7 confirmed on two independent vendors that certificate checking is
genuinely deterministic and costs zero LLM calls -- the MECHANISM works. What S7 also showed is
that a mechanically-checkable certificate can still be SEMANTICALLY INADEQUATE. Keep those two
questions strictly separate throughout: "is the proof checkable?" is yours; "does the proof assert
enough?" is R39's.

Cover:
1. What is actually being proven, and to whom. Decompose the trust claims: (a) this assertion was
   derived by these rules from these premises (proof-tree checking -- cheap, deterministic, already
   emergent from the warded chase); (b) this ledger has not been tampered with (Merkle-DAG +
   rdf-canon + Ed25519, already chosen); (c) this computation was performed faithfully by a remote
   party (the hard one); (d) this probabilistic organ's output was gated (S7's mechanism). Map each
   to a verification technology and an honest cost.
2. Cryptographic verifiable computation. zk-SNARKs over recursive proof composition; the specific
   question of OQ-042 -- the compute/latency overhead of recursive (Poseidon-hash) proof compilation
   for HIGH-FREQUENCY delta appends, and whether Nova/folding-style schemes make it tractable at
   enterprise append rates. Give a quantitative feasibility assessment with cited benchmarks, and if
   the honest answer is "not viable at append rate, viable only at checkpoint/epoch granularity,"
   say that and design the epoch scheme.
3. Trusted execution and attestation as the pragmatic alternative. TEEs (SGX/TDX/SEV-SNP class) and
   remote attestation for the deterministic spine; what attestation actually buys versus what it
   only appears to buy; the side-channel and trust-root caveats; and the specific value of being
   able to attest that THE CHECKER RAN AND MADE NO NETWORK CALLS -- which is precisely the property
   S7 enforced in-process via spine_lock and which becomes an infrastructure guarantee here.
4. Verifying the probabilistic organs. LLM/neural components cannot be proven correct, so the
   verifiable claim must be about the GATE and the RECORD, not the organ: which model/version/
   parameters produced an output, that the output was certificate-checked, and that the certificate
   was the one it claims. Address model provenance and pinning, reproducibility of stochastic
   decoding, and how to record an organ's identity in the ledger such that a decision remains
   auditable after the model is deprecated (a live problem -- during this program a hard-coded
   third-party model id was withdrawn mid-project).
5. Federated and cross-organizational trust. Two instances exchanging certified assertions without
   shared infrastructure: certificate portability, cross-org ontology alignment as a trust problem,
   the Proof-Carrying CRDT merge path (ADR-065) between mutually distrusting replicas, and
   revocation of a previously accepted certificate on an append-only record (you cannot delete it --
   what does revocation MEAN here?).

Deliverable: the trust-claim decomposition, a quantitative verdict on zk-verifiable computation at
this platform's append rate (including the epoch fallback if warranted), the attestation design for
the deterministic spine, the organ-provenance model, and the federated-trust/revocation semantics.
```

---

## R39 — Certificate Engineering  *(Wave 3, parallel — the dedicated OQ-043 slot)*

```
Topic: How to AUTHOR verification certificates that are sound without being useless -- the
dedicated treatment of OQ-043, which currently GATES any PCAA/CAVA implementation.

This document is unlike the others in the program: it answers to HARD EXPERIMENTAL DATA from three
executed spikes, and its subject is a design failure the program has already measured in itself.
Treat the spike results as ground truth to be explained and fixed, not as background.

THE MEASURED PROBLEM. The platform's central meta-pattern is "determinism wrapping probabilism":
deterministic certificates gate probabilistic organs. Three independent spikes confirm the gates are
genuinely deterministic and cheap -- and that AS AUTHORED they fail, in two opposite directions:
  - S5 (causal identifiability gate): OVER-ABSTAINED. A backdoor-only gate refused a case that the
    frontdoor criterion could legitimately identify. Safe, but it discarded a recoverable correct
    answer.
  - S7b (extraction gate, Gemini organ): OVER-REJECTED. A verbatim-grounding rule (C5) rejected
    correct extractions because the model had NORMALIZED a numeric quantity ("4,200 people" ->
    "4200"). The repair loop could not recover, because the model's normalization was the correct
    reading.
  - S7 (same gate, Anthropic organ): UNDER-REJECTED. The gate caught ZERO violations across 15 tasks
    and false-accepted 2 of 4 adversarial cases: (i) a NEAR-NEIGHBOUR predicate substitution --
    source said "invested 40 million euros in", output asserted "partnered_with", and it passed
    because the closed-vocabulary rule only checks LIST MEMBERSHIP, never whether the substituted
    predicate is the relation the sentence asserts. Critically, the DISTANT verbs in the same test
    ("sued", "terminated a contract") correctly abstained -- so the failure is specifically at
    semantic near-neighbours, and WIDENING the vocabulary would increase neighbour density and make
    it worse. (ii) a DEFINITE DESCRIPTION with no resolved referent ("The Seattle-based online
    retailer") passed the verbatim-grounding rule, because verbatim presence is a CONTENT-layer
    property while identity is an ENTITY-layer property -- a grounding rule structurally cannot
    enforce that layer boundary.
  - CROSS-ORGAN: the SAME fixed certificate was too tight on one vendor and too loose on another.
    Spine invariants transferred across organs; certificate strictness did not.
  - STRUCTURAL DIAGNOSIS: C1-C5 are SOUND on syntax and provenance but INCOMPLETE on semantics.
    Every rule constrains an assertion's FORM and ATTRIBUTION; none constrains whether the asserted
    relation HOLDS. This applies to every C-gate in the architecture, PCAA and CAVA included.
  - ONE FREE SIGNAL WAS FOUND AND IS BEING DISCARDED: the organ hedged exactly where it was wrong
    (confidence 0.70 and 0.85 on the two false accepts, ~0.9+ on correct ones). The range rule (C4)
    validates confidence's RANGE and throws away its VALUE.

THE HARD CONSTRAINT: any additional semantic check MUST NOT be an LLM call. Spike S7 confirmed
ADR-037's zero-LLM-call guarantee on two vendors, and that guarantee is what makes the platform's
cost model (S3) and its auditability argument work. A gate that calls a model to check a model
destroys the property the architecture is built on. Design within this constraint; if you conclude
some class of check is impossible without a probabilistic component, say so explicitly and propose
the least-damaging containment (e.g. a probabilistic ADVISOR whose output is itself gated and
recorded, never a probabilistic JUDGE in the trusted path) -- and state precisely what guarantee is
lost.

Cover:
1. A theory of certificate adequacy. Define soundness, completeness, precision, and recall FOR
   VERIFICATION GATES specifically, and connect to established frameworks: proof-carrying code
   (Necula), runtime verification and monitorability, contract/refinement typing, conformal
   prediction's coverage guarantees, and selective prediction / learning-to-defer with a reject
   option. What does an over-rejecting gate cost the system, in the platform's own currency
   (Value-of-Information)? Argue that gate thresholds are a DECISION under uncertainty and should be
   set by the platform's own decision layer rather than by hand.
2. Closing the semantic gap deterministically. Concrete mechanisms that constrain whether a
   relation HOLDS, without an LLM: ontological consistency checking against gUFO/UFO-L axioms
   (does "partnered_with" have domain/range and mutual-commitment constraints that "invested in"
   provably violates?); UFO-L relator-based semantics as a discriminator between near-neighbour
   relations; SHACL shapes with cardinality and role constraints; lexical/frame-semantic resources
   (FrameNet, VerbNet, PropBank frame elements) as DETERMINISTIC lookup tables for predicate
   selection; and cross-assertion consistency (does this relation contradict what the record
   already holds?). Evaluate each against the specific A2 near-neighbour failure and state which
   would actually have caught it.
3. Layer-boundary certificates. The A4 failure shows one certificate cannot span CONTENT and
   ENTITY. Design the boundary explicitly: a separate IDENTITY certificate that an extracted
   referent resolves to a governed entity (or explicitly to a new one), what "unresolved referent"
   means as a first-class recorded state rather than a silent pass, and how definite descriptions,
   pronouns, and aliases are handled without over-rejecting legitimate coreference.
4. Tolerant grounding without fabrication. The S7b failure demands relaxing verbatim matching to
   admit normalization (quantities, dates, currencies, name variants) while still excluding
   paraphrase-level invention. Compare normalization-then-match, typed value canonicalization,
   edit-distance/alignment thresholds, and semantic-equivalence checking over a controlled value
   space. Give a decision procedure and state its false-accept exposure honestly.
5. Calibration, and the organ-dependence problem. Given that the same certificate was too tight on
   one organ and too loose on another: must thresholds be calibrated PER ORGAN, and if so how does
   that stay auditable and monotone on an append-only record (a threshold is itself a governed
   assertion with a validity interval)? Design the calibration protocol -- what corpus, what
   held-out adversarial set, what re-calibration trigger when an organ is swapped or deprecated --
   and connect it to the EBSL confidence signal the current C4 discards.
6. Adversarial robustness of the gate. If the certificate's rules are known (and in an auditable
   platform they ARE public by design), an adversary targets exactly the near-neighbour and
   layer-boundary blind spots. Address whether certificate transparency is compatible with
   adversarial robustness, and what a defensible answer looks like when "security through obscurity"
   is unavailable on principle.

Deliverable: a theory of certificate adequacy with a VoI-based threshold argument; a concrete,
LLM-free mechanism set that would demonstrably have caught the A2 and A4 false accepts and admitted
the D1/D6 correct-but-normalized extractions; the layer-boundary identity certificate; the
per-organ calibration protocol; and an honest statement of what residual semantic error remains
uncatchable within the zero-LLM-call constraint.
```

---

## R40 — Observability, Evaluation & Operations  *(Wave 3, parallel)*

```
Topic: How to operate, monitor, evaluate, and regression-test a reasoning and decision system whose
correctness is not reducible to uptime and latency.

Conventional observability answers "is it up and fast?". This platform additionally has to answer
"is it still RIGHT, still CALIBRATED, and still HONEST?" -- and it must answer that continuously,
in production, without a ground-truth oracle.

Cover:
1. Observability for reasoning. What the telemetry primitives are when the unit of work is a chase
   fixpoint, a projection, a certificate check, or a decision: proof-tree depth and breadth,
   projection size (per S4 this is the load-bearing cost driver), gamma-pruning aggressiveness and
   what it discarded, certificate accept/reject/abstain rates by rule, EBSL uncertainty and
   Opinion-Tetrahedron CONFLICT levels across the record. Argue which of these are health signals
   versus which are merely interesting -- and note from S7 that a certificate rejection rate of ZERO
   is an ALARM condition, not a green light, since a gate that never fires is indistinguishable
   from a decorative one.
2. Evaluation without ground truth. How do you know the platform is right when it operates in
   domains where no labelled answer exists? Address: calibration measurement (proper scoring rules,
   reliability diagrams, conformal coverage checking against realized outcomes), internal
   consistency as a proxy signal, held-out adversarial suites like the one that exposed S7's false
   accepts, backtesting decisions against realized outcomes with an honest treatment of the fact
   that the platform's own decisions CHANGE the outcomes (interventional feedback loops), and the
   distinction between evaluating the ANSWER and evaluating the REASONING that produced it.
3. Regression testing a reasoning system. Ontology and rule changes have non-local effects; a new
   Datalog rule can silently alter thousands of derivations. Design the regression discipline:
   golden proof-trees, differential evaluation between rule-set versions over a fixed corpus,
   property-based testing of the chase, and detecting when a change flips a DECISION rather than
   merely a derivation. Address how the append-only bitemporal record makes some of this unusually
   tractable (you can literally re-derive history) and what that costs.
4. Drift and degradation. Model drift when a probabilistic organ is swapped or silently updated by
   its vendor; ontology drift in the governed learned layer; data drift breaking conformal
   exchangeability (this is OQ-036's operational half); and CERTIFICATE drift -- the S7 finding that
   a gate's effective strictness is organ-dependent means swapping an organ silently re-tunes every
   gate. Design the detection and the response, including what the system does when it detects it
   can no longer trust itself.
5. Runtime resource governance. The platform's own VoI/VoC spine is the intended control signal, and
   OQ-039 asks how to calibrate gamma dynamically under concurrency and compute budgets. Design that
   as a real control loop: admission control, budget enforcement per query/tenant, scheduling of
   bursty large projections, and the honest-degradation contract -- when the budget binds, does the
   platform return a worse answer, a slower answer, or an explicit refusal? Per the platform's
   honesty axiom, argue for which, and make the choice VISIBLE in the response rather than silent.
6. Benchmarks. The Bible's benchmark section is currently thin. Propose a concrete benchmark suite
   with named tasks and metrics covering: reasoning correctness, calibration quality, certificate
   precision/recall on an adversarial suite, projection/latency scaling, and end-to-end decision
   quality. State what each benchmark would falsify -- a benchmark that cannot fail is not a
   benchmark.

Deliverable: the observability primitive set with health-signal semantics, the ground-truth-free
evaluation methodology, the regression discipline, the drift-detection design, the runtime
governance control loop, and a concrete falsifiable benchmark suite.
```

---

## R41 — Deployment, Elasticity & Cost Architecture  *(Wave 4, FINAL — capstone, consumes R34–R40)*

```
Topic: The reference deployment architecture, capacity model, and cost economics of the platform --
the Phase 6 capstone.

This document synthesizes R34-R40 into something a competent engineering organization could cost,
staff, and build. It is the first document in the entire program permitted to be concrete about
MONEY and HARDWARE, and it must be honest: if the architecture as specified is uneconomical at some
scale, that is the single most valuable finding this document can produce, and it must be stated
plainly rather than smoothed over.

Cover:
1. Reference deployment topology. Synthesize R34's storage/compute verdict into concrete tiers
   (ingestion, ledger, reasoning, projection/solver, VSA plane, serving), their scaling
   characteristics, and their failure domains. Specify the smallest DEFENSIBLE deployment -- the
   configuration below which the architecture's guarantees stop holding -- as well as the scaled one.
   State plainly whether a single-node or small-cluster deployment is viable, because an
   architecture that only works at hyperscale has a much narrower future than one that degrades
   gracefully downward.
2. The capacity model. Build a parametric model, grounded in the program's actual measurements
   rather than invented constants: S1 (0.59s worst recursive query at 10^7 edges), S2 (VSA capacity
   ~250-500 items/bundle at D=10k), S3 (~19/98/484 LLM calls per research goal, data-dominated),
   S4 (projection ~ancestor set ~50% of graph; ~320ms counterfactual solve at 10^5 nodes), S7
   (certificate checks deterministic, 0 LLM calls, sub-millisecond). Derive: resources per
   ingested document, per query, per decision; where the curve bends; and which parameter the whole
   model is most sensitive to. Name the parameter you are least confident in.
3. Cost per decision -- the economic argument. Decompose the marginal cost of one decision across
   LLM organs, solvers, storage, projection compute, and verification. Per S3, LLM cost is
   data-bound (docs x extraction, claims x critics), so state where the economics actually bind.
   Then answer the strategic question directly: at what corpus size and decision rate does this
   architecture cost more than the value of the decisions it produces, and what is the dominant
   lever for moving that frontier?
4. Elasticity and scheduling. Projections are bursty and large; solver calls are spiky and
   long-tailed; ingestion is continuous. Design the elasticity model (what scales independently,
   what must scale together), the scheduling policy for competing large projections under the
   VoI budget, and the cold-start behaviour of a system whose working set is a materialized
   reasoning state rather than a cache of rows.
5. Build-versus-buy and the implementation gate. For each tier, state what is genuinely novel and
   must be built versus what should be assembled from mature components (Datalog engines, RDF
   stores, streaming platforms, solvers, vector indexes). Then define the IMPLEMENTATION GATE
   itself: the ordered list of conditions that must hold before the program leaves the research
   phase, explicitly including OQ-043's resolution (certificates must be adequate before PCAA/CAVA
   can be implemented) and OQ-023's residual risk. Propose the first buildable vertical slice --
   the narrowest end-to-end path from ingested document to certified decision that exercises every
   load-bearing claim -- and say what it would falsify.
6. The residual risk register. Close the phase by naming what remains genuinely unproven after six
   research phases and seven spikes, ranked by how much of the architecture each risk would take
   down if it resolved badly. Be adversarial toward the program's own conclusions; the value here
   is in what you are willing to say is still weak.

Deliverable: the reference topology with a minimum defensible deployment, a measurement-grounded
parametric capacity model with its most sensitive parameter named, the cost-per-decision economics
with the frontier where they stop working, the build-vs-buy split, a defined implementation gate
with a first vertical slice, and a ranked residual-risk register.
```

---

## Integration checklist (for the Chief Architect, when documents return)

1. **Renumber every proposed ADR/OQ.** ADR-066+ and OQ-044+ are the next free numbers. Collisions have occurred in every prior wave without exception; two Phase-5 documents claimed the same range simultaneously.
2. **Adjudicate OQ-044 from R34 before integrating Wave 2**, since the storage/compute verdict changes what R35–R38 mean physically.
3. **Check the empirical results were respected.** Any document proposing exotic storage to fix a scan bottleneck has ignored S1; any document assuming small projections has ignored S4; any document treating a deterministic certificate as automatically adequate has ignored S7. Flag these as conflicts rather than silently integrating them.
4. **R39 is the gating document.** Its verdict on OQ-043 determines whether PCAA/CAVA can be implemented at all. If R39 concludes the semantic gap cannot be closed without a probabilistic component, that is a first-order architectural event affecting ADR-037, the S3 cost model, and the entire "determinism wrapping probabilism" meta-pattern — escalate it rather than absorbing it.
5. **Watch for the sixth confirmation (or the first refutation) of both meta-patterns.** They have now held five times each. Infrastructure is where "determinism wrapping probabilism" is most likely to break, because distribution, caching, and replication are exactly the conditions under which local guarantees dissolve.
6. **Write `ARCHITECTURE_REVIEW_PHASE6.md`** after integration, and bump the Bible to v0.8.
