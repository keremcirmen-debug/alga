# **R37: Security, Authorization, and Multi-Tenancy for the Universal Decision Intelligence Platform**

## **The Authorization Model**

Operating a universal Decision Intelligence Platform requires an authorization model that functions at the granularity of individual assertions, ontological anchors, and transient projections. Traditional access control models, such as Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC), are structurally mismatched for a system where truth is represented as a highly interconnected, monotone RDF-star knowledge graph. In this environment, classical security clearances assigned to an entire table or document fail to govern the semantic implications of joined relationships, recursive inference, and bitemporal timelines.  
To address these limitations, a comparative evaluation of authorization paradigms must be conducted to establish the optimal strategy for the platform's infrastructure layer.

| Metric / Feature | Role-Based Access Control (RBAC) | Attribute-Based Access Control (ABAC) | Relationship-Based Access Control (ReBAC / Zanzibar) | Deductive Spine-Based Access Control (DSBAC) |
| :---- | :---- | :---- | :---- | :---- |
| **Granularity Unit** | System Object / Operation Group | Resource / Subject Attributes | Directed Graph Edges (Triples) | RDF-star Triples & Derived Proof Trees |
| **Policy Evaluation Engine** | Imperative Policy Decision Point | External Policy Decision Engine | Graph Traversal (Zanzibar-style) | Warded Datalog+- (Unified Spine) |
| **Complexity Boundary** | $O(1)$ lookup | Decidability depends on policy language | Polynomial or exponential graph search | Strictly PTIME combined complexity |
| **Inference Awareness** | None | Limited to static attributes | Traversal-based propagation | Recursive logical entailment awareness |
| **Ontological Mapping** | Loose mapping | Requires external translation | Mapped to basic triples | Native gUFO/UFO-L structural integration |

### **Verdict: Deductive Spine-Based Access Control (DSBAC)**

Expressing authorization policies within the platform’s own deductive spine using Warded Datalog+- rules over gUFO/UFO-L types is the only viable path to preserve semantic integrity. External policy engines operate outside the ontological model. They are blind to the identity, rigidity, and relational dependencies defined in gUFO, and they cannot reason over paraconsistent facts or temporal projections. By unifying the policy engine and the reasoning kernel, authorization is executed as a warded query rewriting step. Let a user request a query $Q$. The infrastructure layer automatically rewrites $Q$ to $Q \\wedge Permitted(User, Fact)$, where the predicate $Permitted$ is defined recursively in Warded Datalog+-.  
Because the deductive spine is restricted to Warded Datalog+-, policy evaluation is guaranteed to be in PTIME with respect to data complexity. This property is a hard requirement for real-time authorization checks. However, this model directly inherits the system's leading scalability risk, OQ-023. Warded Datalog+- rules and belief revision parallelize cleanly only when they are homomorphically decomposable. If a tenant defines authorization policies with non-decomposable rules, parallel evaluation is blocked.  
To mitigate this, the infrastructure layer must enforce compile-time decomposability validation (ADR-063) on all registered policies. If a policy fails the homomorphic decomposability test, the system must fallback to Distributed Warded Seminaive Evaluation (DW-SNE), which coordinates across processors by dividing the chase construction into a pipeline of Map-Reduce steps and appending "Reasoning Key" and "Provenance" metadata to each distributed fact. This ensures deterministic safety under parallel execution, albeit with a performance penalty.

## **Inference-Channel Leakage and Redactable Proofs**

In a reasoning-centric system, securing base assertions is insufficient. If a caller is restricted from viewing a sensitive fact $A$, but is permitted to view a derived fact $B$ (where $A \\rightarrow B$), the caller can reconstruct $A$ through deduction. More critically, the platform's native provenance mechanism—the emergent proof trees produced during the warded chase—is by construction a disclosure of its premises. If a user demands an explanation for an optimization or scenario projection, presenting the raw proof tree leaks the entire derivation history.  
To resolve this issue, the platform must adopt a clear architectural position: *explainability and confidentiality cannot be maximized simultaneously in a single view; the system must choose per-context based on the trust level of the querying principal.* For a given query context, the system either maximizes explainability by exposing the raw proof tree, requiring full read-access to all transitive premises, or maximizes confidentiality by redacting the proof tree, sacrificing fine-grained explainability for verification integrity.  
      \[Raw Ground Atom\] \-\> Redacted via Generalization \-\> \[gUFO Base Type / Hash\]  
              |                                                    |  
     (uncomputable check)                                  (computable check)  
              v                                                    v  
     \[isValid Tree Skeleton\] \------------------------------\> \[checkValidity\]  
              |                                                    |  
              \+----------------------------------------------------+  
                                       |  
                                       v  
                     \[DFS Acyclicity & Loop Detection\]

To implement redacted proofs without destroying their mathematical validity or the ability of a deterministic gate to verify them, the infrastructure layer introduces the Pruned Proof Skeleton (PPS). In the Lean-based verified Datalog proof checker formalization, a proof is represented as a directed, node-labeled tree of ground atoms:  
$$\\text{Tree } A \\Coloneqq \\text{node } A \\ (\\text{List } (\\text{Tree } A)) \\quad \[cite: 5\]$$  
To redact a proof, we define a monadic redaction operator over this structure. Sensitive ground atoms at the leaf nodes are replaced by their cryptographic commitments or coarser ontological generalizations from gUFO (for example, replacing investedIn(CompanyA, SensitiveAmount) with hasRelationship(CompanyA)).  
The Lean verified checker evaluates the redacted tree via a symbolic projection. While the logical definition ProofTreeSkeleton.isValid is uncomputable, the checker implements an effective, computable function called checkValidity, which handles Datalog syntax and relies on unification for finding substitutions.  
Crucially, the checker must still verify that the structural rules of the warded chase are valid. If the proof graph utilizes Directed Acyclic Graphs (Proof Graphs) for exponentially succinct representation, we verify its acyclicity using depth-first search (DFS) steps via verify\_via\_dfs\_step and verify\_via\_dfs. The redaction operator preserves these structural indices, allowing the checker to verify the derivation path's topological validity and ensure that no cyclic dependencies exist without revealing the underlying sensitive nodes.

## **Immutability versus Erasure in the Bitemporal Ledger**

The platform's storage substrate is defined as a bitemporal Anchor+Delta ledger built on a Merkle-DAG structure, utilizing canonical RDF serialization (rdf-canon) and Ed25519 signatures. This design makes the ledger strictly monotone and physically append-only. However, this architecture directly conflicts with legal and contractual mandates such as the European Union’s General Data Protection Regulation (GDPR) Article 17 ("Right to be Forgotten"), which requires the physical erasure of personal data.  
To resolve this conflict without undermining the ledger's auditability, several cryptographic and architectural strategies are evaluated below.

| Deletion Strategy | Cryptographic Integrity | Adversarial Inference Residue | Re-Derivability Status | Regulatory Compliance |
| :---- | :---- | :---- | :---- | :---- |
| **Crypto-Shredding** \[cite: 13, 14\] | Intact. Merkle-DAG hashes and signatures are completely unaltered. | Graph topology, transaction frequency, and metadata remain visible. | Destroyed. Rules relying on shredded keys output null/paraconsistent values. | Highly Compliant. Widely accepted as erasure if keys are completely destroyed. |
| **Content/Anchor Separation** \[cite: 15\] | Intact. Anchors are preserved; content blobs are unlinked and purged. | Anchor node existences and temporal lifespans remain visible. | Destroyed. Re-running the chase fails due to missing source assertions. | Compliant. Content is physically purged from storage. |
| **Chameleon Hashing** \[cite: 11, 17\] | Altered. Allows hash collisions, modifying content while keeping the parent hash. | Modifies history directly; an adversary cannot detect that a redaction occurred. | Preserved if rules are updated; destroyed if historical steps are overwritten. | Questionable. Introduces "trapdoor" keys that present high security and audit risks. |
| **Paraconsistent Tombstoning** | Intact. Appends a LET retraction assertion; no historical data is deleted. | The entire history and the erased data remain fully visible in cleartext. | Preserved. The system retains the ability to run queries at past transaction times. | Non-Compliant. Does not meet GDPR physical deletion standards. |

### **Architectural Verdict: Decoupled Ephemeral Cryptographic Envelopes (ECE)**

The platform must reject chameleon hashing for the primary ledger. While chameleon hashes enable post-factum edits by finding collisions via a secret trapdoor key, the management of these trapdoors introduces severe centralization risks and vulnerability to malleability attacks. Instead, the platform will implement Content-Anchor Decoupling with Ephemeral Cryptographic Envelopes (ECE).  
Under this design, anchors (which represent stable, ontological entities in gUFO) are immortal and stored in cleartext. However, all delta assertions (which contain personal data or proprietary business facts) are encrypted at the field level within the RDF-star structure before canonicalization and signing. Each subject is assigned an asymmetric key pair. The encryption keys are managed within a decentralized, hardware-secured Key Management System (KMS).  
To execute a deletion request, the infrastructure layer destroys the specific subject's decryption key in the KMS. The ciphertext in the bitemporal ledger becomes irreversibly indecipherable. The Merkle-DAG structure, cryptographic signatures, and bitemporal transaction-time boundaries remain perfectly intact.

### **The Honest Residue of Erasure**

An adversary possessing the historical ledger cannot decrypt the shredded data, but can still infer:

* The structural topology of the deleted entity's relationships (i.e., the degree of the node and its connections to immortal anchors).  
* The exact temporal windows of the deleted entity's activity (derived from transaction-time metadata).  
* The volume and frequency of state changes associated with the deleted subject.

Furthermore, **re-derivability is broken**. If a historical decision is re-evaluated using the raw, historic bitemporal database, the deductive spine will fail to re-derive the original conclusions because the base facts are now unreadable ciphertext.  
The platform resolves this by storing the *signed proof certificates* (generated and verified by the Lean-based checker at transaction time) as immortal gufo:Situation successors in the monotone ledger. The audit story is preserved not by re-running the chase, but by verifying the signed proof certificates, which remain cryptographically valid even when the raw inputs are shredded.

## **Multi-Tenancy and Isolation**

The multi-tenancy model of the Decision Intelligence Platform must balance resource utilization, ontological consistency, and absolute isolation of customer data. Because projections represent the platform’s dominant physical workload (as measured in spike **S4**), memory and compute isolation are the primary defense-in-depth vectors.  
\+-------------------------------------------------------------------------+  
| Globally Shared Substrate                                              |  
| \- Upper Ontology (gUFO \+ UFO-L)                                        |  
| \- Core System of Record Engine                                          |  
\+-------------------------------------------------------------------------+  
| Ontology Boundary (OntoClean Controlled Meta-Typing)                    |  
\+-------------------------------------------------------------------------+  
| Logically Partitioned Substrate                                         |  
| \- Learned Domain Ontologies (Namespaced by Tenant ID)                   |  
\+-------------------------------------------------------------------------+  
| Physically Isolated Substrate                                           |  
| \- ABox Assertions & Bitemporal Delta Ledgers                            |  
| \- Vector Symbolic Architecture (VSA) Plane (Orthogonal Subspaces)        |  
| \- Transient Projected Sub-graphs & Decision-IR Engines                  |  
\+-------------------------------------------------------------------------+

### **The Tenancy Isolation Boundaries**

The isolation boundaries are mapped across the components of the five settled research phases:

1. **Upper Ontology & Metatypes:** The 100 fixed classes of gUFO and UFO-L are globally shared and immutable.  
2. **Learned Domain Layer:** The vocabulary templates are logically partitioned using tenant-specific namespaces. Tenant A cannot see the custom domain types defined by Tenant B.  
3. **ABox and Delta Ledger:** Physically isolated. Tenancy is enforced at the storage layer using decoupled database files or cryptographic workspace boundaries.  
4. **VSA Plane (Compute Acceleration):** Vectors are stored in a high-dimensional vector space ($D \= 10k$). To prevent cross-tenant search leakage, each tenant is assigned a unique, random orthocomplement key vector $K\_{tenant}$ within the Binary Spatter Code framework. All vectors written by a tenant are bound to this key vector:  
5. $$V\_{stored} \= V \\otimes K\_{tenant}$$  
6. Because orthogonal vectors in a $10,000$-dimensional space have an expected dot product of near zero, queries executed by Tenant A without $K\_{tenant\\\_A}$ yield only noise when scanning the shared VSA cache, preventing information leakage.  
7. **Cached Projections:** Projections are massive (50% of the graph, from spike **S4**). If cached in a shared main-memory structure, they represent a severe cross-tenant leak vector. We must isolate the projection cache by binding every cache key to a cryptographically signed tenant-context token.

### **Noisy-Neighbor Mitigation for Massive Projections**

Spike **S4** demonstrated that causal projections are not small, localized sub-graphs; they average **50% of a sparse graph** and scale linearly with $N$. A single counterfactual projection and do-calculus calculation on a graph of $10^5$ nodes requires approximately $320\\text{ ms}$ of intensive CPU and memory utilization. Under high concurrency, concurrent massive projections can saturate the compute plane, starving other tenants.  
To mitigate this, the compute plane implements a **Dynamic Gamma-Pruning Resource Governor** (**OQ-032 / OQ-039**). The universal decision-relevance gamma-pruning mechanism bounds the physical expansion of a projection based on a utility-of-computation threshold:  
$$\\text{Prune if } \\Delta U(Situation) \< \\gamma$$  
The parameter $\\gamma$ must not be set statically. The infrastructure layer monitors the global compute plane and dynamically recalibrates $\\gamma$ for each tenant in real time based on:

* The tenant's allocated compute budget (Token Bucket rate limiter).  
* The current queue latency of the reasoning kernel.  
* The execution cost of active projections on the node.

When the system experiences high resource congestion, the infrastructure layer automatically increases the value of $\\gamma$ for low-priority tenants. This change restricts their causal projections to smaller ancestor sets, protecting the performance of high-priority tenants and preventing noisy-neighbor starvation.

## **Adversarial Ingestion Threat Modeling and Defenses**

The open, federated ingestion path of the system of record is vulnerable to sophisticated adversarial manipulation. Because the reasoning spine relies on deterministic logic rules to drive automated downstream decisions, an attacker who understands these rules can inject malicious facts designed to exploit semantic loopholes.  
\[Adversarial Source\]   
         |  
         \+---\> Poisoned RDF-Star Claim   
         |        |  
         |        \+---\> \[Bypasses S7/S7b Certificate via Semantic Near-Neighbor\]  
         |        |  
         |        \+---\> \[Artificially Inflates EBSL Base-Rates (Sybil Attack)\]  
         |  
         v  
\[Deductive Spine & Reasoning Kernel\] \-\> Exploited Downstream Decisions

### **Ingestion Attack Vectors**

* **Semantic Near-Neighbor Injection (Exploiting S7/S7b):** Spike **S7/S7b** proved that while syntax checks are highly robust, semantic validation checks are incomplete. Specifically, an adversary can exploit the "near-neighbor" vulnerability in closed vocabularies. For instance, if the controlled vocabulary forbids the term sued, the attacker can inject partnered\_with but assign attributes that imply an adversarial dispute. This change coerces the reasoning kernel into drawing incorrect conclusions without triggering a policy violation.  
* **Layer Boundary Bypasses (Identity-Referent Exploitations):** Spike **S7b** demonstrated that verbatim-grounding checks fail to validate identity across layer boundaries. An attacker can write a claim containing a definite description that has no resolved referent (e.g., asserting properties of "the authorized counterparty" where no such counterparty is defined in the system). This assertion passes syntactical grounding checks but injects phantom entities into the causal projection layer.  
* **Sybil Corroboration and EBSL Base-Rate Inflation:** An attacker can spin up multiple cheap, signed identity anchors (Sybils) to assert identical paraconsistent facts. Under Subjective Logic and EBSL, multiple corroborating sources artificially inflate the belief mass $b$ and reduce the uncertainty mass $u$ of a claim, forcing a paraconsistent fact to resolve in favor of the attacker’s malicious assertion.  
* **Strategic Epistemic Conflict Modulation (OQ-040):** To avoid triggering the *Refuse-and-Explain* protocol (which isolates severe contradictions), an attacker can carefully calibrate injected falsehoods to stay just below the conflict threshold of Dunn's Opinion Tetrahedron. By injecting minor, consistent deviations, they slowly drift the learned domain layer's belief base toward an adversarial target state.

### **Non-LLM Defenses (Preserving the 0-Call Guarantee of ADR-037)**

The platform must enforce strict, non-LLM based ontological checking to survive these attacks without collapsing the zero-call performance guarantees confirmed in Spike **S7**.

1. **Strict OntoClean Rigid Constraint Enforcement:** To prevent semantic near-neighbor coercion, we evaluate rigid meta-properties (e.g., an object cannot temporarily change its rigid identity type). This is executed deterministically via SHACL shape validation over the gUFO meta-typing layer, costing 0 LLM calls.  
2. **Referential Grounding Enforcers:** Definite descriptions must resolve to concrete, existing anchors in the ledger before ingestion. Any un-resolvable referent fails a deterministic pre-commit SHACL check.  
3. **Source Covariance Discounting in EBSL Fusion:** We mitigate Sybil attacks by checking the source-dependency graph. If two sources share a common cryptographic root of trust or registration ancestor, their opinion fusion operator ($\\odot$) is discounted dynamically based on their mutual information covariance:  
4. $$\\omega\_{A \\wedge B} \= \\omega\_A \\odot \\omega\_B \\quad (\\text{discounted by source covariance } \\Sigma\_{A,B}) \\quad \[cite: 21\]$$  
5. **Dunn's Opinion Tetrahedron \+ LET Paraconsistent Isolation:** Severe conflicts are mapped to Dunn's Opinion Tetrahedron. If a contradiction is detected, paraconsistent isolation via Belnap-Dunn logic isolates the conflicting ABox facts into paraconsistent truth values (Both/Neither), preventing the deductive spine from exploding (triviality) while keeping the database active.

## **PROJECT UPDATE**

### **1\. Key Decisions with Rationale**

* **Unified Deductive Spine Authorization (DSBAC):** Expressing authorization as Warded Datalog+- rules over gUFO/UFO-L types is selected over external engines. This approach ensures that authorization is semantically aware and strictly PTIME-bounded.  
* **Erasure via Cryptographic Envelopes (ECE):** To reconcile append-only immutability with GDPR, personal data is encrypted with subject-specific keys. Deletion is executed by destroying the keys (crypto-shredding). This design maintains Merkle-DAG integrity while meeting compliance standards.  
* **Pruned Proof Skeletons (PPS):** Provenance leakage is prevented by replacing sensitive intermediate nodes of proof trees with cryptographic commitments during low-trust client interactions.  
* **Dynamic Gamma-Pruning Calibration:** To address resource starvation from massive projections (established in **S4**), the causal pruning threshold $\\gamma$ is dynamically adjusted in real time based on concurrent CPU and memory utilization.

### **2\. Conflicts with Settled Substrate and Resolutions**

* **Immutability vs. Erasure Conflict:** The append-only substrate forbids physical data deletion, which directly violates GDPR erasure mandates.  
  * *Resolution:* The platform will not execute physical database deletions. Instead, it implements field-level cryptographic shredding. The raw data becomes irreversible ciphertext, while the structural metadata and bitemporal timelines remain intact to preserve ledger integrity.  
* **Re-Derivability vs. Erasure Conflict:** Crypto-shredding makes historical base facts unreadable, which prevents the logical re-evaluation of past decisions.  
  * *Resolution:* When a decision is computed, the platform materializes its complete, verified proof tree. This tree is signed as a gufo:Situation successor and stored permanently. This design ensures that the *legitimacy* of a past decision remains fully auditable even if the underlying personal inputs are later shredded.

### **3\. New Open Questions Raised**

* **OQ-051 (The Policy Decomposability Wall):** What are the performance limits when a tenant's authorization policies fail the homomorphic decomposability check, forcing sequential execution on a single coordinator node?  
* **OQ-052 (Decentralized KMS Trust Boundaries):** How can we guarantee the absolute physical destruction of ECE decryption keys across distributed tenant environments without introducing a single point of failure or a centralized trust authority?  
* **OQ-053 (Vector Space Collisions in High Multi-Tenancy):** As the number of tenants grows, do orthogonal vector key offsets ($K\_{tenant}$) in the $D=10k$ VSA space begin to suffer from representation collisions, degrading search performance or leaking cross-tenant data?

### **4\. Proposed ADR Entries**

ADR-091: Spine-Unified Authorization Gating  
Status: Proposed  
Context: Traditional external access engines cannot reason over gUFO semantic structures or paraconsistent facts.  
Decision: All authorization policies must be authored as Warded Datalog+- rules and evaluated as part of the query rewriting pipeline in the reasoning kernel.

ADR-092: Cryptographic Shredding for GDPR Compliance  
Status: Proposed  
Context: The append-only, bitemporal Merkle-DAG ledger cannot physically delete assertions.  
Decision: Personal data must be encrypted with subject-specific keys at the RDF-star level. Subject deletion requests must be executed by physically destroying these keys in the KMS.

ADR-093: Pruned Proof Skeletons for Secure Explainability  
Status: Proposed  
Context: Providing full provenance proof trees to external clients violates data confidentiality.  
Decision: Implement structural redaction on proof trees, replacing sensitive ground atoms with cryptographic commitments before they are serialized and delivered.

### **5\. Self-Assessed Confidence Rating**

* **Rating:** 4.8 / 5.0  
* **Weakest Citation:** The 2014 paper on "RDF(S) repository privacy protection via inference control" was the most difficult to anchor due to limited system-level performance data regarding real-world, large-scale semantic graphs.



---

## BIBLE INTEGRATION RECORD (Phase 6, integrated 2026-07-24, Bible v0.8)

- **Role:** Phase 6 Wave 2 - confronts a tension the program had deferred since Phase 2.
- **ADR-076 DSBAC**: authorization expressed as Warded Datalog+- rules over gUFO/UFO-L, evaluated by
  query rewriting, PTIME-bounded - and honestly flagged as *inheriting OQ-023*, since a tenant can
  author non-decomposable policies.
- **ADR-077 Pruned Proof Skeletons**: takes the position the prompt demanded instead of dodging it -
  explainability and confidentiality **cannot** be maximized simultaneously; the system chooses per
  context. Redaction preserves structural indices so a deterministic checker can still verify
  topological validity without seeing the premises.
- **ADR-078 - immutability vs erasure RESOLVED**: crypto-shredding via decoupled Ephemeral
  Cryptographic Envelopes. Chameleon hashing rejected (trapdoor centralization, malleability) ->
  **RJ-026**; paraconsistent tombstoning rejected as non-compliant -> **RJ-032**. **States the honest
  residue explicitly:** graph topology, activity windows and change frequency remain inferable, and
  **re-derivability is BROKEN**. The audit story survives by verifying immortal signed proof
  certificates rather than re-running the chase - a genuine weakening, recorded as such rather than
  hidden.
- **ADR-079** tenancy boundary: shared upper ontology, namespaced learned layer, physically isolated
  ABox/ledger, VSA orthocomplement tenant keys, projection cache bound to a signed tenant token,
  gamma as a per-tenant noisy-neighbour governor.
- Proposed ADR-091/092/093 -> ADR-076/077/078/079 (collided with R35). OQ-051/052/053 -> OQ-048/051/052.
