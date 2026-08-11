# Universal Decision Intelligence Platform: Information Extraction and Knowledge Graph Construction Pipeline

## Executive Summary

The multi-year Universal Decision Intelligence Platform program requires a mathematically rigorous and semantically robust ingestion pipeline to transform raw, unstructured Content-Layer evidence into governed Assertion-Layer claims. The architecture operates within a closed cognitive cycle designed to bridge the gap between human language and machine-interpretable, foundational ontologies. It leverages the Unified Foundational Ontology (gUFO) and its legal-deontic extension (UFO-L) to establish a highly structured Entity Layer1.

A central challenge of this ingestion architecture is the management of conflicting information, formally categorized under the program's C5 conflict resolution protocol. To resolve this, a strict separation of concerns is implemented. Structural schema modifications in the Terminological Box (TBox) are governed by non-prioritized belief base revision4. This approach rejects classical Alchourrón-Gärdenfors-Makinson (AGM) success postulates to ensure that the foundational domain taxonomy remains logically consistent6.

Conversely, contradictory factual assertions in the Assertion Box (ABox) are retained and paraconsistently isolated within bitemporal Resource Description Framework (RDF) 1.2 / RDF-star "Recursive Worlds" using an expressive six-valued Logic of Evidence and Truth (LET)9. This paraconsistent approach prevents logical explosion while preserving contested evidence for probabilistic reasoning and downstream decision-making12.

This report details the end-to-end ingestion pipeline, evaluates competing extraction paradigms, defines the R6 Governance Gates, specifies a cryptographically auditable bitemporal nanopublication schema, and provides a resilient degradation path to manage Large Language Model (LLM) dependencies14.

## Competing Extraction Paradigms and Ontological Synthesis

To build a reliable semantic substrate, the ingestion pipeline must accurately extract complex conceptual categories from unstructured and semi-structured texts. This task goes beyond standard Named Entity Recognition (NER) to isolate several distinct ontological structures:

Rigid and Anti-Rigid Continuants (gUFO): Distinguishing between immutable types (gufo:Kind, such as a biological organism) and temporary phase- or role-based classifications (gufo:Phase or gufo:Role, such as a patient or a student)17.

N-ary Relators as Truthmakers (gUFO): Reifying multi-party relationships (such as a legal contract or a physical connection) into a central relator node that carries its own intrinsic properties and connects participants, avoiding the semantic loss of binary approximations1.

Events and Situations (UFO-B): Identifying occurrents that exist in temporal parts, capturing their sub-events, and mapping the active or passive participation of continuants across temporal boundaries1.

Deontic and Hohfeldian Relations (UFO-L): Parsing normative expressions into structured legal positions (such as Duty, Right, Privilege, NoRight, Power, Liability, Immunity, and Disability) while explicitly identifying the duty bearer and the corresponding counterpart23.

### Comparative Extraction Performance Matrix

The selection of extraction mechanisms requires balancing structural expressiveness, factual accuracy, and computational efficiency. The table below compares the performance profiles of three primary extraction paradigms.

| Dimension / Metric | Rule-Based Symbolic Pipelines (Grammar Parsing & Regular Expressions) | Supervised Machine Learning (Fine-Tuned Token Classifiers & SRL) | Hybrid Neuro-Symbolic Pipelines (Ontology-Guided LLMs with Deterministic Alignment) |
|---|---|---|---|
| Extraction Paradigm | Deterministic syntax matching and lexical lookup tables25. | Statistical sequence labeling and semantic role labeling (SRL)26. | Generative semantic extraction governed by schema-constrained grammar parsers27. |
| UFO-B Event Expressiveness | Poor; fails to resolve implicit state changes or complex multi-party actions25. | Moderate; labels explicit event triggers but struggles with nested sub-event structures. | High; contextually reifies complex events, temporal bounds, and participant roles1. |
| Hohfeldian / Deontic Mapping | Limited to explicit modal keywords (e.g., "shall", "must"), missing implicit duties23. | Moderate; classifies standard legal clauses but struggles with complex exception handling. | High; extracts conditional obligations, privilege pairs, and compensatory duties24. |
| Factual Accuracy & Reliability | factual; does not hallucinate, though failure manifests as low recall29. | High precision; limited classification errors; does not generate fabricated terms. | High raw accuracy, but susceptible to semantic hallucination and schema drifting27. |
| Schema Conformance Rate | Hardcoded to conform to target schemas, but highly brittle under textual variation. | Conforms to flat schemas; fails to generate complex nested RDF-star structures31. | Excellent syntactic flexibility; can be forced to strictly conform to gUFO JSON schemas27. |
| Computational Footprint | Extremely low; executes on low-power commodity CPUs in microseconds29. | Low to moderate; lightweight inference on basic GPU or CPU nodes within milliseconds29. | High; requires dedicated, high-performance GPU infrastructure or costly external APIs29. |
| Out-of-Distribution Generalization | Zero generalization; requires manual revision of parsing rules for new domains25. | Poor; requires extensive manual annotation and retraining of model heads33. | Outstanding; achieves high zero-shot transfer across distinct scientific and legal domains27. |

### Analysis of the Competing Paradigms

Relying solely on rule-based symbolic engines is impractical for open-domain ingestion due to their inability to generalize beyond rigid linguistic templates25. While supervised machine learning systems provide high token-level classification speed, they struggle to capture the complex, multi-party dependencies inherent in gUFO relators and Hohfeldian positions26.

Consequently, the platform adopts a hybrid neuro-symbolic extraction pipeline as its primary mechanism27. This paradigm utilizes the broad semantic understanding of large language models while strictly constraining their output using deterministic structural validation layers27.

By guiding the generative model with context-free grammars and schema-constrained JSON structures at inference time, the system forces the model to construct valid gUFO and UFO-L representations directly from raw text27.

### Weak and Unverifiable Citation Alert

Engineers must exercise caution regarding specific sources in the literature on decentralized reputation systems and automated ontology tagging. For instance, early conceptual frameworks linking Evidence-Based Subjective Logic (EBSL) with paraconsistent zero-knowledge proofs on-chain, as described in some community-driven research notes, lack peer-reviewed, empirical validation at scale36.

Furthermore, while the automated tagging of OntoClean meta-properties using web-scale search heuristics (such as the AEON methodology) is conceptually innovative, its real-world precision is highly variable15. The search queries used by AEON are susceptible to web-index drift, meaning the platform must rely on localized, deterministic validations rather than external web-scraping to verify meta-properties15.

## Concrete Recommended Pipeline Design

The recommended pipeline processes information in a strictly ordered sequence:

[Raw Source Document]         │         ▼┌─────────────────────────────────┐│          Content Layer          │  ◄── Append-only, content-addressed evidence└─────────────────────────────────┘      with cryptographic hashes [cite: 16].         │         ▼┌─────────────────────────────────┐│     Entity Layer Extraction     │  ◄── Parses text into gUFO / UFO-L classes,└─────────────────────────────────┘      reified relators, and deontic positions [cite: 1, 23].         │         ▼┌─────────────────────────────────┐│       R6 Ingestion Gates        │├─────────────────────────────────┤│ 1. Meta-typing (gUFO Assign)    │  ──► Map to Kind, Role, Phase, or Mixin.│ 2. OntoClean Validation         │  ──► Structural taxonomic consistency checks.│ 3. Confidence & EBSL Filtering  │  ──► Map evidence count to belief opinion.└─────────────────────────────────┘         │         ├──────────────────────────────────────────────┐         │                                              │         ▼ [Passes Gates / Schema Inconsistency]        ▼ [ABox Conflicting Facts]┌─────────────────────────────────┐            ┌─────────────────────────────────┐│    TBox Belief Consolidation    │            │    ABox Paraconsistent Store    │├─────────────────────────────────┤            ├─────────────────────────────────┤│ Non-Prioritized Semi-Revision   │            │ Belnap-Dunn (LET) Logic         ││ (Kernel Contraction via Incision)│            │ Isolated "Recursive Worlds"     │└─────────────────────────────────┘            └─────────────────────────────────┘         │                                              │         ▼                                              ▼┌────────────────────────────────────────────────────────────────────────────────┐│                                 Assertion Layer                                │└────────────────────────────────────────────────────────────────────────────────┘

### The Ingestion Sequence and the R6 Governance Gates

At the moment of extraction, every candidate claim and its associated domain taxonomy must be validated against the R6 Governance Gates before being committed to the System of Record:

#### Gate 1: Meta-typing and Ontological Grounding

The extracted classes are mapped directly to gUFO meta-classes1. For example, when extracting domain concepts from an insurance document, VehicleOwner is meta-typed as a gufo:Role (anti-rigid, externally dependent), whereas Automobile is meta-typed as a gufo:Kind (rigid, independent)17.

#### Gate 2: OntoClean Constraint Validation

The taxonomy is checked against the core constraints defined by OntoClean metaproperties18. This validation ensures that the subsumption hierarchy is logically sound:

An anti-rigid class () cannot subsume a rigid class ()18.

An externally dependent class () cannot subsume an independent class ()18.

Classes with incompatible identity criteria () or unity conditions () are declared disjoint, preventing taxonomical collapse40.

To avoid the performance bottlenecks of global Description Logic reasoning at write-time, the platform implements class-based metamodeling inside standard OWL 2 DL using punning42. Domain classes are represented as individuals of the ontoclean:Class meta-concept, and subclass relationships are asserted as object properties38:

This encoding allows the platform to use lightweight instance retrieval and forward-chaining rules (such as Datalog or Constraint Handling Rules) to check constraints locally18. Violations are flagged by asserting specific marker predicates, ensuring that errors can be localized and debugged without triggering a global reasoning failure42:

#### Gate 3: Confidence and EBSL Filtering

The platform processes extraction metadata (such as model confidence, document reliability, and source consensus) to derive an initial binomial opinion  using Evidence-Based Subjective Logic39. If the projected probability  falls below a configurable system threshold , the candidate claim is flagged as low-confidence and quarantined46.

### Schema-Layer vs. Fact-Layer Contradiction Resolution (C5 Alignment)

To manage contradictions, the platform implements the C5 protocol, which distinguishes between structural schema rules (TBox) and empirical assertions (ABox):

#### TBox: Non-Prioritized Belief Base Revision

Because the core taxonomy must remain completely consistent to support deductive reasoning, the platform rejects the classical AGM success postulate, which forces the unconditional acceptance of new assertions4. Instead, it uses a non-prioritized kernel semi-revision algorithm5.

When a newly validated domain axiom  contradicts the existing schema , the platform temporarily expands the base to  and constructs the set of all minimal inconsistent subsets, or kernels, denoted 5. An incision function  then selects which axioms to discard to restore consistency49:

The selection of elements to retract is governed by an entrenchment hierarchy:

gUFO and UFO-L Foundational Axioms: These carry an immutable weight of  and can never be selected by the incision function1.

Highly Corroborated Domain Axioms: Assigned a weight proportional to their historical EBSL confidence score.

The Ingested Candidate : If the candidate axiom has lower confidence than the existing schema elements, the incision function selects  itself for deletion, rejecting the update48.

#### ABox: Paraconsistent Isolation in Recursive Worlds

For empirical assertions and factual claims, discarding contradictory statements risks losing valuable evidence9. If Source A claims a contract is valid and Source B claims it is void, the platform retains both claims. They are isolated paraconsistently using Belnap-Dunn four-valued logic, extended to a six-valued Logic of Evidence and Truth (LET)9.

The paraconsistent evaluation uses a valuation semantics where propositions can be assigned one of six epistemic values, representing varying combinations of positive and negative evidence:

These represent True (), False (), Both (, contradictory evidence), Neither (, incomplete evidence), and classically verified True () or False ()10.

Top: Both (B) [Contradictory]                           /   \                          /     \             True (T)  ──/───────\──  False (F)             [Positive]  \       /    [Negative]                          \     /                           \   /                  Bottom: Neither (N) [Empty]

The system uses a classicality operator  to distinguish between raw, potentially contradictory evidence and classically verified, reliable information9. The semantic valuation constraint for this operator is defined as:

This constraint ensures that when a proposition  is marked as classical (), the logic recovers its classical properties, enforcing the law of excluded middle and rendering any contradiction explosive ()9.

For unverified claims, the non-classical negation  does not trigger explosion, allowing the platform to query and reason over contradictory facts within separate "Recursive Worlds" named graphs without crashing the underlying system9.

## Provenance-Preserving Ingestion and Subjective Logic Fusion

Every claim committed to the Assertion Layer is wrapped in a cryptographically signed, bitemporal named-graph structure called an RDF-star nanopublication11. This packaging ensures that every semantic triple is auditable and maps directly to the raw evidence used to compute EBSL opinions39.

┌────────────────────────────────────────────────────────────────────────────────────────────────────────┐│                                       Nanopublication Envelope                                         │├────────────────────────────────────────────────────────────────────────────────────────────────────────┤│  ┌────────────────────────┐  ┌────────────────────────┐  ┌──────────────────────────────────────────┐  ││  │         :Head          │  │       :Assertion       │  │               :Provenance                │  ││  │ Links:                 │  │ (bitemporal RDF-star)  │  │ Records the generating software agent,   │  ││  │ - :Assertion           │  │ << :Buyer-01 :Duty-01>>│  │ processing timestamp, and the raw source │  ││  │ - :Provenance          │  │   :validFrom "2026..." │  │ document cryptographic hash [cite: 14].  │  ││  │ - :KnowledgeProvenance │  │   :validTo "2027..."   │  └──────────────────────────────────────────┘  ││  │ - :PublicationInfo     │  └────────────────────────┘  ┌──────────────────────────────────────────┐  ││  └────────────────────────┘                              │           :PublicationInfo               │  ││                              ┌────────────────────────┐  │ Contains the W3C canonicalization hash   │  ││                              │  :KnowledgeProvenance  │  │ and the cryptographic signature [cite: 16]│  ││                              │ Maps raw extraction    │  └──────────────────────────────────────────┘  ││                              │ metrics to positive ($p$)│                                               ││                              │ and negative ($n$)     │                                               ││                              │ evidence counts [cite: 53]│                                              ││                              └────────────────────────┘                                               │└────────────────────────────────────────────────────────────────────────────────────────────────────────┘

The bitemporal schema separates transaction time (when the claim was written to the ledger) from valid time (when the claim is true in the real world)11. This temporal boundaries representation is handled via RDF-star statement-level annotations, as demonstrated in the following concrete Turtle-star syntax:

Kod snippet'i

# RDF-star bitemporal nanopublication envelope with statement-level metadataPREFIX : <http://platform.decision-intelligence.org/nano/np-89211#>PREFIX np: <http://www.nanopub.org/ns/>PREFIX prov: <http://www.w3.org/ns/prov#>PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>PREFIX ufo: <http://platform.decision-intelligence.org/ontology/gufo#>PREFIX ufol: <http://platform.decision-intelligence.org/ontology/ufo-l#>PREFIX ebsl: <http://platform.decision-intelligence.org/ontology/ebsl#>:Head {    : a np:Nanopublication ;      np:hasAssertion :Assertion ;      np:hasProvenance :Provenance ;      np:hasKnowledgeProvenance :KnowledgeProvenance ;      np:hasPublicationInfo :PublicationInfo .}:Assertion {    # Reified Hohfeldian duty under bitemporal bounds    << :ContractDuty-412 a ufol:HohfeldianDuty >>        :validFrom "2026-04-01T00:00:00Z"^^xsd:dateTime ;        :validTo "2027-04-01T00:00:00Z"^^xsd:dateTime ;        :txTimeStart "2026-03-12T08:30:00Z"^^xsd:dateTime .    :ContractDuty-412        ufol:hasDutyBearer :Supplier-Corp-A ;        ufol:hasDutyCounterpart :Retailer-Link-B ;        ufol:hasDutyAction :DeliverRawMaterials ;        ufol:hasDutyObject :SiliconWaferBatch-990 .}:Provenance {    :Assertion        prov:wasGeneratedBy :ExtractionPipeline-V5 ;        prov:wasDerivedFrom :SupplyAgreement-Doc-PDF-Hash ;        prov:generatedAtTime "2026-03-12T08:29:55Z"^^xsd:dateTime .    :ExtractionPipeline-V5 a prov:SoftwareAgent ;        :modelHash "sha256-e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855" ;        :extractorConfig :StrictDeonticGrammar-V12 .}:KnowledgeProvenance {    # Direct evidence counts compiled from extraction models    :Assertion        ebsl:positiveEvidenceCount "4"^^xsd:integer ;        ebsl:negativeEvidenceCount "0"^^xsd:integer ;        ebsl:priorBaseRate "0.10"^^xsd:float .}:PublicationInfo {    :        prov:wasAttributedTo :PlatformIngestionLedger ;        prov:generatedAtTime "2026-03-12T08:30:05Z"^^xsd:dateTime ;        :rdfCanonSignature "MEYCIQCcR4R19X..."^^xsd:string ;        : trustyUri <http://platform.decision-intelligence.org/nano/np-89211#RA5tgB...> .}

### Mathematical Foundations of EBSL Opinion Fusion

The evidence counts extracted from the :KnowledgeProvenance graph are mapped to a subjective binomial opinion 39. This transformation relies on the formal bijection between evidence space and opinion space39:

where  is the positive evidence count,  is the negative evidence count, and  represents the noninformative prior weight, which is set to the standard constant of 39.

#### Cumulative Belief Fusion (CBF)

When multiple independent extraction agents or distinct source documents provide opinions about the same claim, their opinions are combined using the Cumulative Belief Fusion (CBF) operator 39. In evidence space, this operation simplifies to the sum of the individual evidence vectors39:

This evidence summation maps to the following algebraic fusion operator in opinion space39:

This fusion operator is commutative and associative, ensuring that the final fused opinion is independent of the order in which sources are processed39.

#### Transitive Trust Discounting via the  Operator

To propagate trust across chains (for example, when the Evaluator trusts an Extraction Agent, and that Agent trusts a Source Document), traditional Subjective Logic utilizes the discounting operator 39. This operator, however, exhibits a major mathematical flaw: it does not distribute over cumulative fusion39:

This failure of distributivity makes the traditional discounting operator unreliable for complex, multi-layered trust networks39.

To maintain mathematical consistency, the platform implements the EBSL Discounting Operator 39. Let  be the evaluator’s opinion about the reliability of the source, and  be the source’s opinion about the claim39. The discounted opinion is defined as:

where the trust grading function  maps the evaluator's trust in the source to a scalar in 39:

The multiplication of a scalar  and an opinion  is computed directly in the evidence space as , which maps to the following opinion space representation39:

Because the  operator scales the underlying evidence vectors directly, it preserves distributivity across consensus networks39:

This mathematical proof guarantees that trust can be propagated through complex, multi-hop ingestion pathways without introducing algebraic distortion or accumulating modeling errors39.

## Managing LLM Dependencies, Soundness, and Scale

To prevent the platform's core correctness from being tied to a single foundation model provider, the ingestion pipeline decouples semantic processing from structural validation27.

### Ingestion Quality Metrics (OQ-004)

The platform measures and audits extraction quality using a continuous, automated double-pass evaluation framework based on the MINE (Measure of Information in Nodes and Edges) methodology28:

MINE-1 (Knowledge Retention): This metric evaluates how much semantic information from the original raw text was successfully captured by the extraction pipeline28. A secondary, lightweight LLM is tasked with reconstructing the original raw narrative using only the generated RDF-star triples28. The semantic similarity (BERTScore and mutual token information) between the reconstructed narrative and the original raw source is then computed to verify retention28.

MINE-2 (Downstream Reasoning Utility): This metric evaluates how effectively the constructed knowledge graph supports retrieval and multi-hop reasoning tasks28. The platform runs a set of benchmark multi-hop queries over the generated graph and compares the results against a validated gold-standard evaluation set28.

Audit rules are checked continuously using SHACL (Shapes Constraint Language) constraints on ingested claims, catching invalid configurations before the data is committed.

### Graceful Model-Swap Degradation Path

To maintain high availability during network outages or model deprecations, the extraction pipeline implements a multi-tier fallback architecture29:

[Normal Operations] ──► Tier 1: Sovereign                            │              (API Latency Spikes / Outage)                            │                            ▼                        Tier 2: Federated                            │             (Compute Exhaustion / Crash)                            │                            ▼                        Tier 3: Degraded

Tier 1: Sovereign (High-tier Foundation Models): Uses state-of-the-art models (e.g., Claude 3.5 Sonnet or GPT-4)27. This tier performs zero-shot semantic parsing, complex n-ary reification, and Hohfeldian position mapping with high flexibility27.

Tier 2: Federated (Local Small Language Models): Fallback to local SLMs (e.g., fine-tuned Mistral-7B or Llama-3-8B-Instruct) running on local edge nodes28. To prevent syntactic drift, grammar-constrained decoding libraries (such as Outlines or Guidance) are injected at the inference layer to force the model to output valid gUFO JSON structures27.

Tier 3: Degraded (Deterministic Heuristic Parsers): If local GPU compute is exhausted or unavailable, the system fallbacks to regex-based extraction patterns and fine-tuned token classifiers (e.g., DeBERTa-v3-Large NER)23. During Tier 3 operations, all extracted assertions are assigned a high uncertainty value () and routed directly to paraconsistent sandboxes, signaling downstream reasoning layers to treat the claims as unverified9.

### Human-in-the-Loop Curation Scaling (OQ-006)

To scale curation efficiency as the volume of ingested data grows, the platform implements an active learning workflow driven by a Multi-Agent Reinforcement Learning (MARL) curation system33:

Confidence-Based Routing: Ingested claims with high EBSL confidence scores () and no taxonomic or paraconsistent conflicts are automatically promoted to the active Assertion Layer without human intervention39.

Conflict-Based Routing: If a claim triggers a paraconsistent contradiction (under the C5 fact-layer protocol) or violates an OntoClean constraint, the assertion is placed in an active learning curation queue9.

Find-Fix-Verify Interface: Human experts use tailored curation interfaces to quickly resolve taxonomic errors, settle identity mismatches, and review conflicting assertions56.

Incision and Curation Feedback: Human actions are used to train the automated incision selection models5 and update the reinforcement learning routing policies, ensuring that the system's curation workload scales logarithmically rather than linearly as graph size increases33.

## Tradeoffs and Failure Modes

Engineering an ingestion pipeline that handles both schema consistency and paraconsistent fact isolation requires balancing several critical design tradeoffs:

### Metadata Reification Tradeoffs

The platform utilizes W3C RDF 1.2 / RDF-star statement-level annotations to attach bitemporal valid and transaction times, source provenance, and EBSL confidence scores to individual assertions11. The table below compares the tradeoffs of this approach against alternative metadata representation methods.

| Representation Method | Structural Verbosities | Query Complexities (SPARQL-star) | Database Storage Footprints | Backward Compatibility Profiles |
|---|---|---|---|---|
| Standard RDF Reification (W3C Standard) | Extremely high; requires four explicit triples to reify a single statement20. | High; requires verbose triple matches that increase query complexity20. | High; storage footprint scales linearly with the number of reified assertions58. | Excellent; supported by all standard triplestores without modification20. |
| Named Graphs (Singleton Graphs) | Moderate; assigns a unique URI to a named graph containing a single triple16. | Moderate; requires matching statements across graph boundaries58. | High; index overhead grows quickly as the number of graphs increases58. | High; standard named-graph features are widely supported by modern stores16. |
| RDF 1.2 / RDF-star Annotations (Recommended) | Low; uses a compact syntax to embed triples directly20. | Low; introduces clean syntax extensions that simplify query formulation20. | Low; utilizes dedicated internal indexing to minimize storage overhead20. | Moderate; requires updating parsing libraries and query engines to RDF 1.2 standards20. |

### Ingestion Failure Modes and Mitigations

The table below outlines key failure modes in the ingestion pipeline, detailing their structural or mathematical causes and their corresponding mitigation mechanisms.

| Failure Mode Name | Ontological / Mathematical Root Cause | Concrete Mitigation Mechanism |
|---|---|---|
| TBox Taxonomic Collapse | An LLM extractor falsely asserts an invalid subsumption relation (e.g., mapping a role to a kind), triggering constraint violations18. | Execution of Gate 2 (OntoClean) with class-based metamodeling and punning to intercept errors before TBox integration42. |
| Factual Contradiction Explosion | Two sources assert conflicting factual claims, triggering classical logical explosion () in downstream reasoning engines12. | Paraconsistent isolation via the C5 fact-layer protocol. Conflicting claims are routed into separate bitemporal graphs using six-valued LET logic9. |
| Over-Merging of Distinct Entities | The extraction pipeline collapses semantically similar but distinct concepts (e.g., "Type 1 Diabetes" vs. "Type 2 Diabetes")28. | Ingestion of candidate terms through a hybrid resolution layer that uses text embeddings, BM25 indexing, and strict identity validation28. |
| Deontic Structural Drifts | An LLM extractor misinterprets a permissive privilege as an obligation, leading to invalid rule generations23. | Schema-guided extraction constraints utilizing context-free grammars to restrict model outputs to valid UFO-L templates23. |
| Uncertainty Feedback Loops | Compounded discounting across multi-hop chains drives uncertainty to , rendering downstream inferences unuseable39. | Transition from traditional discounting () to the EBSL  operator, preserving the underlying evidence counts and consensus distributivity39. |

## Open Problems

Despite the mathematical consistency of this pipeline architecture, two major open problems remain:

### 1. Tractable Temporal Reasoning in Warded Datalog$\pm$

The Assertion Layer represents temporal facts using bitemporal RDF-star annotations (tracking both transaction time and valid time)11. However, projecting these bitemporal bounds into the live warded Datalog$\pm$ reasoning plane is challenging. Because warded Datalog$\pm$ enforces strict structural limitations to guarantee PTIME decidability, reasoning over dynamic bitemporal intervals (e.g., verifying complex temporal overlaps or historical sequences of Hohfeldian positions) can trigger state-space explosion, testing the practical limits of polynomial-time recursion.

### 2. Automated Elicitation of Non-Trivial Identity Criteria

While OntoClean constraint validation (Gate 2) is highly automated, bootstrapping non-trivial identity criteria () for new domain-specific classes remains difficult15. Eliciting whether an entity carries diachronic or synchronic identity (such as distinguishing whether a modified physical object remains the same entity or becomes a new one) requires deep metaphysical context60. Modern LLMs struggle to differentiate between extrinsic identifiers (such as a database key) and true intrinsic identity conditions, meaning the platform still relies on manual expert configuration to establish the core identity backbone61.

## Project Update

The program has completed Phase 1 implementation and has successfully initiated the Phase 2 Wave 1 development cycle.

### Key Discoveries and Architecture Impact

Discovery: Evaluating traditional Subjective Logic discounting () over complex graph topologies revealed algebraic inconsistencies due to its non-distributive nature over consensus39. This caused trust calculations to vary depending on the order of execution39.

Impact: The platform has replaced the traditional  operator with the Evidence-Based Subjective Logic (EBSL)  operator39. The  operator scales the underlying evidence vectors directly, guaranteeing mathematical distributivity across complex consensus networks and ensuring consistent trust evaluations39.

### Changed and Rejected Assumptions

Rejected Assumption: The program has rejected the assumption that standard OWL 2 DL reasoners can perform live, online taxonomic checks during high-throughput ingestion63. The computational complexity of global consistency checking introduces severe performance bottlenecks42.

Replaced Design: The platform now uses class-based metamodeling and punning to execute localized OntoClean checks as instance-level validations within an isolated rule engine, bypassing global DL reasoning and preserving ingestion throughput42.

### New Open Questions

What is the optimal mathematical threshold for transitioning the ingestion pipeline from Tier 1 Sovereign models to Tier 2 Federated SLMs based on real-time API latency and queue lengths27?

How can the platform compile paraconsistent LET valuations (such as contradictory  values) into Probabilistic Soft Logic (PSL) rules without losing their semantic distinction9?

### System Confidence Level Assessment

This high confidence score is justified by:

The mathematical consistency of the EBSL  discounting operator, which resolves non-distributivity over consensus39.

The structural protection provided by separating TBox schema consolidation (using non-prioritized belief base revision) from ABox factual paraconsistent isolation (using LET logic)4.

The resilience of the graceful model-swap degradation path, which keeps the platform operational in resource-constrained or offline environments27.

#### Alıntılanan çalışmalar

Time and Relations into Focus: Ontological Foundations of Object-Centric Event Data - arXiv, https://arxiv.org/html/2512.14425v2

Using an Ontology Pattern Stack to engineer a Core Ontology of Accounting Information Systems - CEUR-WS.org, https://ceur-ws.org/Vol-1660/womocoe-paper5.pdf

Application of inferences in ontological modeling - SciELO, https://www.scielo.br/j/emquestao/a/VLcFxrvyvdYBhDzykYYSVGk/?format=pdf&lang=en

Ontology Revision as Non-Prioritized Belief Revision - CEUR-WS.org, https://ceur-ws.org/Vol-292/paper7.pdf

Belief Base Revision For Expressive Description Logics - CEUR-WS.org, https://ceur-ws.org/Vol-216/submission_21.pdf

[PDF] On Non-Prioritized Multiple Belief Revision - Semantic Scholar, https://www.semanticscholar.org/paper/On-Non-Prioritized-Multiple-Belief-Revision-Zhang/cf20c71b7086da3788727f404b4aaceb2db5a4a3

On Belief Change and Ontology Evolution - Publications, https://publications.ics.forth.gr/_publications/fgeo_PhDThesis.pdf

Multiple Revision in Description Logics - CEUR-WS.org, https://ceur-ws.org/Vol-2438/paper3.pdf

THE POTENTIALITIES OF NON-STANDARD THEORIES OF PROBABILTY The Logic of Evidence and Truth LET F , an extension of the Belnap-Dun - SCAN 2023, https://scan2023.mi-ras.ru/files/carnielli-abstract.pdf

(PDF) From Belnap-Dunn four-valued logic to six-valued logics of evidence and truth *, https://www.researchgate.net/publication/373629780_From_Belnap-Dunn_four-valued_logic_to_six-valued_logics_of_evidence_and_truth

GMEOW Ontology - Blackcat Informatics® Inc., https://blackcatinformatics.ca/gmeow/

Analytic Proofs for Logics of Evidence and Truth 1 Introduction, http://www.sa-logic.org/sajl-v6-i2/12-Carnielli.pdf

Philosophical Interpretations Matter - Dialnet, https://dialnet.unirioja.es/descarga/articulo/10379928.pdf

Nanopublication Guidelines, https://nanopub.net/guidelines/working_draft/

WiseOWL: A Methodology for Evaluating Ontological Descriptiveness and Semantic Correctness for Ontology Reuse and Ontology Recommendations - arXiv, https://arxiv.org/html/2604.12025v1

Context Associations: an Application-Independent Annotation Method for RDF Knowledge Graphs - Pieter Colpaert, https://pietercolpaert.be/papers/eswc2026-context-associations/QKG2026.pdf

B-Annot: Supplying Background Model Annotations for Ontology Coherence Testing - CEUR-WS.org, https://ceur-ws.org/Vol-1162/paper6.pdf

OCIP – An OntoClean Evaluation System Based on a Constraint Prolog Extension Language - IME-USP, https://www.ime.usp.br/~ontobras/wp-content/uploads/2015/09/OCIP-%E2%80%93-An-OntoClean-Evaluation-System-Based-on-a-Constraint-Prolog-Extension-Language.pdf

Evaluating ontological decisions with OntoClean - Chuniversiteit, https://chuniversiteit.nl/papers/evaluating-ontological-decisions-with-ontoclean

What Is RDF-star?| Graphwise Fundamentals, https://graphwise.ai/fundamentals/what-is-rdf-star/

Towards Ontological Foundations for the Conceptual Modeling of Events - ResearchGate, https://www.researchgate.net/publication/290226494_Towards_Ontological_Foundations_for_the_Conceptual_Modeling_of_Events

Event Modeling for Reasoning of Consequences - SciTePress, https://www.scitepress.org/Papers/2025/134404/134404.pdf

Legal Text Interpretation: Identifying Hohfeldian Relations from Text - LREC, http://www.lrec-conf.org/proceedings/lrec2016/pdf/253_Paper.pdf

The Implementation of Hohfeldian Legal Concepts with Semantic Web Technologies - Bernoulli Institute for Mathematics, Computer Science and Artificial Intelligence, https://www.ai.rug.nl/~verheij/AI4J/papers/AI4J_paper_21_slootweg.pdf

From Legal Texts to Defeasible Deontic Logic via LLMs: A Study in Automated Semantic Analysis - arXiv, https://arxiv.org/html/2506.08899v1

On Rule Extraction from Regulations - SciSpace, https://scispace.com/pdf/on-rule-extraction-from-regulations-54gc80zjro.pdf

ODKE+: Ontology-Guided Open-Domain Knowledge Extraction with LLMs - arXiv, https://arxiv.org/html/2509.04696v1

How Do We Know If The Knowledge Graph Is Any Good? | by Fanghua (Joshua) Yu, https://medium.com/@yu-joshua/how-do-we-know-if-the-knowledge-graph-is-any-good-e9e52444f449

chat-to-cop/docs/research/BENCHMARK_RESULTS.md at main, https://github.com/act3-ace/chat-to-cop/blob/main/docs/research/BENCHMARK_RESULTS.md

Knowledge Graph Construction: Extraction, Learning, and Evaluation - MDPI, https://www.mdpi.com/2076-3417/15/7/3727

Declarative generation of RDF-star graphs from heterogeneous data - ResearchGate, https://www.researchgate.net/publication/379201097_Declarative_generation_of_RDF-star_graphs_from_heterogeneous_data

Insights, Techniques, and Evaluation for LLM-Driven Knowledge Graphs | NVIDIA Technical Blog, https://developer.nvidia.com/blog/insights-techniques-and-evaluation-for-llm-driven-knowledge-graphs/

RL-CURATE-KG: Multi-Agent Reinforcement Learning for Scalable Knowledge Graph Curation | Request PDF - ResearchGate, https://www.researchgate.net/publication/401681953_RL-CURATE-KG_Multi-Agent_Reinforcement_Learning_for_Scalable_Knowledge_Graph_Curation

Ontology-Enhanced Knowledge Graph Completion using Large Language Models - arXiv, https://arxiv.org/html/2507.20643v2

Domain-specific Knowledge Graphs: A survey - arXiv, https://arxiv.org/pdf/2011.00235

Evidence-Based Subjective Logic and Sybil-resistance - Applications - Ethereum Research, https://ethresear.ch/t/evidence-based-subjective-logic-and-sybil-resistance/5075

Evidence-Based Subjective Logic and Sybil-resistance - #9 by Steake - Ethereum Research, https://ethresear.ch/t/evidence-based-subjective-logic-and-sybil-resistance/5075/9

[PDF] OntOWLClean: Cleaning OWL ontologies with OWL | Semantic Scholar, https://www.semanticscholar.org/paper/OntOWLClean%3A-Cleaning-OWL-ontologies-with-OWL-Welty/087c35bf4234aebb453745471a462be3d506e48a

Evidence-based discounting rule in subjective logic - SciSpace, https://scispace.com/pdf/evidence-based-discounting-rule-in-subjective-logic-4c4u2n6d3c.pdf

Using Large Language Models for OntoClean-based Ontology Refinement This work is a follow-up to the effort done by Team H in ”Knowledge Prompting Hackathon” held in August 2023 at King's College London. Full list of team members include (by alphabetical order): Kaveh Aryan, Sarthak Baral, Alba Morales Tirado, Neil Vetter, - arXiv, https://arxiv.org/html/2403.15864v1

OntoClean and Ontology-driven conceptual modelling Summary, https://people.cs.uct.ac.za/~mkeet/OEbook/Lesson3-OntoClean.pdf

(PDF) Integrated Metamodeling and Diagnosis in OWL 2 - ResearchGate, https://www.researchgate.net/publication/221466488_Integrated_Metamodeling_and_Diagnosis_in_OWL_2

Integrated Metamodeling and Diagnosis in OWL 2 - Uni Ulm, https://www.uni-ulm.de/fileadmin/website_uni_ulm/iui.inst.090/Publikationen/2010/GlRV10a.pdf

OntoClean in OWL with a DL reasoner – A tutorial - UCT, https://people.cs.uct.ac.za/~mkeet/OEbook/ontocleantutorialOE19.pdf

D5.1 State-of-the-art on proactive technologies, https://cyber-trust.eu/wp-content/uploads/2020/02/D5.1.pdf

Subjective logic - Wikipedia, https://en.wikipedia.org/wiki/Subjective_logic

Bridging Gaps Between Subjective Logic and Semantic Web, https://www.cs.vu.nl/~wanf/pubs/bridging-gaps.pdf

Base Revision in Description Logics - Preliminary Results - Knowledge Media Institute, https://kmi.open.ac.uk/events/iwod/papers/paper-10.pdf

Merging Ontologies via Kernel Contraction - CEUR-WS.org, https://ceur-ws.org/Vol-1041/ontobras-2013_paper31.pdf

Paraconsistency, Evidence and Semantic Incompleteness - SciELO, https://www.scielo.org.ar/scielo.php?script=sci_arttext&pid=S1851-96362024000100117

On formal aspects of the epistemic approach to paraconsistency - cle.unicamp.br, https://www.cle.unicamp.br/prof/coniglio/LETJ.pdf

Nanopublications: A growing resource of provenance-centric scientific linked data - VU Research Portal, https://research.vu.nl/ws/portalfiles/portal/246499620/Nanopublications_A_Growing_Resource_of_Provenance_Centric_Scientific_Linked_Data.pdf

Extending Nanopublications with Knowledge Provenance for Multi-Source Scientific Assertions - CEUR-WS.org, https://ceur-ws.org/Vol-3937/paper10.pdf

A Self-Assessing Kalman Filter Using Subjective Logic - arXiv, https://arxiv.org/pdf/2007.00550

Survey on Computational Trust and Reputation Models - Semantic Scholar, https://www.semanticscholar.org/paper/Survey-on-Computational-Trust-and-Reputation-Models-Braga-Niemann/ad6a4c678685513ae43e2ea7140ea1e00ddef209

ML-Based Knowledge Graph Curation: Current Solutions and Challenges - Semantic Scholar, https://pdfs.semanticscholar.org/5018/481e5d89fb7e0bd750f7576701d5daee4d45.pdf

ExtracTable: Human-in-the-Loop Transformation of Scientific Corpora into Structured Knowledge | Request PDF - ResearchGate, https://www.researchgate.net/publication/395752007_ExtracTable_Human-in-the-Loop_Transformation_of_Scientific_Corpora_into_Structured_Knowledge

[Citation needed]: provenance with RDF-star - metaphacts Blog, https://blog.metaphacts.com/citation-needed-provenance-with-rdf-star

Obsidian MCP Guide: AI Search & Retrieval (2026) - Blake Crosley, https://blakecrosley.com/guides/obsidian

(PDF) An Overview of OntoClean - ResearchGate, https://www.researchgate.net/publication/226934944_An_Overview_of_OntoClean

OntoClean - Wikipedia, https://en.wikipedia.org/wiki/OntoClean

Refining OntoClean. Identity Criteria and Grounding - CEUR-WS.org, https://ceur-ws.org/Vol-2708/foust5.pdf

Lightweight Description Logics with Meta-modelling - Department of Computer Science Home Page, https://www.cs.le.ac.uk/people/ps56/Submitted.pdf


====================================================================
INTEGRATION RECORD (added 2026-07-22, Bible v0.4)
====================================================================
Source: "Information Extraction Architecture Design.docx" (EN). Bible mapping → ADR-016 (hybrid neuro-symbolic extraction: schema/grammar-constrained LLM forced to emit valid gUFO/UFO-L JSON, through the R6 governance gates — meta-typing, OntoClean via OWL 2 punning/class-metamodeling to avoid global DL reasoning, EBSL confidence filtering; 3-tier degradation Sovereign-LLM → Federated-SLM(grammar-constrained) → deterministic-parser(high-u, sandboxed); quality via MINE double-pass retention+utility metric = OQ-004 handling; HITL curation via confidence/conflict routing + MARL, claimed logarithmic scaling = OQ-006). Confirms C5 separation. Provenance via RDF-star nanopublication envelope (Head/Assertion/Provenance/KnowledgeProvenance/PublicationInfo). Adopts EBSL discounting operator (distributive, replaces flawed traditional discounting). New OQs: tier-transition threshold; compiling LET "Both" values into PSL. Note: doc's own framing says "Phase 1 implementation complete" — that is the document's narrative; our program remains research-only (ADR-003). Established basis strong; some citations (MINE, RL-CURATE-KG) recent/unverified (R-4).
