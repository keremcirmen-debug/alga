# Phase 7 — Application Layers: Research Prompts (R42–R50)

**Created:** 2026-07-25 · **Revised:** 2026-07-25 (RM-6, market anchor) · **Bible:** v0.8.1 · **Roadmap:** Phase 7 (Manifesto "PHASE 6 — APPLICATION LAYERS", renumbered by RM-4). Executes the pending **RM-3** ("Human-AI Decision Interaction").

Phases 1–6 specified **what the system knows, how it reasons, how it decides, and how it runs.** The sentence is complete end-to-end: raw document → canonicalized signed ledger entry → warded chase → γ-bounded causal projection → Decision-IR → solver → deterministic certificate → recorded decision, on a defined physical topology with a measured capacity model.

Phase 7 asks the only question never asked in this program: **does any of it survive contact with a real domain, a real human, and a real market?**

Three constraints shape every prompt below.

**1. This is the first phase that can only produce bad news.** Phases 1–6 built. Phase 7 tests. A document reporting "the architecture fits this domain well" has almost certainly not looked hard enough — the value is concentrated where the settled architecture **fails**, and every document is required to name at least one such place.

**2. The economic ceiling (R-6 / ADR-099).** Above ~10⁵ documents the platform is non-viable for low-to-medium-value decisions. Structural: you pay to extract every document, decision value does not scale with corpus size. Most of the Manifesto's ten verticals are already excluded by the program's own cost model.

**3. The market anchor (RM-6, new).** The program is **based in Istanbul and its first customers will be Turkish**. Selling into the US near-term is not realistic. This is not a cosmetic overlay on the research — it changes the cost model on both sides, changes the regulatory frame, changes which data is cheap, and — most consequentially — **changes the language the extraction and certificate layer operates in**, which lands directly on the program's single largest open risk.

---

## RM-5 — Roadmap modification: verticals → architectural axes (2026-07-25)

**The Manifesto's Phase-7 list of ten domain verticals is superseded by documents that probe *architectural axes* rather than enumerate markets.**

*Reason.* Ten parallel documents on the same template would produce ten restatements of the settled architecture with domain nouns substituted, at ten times the cost and near-zero marginal information. Worse, R-6 already rules several of them out economically, so the exercise would generate confident designs for businesses the program has itself shown to be unviable.

| Manifesto item | Disposition |
|---|---|
| Financial Intelligence | **R45** — kept. Economic best case under R-6; strongest adversarial/regulatory test. |
| Legal Intelligence | **R46** — kept, merged with **Government Intelligence**. Both normative/deontic; UFO-L and the C5 Separation Rule face the same test in each. |
| Healthcare Intelligence | **R47** — kept. Hardest test of the causal layer, of calibrated honesty under liability, and of ADR-078's erasure residue. |
| Scientific Discovery | **R48** — kept. The only domain that asks the platform to *generate*; sharpest collision with R-6. **Weakest fit to the RM-6 market anchor — see the trim note below.** |
| Manufacturing + Supply Chain + Cyber | **R49** — merged, and framed as the designated **negative case**. R-6 predicts these fail; the document tests that prediction rather than evading it. |
| Enterprise Intelligence | **Absorbed by R42 and R50.** Not a domain with its own ontology and decision structure — it is the horizontal case, which the adaptation framework and capstone already cover. |
| Cross-Domain Decision Intelligence | **R50** — kept as capstone. |

*Added, not in the Manifesto's list:*

| Document | Reason |
|---|---|
| **R42 — Domain Adaptation Framework** | The Manifesto placed the adaptation framework in the *deliverable*, after ten verticals. Backwards: without a settled adaptation mechanism each vertical invents its own and none compose. Opens the phase, carries fork **OQ-061**. |
| **R43 — Turkish-Language Substrate & Morphological Certificates** | Added by **RM-6**. See below — this is not a localization document, it is a certificate-layer document that happens to be about Turkish. Carries fork **OQ-062**. |
| **R44 — Human-Decision Interface & Contestability** | **Executes RM-3, pending since Phase 1.** Six phases produced a certified decision and *nothing has designed how a human receives, interrogates, contests, or overrides one.* The value proposition is auditability, and auditability is a claim about a reader. |

---

## RM-6 — Roadmap modification: market anchor (2026-07-25)

**Phase 7 is anchored to Turkey / Istanbul as the first market. The architecture stays universal; the application layer does not.**

*Reason.* The program is Istanbul-based with no US presence, references, or procurement path. Designing the application layer for a US enterprise buyer would produce research that cannot be executed, and — because the application layer is where economics and language live — would get the two most consequential parameters wrong.

**What this actually changes (and why it is research, not localization):**

1. **The cost model moves in opposite directions on its two terms, and nobody has computed the net.** LLM extraction is USD-denominated with no regional discount, and **Turkish text costs materially more tokens per unit of content than English** under current tokenizers — so the dominant cost term (S3: docs × extraction) gets *worse*. But domain-pack authoring, certificate-lexicon maintenance, and the human decision time R44 will price are **engineer- and analyst-hours denominated in TRY**, substantially cheaper in Istanbul — so the second-largest term gets *better*. **R-6's frontier must be recomputed, not inherited.** Which way it nets out is one of the most valuable computations available in this phase.

2. **Decision values are lower, so the viable band is narrower.** R-6 says the natural market is high-value, low-frequency. In a Turkish enterprise the same decision class carries a smaller absolute value than its US counterpart, which pushes the ceiling **down** and makes domain selection much less forgiving.

3. **The language change lands on the program's biggest open risk.** Every certificate mechanism adopted in Phase 6 — SemLink frame alignment (ADR-087), the frame lexicon, the relator tables — rests on **English** resources (FrameNet, VerbNet, PropBank) and on a text→frame path S8 showed has no good implementation except a **trained English parser** (OQ-060, R-8). Turkish has no resource of comparable coverage. **This is either the program's worst problem or, per R43's central hypothesis, an unexpected structural advantage — and the difference is worth a dedicated document.**

4. **The regulatory frame is KVKK and Turkish sectoral regulators** (BDDK, SPK, EPDK, Rekabet Kurumu, Sağlık Bakanlığı/SGK), not GDPR/SEC/FDA. KVKK is GDPR-adjacent but not identical, and the erasure analysis (ADR-078, R-7) must be re-run against it.

5. **Which data is cheap changes — and this may be the single largest economic lever.** Turkey has unusually strong *mandatory structured* state digital infrastructure: **GİB e-fatura / e-arşiv / e-irsaliye / e-defter**, **MERSİS**, **KAP** disclosures, **EKAP** public procurement, **UYAP** and Yargıtay decisions, **TÜİK**, **MEDULA**. Structured data **bypasses LLM extraction entirely**, which attacks R-6's dominant cost term at its root. This advantage is specific to this market and does not exist in the same form in the US. **Every vertical document must state which of its inputs are structured-and-free versus unstructured-and-expensive.**

*Documents are still written in ENGLISH* (standing program convention: working language Turkish, artifacts English). The **subject** is Turkey; the **prose** is English.

*Trim note.* If the phase must be reduced to eight documents for cost, **R48 (Scientific Discovery) is the one to drop** — it is the weakest fit to the market anchor (literature-scale corpora are exactly what R-6 excludes, and Turkey has a thin commercial research-intelligence market). It is also the most intellectually interesting document in the phase, so this is a real trade-off and the call is the Chief Architect's. Recommendation: **keep it, run it last in Wave 3**, since its retraction-cascade mechanism (§3) is architecturally valuable independent of the market.

---

## Dependency & wave plan

- **Wave 1 runs R42 and R43 together.** Both are substrate questions every vertical inherits, and they are independent of each other: R42 settles whether a domain is a configuration or a fork; R43 settles whether the certificate layer can operate in Turkish at all. A vertical written before either is answered is guesswork.
- **Wave 2 pairs the interaction layer with the two domains R-6's frontier most plausibly admits in Turkey.** R44 (RM-3) must land early because every vertical needs the human-facing contract.
- **Wave 3 runs the three hardest tests**, including the deliberate negative case.
- **R50 is the capstone and runs LAST.** It separates the genuinely horizontal from the merely apparently horizontal, prices domain onboarding in Istanbul terms, and names the single Turkish vertical to build first.

**Recommended waves:**
- **Wave 1 (parallel):** R42 Domain Adaptation Framework (OQ-061), R43 Turkish-Language Substrate (OQ-062).
- **Wave 2 (parallel):** R44 Human-Decision Interface & Contestability, R45 Financial & Capital Allocation, R46 Legal, Regulatory & Public-Sector.
- **Wave 3 (parallel):** R47 Healthcare & Life Sciences, R48 Scientific Discovery, R49 Operations / Supply Chain / Cyber (negative case).
- **Wave 4:** R50 Cross-Domain Synthesis & the First Vertical (capstone).
- **Parallel track (RM-7), any time from now, MUST land before R50:** **R51 Existing Systems — Architecture Review & Build-vs-Buy Re-adjudication.** Independent of the verticals; it answers to ADR-100's implementation gate rather than to a domain, and R50's build-vs-buy section consumes it.

**ADR numbering continues at ADR-101+; open questions at OQ-061+; rejected alternatives at RJ-033+.** Source documents self-number into occupied ranges in *every* wave without exception — Phase 4 collided on 009/010/015/016/026/027; Phase 5 had two documents claiming the same range simultaneously; Phase 6 collided again. **Renumber on integration; never trust the document's numbers.**

---

## SHARED PREAMBLE (prepend to EACH prompt below)

```
You are a Chief Scientist contributing one research document to an ongoing program that is
designing a universal Decision Intelligence Platform. This is a RESEARCH document, not an
implementation guide and NOT a market analysis. Cite established, verifiable literature
(venue + year + authors); explicitly flag any citation you cannot anchor. Compare approaches and
give a reasoned verdict -- avoid generic startup advice, vendor marketing, and consulting-deck
framing. If a section of your document could appear in a sales brochure, it does not belong here.

You are designing the APPLICATION layer. Everything below you is SETTLED across six completed
research phases and eight executed spikes. Do not re-litigate it. Your job is to find where it
BREAKS on contact with a real domain, a real human, and a real market.

THIS PHASE'S DEFINING INSTRUCTION: a document reporting that the architecture fits its subject
well has not looked hard enough. You are REQUIRED to name at least one place where the settled
architecture is inadequate, mis-specified, or uneconomic for your subject, and to say what it
would cost to fix. A finding that some part of the platform must change is the most valuable
output you can produce; the program has already reversed itself on measured evidence four times
(spikes S4, S5, S7, S8) and treats that as success, not failure.

=== MARKET ANCHOR (binding on every document in this phase) ===
The program is based in ISTANBUL and its first customers will be TURKISH. Selling into the US
near-term is not realistic (no local presence, no references, no procurement path). The
ARCHITECTURE remains universal -- that is not in question here -- but the APPLICATION layer is
designed for this market first, and that changes four things you must handle explicitly:

(a) THE COST MODEL MOVES IN BOTH DIRECTIONS AND THE NET IS UNKNOWN. LLM extraction is
    USD-denominated with no regional discount, and Turkish text costs materially MORE TOKENS per
    unit of content than English under current tokenizers (agglutinative morphology fragments into
    many subword pieces) -- so S3's dominant cost term gets WORSE. But domain-pack authoring,
    certificate-lexicon maintenance, and analyst decision time are engineer-hours denominated in
    TRY and substantially cheaper in Istanbul -- so the second-largest term gets BETTER. R-6's
    frontier must be RECOMPUTED for this market, not inherited. If your document touches
    economics, do this arithmetic explicitly rather than assuming either direction.

(b) DECISION VALUES ARE LOWER, SO THE VIABLE BAND IS NARROWER. R-6 says the natural market is
    high-value, low-frequency decisions. The same decision class in a Turkish enterprise carries a
    smaller absolute value than its US counterpart, pushing the ceiling DOWN. Domain and use-case
    selection is therefore much less forgiving than it would be elsewhere. Name what you exclude.

(c) THE REGULATORY FRAME IS TURKISH. KVKK (Kisisel Verilerin Korunmasi Kanunu) rather than GDPR as
    the primary regime -- GDPR-adjacent but NOT identical, and the crypto-shredding/erasure
    analysis (ADR-078, R-7) must be re-run against it rather than assumed to carry over. Sectoral
    regulators: BDDK and SPK and TCMB (finance), EPDK (energy), Rekabet Kurumu (competition),
    Saglik Bakanligi and SGK (health), KVKK Kurumu (data). Turkish law is CIVIL/CODIFIED, not
    common-law precedent -- which matters more than it sounds and is R46's subject.

(d) WHICH DATA IS CHEAP IS DIFFERENT HERE, AND THIS MAY BE THE LARGEST ECONOMIC LEVER AVAILABLE.
    Turkey has unusually strong MANDATORY STRUCTURED state digital infrastructure: GIB e-fatura /
    e-arsiv / e-irsaliye / e-defter (electronic invoicing and ledgers, mandatory across wide
    swathes of commerce), MERSIS (central trade registry), KAP (public-company disclosure
    platform), EKAP (public procurement), UYAP and published Yargitay decisions, TUIK, MEDULA
    (health claims). STRUCTURED DATA BYPASSES LLM EXTRACTION ENTIRELY, which attacks R-6's
    dominant cost term at its root, and this advantage does not exist in the same form in the US.
    EVERY document must state which of its domain's inputs are STRUCTURED-AND-CHEAP versus
    UNSTRUCTURED-AND-EXPENSIVE, and what fraction of its decision-relevant evidence falls in each.
    Do not overclaim: verify what these sources actually contain and who may lawfully access them,
    and flag any you cannot confirm.

Write the document in ENGLISH (program convention), about Turkey.
=== END MARKET ANCHOR ===

SETTLED ARCHITECTURE (do not redesign; find where it fails you):
- System of Record: RDF-star + OWL, bitemporal Anchor+Delta ledger, APPEND-ONLY (no physical
  deletion; deltas close by transaction-time, anchors are immortal). Content is Merkle-DAG +
  rdf-canon + Ed25519 signed. The record is strictly MONOTONE and is NEVER mutated. Decisions are
  recorded as new gufo:Situation successors, never as mutations.
- Deductive spine: Warded Datalog+- (PTIME, existential rules) + SHACL + PSL; DatalogMTL for
  metric/dense time with DRed/DRedMTL incremental view maintenance. Provenance is EMERGENT proof
  trees from the warded chase, not a separate log.
- Upper ontology: gUFO (OWL 2 DL) + UFO-L, ~100 fixed weight-1.0 classes plus a GOVERNED LEARNED
  DOMAIN LAYER (meta-typing + OntoClean + non-prioritized belief-base revision). UFO-L relators
  carry the deontic/legal semantics.
- Compute/index plane: VSA/HDC retrieve-and-rerank ACCELERATOR over the record, never source of
  truth; measured capacity cliff at D=10k => ~250-500 items/bundle.
- Uncertainty: Subjective Logic / EBSL + Dunn's Opinion Tetrahedron (adds conflict); paraconsistent
  facts via Belnap-Dunn/LET. Contradiction handling is the C5 Separation Rule: schema/TBox conflict
  -> belief revision (kernel contraction); fact/ABox conflict -> paraconsistent isolation.
- Reasoning Kernel (Phase 4): dual-process neuro-symbolic loop (System-1 neural proposal /
  System-2 symbolic verification); bimodal constraint solving to SMT/Z3-class and ASP/clingo-class
  solvers; a DEDICATED CAUSAL PROJECTION LAYER where do-calculus surgery and a 3-step
  counterfactual solver run on a TRANSIENT projected sub-graph, sealed back by certificate.
- Decision Layer (Phase 5): ALL decision engines (forecasting, simulation, optimization,
  multi-objective, scenario, game theory) compile into ONE solver-agnostic DECISION-IR projected
  once from the record. Federated per-engine adapters were REJECTED. A Value-of-Information /
  Computation / Experimentation spine decides what is worth computing next, and DECISION-RELEVANCE
  GAMMA-PRUNING is the universal governor bounding every projection.
- Infrastructure (Phase 6): SEAM-DEFINED HYBRID (ADR-066) -- the immutable ledger on open
  commodity storage, a co-located reasoning tier holding working set and projections, with the
  seam at the bitemporal transaction-time commit horizon. Monotonicity buys coordination-freedom
  via CALM (ADR-067): only TBox contraction and anchor creation need consensus. Projections are
  RE-DERIVABLE RECIPES, never stored (ADR-069). The deterministic spine runs in an attested TEE
  with network adapters disabled at launch (ADR-082). Erasure is crypto-shredding via ephemeral
  cryptographic envelopes (ADR-078).

TWO SIGNATURE META-PATTERNS (held six times across Phases 1-6; the first was directly measured,
and QUALIFIED, by spikes S7 and S8 -- see EMPIRICAL RESULTS):
1. "Determinism wrapping probabilism": a deterministic, auditable spine (Datalog/SHACL/Lean) gates
   probabilistic (LLM/neural/statistical) organs at its periphery; every hand-off is wrapped in a
   proof-carrying certificate. Solvers and models are replaceable ORGANS, never the skeleton.
   APPLICATION COROLLARY: a domain expert does not experience a skeleton and an organ. They
   experience one answer. Where the pattern's seam becomes visible to a user -- an abstention, a
   refusal, a hedge, a "the gate rejected this" -- that seam is a PRODUCT SURFACE, and nobody has
   designed it.
2. "Project out of the monotone record for a foreign compute regime": heavy specialized computation
   runs on a transient projection FROM the record and hands results back as certified new
   assertions. APPLICATION COROLLARY: every domain arrives with its own established compute regime
   (a risk engine, a clinical model, a solver, an ERP) that its practitioners will not abandon. Ask
   whether that regime is a projection target the pattern already covers, or a genuine
   counterexample.

EMPIRICAL RESULTS you must design against (measurements from executed spikes, not assumptions):
- S1 (10^7-edge decision-shaped graph, DuckDB): worst recursive query 0.59s. RAW SCAN IS NOT THE
  BOTTLENECK. The scalability risk lives in the SEMANTIC layer, not in storage.
- S2 (VSA): capacity cliff at D=10k ~ 250-500 items/bundle; churn drift EXACTLY ZERO over 200k
  cycles.
- S3 (analytical): LLM calls per research goal ~19/98/484 (low/expected/high), DOMINATED BY DATA
  VOLUME (docs x extraction, claims x critics), not planner structure.
- S4: the "few-hundred-node causal projection" premise was FALSIFIED -- the projection is the
  ANCESTOR SET, ~50% of a sparse graph, growing with N; counterfactual solve ~320ms at 10^5 nodes.
  Projections are BIG.
- S5: a causal identifiability gate OVER-ABSTAINED, refusing a case the frontdoor criterion could
  legitimately identify. Safe, but it discarded a recoverable correct answer.
- S7/S7b (real LLM APIs, two vendors, ENGLISH corpus): ADR-037's zero-LLM-call deterministic spine
  CONFIRMED -- zero violations across 28 checker invocations on two vendors. But the certificate's
  SUFFICIENCY was REFUTED: the gate caught ZERO violations and false-accepted 2 of 4 adversarial
  tasks.
- S8 (zero-cost replay of S7's recorded payloads through Phase 6's redesigned gate) -- THE RESULT
  THIS PHASE MUST INTERNALIZE: on the 17-case corpus the fix was derived from, 17/17. On six
  HELD-OUT probes, 1/6. The three measured defects are genuinely closed, but two NEW false-accept
  classes appeared immediately outside the corpus, both erring UNSAFE: (i) ARGUMENT ROLE INVERSION
  -- "Fabrikam was acquired by Northwind" yields acquired(Fabrikam, Northwind), backwards, and
  passes every gate, because the gate verifies WHICH relation is asserted and never WHO PLAYS WHICH
  ROLE; (ii) INTRA-FRAME SCOPE -- "acquired a 12 percent stake in Coho Vineyard" yields
  acquired(Proseware, Coho Vineyard) and passes, because the gate discriminates BETWEEN frames and
  is blind WITHIN one. GENERAL LESSON, which applies to every acceptance criterion you propose:
  A FIX DERIVED FROM A CORPUS SCORES NEAR-PERFECTLY ON THAT CORPUS AND TELLS YOU ALMOST NOTHING.
  If your document proposes a domain benchmark, evaluation set, or acceptance gate, it must be
  authored WITHOUT SIGHT OF the mechanism it tests, and you must say so.
  NOTE ALSO: every one of these spikes ran on ENGLISH text with ENGLISH lexical resources. Under
  the market anchor, none of the certificate results can be assumed to transfer. R43 owns this.

=== WAVE 1 RESULTS (R42, R43 — integrated 2026-07-25, Bible v0.8.2). BINDING ON R44-R50. ===
Two documents have already run. Do not re-litigate their verdicts; inherit them, and note where they
constrain you.

- OQ-061 RESOLVED (ADR-103): a domain is NEITHER a configuration NOR a fork. TIER 1 universal core is
  IMMUTABLE in every deployment; TIER 2 is the governed declarative domain pack (a 7-tuple asserted
  onto the ledger as bitemporal gufo:Situation successors, versioned by closing the prior
  transaction-time horizon); TIER 3 is an ENUMERATED set of variation points -- temporal profile
  (bitemporal vs DatalogMTL), solver binding (SMT vs ASP), Subjective Logic priors -- each fenced by
  three invariants: runs strictly as a TRANSIENT PROJECTION off the append-only ledger, executes in
  an ATTESTED TEE returning a signed certificate, and is recorded as a RE-DERIVABLE RECIPE. If your
  domain needs something the Tier-3 list does not contain, SAY SO EXPLICITLY -- the universality
  claim now rests on that list being stable, so a new variation point is a first-order finding.
- Pack rule CONTRACTION is a TBox event: consensus per ADR-067, DRed deactivates dependent
  derivations for CURRENT-VALID-TIME ONLY, historical proof trees stay re-derivable.
- Cross-tenant shared learned layers are REJECTED (RJ-034): compiled lexicons and SHACL constraint
  frequencies encode proprietary risk tolerances, so a competitor could recover a rival's thresholds
  by probing a shared lexicon. Do not propose one.
- OQ-023/OQ-048 first estimate: ~82% of hand-authored enterprise rules are naturally homomorphically
  decomposable, with non-decomposability concentrated in TRANSITIVE CLOSURE OVER GLOBAL GRAPHS
  (multi-tier ownership chains, systemic supply-chain dependency). The pack compiler enforces this
  by construction, rejecting offending rules unless tagged @global_graph_projection. NOTE: the 82%
  is an ESTIMATE with no stated corpus or method -- treat it as a hypothesis, not a measurement.
- OQ-062 CONDITIONALLY RESOLVED (ADR-101): Turkish OVERT MORPHOLOGICAL CASE is a symbolic argument-
  role oracle. Because Turkish marks role with case rather than word order, a non-probabilistic
  finite-state analyzer plus an accept-only-when-every-candidate-parse-agrees rule closes OQ-058 for
  explicit transitive constructions WITHOUT a trained parser -- OQ-060 option (b) succeeding where S8
  expected failure. PRICE: an estimated ~25% ABSTENTION (case homonymy, zero-marked indefinite
  objects, pro-drop), i.e. S5-class OVER-abstention traded for R-8's under-rejection. The figures are
  UNMEASURED; spike S9 is pending. OQ-059 intra-frame scope is UNTOUCHED by this mechanism.
- ADR-102: frame lexicons store BASE LEMMAS only; causative/passive/reflexive/reciprocal are derived
  by algebraic transformation on the PropBank role grid. Surface-form enumeration is rejected.
- ECONOMICS, now measured and binding on every cost argument you make:
    * Turkish token multiplier 1.85x-1.94x on cl100k_base/Llama-3; o200k_base 1.68x, Gemma 1.41x --
      so TOKENIZER CHOICE IS A LIVE COST LEVER, not a constant.
    * Istanbul labour $25-35/hr against $100-140/hr US: a ~70-75% reduction on all human authoring,
      lexicon maintenance and analyst review time.
    * STRUCTURED-BYPASS TABLE (this INVERTS the phase's working assumption -- read it before choosing
      a focus):
        Corporate supply-chain audit (GIB e-Fatura/e-Irsaliye)  80% structured  -55% cost  VIABLE
        Commercial credit underwriting (e-Defter, MERSIS)       75% structured  -48% cost  VIABLE
        M&A legal due diligence (unstructured data room)        15% structured  +64% cost  EXCLUDED
        Regulatory compliance monitoring (KAP + memos)          30% structured  +35% cost  EXCLUDED
      M&A diligence was a named candidate focus in R45 and compliance monitoring in R46. BOTH ARE NOW
      PROVISIONALLY EXCLUDED ON ECONOMICS. Choose a different focus or argue explicitly against this
      table with your own arithmetic.
- OQ-067 -- THE PHASE'S FIRST CONFLICT, UNRESOLVED: R42 and R43 reach OPPOSITE verdicts on whether
  ADR-078 crypto-shredding satisfies KVKK. R43 says yes (Art. 7 met by key destruction, GDPR analysis
  transfers). R42 says no -- Regulation 30224 Art. 4 defines destruction as rendering data impossible
  to access "by anyone by any means", Art. 11 mandates two-year destruction logs -- and proposes an
  OUT-OF-BAND EPHEMERAL PII VAULT (ADR-104, $50,400) where PII never enters the Merkle-DAG at all and
  re-derivation substitutes paraconsistent AnonymizedEntity stubs. NEITHER IS ADOPTED. If your domain
  touches personal data, design against BOTH branches and state which your conclusions depend on.
  Structural note that holds either way: crypto-shredding gives verifiable-but-not-re-derivable, the
  vault gives re-derivable-but-anonymized-only. Both are strictly weaker than full auditability.
- METHOD WARNING FROM WAVE 1: BOTH documents reported figures they did not measure -- R43 gave a
  precision/recall/abstention profile and then specified a spike to test the same hypothesis; R42's
  82% cites no corpus. Do not do this. If you report a number, say whether it is measured, cited, or
  estimated, and by whom.
=== END WAVE 1 RESULTS ===

=== WAVE 2 RESULTS (R44, R45, R46 — integrated 2026-07-25, Bible v0.8.3). BINDING ON R47-R51. ===
Three more documents have run. Inherit these; do not re-derive them.

- **OQ-061 WAS RE-OPENED ONE WAVE AFTER IT CLOSED, and this is the phase's most important result so
  far.** R46 found the normative domain is a REASONING-MODE FORK: monotone Warded Datalog+- cannot
  express defeasibility (lex specialis, exceptions, waivers require retracting consequences on new
  premises); a violated norm is not a falsified norm, so asserting F alongside O-not-F makes a
  deductive database inconsistent where a legal system is untroubled; and Contrary-To-Duty
  structures produce Chisholm's Paradox and Pragmatic Oddity. Remedy: Defeasible Deontic Logic
  (Governatori) with explicit superiority relations, admitted as a NEW ADR-103 Tier-3 variation
  point (ADR-110, 6 engineer-months). ADR-103 survived as a MECHANISM -- but it was adopted with an
  explicit warning that the universality claim rests on the Tier-3 enumeration being STABLE, and the
  FIRST domain tested grew it. This is now risk **R-9**.
  **CONSEQUENCE FOR YOU: if your domain needs a reasoning mode, temporal semantics, solver family or
  certificate machinery that Tier 3 does not already enumerate, SAY SO EXPLICITLY AND NAME IT.** Do
  not quietly assume it fits. R50 must count Tier-3 additions across all five verticals; if the
  count exceeds two, "universal platform" means "a core plus a growing pile of engines."
- **The C5 Separation Rule FAILS on norm conflict (ADR-111)** -- the first defect found in a
  Phase-2-era rule by a domain rather than by analysis. A subordinate regulation contradicting a
  statute is neither a TBox conflict (it does not corrupt the schema; it stays enacted, merely
  superseded in application) nor an ABox conflict (an administrative body cannot act from
  paraconsistent limbo). Norm conflicts BYPASS C5 and resolve in the transient projection.
  Canon expressibility, graded: lex superior FULLY deterministic (ordinal rank over a declared
  hierarchy), lex posterior FULLY deterministic (valid-time comparison), lex specialis
  SEMI-deterministic (subsumption), meta-conflict (superior vs specialis) NOT deterministic in pure
  Datalog. If your domain has priority canons, test them against this grading.
- **RM-3 is delivered (R44).** ADR-105 **BPSI** makes explanation fidelity a MECHANISM: an
  abridgement must be a homomorphic sub-graph of the proof, must omit NO defeater above gamma, and
  may invent nothing; the TEE verifies and signs it, and a client that breaks it CANNOT RENDER. If
  your document proposes any user-facing summary, narrative or dashboard, it must satisfy BPSI.
  ADR-106 splits refusals three ways (causal non-identifiability / certificate rejection / coverage
  gap) -- use those names. ADR-107 fixed a real defect: contestation is NOT merely a ledger append,
  because paraconsistent isolation re-evaluates the ancestor set (~50% of the graph per S4) on every
  append, invalidating CALM coordination-freedom for transient working sets.
- **Legal-regulatory constraints that bind the DECISION layer, not just the interface:**
    * KVKK Art. 11/1/g: an analyst who passively clicks approve leaves the processing LEGALLY
      EXCLUSIVELY AUTOMATED. The interrogation interface is therefore the COMPLIANCE ARTIFACT, not
      UX. A proof tree nobody reads is a liability shield, not accountability.
    * IYUK Art. 2(2) (ADR-112): WHERE A STATUTE GRANTS DISCRETION, THE PLATFORM MUST NOT AUTO-SELECT
      A SINGLE OUTCOME. It must project the bounded space of permissible options and leave selection
      to the authorised human. This is an architectural constraint arriving from administrative law.
    * ADR-113: gamma-pruning cannot be silent where an unread source is unmanaged liability. Every
      certificate states its epistemic coverage bounds -- structured ingested, unstructured
      ingested, pruned, and an estimated unread-dispositivity risk bound.
- **R45's domain findings that generalize:** ownership/control must be TWO reified relators, not a
  predicate with a percentage (economic ownership != voting control); transitive control derivation
  is exactly the global-graph transitive closure ADR-103's Homomorphic Structural Gate routes to
  @global_graph_projection -- **the first concrete instance of OQ-023's residual**. S5
  over-abstention is escaped by admitting NAMED ECONOMETRIC IDENTIFICATION RECIPES (IV/2SLS,
  synthetic control, staggered DiD) that seal a Causal Certificate carrying the identifying
  assumption BY NAME, rather than searching DAGs for identifiability -- **if your domain's causal
  layer would otherwise abstain on everything, this is the pattern to reuse.** ACI failure under
  structural breaks is handled by CUSUM detection -> deterministic SMT scenario envelopes ->
  an Inference Abstention Certificate. Corroboration attacks are defeated by using MERSIS ownership
  links as an INDEPENDENCE ORACLE, routing co-dependent sources to the conflict axis rather than
  summing them as evidence.
- **ADR-109, and a warning about your own fixes:** TMS-29 inflation restatement caused DELTA-CHAIN
  EXPLOSION -- N delta triples per quarter over an N-node graph, with DRedMTL degrading O(1)->O(k)
  traversing restatement chains. Consistent with S1, RAW SCAN STAYS FAST AND THE SEMANTIC REASONER
  STALLS. The fix stores literals in Normalized Real Units and rewrites on demand. **Generalize the
  lesson: any domain operation that re-expresses many historical facts at once is a delta-chain
  hazard on an append-only ledger. Check whether yours has one.** Bitemporal re-derivability was
  CONFIRMED in the same section: a 2026 audit of a 2023 decision queries valid-time 2022-12-31 at
  transaction-time 2023-03-01 and later restatements filter out automatically.
- **ADR-108 was admitted only under constraint, and the reason matters to you:** validating a
  parser's dependency tags with SHACL over THOSE SAME TAGS checks the parser using the parser. The
  role source must be ADR-101's independent finite-state analyzer. **Do not propose a verification
  gate whose evidence comes from the component it is verifying.**
- **OQ-067 NOW HAS FIVE POSITIONS ACROSS FIVE DOCUMENTS AND IS ESCALATING, NOT CONVERGING.** R45
  changed its nature: it is **REGULATOR VERSUS REGULATOR**, not immutability versus privacy. KVKK
  mandates erasure; BDDK/VUK retention and IYUK administrative record rules demand full
  re-derivability for 10-30 years; **no key-destruction scheme satisfies both.** If your domain
  touches personal data, design against BOTH branches and state which conclusions depend on which.
- **ECONOMICS -- confirmed and partly reopened.** R44 independently confirmed Wave 1's viable set
  with human time priced in: supply-chain audit $8.80 total against a $120 fee; credit underwriting
  $13.20 against $350. Exclusions confirmed on the same arithmetic: M&A $47.00 against a $210 fee
  (22.3% of margin), compliance monitoring $28.60 against $95 (30.1%). **BUT R45 legitimately
  reopened M&A by DECOMPOSING it** -- reconstructing the ownership/control graph is MERSIS/KAP-cheap
  (70% structured), reading the virtual data room is not (15% structured), and Wave 1 bundled them
  into one decision class. **The unresolved part is the FEE: R44 says $210 per decision, R45 assumes
  $5M-$500M deal values. Two orders of magnitude, same name (OQ-075).** If you cite a decision
  value, state the unit of work it pays for.
- **R-5 HAS HARDENED INTO A FINDING.** R44 is the third Phase-7 and SIXTH overall document to name
  Dunn's Opinion Tetrahedron as its weakest citation -- human-factors validation of 4D barycentric
  coordinates is minimal in the literature, while the program keeps adding load to it. Six
  independent namings is no longer a signal. Do not add a seventh dependency without arguing for it.
=== END WAVE 2 RESULTS ===

=== WAVE 3 + RM-7 RESULTS (R47, R48, R49, R51 — integrated 2026-07-25, Bible v0.8.5). BINDING ON R50. ===
Everything except the capstone has now run. R50 inherits the following and must not re-derive it.

- **THE BUILD LIST SHRANK (R51, answering OQ-068).** ADR-100 re-adjudicated: BUY becomes Oxigraph +
  custom bitemporal engine (NOT "extend GraphDB/Jena" — nothing in the RDF-store field is bitemporal,
  so that was always a fork; Blazegraph is the single-vendor cautionary precedent), **Vadalog
  EXCLUSIVELY** (RDFox cannot guarantee chase termination without the warded restriction), MeTeoR,
  clingo, **ELK in-line + HermiT asynchronous**, **Ontop snapshot-wrapped**, **CQL functorial
  migration** for schema composition. BUILD reduced from four modules to two-and-a-half:
  proof-carrying CRDT replication (10/10) and the VSA accelerator (9/10) retained; Decision-IR
  reduced to a thin MathOptInterface transformer; **the PCAA verification kernel CANCELLED** (3/10,
  redundant against Vadalog + ELK/HermiT + Z3). R50's build-vs-buy section starts from this, not
  from ADR-100 as originally written.
- **ADR-103 TOOK DAMAGE (ADR-124).** Full gUFO OWL 2 DL verification CANNOT sit inside the PTIME
  spine: HermiT/Pellet are ExpTime-hard, and OWL 2 EL (where ELK is PTIME) loses exact cardinality
  and universal quantification (relator binding), disjointness (rigid vs anti-rigid) and negation
  (UFO-L deontics). Pack validation is now an EVENTUAL guarantee with a window in which a pack is
  loaded but not fully verified (OQ-086). The spine stays symbolic so R-8 is untouched, but the
  SHAPE recurs -- a guarantee asserted by the architecture holding only under a weaker reading.
- **R-9 UPDATE: the Tier-3 count is now TWO.** R46 added Defeasible Deontic Logic; R48 split formal
  from empirical science into two products with separate packs AND separate interfaces. R47 and R49
  added no new reasoning mode -- they extended existing ones. **R50 must state the count and the
  growth rate explicitly, and say what it means: if every domain adds an engine, "universal
  platform" describes a core plus a backlog.**
- **NEW RISK R-10 (LogicBlox postmortem).** Recursive Datalog has NO cost-based optimizer; minor
  rule edits flip sub-second plans into exponential ones. This helped kill LogicBlox, the closest
  historical analogue to this program's thesis. **We are worse exposed than it was, because ADR-103
  hands rule authoring to domain ANALYSTS.** No mitigation chosen. R50 must place this in the
  residual-risk register and it belongs in ADR-100's gate.
- **R-7 ESCALATED to structural.** Six documents have landed on verify-only auditability (R37, R42,
  R45, R46, R47, R49). Treat certificate-verified audit as the DEFAULT and full re-derivability as
  the exception.
- **R49's NEGATIVE-CASE VERDICT: (a) with a correction, and the correction matters.** Real-time
  control loops are excluded -- but NOT on extraction cost. The excluders are LATENCY (all three
  OQ-057 projection placements fail: co-located hits memory bandwidth, distributed hits
  TBox-contraction coordination, TEE edge hits enclave memory) and LEDGER APPEND VOLUME. Outcome (b)
  holds for low-frequency high-value strategic decisions on structured operational data. **Strongest
  commercial finding of the phase: cross-border customs / CBAM sourcing optimization** -- high value,
  low frequency, ~80% pre-structured UBL-TR input, output is a verifiable compliance certificate for
  EU customs, and driven by a DATED EU regulatory deadline rather than a speculative need. Also
  viable: geopolitical transit rerouting, OEM warranty attribution.
- **PHASE-7 CONVERGENCE SIGNAL: three documents independently replaced a BINARY GATE with BOUNDED
  OUTPUT** -- R45 (named econometric identification recipes), R47 (Manski partial-identification
  bounds), R49 (freshness/depth-bounded degradation contracts). Each faced a gate that would
  otherwise refuse nearly everything and answered by returning LESS information rather than NONE.
  This is Phase 7's analogue of Phase 5's gamma-pruning and Phase 6's ontological checking, and R50
  should treat it as the phase's defining result.
- **R48's retraction cascade is domain-general and may be worth more than its vertical** -- a
  retracted paper, a reversed Yargitay precedent, a corrected e-fatura and a product recall are ONE
  mechanism (ADR-119). R48 also found a NEW failure connecting two previously separate subsystems:
  **hypervector bundles cannot subtract**, so a retraction leaves the VSA index falsely recalling
  invalidated items past System-2 gating.
- **NEW ATTACK CLASS (OQ-085): base-rate flooding weaponizes the honesty axiom.** Flood low-severity
  ambiguous events, drive opinions into the tetrahedron's conflict region, force paraconsistent
  isolation, and the platform abstains systemically -- denial of service. **The safety property is
  the availability vulnerability.**
- **R-5 IS NOW NAMED BY NINE DOCUMENTS**, and OQ-085 attacks the tetrahedron's conflict axis
  directly. The weakest citation is now also an attack surface.
- **R47:** ADR-116 KVKK Art. 9 (Law 7499) forces ALL ledger nodes, caches AND TEE enclaves into
  Turkish sovereign infrastructure. A national MEDULA graph (~10^8 nodes) makes the S4 ancestor set
  EXCEED TEE working-set memory -- the sharpest OQ-057 instance yet. MEDULA gives ~75% structured
  bypass but records BILLING, NOT CLINICAL TRUTH. Bedside CDS and literature-scale mining excluded;
  SGK/MEDULA payer policy viable, with a single dominant payer meaning very few, very large buyers.
- **OQ-067 NOW HAS SIX POSITIONS** (crypto-shred suffices / out-of-band vault / statutory escrow /
  two audit grades / tombstone masking / ZK state proofs). R51's tombstone masking is REJECTED as
  specified -- it physically mutates stored history -- and its own OQ-088 doubts its feasibility.
=== END WAVE 3 + RM-7 RESULTS ===

KNOWN OPEN RISKS you inherit (address where they touch you; do not ignore):
- R-6 / ADR-099 -- THE ECONOMIC CEILING, and the dominant constraint on this phase. Above ~10^5
  documents the platform is NON-VIABLE for low-to-medium-value decisions. Structural: you pay to
  extract every document, and decision value does not scale with corpus size. Under the market
  anchor this frontier must be RECOMPUTED, not inherited -- see (a) and (d) above.
- R-8 / OQ-060 -- the deterministic spine may not be able to stay symbolic. S8 found the semantic
  gate's text->frame path has no good implementation except a TRAINED PARSER, which makes no API
  call (satisfying ADR-037's letter) while placing a probabilistic component, with its own error
  rate and drift, INSIDE the spine. Open three-way fork. In Turkish this is sharper, not softer.
- OQ-058 / OQ-059 -- argument role binding and intra-frame scope are unsolved false-accept classes,
  both unsafe. If your domain's extraction depends on direction or scope (who paid whom, who is
  liable to whom, which subsidiary, what percentage), you are exposed. Say so.
- OQ-057 -- projection placement is UNRESOLVED; four Phase-6 documents gave three incompatible
  answers. It determines the reasoning tier's scaling axis and the tenancy boundary.
- OQ-023 (longest-standing scalability risk): Warded Datalog+- and belief revision parallelize only
  for homomorphically decomposable rules. OQ-048 asks what fraction of REAL DOMAIN SCHEMAS fails
  the decomposability gate -- evidence about your domain's rule shapes is directly valuable.
- R-5 -- Dunn's Opinion Tetrahedron is load-bearing in four places and four independent Phase-6
  documents named it as their weakest citation. Do not add a fifth dependency without noticing.
- R-7 / ADR-078 -- crypto-shredding satisfies deletion mandates but a shredded decision can only be
  VERIFIED through its signed certificate, never RE-DERIVED. Two grades of auditability, the second
  strictly weaker. Under the market anchor, re-test against KVKK rather than GDPR.

MANDATORY CLOSING SECTION titled "PROJECT UPDATE" containing: (1) key decisions with rationale;
(2) any conflicts with the settled architecture or the empirical results above, and how you resolve
or flag them -- INCLUDING the mandatory statement of where the architecture fails your subject;
(3) new open questions raised; (4) proposed ADR entries; (5) a self-assessed confidence rating with
the weakest citation named; (6) a one-paragraph MARKET NOTE stating what your findings imply
specifically for a Turkey-first launch, including which of your domain's inputs are
structured-and-cheap versus unstructured-and-expensive.
```

---

## R42 — Domain Adaptation Framework + the Application Fork  *(Wave 1, parallel, FIRST)*

```
Topic: How a universal decision platform becomes a specific one -- and the adjudication that OPENS
Phase 7 (the "Application Layers").

OPEN THE DOCUMENT with the decisive fork (call it OQ-061), analogous to the earlier
RDF-star-vs-VSA (OQ-010), same-substrate-vs-causal-layer (OQ-027), unified-IR (OQ-033) and
reasoning-native-vs-disaggregated (OQ-044) forks:

  Is a domain a CONFIGURATION or a FORK? That is: can any domain be expressed as a declarative
  DOMAIN PACK loaded onto an unchanged engine -- an ontology module, a rule set, a certificate
  lexicon, decision templates, calibration parameters -- OR do real domains demand architectural
  specialization (domain-specific reasoning modes, solver families, temporal semantics, or
  certificate machinery) that no configuration surface can express?

  Weigh honestly. The "configuration" answer is what the program has implicitly assumed for six
  phases and is the whole basis of the claim to be UNIVERSAL; if it is false, the platform is a
  family of related products rather than one product, and that is a first-order strategic fact --
  and a decisive one for a small Istanbul-based team, which can build one product and cannot build
  six. But note the counter-evidence already on record: the governed learned domain layer exists
  precisely because the ~100-class upper ontology was known to be insufficient alone; UFO-L relators
  encode deontic structure that is load-bearing in law and near-vacuous in manufacturing; DatalogMTL
  metric time matters enormously for sensor streams and barely at all for legal reasoning. Those are
  not uniform loads on one engine.

  Consider explicitly whether a TIERED answer is principled rather than a compromise -- e.g. a
  universal core, a governed pack layer, and a small enumerated set of permitted architectural
  variation points. If you propose tiers, you must state exactly WHAT IS ALLOWED TO VARY and prove
  that the variation cannot break monotonicity, the certificate contract, or re-derivability.

Adjudicate this first and commit, then design the adaptation mechanism around it.

Cover:
1. What a domain pack IS, formally. Enumerate its components (ontology module conservatively
   extending gUFO/UFO-L, Warded Datalog+- rule module, SHACL shapes, certificate lexicon and frame
   mappings, Decision-IR templates, EBSL base rates and per-organ calibration, gamma policy). Then
   the hard part: a pack is loaded, versioned, and REVISED, but the record is APPEND-ONLY and
   MONOTONE. Is a pack itself a governed bitemporal assertion set? What happens to assertions
   derived under pack version 3 when version 4 contracts a rule -- and how does that interact with
   the C5 Separation Rule, which sends schema conflict to kernel contraction (a consensus operation
   per ADR-067)? Do NOT hand-wave this; it is where the framework either holds or does not.
2. Ontology extension without ontology corruption. Compare conservative extension, ontology
   modularization (E-connections, DDL, locality-based modules), and OntoClean-validated
   specialization as the discipline for domain classes. State what prevents a domain pack from
   introducing a class that violates an upper-ontology axiom, and what the system does when a
   customer's legacy taxonomy simply does not align. Address ontology matching/alignment as the
   realistic entry path, and be honest about its known accuracy limits. Under the market anchor,
   note that Turkish enterprise data models are frequently built around the state's mandatory
   structured schemas (GIB e-fatura/e-defter formats, MERSIS registry structure, TDHP the uniform
   chart of accounts) -- assess whether a nationally-mandated schema is an ALIGNMENT ASSET (one
   target instead of N bespoke taxonomies, amortized across every customer in the country) and
   what that does to the onboarding cost curve.
3. Domain-specific certificate authoring -- the load-bearing problem. Per S7 and especially S8, the
   deterministic semantic gate depends on a frame lexicon and relator table that are HAND-MAINTAINED
   COVERAGE SURFACES; S8 observed live that one missing surface form silently converted two correct
   extractions into deferrals, and that the fix is trivial per instance and unbounded in aggregate.
   Every new domain arrives with a new vocabulary. Design the authoring workflow: who writes a
   domain's certificate lexicon, how coverage is measured, what the cold-start behaviour is (a new
   pack's gate initially rejects almost everything -- is that acceptable, and what does the system
   tell the user?), and how the per-organ calibration protocol (ADR-090) is bootstrapped for a
   domain with no history. State the marginal human cost of onboarding a domain IN HOURS, honestly,
   and price those hours at Istanbul rather than US labour rates -- this is one of the two places
   the market anchor moves the economics in the program's favour, and it should be quantified
   rather than asserted. (The Turkish-language dimension of lexicon authoring belongs to R43; here,
   treat language as a parameter and coordinate rather than duplicate.)
4. Transfer and reuse across domains. What actually transfers between packs -- upper-ontology
   commitments, decision templates, certificate patterns, calibration priors -- and what provably
   does not? Address whether a shared learned layer across tenants in the same domain is a feature
   or the tenancy leak vector ADR-079 warns about. Connect to OQ-048: are domain rule sets in
   practice homomorphically decomposable, and can pack authoring be constrained so that they are BY
   CONSTRUCTION (a compile-time restriction on the pack language rather than a post-hoc audit)?
5. The universality claim, stated falsifiably. Define what would have to be observed for the
   "universal platform" claim to be FALSE, and propose the cheapest experiment that could observe
   it. This is the phase's central intellectual honesty test; treat it as the document's core, not
   its coda.

Deliverable: a verdict on OQ-061 with deciding criteria, the formal definition of a domain pack and
its bitemporal governance, the ontology-extension discipline (including a verdict on
nationally-mandated schemas as an alignment asset), the certificate-authoring workflow with an
honest per-domain human cost priced at Istanbul rates, the transfer analysis, and a falsifiable
statement of the universality claim -- plus an explicit statement of what this decision FORCES onto
R43-R50.
```

---

## R43 — Turkish-Language Substrate & Morphological Certificates  *(Wave 1, parallel, FIRST)*

```
Topic: Whether the platform's deterministic semantic certificate can operate in Turkish -- and
whether Turkish morphology is a liability or an unexpected structural asset for the program's
single largest open risk.

READ THE FRAMING CAREFULLY. This is NOT a localization or internationalization document. Do not
write about UI strings, date formats, or collation. This is a CERTIFICATE-LAYER document that
happens to be about Turkish, and it sits on the critical path of OQ-043, OQ-058, OQ-060 and R-8 --
the program's most consequential unresolved cluster.

THE SITUATION. Every certificate mechanism the program adopted in Phase 6 rests on ENGLISH lexical
resources and was measured only on ENGLISH text. ADR-087 aligns extractions to SemLink
(FrameNet / VerbNet / PropBank). The frame lexicon and relator tables are hand-authored English
surface forms. Spike S8 then found that the text->frame path -- the step everything else depends on
-- has no good implementation except a TRAINED DEPENDENCY PARSER, which makes no API call and thus
satisfies ADR-037's zero-LLM-call letter completely, while placing a probabilistic component with
its own error rate and drift INSIDE the deterministic spine (OQ-060, risk R-8). Under the market
anchor the platform must operate on Turkish, where no lexical resource of comparable coverage
exists. That is the problem.

THE CENTRAL HYPOTHESIS TO TEST -- and it may cut the other way. S8's most dangerous unsolved
false-accept class is ARGUMENT ROLE INVERSION: "Fabrikam was acquired by Northwind" yields
acquired(Fabrikam, Northwind), backwards, and passes every gate, because the gate verifies WHICH
relation is asserted and never WHO PLAYS WHICH ROLE. In English, argument role is carried largely
by WORD ORDER and by voice, which is why recovering it needs a parser. In Turkish, argument role is
carried by OVERT MORPHOLOGICAL CASE -- accusative -(y)I, dative -(y)A, ablative -DAn, locative -DA,
genitive -(n)In -- and word order is comparatively free precisely because case does the work:

    "Northwind, Fabrikam'i satin aldi."   and   "Fabrikam'i Northwind satin aldi."
    mean the same thing, and the accusative -i marks the patient in BOTH.

If case marking can be read by a FINITE-STATE MORPHOLOGICAL ANALYZER rather than a statistical
parser, then Turkish would supply a DETERMINISTIC, SYMBOLIC role oracle that English does not --
closing OQ-058 without importing a learned component, and materially weakening R-8. That would be a
first-order finding: the market constraint the program accepted for commercial reasons would turn
out to relieve its deepest technical risk. TEST THIS CLAIM RIGOROUSLY. Do not assert it. The
obvious threats to it are morphological ambiguity (-i is accusative AND 3sg possessive; -In is
genitive AND 2sg possessive AND instrumental in some analyses), zero-marked specific/non-specific
object alternation, genitive-possessive compounds, pro-drop and elided arguments, and the fact that
morphological DISAMBIGUATION is itself conventionally done with a trained model -- which would put
you straight back inside R-8. Reach a verdict, and call it OQ-062.

Cover:
1. The morphological role oracle -- the document's core. Assess Turkish computational morphology
   seriously: two-level / finite-state analyzers (Oflazer's Turkish morphological analyzer and the
   FST tradition), TRmorph, Zemberek, the ITU Turkish NLP pipeline, and Universal Dependencies
   Turkish treebanks (IMST-UD, BOUN, Penn Turkish Treebank) as evaluation resources. Separate two
   questions that are constantly conflated: (i) morphological ANALYSIS, which is finite-state,
   deterministic, and produces a SET of candidate parses -- fully compatible with the symbolic
   spine; and (ii) morphological DISAMBIGUATION, choosing among them, which is where the learned
   component conventionally enters. Then ask the question that decides the matter: for the specific
   task of ARGUMENT ROLE ASSIGNMENT, is disambiguation actually required, or can the certificate be
   authored to ACCEPT ONLY WHEN THE ANALYSIS IS UNAMBIGUOUS and defer otherwise -- trading recall
   for a genuinely symbolic guarantee? Quantify the recall cost of that trade if you can, on real
   Turkish text from a relevant register. This is exactly the "over-reject vs under-reject" axis
   the program has now measured three times (S5, S7b, S7) and it is the right frame here.
2. Frame resources and the coverage gap. English has FrameNet, VerbNet, PropBank and SemLink;
   Turkish has smaller and less complete counterparts (Turkish PropBank / TR-PropBank efforts,
   KeNet and the Turkish WordNet lineage, BOUN resources). Assess coverage honestly against what
   ADR-087 requires. Then confront S8's live observation directly: ONE missing surface form
   silently converted two correct extractions into deferrals. In Turkish the "surface form" problem
   is qualitatively worse, because a single verb generates a very large inflected and derived
   paradigm (causative -DIr, passive -Il, reflexive, reciprocal, and their stacking) and productive
   nominalizations (-mA, -Is, -DIk) turn predicates into arguments. Evaluate whether LEMMA-plus-
   MORPHOLOGY lookup makes the lexicon SMALLER and more tractable than English surface-form
   enumeration -- a second candidate advantage -- or whether derivational productivity makes
   coverage unbounded. Address in particular whether valency-changing morphology (causative,
   passive) can be handled as a DETERMINISTIC TRANSFORMATION ON THE ROLE MAPPING rather than as new
   lexicon entries, since that is a compositional, symbolic mechanism and would be a real result.
3. Token economics -- a direct hit on R-6. Turkish is agglutinative and current subword tokenizers
   fragment it heavily, so the same content costs more tokens than English, and S3 established that
   platform cost is dominated by docs x extraction. Quantify the multiplier with evidence rather
   than folklore, across the registers that matter (news, contracts, regulatory filings, court
   decisions), and propagate it into R-6's frontier. State plainly what it does to the viability
   ceiling. Then assess the mitigations: Turkish-adapted or extended tokenizers, models with better
   Turkish coverage, chunking and dedup by content hash before extraction, and -- most importantly
   per the market anchor -- routing around extraction entirely wherever a structured source exists.
4. Organ quality and per-organ calibration in Turkish. ADR-090 calibrates certificate thresholds
   PER ORGAN because S7 showed the same fixed certificate was too tight on one vendor and too loose
   on another. Assess whether that finding is amplified in Turkish, where model quality varies far
   more across vendors than in English, and where a model may be fluent but factually weaker.
   Design the Turkish calibration corpus: what registers, what size, who labels it, and -- per S8's
   standing lesson -- how a HELD-OUT adversarial set is authored WITHOUT SIGHT of the certificate
   mechanism it tests. Include Turkish-specific adversarial constructions: scrambled word order,
   causative/passive voice alternation, ellipsis, and genitive-possessive scope ambiguity (which is
   the Turkish face of OQ-059's intra-frame scope problem).
5. Language-neutrality of the record. The four-layer model already separates CONTENT (source text,
   verbatim, language-bearing) from ENTITY and ASSERTION (ontological, arguably language-neutral).
   Assess whether that separation is genuinely clean, or whether Turkish-specific commitments leak
   upward -- e.g. entity naming and transliteration, Turkish-specific legal and financial concepts
   with no English equivalent, and the certificate lexicon itself, which is unavoidably
   language-bound. State what a bilingual or multilingual record costs and whether the platform
   should commit to language-neutral assertions from the start (cheap now, expensive later) or
   defer. Note that a Turkey-first launch with a later regional or European expansion makes this a
   real, dated decision rather than a hypothetical.
6. The proposed spike. Close by specifying the cheapest experiment that would settle OQ-062: a
   small Turkish adversarial corpus exercising role inversion under scrambled word order and voice
   alternation, run through a finite-state analyzer plus an unambiguous-only acceptance rule,
   measuring exactly what S8 measured -- accepts, rejects, deferrals, and false accepts. State the
   expected cost, what result would falsify the morphological-oracle hypothesis, and what result
   would justify promoting it to an ADR. The program's habit is to measure claims like this before
   building on them, and it has been right to do so four times.

Deliverable: a verdict on OQ-062 (is Turkish morphological case a deterministic, symbolic role
oracle sufficient to close OQ-058 without a learned component?); a coverage assessment of Turkish
frame resources with a verdict on lemma-plus-morphology lookup versus surface-form enumeration and
on valency-changing morphology as a compositional role transformation; a QUANTIFIED Turkish token
multiplier propagated into R-6's frontier; the Turkish per-organ calibration protocol with a
blind-authored adversarial set; a position on language-neutrality of the record with its dated
cost; and a fully specified, cheap, falsifiable spike.
```

---

## R44 — Human-Decision Interface & Contestability  *(Wave 2, parallel — executes RM-3)*

```
Topic: How a human being receives, interrogates, contests, and overrides a machine-produced
decision -- the execution of roadmap item RM-3 ("Human-AI Decision Interaction"), pending since
Phase 1 and the largest unexamined surface in the program.

Six research phases have produced a certified decision. NOTHING has designed who reads it. The
platform's entire value proposition is that its outputs are auditable and proof-carrying -- but
auditability is not a property of a proof, it is a property of a READER's ability to check one. A
50,000-node proof tree is mechanically checkable and humanly opaque, and the difference between
those two facts is this document's subject.

Treat this as a research problem in cognitive science, decision science, and HCI -- not as UI
design. No wireframes, no component libraries.

Cover:
1. What is actually communicated. The record holds a Subjective Logic opinion (b,d,u) plus a Dunn
   CONFLICT dimension, an emergent proof tree, a gamma-pruned projection, a solver certificate, and
   a decision recorded as a gufo:Situation successor. Decide, with evidence, which of these a human
   decision-maker can actually use. Draw on the literature on uncertainty communication (verbal vs
   numerical probability, frequency framing, Gigerenzer-style natural frequencies), on the known
   failure of confidence displays to improve decisions, and on ALGORITHM AVERSION and its inverse,
   AUTOMATION BIAS (Dietvorst; Parasuraman-Riley; Skitka). Take a position on whether communicating
   FOUR-DIMENSIONAL uncertainty (belief/disbelief/uncertainty/conflict) to a non-specialist is
   feasible at all, or whether it must be projected to something coarser -- and if so, state what
   is lost and whether the projection can itself be honest. Note that R-5 already flags the
   Opinion Tetrahedron as the program's weakest load-bearing citation. Address explicitly whether
   the uncertainty vocabulary survives translation into Turkish, since verbal probability
   expressions are known to carry different numeric interpretations across languages and the
   platform's first users will read them in Turkish.
2. Explanation that is not a proof dump. Distinguish the proof tree (complete, mechanical,
   unreadable) from an explanation (selective, causal, contrastive). Draw on Miller's work on
   explanation in AI from the social sciences, contrastive/counterfactual explanation, and the
   argumentation-theoretic tradition (Dung-style abstract argumentation, ASPIC+) as a candidate
   bridge -- the platform already produces derivation structure and already handles defeasible,
   conflicting evidence, so argumentation frameworks may be a natural projection target rather than
   an add-on. Address what a FAITHFUL abridgement is: any selection from a proof tree is a lossy
   summary, and a persuasive-but-unfaithful explanation is the most dangerous artifact this
   platform could emit. Propose a faithfulness criterion that is mechanically checkable.
3. The abstention and refusal surface -- where the meta-pattern becomes visible. The platform
   refuses. It abstains when a causal effect is not identifiable (and per S5 it may over-abstain,
   discarding a recoverable correct answer). It rejects extractions when a certificate fires (and
   per S8 it silently DEFERS correct claims when a lexicon lacks a surface form -- a problem R43
   argues is amplified in Turkish). It escalates on Refuse-and-Explain. Design what the human sees
   in each case and how they distinguish "the world does not permit this inference" from "our gate
   could not verify it" from "our lexicon has a gap" -- three utterly different situations that
   currently look identical from outside. Argue for the honest-degradation contract at the
   interface level, and address the real risk that a system which refuses too legibly trains its
   users to stop asking. Consider the commercial edge of this under the market anchor: a
   first-of-its-kind product with no local reference customers has a very small tolerance for
   looking uncertain, and the honest thing and the sellable thing may diverge. Say so if they do.
4. Contestation and override. A human disagrees with a certified decision. Design the mechanism on
   an APPEND-ONLY MONOTONE record where nothing can be corrected, only superseded: is a human
   objection a new assertion with its own provenance and its own EBSL opinion, a trigger for belief
   revision (C5 schema path), or a paraconsistent conflict to be isolated (C5 fact path)? What is
   the epistemic weight of a human's disagreement relative to a derived assertion -- and who decides
   that weight? Address the override audit trail, the case where the human was wrong and the record
   must show both, and mixed-initiative / adjustable-autonomy models from the literature. Connect
   to the progressive-autonomy gate (ADR-059).
5. Responsibility, accountability, and the regulatory frame. Who is accountable for a decision the
   platform certified and a human accepted? Address the "moral crumple zone" and rubber-stamping
   critiques of human-in-the-loop as an accountability device, and the specific question of whether
   proof-carrying output makes oversight MORE meaningful or merely more defensible. Be critical --
   an audit trail no human can read is a liability shield, not an accountability mechanism, and the
   program should know which one it is building. Ground the regulatory analysis in the TURKISH
   frame first: KVKK's provisions on decisions based solely on automated processing, sectoral
   regulator expectations (BDDK for banking model governance, SPK for capital markets), and Turkish
   professional-liability norms for the human expert who signs off. Treat the EU AI Act as the
   likely EXPORT constraint rather than the operative one, and say which requirements are worth
   designing for now anyway because retrofitting them later is expensive.
6. Interaction cost as an economic term. Per R-6 the natural market is HIGH-VALUE, LOW-FREQUENCY
   decisions -- which means a human spends real time on each one, and the interface is not
   incidental to the cost model but part of it. Estimate the human time per decision this design
   implies, price it at Istanbul analyst rates, and state whether that time is compatible with the
   decision values that make the platform viable in THIS market -- where, per the market anchor,
   per-decision values are lower and the viable band is narrower.

Deliverable: a verdict on what is communicable from the four-dimensional uncertainty model
(including in Turkish); a faithful-abridgement criterion for explanations that is mechanically
checkable; the three-way abstention/rejection/coverage-gap disclosure design; the contestation-and-
override mechanism on a monotone record; a critical position on human oversight as accountability
under KVKK and Turkish sectoral regulation; and human-time-per-decision, priced, as an explicit
term in the platform's economics.
```

---

## R45 — Financial & Capital-Allocation Intelligence  *(Wave 2, parallel)*

```
Topic: The platform applied to financial decision-making in the Turkish market -- the domain R-6's
economics admit most readily, and therefore the one whose failure would be most damaging.

Frame the domain correctly before designing for it. R-6 states the platform is non-viable above
~10^5 documents for low-to-medium-value decisions, so the target is NOT high-frequency trading,
market microstructure, or algorithmic execution -- low value per decision, latency-bound, and
structurally wrong for this architecture. Say so and move on. The candidates are HIGH-VALUE,
LOW-FREQUENCY, and under the market anchor they should be chosen from what actually exists at scale
in Turkey: holding-company capital allocation across subsidiaries, M&A and diligence, credit and
counterparty decisions inside banks under BDDK model governance, corporate FX and hedging policy
under chronic currency volatility, project finance for energy and infrastructure under EPDK, and
export-exposure decisions under geopolitical disruption. Choose your focus with an argument and
name what you exclude.

Cover:
1. Domain ontology, the pack, and Turkish corporate structure. What does a financial domain pack
   contain on top of gUFO/UFO-L -- instruments, obligations, ownership and control chains, corporate
   actions, counterparty relations? Then address the specifically Turkish shape of the problem:
   holding structures with cross-shareholdings, family ownership, and layered subsidiaries make the
   OWNERSHIP AND CONTROL GRAPH unusually deep, and control is frequently not a simple function of
   equity percentage. This is a genuine reasoning problem the deductive spine should be good at
   (transitive control derivation is exactly a recursive Datalog workload) and it is also where
   S8's two open false-accept classes bite hardest: ARGUMENT ROLE INVERSION (who acquired whom) and
   INTRA-FRAME SCOPE (a 12 percent stake is not an acquisition) are not edge cases here, they are
   the core extraction task. State the exposure quantitatively if you can and propose deterministic
   domain certificate machinery that closes them with no LLM in the verification path. Coordinate
   with R43: much of this evidence arrives in Turkish.
2. Structured versus extracted evidence -- do this before anything else in the economics. Per the
   market anchor, Turkey's mandatory structured sources are unusually rich for exactly this domain:
   KAP disclosures (structured, timestamped, legally mandated -- and note that KAP's disclosure
   timestamps map naturally onto TRANSACTION TIME while the events disclosed carry their own VALID
   TIME, which is a direct fit to the bitemporal model), MERSIS trade registry, GIB e-fatura and
   e-defter, TCMB and BDDK statistics, TUIK. Quantify what fraction of decision-relevant evidence is
   obtainable structured-and-cheap versus requiring expensive LLM extraction, and recompute R-6's
   frontier for this domain on that basis. This may be the strongest economic argument available to
   the entire program; make it carefully and do not overstate what these sources contain or who may
   lawfully access them.
3. Causality and counterfactuals where confounding is the norm -- under an unusually hostile regime.
   Financial data is observational, non-stationary, reflexive, and confounded. Turkey adds
   structural breaks that are frequent and large: high and variable inflation, sharp FX moves, and
   abrupt policy changes. Assess honestly whether the do-calculus projection layer can identify
   anything useful, or whether the identifiability gate will abstain on nearly everything -- which
   per S5 is the OVER-ABSTENTION failure mode and would make the causal layer decorative here. If
   instruments, natural experiments, event studies, or synthetic control are the realistic path,
   state how they map onto the causal projection layer and what certificate seals their results.
4. Inflation, currency, and the bitemporal record -- a real test, not a footnote. Under high
   inflation, "the value of X" is meaningless without both a date and a unit, and Turkish accounting
   applies inflation adjustment (TMS-29 / enflasyon muhasebesi) that RESTATES historical figures.
   Restatement is a re-expression of past values -- on a record that is APPEND-ONLY and never
   mutated. Work out precisely how that is represented: is a restated figure a new assertion
   superseding the old, a derived projection computed on demand from an index, or a unit conversion
   in the typed-literal canonicalization layer (ADR-089)? Address FX similarly. Then state the
   consequence for re-derivability: can a decision made in 2024 TRY be audited in 2027, and what
   does the record have to have stored for that to be possible? This is a strong candidate for the
   document's mandatory architecture-failure finding.
5. Regime change and the conformal-exchangeability problem. Adaptive Conformal Inference was
   adopted to preserve coverage under drift; Turkish macro is where exchangeability fails hardest
   and most consequentially. Evaluate whether the adopted calibration survives structural breaks of
   this magnitude and frequency, and what the platform should DO when it detects it can no longer
   calibrate -- per the honesty axiom, explicit refusal is on the table.
6. Strategic adversaries, regulation, and the computed economic case. Threat-model disclosure
   timing, selective disclosure, and corroboration attacks against EBSL base rates (OQ-040);
   connect to the game-theoretic layer (ADR-060..062). Map the platform onto BDDK model-risk
   governance and SPK requirements, and confront ADR-078's asymmetry: a crypto-shredded decision
   can be VERIFIED but not RE-DERIVED (R-7) -- is verify-only auditability sufficient for a Turkish
   regulator under KVKK-plus-sectoral retention rules? Close with cost-per-decision computed from
   S3's structure, R43's Turkish token multiplier, and your §2 structured-data fraction, and state
   the corpus size and decision rate at which this domain is viable in Turkey.

Deliverable: a focused domain verdict with exclusions named; the financial domain pack including
Turkish control-graph derivation; a quantified structured-versus-extracted evidence split with
R-6 recomputed; deterministic certificate machinery for role inversion and scope in ownership
extraction; an honest identifiability assessment for the causal layer; a worked representation of
inflation restatement and FX on an append-only bitemporal record with its re-derivability
consequence; the adversarial and regulatory position; and a computed economic case -- plus the
mandatory statement of where the architecture fails finance.
```

---

## R46 — Legal, Regulatory & Public-Sector Intelligence  *(Wave 2, parallel)*

```
Topic: The platform applied to normative domains -- law, regulation, compliance, and public-sector
decision-making in Turkey. This document merges the Manifesto's separate "Legal Intelligence" and
"Government Intelligence" items: both are governed by NORMS rather than facts and face identical
architectural tests.

This is the domain the architecture was, in one specific sense, built for: UFO-L exists to model
legal relators, the C5 Separation Rule exists because normative systems contain genuine
contradictions, and the append-only bitemporal record mirrors how law actually behaves. Under the
market anchor the fit looks even better, and that is exactly why you should be suspicious:

  - Turkish law is CIVIL-LAW and CODIFIED, not common-law precedent. Codified rules are far closer
    to a Datalog rule module than case-law reasoning is -- this is a genuine structural advantage
    over a US-first design and should be assessed as such, not assumed.
  - The MEVZUAT HIERARCHY IS EXPLICIT: Anayasa > kanun > Cumhurbaskanligi kararnamesi > yonetmelik >
    teblig. LEX SUPERIOR is therefore not an interpretive heuristic here but a DECLARED, MACHINE-
    READABLE PRIORITY ORDER -- a deterministic conflict-resolution rule the spine could actually
    implement. Evaluate whether lex specialis and lex posterior can be made equally deterministic.
  - RESMI GAZETE IS A BITEMPORAL SOURCE BY CONSTRUCTION: publication date is transaction time,
    yururluk tarihi (entry into force) is valid time, and amendments supersede without deleting.
    The platform's core temporal model is not an approximation of this domain; it is the domain's
    own structure. Test how far that goes and where it stops.
  - Mevzuat.gov.tr, Resmi Gazete, published Yargitay and Danistay decisions, and UYAP-adjacent
    sources are structured or semi-structured and largely public -- which per the market anchor
    attacks R-6's dominant cost term directly.

Your job is to test this apparent fit, not to celebrate it.

Cover:
1. Norms are not facts. The deductive spine derives what IS. Law prescribes what OUGHT to be, with
   defeasibility, exceptions, permissions, obligations, and violations that do not falsify the norm
   they violate. Assess whether Warded Datalog+- plus UFO-L relators plus SHACL can express deontic
   structure adequately, or whether the platform needs genuine DEONTIC LOGIC and DEFEASIBLE
   reasoning (Defeasible Deontic Logic, input/output logic, LegalRuleML, Governatori's compliance
   work). This is a direct test of OQ-061: if law needs a reasoning mode the engine does not have,
   a domain is a FORK, not a configuration. Do not soften that conclusion if you reach it. Address
   contrary-to-duty obligations and the classic deontic paradoxes concretely.
2. The mevzuat hierarchy as a deterministic conflict-resolution mechanism -- the document's
   strongest opportunity. Test the C5 Separation Rule hard on real Turkish norm conflict: is a
   conflict between a yonetmelik and a kanun a SCHEMA conflict (belief revision, kernel contraction,
   requiring consensus per ADR-067) or a FACT conflict (paraconsistent isolation)? Argue with actual
   cases. Then state precisely whether lex superior / lex specialis / lex posterior are expressible
   as rules IN the spine, and what happens when they conflict with each other -- which is where
   real legal reasoning gets hard and where a naive priority order breaks.
3. Interpretation, vagueness, and the limits of extraction. Legal texts are deliberately
   open-textured; "makul", "esasli", "derhal" are not extraction failures but the substance of the
   law. Assess what the CONTENT->ENTITY->ASSERTION pipeline can honestly extract from a kanun, a
   contract, or a Yargitay decision, and what must instead be represented as an UNRESOLVED
   interpretive question -- connecting to ADR-088's first-class unresolved-referent state. Note
   S8's open classes: in contracts, WHO OWES WHOM (role binding, OQ-058) and WHICH SCOPE an
   obligation covers (OQ-059) are precisely the claims that currently false-accept. Coordinate with
   R43 -- Turkish legal register is morphologically dense, heavily nominalized, and lexically
   distinct from everyday Turkish, which stresses both the morphological role oracle and the frame
   lexicon in ways general-register text does not. If R43's hypothesis fails anywhere, it fails
   here first; say what you observe.
4. Temporal semantics of legal validity -- the strongest fit and its stress test. Map statutory
   amendment, retroactivity, sunset, transitional provisions (gecici maddeler), and judicial
   overruling onto the bitemporal Anchor+Delta model, using Resmi Gazete's own structure. Then find
   where it breaks: a norm whose validity is CONDITIONAL or contested (an Anayasa Mahkemesi
   annulment with deferred effect is a precise and real test case -- a norm that is invalid but
   still in force for a stated period), and a retroactive change altering what past decisions
   should have been, on a record that cannot be mutated. What happens to decisions already recorded
   as gufo:Situation successors under the old norm?
5. Evidentiary standing, due process, and public accountability. What would it take for a
   proof-carrying decision to be admissible or defensible in a Turkish legal or administrative
   proceeding? Address chain of custody (Merkle-DAG + Ed25519 is a genuine asset), the R-7
   verify-vs-re-derive asymmetry under Turkish records-retention rules, expert-witness standards
   (bilirkisi) for algorithmic evidence, and -- for public-sector use -- the due-process and
   reasoned-decision requirements attaching to automated administrative acts. Connect to R44's
   contestability design: here the right to contest is a legal right, not a product feature.
6. Economics and the honesty of selective reading. Legal work is exactly R-6's high-value,
   low-frequency shape, and Turkish primary sources are unusually accessible and structured -- a
   strong combination. But corpora are still large (mevzuat plus decades of ictihat), and an unread
   precedent can be dispositive. Confront that directly: is VoI-driven selective ingestion
   compatible with this domain, and what must the platform tell a user about what it did NOT read?
   Compute the cost case using R43's token multiplier and your structured-source fraction.

Deliverable: a verdict on whether normative reasoning is expressible in the settled spine (with an
explicit OQ-061 implication if it is not); a hard test of the C5 Separation Rule on Turkish norm
conflict with lex superior/specialis/posterior assessed as implementable deterministic rules; the
interpretation/unresolved-question design with an honest report on Turkish legal register as a
stress test of R43; the bitemporal legal-validity model built on Resmi Gazete with its failure case
named; the evidentiary and due-process position; and the selective-reading honesty contract with a
computed cost case.
```

---

## R47 — Healthcare & Life-Science Intelligence  *(Wave 3, parallel)*

```
Topic: The platform applied to clinical, translational, and health-system decision-making in
Turkey -- the hardest available test of the causal projection layer, of calibrated honesty under
liability, and of the erasure design.

Choose your focus with an argument and state what you exclude. Under the market anchor the Turkish
health system has a distinctive shape that should drive that choice: SGK is effectively a single
dominant payer, MEDULA carries structured claims data at national scale, e-Nabiz aggregates
personal health records, and the Saglik Bakanligi sets policy centrally. That means (i) a small
number of very large potential buyers rather than a fragmented market, (ii) unusually rich
STRUCTURED data that bypasses LLM extraction, and (iii) correspondingly high procurement and
political barriers. Candidates: health-system resource allocation and payer policy, pharmacovigilance
and real-world evidence, hospital operations and capacity, clinical guideline development, and
point-of-care decision support (high-frequency, latency-bound, liability-saturated -- R-6 likely
excludes it; say so if so).

Cover:
1. The causal layer under its hardest test. Medicine has the richest causal methodology and the
   strictest evidential standards. Assess the do-calculus projection layer against real practice:
   RCTs as the gold standard the platform does not conduct, observational real-world evidence with
   severe confounding, transportability and external validity across populations (Bareinboim-Pearl)
   -- which is directly live here, since most clinical evidence is generated on non-Turkish
   populations and its transport to a Turkish one is a genuine, formal, and currently unanswered
   question the platform's machinery is unusually well suited to state -- and target-trial emulation
   (Hernan-Robins) as the most likely bridge to what clinical researchers accept. Then the honest
   question: per S5 the identifiability gate OVER-ABSTAINS. Where nearly every question is
   confounded, does it abstain on almost everything -- and is a system that correctly refuses to
   answer clinically useful, or merely correct?
2. Structured claims data as the economic escape route -- and its epistemic limits. MEDULA-class
   claims data is structured, national in scale, and does not require LLM extraction, which attacks
   R-6's dominant cost term directly. Assess seriously what claims data can and cannot support:
   it records billing, not clinical truth; coding practice responds to reimbursement incentives;
   and the resulting biases are systematic rather than random. State what the platform must refuse
   to conclude from claims data alone, and how the record should represent provenance strong enough
   to keep that distinction visible downstream. Address lawful access and de-identification
   realistically rather than assuming availability.
3. Evidence hierarchy and heterogeneous quality. Clinical evidence is explicitly graded (GRADE),
   meta-analysed, and frequently overturned. Map that onto EBSL base rates and the Opinion
   Tetrahedron's conflict dimension -- noting R-5 flags the Tetrahedron as the weakest load-bearing
   citation, so a fifth dependency needs justification. Address publication bias and the replication
   crisis as SYSTEMATIC distortions of the ingested corpus: an EBSL base rate computed over a biased
   literature is confidently wrong, and the platform has no mechanism that notices. Propose one, or
   state plainly that this is an unaddressed structural vulnerability.
4. Individual versus population, and the counterfactual promise. The 3-step counterfactual solver is
   the platform's most ambitious component and the one clinicians most want (would THIS patient have
   benefited?). Assess what it can honestly deliver: identifiability of individual-level
   counterfactuals, the monotonicity/no-defiers assumptions required, and per S4 that the projection
   is ancestor-set scale and grows with N. State what the platform should refuse to claim.
5. Privacy, consent, and erasure -- the sharpest test of ADR-078, re-run against KVKK. Health data
   carries the strongest deletion and consent regimes. Evaluate crypto-shredding via ephemeral
   cryptographic envelopes against KVKK's special-category provisions and Turkish health-data
   regulation specifically, rather than assuming the GDPR analysis transfers -- state where the two
   regimes differ in ways that matter to this design. Confront R-7 head on: a shredded decision can
   be VERIFIED but never RE-DERIVED; in a clinical liability setting, is verify-only auditability
   adequate? Address consent as a bitemporal governed assertion with revocation, the
   inference-channel problem (a derived population-level assertion discloses individuals), and the
   residual an adversary infers from ledger topology and activity windows, which R37 already
   conceded survives shredding. Note data-localization expectations for Turkish health data and what
   they force onto the Phase-6 deployment topology.
6. Regulation, liability, and the honesty axiom under pressure. Software-as-a-medical-device
   frameworks and their Turkish implementation, the regulatory treatment of adaptive systems, and
   the specific problem that this platform is designed to say "I do not know" -- epistemically
   correct, and in a clinical workflow potentially harmful at the wrong moment. Take a position on
   whether the honesty axiom needs a domain-specific qualification here; if it does, that is a
   finding about the ARCHITECTURE, not about medicine. Connect to R44's abstention surface and to
   automation bias in clinical settings, which is unusually well documented. Close with the economic
   verdict: biomedical literature is far above 10^5 documents by construction, so state directly
   whether R-6 excludes literature-scale use and which narrower high-value Turkish applications
   survive.

Deliverable: a focused verdict with exclusions named; an honest assessment of whether the causal
layer is useful or merely correct here, including transportability to a Turkish population as a
first-class use; a verdict on structured claims data as the economic escape route with its
epistemic limits stated; the evidence-grading mapping with the corpus-bias vulnerability named; the
counterfactual claim boundary; a hard evaluation of crypto-shredding against KVKK and clinical
liability including the verify-vs-re-derive asymmetry; a position on whether the honesty axiom needs
domain qualification; and the corpus-economics verdict.
```

---

## R48 — Scientific Discovery & Research Intelligence  *(Wave 3, parallel)*

```
Topic: The platform applied to scientific discovery -- the only domain that asks it to GENERATE
rather than to answer, and the sharpest collision between its capabilities and its cost model.

Two structural facts organize this document. First, discovery is generative: the valuable output is
a hypothesis worth testing, not an answer to a posed question, and the Value-of-Information /
Value-of-Experimentation spine is the component that most directly addresses this -- it was designed
to decide what is worth computing next, and experiment selection is the same problem with a wet lab
attached. Second, R-6 bites hardest here: science is unavoidably literature-scale and platform cost
is docs x extraction. Under the market anchor this is also the weakest commercial fit in the phase
(Turkey has a thin market for commercial research intelligence, and the buyers that exist --
TUBITAK, universities, YOK-governed institutions, a few pharma and defence R&D organizations -- are
grant-funded and procurement-heavy). Do not evade any of that; the document is being run for its
ARCHITECTURAL findings, chiefly the retraction cascade in section 3, and it should be honest that
its commercial case is the phase's weakest.

Cover:
1. Hypothesis generation on a monotone record. Where does a NEW hypothesis come from in this
   architecture? Assess the candidates already present: the System-1 neural proposal path
   (probabilistic organ, gated by certificate), literature-based discovery in the Swanson/ABC
   tradition, link prediction over the record, and abductive reasoning -- noting abduction is
   non-monotone by nature while the record is strictly monotone, so a hypothesis must be recorded as
   something other than a derived fact. Define precisely what a hypothesis IS as a first-class
   recorded artifact (a gufo:Situation? a governed assertion with explicit epistemic status?), how
   it accrues or loses support without mutation, and how it is distinguished at every layer from a
   claim the record actually supports.
2. The VoE spine as an experiment planner. This is the platform's strongest claim here and should be
   tested rather than asserted. Map Value-of-Experimentation onto real experimental design: expected
   information gain, Bayesian optimal experimental design, active learning, and the closed-loop
   "self-driving laboratory" literature. Address cost asymmetry (experiments differ in price by
   orders of magnitude), the sequential/adaptive setting, and the fact that negative results are
   informative but rarely published -- so the corpus the platform learns base rates from is
   systematically censored.
3. Reproducibility and retraction -- where the architecture has something real to say, and the
   document's most valuable section. The bitemporal append-only record with emergent proof trees is
   structurally a reproducibility instrument: it can state exactly what was believed, on what
   evidence, at what time, and re-derive it. Develop this seriously, then test it: what happens when
   an ingested paper is RETRACTED? On an append-only record nothing is deleted, so retraction is a
   new assertion that must cascade through every downstream derivation AND every recorded decision.
   DESIGN THAT CASCADE. It is a belief-revision event at scale: connect it to DRed/DRedMTL
   incremental maintenance, to the C5 Separation Rule, and to ADR-067's consensus requirement for
   contraction. Note that this mechanism is domain-general -- a retracted paper, a corrected
   regulatory filing, a reversed judgment, and a recalled product are the same event shape -- so
   state the general form, since that is what makes this section worth the phase's scarcest resource.
4. Formal versus empirical science. The spine is deductive and its certificates symbolic, which fits
   mathematics and formal domains far better than experimental ones. Assess whether the
   deterministic spine plus SMT/ASP solvers offers something genuine for formalizable science
   (proof assistants, automated conjecture, formalized mathematics) -- and whether that is a
   DIFFERENT PRODUCT from the empirical-science case. If it is, say so; that is an OQ-061 finding.
5. The economics, confronted rather than evaded. S3 measured ~19/98/484 LLM calls per research goal,
   data-dominated; R-6 puts the ceiling near 10^5 documents; a single field's literature exceeds
   that by orders of magnitude; and per R43 Turkish-language processing carries a token multiplier
   (though note scientific literature is predominantly English, which cuts the other way here and is
   worth stating). Do the arithmetic explicitly. Evaluate the escape routes honestly: selective
   VoI-driven ingestion (what does the platform owe a user about the papers it chose NOT to read?),
   incremental community-shared extraction, cheaper extraction tiers with weaker certificates, and
   structured sources that bypass extraction entirely. State which, if any, moves the frontier
   enough -- and be willing to conclude that literature-scale science is outside this architecture's
   economic reach, and that its value to this program is the retraction-cascade mechanism rather
   than the market.

Deliverable: a formal definition of a hypothesis as a first-class artifact on a monotone record; a
tested rather than asserted account of the VoE spine as an experiment planner; a DESIGNED
RETRACTION-CASCADE MECHANISM stated in domain-general form; a verdict on whether formal-science and
empirical-science use are the same product; and an explicit arithmetic confrontation with R-6
including a frank statement of this domain's commercial standing under a Turkey-first launch.
```

---

## R49 — Operations, Supply Chain & Cyber Intelligence  *(Wave 3, parallel — the designated NEGATIVE CASE)*

```
Topic: The platform applied to high-frequency operational domains -- manufacturing, supply chain,
logistics, and cyber defence. This document merges three Manifesto items and is explicitly framed as
the program's NEGATIVE CASE.

READ THIS FRAMING CAREFULLY, because it inverts the usual assignment. R-6 (ADR-099) predicts this
domain family is where the architecture FAILS: decisions are high-frequency and low-value
individually, data arrives as sensor and telemetry streams rather than documents, latency budgets
are tight, and a cost model that charges per extracted document has nothing to amortize against.
Your job is to TEST that prediction rigorously -- not to confirm it lazily and not to evade it.

THE MARKET ANCHOR MAKES THIS THE PHASE'S MOST INTERESTING DOCUMENT, because Turkey is simultaneously
the WORST case for the prediction and the BEST case for its refutation. Worst: Turkish industry is
export-manufacturing-heavy (automotive and components, white goods, textiles, chemicals, logistics)
and precisely the low-margin, high-frequency, cost-sensitive profile R-6 excludes. Best: Turkey has
MANDATORY STRUCTURED COMMERCIAL DATA at a level few countries match -- e-fatura, e-arsiv,
e-irsaliye (electronic waybills, i.e. structured GOODS MOVEMENT data), e-defter, and EKAP for public
procurement. If the expensive probabilistic organ is largely absent because the data arrives
structured, THE DOCS x EXTRACTION COST MODEL DOES NOT APPLY, and R-6's exclusion may not hold in
this market for this domain. That is the hypothesis. Test it with arithmetic.

Three outcomes are acceptable and you must reach one explicitly:
  (a) The prediction HOLDS -- this domain family is outside the architecture's reach even with cheap
      structured data. Then state precisely which structural property excludes it (latency?
      per-decision value? projection scale?), since that sharpens the platform's definition of
      itself, and identify any high-value low-frequency SUB-domain that survives (network design,
      supplier qualification, capacity investment, sourcing strategy under geopolitical disruption,
      incident post-mortem and attribution).
  (b) The prediction FAILS in a specific way -- structured mandatory data collapses the extraction
      term, or a single ingested fact is reused across thousands of decisions, breaking the cost
      model. Then this is a CORRECTION TO ADR-099 and R-6, and the most valuable finding available
      in this phase, because it would materially widen the platform's viable market in exactly the
      geography it is starting from.
  (c) It holds for the DECISION layer but not the RECORD layer -- the platform is uneconomic as an
      operational decision engine while remaining valuable as the auditable system of record
      underneath one. That would reposition the product; say so plainly.

Cover:
1. Streams are not documents. Sensor, telemetry, EDI, e-irsaliye and security-event data arrive
   structured, at rates orders of magnitude above document ingestion, and mostly need no LLM
   extraction. Work out what the cost model ACTUALLY is when the expensive organ is largely absent
   -- this is the crux of outcome (b), and do it with numbers. Address DatalogMTL metric-time
   reasoning and MeTeoR-style automata materialization rate versus stream rate (the operational half
   of OQ-029), and what the bitemporal record costs when transaction-time appends arrive
   continuously and forever. State honestly whether an append-only immortal-anchor ledger is even
   coherent at telemetry volumes, or whether this domain forces a retention policy that breaks
   re-derivability (R-7).
2. Latency and the reasoning tier. Operational decisions have hard deadlines. Per S1 raw scan is not
   the bottleneck, but per S4 projections are ancestor-set scale and the chase is iterative. Assess
   whether a gamma-pruned projection plus Decision-IR plus solver can meet a sub-second operational
   budget, and if not, what degradation is honest -- a cached projection, a stale answer with a
   declared staleness bound, or explicit refusal. Connect to OQ-057: projection placement is
   unresolved, and this is the domain where the answer matters most.
3. What this domain genuinely needs that the platform has. Be fair as well as sceptical. Supply
   chains are causal networks with real interventions and real counterfactuals ("what if this
   supplier fails?"), which is the causal projection layer's designed purpose; cyber defence is
   adversarial and game-theoretic, which is ADR-060..062's; and both suffer from unauditable
   black-box decisions. Under the market anchor add the specifically Turkish version: export
   exposure to customs, tariff and sanctions regimes, FX pass-through into landed cost, and
   geopolitical routing disruption are genuinely high-value, low-frequency decisions sitting on top
   of an otherwise high-frequency operational domain -- assess whether that is the surviving
   sub-domain under outcome (a). Identify where the architecture offers something incumbent tools
   (APS/MRP, ERP, digital twins, SIEM/SOAR) genuinely do not, and where it is merely a more
   expensive way to do what they already do well.
4. Cyber-specific: the adversary reads your rules. In security the attacker is adaptive, present
   during ingestion, and -- given auditability-by-design -- able to read the certificate rules.
   Extend R37's ingestion threat model: poisoned telemetry, adversarial log injection targeting the
   certificates' known blind spots (OQ-058 role inversion and OQ-059 intra-frame scope are directly
   exploitable in attribution claims -- "host A connected to host B" is a DIRECTIONAL assertion the
   gate does not verify), and base-rate manipulation against EBSL. Assess whether an auditable,
   publicly-ruled system can defend itself, or whether transparency is a structural liability in
   this domain specifically.
5. The verdict, computed. Build the cost model for your domain family explicitly from S3's
   structure and ADR-099's frontier, with the extraction term RECOMPUTED for mandatory structured
   Turkish commercial data and the remaining unstructured fraction carrying R43's token multiplier.
   Reach outcome (a), (b), or (c) with numbers, and state the decision rate and per-decision value
   at which the boundary sits.

Deliverable: an explicit (a)/(b)/(c) verdict backed by a recomputed cost model that takes Turkey's
mandatory structured commercial data seriously; the streaming-record coherence analysis including
any retention policy that breaks re-derivability; the latency assessment with its honest-degradation
contract and OQ-057 dependency; a fair statement of what this domain genuinely gains, including the
high-value export/geopolitical sub-domain; the extended cyber threat model against the platform's
known certificate blind spots; and -- if the architecture does not fit -- the clearest possible
statement of the structural property that excludes it.
```

---

## R50 — Cross-Domain Synthesis & the First Vertical  *(Wave 4, FINAL — capstone, consumes R42–R49)*

```
Topic: What is actually universal, what only looked universal, and which single Turkish vertical the
program should build first -- the Phase 7 capstone and the last research document before the
implementation gate.

This document synthesizes R42-R49. It is adversarial toward the program's own central claim. Six
phases were written on the premise that ONE architecture serves every decision domain; five vertical
probes have now tested that premise under a real market constraint. Report what survived.

Cover:
1. The universality verdict. Take R42's OQ-061 answer and test it against the evidence the verticals
   actually produced. Separate three categories rigorously: (a) genuinely universal -- mechanisms
   every domain used unchanged; (b) parameterized -- universal in form, domain-specific in content
   (ontology modules, certificate lexicons, calibration, gamma policy); (c) NOT universal -- places
   where a domain required a reasoning mode, temporal semantics, or certificate machinery the engine
   does not have. Category (c) is the finding. If law needed deontic logic (R46), if science needed
   abduction on a monotone record (R48), if operations needed a retention policy that breaks
   re-derivability (R49), if finance needed inflation restatement semantics the typed-literal layer
   cannot express (R45), then the platform is a FAMILY of related products -- and for a small
   Istanbul team that is close to fatal, so state it plainly rather than softening it. Conversely,
   if category (c) is genuinely empty across five independent probes, claim that carefully, noting
   that five self-selected probes are not a random sample.
2. The Turkish-language verdict and its strategic consequence. Take R43's OQ-062 answer -- whether
   morphological case supplies a deterministic symbolic role oracle -- and state what it means for
   the program beyond Turkish. If the hypothesis HELD, the program has a certificate mechanism that
   is stronger in morphologically-rich languages than in English, which is a genuine and defensible
   technical differentiator and points at an expansion path through other case-marking languages
   rather than through English-speaking markets. If it FAILED, the program is carrying R-8 (a
   learned parser inside the deterministic spine) in a language with weaker resources than the one
   the risk was measured in, and that is materially worse than the Phase-6 position. Either way this
   is a first-order strategic fact and belongs in the capstone, not a footnote.
3. The cross-domain composition question -- new architecture, not just synthesis. Real decisions
   span domains: an acquisition is financial AND legal AND operational; a pharma launch is clinical
   AND regulatory AND supply-chain. Design what happens when two domain packs meet on one decision.
   Address ontology alignment between independently authored packs, conflicting rules across packs
   (which is it under the C5 Separation Rule -- schema conflict requiring contraction, or fact
   conflict requiring paraconsistent isolation?), certificate composition when two packs' gates
   disagree, and calibration when an organ is calibrated per-domain but the decision is not. State
   whether composition is closed under the pack model or requires a new mechanism.
4. The domain-onboarding cost curve, priced in Istanbul. R42 estimated the human cost of authoring
   one pack; the verticals tested it five times. Derive the real curve: does the Nth domain cost
   less than the first (shared upper ontology, transferable certificate patterns, reusable decision
   templates, and per R42 possibly a shared alignment target in Turkey's nationally-mandated
   schemas), or the same (every domain's lexicon is a fresh hand-maintained coverage surface, per
   S8's live observation that one missing surface form silently destroyed two correct extractions)?
   This is the difference between a platform and a consultancy -- and for a Turkey-first company
   with lower labour costs and lower per-decision revenue, it is the difference between a viable
   business and a services shop. Answer it with numbers.
5. The economic frontier, redrawn per domain and for THIS market. ADR-099 gave one ceiling. Five
   verticals have now computed their own, each with R43's token multiplier pushing cost up and
   Turkey's mandatory structured data pushing it down. Redraw the frontier as a domain-indexed map:
   decision value against corpus size and decision rate, each probed domain placed, viable region
   outlined. State explicitly whether the market anchor's two opposing forces net POSITIVE or
   NEGATIVE against the Phase-6 baseline -- that single number is among the most consequential
   outputs of the phase. Name the domains the program should decline to serve; a platform that
   cannot say what it is bad at cannot be trusted about what it is good at.
6. THE FIRST VERTICAL -- the document's decisive output. Recommend ONE Turkish domain to build
   first, and defend it against the alternatives on explicit criteria: decision value per instance
   in TRY/USD terms; corpus size against the recomputed R-6 ceiling; the structured-versus-extracted
   evidence fraction; how many load-bearing architectural claims it exercises; tolerance for
   abstention and refusal; regulatory tailwind or headwind; realistic procurement path and sales
   cycle for a young Istanbul company with no reference customers; and how quickly it would FALSIFY
   the program if the architecture is wrong. Weight that last criterion heavily -- the right first
   vertical is the one that kills the program fastest if the program deserves to be killed. Then
   specify the narrowest end-to-end slice -- one document class, one decision type, one user -- that
   exercises ingestion, chase, projection, Decision-IR, solver, certificate, and human contestation,
   and state exactly what it would falsify. Connect to ADR-100's implementation gate and the five
   conditions now attached to it (three ADR-100 gates with Gate 1 requiring a held-out adversarial
   suite, plus OQ-057 projection placement, plus OQ-060 the learned component in the spine) -- and
   say whether OQ-062 should become a sixth.
7. The final residual-risk register. After seven research phases and eight spikes, name what remains
   genuinely unproven, ranked by how much of the architecture each risk takes down if it resolves
   badly. Include the risks this phase itself created, and the market-anchor risks specifically:
   concentration on a single national market, currency exposure in a business with USD-denominated
   inference costs and TRY-denominated revenue, and dependence on state-operated structured data
   sources whose access terms can change. Be adversarial toward the program's conclusions -- the
   value of this section is entirely in what you are willing to call still weak, and the program has
   a documented record of treating such findings as its most valuable output.

Deliverable: the three-category universality verdict with category (c) stated without softening; the
OQ-062 strategic consequence; the cross-domain pack-composition design; a numeric domain-onboarding
cost curve priced in Istanbul; a domain-indexed economic frontier map with an explicit net verdict
on whether the market anchor helps or hurts; a defended FIRST VERTICAL recommendation with its
narrowest falsifying slice and a realistic procurement path; and the final ranked residual-risk
register including market-concentration and currency risk.
```


---

## R51 — Existing Systems: Architecture Review & Build-vs-Buy Re-adjudication  *(added by RM-7; runs in parallel with Waves 2–3, MUST land before R50)*

```
Topic: What has already been built. A comparative architecture review of the systems this program's
decisions rest on, or compete with -- and a re-adjudication of ADR-100's build-versus-buy split.

WHY THIS DOCUMENT EXISTS, stated plainly because it is a criticism of the program. Seven research
phases have specified a platform end to end, and ADR-100 already commits to a build-versus-buy split
naming Vadalog or RDFox for the warded engine, MeTeoR for DatalogMTL, Z3 and clingo for solvers, and
"extend GraphDB/Jena" for the RDF-star store. **Those names were chosen from the literature, not
from an architecture comparison.** An audit of the program's own record found that of the systems
most relevant to its decisions, only Vadalog, clingo and GraphRAG were examined in any depth;
RDFox, GraphDB, Jena, Stardog, Soufflé and Neo4j appear as name-checks or citation URLs; and
TerminusDB, Ontop, CozoDB, Datalevin, TypeDB, LogicBlox, ELK, HermiT, Pellet, PyReason, Oxigraph,
Blazegraph, RDF4J, JanusGraph, TigerGraph, FalkorDB, OpenCog Hyperon, LangGraph and Mem0 have
**never been examined at all**. ADR-100 is the implementation gate. A build list assembled without
looking at what exists is the cheapest possible way to spend two years rebuilding something.

THIS IS NOT A SURVEY. Do not produce a feature matrix. A table of "supports SPARQL / supports
transactions / license" is worthless to this program and will be rejected on integration. For every
system you cover, the deliverable is exactly one of three things:
  (A) AN IDEA WE SHOULD STEAL -- a specific architectural mechanism, named, with why it is better
      than what we specified and what adopting it would cost or break.
  (B) A REASON WE ARE WRONG -- this system already does what we planned to build, or it tried our
      approach and the approach failed for a structural reason.
  (C) AN HONEST "NOTHING HERE" -- state it in one line and move on. A short section is a valid
      result; padding is not.
Depth over coverage. Six systems examined properly beats thirty summarized.

Cover, organized by the DECISION each system bears on -- not alphabetically, and not by category:

1. THE LEDGER (bears on ADR-066 seam-defined hybrid, ADR-069 projections-as-recipes, and the
   "build" side of ADR-100). Our System of Record is an append-only bitemporal Anchor+Delta ledger
   over RDF-star, content-addressed with Merkle-DAG + rdf-canon + Ed25519, strictly monotone, never
   mutated. Examine:
   - **TerminusDB** FIRST and in the most depth. It is a git-like immutable, delta-encoded,
     commit-DAG graph database with branching, merging and time-travel -- structurally the closest
     existing thing to what we specified, and we have never looked at it. Determine precisely: how
     it represents deltas and commits, whether its history is genuinely immutable or merely
     versioned, what its consistency and merge semantics are, whether its schema language can carry
     gUFO/UFO-L, whether it supports RDF-star or statement-level provenance, and what it does NOT
     give us. **If TerminusDB already implements our ledger, the "build" side of ADR-100 shrinks
     substantially and that is a first-order finding.** If it does not, say exactly which of our
     invariants it fails and why.
   - **CozoDB** and **Datalevin** -- embedded engines combining Datalog querying with durable
     storage (Cozo additionally unifying relational, graph and vector in one engine, with
     time-travel). Assess against ADR-066's seam: our architecture puts an immutable ledger on
     commodity storage and a co-located reasoning tier over it, which is exactly the shape these
     collapse into one process. Does a unified engine dissolve the seam or violate it?
   - The RDF store field: **Oxigraph, RDF4J, Blazegraph, Apache Jena, GraphDB, Stardog**. Two
     questions only. First, **RDF-star and statement-level provenance**: which actually implement
     it natively rather than by reification, since our whole provenance model depends on it. Second,
     **bitemporality**: none of these are bitemporal, so what does "extend GraphDB/Jena" (ADR-100)
     actually cost in engineering terms -- is bitemporal Anchor+Delta an extension or a fork?
     Include **Blazegraph's** history as a case study: absorbed into a cloud vendor's managed
     service and abandoned as open source. What does that say about betting on a single-vendor
     triple store?
   - Property-graph and typed-graph engines: **Neo4j, JanusGraph, TigerGraph, FalkorDB, TypeDB**.
     **TypeDB deserves real attention** -- it is the strongest commercial attempt at "the type
     system IS the engine", with a built-in entity/relation/attribute model and rule inference,
     which is philosophically the same bet we made with gUFO-as-verification-instrument. Assess
     what its type system can and cannot express relative to UFO's Kind/Role/Phase/Relator
     distinctions and OntoClean meta-properties, what its rule inference guarantees (termination?
     complexity class?), and why it rebranded from Grakn. If TypeDB already gives us
     ontology-as-engine, we must know what we are adding.

2. THE DEDUCTIVE SPINE (bears on OQ-023, ADR-103's Homomorphic Structural Gate, and ADR-100 Gate 2).
   - **Vadalog** and **RDFox** head to head, since ADR-100 names both without choosing. Vadalog is
     the warded Datalog± reference implementation and R42 already cited its parallel system for the
     decomposability argument; RDFox is a high-performance in-memory materialization engine with
     incremental maintenance. Compare on what actually matters to us: warded fragment support,
     existential rules, incremental view maintenance under continuous append (our DRed/DRedMTL
     requirement), parallelization and where each inherits OQ-023's non-decomposability problem,
     and provenance/proof-tree emission -- our provenance is *emergent from the chase*, so an
     engine that does not expose derivation structure is unusable to us regardless of speed.
     **Give a verdict. ADR-100 currently has an "or" where it needs a decision.**
   - **Soufflé** -- we borrowed its *provenance* style in R40 without examining the engine. It
     compiles Datalog to native code and has a well-regarded provenance/debugging subsystem.
     Assess: is instrumented Soufflé-style provenance actually what our emergent proof trees need,
     or did we adopt a slogan? Also assess compiled-Datalog performance as a reference point
     against S1's measurement (0.59s worst recursive query at 10^7 edges).
   - **LogicBlox** -- and treat this as the document's most valuable section. LogicBlox was the
     most ambitious commercial bet in history on "Datalog as the entire application platform,"
     which is close to what this program proposes. It was acquired and largely wound down. **Write
     a postmortem, not a description.** What was the architecture, what did it get right, and --
     specifically -- did it fail for market reasons, for engineering reasons, or because the
     Datalog-as-platform thesis has a structural flaw? If the last, we need to know what it is
     before ADR-100's gate, because we would be walking into it.
   - **clingo** (already adopted) and **PyReason**. PyReason performs annotated, temporal and
     probabilistic logic reasoning over graphs -- close to our DatalogMTL tier and to the EBSL
     annotation layer. Assess whether it is a real alternative to the MeTeoR/DatalogMTL choice or a
     research prototype, and whether its annotation semantics conflict with Subjective Logic.
   - **DReW** -- the datalog-rewriting reasoner for description logic (DL-Lite / EL). Assess
     rewriting-based DL reasoning as an alternative to materializing ontological entailments in the
     chase, which is what ADR-103's conservative-extension checking will otherwise require.

3. ONTOLOGY REASONING AND GOVERNANCE -- the gap most directly under a decision we just made.
   ADR-103 (v0.8.2) requires that every domain pack **conservatively extends** gUFO/UFO-L and is
   validated by **locality-based modularization**, plus OntoClean meta-property checking. We have
   committed to those checks and have never chosen a reasoner to perform them.
   - **ELK** (EL profile, PTIME classification), **HermiT** (hypertableau, full OWL 2 DL,
     ExpTime-hard), **Pellet** (tableau, OWL 2 DL, incremental). The decisive question is
     complexity-class, not performance: **gUFO is OWL 2 DL, but if pack validation must be PTIME to
     sit inside the deterministic spine, then only an EL-profile reasoner qualifies -- and that
     forces the question of whether gUFO/UFO-L modules can be restricted to EL without losing the
     distinctions the verification layer depends on** (relator existential dependencies, Role and
     Phase anti-rigidity, the UFO-L deontic structures ADR-086 relies on). Answer that directly; it
     is the load-bearing question of this section.
   - Assess also whether conservative-extension checking and locality-based module extraction have
     practical implementations at the scale a customer's legacy taxonomy would impose, and what the
     honest runtime is. R42 cited ontology-matching F1 of 0.72–0.84 -- state what tooling produces
     that and whether it is usable in the onboarding workflow.
   - **Ontop** -- OBDA / virtual RDF over relational sources via R2RML/RML mappings, with SPARQL
     rewritten to SQL. **This is directly on the critical path twice**: Wave 1's structured-data
     bypass (GİB e-Fatura, MERSİS, KAP ingested via deterministic RML mappers at zero token cost)
     is exactly Ontop's problem, and the contested ADR-104 out-of-band PII vault requires precisely
     a virtual/mapped view over a separable relational store. Assess whether Ontop is the mechanism
     for both, what its rewriting guarantees are, and whether virtual (non-materialized) access is
     compatible with our content-addressing and signing requirements -- a triple that is computed
     on demand rather than stored is a hard case for a Merkle-DAG.

4. THE ORGAN AND AGENT PERIPHERY (bears on the probabilistic side of the meta-pattern, mostly
   settled -- so be brief unless something genuinely challenges us).
   - **GraphRAG** (already examined in R15), **LightRAG**, **Mem0**. One question: does any of them
     do something our retrieval and memory design does not, or have they converged on what we
     specified? Short answers are fine.
   - **LangGraph** -- agent orchestration. Assess only whether it competes with the Decision-IR/VoI
     control spine or is orthogonal plumbing beneath it. One paragraph is likely enough.
   - **OpenCog Hyperon** -- and this one deserves more than a paragraph, because it is a genuine
     rival *philosophy* rather than a component. Atomspace plus MeTTa is another attempt at a
     single substrate unifying symbolic and sub-symbolic representation with a self-modifying
     knowledge store. Our architecture makes the opposite bet: a strictly monotone, never-mutated
     symbolic record with probabilistic organs fenced outside it. **State the trade honestly. What
     does a self-modifying unified substrate buy that our monotone record cannot, and what does it
     give up?** Do not dismiss it; the program's own S8 result showed the symbolic/probabilistic
     boundary is not where we drew it.

5. TWO SYSTEMS WE COULD NOT IDENTIFY. The audit list included **"Semantica"** and **"Operad"**, and
   neither could be matched to a specific system with confidence -- "operad" may refer to the
   categorical-database / applied-category-theory line of work (CQL, Conexus, Spivak's functorial
   data migration) rather than a product. Identify them if they exist, assess them if they do, and
   **say plainly if they do not** rather than inventing a description. If the category-theoretic
   database line is what was meant, it is worth a real section: functorial data migration is a
   principled account of schema mapping and would bear directly on ADR-103's pack composition and
   on R50's cross-domain pack-merging problem.

6. THE RE-ADJUDICATION -- the document's decisive output. Rewrite ADR-100's build-versus-buy split
   as a table with a *chosen* system (not an "or") per tier, or an explicit "must build" with the
   reason no existing system suffices. Then answer the question the program most needs to hear:
   **of the four things ADR-100 says we must BUILD -- proof-carrying CRDT replication, the VSA
   accelerator with capacity-driven hot-swap, the PCAA verification kernel, and the Decision-IR
   wrapper over MathOptInterface -- how many are genuinely novel, and how many exist already in a
   form we did not know about?** Rank the build list by how confident you are that it must be built.
   Be adversarial: a finding that we planned to rebuild something that already exists is worth more
   than a confirmation that we did not.

Deliverable: a verdict per system in the (A)/(B)/(C) form -- idea to steal, reason we are wrong, or
an honest nothing; a chosen engine per tier replacing ADR-100's "or"; a complexity-class verdict on
which OWL reasoner can sit inside a PTIME verification spine and whether gUFO/UFO-L survives that
restriction; a LogicBlox postmortem with a structural verdict on the Datalog-as-platform thesis; an
honest assessment of TerminusDB and TypeDB as things that may already be what we are building; and a
re-ranked ADR-100 build list with the least-defensible item named.
```

---

## Integration checklist (for the Chief Architect, when documents return)

1. **Renumber every proposed ADR/OQ/RJ.** ADR-101+, OQ-061+, RJ-033+ are the next free numbers. Collisions have occurred in **every** prior wave without exception.
2. **Adjudicate OQ-061 (R42) and OQ-062 (R43) before integrating Wave 2.** Whether a domain is a configuration or a fork changes what every vertical *means*; whether Turkish morphology supplies a symbolic role oracle changes whether the certificate layer works at all in the first market.
3. **Enforce the mandatory failure statement.** Every document must name at least one place the architecture fails its subject. A document reporting a clean fit has not done the work — send it back rather than integrating it. This is the phase's core integrity control.
4. **Enforce the MARKET NOTE.** Every PROJECT UPDATE must state the structured-and-cheap versus unstructured-and-expensive split for its domain. Those fractions are the inputs R50 needs to redraw R-6's frontier; a missing one silently breaks the capstone.
5. **Check the empirical results were respected — S8 above all.** Any document proposing a benchmark, evaluation suite, or acceptance gate derived from the mechanism it tests has ignored S8's central lesson. Any document assuming cheap mass ingestion has ignored R-6. Any document assuming small projections has ignored S4. Flag as conflicts; do not silently integrate.
6. **R43 is on the critical path and may be the phase's most important document.** If OQ-062 resolves positively — morphological case as a deterministic symbolic role oracle — it closes OQ-058 without a learned component and materially weakens R-8, which would be the best news the program has had since S1. If it resolves negatively, the certificate layer is in worse shape in Turkish than the English position S8 measured, and that must propagate into every vertical rather than being absorbed quietly. **Either verdict warrants a cheap spike (S9) before Phase 8** — R43 §6 is written to specify one.
7. **R44 is the phase's dark horse.** RM-3 has been pending since Phase 1, and the human-facing surface is the only major layer never designed. If it concludes that four-dimensional uncertainty and proof-tree provenance are not humanly usable, that is a first-order event affecting the auditability claim the entire value proposition rests on — escalate rather than absorb.
8. **R49 is the designated negative case; read it for outcome (a)/(b)/(c).** If it reaches **(b)** — that Turkey's mandatory structured commercial data breaks the docs×extraction cost model — that is a correction to ADR-099 and R-6 and would materially widen the viable market in the launch geography. **Verify its arithmetic before accepting it**, because it is the finding most likely to be motivated reasoning.
9. **Watch for convergence on a weakness again.** Phase 6's most useful signal was four documents independently naming the same weakest citation (R-5). Track the "weakest citation" line of every PROJECT UPDATE.
10. **Watch for the seventh confirmation — or the first outright refutation — of both meta-patterns.** S8 already *qualified* the first (OQ-060, R-8). Phase 7 is where the second is most exposed: every domain arrives with an incumbent compute regime its practitioners will not abandon.
11. **Write `ARCHITECTURE_REVIEW_PHASE7.md`** after integration, and bump the Bible to **v0.9**.
12. **R51 gates ADR-100 directly.** Read it for two things above all: whether **TerminusDB** or **TypeDB** already implements something on our *build* list — which would shrink the engineering programme materially — and whether an **EL-profile reasoner** can perform ADR-103's conservative-extension and locality checks in PTIME without gUFO/UFO-L losing the distinctions ADR-086 depends on. If the answer to the second is no, the pack-validation step cannot sit inside the deterministic spine, and that is an R-8-class event. Also read the **LogicBlox postmortem** adversarially: it is the closest historical analogue to this program's thesis, and it did not survive.
13. **Then, and only then, the implementation gate.** Phase 7 is the last research phase before Phase 8 (open). After R50 the program's next action is not another document — it is ADR-100's gate, now with five conditions and possibly six.
