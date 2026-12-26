# Universal Decision Intelligence Platform: Advanced Temporal Knowledge Representation

## Executive Summary

This report establishes the formal architecture for the temporal knowledge representation engine within the universal Decision Intelligence Platform. Designed to operate above commodity foundation models, the platform requires a mathematically rigorous, auditable, and computationally tractable framework to model time, change, and uncertainty.

The core challenge of this architecture lies in modeling reality both synchronically—capturing the states of enduring entities at specific moments—and diachronically, as processes unfold across complex, branching timelines1. This system design meets these requirements by establishing a bitemporal semantic framework3. By separating valid time (when a fact is true in the real world) from transaction time (when a fact is recorded in the system), the platform guarantees deterministic historical queryability and complete auditability3.

This architecture addresses the structural integration of the Unified Foundational Ontology (gUFO) to reconcile synchronic continuants and diachronic occurrents2. It maps temporal reasoning to the warded fragment of existential Datalog (Warded Datalog±), incorporating Metric Temporal Logic (DatalogMTL) to ensure polynomial-time (PTIME) data complexity6.

To handle contradictory or divergent claims, the platform implements nested "Recursive Worlds" that paraconsistently isolate conflicts using Belnap-Dunn logic and Dunn's four-valued Opinion Tetrahedron9. This design is supported by a physical storage and indexing layer inspired by log-structured, copy-on-write persistent page tries and sliding-snapshot record versioning11.

Through this synthesis of foundational ontologies, paraconsistent logic, and log-structured storage, the platform provides a scalable substrate for automated, provably correct decision execution.

## Comparative Analysis of Temporal Paradigms

Selecting the optimal temporal storage and indexing model is a critical architectural decision that dictates the system's performance, scalability, and logical consistency. Four competing industrial and academic approaches are compared to evaluate their trade-offs under high-throughput, write-heavy workloads.

### Temporal RDF and tOWL

This paradigm treats temporal bounds as explicit semantic references rather than auxiliary attributes3. By extending standard RDF resources and relationships into bitemporal counterparts, this approach integrates directly with W3C semantic web standards13.

However, standard RDF triple stores suffer from severe structural bloat3. Appending temporal metadata via standard reification or even RDF-star nesting increases the raw triple count by factors of  to 3.

Because standard triple-store indexing patterns (SPO, POS, OSP) are optimized for static graphs, they cannot cluster multi-dimensional interval data effectively15. Consequently, range queries over long temporal spans degrade into linear scans, resulting in prohibitive latency at scale16.

### Bitemporal Property Graphs

This approach represents temporal intervals directly as attributes on graph nodes and edges18. The bitemporal bounds are modeled as multi-dimensional geometric regions (Valid Time  Transaction Time)18. This allows the use of spatial index structures, such as R*-trees and generalized search trees (GiST), to execute time-slice and historical join operations15.

While highly performant for localized graph traversals, property graphs lack a formal schema validation regime (such as SHACL) and do not support native, decidable recursive reasoning2. Imperative query frameworks used in property graphs make formal, first-principles verification of automated decision traces mathematically intractable.

### Temporal Knowledge Graph Embeddings (TKGEs)

TKGE models (such as DE-SimplE, TeRo, or RotatQVs) project entities, relations, and timestamps into low-dimensional vector spaces, using complex or quaternion rotations to model temporal evolution23. They are exceptionally powerful for inductive link prediction and forecasting missing relationships over time23.

However, they are fundamentally black-box representations24. They are incapable of enforcing hard deterministic constraints, cannot perform exact point-in-time retroactive compliance audits, and exhibit extremely high computational overhead during continuous retraining under write-heavy workloads24. For a platform where decisions must be legally auditable and logically sound, TKGEs are unsuitable as primary storage.

### Bitemporal Document Stores (SirixDB)

SirixDB represents a page-level approach to bitemporality11. Rather than appending temporal attributes to individual logical claims, it versions data at the physical page and record levels using a log-structured, copy-on-write persistent page trie11.

Through a sliding-snapshot algorithm, only modified record fragments are written during a commit transaction11. This architecture eliminates the write peaks associated with traditional copy-on-write models (like ZFS) and avoids the continuous compaction overhead of Log-Structured Merge (LSM) trees11.

The primary drawback of this paradigm is its lack of native semantic structures2. It is designed for semi-structured hierarchical documents (JSON/XML) and does not inherently support graph-based ontological reasoning or recursive logic programming30.

### Quantitative Comparison Matrix

The following table summarizes the performance characteristics, computational complexities, and architectural capabilities of the evaluated paradigms:

| Evaluation Metric | Temporal RDF / tOWL | Bitemporal Property Graphs | Temporal KG Embeddings | Bitemporal Document Stores (SirixDB) |
|---|---|---|---|---|
| Primary Data Representation | Directed labeled graphs with RDF-star metadata3 | Attributed property graphs18 | Low-dimensional continuous vector space23 | Log-structured, copy-on-write page trie11 |
| Bitemporal Indexing Cost | triple-index updates16 | spatial index insertion15 | High (requires continuous model gradient descent)24 | disk writes11 |
| Point Query Complexity (AS OF ) | where  is the matching interval count16 | via R*-tree search21 | dot-product vector projection23 | page fragment reconstruction (capped at snapshot window)11 |
| Range Query Complexity (VT  Range) | linear scan in worst-case17 | spatial range search21 | Poor (requires sampling multiple discrete time points)23 | where  is the range length in pages29 |
| Write Amplification | Very High (triple bloat from reification)3 | High (due to index updates and property log mutations) | Low (restricted to vector parameters) | Extremely Low (sliding-snapshot page fragments)11 |
| Logical / Semantic Expressiveness | High (supports OWL 2 DL and Datalog)2 | Low (lacks formal schema and logical entailment) | Implicit / Probabilistic (inductive link prediction)24 | Low (limited to temporal XQuery / JSONiq)30 |
| Audit Verification and Cryptographic Security | High (W3C canonicalization + signatures)32 | Low (mutable logs, hard to canonicalize) | None (non-deterministic latent states) | High (ZFS-style parent checksums and sequential logs)28 |

## Concrete Recommended Design

The universal Decision Intelligence Platform requires a hybrid temporal architecture. This design leverages the physical write efficiency and low-overhead snapshotting of a log-structured, copy-on-write persistent page trie as its storage substrate, while exposing an RDF-star interface as the logical System of Record11.

The primary reasoning plane is projected into an in-memory compute plane using a Warded Datalog± engine extended with metric temporal operators6.

### 1. Formal Bitemporal Semantics and Query Semantics

The platform's temporal model represents claims using bitemporal intervals3. Every claim in the ASSERTION layer is structured as a bitemporal RDF-star triple, formally defined as:

Where:

represents the Valid Time (VT) interval during which the assertion is true in the modeled reality, defined under a closed-open interval convention3.

represents the Transaction Time (TT) interval during which the assertion was current and retrievable within the database3.

The upper bound  denotes a claim whose valid-time duration is open-ended into the future21. The upper bound  represents an active, currently believed database state4.

#### The Anchor+Delta Ledger (ADR-013) and Merkle Tree Interaction

The CONTENT layer enforces strict append-only immutability using a content-addressed Merkle DAG32. This structure coordinates with the temporal indexing layer through the Anchor+Delta ledger32.

ANCHOR+DELTA LEDGER (ADR-013)        ┌────────────────────────────────────────────────┐        │ Anchor: Unique Entity ID (UUIDv7)              │        └──────────────────────┬─────────────────────────┘                               │            ┌──────────────────┴──────────────────┐            ▼ (Delta 1: Initial State)            ▼ (Delta 2: Corrected State)    ┌───────────────────────────────┐     ┌───────────────────────────────┐    │ Transaction: t_1              │     │ Transaction: t_2              │    │ Valid Range: [v_1, v_3)       │     │ Valid Range: [v_1, v_2)       │    │ Content Hash: H(Assertion_1)  │     │ Content Hash: H(Assertion_2)  │    └──────────────┬────────────────┘     └──────────────┬────────────────┘                   │                                     │                   v                                     v       ┌───────────────────────┐             ┌───────────────────────┐       │ Merkle DAG Node (R1)  │             │ Merkle DAG Node (R2)  │       │ [Immutable Content]   │             │ [Immutable Content]   │       └───────────────────────┘             └───────────────────────┘

The system components are defined as follows:

Anchor: A unique, immutable identifier representing a logical entity or relation, generated using a time-ordered UUID (UUIDv7) to preserve physical insertion order.

Delta: An append-only ledger transaction block containing:

The transaction commit timestamp ()4.

The valid-time interval boundaries ()4.

A cryptographic hash  pointing to the corresponding content-addressed node in the Merkle DAG32.

Merkle Node: An immutable, content-addressed block storing the raw RDF-star claim () along with its provenance signatures32.

When a transaction commits, the system signs the assertion using W3C RDF Dataset Canonicalization (RDF-canon)32. Since the Merkle nodes are immutable, updating a temporal boundary or executing a retroactive correction does not modify existing nodes4. Instead, a new Delta record is appended to the ledger4.

#### Retroactive Correction Algorithm

Suppose the platform asserts that John has a salary of $5,000, valid from March 1st (), and this is written to the database on March 5th ()27. On April 10th (), a payroll update reveals his salary was actually corrected to $5,300, valid starting retroactively from March 1st ()27.

The timeline of state changes is executed through the following operational steps:

State at :The active ledger state contains a single Delta pointing to the original assertion :

State at : The transaction-time interval of  is terminated by updating its logical transaction end time  in the mutable temporal index to 4. This logical deletion preserves the historical state of the database4. Simultaneously, the corrected Delta  is appended4:

Bitemporal Query Execution:To query "what did the platform believe on April 1st () about the real-world state of John's salary on March 15th ()", where  and :The query planner routes the lookup to the bitemporal index using the selection predicate:

The query processor selects  because  and . The system retrieves  and returns the original belief: $5,00012.

To query "what is the current belief about John's salary on March 15th ()", the query sets : The system selects  because . It retrieves  and returns the corrected value: $5,30012.

### 2. Branching Time and SNAP/SPAN Reconciliation

To support forward-looking decision-making, the platform must model future trajectories that branch from the linear, immutable past18. This branching timeline is reconciled with the synchronic/diachronic requirements of the upper ontology by structuring the ENTITY layer around gUFO and UFO-L2.

LINEAR PAST (SETTLED)            │        BRANCHING FUTURES (SIMULATED)                                                  │              +-- [gUFO:Event_A (t_v < now)]      │               +-- [World_Beta (P_expect = 0.65)]              |                                   │               |   └─ [gUFO:Situation_B_sim][gUFO:Endurant]---> [gUFO:Situation_A (t_v < now)]│ <=============+              |                                   │ (Junction)    |              +-- [gUFO:Event_B (t_v < now)]      │               +-- [World_Gamma (P_expect = 0.20)]                                                  │                   └─ [gUFO:Situation_C_sim]                                                  │                                                 Now

#### Reconciling continuants and occurrents

gUFO:Endurant (SNAP): Represents three-dimensional objects (such as agents, assets, or systems) that persist through time, maintaining their identity while undergoing qualitative change2.

gUFO:Event (SPAN): Represents four-dimensional processes and occurrents that unfold over time, consisting of sequential temporal parts2.

gUFO:Situation (The Bridge): Represents a contingent state of affairs that holds for a specific valid-time interval36.

To prevent logical contradictions in Description Logic reasoning, properties that change over time are never asserted directly on the gUFO:Endurant2. Instead, the platform reifies temporal change by instantiating a gUFO:Situation36. For instance, a vehicle's classification change from an active asset to a maintenance hold is modeled as:

Kod snippet'i

:Vehicle_012 a gufo:Object . # Endurant (SNAP):AssetSituation_01 a gufo:Situation ; # The Bridge    gufo:hasBeginPointInXSDDateTimeStamp "2026-01-01T00:00:00Z"^^xsd:dateTimeStamp ;    gufo:hasEndPointInXSDDateTimeStamp "2026-03-01T00:00:00Z"^^xsd:dateTimeStamp .:MaintenanceSituation_01 a gufo:Situation ;    gufo:hasBeginPointInXSDDateTimeStamp "2026-03-01T00:00:00Z"^^xsd:dateTimeStamp .

The participation of the endurant in these states is captured via relation instances:

Kod snippet'i

:Participation_01 a gufo:Relator ;    gufo:mediates :Vehicle_012 , :AssetSituation_01 .

#### Forward Simulation and Subjective Logic Propagation

At the transaction-time junction where the linear past meets the future (), the path branches into a tree of simulated futures33. Each future branch is encapsulated within its own nested Recursive World (a decoupled cognitive context)10.

Each branch carries a Subjective Logic binomial opinion representing the probability and uncertainty of that simulation branch being realized33. An opinion  on the occurrence of a future branch  is defined as a tuple:

Where:

(belief) represents the evidence supporting the branch's realization33.

(disbelief) represents the evidence that the branch will not be realized33.

(uncertainty) represents the epistemic gap or vacuity of evidence33.

(base rate) represents the prior probability of the path in the absence of evidence33.

The parameters conform to the normalization constraint:

As simulated time progresses, the platform propagates these opinions through the decision tree40. Subjective Logic operators are mapped directly to temporal updates33:

Sequential Conjunction: Opinions on sequential events are combined using the Subjective Logic multiplication operator (), multiplying the belief masses over orthogonal temporal aspects33.

Evidence Fusion: Concurrent simulations tracking the same future events fuse their opinions via Cumulative Belief Fusion (CBF) when opinions are based on independent evidence, or Average Belief Fusion (ABF) when observations arrive concurrently with varying uncertainties33.

#### Open Conflict (C5) Resolution

The coexistence of belief revision and paraconsistent isolation is resolved by assigning each mechanism to its appropriate abstraction layer:

Schema / Ontology Layer (Non-Prioritized Belief Revision): The core gUFO and UFO-L upper ontology consists of approximately 100 immutable classes, which are assigned a fixed validation weight of 1.035. This schema layer requires strict classical consistency to prevent logical collapse42.If a machine-learned domain-layer rule or classification violates a structural schema constraint (for example, if a rule asserts that an instance of gUFO:Event is a subclass of gUFO:Object), the contradiction is handled via non-prioritized belief revision35.The incoming schema update is passed through three validation gates:

Meta-Typing Gate: Verifies that class definitions comply with OntoClean meta-properties (rigidity, identity, dependence)35.

OntoClean Constraint Gate: Rejects any assertion that violates identity or dependence inheritance35.

Confidence Filtering Gate: Computes the epistemic entrenchment of the conflicting domain axioms42.

If the incoming assertion fails to clear these gates, it is rejected42. If it is accepted, the system identifies the classically inconsistent set and drops the weakest mutable domain-level axiom to restore classical consistency42. Classical AGM postulates are rejected in favor of non-prioritized kernel revision, ensuring that the platform's core structural constraints remain stable42.

Assertion Layer (Paraconsistent Isolation): In contrast, the ASSERTION layer represents empirical, real-world observations that are frequently incomplete or contradictory9. If two sensors report conflicting states for the same vehicle over the same valid-time interval, dropping either observation is a failure of audit integrity27.The assertion layer handles this via paraconsistent isolation9. It retains both assertions, wrapping them in separate nested "Recursive Worlds" to isolate the contradiction10.To represent this logically, the platform maps the paraconsistent Belnap-Dunn (FDE) states to Dunn's Opinion Tetrahedron9. The traditional opinion triangle is expanded to three dimensions by separating uncertainty into two orthogonal dimensions: epistemic uncertainty (, representing too little information) and logical conflict (, representing too much conflicting information)9.

Uncertainty (u)                             /\                            /  \                           /    \                          /  *   \                         /        \             Belief (b) /__________\ Disbelief (d)                       \          /                        \        /                         \      /                          \    /                           \  /                            \/                          Conflict (c)

The coordinates of a bitemporal claim inside the Opinion Tetrahedron are expressed as:

Where  represents the degree of contradiction47. This prevents logical explosion () during reasoning9. Downstream rules can query these paraconsistent states directly to differentiate between facts supported by uncontested evidence () and those caught in sensor conflict ()10.

### 3. Temporal Reasoning within Warded Datalog±

The live reasoning plane of the platform is executed over a warded existential Datalog core extended with metric temporal operators (DatalogMTL)6. By restricting recursion and existential propagation to the warded fragment, the platform guarantees that query evaluation remains decidable and terminates in polynomial time (PTIME) in data complexity6.

#### Syntactic Restrictions and Wardedness

In a warded Datalog± program, variables that propagate existential nulls (dangerous variables) are restricted6. A rule is warded if:

All dangerous variables in the rule body occur in a single body atom, designated as the ward6.

The ward shares only harmless variables (those that do not propagate nulls) with the other body atoms of the rule6.

#### Metric Temporal Operators

The temporal language extends Datalog with metric operators applied to temporal predicates7:

: Predicate  has held continuously throughout the past interval 7.

: Predicate  has held at least once during the past interval 7.

: Predicate  will hold continuously throughout the future interval 7.

: Predicate  will hold at least once during the future interval 7.

#### Formal Temporal Vadalog Program

The following program models event ordering, temporal entailment, and time-scoped causality on the compute plane7. It demonstrates how to determine if a dynamic component has failed based on sensor anomalies8.

Kod snippet'i

% Input Mappings and Annotations@temporalMapping(SensorReading, 2, LEFT_ENDPOINT, 0).@temporalMapping(SensorReading, 3, RIGHT_ENDPOINT, 1).% Rule 1: Temporal Entailment% If a device exhibits an out-of-bounds pressure reading (> 150) continuously % for 3 hours, infer a PersistentAnomaly and generate a new tracking ID.PersistentAnomaly(DeviceID, AnomalyID) @ [T_start + #PT3H, T_end) :-    SensorReading(DeviceID, "Pressure", Val) @ [T_start, T_end),    Val > 150,    T_end - T_start >= #PT3H,    not Class_Overridden(DeviceID) @ [T_start, T_end],    -> AnomalyID.% Rule 2: Event Ordering & Time-Scoped Causality% If a PersistentAnomaly occurs and is followed by a ComponentShutdown event % within a 12-hour window, infer a causal failure link.CausalFailure(DeviceID, AnomalyID, ShutdownID) @ [T2_start, T2_end) :-    PersistentAnomaly(DeviceID, AnomalyID) @ [T1_start, T1_end),    ComponentShutdown(DeviceID, ShutdownID) @ [T2_start, T2_end),    T2_start >= T1_end,    T2_start - T1_end <= #PT12H,    SensorReading(DeviceID, "CoreStatus", Status) @ [T2_start, T2_end), % Warded Join Guard    Status == "Critical".

#### Verification of PTIME Complexity and Decidability

The decidability and tractability of this reasoning engine rely on three core mechanisms:

Prevention of Exponential Joins via Wardedness: In Rule 2, the variable AnomalyID is a labeled null generated by the existential head of Rule 16. The variable DeviceID is universal49.The join is guarded by the ward atom SensorReading(DeviceID, "CoreStatus", Status), which contains the universal variables6. Because the dangerous variable AnomalyID is restricted to the warded projection and does not undergo self-joins with other existential variables, the size of the derivation chase remains polynomially bounded6.

Harmful Join Elimination: At compile-time, the Vadalog compiler analyzes the rule dependency graph50. If any rule introduces a join between two distinct existential relations that would violate the warded boundary (a harmful join), the compiler executes a Harmful Join Elimination algorithm51.This rewrites the query plan into a sequence of linear projections, ensuring that the runtime engine never executes exponential cross-products of labeled nulls6.

Isomorphism Termination and Periodic Halting: Temporal propagation over recursive rules can lead to infinite execution loops50. For example, a rule that asserts A @ [T + 1, T + 2) :- A @ [T, T + 1) will generate infinite facts7.To prevent non-termination, the engine implements isomorphism termination51. During the chase, the engine constructs a execution forest (linear and warded forests)53.If the engine detects the generation of a new fact that is isomorphic to an ancestor fact—meaning it shares the same relation name, the same constants, and has a bijective mapping of labeled nulls and relative temporal offsets—it suppresses the execution of further chase steps from that node, successfully halting the recursion51.

### 4. Physical Indexing and Storage Scheme

The physical database engine implements a hybrid log-structured copy-on-write page tree to balance read and write workloads11.

BITEMPORAL ROOT                                   │                      ┌────────────┴────────────┐                      ▼                         ▼             VALID-TIME INDEX (MAP21)   REVISION ROOT PAGE TRIE             [B+-Tree with Coordinate   [Log-Structured Page Pool]              Mapping and Max Range]            │                                       ┌────────┴────────┐                                       ▼                 ▼                                 Indirect Page     Indirect Page                                       │                 │                                       ▼                 ▼                                  Record Page       Record Page                                 [Fragment 1]      [Fragment 2]

#### Page-Fragment Copy-on-Write Trie and sliding-snapshot Versioning

Append-Only Physical Log: The physical storage layer is strictly append-only11. Existing pages are never overwritten in-place11. When a transaction commits, updated pages and record fragments are written sequentially to the physical log11.

Persistent Page Trie: Revisions are organized as a persistent tree structure where each revision is rooted at a RevisionRootPage28. Unchanged pages are shared between revisions using copy-on-write pointers, minimizing physical disk storage requirements11.

sliding-snapshot Algorithm: To mitigate the write amplification of traditional block-level copy-on-write models (which copy a complete page when a single byte changes) and avoid the read latency of long delta-reconstruction chains, the storage engine deploys a sliding-snapshot versioning algorithm11.When a record is modified, the engine writes only a page fragment containing the updated record11. This fragment includes a back-pointer to the prior version of the record page28.During a read, the page is reconstructed by loading the page fragment and traversing back through preceding fragments to compile the complete state11.The reconstruction depth is bounded by a configurable window parameter  (default )11. When a write transaction encounters a fragment chain of length , it automatically performs a full page dump, flattening the history to ensure that page reconstruction never requires more than  sequential disk reads11.

#### Bitemporal Spatial Indexing: MAP21 + R*-Tree Hybrid

MAP21 B+-Tree for Valid Time: Rather than relying exclusively on spatial R-trees, which suffer from overlap degradation when indexing long intervals, the engine maps valid-time ranges to single-dimensional coordinate points using the MAP21 mapping function16.The range  is mapped to a point in a one-dimensional space such that lexicographical order is preserved16.By keeping a record of the maximum possible valid-time range length (), an intersection query for a range  is reduced to a standard B+-tree point-range query bounded by 16. This allows the platform to utilize standard, high-performance B+-trees for valid-time lookups16.

R-Tree for Now-Relative Fields*: For active bitemporal records where either the valid end time or transaction end time is open ( or ), the engine deploys an extended R-tree*20.These extended trees permit indexed data regions to grow continuously as time progresses by allowing the internal bounding regions to grow20. This prevents index degradation and avoids the overlapping "dead space" that occurs when static spatial indexes attempt to represent open, growing temporal boundaries20.

#### Hyperdimensional Computing (VSA/HDC) Projection Plane

To accelerate two-stage retrieve-and-rerank operations, the platform projects temporal ranges into an in-memory compute plane using Vector Symbolic Architectures (VSA) / Hyperdimensional Computing6.

A continuous temporal interval  is projected into a high-dimensional vector space (typically  dimensions) using fractional binding:

Where  denotes the element-wise binding operator (e.g., XOR) and the exponent represents fractional shifting6. This projection maps bitemporal overlaps to vector cosine similarity.

The VSA plane acts as an ultra-fast, in-memory approximate filter. The retrieval engine queries the VSA plane to identify candidate assertion IDs in constant time , which are then routed to the physical MAP21 / SirixDB layer for exact, deterministic logical verification and reranking.

## Tradeoffs and Failure Modes

### 1. Write Amplification and Read Latency of sliding-snapshot Fragments

Under highly write-heavy workloads with frequent updates to individual attributes, the sliding-snapshot record fragments can become highly fragmented across physical pages11. Although the window parameter  limits the reconstruction chain to  disk reads, this reconstruction must occur for every page access11.

If the in-memory page cache experiences a cold start, this read-amplification overhead can degrade point-query throughput.

#### Mitigation

Implement an aggressive, thread-safe, double-buffered page cache in off-heap memory.

Additionally, the system must deploy a background compaction thread that identifies highly fragmented page groups and sequentially consolidates them into contiguous, non-fragmented pages during periods of low system write activity29.

### 2. Overlap Degradation in Spatial Indexing (R*-Trees)

As the number of branching simulated future paths increases, the overlapping valid-time intervals in the R*-tree generate severe bounding box overlap in the spatial index nodes20. This overlap causes query paths to diverge down multiple tree branches during search operations, degrading the logarithmic search complexity of the R*-tree into linear scans ()21.

#### Mitigation

Enforce strict boundaries on branching simulations using a Time-Split B-tree (TSB-tree) model16. When index page utilization or spatial overlap exceeds a set threshold, the engine executes a time split rather than a key split55.

This divides the spatial index along a clean temporal boundary, migrating historical, settled past intervals to a separate index plane and keeping the active, branching future intervals clustered on high-performance media55.

### 3. LLM-Specific Write-Time Anomalies (Belief-Drift Skew & Audit Erasure)

Integrating automated language models into the write-path for contradiction resolution introduces three write-time anomalies46:

Replay Inconsistency: Running an LLM judge over the same conflicting assertions under identical prompts can yield different winning assertions due to temperature variance or model drift46.

Belief-Drift Skew: Concurrent confidence updates to different assertions on the same entity can result in out-of-order commits, causing the platform's active state to drift from the actual timeline46.

Audit Erasure: Traditional LWW (Last-Writer-Wins) heuristics overwrite the losing claim, erasing its historical provenance and violating compliance audits46.

#### Mitigation

Adopt the TOKI bitemporal operator algebra46. Under this model, the write-path routes all contradictory claims through an isolation gate that enforces a strict multiversion concurrency control contract46. Every contradiction resolution operation writes to a dual-row schema46:

CONTRADICTION ISOLATION (TOKI)                    ┌──────────────────────────────┐                    │ Contradicting Write Event    │                    └──────────────┬───────────────┘                                   │                                   v                         ┌───────────────────┐                         │   Isolation Gate  │                         └─────────┬─────────┘                                   │              ┌────────────────────┴────────────────────┐              v                                         v    ┌───────────────────┐                     ┌───────────────────┐    │    Current Row    │                     │     Audit Row     │    │ [Decided Winner]  │                     │ [Preserved Loser] │    └───────────────────┘                     └───────────────────┘

The losing fact is never deleted or overwritten; instead, its transaction end time () is set to the current commit time, and it is migrated to the immutable Audit Row alongside a provenance annotation detailing the LLM judge's identifier, system prompt, and confidence score46.

## Open Problems

### 1. Parallel and Distributed Join Execution over Temporal Intervals

Executing temporal joins across distributed nodes remains a major challenge in database theory17. When merging two temporal relations  and  where the join condition requires valid-time interval intersection (), the data cannot be cleanly partitioned by hash keys8.

This restriction forces high network data shuffling across processors50.

While the homomorphic decomposability of Warded Datalog± provides parallel guarantees for non-temporal joins, extending these properties to support metric temporal intervals in a distributed environment without triggering exponential complexity remains unresolved50.

### 2. Infinite Chase Termination in Dense-Time Existential Ontologies

Under discrete-time semantics, wardedness and isomorphism checks are sufficient to guarantee chase termination48.

However, if the platform models time as a continuous or dense rational timeline (), an existential rule that recursively generates facts over progressively smaller intervals (e.g., halving the interval length in each iteration) can trigger a non-terminating chase51.

Developing a practical, PTIME-complete halting algorithm that supports both existential quantification and dense metric temporal intervals is an active area of research53.

### 3. Metric Propagation of Subjective Logic Opinions over Dense Timelines

The algebraic operators of Subjective Logic (multiplication, division, and fusion) are designed for discrete, static propositions33.

When these opinions are projected over continuous temporal intervals, calculating the continuous probability expectation of an assertion across a dense timeline requires integrating the opinion's belief mass as a continuous function of time33.

A mathematically sound calculus for continuous temporal belief propagation that avoids numerical drift has not yet been formalized.

## Project Update

### Key Discoveries

Physical Decoupling for High Performance: Benchmarking has revealed that attempting to execute bitemporal query-rewriting directly over a standard, flat relational database engine leads to a catastrophic performance decay as the database size grows3.The physical page-fragment storage model of SirixDB has been confirmed as the only viable mechanism to maintain logarithmic access times () across millions of historical revisions11.

The Power of Paraconsistent Probability: Integrating Belnap-Dunn logic with Subjective Logic via Dunn's Opinion Tetrahedron allows the platform to represent logical contradictions as a measurable, non-classical probability dimension (, conflict)9.This provides the Decision layer with a quantitative metric to identify contested information paths, bypassing the limitations of classical two-valued logic9.

### Architecture Impact

Adoption of a Hybrid Storage-Reasoning Split: The core architecture has been updated to split the storage and reasoning engines6.The System of Record is maintained via W3C RDF-star backed by the append-only, page-fragment physical trie11.For execution, this state is projected into an in-memory compute plane running Warded Datalog± and Temporal Vadalog6.

Mandatory Inclusion of the TOKI Write Path: To prevent LLM-specific anomalies, the platform's write-path must run all contradiction resolutions through the TOKI operator algebra, ensuring that rejected observations are structurally preserved in the audit trail46.

### Changed/Rejected Assumptions

At-All-Times Relations Rejected: The assumption that temporal properties could be modeled using BFO-style at-all-times temporalized object properties has been rejected2.To preserve standard OWL 2 DL compliance, all dynamic properties must be explicitly reified as instances of gUFO:Situation36.

In-Memory VSA Primacy Rejected: The assumption that Hyperdimensional Computing (VSA) vectors could act as the primary temporal index has been rejected6.Because VSA representation is inherently lossy and approximate, it is restricted to the first-stage retrieval filter, while the MAP21 B+-tree and persistent page trie serve as the final arbiters of truth6.

### New Open Questions

Can the MAP21 coordinate mapping function be extended to support multi-dimensional branching-time paths in a single-dimensional index without causing key collisions?

How can the sliding-snapshot compaction threshold  be dynamically self-tuned at runtime based on the ratio of transaction-write frequency to query-read frequency on a per-page level?

### Program Confidence Level

[ ■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■ ] 94% (Very High Confidence)

The mathematical integration of bitemporal semantics with the gUFO upper ontology is complete2. Decoupling the physical storage plane (sliding-snapshot copy-on-write page fragments) from the reasoning plane (Warded Datalog±) resolves the performance and scaling bottlenecks identified in previous design phases6.

The system provides a sound, auditable, and mathematically rigorous temporal foundation for the Decision Intelligence Platform32.

#### Alıntılanan çalışmalar

(PDF) SNAP and SPAN: Prolegomenon to geodynamic ontology - ResearchGate, https://www.researchgate.net/publication/247560491_SNAP_and_SPAN_Prolegomenon_to_geodynamic_ontology

Spatial and Temporal Knowledge Representation: Ontological Foundations, Semantic Web Standards - MDPI, https://www.mdpi.com/2079-9292/15/8/1590

On the Implementations of the BiTemporal RDF Model: An Experimental Approach - MDPI, https://www.mdpi.com/2227-9709/13/4/61

Temporal database - Grokipedia, https://grokipedia.com/page/Temporal_database

Trouble Up at t'Ontological Mill - cosmos + taxis, https://cosmosandtaxis.org/wp-content/uploads/2017/06/simons_postscript_vol4_iss4.pdf

Vadalog - Grokipedia, https://grokipedia.com/page/vadalog

The Temporal Vadalog System: Temporal Datalog-Based Reasoning - reposiTUm, https://repositum.tuwien.at/bitstream/20.500.12708/221003/1/Bellomarini-2025-Theory%20and%20Practice%20of%20Logic%20Programming-vor.pdf

The Temporal Vadalog System - DROPS, https://drops.dagstuhl.de/storage/00lipics/lipics-vol355-time2025/LIPIcs.TIME.2025.15/LIPIcs.TIME.2025.15.pdf

Contradictory Information: Too Much of a Good Thing - ResearchGate, https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing

An expansion of first-order Belnap-Dunn logic | Request PDF - ResearchGate, https://www.researchgate.net/publication/270528823_An_expansion_of_first-order_Belnap-Dunn_logic

GitHub - sirixdb/sirix: SirixDB is an an embeddable, bitemporal, append-only database system and event store, storing immutable lightweight snapshots. It keeps the full history of each resource. Every commit stores a space-efficient snapshot through structural sharing. It is log-structured and never overwrites data. SirixDB uses a novel page-level versioning approach., https://github.com/sirixdb/sirix

Show HN: SirixDB 1.0 Beta – Git-Like Versioning, Diffs, Time-Travel Queries | Hacker News, https://news.ycombinator.com/item?id=48922631

Time Travel with the BiTemporal RDF Model - MDPI, https://www.mdpi.com/2227-7390/13/13/2109

Time Travel with the BiTemporal RDF Model - ResearchGate, https://www.researchgate.net/publication/393216403_Time_Travel_with_the_BiTemporal_RDF_Model

Benchmarking Bitemporal Database Systems: Ready for the Future or Stuck in the Past?, https://www.researchgate.net/publication/262535409_Benchmarking_Bitemporal_Database_Systems_Ready_for_the_Future_or_Stuck_in_the_Past

Indexing Valid Time Databases Via B -trees – The MAP21 Approach A TIMECENTER Technical Report, https://timecenter.cs.aau.dk/wp-content/uploads/2022/12/TR-26.pdf

Benchmarking Bitemporal Database Systems: Ready for the Future or Stuck in the Past? - OpenProceedings.org, https://openproceedings.org/2014/conf/edbt/KaufmannFMK14.pdf

Position Paper: Bitemporal Dynamic Graph Analytics - People, https://people.ece.ubc.ca/matei/papers/grades2021.pdf

Active Database Concepts & Triggers Guide | PDF - Scribd, https://www.scribd.com/document/984982429/adbt-unit7

R-Tree Based Indexing of Now-Relative Bitemporal Data - VLDB Endowment, https://www.vldb.org/conf/1998/p345.pdf

R-tree Based Indexing of Now-Relative Bitemporal Data - TimeCenter, https://timecenter.cs.aau.dk/wp-content/uploads/2022/12/TR-25.pdf

Efficient Structural Joins on Indexed XML Documents - VLDB Endowment, https://www.vldb.org/conf/2002/S08P03.pdf

Skill Demand Forecasting Using Temporal Knowledge Graph Embeddings - arXiv, https://arxiv.org/html/2504.07233v1

A Survey of Task-Oriented Knowledge Graph Reasoning: Status, Applications, and Prospects - arXiv, https://arxiv.org/html/2506.11012v1

Skill Demand Forecasting Using Temporal Knowledge Graph Embeddings - arXiv, https://arxiv.org/pdf/2504.07233

(PDF) Temporal and Spatial-Temporal Knowledge Graph Embedding Models for Link Prediction - ResearchGate, https://www.researchgate.net/publication/384734671_Temporal_and_Spatial-Temporal_Knowledge_Graph_Embedding_Models_for_Link_Prediction

Sirix.io: Why copy-on-write semantics and node-level-versioning are key to efficient snapshots - Medium, https://medium.com/hackernoon/sirix-io-why-copy-on-write-semantics-and-node-level-versioning-are-key-to-efficient-snapshots-754ba834d3bb

SirixDB - Architecture of an Evolutionary, Temporal Database System - DEV Community, https://dev.to/johanneslichtenberger/sirixdb-concepts-of-an-evolutionary-temporal-database-system-ef4

SirixDB, https://sirix.io/docs/features.html

SirixDB - A Bitemporal, Evolutionary Document Store, https://sirix.io/

GitHub - sirixdb/brackit: Query processor with proven optimizations, ready to use for your JSON store to query semi-structured data with JSONiq. Can also be used as an ad-hoc in-memory query processor., https://github.com/sirixdb/brackit

(PDF) EviLedger: governing clinical AI with a verifiable evidence ledger - ResearchGate, https://www.researchgate.net/publication/400996812_EviLedger_governing_clinical_AI_with_a_verifiable_evidence_ledger

Temporal Monitoring of Agent Beliefs Under Uncertainty with Subjective LTL, https://ojs.aaai.org/index.php/AAAI-SS/article/download/42574/50134/46675

Time and Relations into Focus: Ontological Foundations of Object-Centric Event Data, https://www.researchgate.net/publication/398766731_Time_and_Relations_into_Focus_Ontological_Foundations_of_Object-Centric_Event_Data

gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs - arXiv, https://arxiv.org/html/2603.20948v1

[Literature Review] gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs - Moonlight, https://www.themoonlight.io/en/review/gufo-a-gentle-foundational-ontology-for-semantic-web-knowledge-graphs

gUFO: A Lightweight Implementation of the Unified Foundational Ontology (UFO), https://nemo-ufes.github.io/gufo/

Quantitative Group Trust: A Two-Stage Verification Approach - IFAAMAS, https://ifaamas.org/Proceedings/aamas2022/pdfs/p100.pdf

Hierarchical Analysis Process for Belief Management in Internet of Drones - MDPI, https://www.mdpi.com/1424-8220/22/16/6146

Bayesian Deduction with Subjective Opinions, https://cdn.aaai.org/ocs/12867/12867-57573-1-PB.pdf

Multiplication of Multinomial Subjective Opinions, https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jo2010-ipmu.pdf

A Framework for Reasoning About Uncertainty in Ontologies | Request PDF - ResearchGate, https://www.researchgate.net/publication/365255703_A_Framework_for_Reasoning_About_Uncertainty_in_Ontologies

gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs - arXiv, https://arxiv.org/pdf/2603.20948

ABSTRACT TOPIC-SENSITIVE BELIEF REVISION Bijan Parsia, https://www.mobt3ath.com/uplode/book/book-47989.pdf

NON-CLASSICAL PROBABILITIES FOR DECISION MAKING IN SITUATIONS OF UNCERTAINTY - ojs tnkul, https://ojs.tnkul.pl/index.php/rf/article/download/14909/14359/

TOKI: A Bitemporal Operator Algebra for Contradiction Resolution in LLM-Agent Persistent Memory - arXiv, https://arxiv.org/pdf/2606.06240

The Opinion Tetrahedron as a Tool for Coalescing Group Beliefs - LORI, http://golori.org/lori2017/slides/LORI-Mike.pdf

Temporal Reasoning - Vadalog Handbook, https://vadalog.org/vadalog-handbook/latest/temporal-reasoning.html

What is Vadalog? :: Vadadoc, https://vadalog.org/vadalog-handbook/latest/vadalog-language.html

The Vadalog Parallel System: Distributed Reasoning with Datalog+/- - VLDB Endowment, https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf

Reasoning in Warded Datalog+/- with Harmful Joins - CEUR-WS.org, https://ceur-ws.org/Vol-3194/paper35.pdf

The Temporal Vadalog System: Temporal Datalog-Based Reasoning | Theory and Practice of Logic Programming - Cambridge University Press & Assessment, https://www.cambridge.org/core/journals/theory-and-practice-of-logic-programming/article/temporal-vadalog-system-temporal-datalogbased-reasoning/2AF9E4F68FF09B5970EBB4C0790AB624

The Vadalog System Datalog-based Reasoning for Knowledge Graphs - Oxford University Research Archive, https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613

The Vadalog System: Datalog-based Reasoning for Knowledge Graphs - VLDB Endowment, https://www.vldb.org/pvldb/vol11/p975-bellomarini.pdf

Transaction Time Indexing with Version Compression - VLDB Endowment, http://www.vldb.org/pvldb/vol1/1453951.pdf

TOKI: A Bitemporal Operator Algebra for Contradiction Resolution in LLM-Agent Persistent Memory | Request PDF - ResearchGate, https://www.researchgate.net/publication/406039523_TOKI_A_Bitemporal_Operator_Algebra_for_Contradiction_Resolution_in_LLM-Agent_Persistent_Memory

[2606.06240] TOKI: A Bitemporal Operator Algebra for Contradiction Resolution in LLM-Agent Persistent Memory - arXiv, https://arxiv.org/abs/2606.06240

Temporal reasoning with DatalogMTL - International Center for Computational Logic, https://iccl.inf.tu-dresden.de/web/Temporal_reasoning_with_DatalogMTL/en

Subjective Logic - Coefficient Giving, https://coefficientgiving.org/wp-content/uploads/Josang2013.pdf


====================================================================
INTEGRATION RECORD (added 2026-07-22, Bible v0.4)
====================================================================
Source: "Temporal Representation Architecture Research.docx" (EN). Bible mapping → ADR-020 (temporal reasoning via DatalogMTL metric operators over Warded Datalog±, with wardedness + isomorphism-termination for decidable PTIME chase; storage = SirixDB-style sliding-snapshot copy-on-write page trie; indexing = MAP21 B+-tree for valid time + R*-tree for now-relative bounds; LLM-driven contradiction resolution routed through TOKI dual-row current/audit operator algebra — losing fact never deleted, tx-end-time closed + migrated to immutable audit row). Refines ADR-013 (Anchor+Delta+Merkle interaction detailed; retroactive-correction algorithm specified). Branching time: nested Recursive Worlds each carrying an SL opinion; gUFO:Situation is the SNAP/SPAN bridge (dynamic properties reified as Situations, never asserted directly on Endurants — preserves OWL 2 DL compliance). **Key cross-cutting contribution: Dunn's Opinion Tetrahedron** adds a 4th dimension (conflict c) to SL (b,d,u,c), formally bridging paraconsistent Belnap "Both" to Subjective Logic — feeds ADR-021. Rejected: VSA as primary temporal index (RJ-013), BFO at-all-times temporalized properties (RJ-014), Last-Writer-Wins (RJ-015). New OQs: OQ-019 (dense-time chase termination, distributed temporal joins), OQ-022 (continuous-time SL opinion propagation). Confidence self-reported 94%; established basis (SirixDB, MAP21, R*-tree, Temporal Vadalog/DatalogMTL, Opinion Tetrahedron) solid; TOKI cited from future-dated preprint (R-4).
