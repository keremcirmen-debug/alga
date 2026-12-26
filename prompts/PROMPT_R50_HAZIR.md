# R50 — ÇALIŞTIRMAYA HAZIR PROMPT (Faz 7 kapstone)

**Bu dosyanın tamamındaki tek kod bloğunu kopyalayıp araştırma aracına yapıştır.**
Ortak önsöz + R50 gövdesi birleştirilmiş haldedir; başka bir şey eklemene gerek yok.

- Kaynak: `PHASE7_RESEARCH_PROMPTS.md` (§SHARED PREAMBLE + §R50)
- Bible **v0.8.5** · R42–R49 ve R51 entegre · Faz 7'de kalan tek belge budur
- Dönüşte: entegrasyon → `ARCHITECTURE_REVIEW_PHASE7.md` → Bible **v0.9**
- Numaralandırma: **ADR-127+**, **OQ-089+**, **RJ-036+** (belge kendi numaralarını verecek, entegrasyonda yeniden numaralayacağım — her dalgada çakıştı)

---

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
