# Decision Intelligence Platform — Technical Overview

> ## ⚠️ STALE — DO NOT HAND THIS TO ANYONE (as of 2026-07-25)
>
> This document reflects **Bible v0.7.1**. The Bible is now **v0.8.3**. Everything below predates:
> - **Phase 6 (Infrastructure)** in its entirety — ADR-066..100, the Seam-Defined Hybrid, CALM coordination-freedom, attested-TEE spine execution, crypto-shredding, the ADR-100 implementation gate.
> - **Spike S8**, which measured the OQ-043 fix and **downgraded it**: 17/17 on the corpus it was derived from, **1/6 on held-out probes**, with two new *unsafe* false-accept classes (argument role inversion → OQ-058; intra-frame scope → OQ-059) and the first qualification of the "determinism wrapping probabilism" meta-pattern (OQ-060, risk R-8). §8's account of certificate adequacy is therefore **superseded**.
> - **RM-6, the Turkey/Istanbul market anchor**, and the whole of **Phase 7** — ADR-101..113, the tiered domain architecture (ADR-103), the Turkish morphological role oracle (ADR-101), BPSI explanation fidelity (ADR-105), the Defeasible Deontic Logic fork (ADR-110) and risk **R-9**.
>
> **For a current, non-engineer explanation of the system, use [`SISTEM_GENEL_BAKIS.md`](SISTEM_GENEL_BAKIS.md) (Turkish, written for a commercial partner).** For anything authoritative, use `COMPANY_BIBLE.md`. This file needs a full re-sync before it is used again.

**Audience:** an engineer (or an LLM) who has never seen this project and needs to understand the whole system from this document alone.
**Status as of 2026-07-24:** research phase. Bible v0.7.1, research Phases 1–5 complete, Phase 6 (Infrastructure) prompts written. **No product code exists.** Seven throwaway de-risking spikes have been run; their measurements appear in §9 and are load-bearing.
**Source of truth:** `COMPANY_BIBLE.md`. This document is a compression of it, not a replacement. Where they disagree, the Bible wins.

---

## 1. What this system is

A platform that ingests unstructured information, builds a verifiable model of the world from it, reasons over that model causally, and produces **findings that can be audited back to their evidence**.

> **Scope note (2026-08-11, Bible v0.20 — supersedes the framing used throughout this file):** the deliverable unit is a **verified, re-derivable claim**, not specifically a corporate decision. "Decision" appears everywhere below as the working noun and should be read as *any defensible finding*. The system targets any user whose work is *read evidence → produce a defensible finding* — quantitative funds and research desks, sports clubs, in-house analysis departments, journalism, consultancy, regulators, research units, as well as high-stakes corporate decisions. The vertical list is **open-ended**; CBAM is a candidate first revenue door, not the system's identity. The binding filter is economic and sector-neutral: structured evidence, evidence reused across many questions, high cost of being wrong.

The distinguishing constraint is the last clause. Most systems in this space produce an answer and, on request, an explanation generated *after* the fact. Here, the derivation *is* the artifact: an assertion exists only because a deterministic inference produced it from named premises, and the proof of that inference is a byproduct of the inference itself rather than a separate log.

That constraint is what forces almost every design decision below. If you understand only one thing, understand this: **the system is built so that no conclusion can exist without a checkable derivation, and no derivation can be silently rewritten.**

### What it is not

- Not a RAG system. Retrieval is an accelerator (§4.3), never the source of an answer.
- Not an LLM agent framework. LLMs are peripheral organs behind deterministic gates (§7.1).
- Not a database with an AI feature. The reasoning tier is the product; storage is substrate.
- Not built. Every claim here is a specification with research backing, some of it empirically tested and some not.

---

## 2. Design axioms

These are non-negotiable and appear as constraints throughout.

| # | Axiom | Consequence |
|---|---|---|
| 1 | **The record is append-only and strictly monotone.** | Nothing is ever mutated or deleted. Corrections are new facts. History is re-derivable. |
| 2 | **Uncertainty is first-class.** | No component emits a point estimate without an uncertainty structure attached. Forecasting is named "probabilistic forecasting" precisely to forbid point forecasts. |
| 3 | **Contradiction is data, not an error.** | The system holds mutually inconsistent facts without exploding, and reports the conflict. |
| 4 | **Determinism gates probabilism.** | Every probabilistic component's output crosses a deterministic checkpoint before it can enter the record. |
| 5 | **Refuse rather than fabricate.** | When a question is formally unanswerable from what is known, the system refuses and explains why — this is a success path, not a failure path. |
| 6 | **Reasoning ≠ optimization.** | Establishing what is *true* and choosing what is *best* are separate subsystems with a certificate boundary between them. |

---

## 3. The four-layer world model

Information is promoted upward through four layers. Each promotion is a gated transformation, not a view.

```
DECISION    what we should do          objectives, options, chosen action + justification
   ^        (Phase 5)
ASSERTION   what is claimed to be true  statements with provenance, uncertainty, temporal validity
   ^        (Phase 2/4)
ENTITY      what things exist           resolved, governed identities under a fixed upper ontology
   ^        (Phase 2)
CONTENT     what was observed           raw source material, content-addressed, signed, immutable
            (Phase 2)
```

The boundaries are enforced, and this matters practically. A string appearing verbatim in a document is a **CONTENT**-layer fact. That the string *denotes a particular entity* is an **ENTITY**-layer fact. A check operating at one layer structurally cannot enforce the other — a real failure the project measured, see §8.3.

---

## 4. Layer 0 — the System of Record

### 4.1 Representation

- **RDF-star + OWL.** RDF-star (statements about statements) is required because provenance, confidence, and temporal validity attach to *assertions*, not to entities. A plain triple store cannot say "X believes that (A relates-to B) with confidence c as of time t" without heavy reification.
- **gUFO (OWL 2 DL) + UFO-L** as the upper ontology: roughly 100 fixed classes, weight 1.0, never learned. Below it sits a **governed learned domain layer** — new types can be induced from data, but they enter through meta-typing, OntoClean validation, and non-prioritized belief-base revision. The fixed upper level is what makes cross-domain reasoning coherent; the learned layer is what makes the system usable in a domain nobody pre-modelled.

### 4.2 Storage model — bitemporal Anchor+Delta

Two time axes, both mandatory:

- **Valid time** — when the fact was true in the world.
- **Transaction time** — when the system came to believe it.

Structure: an **anchor** is an immortal identity; **deltas** are append-only changes against it. A delta is never deleted; it is *closed* by transaction-time. This yields the two queries the audit story depends on:

- "What is true now?" — the open deltas.
- "What did we believe on 3 March, and why?" — transaction-time-bounded reconstruction, including beliefs since superseded.

Integrity: content is a Merkle-DAG, canonicalized with `rdf-canon` (so logically identical graphs hash identically regardless of serialization), signed Ed25519.

**Practical consequence:** deletion is architecturally impossible. This collides head-on with data-erasure obligations, and that collision is an open infrastructure problem (§10, R37), not a solved one.

### 4.3 Compute and index plane — VSA/HDC

Vector Symbolic Architectures (hyperdimensional computing) provide a **retrieve-and-rerank accelerator** over the record. Hypervectors are never the source of truth; every candidate they surface is re-verified symbolically. Query rewriting (WardedRewrite) and Binary Spatter Codes are the mechanisms.

Measured (spike S2): at dimension D=10,000 the capacity cliff is ~250–500 items per bundle, with SNR ∝ √(D/K). Numerical drift over 200,000 churn cycles was **exactly zero** — so the index is rebuilt (double-buffered hot-swap) when the live set outgrows capacity, not because vectors degrade.

### 4.4 Deductive spine

- **Warded Datalog±** — the core inference language. Chosen for PTIME data complexity *with* existential rules, which is what allows the system to reason about entities it hasn't seen while staying tractable.
- **SHACL** for shape/structural validation, **PSL** for soft constraints.
- **DatalogMTL** for metric and dense temporal reasoning; **DRed/DRedMTL** for incremental view maintenance so a new fact doesn't force a full re-derivation.

**Provenance is emergent.** Proof trees fall out of the warded chase. There is no separate provenance log to keep in sync — the derivation structure is the audit trail. This is the single highest-leverage choice in the substrate.

### 4.5 Uncertainty and contradiction

- **Subjective Logic / EBSL** — every assertion carries an opinion `(belief, disbelief, uncertainty, base-rate)`. Note that *uncertainty* is a distinct dimension from *disbelief*: "we don't know" and "we think not" are different states, and collapsing them is exactly the failure mode axiom 2 exists to prevent.
- **Dunn's Opinion Tetrahedron** extends this with a **conflict** dimension — sources actively disagreeing is a distinct epistemic state from evidence being sparse.
- **Belnap-Dunn / LET paraconsistency** — the logic tolerates `P ∧ ¬P` without deriving everything (no explosion).

**The C5 Separation Rule** governs which mechanism applies — this is one of the architecture's strongest results, converged on independently by four research documents:

| Conflict type | Handling | Rationale |
|---|---|---|
| **Schema / TBox** ("a Person cannot be an Organization") | **Belief revision** — kernel contraction, retract minimally | A broken schema poisons all downstream inference; it must be repaired |
| **Fact / ABox** ("source A says 4,200 employees, source B says 3,900") | **Paraconsistent isolation** — hold both, flag conflict | Facts legitimately disagree; forcing a winner destroys information and hides the disagreement |

---

## 5. The Reasoning Kernel (Phase 4)

Answers *what is true* and *what would happen if*. Four subsystems.

### 5.1 Dual-process neuro-symbolic loop

System-1 (neural) proposes; System-2 (symbolic) verifies. Concretely: C-ABL (curriculum abductive learning) with ABL-Refl reflection. The neural side is fast, broad, and untrusted; the symbolic side is slow, narrow, and authoritative. Nothing the neural side produces enters the record unverified.

### 5.2 Bimodal constraint solving

Hard sub-problems are handed to dedicated solvers — SMT (Z3-class) or ASP (clingo-class) — which return results that are sealed back as certified assertions. The solver is an organ; the certificate is the skeleton.

### 5.3 Causal Projection Layer

Pearl's rungs 2 and 3 (intervention, counterfactual) require *graph surgery* — cutting incoming edges to an intervened variable. That mutates a graph. The record cannot be mutated.

Resolution: project a **transient sub-graph** out of the record, perform surgery on the projection, and record the intervention as a new `gufo:Situation` successor. The record stays monotone; the foreign computation happens elsewhere and hands back a certificate. Counterfactuals use the 3-step abduction–action–prediction solver over this layer, with strict factual/counterfactual provenance isolation (`isCounterfactual` + BLAKE3) so speculative branches never contaminate the factual record.

**Measured problem (spike S4):** the design assumed projections would be "a few hundred nodes." That was **falsified** — the projection is the *ancestor set*, roughly 50% of a sparse graph and growing with N. Counterfactual solve took ~320ms at 10⁵ nodes even for a trivial linear-Gaussian model. Projections are large, frequent, and the dominant physical workload. This opened OQ-032.

### 5.4 Identifiability and refusal

When a causal query is not identifiable from the available graph, the system **refuses and explains** rather than returning a number. Spike S5 confirmed the safe direction works — it refused an unidentifiable bow-arc case instead of fabricating — but also found the gate *over-abstained*, refusing a frontdoor-identifiable case because the implementation only knew the backdoor criterion. Full Shpitser-Pearl ID is therefore a hard requirement, not an optimization.

---

## 6. The Decision Layer (Phase 5)

Answers *what we should do*. Eight engines: decision theory, probabilistic forecasting, simulation, optimization, multi-objective, scenario, strategic planning, game theory.

### 6.1 Unified Decision-IR

**The phase's opening fork, resolved:** all eight engines compile into **one solver-agnostic intermediate representation**, projected once from the record — inspired by MathOptInterface, extended to carry uncertainty sets, Subjective-Logic belief masses, MCDA utilities, and game payoffs. Federated per-engine adapters were rejected: they fragment provenance and destroy uniform auditability, which is the whole product.

### 6.2 The VoI control spine

Value of Information / Computation / Experimentation is the **control signal for the entire platform**, not a feature of one engine. It decides what is worth computing next: which forecast to run, which simulation to spend on, which causal query to ask, when to stop researching. It is the mechanism that ties the decision layer back down to the reasoning kernel and bounds compute.

### 6.3 γ-pruning — the phase's load-bearing convergence

All eight engines *independently* arrived at **decision-relevance γ-pruning** as the governor of projection size: prune anything whose influence on the decision falls below threshold γ. This eight-way independent convergence is the strongest signal the project has seen since the C5 rule, and it is the primary mitigation for S4's falsified projection-size premise.

The residual problem is that γ must be calibrated **dynamically**, under concurrency and a compute budget — an unsolved runtime control problem (OQ-039).

### 6.4 Recording a decision

A decision is a first-class DECISION-layer object recorded as a new `gufo:Situation` successor — never a mutation. Its provenance is a proof tree linking the chosen action to the evidence, utilities, and kernel outputs that justified it. "Why did the system decide X on 3 March?" is answerable by reconstruction, not by log archaeology.

---

## 7. The two meta-patterns

These recur at every layer and are the closest thing the architecture has to a thesis. Both have now held across five research phases.

### 7.1 Determinism wrapping probabilism

A deterministic, auditable spine (Datalog / SHACL / Lean) gates probabilistic organs (LLMs, neural models, statistical estimators, solvers) at its periphery. Every hand-off is wrapped in a proof-carrying certificate.

The organs are **replaceable**; the skeleton is not. Swapping an LLM vendor should change quality, never guarantees.

**Economic payoff (spike S3):** because certificate checks are deterministic, they cost **zero LLM calls**. A naive "LLM-judge every hand-off" design would push the expected per-goal call count from ~98 to ~178. The pattern deletes that entire cost term.

**This was tested for real and the result is split — see §8.**

### 7.2 Project out of the monotone record for a foreign compute regime

Heavy specialized computation never runs *on* the record. It runs on a **transient projection** and hands results back as certified new assertions. Instances: the VSA plane, the Causal Projection Layer, the Decision-IR, simulation. Four independent instances arrived at the same shape.

The cost of this pattern is that **projections are the dominant physical workload** — their extraction, caching, invalidation, and placement are the central infrastructure problem (Phase 6).

---

## 8. Certificates — the mechanism, and its measured inadequacy

This section matters more than its length suggests. It is the project's most important negative result.

### 8.1 What a certificate is

A deterministic, pure-code check that an output may enter the record. The reference spike implemented five rules over an extraction task:

| Rule | Checks | Layer |
|---|---|---|
| C1 | schema — required fields, correct types (SHACL-ish) | syntax |
| C2 | vocabulary — predicate ∈ closed set | syntax |
| C3 | provenance — source id matches the supplied document | attribution |
| C4 | range — 0 ≤ confidence ≤ 1 | syntax |
| C5 | grounding — subject and object appear verbatim in the source | CONTENT |

Explicit abstention (`{"abstain": true, "reason": ...}`) passes. Honesty is not scored as failure.

### 8.2 The mechanism works — confirmed

Spike S7/S7b ran this against real LLM APIs on **two vendors**, with a byte-identical deterministic spine and only the client class differing. A runtime lock (`spine_lock`) raised an exception if the checker ever attempted an API call.

**Zero violations across 15 + 13 checker invocations on both vendors.** Certificate checking really is deterministic and really costs zero LLM calls. This closed a conditional that had been outstanding since spike S3 and put the economic argument of §7.1 on measured ground.

### 8.3 The certificate is not sufficient — refuted

Against a criterion registered *before* the run ("a gate that never fires is decorative"), the gate caught **zero** violations across 15 tasks and **false-accepted 2 of 4 adversarial cases**:

- **Near-neighbour predicate substitution.** Source: *"Woodgrove Bank **invested** 40 million euros in Relecloud."* Output asserted `partnered_with`, confidence 0.7 — and passed, because C2 checks only *list membership*, never whether the substituted predicate is the relation the sentence asserts.
  The critical detail: the *distant* verbs in the same test (`sued`, `terminated a contract`) **abstained correctly**. The failure is specifically at semantic near-neighbours — which means **widening the controlled vocabulary makes this worse**, by increasing neighbour density.

- **Layer-boundary violation.** Output subject: `"The Seattle-based online retailer"` — a definite description the document never resolves to a named entity. It passed C5 because verbatim presence is a **CONTENT** property while identity is an **ENTITY** property. A grounding rule structurally *cannot* enforce that boundary. An assertion entered the record clean with an unresolved referent.

- **Organ-dependent strictness.** The *same* certificate was too **loose** on one vendor and too **tight** on another: on the second vendor, C5 rejected correct extractions because the model had normalized a quantity (`"4,200 people"` → `4200`), and the repair loop could not recover since the normalization was the correct reading. **Spine invariants transferred across organs; certificate calibration did not.**

- **A discarded free signal.** The organ hedged exactly where it was wrong — 0.70 and 0.85 on the two false accepts versus ~0.9+ on correct ones. C4 validates confidence's *range* and throws away its *value*. A calibrated threshold would have caught the first false accept at zero cost.

### 8.4 The structural conclusion

> **C1–C5 are sound on syntax and provenance but incomplete on semantics.** Every rule constrains an assertion's *form* and *attribution*; none constrains whether the asserted relation *holds*.

This generalizes to every certificate in the architecture. Combined with S5's over-abstention, three independent spikes now fail in **two opposite directions** — over-rejecting recoverable correct answers, and under-rejecting well-formed wrong ones. Gate *authoring*, not gate *existence*, is the open engineering problem.

**The binding constraint on any fix:** an additional semantic check **must not be an LLM call**, or the zero-call guarantee just confirmed in §8.2 collapses, taking the cost model and the auditability argument with it. This is tracked as OQ-043 and currently **gates any implementation of the certificate subsystem**.

---

## 9. Empirical results — what has actually been measured

Seven throwaway spikes. These override architectural intuition wherever they conflict with it.

| Spike | Question | Result |
|---|---|---|
| **S0** | Are the cited systems real? | Underlying science confirmed. Named systems were "real but post-cutoff," not fabricated — verified 7/7 |
| **S1** | Is the substrate fast enough to scan? | **0.59s** worst recursive query on a 10⁷-edge decision-shaped graph. **Raw scan is not the bottleneck.** The scalability risk lives in the *semantic* layer, not storage |
| **S2** | VSA capacity and drift | Cliff at ~250–500 items/bundle at D=10k; drift **exactly zero** over 200k cycles. Hot-swap triggers on capacity, not degradation |
| **S3** | LLM cost per research goal | ~**19 / 98 / 484** calls (low/expected/high), **dominated by data volume** (docs × extraction, claims × critics), not planner structure |
| **S4** | Is the causal projection small? | **Falsified.** Projection = ancestor set ≈ 50% of a sparse graph; ~320ms counterfactual solve at 10⁵ nodes. Opened OQ-032 |
| **S5** | Does the identifiability gate refuse safely? | Safe direction **confirmed** (refuses rather than fabricates), but **over-abstains** — full Shpitser-Pearl ID required |
| **S7/S7b** | Is the deterministic spine real? | Mechanism **confirmed** on two vendors (0 LLM calls). Certificate sufficiency **refuted** (0 caught, 2/4 adversarial false-accepted). Opened OQ-043 |

Two premises falsified, two mechanisms confirmed. Nothing has killed the architecture; two things have bounded it.

---

## 10. Open risks

Ranked by how much of the architecture each would take down.

1. **OQ-043 — certificate authoring** *(gates implementation)*. §8. If the semantic gap cannot be closed without a probabilistic component, it hits the certificate subsystem, the S3 cost model, and the "determinism wrapping probabilism" thesis simultaneously.
2. **OQ-023 — semantic-layer scalability** *(leading scalability risk)*. Warded Datalog± and belief revision parallelize only for **homomorphically decomposable** rules; non-decomposable inference serializes. Mitigated by compile-time decomposability validation, not closed. Note that S1 relocated this risk *away* from storage — do not confuse the two.
3. **OQ-032 / OQ-039 — projection blow-up and γ calibration**. γ-pruning is the agreed governor, but calibrating γ dynamically under concurrency and budget is unsolved.
4. **OQ-044 — the infrastructure fork** *(open, Phase 6)*. Reasoning-native engine vs. disaggregated lakehouse. S1's measurement materially weakened the "we must own the storage engine" argument.
5. **Immutability vs. erasure**. Append-only is architecturally incompatible with deletion rights. Crypto-shredding, content/anchor separation, and tombstoning each leave a different residue, and each weakens re-derivability to a different degree. Unresolved.
6. **Inference-channel leakage**. In a reasoning system, access control on base facts is insufficient — a proof tree is *by construction* a disclosure of its premises. Explainability and confidentiality are in direct tension.
7. **Citation recency**. Much of the cited literature postdates common model training cutoffs. Verified real where checked (7/7), but each named system needs re-confirmation at the implementation gate.

---

## 11. Current status

| | |
|---|---|
| Phases 1–5 | **Complete** — Foundations, Knowledge Representation, Research Engine, Reasoning Kernel, Decision Intelligence |
| Four-layer world model | **Specified end-to-end** (CONTENT → ENTITY → ASSERTION → DECISION) |
| Phase 6 (Infrastructure) | Prompts written (R34–R41); opening fork OQ-044 open |
| Architecture decisions | ADR-001 … ADR-065 |
| Spikes | S0–S7b run |
| **Product code** | **None.** Implementation is explicitly forbidden until the implementation gate |

**What an engineer should take from this:** the specification is unusually complete and unusually well-instrumented for a system that does not exist. Two of its premises have already been falsified by its own tests, and both falsifications are documented rather than absorbed. The nearest thing to a blocker is OQ-043 — the system knows how to build a gate that is provably cheap and deterministic, and has proven that such a gate, as currently authored, does not catch what it needs to catch.

---

## 12. Glossary

| Term | Meaning |
|---|---|
| **ADR** | Architecture Decision Record — a numbered, dated, rationale-bearing decision |
| **OQ** | Open Question — a numbered unresolved problem, tracked until closed |
| **Anchor / Delta** | Immortal identity / append-only change against it, closed by transaction-time |
| **Bitemporal** | Two time axes: valid time (when true) and transaction time (when believed) |
| **Warded Datalog±** | Datalog extension with existential rules, PTIME data complexity — the deductive spine |
| **Chase** | The forward-inference procedure that computes the fixpoint of Datalog rules |
| **EBSL** | Evidence-Based Subjective Logic — opinions as (belief, disbelief, uncertainty, base-rate) |
| **Opinion Tetrahedron** | Dunn's extension adding a *conflict* dimension |
| **Belnap-Dunn / LET** | Paraconsistent logics — tolerate contradiction without explosion |
| **C5 Separation Rule** | Schema conflicts → belief revision; fact conflicts → paraconsistent isolation |
| **gUFO / UFO-L** | Foundational upper ontologies (OWL 2 DL); the fixed ~100-class layer |
| **VSA / HDC** | Vector Symbolic Architectures — hyperdimensional retrieve-and-rerank accelerator |
| **Certificate** | Deterministic check gating a probabilistic output's entry into the record |
| **Proof-carrying** | The output ships with a checkable derivation, not a generated explanation |
| **Organ vs. skeleton** | Replaceable probabilistic component vs. the deterministic spine that gates it |
| **Projection** | Transient sub-graph extracted from the record for a foreign compute regime |
| **Decision-IR** | The single solver-agnostic representation all decision engines compile into |
| **VoI / VoC / VoE** | Value of Information / Computation / Experimentation — the control spine |
| **γ-pruning** | Discarding elements whose decision-relevance falls below threshold γ |
| **Spike** | A throwaway experiment answering exactly one question; code is discarded |
