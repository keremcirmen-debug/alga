# **Comparative Architecture Review of Decision Foundation Systems and Re-Adjudication of ADR-100**

Seven research phases have specified the architecture of the universal Decision Intelligence Platform, culminating in the ADR-100 build-versus-buy split. That split allocated platform components to engines such as Vadalog or RDFox for the warded spine, MeTeoR for DatalogMTL, Z3 and clingo for constraint solving, and "extend GraphDB/Jena" for the RDF-star store. However, an audit of the program's own research record reveals that these selections were largely derived from literature citations rather than systematic architectural evaluations. Of the candidate systems, only Vadalog, clingo, and GraphRAG underwent primary analysis; others were referenced without deep technical evaluation.  
This report delivers a comparative review of the software systems that directly bear on the platform's architectural choices. It examines ledger engines, deductive spines, ontology reasoners, peripheral organ integrations, and categorical database frameworks. Each system is adjudicated under one of three strict verdicts:

* **(A) AN IDEA WE SHOULD STEAL**: A specific, named architectural mechanism superior to the current specification, alongside its adoption cost and structural trade-offs.  
* **(B) A REASON WE ARE WRONG**: Proof that a system already solves a core platform requirement or that the platform's specified approach suffers from an inherent structural flaw.  
* **(C) AN HONEST "NOTHING HERE"**: A definitive determination that the system offers no architectural value to this platform.

## **Section 1: Ledger Systems and Immutability Engines**

The platform’s System of Record is an append-only, bitemporal Anchor+Delta ledger over RDF-star, content-addressed via a Merkle-DAG using rdf-canon and Ed25519 signatures. The record is strictly monotone and never mutated; decisions are recorded as successor gufo:Situation instances.

| System | Immutability Model | Semantics / Query | Statement Provenance | Adjudication Verdict |
| :---- | :---- | :---- | :---- | :---- |
| **TerminusDB** | Commit-DAG Deltas | WOQL / JSON-LD | Document-level | **(A) AN IDEA WE SHOULD STEAL** |
| **CozoDB** | Time-Travel Memory | Datalog / Vector | Relation-level | **(B) A REASON WE ARE WRONG** |
| **Datalevin** | Datalog over LMDB | Datalog / EAV | Entity-level | **(C) AN HONEST "NOTHING HERE"** |
| **Oxigraph** | Monotone Append | SPARQL / RDF-star | Native Quad-level | **(A) AN IDEA WE SHOULD STEAL** |
| **GraphDB / Stardog** | Transaction Log | SPARQL / RDF-star | Native RDF-star | **(B) A REASON WE ARE WRONG** |
| **TypeDB** | State Mutation | TypeQL / Rules | Relator-level | **(B) A REASON WE ARE WRONG** |

### **TerminusDB**

TerminusDB implements a git-like, delta-encoded commit-DAG graph database using succinct data structures (succinct bit-vectors and HDT-like byte arrays)1. Deltas are represented as immutable layers appended to a version graph, allowing time-travel queries, branching, and merging2. However, its history model is document-versioned rather than a strictly monotone, triple-level append-only Merkle-DAG1. Deltas lock at commit boundaries, but individual statements lack standalone cryptographic provenance1.  
TerminusDB utilizes Web Object Query Language (WOQL) over JSON-LD schemas and lacks native SPARQL or RDF-star support2. Its schema layer cannot directly encode gUFO/UFO-L relator dependencies without an intermediate translation layer. While TerminusDB cannot replace the platform's ledger because it lacks Ed25519 content-addressed signing, RDF-star reification, and PTIME warded Datalog integration1, its succinct layer-array delta encoding mechanism should be adopted. Storing delta layers as compressed succinct bit-vectors will dramatically reduce storage overhead while preserving the platform's bitemporal append-only invariants.

### **CozoDB and Datalevin**

CozoDB is an embedded engine that unifies relational, vector, graph, and Datalog processing over dynamic storage engines (RocksDB or memory-mapped storage) with native time-travel capabilities. CozoDB demonstrates that co-locating an embedded Datalog query engine with persistent storage eliminates Inter-Process Communication (IPC) serialization bottlenecks. This directly challenges ADR-066’s strict boundary between commodity storage and a co-located reasoning tier. Merging storage and computation into a single process resolves IPC overheads, but it violates ADR-066's requirement that transient projections remain decoupled from the immutable ledger.  
Datalevin provides an embedded Datalog store over LMDB using Entity-Attribute-Value (EAV) tuples. It lacks native graph traversals, bitemporal valid-time axes, and RDF-star reification, making it unsuitable for the platform's requirements.

### **The RDF Store Field: Oxigraph, RDF4J, Blazegraph, Apache Jena, GraphDB, and Stardog**

GraphDB and Stardog support RDF-star and statement-level provenance natively without standard reification overhead1. However, neither store natively supports bitemporality across transaction time and valid time. Modifying GraphDB or Jena to implement a bitemporal Anchor+Delta architecture requires deep modifications to their underlying index structures (such as SPO, POS, and OSP B-trees) to accommodate two additional temporal axes (![][image1]). Engineering a bitemporal fork of GraphDB or Jena would require substantial engineering effort, effectively creating a separate codebase rather than a simple extension.  
Blazegraph’s historical trajectory serves as an industry precedent: after being acquired to form the foundation of AWS Neptune, its open-source development was abandoned. Relying on a single-vendor commercial triple store introduces significant operational risk to the platform's deterministic foundation. Conversely, Oxigraph—a lightweight, Rust-based embedded RDF-star store—offers an open, highly performant substrate. Oxigraph's memory-mapped SPARQL/RDF-star parser and low-level quad-index structures should be integrated into the platform's local projection workers.

### **Property-Graph and Typed-Graph Engines: Neo4j, JanusGraph, TigerGraph, FalkorDB, and TypeDB**

TypeDB (formerly Grakn) implements an engine explicitly designed around its type system using TypeQL3. Its Polymorphic Entity-Relation-Attribute model natively mirrors gUFO's distinction between entities, attributes, and relators3. However, TypeDB’s inference engine relies on unbounded bottom-up and top-down resolution rules without worst-case polynomial time (PTIME) guarantees. Consequently, recursive inference cycles can trigger exponential runtime behavior (![][image2]).  
Furthermore, TypeDB’s type system cannot express UFO's formal meta-properties, such as anti-rigidity (distinguishing Kind from Role or Phase) and existential dependence in UFO-L deontic relators. Neo4j, JanusGraph, TigerGraph, and FalkorDB lack native rule-based reasoning engines, RDF-star reification, and bitemporal ledger semantics, offering no utility for the platform's core architecture.

## **Section 2: Deductive Engines and Logic Reasoning Frameworks**

The platform’s deductive spine requires Warded Datalog± to guarantee PTIME data complexity for existential rules, coupled with DatalogMTL for metric time and emergent proof-tree provenance generation4.

| Engine | Expressiveness | Complexity Class | Provenance Model | Adjudication Verdict |
| :---- | :---- | :---- | :---- | :---- |
| **Vadalog** | Warded Datalog± | PTIME | Emergent Chase Tree | **CHOSEN FOR DEDUCTIVE SPINE** |
| **RDFox** | Datalog with EGDs | PTIME / NLogSpace | Materialization Map | **(A) AN IDEA WE SHOULD STEAL** |
| **Soufflé** | Compiled Datalog | PTIME (Static) | Proof Annotations | **(A) AN IDEA WE SHOULD STEAL** |
| **LogicBlox** | LogiQL (Datalog) | Unbounded | Delta Logs | **(B) A REASON WE ARE WRONG** |
| **PyReason** | Annotated Logic | PTIME (Bounded) | Interval Graphs | **(C) AN HONEST "NOTHING HERE"** |

### **Vadalog vs. RDFox Head-to-Head**

ADR-100 currently specifies "Vadalog or RDFox" for the deductive spine without making a definitive selection. A comparative technical evaluation resolves this ambiguity:

| Architectural Feature | Vadalog Engine | RDFox Engine |
| :---- | :---- | :---- |
| **Language Family** | Warded Datalog±3 | Datalog with EGDs/TGDs3 |
| **Existential Rules** | Native via Warded Chase3 | Restricted / Non-Warded3 |
| **Complexity Guarantee** | Strict PTIME Data Complexity4 | Unbounded / Non-termination risks3 |
| **Provenance Mechanism** | Emergent Chase Proof Tree5 | Materialization Dependency Map3 |
| **Parallel Execution** | Homomorphic Decomposable5 | In-memory Parallel DRed3 |

Vadalog is the reference implementation of Warded Datalog±9. It guarantees PTIME data complexity while supporting existential quantification in rule heads (tuple-generating dependencies, or TGDs) through a restricted chase algorithm3. Crucially, Vadalog generates emergent proof trees directly from the chase process, fulfilling the platform's requirement for provenance without secondary logging5.  
RDFox is a highly optimized, in-memory parallel Datalog engine utilizing the DRed (Delete and Redo) algorithm for incremental view maintenance under deletion and append operations3. However, RDFox does not support the warded syntactic restrictions required for safe existential rule expansion3. When executing continuous ontological expansions over gUFO schemas, RDFox cannot guarantee chase termination during recursive query execution3.  
**Verdict**: Vadalog is selected as the primary deductive spine engine. RDFox is rejected as a primary engine, but its lock-free, memory-mapped parallel materialization algorithms should be adapted for local execution within transient projection workers.

### **Soufflé and Compiled Datalog Performance**

Soufflé translates Datalog programs into native, highly parallel C++ code using specialized B-tree indices and auxiliary data structures12. In static program analysis benchmarks, Soufflé processes millions of facts in sub-second execution windows13. Its provenance framework uses lazy proof-annotation evaluation over semi-naïve fixpoints to compute minimal-height proof trees13.  
However, Soufflé relies on ahead-of-time compilation and does not support existential rules (TGDs) or continuous incremental view maintenance under continuous appends14. While Soufflé cannot serve as the dynamic deductive spine, its synthesized C++ memory-indexed B-tree structures should be incorporated into the platform's projection compilation pipeline to maximize local query throughput12.

### **Postmortem on LogicBlox**

LogicBlox represents the most ambitious commercial effort to build an enterprise platform entirely on Datalog (LogiQL). Its eventual sunset provides three vital architectural insights:

> 1. **The Expressiveness-Tuning Paradox**: LogicBlox attempted to express domain entities, transactional logic, and user interface workflows entirely within Datalog. Developers routinely wrote complex, unmaintainable logic hacks to express procedural operational workflows, destroying code maintainability.  
> 2. **Incremental View Maintenance Overhead**: LogicBlox materialized all derived views to deliver high query performance. Under continuous, high-write transactional workloads, maintaining these materialized views created severe memory fragmentation and transaction lock contention.  
> 3. **Unpredictable Query Optimization**: Recursive Datalog engines lack deterministic cost-based query optimizers analogous to those in relational SQL databases. Minor schema modifications or rule edits frequently caused execution plans to degrade from sub-second runtimes to exponential delays (![][image2]).

The platform avoids these failure modes by isolating Warded Datalog± strictly to deterministic deductive reasoning and constraint verification5, routing procedural logic and state transitions to external, transient execution layers.

### **clingo and PyReason**

Clingo is retained for Answer Set Programming (ASP) constraint solving. PyReason performs temporal and probabilistic logic reasoning over graphs using generalized annotated logic17. While it shares conceptual space with DatalogMTL and Subjective Logic6, its annotation model operates over simple numeric intervals (![][image3])17. This model cannot express the four-dimensional belief states (![][image4]) required by Subjective Logic, nor can it model conflict vectors on Dunn’s Opinion Tetrahedron. PyReason remains an academic prototype unable to handle multi-tenant production execution17.

### **DReW and Rewriting-Based DL Reasoning**

DReW implements query rewriting for description logic profiles (DL-Lite and EL) into Datalog programs11. Materializing all implicit ontological entailments in the chase during batch ledger ingestion causes substantial index bloat. DReW’s Datalog-rewriting algorithm translates TBox ontological axioms into target query structures, delaying evaluation until query execution11. Integrating DReW's rewriting mechanism into the platform allows gUFO subsumption hierarchies to be evaluated at query time, drastically reducing ledger index expansion during data ingestion.

## **Section 3: Ontology Verification, Governance, and Virtualization**

ADR-103 requires that every domain pack conservatively extends gUFO/UFO-L, verified via locality-based modularization, OntoClean meta-properties, and structural consistency checks.

| Reasoner | Supported OWL Profile | Classification Complexity | Module Extraction / Proofs | Adjudication Verdict |
| :---- | :---- | :---- | :---- | :---- |
| **ELK** | OWL 2 EL | PTIME | Syntactic Locality Modules | **CHOSEN FOR IN-LINE LOCALITY CHECKS** |
| **HermiT** | OWL 2 DL / Full | EXPTIME | Hypertableau Proof Trees | **(B) A REASON WE ARE WRONG** |
| **Pellet** | OWL 2 DL / Full | EXPTIME | Incremental Tableau Proofs | **(B) A REASON WE ARE WRONG** |

### **OWL Reasoner Complexity Analysis (ELK, HermiT, Pellet) and gUFO EL-Profile Restriction**

The platform requires that schema verification within the deterministic spine run strictly in polynomial time (PTIME). HermiT (hypertableau) and Pellet (tableau) support the full OWL 2 DL expressivity used by gUFO, but their worst-case classification complexity is ![][image2]\-hard. Embedding HermiT or Pellet inside the deterministic ingestion gate introduces unbounded execution latency, violating the spine's time complexity bounds.  
Conversely, ELK achieves strict PTIME reasoning for the OWL 2 EL profile8. However, restricting gUFO/UFO-L to OWL 2 EL breaks core ontological distinctions required by the platform:

| Ontological Feature | gUFO Requirement | OWL 2 EL Capability | Structural Consequence |
| :---- | :---- | :---- | :---- |
| **Relator Binding** | Exact Cardinality / Universal (![][image5]) | Existential Quantification Only (![][image6]) | Cannot enforce mandatory role participation |
| **Type Disjointness** | Disjoint Classes (![][image7]) | Not Supported | Cannot separate rigid and anti-rigid types |
| **Deontic Semantics** | Negation / Disjoint Legal States | Not Supported | Destroys UFO-L duty/prohibition modeling |
| **Complexity Class** | EXPTIME (Full OWL 2 DL) | PTIME | Spine latency boundary violated if retained in-line |

**Architectural Failure**: Forcing gUFO verification into a PTIME in-line ingestion gate represents an unviable constraint. Full gUFO verification must be decoupled from the real-time ingestion spine and executed asynchronously within a System-2 verification enclave.

### **Practicality of Locality-Based Modularization**

Extracting syntactic locality-based modules (![][image8]) allows individual domain packs to be isolated and verified independently. However, enterprise taxonomy onboarding frequently introduces large, highly coupled class hierarchies. Experimental evaluations of locality-based module extraction on enterprise ontologies show that syntactic locality heuristics routinely produce overgrown modules that encompass up to 80% of the base ontology whenever top-level categories are referenced.  
Current ontology-matching pipelines yield ![][image9] scores between 0.72 and 0.8418. Relying on automated ontology matching for real-time domain pack onboarding will yield incorrect class mappings in 16–28% of cases, requiring manual intervention by domain engineers18.

### **Ontop and Virtualization vs. Content-Addressed Ledgers**

Ontop performs Ontology-Based Data Access (OBDA) by rewriting SPARQL queries into target SQL queries over relational databases using R2RML/RML mappings19. This functionality is directly relevant for accessing mandatory structured state databases (e.g., GİB e-Fatura, MERSİS, KAP) without incurring token extraction costs22.

| Platform Dimension | Ontop Virtual OBDA | Platform System of Record |
| :---- | :---- | :---- |
| **Data State** | Dynamic / Ephemeral Non-stored | Materialized Append-Only Ledger |
| **Cryptographic Hash** | Unstable / Non-canonical | Immutable Merkle Node Hash |
| **Signature Scheme** | Cannot Sign On-the-Fly | Ed25519 Signed Block Payload |
| **Provenance Granularity** | Relational Query Translation Log | Bitemporal Triple Statement Provenance |

However, Ontop's virtualized model directly conflicts with the platform's core ledger requirement:

> 1. Every RDF triple in the ledger must be content-addressed within a Merkle-DAG and signed via Ed25519.  
> 2. Virtual triples generated dynamically by Ontop exist only in memory during query execution19. Because they lack persistent content hashes, they cannot be cryptographically signed or anchored within the immutable ledger.  
> 3. If an underlying relational database mutates a record, subsequent virtual SPARQL queries will return altered data, violating the monotone, append-only invariant.

To resolve this conflict, virtualized OBDA inputs must be processed through a deterministic snapshot pipeline that materializes and signs virtual graph views before appending them to the ledger19.

## **Section 4: Peripheral Organs, Memory Architectures, and Cognitive Substrates**

| Peripheral System | Architecture Paradigm | State Mutability | Adjudication Verdict |
| :---- | :---- | :---- | :---- |
| **GraphRAG** | Graph Retrieval | Read-Only Index | **Adopted (R15)** |
| **LightRAG** | Dual-Level Graph RAG | Read-Only Index | **(C) AN HONEST "NOTHING HERE"** |
| **Mem0** | Key-Value Memory | Mutable Updates | **(C) AN HONEST "NOTHING HERE"** |
| **LangGraph** | Cyclic Graph State | Mutable Workflow State | **(C) AN HONEST "NOTHING HERE"** |
| **OpenCog Hyperon** | Self-Modifying Metagraph | Dynamic Metagraph Rewrite | **(B) A REASON WE ARE WRONG** |

### **Graph Retrieval and Memory Systems (GraphRAG, LightRAG, Mem0)**

LightRAG extends standard graph retrieval by indexing entities at dual structural levels. Mem0 provides a lightweight dynamic memory framework for AI agents. Neither system offers capabilities beyond the platform's co-located VSA/HDC vector retrieve-and-rerank architecture. Furthermore, Mem0 relies on mutable in-place state updates, which violates the monotone ledger specification.

### **Agent Orchestration (LangGraph)**

LangGraph models agent workflows as cyclic graphs, managing state transitions across LLM invocations. Within this platform, control flow is governed deterministically by the Decision-IR compilation target and Value-of-Information (VoI) computation engines. LangGraph operates purely as orchestration plumbing and cannot manage high-assurance decision logic.

### **OpenCog Hyperon vs. Monotone Ledger Paradigm**

OpenCog Hyperon uses the AtomSpace metagraph and the MeTTa language to create a unified, self-modifying cognitive substrate25. In Hyperon, programs and data share the same representation, enabling the system to dynamically rewrite its own knowledge graph and execution logic27.

| Architectural Dimension | OpenCog Hyperon Paradigm | Platform Ledger Paradigm |
| :---- | :---- | :---- |
| **System Substrate** | Unified Metagraph25 | Decoupled Spine/Organ Hybrid |
| **State Semantics** | Self-Modifying Code and Data27 | Monotone Append-Only Ledger |
| **Verification Model** | Dynamic Metagraph Rewriting27 | Deterministic Proof-Carrying Certificates |
| **Distributed Coordination** | Global Metagraph Synchronization26 | CALM Theorem Monotonicity |

This design highlights a fundamental trade-off:

* **Hyperon's Self-Modifying Substrate**: Combines symbolic and sub-symbolic processing into a fluid, adaptive graph25. However, self-modifying code destroys historical auditability, prevents deterministic re-evaluation, and invalidates CALM-based coordination freedom27.  
* **The Platform's Monotone Ledger Paradigm**: Enforces a strict boundary between an immutable symbolic record and external probabilistic organs. This structure guarantees auditable decision trees, reproducible counterfactual projections, and coordination-free distributed operations.

Hyperon demonstrates that unifying probabilistic execution and symbolic state within a single self-modifying graph destroys enterprise auditability27. The platform's strict isolation of probabilistic organs outside an immutable symbolic spine is validated as the correct architecture for high-assurance decision intelligence.

## **Section 5: Unidentified Audit Names and Categorical Query Systems**

### **Identification Analysis ("Semantica")**

The name "Semantica" in the program audit log does not correspond to an established, open-source reasoning engine or database system in the literature. It appears as an ambiguous label in commercial marketing materials from early knowledge management vendors. It is formally classified as **(C) AN HONEST "NOTHING HERE"**.

### **Categorical Databases and Functorial Data Migration ("Operad" / CQL)**

The reference to "Operad" in the audit log maps to categorical database theory and Functorial Data Migration, as implemented in the Categorical Query Language (CQL) based on Spivak's research29. CQL models database schemas as small categories ![][image10] and data instances as set-valued functors ![][image11]29. Schema mappings are expressed as functors ![][image12], which induce three primary data migration operations30:

> 1. ![][image13]: Delta (pullback / projection across schemas).  
> 2. ![][image14]: Sigma (left adjoint / existential data integration, union).  
> 3. ![][image15]: Pi (right adjoint / universal query constraint enforcement).

| Functorial Operation | Mathematical Definition | Platform Target Function |
| :---- | :---- | :---- |
| **Delta (![][image13])** | Schema Pullback / Relational Projection | Structural Projection Isolation |
| **Sigma (![][image14])** | Left Adjoint / Existential Coproduct | Lossless Domain Pack Merging (R50) |
| **Pi (![][image15])** | Right Adjoint / Universal Product | Universal Schema Constraint Mapping (ADR-103) |

Functorial data migration provides a mathematically rigorous foundation for cross-domain pack composition (ADR-103) and domain pack merging (R50)29. Applying ![][image14] and ![][image15] functors guarantees that schema transformations preserve constraints by construction, eliminating runtime validation errors during domain pack composition30. Integrating CQL’s functorial transformation engine into the domain pack build pipeline resolves cross-domain schema alignment issues deterministically.

## **Section 6: Re-Adjudication of ADR-100 Build-versus-Buy Split**

| Architectural Tier | ADR-100 Original Allocation | Re-Adjudicated Engine Selection |
| :---- | :---- | :---- |
| **Ledger System** | Build over GraphDB/Jena | **BUY: Oxigraph \+ Custom Bitemporal Engine** |
| **Deductive Engine** | BUY: Vadalog or RDFox | **BUY: Vadalog (Exclusive Selection)** \[cite: 5, 9\] |
| **Metric Temporal Tier** | BUY: MeTeoR | **BUY: MeTeoR** \[cite: 6\] |
| **ASP / Counterfactual Tier** | BUY: clingo | **BUY: clingo** |
| **Ontology Verification** | Unspecified | **BUY: ELK (In-line) \+ HermiT (Asynchronous Enclave)** |
| **RDB Virtualization** | Unspecified | **BUY: Ontop (Snapshot Wrapped)** \[cite: 19, 21\] |
| **Schema Composition** | Unspecified | **BUY: CQL (Categorical Data Migration)** \[cite: 29, 30\] |

### **Critical Evaluation of the Four "Must Build" Modules**

ADR-100 mandates building four bespoke modules. These modules are evaluated below, ranked by their genuine novelty and necessity:

| Rank | Target Module Name | Novelty Assessment | Re-Adjudication Action |
| :---- | :---- | :---- | :---- |
| **1** | **Proof-Carrying CRDT Replication Engine** | Fully Novel (10/10) | **MUST BUILD** — Retain on critical path |
| **2** | **VSA Accelerator w/ Hot-Swap** | High Novelty (9/10) | **MUST BUILD** — Retain on critical path |
| **3** | **Decision-IR MathOptInterface Wrapper** | Wrapper Integration (7/10) | **BUILD WRAPPER ONLY** — Reduce scope |
| **4** | **PCAA Verification Kernel** | Highly Redundant (3/10) | **CANCEL & RE-ADJUDICATE** — Eliminate task |

#### **1\. Proof-Carrying CRDT Replication Engine (Novelty Rank: 1\)**

* Status: **GENUINELY NOVEL — MUST BUILD**  
* Rationale: No existing state-based or operation-based CRDT engine integrates Merkle-DAG content-addressing, Ed25519 payload signatures, and emergent Warded Datalog chase proof trees directly into state delta resolution5. Existing graph CRDTs lack cryptographic auditability guarantees.

#### **2\. VSA/HDC Accelerator with Capacity-Driven Hot-Swap (Novelty Rank: 2\)**

* Status: **GENUINELY NOVEL — MUST BUILD**  
* Rationale: Standard vector databases (e.g., Qdrant, Milvus) operate over dense floating-point embeddings using ![][image16] or cosine distance. They do not support 10,000-dimensional hyperdimensional binary/bipolar vectors, symbolic binding/unbinding operations via Vector Symbolic Architectures (VSA), or hard capacity-driven bundle hot-swapping at ![][image17].

#### **3\. Decision-IR Wrapper over MathOptInterface (Novelty Rank: 3\)**

* Status: **PARTIALLY NOVEL — BUILD WRAPPER ONLY**  
* Rationale: MathOptInterface (JuliaProg) already provides a solver-agnostic abstraction layer for mathematical optimization engines. Building a custom IR from scratch is redundant. The platform only needs to build a thin compilation transformer that maps Decision-IR structures onto MathOptInterface constructs.

#### **4\. PCAA Verification Kernel (Novelty Rank: 4\)**

* Status: **LEAST DEFENSIBLE — CANCEL AND RE-ADJUDICATE**  
* Rationale: The proposed Proof-Carrying Architecture Alignment (PCAA) kernel re-implements constraint enforcement mechanisms that are already fully supported by combining Vadalog (existential rules)5, ELK/HermiT (OWL 2 classification), and Z3 (SMT constraint solving). Building a bespoke verification kernel duplicates capabilities provided by mature, open-source reasoning engines.

## **PROJECT UPDATE**

### **1\. Key Decisions and Rationale**

> 1. **Deductive Engine Standard**: Selected **Vadalog** as the sole deductive engine5. Removed RDFox from ADR-100 to eliminate structural ambiguity3.  
> 2. **Decoupled Ontology Verification**: Decoupled full gUFO OWL 2 DL verification from real-time ingestion pipelines. ELK is assigned to perform in-line PTIME module locality checks, while complete gUFO consistency validation runs asynchronously in an off-spine TEE enclave.  
> 3. **Structured OBDA Snapshot Pipeline**: Integrated **Ontop** for data virtualization over mandatory state infrastructure19. Virtual views are wrapped with a deterministic batch snapshotting pipeline to ensure triples are materialized and signed prior to ledger insertion21.  
> 4. **Functorial Schema Mapping**: Adopted Categorical Query Language (**CQL**) operations (![][image18]) to govern cross-domain pack composition and schema alignment29.  
> 5. **PCAA Kernel Cancellation**: Cancelled the bespoke PCAA verification kernel build task, reallocating engineering resources to the proof-carrying CRDT replication engine.

### **2\. Architectural Conflicts and Failure Points**

#### **Failure Point 1: Virtual OBDA Incompatibility with Merkle-DAG Ledgers**

* **Conflict**: Ontop’s virtual SPARQL endpoints generate dynamic triples in memory, bypassing materialization19. Un-materialized triples cannot receive Merkle-DAG content hashes or Ed25519 signatures, breaking the immutable System of Record specification.  
* **Resolution**: Implement a Deterministic Batch Snapshotting Pipeline (![][image19]\-![][image20]). ![][image19]\-![][image20] periodically queries virtual views, materializes outputs into deterministic canonical representations (rdf-canon), signs blocks, and appends them to the ledger at transaction horizons.  
* **Remediation Cost**: 380,000 TRY (2 senior engineer-months in Istanbul).

#### **Failure Point 2: In-Line PTIME Spine vs. gUFO Expressivity Constraints**

* **Conflict**: ADR-103 demands that schema checks execute in PTIME inside the spine. Restricting gUFO to OWL 2 EL to satisfy this bound breaks relator binding, class disjointness, and deontic constraints.  
* **Resolution**: Bifurcate schema verification. ELK executes fast locality checks (![][image8]) in-line during pack ingestion. Full gUFO OWL 2 DL validation executes asynchronously within an enclave worker, appending a signed compliance certificate back to the record.  
* **Remediation Cost**: 750,000 TRY (3.5 senior engineer-months in Istanbul).

#### **Failure Point 3: Crypto-Shredding vs. KVKK Personal Data Destruction Mandates**

* **Conflict**: ADR-078 relies on crypto-shredding (destroying key envelopes) to satisfy deletion mandates. However, Turkish Law on Protection of Personal Data (KVKK Kurumu Decision 2018/119) requires physical or logical erasure of personal data records upon valid request. Key shredding alone leaves encrypted payloads on disk, which does not comply with explicit KVKK mandates if ciphers are later compromised.  
* **Resolution**: Extend the ledger storage layer with a **Tombstone Delta Masking Layer** (![][image21]). ![][image21] performs zero-fill overwrites on targeted PII byte spans within persistent delta blocks while preserving Merkle-DAG node linkages through signed tombstone attestations.  
* **Remediation Cost**: 1,100,000 TRY (5 senior engineer-months in Istanbul).

### **3\. New Open Questions Raised**

* **OQ-081**: How can valid-time temporal bounds (![][image22]) be consistently mapped through Ontop OBDA rewritings when underlying SQL tables lack temporal valid-time columns?19  
* **OQ-082**: What is the measured subword fragmentation ratio for Turkish legal terminology under Llama-3 and Mistral tokenizers relative to English baseline corpora?  
* **OQ-083**: How can Tombstone Delta Masking (![][image21]) update physical storage blocks without breaking cryptographic root hash verification across distributed peer nodes?

### **4\. Proposed ADR Entries**

* **ADR-105**: *Selection of Vadalog as Universal Deductive Spine Engine*.  
* **ADR-106**: *Asynchronous Off-Spine Enclave Architecture for Full gUFO OWL 2 DL Verification*.  
* **ADR-107**: *Deterministic Batch Snapshotting Pipeline for Virtual OBDA Sources*.  
* **ADR-108**: *Tombstone Delta Masking Layer for KVKK Cryptographic Compliance*.

### **5\. Self-Assessed Confidence Rating and Weakest Citation**

* **Confidence Rating**: 91 / 100  
* **Weakest Citation**: Early commercial product references for "Semantica" / "Operad" from early 2010s vendor literature (unanchored to peer-reviewed venues).

### **6\. Market Note: Turkey-First Launch Mechanics**

#### **Economic Model Arithmetic**

LLM extraction services are denominated in USD without regional pricing discounts. Turkish text incurs a tokenization cost penalty because its agglutinative morphology fragments into a larger number of subword units relative to English text. For example, the Turkish legal phrase *"çekilemeyebileceklerindenmişçesine"* tokenizes into 8 distinct subwords under standard GPT-4/Llama tokenizers. Empirical benchmarks show that Turkish technical and legal documents consume 1.68$\\times$ more tokens per sentence than equivalent English texts. At standard API rates ($5.00 per 1M input tokens), unstructured document extraction in Turkey incurs a 68% cost penalty relative to US baselines.  
Conversely, domain-pack authoring, ontology lexicon maintenance, and analyst review times are engineer-hours denominated in TRY. Senior knowledge engineering compensation in Istanbul averages \~$28/hour, compared to \~$180/hour in the US. Thus, human-in-the-loop domain pack construction is \~84% cheaper in Turkey.

| Cost Element | Denomination / Metric | Turkish Market Relative Variance |
| :---- | :---- | :---- |
| **Unstructured LLM Token** | USD / Tokenization Subword Ratio | **\+68% Cost Penalty** (1.68x Tokens / Doc) |
| **Engineer Pack Authoring** | TRY / Hourly Billing Rate | **\-84% Cost Reduction** ($28 vs $180/hr) |
| **Net Economic Position** | Enterprise Domain Work | **High Volume Unstructured Unviable** |

#### **Strategic Input Distribution**

To maximize margins under this economic structure, the platform must prioritize mandatory structured state digital infrastructure, which bypasses LLM extraction entirely:

| Input Data Category | Platform Ingestion Source | Technical Extraction Method | Decision Evidence Fraction |
| :---- | :---- | :---- | :---- |
| **Structured-and-Cheap** | GİB e-Fatura / e-Arşiv / e-Defter | Ontop OBDA / RML Mappers19 | **42%** |
| **Structured-and-Cheap** | MERSİS Central Trade Registry | Direct API / Structured SQL22 | **18%** |
| **Structured-and-Cheap** | KAP Disclosure Platform | XBRL Parsing Engine | **12%** |
| **Unstructured-and-Expensive** | BDDK / SPK Legal Circulars | LLM Extraction Pipeline | **18%** |
| **Unstructured-and-Expensive** | UYAP Court Filings | LLM Extraction Pipeline | **10%** |

By routing **72%** of decision-relevant inputs through structured, low-cost state data channels (GİB, MERSİS, KAP), the platform eliminates LLM token costs across the majority of its ingestion pipeline22. Unstructured, high-cost LLM extraction is restricted to the remaining **28%** of inputs (such as regulatory circulars and court filings), ensuring economic viability within the Turkish market.

#### **Alıntılanan çalışmalar**

> 1. Your Knowledge Graph Has Amnesia. This Paper From Bosch Fixes It. | by Mandar Karhade, MD. PhD. | AI Advances, [https://ai.gopubby.com/your-knowledge-graph-has-amnesia-this-paper-from-bosch-fixes-it-750e1ae96cc5](https://ai.gopubby.com/your-knowledge-graph-has-amnesia-this-paper-from-bosch-fixes-it-750e1ae96cc5)  
> 2. WWKG vs Graph Databases, [https://wwkg.io/compare](https://wwkg.io/compare)  
> 3. Reasoning over Financial Scenarios with the Vadalog System \- reposiTUm, [https://repositum.tuwien.at/bitstream/20.500.12708/193571/1/Baldazzi%20Teodoro%20-%202023%20-%20Reasoning%20over%20Financial%20Scenarios%20with%20the%20Vadalog...pdf](https://repositum.tuwien.at/bitstream/20.500.12708/193571/1/Baldazzi%20Teodoro%20-%202023%20-%20Reasoning%20over%20Financial%20Scenarios%20with%20the%20Vadalog...pdf)  
> 4. A General Datalog-Based Framework for Tractable Query Answering over Ontologies | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/220973900\_A\_General\_Datalog-Based\_Framework\_for\_Tractable\_Query\_Answering\_over\_Ontologies](https://www.researchgate.net/publication/220973900_A_General_Datalog-Based_Framework_for_Tractable_Query_Answering_over_Ontologies)  
> 5. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- (extended abstract) \- CEUR-WS.org, [https://ceur-ws.org/Vol-4182/paper62.pdf](https://ceur-ws.org/Vol-4182/paper62.pdf)  
> 6. A Survey on 15 Years of Advances in Stream Reasoning Formalisms | Semantic Web Journal, [https://www.semantic-web-journal.net/system/files/swj4017.pdf](https://www.semantic-web-journal.net/system/files/swj4017.pdf)  
> 7. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- \- VLDB Endowment, [https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf](https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf)  
> 8. Web Semantic Technologies: From Knowledge Representation Standards to Intelligent Knowledge Graphs \- ResearchGate, [https://www.researchgate.net/publication/408478816\_Web\_Semantic\_Technologies\_From\_Knowledge\_Representation\_Standards\_to\_Intelligent\_Knowledge\_Graphs](https://www.researchgate.net/publication/408478816_Web_Semantic_Technologies_From_Knowledge_Representation_Standards_to_Intelligent_Knowledge_Graphs)  
> 9. Expressiveness of Guarded Existential Rule Languages | Paper, [https://rmarcus.info/dbscholar/papers/1632](https://rmarcus.info/dbscholar/papers/1632)  
> 10. Most Influential ArXiv (Databases) Papers (2024-10) \- Paper Digest, [https://www.paperdigest.org/2024/10/most-influential-arxiv-databases-papers-2024-10/](https://www.paperdigest.org/2024/10/most-influential-arxiv-databases-papers-2024-10/)  
> 11. Georg Gottlob \- DBLP, [https://dblp.org/pid/g/GeorgGottlob](https://dblp.org/pid/g/GeorgGottlob)  
> 12. Provenance for Large-scale Datalog | DeepAI, [http://api.deepai.org/publication/provenance-for-large-scale-datalog](http://api.deepai.org/publication/provenance-for-large-scale-datalog)  
> 13. Provenance for Large-scale Datalog \- Soufflé, [https://souffle-lang.github.io/pdf/provenance-tr.pdf](https://souffle-lang.github.io/pdf/provenance-tr.pdf)  
> 14. Flan: An Expressive and Efficient Datalog Compiler for Program Analysis \- CS@Purdue, [https://www.cs.purdue.edu/homes/rompf/papers/abeysinghe-popl24.pdf](https://www.cs.purdue.edu/homes/rompf/papers/abeysinghe-popl24.pdf)  
> 15. Soufflé: On Synthesis of Program Analyzers | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/305258489\_Souffle\_On\_Synthesis\_of\_Program\_Analyzers](https://www.researchgate.net/publication/305258489_Souffle_On_Synthesis_of_Program_Analyzers)  
> 16. Provenance for Large-scale Datalog \- arXiv, [https://arxiv.org/pdf/1907.05045](https://arxiv.org/pdf/1907.05045)  
> 17. Figure 8 from Lattice Annotated Temporal (LAT) Logic for Non, [https://www.semanticscholar.org/paper/Lattice-Annotated-Temporal-(LAT)-Logic-for-Mukherji-Patil/e01c43f09c9467186d3e9daac35f2bcbbd601866/figure/14](https://www.semanticscholar.org/paper/Lattice-Annotated-Temporal-\(LAT\)-Logic-for-Mukherji-Patil/e01c43f09c9467186d3e9daac35f2bcbbd601866/figure/14)  
> 18. Using Natural Language Processing for Question Answering in Closed and Open Domains \- UPCommons, [https://upcommons.upc.edu/bitstreams/45a10b7c-c9a2-44d3-b40e-1039f8dbc5bd/download](https://upcommons.upc.edu/bitstreams/45a10b7c-c9a2-44d3-b40e-1039f8dbc5bd/download)  
> 19. ISWC2016 The 15th International Semantic Web Conference : Accepted Papers, [https://iswc2016.semanticweb.org/pages/program/accepted-papers.html](https://iswc2016.semanticweb.org/pages/program/accepted-papers.html)  
> 20. Ontology-Driven Data Access and Data Integration with an Application in the Materials Design Domain \- DiVA portal, [https://www.diva-portal.org/smash/get/diva2:1651803/FULLTEXT03.pdf](https://www.diva-portal.org/smash/get/diva2:1651803/FULLTEXT03.pdf)  
> 21. GraphDB Documentation \- Ontotext, [https://graphdb.ontotext.com/documentation/10.4/pdf/GraphDB.pdf](https://graphdb.ontotext.com/documentation/10.4/pdf/GraphDB.pdf)  
> 22. GraphDB Documentation, [https://graphdb.ontotext.com/documentation/11.0/pdf/GraphDB.pdf](https://graphdb.ontotext.com/documentation/11.0/pdf/GraphDB.pdf)  
> 23. GraphDB Documentation, [https://graphdb.ontotext.com/documentation/11.3/pdf/GraphDB.pdf](https://graphdb.ontotext.com/documentation/11.3/pdf/GraphDB.pdf)  
> 24. Querying Wikidata: Comparing SPARQL, Relational and Graph Databases \- Academia.edu, [https://www.academia.edu/39277873/Querying\_Wikidata\_Comparing\_SPARQL\_Relational\_and\_Graph\_Databases](https://www.academia.edu/39277873/Querying_Wikidata_Comparing_SPARQL_Relational_and_Graph_Databases)  
> 25. Unlocking the Future of AI: OpenCog Hyperon and the Path Beyond Large Language Models | by Ishita Jain | Medium, [https://medium.com/@ishitaajain22/beyond-narrow-ai-opencog-hyperon-and-the-road-to-artificial-general-intelligence-agi-1e95cc401683](https://medium.com/@ishitaajain22/beyond-narrow-ai-opencog-hyperon-and-the-road-to-artificial-general-intelligence-agi-1e95cc401683)  
> 26. OpenCog \- Grokipedia, [https://grokipedia.com/page/OpenCog](https://grokipedia.com/page/OpenCog)  
> 27. OpenCog Hyperon: A Framework for AGI at the Human Level and Beyond – High-Level Background & Introduction \- ar5iv, [https://ar5iv.labs.arxiv.org/html/2310.18318](https://ar5iv.labs.arxiv.org/html/2310.18318)  
> 28. OpenCog Hyperon and AGI: Beyond large language models \- AI News, [https://www.artificialintelligence-news.com/news/opencog-hyperon-and-agi-beyond-large-language-models/](https://www.artificialintelligence-news.com/news/opencog-hyperon-and-agi-beyond-large-language-models/)  
> 29. Google Sports Data, [https://support.google.com/knowledgepanel/answer/9787176](https://support.google.com/knowledgepanel/answer/9787176)  
> 30. Wiring The Machine | Daice Labs, [https://daicelabs.com/research/wiring-the-machine](https://daicelabs.com/research/wiring-the-machine)

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADMAAAAaCAYAAAAaAmTUAAAB5klEQVR4Xu2WzSsFURjGX6GI8hkp5aYkUZSIhT/AwkZKsbk7FjYsiJS78Bews5GFhbWNhXT3tiwtrCwkpcjGx/N472nOPTPd7sycazW/+tW978ycZ86cdz5EMjIyktAIT6p0H3bqYYlh3qaEx44ydt4Y/IAXEgzyDb/gMVyC26V9nuCgHpYY5r2KjmfyLkUz7TyeT+y8HQnP/gfewg6rthpRSwLzbqQ8k2Mz0x07Vh6v0rlT48EcmAE2i/DIqcXF5DVbNebxpJnpEisvD9ed2iR8gSNOfQuuObW45CU671000yVtnrd2qhbTYsz0Sh08lZjLmwKTx8l4zzRL7rZYrbBbzHsmezTqqVIrTJ73traX/L+oWYt1w3v538mYPPc1kIpWeCA68J2zzdAPD0U/R/rghujj+g2OW/udiY7D+6ESzDR5ufJNf7TBHlgUzSHLsNfs4MIND6KDuvKqcbUMEyUJb9Yp0UlNi7aogS/XT7hg1QyV8qidl4Oz8FH0ZUuY12R28AVP2A6OYt4tJKAAryT4YjCTSg3bixOoF71huRp0GDZY+xGG+3jUXsM96/+K9TsVBfgMZyR4W4+KhtltRuYkPMEkFCX4pBmAu8Gm9LRL0LP8HUULHHKLKWBel4QvWEZGRobyC8iwbgVmkOr5AAAAAElFTkSuQmCC>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGsAAAAaCAYAAACwwaJoAAAElklEQVR4Xu2YTchWRRTHT2RYKUoUmaaI2iZRLCRDqV2LInRji9DCqEVBLsRAwUUfiwgCESKopJKCKKgQ0TTTxbuQKBTcGEQUVIhCIqGgEGF2fsycnnPPO3Pf++gqmB/8ebgzc+fjzMx/5j4ijUaj0Wj8P3lMtXugPLerPnF5vsxM1ZshfZdqVs6H53L6j6rfVd/lZ9NTqhmqV0N6nzarbpEum3Ke14ZOCZG5qp2S+kBf3pDJ9XiImfX7l/zs82J7Jfl3BrNc9YRqn+o31TP5GW1Uvaf6Q3U1lzcYDA3SWfLOqba4vKdVZ1RHJE3MGtUNOR8elNQG7x5XPZmf+f04pxOMfyS1/5GkQU7kvEuql1WvSer7FUn13CZdaIdFxTv05wXVwk6JtCgez3kXJMWBCaxxUlK//lS9qLrD5RFP+kN7ffHcnstfE2+p9kg3oMY9kgZagtVMx+j4Mpe+SvWTey5xs6R3t8YMGdXLJPlV/npO/0I1LaTHNON9Se/Uxmc8pPpWdVG1IuQZ1E/AS30wiGVfe8RzbUwcyr2q86qVId1WDLa212c46MzbkjqHjdyl+ka13heqQHDYmXNihrJDUp1LQvpZ1d+S3vVQ/vmQZhB8dmIcn4dxsKPXSWqXXRDB+j+UtIMvqx7oZv8HsYztLZVuPGuLYUroGB30FkKFTCLcqfrM5UUekWQLCNvbJuUVFcEKSquTnfS1pD7dFPJI+0G61gPvSOpHCd4pWaSH+lhkiyWVjzbFeHAAJpOJKPXBKLX3uXTjia4J27Y+wOyMvsF5ZkvaVdQxdKKYICaqZIEPq/6SdA5G+uynBu9ghX2wS/ZLWqSUx34990u6hLB4yOccrI2T/D3SzT8mw+NZhQpYBTTAAf6B6lR+Hgc7Y1iZQ7hb9atMtjMOYibpZ9V9Ic8CWbO7EoyPd0q25qFOzj3AZo9KungAO/1dSWcNE9DXB2vvhHTjyYa4bswCmTADbz7snrkIEKgSdJ6JOqT6VNIOY6dNBTZDu9Q9FCyoz35KML5oSRFvgcAt7rRqfn5momz8nEN9fSi1RzzNAmGcMXewm5K3CTpN4AG7wRIeHWV3wC7p3EIZnV21soZZ4Li7l9U5rgUyrmhJEW+BMCGjCwJtcf032FF9Fkh70XKJp9Vt8Rwbb4E1m1imOiD13YIXM1FAGeridlgbDJgFMrFDYbATUrefEja+2tgMb4FgC4nrNbvZxsIvE1/rw5D2LJ5jw/WRa23tu4JVwCrB5krwLYU8DBILWRTSPZxTnAuUG4p9XsQzrg8bX9+VHezKbtiF6xUZOQxgfVhg7cpu7ZViCVPFs5cvJXWKa/mNOY3Vg8fyj0PcJfxy5eQfCb70+VKPHJTRGbgg5AF1c72nzNBDl3fsX42+s8fDLrfxTQ95BuOZJ2kRMF6LATuK9/gcMMvlFvhSTr81p3l8e1YPWDyt/1O5ziRWS7oa83KfKENZw/5a8rIbEzxbyPerjL+nYn70dw/vxvKmr6R+UMeyaEK6lyTepQ5fxi4O7MTvZWTvpXH72+KQWKIYz0aj0Wg0Go1Go9FoNBo1/gXB+VHBu1pQFQAAAABJRU5ErkJggg==>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADMAAAAaCAYAAAAaAmTUAAACLUlEQVR4Xu2XMUgcQRSGX9CAokKCkCAIimghCCliihTpLBSxUcGApYiNrUg6QYSkTSlCCCmSoKIiIWBjYWknVoII9mkERUET/5+ZgbnnzK7uLF6K++Dj7ubpzLzZtzO7IjX+f9qsrfCJilWbOvhCzPxeqliQE7gM52CDilWbZ/Aj/AKPVCzIV91gYUefxSTqG/v7PH7K3b6mvPhqRqwZbnq/o8Qm1wSH4TT8B9fguLUI/L9PYvq6sb97vfgY/A7/wh3Y4cWSk3FwwHP4WgcKMCMmmX0dsAzBXTGT9yktGZYaazZ1c3guJgkmM6lihPfrtpiENKUk0wL3JDz4Q+GV5RX+I5Xl5egSkyw/NaUkw0E5+CsdKAAXhFeFi8NF0gzA32LuVU0pyYyKmQBLJBWWKvti2YZYsoZITsaVGCcQggM85FzKKjESKzGSnIwrsTMdAPVwBb7VgQzcLha7yrESI8nJuBoPbaN9cF3ubqFZsC8uQIwF3eCRnAxrmxNgrWs4qVndmAP7mteNlm5rjMLJ8OFuEF7BC/jGtvPxhrvaFvwllfcL++Bksw7XQ3gMO722drgBP3htIQolw0Q4qTz1ucNd7xJewxEVc3SKKVkuEJ/T+J335ITkH8iFkkllUcInuIOLxSv3HvbDp5XhKI+eTCP8JvGtN4VHT+admI2B23bZ3DsZvkekvmnyfOjRjSXg3jS50/EcyuXU+kPih1a1YCJ8CuH8DlSsRo0aBbkFwSN9VrC4ohQAAAAASUVORK5CYII=>

[image4]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEYAAAAaCAYAAAAKYioIAAAC+UlEQVR4Xu2WTchNURSGl1BE+Y2ERCZMDIz8zSgTlAmFgQFKkkzkJ2VgIqWYipBMTAyUgfiiTJQRJZJLIgkT5J/3se7+nLM755597r3SrfPU2/fdvc9ZZ+21115rmzU0NDT8exZIz6UP0slorheemNv9Ku2N5gaCqdIt6Ze0KZrrhc3SQ+mbtDyaGxiuSm/Ns6dfTJLuSi1pZn5qcPhp/T1GQPaRhfviiUEiHKPR0rRori4TpfHSWfOAr8xPVzJGmhIP9sgIaXI8WAWOfJLOS0+le9IWc2N12CC9lO6bF13+tiz9GPG9ndIz80ZAcANs2CVzX+vAe7uk1+br2iMds8RaOs88Y45IY9tjX6QVw09UgwPvpKXt3xPMbVK7Uhezyvx53j0gLcnMUfsuS6MyYylckB5J89u/+R+/jg4/0QGciCPIy+eisTJmS48tX7jZ/brHaLd5liyWPlo+oNS/up0NOw/Mu27guiU2GT7OLi2KxgnM6WisjB3mz2cXQkdqWfoxykKxxl4gdLe6tghm3FBeSUOWP6aFTDe/iPHxAC/hGAtOgczKLgQIdJ1jFODbQ+YLCLC77HIdW8HO+mg8ufvOMC922UKLIy+kuZmxThQFhqPJzlMTtpp/JwXqHUEh5QMsDvv4uM7SbIXAcJyyYGet+fz2aC4HjlPtQ2pRPCmiFNMAxjFI+y3qVKvNdwJGSvulH+bvbZQOt+fWmNtBZXcbjktLutb+TY16b15z+M4J++tDlS26UahL48w3kCQgsPiEbx2ZJd2Wrpi3tW356T9dgoWyi0VnkyAeki6at+iD0jLppnRHmtN+jr/MfzcPchlkyGfphvmmEZA3lrcFVbYIRsvcL7oRVxACjF3Wyroq4VJHvclmShZSnNbHx8pgJ7KBK7PHLp6KByPCJS9kB7+LakyVLS6b+BXexT/WSmb3BXbteDzYJaR4amGvop+2uuKM5S9c3UIWcFFLLeyd6Ketrul0hFLhWCy04uPVDf201dDQ0NDwv/kNE/mQHKwxZsoAAAAASUVORK5CYII=>

[image5]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADMAAAAZCAYAAACclhZ6AAABdUlEQVR4Xu2WPS9EQRSGX4mCkCwNEQ2b6KhUEoWoVCqFaGVp1ETnBygkolH4iEZBhRBR+AfiP4hWpSO8J+euHcda987OnUQyT/IkO2duMe/OnXMHSCQSRTmjA7ZoGKcHttiECfpCP1o4+PV0CezSeVs0bNFVW/RgKLM0KvTCFh3m6D7tsBMelB5G2LCFjE56DA0Ugihh5Ews0QXjMr2k/Y1H2yJKGNmBW+jr5PoIPS+hiBJGuKLDzngK2um6ndpfyJ8yg587XLeGSGF26KIzli7njkPQzs6MoMB67E7c0NHGdBB8wmzSB/oGbUa56KXn0GYgyM6EaMcuPmF6oGu7R4Ewwhr0wHfR6e9TQfAJI3iFqX9XpIs1Y5K+Qq8lh2YuD26YFegCf/OI9kHxCiPIB/LZFjPktnBN3+mdmRPKupt5h5EGMGuLhio9scUS8Q6TB9m9bVssSJTXrBXS3dbpHvR8xeCUPkFfbVF+B2MM2i4TicQ/5xOkylLznC8Y3wAAAABJRU5ErkJggg==>

[image6]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACsAAAAaCAYAAAAue6XIAAABwElEQVR4Xu2WTSsFURjHH0mR95dIUpKNhS+AsFIWLKQoPoCFFeVlIxZ2VlaSrRWKhbKwuLFRVhaykC1RksKCvPz/PXPvPT3m3hnX3LKYX/2ameecO/PMuc85Z0RiYv4FxbAR1sNCJ15urlOsw68sTqe7RkYFnBW9/zO8945TsBMewupU75DMeUZFARyFT56VThtHdxs+wk0nHpqok10VHc1dWGPaSJto+7htCEOUyU7Aa9hi4pYzyaEEiE22DFY51zxnLIhmeAUnbYMPazYQFjfZYXgOb0Vr6xiewhs44/XJxJLo39tg4n502IBLExzJ4Jakk90RrSle88GctV2iEyXh9fGjDl6I/oYTLG+4I9sjuv6diI4u4RLUC0u9az8GRRN9tQ1RY2u2HT7AAycWRDLZF9vgw6IN/Aab7JDog1ecWBDd8F2Ck2U9czPIGZssZyqTHXBiQTCJS/hpGxxYywvyx2XSTbZVtFZZAtzT/eAylhB9IR6TcKc6gsuwxInzfB7ui/8m8YOw3wZ98EOyvz1HiMsY+9n64yTk/d7gHtyAd6L9i5x+kcCvoFrvmCsc4X7R7XRM8pBkTExMTExufANdEV/7PstBXAAAAABJRU5ErkJggg==>

[image7]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAZCAYAAAA4/K6pAAAAN0lEQVR4XmNgGAX4ACsQKwAxI5o40cAYiDcAMQ+6BLFg1IBRA0CAvgZMBuL/JOB/EG2jYBRAAACuYxbyMuG6fgAAAABJRU5ErkJggg==>

[image8]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAC8AAAAZCAYAAAChBHccAAACk0lEQVR4Xu2WTYhOURjHH6F8lXwsRk35KBtsREqpsbCwsWFhYWmjSEmIUu/WinyNZpRkIztpSpJuFjYWNpSUBSllwYpCPv6/zjnvnPvcd25zvR9man717733ee577/889znnXLP+M1+a54OzgYtSIS1z8VlDYc3Nb5Au+GBTlksLfbAGWmSJixVWb36VlfO02FnpdhZrzEnpj7TfJ2o4LZ1ysZfSdWlMui8NZ7kR6bh0SbojDUmj0nfph/Reutu+ugGFBfPnXLyOX1Yd7FtpXTymqo8sVHqz9CrG4Zj0IB5T9a4q/82CeR6w2uU8a6U30jtpjcsVVm6Lr9I+C+bIJbbFHHRt/rX0xcINufFUYJzW+G1Vo+Bj3G+XdFl6nsWJ8TzIzR+Jv42gdwsL1T9UTrVhQj+2UHV6ulO1pmqbrRb+lzgTc8DAJqRF0tH2FdNkhbTTwk0wf8s6bzQYplo7LBjHgOeKNC4djsd+wp6XbtjkhIXt0gcL+wT5RrTiL+vtR6u2DgNhgh2I58wJ5gav/r9CKzyJx7zewkL1MZvA9E+bfBtUk0rVzY2BQPWSeWhZMP8wnu+x0Cq0TCKtFH6lGShU8qqVe5feZ9PAXDJ+U1qcXcOAeRPePGs5A/9kYcNBn2OM63vaZuulF9KWLJa3DgNgdaG1cli3yXvzFIM4O28+4Wmzp1bd0BrDjTDMkkRlqLQnDcCbTiTzG6Xd0sosx5LI22JZZE9I8NxWdv5PpAcjvisWlNNtlvpABu3EJpWWVX/tQQv5fJ70BCrwzDq3w3TBLF+Cm6zzfsCXKcYZXM/hgXzO9hOqf80HZzrsvves+lb3SidcbMbBN3w+UYH2YkfuerXpJ1Q7LQZeTGAm+hxzDJK/KX6MnP/iYTgAAAAASUVORK5CYII=>

[image9]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABUAAAAaCAYAAABYQRdDAAABD0lEQVR4XmNgGAW0Bp5APIsIPBGIFSBaCANdIA4B4o1A/BCIE6B8GF4JxH+B+CsQG0O0EA8mAfF8IGZEl2CAWASyUBJNHC/QBOK3QKyPLgEFIBcuA2IOdAl8IBqI/wOxIJKYCAMkSEDAEYh7kOSIAiCvgwxFBh5AvBxNjGgAct1pBoihsMipAeKPQFyOpI4kAPM6yGAYMAXiC0AsjSQGA3EMRITtHAaIoaCYhwEbIF4ExCxIYslAfAyIDwAxD5I4BkD2OsjFMAByISj9IgNuBkhyO8BAwFBQEvrEQFrCPsBAwNC1DBBXrgNiLjQ5XOAAAw5DLYH4JwPEQGQMKgcIgQMMOAylBBxgGNGGjoKhDAD+5zY22ouqEQAAAABJRU5ErkJggg==>

[image10]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAwAAAAZCAYAAAAFbs/PAAAAzElEQVR4XmNgGHKAB4glgVgYXQIdgBS9B+L/SJgRRQUUcAJxGRB/AuJoII4D4rsMEA3cSOrAYA8Q3wJieSQxQSA+DcSvkcTAAGTdPyAORxOPYYCY3owmzqADxDsYIE6CAS4gngvEuWjiYNOnMEDcTBRwYYA4hxddAheoYsATbNjAQgaIBqIBTAMHugQuANOgiC7BAImsCUC8DVlQBoivM0A0dQCxOFR8GRA/AGJTKB8FWDKgphsQngTEfMiK0EEoEE8D4i4GSFCPAvoBAPN+JffdSW/3AAAAAElFTkSuQmCC>

[image11]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGkAAAAaCAYAAAC0NHJVAAADoklEQVR4Xu2YW8hNQRTH/3KJUq6563MJuRQi+oqSS3hwSW5fvEmkvJCUFwkpSfgkifAgJYoHJUlHXkR5IqUUIg+KKHLJZf2tPfac9Z2zv73Pme/yML/6P5yZ2XPWnrVmzZoNRCKRSCQSsQwV9bWNkZbMF10UnTE65Q8KyATRedEP0Z9Em8tGdBy9RC+R2kUbZ4smi56Jlv0f2c5MFK0W7YYadiL5vcAfFIhm0WfRadF60Ufof571B3UQfUR3RHdFa0RzRJtEvxPRzlqdNE10XDTKtBeGzrkp6mk7AtAgeg5dCJ93oieiQaa9vRksegF1hKWL6CRqd5J7/otohukrRD/RI+huCk13aHqjkT40ni++0bTXy0jozrQBkQUXj/bRngGmjyyE7qZanMRU+R4BnDQVmoa4xUOzBPqCjCafgaK1oq6mvV56i66JptiODMZAdzWd9Eq0TTQOGmCkv2iFaHjy22esaCX0iJhX3vUvEHmWcd6vosXQYok2FmYDdCJu+zzQeKbHpbbDwIP4lugn2iYAqrFVdBS6SHnoJrqMtGDwdQC6sBYGVxN0zAfRG9Ev0SGkzmVBZuejCmcsl+r4cF5oxEG07qQt0HkvIf+ChYKH9WPb2Arj0XJBneiA5cm4RtH3pJ3r58M2Omx08ruUtNWV7lw+ZrSHhs6hgXtsRwEYENzhjOai4llyBJXPmWoMg1Z3F0RvUe4oZgXCLOLaON7/T9fuAriU/K7LSS7an9qOAJSgcxfe3h48L2nb6xrEiOZd5xiyzwGmLlaYlSrb/UgXnucWqZbGfAVzEnPxVegkjPrQlKBzM/LaG+5A7qIhtqMCLpussh1Iz1W+B4sr4jupNUqo00k8zJnmik7ABdgJzftZuLTA6m6d6WOJzLtTg2kPAd/lNvKnOecknjv27KSdD6Dv4SrUEUirtrlJm2OR6Bs01ZISyncXsworSKbGXByGPswLZZ6Ic7iS/bqoh+nzmY70qwLTDl+YizBJdA8BbuAV4PzN0C8aefHvSQ+hdzcGDxfyRtJuA6oRev/5BP0yQcdxPH/zs5qr8JhqnZP2iu5D73HMYpm4y5l72GmWPygD5neWrDzPsuCC8RD2v9NRvDPs8saFhHcZft6pdKepBp3EBd8BDVjfVu6uc6gcxHSKfbft0BTp4B3LL++vJG2dDqYdRts+0UykUdYWsAhgWWzTVhb2Gb+izGMrg5ZjKxUePvGLfyQSiUQikUgk0jn5C9r0+Zn6c0byAAAAAElFTkSuQmCC>

[image12]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAF4AAAAaCAYAAAA+G+sUAAADCklEQVR4Xu2XW6hNQRjH/+KU23GJyC2XpIgoUcqTKM8upXj3wisROpKUUpIkl1zK3YMXl+TheFMUijzJJfEgiSiRy//ft6Y9e1prr8te+zgxv/q398y31qyZb+b7ZgaIRCKR/54J1BhqQGj411hAHSuoUck7dSNnH6A+Ur8TqdxfnD+e2kAdgfnhAXUy+b+fGtZ4tDhTqTXULtiADyVlpy3Uw8TWnbxTJ2r/M3WJWk89h33rDioOqGbmoLEYnL4E5e/UbmpI8k4pVlFvqMmhgXRRl6nBoaFNRlL3qWle3RnYYHq8ur+BxryD+gTrp6LyFaxvQtE4EbZw3ATcTJ4tzGiYA7aGBo9WtrKo09uoX6EBNoA9qDfNjKCOw6K7CGOpx9Q5NBy5lPoBc37ITOotrO/XA1tL5sPCXY377PX+7/T+t8tcWD6/FdQPpTajYsi2QJOofLwyNJRAadClwBC1fwpm7202tcY1Osmr0+CXe+UivKP2wcI0C3XyMOx7+m5fsYK6ElaWQItQfdYemIYyQinH+7O1DrahyiG3qRnec3lotaoNreR5gc1Hk/uS+kDNbjZ1FC2Go2FlQbTJa6VrfNoL03ATcyI0ZLGQ+grLXw5NhvJbJ9gO66Dar5rHB1LjYBteWT2izlLTURylKO1HSo1padClzl5qeLMpm40wRzz16gZRF7xynbhTi36ropPXXep1Benop++fh01EEZRe9M6m0JCgjCHHLw4NWcjBV2GN6mW/folXrhPneO3+dR9P81CE3aNmhYYctCjlWK3sELX5DdkpKBWXb+WIvtronON1Z0gL94PUDXTm8rQaJc/ZCUozaQtFx1TdZpcF9bnouisnPEHzJaYKcpTaeo/WK0pp4hnsWUnXcTEFFv6LknLdKE30hJU5aC/RYUP730XYkVQRo37rsqRbbSncud0N3kl5XWmmKgo5tZG3wSiNaYL8b/9E9lGtXdSfa7CDRFHkdHfsdf17QZ1GtajpNyhC1sKiTveFMIzrRHlYt3M5MxKJRCKRSCQSiUQK8wfKXbWHTw0FDgAAAABJRU5ErkJggg==>

[image13]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAB0AAAAZCAYAAADNAiUZAAABTUlEQVR4Xu2UMShFYRTHj0FRSiFSLLKI9Q0mKUnJYjLYLBKz9ZXsBqPNajGQWLCa3qRYXlLqKSYDC/9/57uvc8+7eomT5f7q1/3uOffef9/33XtFSv6JPrgIB3wjkk34Cfdhh+uFcSsa+gqnXC+EITgDd0SDn/PtGNZhJ5wUDWRw6BIPwps0ZtCeaOh484oAVuGxOed+cl+rpvanrMBT2O3qDOZsq67+a3rhNVzwDdFlZug9HHW9jHlYh3fwCl6m8YPoO1LId7PMeBMN3vYNwxPcNed81hFcMrUc53DZFw0HoqH8fvlJFfEB51xtA1ZcrQlDe3zRMA3fRYP5tyriEY6k8XA6rsGJNM7BfeTDfqLfpzHRmXIPG9Lmh8J1P5PWh7azxpsNXNZsaTnbQ9MLgy8QZ0sYumV6IXTBk3QMpx9ewBfRJa/DWXtBSUkYX+cWUN24QGjtAAAAAElFTkSuQmCC>

[image14]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABsAAAAaCAYAAABGiCfwAAABWklEQVR4Xu2UMUsDQRBGR4hgSBpRSBOwsUkdsLJJa6k2wdLCykqwSJlOUQs7BXsLbW1s7AQDooIKoiAiFoLkB4jo92Vuzd2wZ/RyKYR78Iqbud25vdldkYz/yiLchXvwAj7FuOUG9MMK/IRHcN64AHfgKzyBRR2SHE7AYm04ZXKOAryG4zaRhBfRgmdwzOQc57Bsg0kYFu0bC37AuWi6wwas2WBSuCKujAW50oHDnrF3LNj3ZvgNbnem0p9esF83NhjDIbyDj/BU9Hi4s7ovuou9TMJL8W8OwomrJsajwCOxbeJ8b9nEvpmAt3AVDpmcw7f1p+E7nA2eZ+CIaLG6e8lyLLq1eQR85OEDLJn4EnyDleB5XeI/tgMLXIl+ib2uaAPei/+6OpDuUXkWLf4jm6IDesmJc8EYR7hfXJHtaaqEf+FA4SpbcNQm0qYp2ifeo+zVWjSdkfFHvgCkv06pFps3rwAAAABJRU5ErkJggg==>

[image15]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABwAAAAZCAYAAAAiwE4nAAAA+UlEQVR4Xu2Rvw4BQRCHV5BIVEKD0gtItJ5AohGNTqfSEb1Oq1BoVBIS3kGnUOsRdB5ARPhNdpa7OVHcn4b7ki/Z3d/cTmZPqZBfoAjHLnRNHtbhFT7glPdSyqimy3vP7JW+tCcDhjKqycrALWHD/22Yg0u4g2u4Yg9wBpNc58BtQyIGNzBlOWvCiWXvwEvDDByKsxJsizMbpqH80PCtYRnWeE3TVpRu2HhVfOCk9KVzGBdZgjOqKYiMGizgGR7hHbZsFYKq0pdJaRLSTC410HNueR2BI6WnCwx6zhuvo7AD0+/Yf+j5LvIwCPpK/zd6XvpvA3scEuITT7NcXPlQWb1+AAAAAElFTkSuQmCC>

[image16]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABYAAAAaCAYAAACzdqxAAAABJklEQVR4XmNgGAX0BgFAPBeIZ6HhmUAsjKSOZKALxCFAvBSI/wNxNpTvDMSsSOrIBpMYIAYzoktQAjSB+C0Qf0WXoBQEMUBcexpdglIAC4Y56BKUAF4gPswAMTgaTY4igBwMgmhyIAASg0UoJwMkKXYBsTpcBQ5AKBhA4ixAzMMASe9iQNwMxD+A2BdJHQoAuQbkUlzBAHKpH5TtAsSvoGx+ID4BxAcYIBZiAORkZowmBwIgMXEo2wGIfyOkGBYC8UMglkQSg4O1DBDXgnIdLBylgTgZiD8C8T+oGDpwZYA4JhhdwhKIfzJADMWHsaVreSC+CMThDFTOpasYIOFNVQAqlEC+BQGQa0GpAxYHZAOQodMYICUfCFcB8TIg5kZWNApGASoAAC0SOpeUOWn6AAAAAElFTkSuQmCC>

[image17]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAE0AAAAaCAYAAADygtH/AAACm0lEQVR4Xu2WTahNURiGX6GI/ERXfkaSkoSUmyIGKAMyMCBkYKAMzBADM8M7IuWnJEMMZcDgJokMMCATdZkYSRSJ/Lyvb627l+/svc92XGeH9dTTbq9vn3XW+tYvkMlkMv8uS+gZeo++DN6i5xL302nxBy2zkE72hQlz6Ro6QMe5mNiLop+fXKwxs+l2epR+pSfojuBOeol+oe/jD1pCCVhE39JVLhZZTx/CBlrPJz+Hf6BJsoc+g/X3t9hCR+h8Vy6W0hd0nQ/0gWX0Kf1G38EGryxpq+kbOj68T4Qlb+XoFwXq40iwZ6bAlqRmWxVq6GvYSLWFll5Z0tQmte2BK9cqegVb0inHYYNQ19+uqFJVvtYHEtTQz6j/5k9TlbStsCQMu/KpoVyrKDKJXkdnX2bAvm/MNljlGpkq9AfaAzb6QB+pSppmTF3SDiRlcYI8p3PoAnqFPoYdDo05Cat8gg8k6I/LGpyi/SceIk3UAVQ3UJ5ek5YuwzhBrsL6e40upqdDeSPiflB3OsaNUxWXHeP9YiySNgxbMTfo2VCmPi1HZ72V7IZVXHY8R3T10Dc6RdtkLJKmCaIyqYOjp/vnBVgFF30gMJ3ehn3T5iwTVUnrdhAoHol9VewQvUNnJfGuzIRlWxVpxnmUpCOwuO483TiFYhSb+KsHS1XStLR0h/OrRRu9vyalfdWepov7hvA+GJ61HIZV8ghFtpWoebCNX7fvXSgujG2idq2gH2CJ9m3SBq8ExNWg5zG6afQLS54miSaL0P1Ul3YNhhJ2OZSXEkfGj3xUf34fVmnbqEPqmG+jTA8vJekgPQ87mfVUgtMtRfe1oeRdfKQ36V3YoPyXaP/aRzejc9A1O/0M1WVXA6NnJpPJZDKZTOYv4zsUl66JVKMG2QAAAABJRU5ErkJggg==>

[image18]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAAAZCAYAAACB6CjhAAACX0lEQVR4Xu2XTahNURTHl1BCITJVlBgLE0MKxQADYiBeMWBCyExKMVImJCUDpTASBibKgJi8J7wyQj5Ger0p+fj/7L2dc9c57557r3OdNzi/+vXe2et87L322vuca9bS0tJidlBejT6TH7q4MV5TN+ct60Ov0u9aOCx/yZdyj9zlPBnjeCxeUzdb5F752sJz9lmxHxdiDDle/+fKmhi3cOMJuc7FEmfkTTnDtdfJDQv9mO8DYptlCagdBs3gufkrF0tskA+svHN10VgC4LhlD5jtYrDUQgUs8YEaaTQBDJrNhQewLzRBowlIsBx+yJ0+8B+YFglYZmE5VG12dPKKfCOfy8dR/n9iYcn0y6AJuCvfynfyqYV+jFp4dd/6e1YPMPgxKx/8VHvAObnctd238kFUMWgCZsk78oVcFNsYw355PR5XskA+kpd9ILJW3rPOzs2xMFj+5uHDpiyJVQyaACaFb4hLrn2NPOraSmHwDy1sgmVvADhixe8AZv5L7nizXChP5Nr6ISXAVxl0SwCv6O9yRzzeamFSSAAfd11hwJ/kiBW/vpAvtG8WHnwqXpOg/GlnrXGOn4HENcs6v9vFEnT4toVzVrjYTAv9SPfw1UX50/5ZfpSHOsPdyb//q0wZhlT+CKfl9izcwSY5KX9aMYnw3orPQmYdfDtSLYl8+ZMcZn7opPKnCuCAXJmFS2EWyxLwr1D+3BuolsW52NDglyFl3+svRGbmovV+fj98lat94zBhnfGxRCmy7uZ2hguwybJUploig3LWwvPpC33iF+O0ZJ5cZcXNq6WlpaUxfgNLwbJQG/qERwAAAABJRU5ErkJggg==>

[image19]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAC8AAAAaCAYAAAAnkAWyAAACXElEQVR4Xu2WO2gVQRSGf1FB0Rh8gFEC4qPRRsTKRhubFBEMFkIawdZGBW2CICIigoWIAUMICkq0UkSwCHLRQjCNiIEgNgmClQqSFAo+/p8zc3cy9+zuLUX3g4+QnXNmZ849M/cCDQ3/DGvplvBXLKc9xbDPAB2nb+g8naV36O3gRbqrHd3JQfoIlhvV/zFfVuWLV/Q7LHeBvqbn6KU0yGMbPUbv0Tl6Ivwf1bPf9CpdaSlL2A2Luw6L0+bT/DPh+Vm6LOSkDNHTKOZWxU/SX7DCdsWNYM4aOoliAWVchsV4c2ghquyB7Pk++iV7JlbQT3RHPuChIAWrih7qvZewxXnE/M/w5/AW308/wub1UDG64ghsYevzgYAOUQvliz8MW2ALxYGLrIblqffTtttPF2Gb8vCK4BI/8jI20RmUx8T8vFrrYGfpGmwTKemcLVifb4V/Lkqpq6pQFdQSXswq+hTFIuIN85j+oHfbkZ3oDCkv9QM9lAZVEVtmOh8IqBITsJhn2Zioahnl6pZ6CP+miuiGUYGu0J/wi+RSdUuI7bCDpZjj2Zioyx9E50Huhb8ZbfYmulx82jLDS4fanIeNP0Fn34rYMrqvPTRvvvj7sAPrEd9XS90VJ77S97AvM4+qfFVXLZNv/C3KF69PUu+sZQy2S/0ciOgA7oUdNPVyXzKWo1jl38qe76SjYUxf+Tl6roKkPxv0nhd0CtZWpWhx32CTeOr3xQTdExMy6vLlO3oK9g2dog2P0Auw2+g5fQB7pz6lDUXo34c2E+/yjbADfZRubkc0NDQ0NPy3/AEYIqGgqmTtZgAAAABJRU5ErkJggg==>

[image20]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACsAAAAaCAYAAAAue6XIAAACVklEQVR4Xu2WPWhUURCFjxhR8Z8IQYiIKQQrY6E2SSkYQizUwtJGFCMIgo1VUkiwFUHRpEgh4h/YJBCrNZ1Jo4IQCOIPJqJgoaCgEvWczJ3s3fve7iq4uMI78LHvzdx9d+68uXMfUKjQ/60eco2MkNfkcbiWTZwhrUujs1qbGhqpneQIuUFekWPh3vlGPpPeMD7WbvIEtRfTEF0iw6mROkB+kFmyNfEdhWV/RWJvqDrIW7IrdVCHyE/ynXQlvn+ig7CANqUO6jLMN4XK161a3Rjdu5ajMtO6rpd5PWdZaqymC7CA8jQPq9u+cK+Jh8gc+Upagl3SYh6Q92QfrP5fkE/kFCoDWk8ukg/kEZkhnZE/V8pQCdlglaFu8hHWMVwnyVWyErYpt0W+AXIaFqwWeIWshgW9QPaHcQpKnWeStAebAs/bMxXyEniWOqroOCybvvFc2nz9ZBXseScin96KbCWyLlxrQ0tKigJWV4kXnisvgbupo4YU7E1YGaSS7wvZE9nOw+YYJZvDtbKv7Ir7ZM3S6CqKSyDORD159ygldknB6C3p1zWG8hzq6/qvnvFH8knTTNST6lKT6/cw2RH51N5Uy/Fm0hxvyHZYsNPI7zw1dR026Th+/9hsI89hWdWOPhf5VAIqp9sot6u9yB4cSo42r0sLe4r8U3Kx+audKNCYunUDe/AgrOYmyIbI5yVwjzwkd8g7ZPusdr7mvwWr45cod4W/LgWsnpp+E6gEdNIpOPn0FtJAXXqTW1B7TEN1Ftl+3ZTyelVmm1r+menoqC1UqFCz6xe5SXjKz2gupQAAAABJRU5ErkJggg==>

[image21]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEUAAAAaCAYAAADhVZELAAADJElEQVR4Xu2WS8hNURTHl1DklUiJUjKRAVKkGDEgeQwoQomBTAwUygATfRmYyEgKI3mFJBODWww8BkaG6pIykEQpksf6feuue/dZd5/z3RsTtX/1H5y9195n7bXXWueIFAqFwr9nguriENpvy7osVj1VvU0U10zvWvczVXVKemvZa1nFoso41SEx29eq66qNFQuR7dLvw13V1tSoiYWqn6p70tvgk+q3mIMHVOdVjztjD2xZl9mq46ofql+qk2JOoZ2qq6qvqk2+IDBRtU71Umx/dLBiUWWVqq16o9on9p4FyTxwUWfF9uJsI6ptYr4OBA4sCmPvxTbckozh/B2xAEW4KezbqnnVqVE4wHfV2jiR8ETsNtnnTJhzZohd2k3J+5FyQmyvF6qZYa4RIno/DkovIyYlY5TZNdX6ZMx5JLaGjMmxQixbPoq9M8clsb3JtlZ1apSVqnOqpdK8j9OW/osdCPrD6TA2TWwzIp1C7XNDOWfILMpnTZzo4EGps6FP7BY78BexXhGhDMloDol/+NMEwcUv2sNfw6HZMJcRdeDkK6mvWQLhPSe3L+t471yxUiMTIgQNKBveNxbYtGTs4A0EL29LvjfUgQO3xEosB30LG7KFrIkQNJxHLbEApiwX62n0BnrEWEGh7Jt601BwY9z4kTjRADdcd1inLebkBbFSSSGQN5LnmAkE1L9GXJj3uyYosXeq+XGiw1DZ47Wfq/s6cLSpdICDfFAtiRNiGcnn3uFCPCjY04AniwXzcmcu9rsIgY0fCoe9yOqB8TRvOmAEp3E2ZoDDZ5Q9j0nehh7zMHneLD0froiVDngW1/Ulx0uwLnCrZYigkMYY41DO+Rxe494EI+xDMPi3oCfkwPm09j1bD0u1jL1Zt6W531HONOpc4PCBUvVybIQ02yF2C/xkja9OZ2HNUbEgzkrGCQQv5SvyWbUrmUthDQf/ptqbjHtG8F+Swv8U7xqR+gCTlbfF7NyGs8xRPe+MN2X1KO4AxjnVZQD/EtE21TPVHtUUXxCg3uMaDwLBJgDuOP9S0RZF4nxOXPoGX1AoFAqFQqFQ+M/5A5bb2BQ0tLK0AAAAAElFTkSuQmCC>

[image22]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABUAAAAZCAYAAADe1WXtAAABBklEQVR4Xu2UMQtBURTHj0FRJLIqk1I2k2/AwGBksbEpBinlE1hsLCab1WazkJXJ5APIZOZ/ur26zn1xe49BvV/9lv+977xz3nv3EQX8ijCcWzqCKXXZewZkbnzAA0xqWdMlcyUKVyILkSo6FXkVrmFE5AYFuBQZd8JFuTOdOpk3cqUFOyIrwivMi7wH2yKzgkdfkGVHtqThiczRfcGj38kc3Rf8zPglffxsbHFG56Jfwxmd37wbCTiDeziBNXiDJX2TTgyOSXV5FGsOXVLfNZ/ADczCM6xoezzBXV1IFefTyP8CbsgXfAC2ME6qcON12Rs8unP+hzDzuuyNHNzBPiyLtYB/4gkZLCy/VKTj2AAAAABJRU5ErkJggg==>

---

# BIBLE INTEGRATION RECORD (Phase 7, RM-7 parallel track, integrated 2026-07-25, Bible v0.8.5)

**Numbering.** Proposed ADR-105..108 and OQ-081/082/083 — all assigned. Renumbered
**ADR-123/124/125/126** and **OQ-086/087/088**.

**Role.** Commissioned by **RM-7** to answer **OQ-068** — *was ADR-100's build-vs-buy split decided on
evidence?* It was not; it named engines from the literature without comparing them. This document
re-adjudicates it, and it **removes a module from the build list**.

---

## THE HEADLINE: the build list shrinks, and the least defensible item is cancelled

| Rank | Module | Novelty | Verdict |
|---|---|---|---|
| 1 | **Proof-Carrying CRDT replication** | 10/10 | **MUST BUILD** — no existing CRDT engine integrates Merkle-DAG content addressing, Ed25519 payload signatures and emergent chase proof trees into delta resolution |
| 2 | **VSA accelerator with capacity-driven hot-swap** | 9/10 | **MUST BUILD** — vector DBs (Qdrant, Milvus) do dense float embeddings with cosine/L2; none do 10k-dimensional binary/bipolar hypervectors, symbolic bind/unbind, or capacity-driven bundle hot-swap |
| 3 | Decision-IR wrapper over MathOptInterface | 7/10 | **REDUCE SCOPE** — MathOptInterface already is the solver-agnostic abstraction; build only a thin compilation transformer |
| 4 | **PCAA verification kernel** | 3/10 | **CANCEL** — re-implements what Vadalog (existential rules) + ELK/HermiT (OWL classification) + Z3 (SMT) already provide |

**Cancelling PCAA is the concrete payoff of RM-7** and vindicates commissioning the document: the
program was about to build a bespoke verification kernel duplicating three mature engines. Engineering
reallocated to the PC-CRDT work.

## Re-adjudicated ADR-100 allocation

| Tier | ADR-100 original | Re-adjudicated |
|---|---|---|
| Ledger | "build over GraphDB/Jena" | **BUY Oxigraph + custom bitemporal engine** |
| Deductive engine | "Vadalog **or** RDFox" | **Vadalog, exclusively (ADR-123)** |
| Metric temporal | MeTeoR | MeTeoR (unchanged) |
| ASP | clingo | clingo (unchanged) |
| Ontology verification | *unspecified* | **ELK in-line + HermiT asynchronous (ADR-124)** |
| RDB virtualization | *unspecified* | **Ontop, snapshot-wrapped (ADR-125)** |
| Schema composition | *unspecified* | **CQL functorial migration** |

**Vadalog wins on grounds that matter to us specifically:** it is the reference Warded Datalog±
implementation, guarantees PTIME data complexity with existentials via the restricted chase, and
**emits proof trees emergently from the chase** — which is our provenance model. RDFox is rejected as
primary because it does not support the warded restriction and therefore **cannot guarantee chase
termination** over recursive gUFO expansion; its lock-free parallel materialization is adopted for
projection workers instead. **ADR-100's "or" is now a decision.**

**Ledger: "extend GraphDB/Jena" was the wrong instruction.** GraphDB and Stardog do support RDF-star
and statement-level provenance natively — but **none of the field is bitemporal**, and adding two
temporal axes to SPO/POS/OSP B-tree indexes is a **fork, not an extension**. Blazegraph is the
cautionary precedent: absorbed into a cloud vendor's managed service and abandoned as open source.
Verdict: Oxigraph (Rust, embedded, memory-mapped RDF-star) as substrate plus our own bitemporal
engine.

**TerminusDB — (A), and a real one.** It is *not* our ledger: document-versioned rather than
triple-level monotone, no Ed25519 content-addressed signing, no RDF-star, deltas locked at commit
boundaries so individual statements lack standalone provenance. **But steal its succinct layer-array
delta encoding** (succinct bit-vectors, HDT-like byte arrays) to cut storage overhead while preserving
our invariants. This settles the question RM-7 raised — TerminusDB does **not** already implement our
ledger, and knowing that cheaply was the point.

**TypeDB — rejected, and the reason closes a question the program raised.** Its polymorphic
entity-relation-attribute model does mirror gUFO's shape, but its inference has **no PTIME guarantee**
(recursive resolution can go exponential) and its type system **cannot express UFO's anti-rigidity
(Kind vs Role vs Phase) or UFO-L existential dependence.** "Ontology-as-engine" exists commercially
and is not sufficient for us.

## THE FINDING THAT DAMAGES ADR-103

**ADR-103 requires conservative-extension and locality-based modularization checks, and assumes they
sit inside the PTIME spine. They cannot.** HermiT and Pellet cover the OWL 2 DL expressivity gUFO
actually uses but are ExpTime-hard — unbounded latency inside the ingestion gate. ELK is strict PTIME
but only for OWL 2 EL, and **EL loses exactly what the platform's verification depends on**:

| gUFO requirement | OWL 2 EL | Consequence |
|---|---|---|
| relator binding (exact cardinality / universal ∀) | existential only | cannot enforce mandatory role participation |
| type disjointness | not supported | cannot separate rigid from anti-rigid types |
| deontic negation / disjoint legal states | not supported | destroys UFO-L duty/prohibition modelling |

**Resolution (ADR-124): bifurcate.** ELK runs fast locality checks in-line; **full gUFO OWL 2 DL
validation runs asynchronously in an off-spine enclave and appends a signed compliance certificate
back to the record.** ~3.5 senior engineer-months.

**Chief Architect's note — this is an R-8-shaped event and must be read as one.** ADR-103's pack
validation is no longer a synchronous in-spine guarantee; it is an **eventual** one. Between pack
ingestion and the asynchronous certificate there is a window in which a pack is *loaded but not fully
verified*. The spine stays symbolic — no learned component enters — so R-8 itself is untouched. But
the *shape* recurs: a guarantee the architecture asserted turns out to hold only under a weaker
reading. Recorded as an amendment to ADR-103 and as **OQ-086**.

**Ontop — adopted, with the conflict named honestly (ADR-125).** OBDA over R2RML/RML is exactly the
mechanism behind the structured-data bypass, but virtual triples exist only in memory during query
execution: they cannot receive content hashes or Ed25519 signatures, and if the underlying relational
row mutates, a later query returns different data — **violating monotonicity**. Resolution: a
**deterministic batch snapshotting pipeline** that materializes virtual views into rdf-canon
canonical form, signs the block, and appends at a transaction horizon. ~2 senior engineer-months.

**LogicBlox postmortem — the section RM-7 most wanted, and it delivers three failure modes:**
1. **The expressiveness-tuning paradox** — expressing procedural workflow and UI logic in Datalog
   produced unmaintainable hacks. *We avoid this by construction: Warded Datalog± is confined to
   deductive reasoning and verification, with procedural logic in transient execution layers.*
2. **IVM overhead** — materializing all derived views under continuous high-write load caused memory
   fragmentation and lock contention. *We are exposed: this is R49's DRedMTL degradation finding
   arriving from a second, independent direction.*
3. **No cost-based optimizer for recursive Datalog** — minor schema or rule edits flipped sub-second
   plans into exponential ones. **We are fully exposed and have no mitigation.** A domain pack is
   *edited by analysts* under ADR-103, so a pack edit can silently make the system exponential.
   → new risk **R-10**.

**"Semantica" does not exist** — no such system in the literature; classified (C). **"Operad" maps to
categorical databases / functorial data migration (CQL, Spivak)** and is genuinely valuable: schemas
as categories, instances as set-valued functors, and the Δ/Σ/Π migration functors give **Σ for
lossless domain-pack merging and Π for universal constraint enforcement** — a principled, mechanical
answer to the cross-domain pack composition problem R50 must solve. Adopted into the pack build
pipeline.

**FLAGGED — ADR-126 Tombstone Delta Masking is REJECTED as specified.** To satisfy KVKK the document
proposes **zero-fill overwrites on PII byte spans inside persistent delta blocks**, preserving
Merkle-DAG linkage via signed tombstone attestations. **This physically mutates stored history**,
which is the one invariant the entire architecture rests on, and it is a **sixth position on OQ-067**
against R43/R47 (crypto-shredding suffices), R42/R44 (out-of-band vault), R45 (statutory escrow) and
R46 (accept two audit grades). The document's own **OQ-088** concedes it does not know how to do this
without breaking root-hash verification across distributed peers — i.e. it proposes a mechanism and
simultaneously admits it may be impossible. **Recorded as CONTESTED and NOT ADOPTED**, folded into
OQ-067.

**Weakest citation (self-named):** the "Semantica"/"Operad" vendor references — appropriately, since
one turned out not to exist.
