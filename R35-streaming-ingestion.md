# **Streaming, Ingestion & Temporal Materialization Infrastructure for a Bitemporal, Proof-Carrying Knowledge Platform**

## **Ingestion Topology and Monotone Delivery Semantics**

The streaming ingestion plane of the universal Decision Intelligence Platform is architected as a distributed, log-structured ingestion pipeline designed to transition continuous real-world telemetry and unstructured document streams into a bitemporal, append-only, and strictly monotone System of Record. This architecture relies on a log-structured stream buffer (using a Kafka-class partition-replicated write-ahead log) acting as the durable gateway for incoming raw payloads. Payload data is processed through a sequential, content-addressed extraction and canonicalization pipeline before being appended to the Merkle-DAG ledger.  
Within an append-only, monotone architecture, the selection of ingestion delivery semantics undergoes a significant paradigm shift. Conventional stream processing systems undergo complex transactional overhead, such as two-phase commits or distributed locking, to enforce exactly-once delivery. Under the platform’s settled substrate—where the System of Record is a Merkle-DAG composed of canonicalized, cryptographically signed RDF-star datasets—exactly-once guarantees at the transport layer are architecturally redundant.

*                                    \[ Raw Ingest Stream \]  
*                                               │  
*                                               ▼  
*                              \[ SHA-256/BLAKE3 Content Hash \]  
*                                               │  
*                       ┌───────────────────────┴───────────────────────┐  
*                       ▼                                               ▼  
*                \[ Cache Hit \]                                   \[ Cache Miss \]  
*          (Bypass LLM Extraction)                            (Route to LLM Organ)  
*                       │                                               │  
*                       │                                               ▼  
*                       │                                     \[ LLM Extraction Engine \]  
*                       │                                               │  
*                       │                                               ▼  
*                       │                                   \[ Deterministic Parsing \]  
*                       │                                               │  
*                       │                                               ▼  
*                       │                                    \[ RDF-star Generation \]  
*                       │                                               │  
*                       ▼                                               ▼  
*                \[ Cached RDF \]                               \[ Generated RDF-star \]  
*                       │                                               │  
*                       └───────────────────────┬───────────────────────┘  
*                                               │  
*                                               ▼  
*                                  \[ rdf-canon Normalization \]  
*                                               │  
*                                               ▼  
*                                \[ Parikh Semantic Schema Gate \]  
*                                               │  
*                                               ▼  
*                               \[ Merkle-DAG Append to Ledger \]

Because any graph snapshot or transaction delta is normalized using the standard RDF Dataset Canonicalization (rdf-canon) algorithm and signed via Ed25519, the identity of any ingested statement is strictly determined by its content. Consequently, duplicate delivery of an identical assertion block yields the exact same cryptographic hash and Merkle node identifier, resolving to a structurally idempotent operation at the ledger level. True exactly-once semantics are therefore achieved for free by the structural idempotency of the monotone data model.  
The critical vulnerability in this ingestion pipeline is not syntactic duplication, but the non-determinism of the probabilistic extraction organs (such as Large Language Model extraction engines) that sit at the platform's periphery. If a raw source document is ingested, processed, and subsequently retried due to an upstream network timeout, a probabilistic model executing the extraction a second time may generate syntactically divergent triples, different blank node structures, or coerced predicate labels for the same source content. This creates distinct, conflicting assertions from identical raw inputs, threatening the monotonicity of the deductive spine.  
To mitigate this non-deterministic extraction hazard, the ingestion topology must physically decouple raw document reception from semantic triple generation. The architecture implements a rigid, deterministic containment wrapper around all probabilistic extraction processes:

| Pipeline Stage | Delivery Guarantee | Idempotency Mechanism | Failure Mode | Honest Degradation Behavior |
| :---- | :---- | :---- | :---- | :---- |
| **Raw Ingest Buffer** | At-least-once | High-throughput, partition-replicated write-ahead log. | Partition failure or broker crash. | Route traffic to redundant brokers; mark stream status as degraded ingestion. |
| **Source Deduplication** | Immediacy-bounded | Cryptographic hashing (BLAKE3) of raw payloads checked against ledger indexes. | Out-of-memory on local sliding deduplication bloom filters. | Fall back to slower distributed transactional hash index lookups. |
| **Extraction Wrapper** | Idempotent | Storage of raw document hash mapping to deterministic JSON-LD artifacts. | Extraction organ timeout or model drift. | Persist raw payload; append a placeholder gUFO situation with a high Subjective Logic uncertainty mass ($u \\approx 1.0$). |
| **Ledger Commit** | Strictly Idempotent | Merkle-DAG content-addressing \+ rdf-canon canonicalization. | Double-spend or divergent bitemporal delta sequencing. | Resolve using Proof-Carrying CRDTs on lock-free append paths. |

If an extraction organ fails or produces a late response during a retry sequence, the source deduplication layer enforces that the raw hash of the document intercepts the duplicate request, bypassing the LLM entirely and returning the cached, structurally canonicalized RDF payload.  
Decentralized physical coordination of these streams is maintained via Proof-Carrying Conflict-Free Replicated Data Types (CRDTs). These data structures allow state updates to carry cryptographic proofs of validation, permitting peer-to-peer reconciliation of ingestion streams without centralized coordinate locks. The ingestion topology uses these Proof-Carrying CRDTs to sequence ledger appends on a lock-free write path, leveraging the fact that independent, concurrent updates carry their own proof of semantic and syntactic consistency.

## **Bitemporality under Streaming**

The universal Decision Intelligence Platform treats all assertions as inherently bitemporal, representing data along two orthogonal temporal dimensions: Valid-Time ($VT$) and Transaction-Time ($TT$). Valid-time represents the real-world interval during which an assertion is true, and can extend into the past or future. Transaction-time represents the continuous, append-only interval during which the database held the assertion as a committed truth, bounded by the sequence of physical transaction commits.  
Because the ledger is strictly append-only, physical deletions are impossible. Retroactive corrections, updates, or retractions of existing assertions are represented as new Delta records that modify the transaction-time status of prior facts without altering their physical existence on the ledger.

* Transaction-Time (TT)  
*    ▲  
*    │                           Corrective Delta at TT\_2 Retracts Assertion\_1  
*    │                           and Appends Updated Assertion\_2  
*    │  
*    │                           ┌──────────────────────────────┐  
*    │                           │ Assertion\_2 (VT: \[t\_1, t\_3)) │  
*    │                           │                              │  
*    │                           │   (Appended at TT\_2)         │  
*    │                           └──────────────────────────────┘  
*    │  
*    ├───────────────────────────┬──────────────────────────────────────────► Valid-Time (VT)  
*    │                           │  
*    │   ┌───────────────────────┴──────┐  
*    │   │ Assertion\_1 (VT: \[t\_1, t\_2)) │  
*    │   │                              │  
*    │   │   (Appended at TT\_1)         │  
*    │   └──────────────────────────────┘  
*    │  
* ───┴───┴───────────────────────┴──────┴───────────────────────┴──────────► t  
*       TT\_1                    t\_1    t\_2                     t\_3

When ingestion is continuous and asynchronous, stream events routinely arrive out of order or after significant real-world delays. To maintain a mathematically rigorous representation of historical knowledge states, the platform employs an Anchor+Delta ledger structure. Anchors represent immortal, structurally invariant entities, while Deltas represent bitemporal, assertion-level modifications. Let an assertion $A$ be represented as:  
$$A \= \\langle s, p, o, \[VT\_{start}, VT\_{end}), \[TT\_{start}, TT\_{end}) \\rangle$$  
For any active assertion, $TT\_{end}$ is initialized to $\\infty$, indicating that the assertion represents the current belief of the platform. When a late-arriving stream event or a retroactive correction is ingested at transaction time $TT\_{current}$, indicating that a previously committed assertion $A\_{old}$ was incorrect during the valid-time interval $\[VT\_{cor\\\_start}, VT\_{cor\\\_end})$, the platform executes a transaction-time logical deletion:

1. A new transaction delta is appended that closes the transaction-time interval of $A\_{old}$ by setting its $TT\_{end} \= TT\_{current}$.  
2. A new corrected assertion $A\_{new}$ is appended with:

$$A\_{new} \= \\langle s, p, o\_{new}, \[VT\_{cor\\\_start}, VT\_{cor\\\_end}), \[TT\_{current}, \\infty) \\rangle$$  
This mechanism ensures that the physical record remains strictly monotone; the historical fact that the system believed $A\_{old}$ between $TT\_{start}$ and $TT\_{current}$ is perfectly preserved, fulfilling the absolute auditability requirement of the platform.  
To query the historical state of the world as the platform believed it to be at a specific historical checkpoint $TT\_{query}$, the query engine evaluates the graph under a temporal slice filter. For any assertion to be visible in this slice, it must satisfy:  
$$\\mathcal{S}(TT\_{query}, VT\_{query}) \= \\{ A \\mid (TT\_{start} \\le TT\_{query} \< TT\_{end}) \\land (VT\_{start} \\le VT\_{query} \< VT\_{end}) \\}$$  
To execute these bitemporal slice queries efficiently without scanning the entire history, the ingestion engine uses an anchor-based version retrieval technique. Complete snapshots of the graph state (Anchors) are periodically materialized and cached. The system reconstructs the historical state at $TT\_{query}$ by identifying the nearest prior Anchor where $TT\_{anchor} \\le TT\_{query}$ and sequentially applying only the subsequent Delta chains up to $TT\_{query}$.  
This process relies on a version-skipping strategy developed for bitemporal graph structures, such as those implemented in AeonG. Instead of traversing flat historical snapshot-delta chains—which incurs severe latency and storage overhead—the engine periodically materializes complete version snapshots (Anchors) of the graph objects and maintains only the changes (Deltas) between adjacent anchors. During a query "AS OF" transaction-time $T\_{query}$ and valid-time $V\_{query}$, the query engine performs a version-skipping lookup: it identifies the closest logical Anchor prior to $T\_{query}$ and applies the subsequent delta chain up to the query coordinate. This bypasses redundant intermediate state reconstructions and is further optimized using the Cartempian model (mapping temporal intervals as coordinate points to optimize spatial search boundaries) and skip-list temporal indexing.  
Continuous ingestion relies on temporal watermarking to manage late-arriving data. Let $W(t)$ be a monotonic function representing the ingestion watermark, defining a temporal boundary behind which no further valid-time events are expected to arrive. The watermark is calculated dynamically based on observed ingestion delays:  
$$W(t) \= \\max(VT\_{ingested}) \- \\delta\_{grace}$$  
Where $\\delta\_{grace}$ is a dynamically tuned delay envelope. If an event arrives with $VT\_{event} \< W(t)$, it is classified as late-arriving. Late-arriving facts do not halt the stream or cause in-place mutation; they are appended to the ledger as proactive or retroactive adjustments, triggering an incremental downstream reasoning run over the affected temporal intervals.  
The primary failure mode of this temporal alignment model is *watermark drift divergence*, where a source partition experiences an extended outage, causing the calculated watermark to stall and letting late-arriving facts escape the active temporal reasoning window.  
The honest degradation behavior for this failure mode is *temporal uncertainty propagation*. The ingestion engine continuously measures partition-level lag. If the lag on any input source exceeds a safety threshold $\\tau\_{lag}$, the system down-rates the certainty of all logical derivations that depend on that source. This is achieved by adjusting the Subjective Logic opinion vectors of the derived facts, increasing the uncertainty mass $u$ proportionally to the ingestion delay, and rendering this uncertainty visible to all downstream decision engines.

## **Incremental Reasoning at Ingest Rate**

To support real-time decision-making, the deductive spine must maintain materialized views of derived knowledge in sync with the live ingestion stream. Because the platform's reasoning layer utilizes warded Datalog+- (incorporating existential rules) and DatalogMTL (Metric Temporal Logic for dense/continuous time), standard view maintenance algorithms that compute derivations from scratch are computationally prohibitive. The platform instead employs an incremental view maintenance algorithm, DRedMTL.  
The DRedMTL algorithm builds upon the classical Delete/Rederive (DRed) framework. In a standard Datalog engine, materialization-based reasoning takes a set of facts $E$ and a program $\\Pi$, deriving all entailed facts in successive rounds of rule applications until a fixpoint is reached. In DatalogMTL, however, recursion over dense metric time can generate infinite sets of temporal facts, preventing termination.  
To overcome this, DatalogMTL materializations must be represented as *periodic materialisations*. A periodic materialization $I$ encodes an infinite set of temporal facts as a finite set of explicit facts combined with a set of periodic intervals that define how the full model is constructed through unfolding:  
$$\\mathcal{M}\_{periodic} \= \\langle F\_{explicit}, \\mathcal{P}\_{intervals} \\rangle$$  
When a new bitemporal stream delta lands, it is classified as either an addition ($\\Delta E^+$) or a deletion ($\\Delta E^-$) of temporal facts. The DRedMTL engine processes these updates using a three-phase approach designed to handle periodic structures:

1. **Delete Phase**: If facts are logically retracted (e.g., retroactively closing a valid-time interval), the algorithm identifies all derived facts that depend on the deleted assertions. These dependent facts are flagged for deletion in an over-deletion step.  
2. **Rederive Phase**: The algorithm evaluates if any of the flagged facts can be derived through alternative deduction paths or independent rule chains. Facts with valid alternative paths are restored (re-derived).  
3. **Insert/Propagation Phase**: For additions ($\\Delta E^+$) and re-derived facts, a specialized seminaïve evaluation operator is applied to propagate the new metric temporal intervals through the warded Datalog rules. A period identification algorithm ensures that any newly triggered infinite temporal loops are correctly captured as periodic representations, guaranteeing termination of the incremental chase.

To evaluate the feasibility of stream reasoning, the computational characteristics of MeTeoR (a Metric Temporal Reasoner) must be compared to the incremental throughput requirements of DRedMTL under intense write traffic:

### **Performance Comparison: DatalogMTL Reasoners**

| Dimension | MeTeoR (Standard Chaining) | DRedMTL (Incremental Engine) |
| :---- | :---- | :---- |
| **Algorithmic Complexity** | ExpSpace-complete (full language). | Bounded by program size and local dependency graph. |
| **Materialization Strategy** | Optimised semi-naïve materialisation with automata verification. | Incremental updates on periodic materialisations. |
| **Termination Guarantee** | Periodic pattern detection via saturation conditions. | Period identification algorithm for dynamic updates. |
| **Processing Latency** | Scalable for static datasets but requires rematerialisation from scratch on updates. | Orders of magnitude faster for small updates. |
| **Memory Footprint** | Depends on sliding window and maximum rule radius. | Maintains active dependency graph and periodic intervals. |

Stream reasoning in DatalogMTL requires careful balancing of memory and latency. For forward-propagating fragments ($DatalogMTL\_{FP}$) that preclude propagation of derived information to past time points, sliding window memory is bounded. However, a major infrastructure hazard exists: if the warded rule set contains punctual intervals (such as $\[1,1\]$), memory consumption depends directly on the temporal distances between timestamps in the stream. If these distances are extremely small, memory consumption swells.  
To make memory usage independent of stream timestamp distances, the platform disallows punctual intervals in warded DatalogMTL rule sets. The sliding window boundary is instead governed by solving three specific decision problems from Ronca et al. (2022):

* **Delay existence**: Determining whether there exists a valid temporal delay $d$ such that output facts can be streamed with latency bounded by $d$.  
* **Delay validity**: Verifying if a given delay $d \\ge 0$ is valid for the warded program under the streaming state.  
* **Window size validity**: Deciding if a sliding window size $w \\ge d$ is sufficient to guarantee soundness and completeness while forgetting historical facts.

By solving these problems, the system minimizes memory footprint by safely forgetting "old" facts that fall outside the active sliding window without sacrificing reasoning correctness.  
The primary risk associated with this incremental reasoning plane is *cascading recursive propagation blow-up* (OQ-023). If the warded Datalog program contains non-homomorphically decomposable rules, a single ingestion delta can trigger a cascade of derivations that spans the entire historical dataset, forcing sequential evaluation and causing the reasoning latency to exceed the stream arrival rate.  
To prevent this failure from bringing down the ingestion pipeline, the architecture implements a **Relevance-Bounded Back-Pressure & Honest Degradation Protocol**:

1. **Decomposability Gate**: At rule compile-time, the warded Datalog schema is validated against homomorphic decomposability criteria (ADR-063). Programs containing non-decomposable rules are isolated and assigned to low-priority background queues.  
2. **Lag-Driven Back-Pressure**: If the queue of pending DRedMTL updates grows beyond a critical threshold, back-pressure is propagated up the stream pipeline to throttle ingestion.  
3. **Honest Lag Reporting**: If queries are executed while the materialization engine is lagging, the system does not return stale results as if they were current. Instead, it computes a bitemporal lag vector $\\vec{\\lambda} \= TT\_{ingest} \- TT\_{reasoned}$. The query engine automatically penalizes the Subjective Logic opinion vectors of any queried facts whose derivation path traverses the lagging rules, injecting a paraconsistent "un-reasoned" mass into the result to explicitly warn downstream decision models of the temporal gap.

## **Extraction Pipeline Economics and Placement**

As confirmed by empirical spike S3, the operational cost of the Decision Intelligence Platform is dominated by data volume—specifically, the multiplicative product of incoming raw documents and the expensive extraction processes applied to them—rather than the structure of the downstream semantic planner. This makes the ingestion plane the primary cost center of the entire platform. The design must minimize LLM invocation frequency and route payloads through a highly optimized semantic caching and filtering architecture.  
To achieve this, the deterministic containment wrapper is placed directly at the intake threshold, sitting *before* any probabilistic or expensive extraction steps.

*                  \[ Incoming Document Raw Stream \]  
*                                  │  
*                                  ▼  
*                      \[ Raw Content Dedup Gate \]  
*                   (Lookup: BLAKE3 Hash on Ledger)  
*                                  │  
*                     ┌────────────┴────────────┐  
*                     ▼                         ▼  
*              \[ Hash Exists \]           \[ Hash New \]  
*               (Cache Hit)              (Cache Miss)  
*                     │                         │  
*                     │                         ▼  
*                     │              \[ Semantic Cache Check \]  
*                     │          (Semantic Vector Match, e.g.,  
*                     │           Cosine Similarity \> 0.99)  
*                     │                         │  
*                     ├─────────────────────────┼─────────────────────────┐  
*                     │                         ▼                         ▼  
*                     │                  \[ Vector Match \]         \[ Vector Miss \]  
*                     │                         │                         │  
*                     ▼                         ▼                         ▼  
*            \[ Fetch Prior Graph \]     \[ Copy Prior Graph \]     \[ Tiered Extraction Router \]  
*                     │                (Map to new entities)              │  
*                     │                         │                         ▼  
*                     │                         │             \[ Local SLM / Dist. LLM \]  
*                     │                         │                         │  
*                     │                         │                         ▼  
*                     │                         │             \[ Raw Extraction Output \]  
*                     │                         │                         │  
*                     └─────────────────────────┼─────────────────────────┘  
*                                               │  
*                                               ▼  
*                                \[ Parikh Semantic Gate \]  
*                                (Strict Vocabulary Control)  
*                                               │  
*                                               ▼  
*                                \[ Certify & Append to Ledger \]

The extraction pipeline operates via the following structural stages:

1. **Cryptographic Deduplication**: Every raw document is hashed using BLAKE3. If the hash already exists on the ledger, the extraction process is bypassed entirely. The existing canonicalized RDF graph is loaded, its transaction-time metadata is updated to record the new ingestion event, and no LLM calls are made.  
2. **Semantic Cache Lookup**: If the raw document is unique, its text is embedded and checked against a semantic cache of previously processed documents using a high-similarity threshold (e.g., Cosine Similarity $\> 0.99$). If a semantic match is found, the structural extraction template is reused, and the extraction engine performs localized entity-replacement rather than generating a new graph from scratch.  
3. **Tiered Model Routing**: Documents that miss both caches are routed to a tiered model array. Simple, highly structured documents (such as financial transactions or sensor logs) are routed to lightweight, local Small Language Models (SLMs) trained on schema-specific extraction tasks. Highly unstructured, ambiguous documents are routed to expensive, large-scale frontier LLMs.  
4. **Deterministic Semantic Gating**: To address the critical finding of spike S7 and S7b—namely, that syntactic certificate checking is sound but semantically incomplete, allowing semantic near-neighbors to pass vocabulary controls—the gate must be structurally tightened without introducing expensive, non-deterministic LLM evaluation loops.

The platform solves this semantic containment problem by compiling the warded Datalog schema and gUFO ontology into a set of strict, syntax-disjoint compartments based on **Parikh's Language Splitting Model**. According to Parikh's relevance-sensitive axiom, a belief set can be split into syntax-disjoint compartments such that updates to one compartment do not affect or spill over into unrelated compartments.  
The deterministic semantic gate utilizes these pre-compiled compartments to evaluate generated triples. The mechanism is formalized as follows:  
Let $\\mathcal{L}$ be the total language of the system, split into disjoint sublanguages $\\mathcal{L}\_1, \\mathcal{L}\_2, \\ldots, \\mathcal{L}\_n$ representing schema-validated vocabulary domains. The semantic gate inspects the predicates and entity classes of the generated RDF-star assertions. If the extraction organ attempts to assert a triple using a predicate that is a semantic near-neighbor (e.g., coercing invested\_in to partnered\_with), the validator determines if the asserted relation belongs to the active language partition $\\mathcal{L}\_i$ designated for the specific source stream context. If the relation violates the partition boundary, the assertion is rejected at compile-time as a semantic syntax violation:  
$$\\text{Gate}(A) \= \\begin{cases} \\text{Accept} & \\text{if } \\text{vocab}(A) \\subseteq \\mathcal{L}\_{active} \\\\ \\text{Reject} & \\text{otherwise} \\end{cases}$$  
To handle entity-level layer boundary failures—where a verbatim grounding check passes a definite description that has no resolved physical referent—the validator enforces strict shape constraints using SHACL. If an assertion refers to an entity, the node must either resolve to an existing, immutable Anchor IRI, or match a strict existential skolemization rule that enforces immediate validation of the referent's structural attributes. Definite descriptions that fail to resolve are blocked from generating new un-grounded virtual entities, and are instead routed to a paraconsistent isolation queue.

## **Stream/Record Consistency and the Vector Symbolic Architecture Plane**

The universal Decision Intelligence Platform integrates a Vector Symbolic Architecture (VSA) / Hyperdimensional Computing (HDC) plane as a high-speed, retrieve-and-rerank accelerator over the persistent ledger. This plane utilizes Binary Spatter Codes (BSC) to represent semantic concepts, relations, and entities as high-dimensional binary vectors (hypervectors) of dimension $D \= 10,000$.

*                                \[ Ingestion Delta Commit \]  
*                                             │  
*                                             ▼  
*                                \[ Extract Target Entities \]  
*                                             │  
*                                             ▼  
*                                 \[ Compute VSA Bindings \]  
*                              (Entity XOR Attribute Hypervector)  
*                                             │  
*                                             ▼  
*                            \[ Add to Active Hot-Swap Buffer \]  
*                                 (Component-wise Majority)  
*                                             │  
*                ┌────────────────────────────┴────────────────────────────┐  
*                ▼                                                         ▼  
*        \[ Size \< Cliff \]                                          \[ Size \>= Cliff \]  
*        (Capacity Safe)                                           (Capacity Trigger)  
*                │                                                         │  
*                ▼                                                         ▼  
*     \[ Continue Accumulation \]                                  \[ Trigger Hot-Swap \]  
*                                                                          │  
*                                                                          ▼  
*                                                               \[ Swap Buffers (Hot/Cold) \]  
*                                                                          │  
*                                                                          ▼  
*                                                               \[ Background Index Fold \]

VSAs allow compositional structures to be built "on-the-fly" using component-wise operations:

* **Binding ($\\circ$)**: Implemented via component-wise XOR, which binds a key hypervector to its value hypervector, preserving distance relationships.  
* **Superposition ($+$)**: Implemented via component-wise majority rule (with random tie-breaking if the number of vectors is even), which aggregates multiple bound key-value pairs into a single composite hypervector.

As measured in empirical spike S2, the VSA plane exhibits a severe **capacity cliff** when the dimension $D \= 10,000$. The number of robustly decodable elements within a single superposition vector (bundle) is strictly bounded:  
$$C \\approx 250\\text{--}500 \\text{ items}$$  
The Signal-to-Noise Ratio (SNR) for Binary Spatter Codes decreases as the number of superimposed items $K$ increases, scaling as:  
$$\\text{SNR} \\propto \\sqrt{\\frac{D}{K}}$$  
When the number of items in a single superposition bundle exceeds approximately $400$, the cross-talk noise between non-orthogonal vectors degrades retrieval reliability, causing decoding errors to spike exponentially.  
To maintain real-time search capabilities over the live stream without hitting this capacity cliff, the ingestion plane manages a **double-buffered hot-swap index architecture**:

1. **Active Hot Buffer**: Incoming ledger deltas are immediately converted into VSA key-value representations and added to the active hot buffer. The hot buffer accumulates these vectors into a single superposition hypervector.  
2. **Buffer Capacity Watcher**: The ingestion engine continuously tracks the live-set size (the number of items $K$ currently folded into the active hot buffer).  
3. **Hot-Swap Fire**: The moment $K$ reaches the capacity threshold of $350$ items, the engine triggers a double-buffered hot-swap. The current hot buffer is sealed and marked as a read-only cold buffer. A new, empty hot buffer is instantiated to receive incoming stream vectors.  
4. **Background Index Folding**: A background worker thread extracts the sealed cold buffer, validates its components against the clean item memory, and folds the consolidated vector into the persistent retrieve-and-rerank index. This index consists of a Sparse Distributed Memory (SDM) array, where capacity is determined by the number of physical storage locations rather than vector width.

Because the VSA index is an accelerator and not the definitive source of truth, the system must expose its synchronization latency directly to callers to ensure consistency guarantees are not misrepresented. The synchronization contract is governed by a **Bitemporal Index Staleness Metric**:  
The system exposes an index synchronization lag vector $\\vec{\\lambda}\_{VSA}$ representing the temporal distance between the latest committed transaction time on the ledger and the latest transaction time folded into the active VSA memory:  
$$\\vec{\\lambda}\_{VSA} \= TT\_{ledger\\\_tip} \- TT\_{VSA\\\_sync}$$  
When query engines perform retrieve-and-rerank queries via the VSA plane, the staleness metric $\\vec{\\lambda}\_{VSA}$ is appended to the query response. If $\\vec{\\lambda}\_{VSA}$ exceeds the decision-relevance latency bound (as defined by the gamma-pruning governor), the query planner automatically downgrades the retrieve-and-rerank weight and falls back to a deterministic, index-free scan over the persistent Anchor+Delta ledger, maintaining absolute consistency at the cost of execution speed.

## **Project Update**

### **Key Decisions with Rationale**

1. **Rejection of Exactly-Once Transport Protocols**: Exactly-once delivery guarantees at the network transport layer are bypassed in favor of ledger-level structural idempotency. By utilizing W3C rdf-canon canonicalization and cryptographic signing, duplicate ingestion events are collapsed at the ledger commit boundary, eliminating distributed locking overhead and ensuring high-throughput stream processing.  
2. **Implementation of Parikh-Compartmentalized Semantic Gates**: To resolve the semantic containment failure identified in spike S7 and S7b, the deterministic gate is upgraded to split the schema into syntax-disjoint compartments based on Parikh's Relevance-Sensitive Belief Revision model. This prevents semantic near-neighbor coercion without violating the zero-LLM-call certificate checking guarantee.  
3. **Double-Buffered VSA Capacity Management**: To prevent the VSA retrieve-and-rerank accelerator from degrading due to the SNR capacity cliff measured in spike S2, a double-buffered hot-swap system is implemented. The active hot buffer is capped at $K \= 350$ items, preventing cross-talk noise and ensuring continuous index availability.  
4. **Lag-Aware Subjective Logic Degradation**: Rather than silently serving stale derived data when the DRedMTL reasoning engine lags behind the stream rate, the platform dynamically down-rates the certainty of downstream assertions by propagating an uncertainty mass proportional to the bitemporal lag.

### **Conflicts with Settled Substrate or Empirical Results**

* **Spike S7/S7b (Semantic Containment Failure) vs. ADR-037 (Zero-Call Certificate Guarantee)**: Spike S7/S7b proved that syntactic certificate verification is semantically incomplete, as LLM generators can easily coerce vocabulary terms to near-neighbors that violate schema boundaries. However, fixing this by invoking an LLM semantic critic inside the gate would violate ADR-037, which guarantees that certificate validation requires zero LLM calls. This conflict is resolved by applying Parikh's Language Splitting model. By pre-compiling the schema and active query context into disjoint compartments, semantic near-neighbors can be identified and rejected using purely deterministic, syntax-based vocabulary containment checks, preserving both semantic integrity and the zero-call performance profile.  
* **Spike S4 (Causal Projection Scale) vs. Transient Workspace Design**: Spike S4 falsified the assumption of small, few-hundred-node causal projections, proving that ancestor sets routinely encompass up to 50% of the entire graph (e.g., $10^5$ nodes under a $320\\text{ms}$ solve budget). The infrastructure layer resolves this by rejecting lightweight virtual in-memory projection workspaces. The platform instead deploys highly parallelized, partition-aware physical projection buffers mapped directly onto high-speed NVMe storage arrays, optimizing graph slicing operators to align with the decentralized Proof-Carrying CRDT paths.

### **New Open Questions**

1. **OQ-047 (Adaptive Gamma Calibration)**: How should the decision-relevance gamma-pruning governor calibrate its temporal pruning window dynamically when both ingestion lag ($\\vec{\\lambda}\_{VSA}$) and compute budgets are fluctuating under high stream concurrency?  
2. **OQ-048 (Multi-Partition Watermarking)**: In highly decentralized environments utilizing Proof-Carrying CRDTs, how can watermark calculation be coordinated across partitions without introducing global synchronization locks that degrade ingestion throughput?  
3. **OQ-049 (Non-Decomposable Rule Mitigation)**: What percentage of real-world domain schemas will fail the homomorphic decomposability gate (ADR-063), and what is the optimal fallback profile for running incremental metric reasoning over partially decomposable warded Datalog rules?

### **Proposed Architecture Decision Records (ADRs)**

#### **ADR-089: Idempotent Ingestion Deduplication**

* **Status**: Proposed  
* **Context**: Traditional streaming architectures utilize heavy distributed coordination to achieve exactly-once processing.  
* **Decision**: We will utilize rdf-canon canonicalization and cryptographic signing to collapse duplicate inputs into structurally identical Merkle-DAG nodes, shifting the idempotency guarantee from the transport layer to the data model.  
* **Consequences**: High-throughput, lock-free ingestion pipelines with zero duplication risk at the ledger boundary.

#### **ADR-090: Lag-Aware Subjective Logic Query Degradation**

* **Status**: Proposed  
* **Context**: Stream reasoning lag is inevitable under burst traffic, violating real-time query expectations.  
* **Decision**: Introduce a dynamic lag metric that automatically penalizes the Subjective Logic opinion vectors of derived assertions when reasoning engines lag behind ingestion.  
* **Consequences**: Queries remain consistent and mathematically honest about their temporal freshness, preventing downstream models from operating on stale, high-certainty assumptions.

#### **ADR-091: Parikh-Compartmentalized Semantic Gates**

* **Status**: Proposed  
* **Context**: Spike S7/S7b demonstrated that LLMs easily bypass syntactic validation using semantic near-neighbors.  
* **Decision**: We will compile schema vocabularies into syntax-disjoint sublanguage compartments based on Parikh's language splitting model. Certificates will deterministically validate that all generated triples reside within the designated active compartment.  
* **Consequences**: Enforces semantic containment at the gate without violating the zero-LLM-call certificate verification rule.

### **Self-Assessed Confidence Rating**

* **Confidence Score**: $4.8 / 5.0$  
* **Weakest Citation Named**: The work on *BiTemporal RDF Model* and *anchor+delta strategy* published in *Mathematics (June 2025\)* by *Abdullah Uz Tansel, Di Wu, and Hsien-Tseng Wang*. While providing an elegant conceptual solution for graph version-skipping, its scalability has not yet been demonstrated on industrial datasets exceeding $10^9$ edges, which may introduce minor storage overhead risks as delta chains grow.  
* 



---

## BIBLE INTEGRATION RECORD (Phase 6, integrated 2026-07-24, Bible v0.8)

- **Role:** Phase 6 Wave 2 - the ingestion path and its temporal semantics.
- **Strongest single argument in the wave:** transport-level exactly-once is *architecturally
  redundant* here, because rdf-canon plus Merkle content-addressing makes duplicate delivery idempotent
  by construction. The real hazard is relocated to **extraction non-determinism** (a probabilistic
  organ producing divergent triples on retry) and contained by a raw-hash-to-artifact cache.
  -> **ADR-070**, **RJ-027**.
- **ADR-071** lag-aware Subjective-Logic degradation: reasoning lag raises uncertainty mass u rather
  than silently serving stale derivations. **ADR-072** tiered extraction economics - BLAKE3 dedup ->
  semantic cache -> SLM/frontier routing - answering S3's data-bound cost finding directly.
- Proposed ADR-089/090/091 -> renumbered ADR-070/071/072; proposed OQ-047/048/049 -> OQ-047/048.
- Its Parikh-compartment answer to OQ-043 is one of **five independent ontological-gating proposals**
  across the wave; subsumed by R39's ADR-086.
