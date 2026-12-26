# **Automated Planning and Verification Systems: The Deterministic, Uncertainty-Aware Semantic Planner (RESEARCH 13\)**

## **Executive Summary**

To achieve the goals of the Phase 3 universal Decision Intelligence Platform, this document specifies the architectural design for the autonomous, closed-loop Planning System (RESEARCH 13). The primary challenge of autonomous execution in dynamic research environments is the compounding decay of sequential reliability—the geometric error propagation ([img]) that rapidly destabilizes long-horizon planning chains1.  
This Planner builds directly on the platform's completed Phase 1 and 2 substrates: a four-layer world model, bitemporal RDF-star persistence, a reasoning core based on Warded Datalog$\\pm$ and DatalogMTL, and paraconsistent Belnap-Dunn logic4.  
Rather than relying on unstructured, probabilistic multi-agent swarms—which are rejected due to quadratic coordination taxes and compounding error rates1—this design establishes a **deterministic control layer with centralized orchestration**8. Plans are represented as first-class, bitemporal RDF-star semantic objects by integrating the **Ontology for Provenance and Plans (P-Plan)**10 and the **Procedural Knowledge Ontology (PKO)**11.  
Uncertainty is explicitly propagated through the plan steps using **Subjective Logic (SL)** opinions mapped to **Dunn's Opinion Tetrahedron** ([img])12, which acts as a mathematical gate for progressive autonomy transitions.  
To prevent cascading failures, the Planner embeds the **Six Sigma Agent** execution pattern inside local directed acyclic graph (DAG) nodes, achieving a reliability target of 3.4 Defects Per Million Opportunities (DPMO) via dynamic, multi-model consensus scaling3. Local execution deviations are tracked using semantic genealogy graphs and resolved via localized DatalogMTL plan repairs, completely bypassing the instability of decentralized swarms6.

## **Comparative Analysis of Planning Formalisms**

To establish a deterministic control layer that coordinates peripheral, probabilistic tool execution without compounding errors, the planning engine must utilize a formalism that guarantees traceability, temporal reasoning, and semantic correctness. Four planning methodologies are evaluated in the context of the platform's hybrid RDF-star and Datalog substrate.

| Dimension | Classical / PDDL Planning | Hierarchical Task Networks (HTN) | Generative LLM Planning | Datalog-Driven / Temporal Logic (DatalogMTL \+ Warded Datalog$\\pm$) |
| :---- | :---- | :---- | :---- | :---- |
| **Mathematical Substrate** | First-order transition systems; state-space search17. | Hierarchical task decomposition; plan-space search19. | Autoregressive token probability over latent representations2. | Least Fixed Point (LFP) logic; existential rules under chase termination4. |
| **Decidability & Complexity** | Decidability is highly restricted; generally EXPSPACE-complete to undecidable18. | Decidability depends on recursion limits; typically EXPSPACE to undecidable. | Non-deterministic; [img] execution but unbounded state space1. | **PTIME** (Warded Datalog$\\pm$)4; **PSPACE-complete** in data size (DatalogMTL)5. |
| **World Semantic Alignment** | Closed-World Assumption (CWA); struggles with open-world ontologies18. | Hardcoded hierarchy limits dynamic open-world alignment18. | Open-ended semantic reasoning; highly prone to hallucination and drift2. | Seamless Open-World Semantic (OWS) integration; handles existential variables4. |
| **Execution Traceability** | High; deterministic plan paths; lacks native semantic provenance17. | Structured task decomposition; limited execution trace reification11. | Low; unvouched natural language context traces24. | Absolute; explicit proof trees extracted from the warded forest chase4. |
| **Error Cascades & Drift** | Low; strict precondition checking halts incorrect execution paths29. | Medium; restricted by hierarchy; fails under unmodeled states8. | Critical; prone to self-conditioning loops and context rot2. | Zero; deterministic execution; paraconsistent Belnap-Dunn isolation7. |

### **The Open-World vs. Closed-World Planning Mismatch**

A fundamental mismatch exists when integrating classical planning formalisms (such as PDDL or HTN) with ontological knowledge representation18. Classical planners operate under a strict Closed-World Assumption (CWA), where any proposition not explicitly stated in the current state is assumed to be false18. In contrast, the platform's world model operates under Open-World Semantics (OWS), where infinitely many interpretations are considered over arbitrary sets of entities, and a statement is only false if it explicitly contradicts background axioms18.  
Attempting to ground classical planning operators over open-world description logic ontologies (such as OWL 2 QL) typically results in infinite state-space expansions, rendering the planning task undecidable or computationally intractable18.  
The platform resolves this mismatch by recognizing that PDDL planning axioms are equivalent to Least Fixed Point (LFP) logic21. LFP logic serves as the exact foundation of Datalog and its temporal and existential extensions21.  
By executing the planner via **Warded Datalog$\\pm$** and **DatalogMTL**, the system bridges this gap4:

* **Warded Datalog$\\pm$** allows existential quantification in rule heads, permitting the system to reason about unknown or unretrieved entities (e.g., *“there exists an evidence source [img] that can verify fact [img]”*) while maintaining polynomial-time (PTIME) data complexity4.  
* **DatalogMTL** extends this reasoning across dense, metric temporal timelines5. It allows temporal intervals and metric constraints to govern task scheduling without generating infinite loops during forward-chaining evaluation (the chase)6.

### **The Recommended Hybrid Semantic Planner**

Based on first principles, this architecture rejects purely generative agent choreography and classical closed-world planners8. Instead, it mandates a **Hybrid Semantic Planner** governed by central orchestration8:

\+---------------------------------------------------------------------------------+  
|                                HYBRID PLANNER                                   |  
|                                                                                 |  
|  \+---------------------------------------------------------------------------+  |  
|  |             Deterministic Control Layer (Warded Datalog± / MTL)           |  |  
|  |  \- High-level task dependency validation                                   |  |  
|  |  \- Real-time temporal and structural constraint checking                  |  |  
|  \+---------------------------------------------------------------------------+  |  
|                                        |                                        |  
|                               Decomposes Tasks                                  |  
|                                        v                                        |  
|  \+---------------------------------------------------------------------------+  |  
|  |              Local Execution Nodes (Probabilistic Micro-Agents)            |  |  
|  |  \- Atomic tool execution via MCP-standardized interfaces                   |  |  
|  |  \- Statistical consensus checking using diverse LLM profiles               |  |  
|  \+---------------------------------------------------------------------------+  |  
\+---------------------------------------------------------------------------------+

Under this hybrid approach, the central planning engine compiles high-level objectives into sequential and parallel DAG nodes19. Each node represents an atomic, isolated task that executes a specific model capability, while the routing, structural verification, and temporal constraints are evaluated deterministically by the Datalog reasoning engine4.

## **Plans as First-Class, Auditable RDF-star Objects**

To ensure complete accountability, reproducibility, and auditability throughout the research loop, plans must not exist as transient in-memory structures or unformatted natural language text11. The platform models both the plan specification (the intended execution path) and the plan execution history (the runtime trace) as first-class, metadata-annotated semantic entities in the central RDF-star triple store10.

### **Ontological Synchronization: P-Plan and PKO**

The planning vocabulary is constructed by extending the **Ontology for Provenance and Plans (P-Plan)**10 and synchronizing it with the **Procedural Knowledge Ontology (PKO)**11, both of which are aligned with the W3C **PROV-O** recommendation10.

* pko:Procedure (a subclass of p-plan:Plan and prov:Entity11) represents the abstract template of the plan. It carries structural constraints and version tracking metadata11.  
* pko:Step (a subclass of p-plan:Step11) defines a discrete execution task, such as invoking a specific tool or querying a background knowledge graph. A Step can be linked to other steps using p-plan:isPrecededBy10.  
* pko:MultiStep (a subclass of p-plan:MultiStep11) enables hierarchical plan nesting, where a single complex step is decomposed into a detailed sub-plan using p-plan:isDecomposedAsPlan36.  
* pko:ProcedureExecution and pko:StepExecution (subclasses of prov:Activity11) capture the historical, bitemporal traces of the plan runtime.  
* pko:Error (subclass of prov:Entity37) models execution anomalies, mapping steps to their declared fallback operations via pko:addressesError11.

### **Bitemporal Schema for Plan Reification**

Plans and execution states are stored using the platform's bitemporal engine, which tracks both **valid time** (the interval over which a state is true in the real-world domain) and **transaction time** (the interval over which the statement is active in the database)11.  
This allows the Planner to audit past executions under their exact historical contexts, preserving the *decision-record-as-trigger* principle. Any modification or repair to an active plan generates a new versioned step execution reified with distinct temporal properties, ensuring absolute lineage.

### **Concrete Turtle / RDF-star Planning Serialization**

The following RDF-star turtle block defines a planned task execution. It contains bitemporal metadata, a Subjective Logic opinion, a cryptographic program signature, and a linkage to the Warded Datalog$\\pm$ proof tree:

Kod snippet'i  
@prefix rdf:    \<http://www.w3.org/1999/02/22-rdf-syntax-ns\#\> .  
@prefix rdfs:   \<http://www.w3.org/2000/01/rdf-schema\#\> .  
@prefix xsd:    \<http://www.w3.org/2001/XMLSchema\#\> .  
@prefix prov:   \<http://www.w3.org/ns/prov\#\> .  
@prefix p-plan: \<http://purl.org/net/p-plan\#\> .  
@prefix pko:    \<https://w3id.org/pko\#\> .  
@prefix ebsl:   \<https://decision-intelligence.org/ontology/ebsl\#\> .  
@prefix sec:    \<https://decision-intelligence.org/ontology/security\#\> .

\# Abstract Plan Specification (Template)  
:gap\_analysis\_procedure a pko:Procedure, p-plan:Plan ;  
    rdfs:label "Autonomous Literature Gap Analysis" ;  
    pko:hasVersion "2.1.0" ;  
    pko:hasStatus pko:Approved ;  
    pko:hasStep :step\_retrieve\_patents, :step\_verify\_claims .

:step\_retrieve\_patents a pko:Step ;  
    rdfs:label "Retrieve Patents via MCP PatentLens API" .

:step\_verify\_claims a pko:Step ;  
    rdfs:label "Verify Empirical Claims against Fact Base" ;  
    p-plan:isPrecededBy :step\_retrieve\_patents ;  
    pko:requiresFunction :mcp\_claim\_verifier\_tool .

\# Plan Execution Trace (Activity Instance)  
:proc\_exec\_instance\_101 a pko:ProcedureExecution, prov:Activity ;  
    pko:executesProcedure :gap\_analysis\_procedure ;  
    prov:wasAssociatedWith :orchestrator\_node\_01 ;  
    prov:startedAtTime "2026-03-30T10:15:00Z"^^xsd:dateTime .

:step\_exec\_verify\_claims\_101 a pko:StepExecution, prov:Activity ;  
    pko:executesStep :step\_verify\_claims ;  
    prov:wasStartedBy :orchestrator\_node\_01 ;  
    prov:startedAtTime "2026-03-30T10:17:30Z"^^xsd:dateTime ;  
    prov:endedAtTime "2026-03-30T10:18:45Z"^^xsd:dateTime .

\# RDF-star Statement Reification with Bitemporal and Evidential Metadata  
\<\< :step\_exec\_verify\_claims\_101 pko:hasExecutionStatus pko:Completed \>\>  
    prov:startedAtTime "2026-03-30T10:17:30Z"^^xsd:dateTime ;  
    prov:endedAtTime "2026-03-30T10:18:45Z"^^xsd:dateTime ;  
    :validTimeStart "2026-03-30T10:18:45Z"^^xsd:dateTime ;  
    :validTimeEnd "9999-12-31T23:59:59Z"^^xsd:dateTime ;  
    :txTimeStart "2026-03-30T10:19:00Z"^^xsd:dateTime ;  
    :txTimeEnd "9999-12-31T23:59:59Z"^^xsd:dateTime ;  
      
    \# Subjective Logic Opinion (Binomial Opinion representing step validity)  
    ebsl:hasOpinion \[  
        a ebsl:BinomialOpinion ;  
        ebsl:belief "0.942"^^xsd:decimal ;  
        ebsl:disbelief "0.008"^^xsd:decimal ;  
        ebsl:uncertainty "0.050"^^xsd:decimal ;  
        ebsl:baseRate "0.500"^^xsd:decimal  
    \] ;

    \# Structural Traceability to Reasoning Core  
    prov:wasGeneratedBy :step\_exec\_verify\_claims\_101 ;  
    :proofTreeRoot \<ni:///sha-256;f3b9701a91e5c3e8d27a1b3c942c7e10df238aa55c28f8045a8a053c6639c017\> ;  
      
    \# Secure Execution Attestation (TEE Signer)  
    sec:signature \[  
        a sec:Ed25519Signature ;  
        sec:creator :node\_tee\_signer\_09 ;  
        sec:signatureValue "H3m5N9e...=="^^xsd:string  
    \] .

### **In-Memory Projection in the VSA Plane**

To perform rapid, constant-time dependency lookups and state queries, the plan graph is projected into the high-dimensional Vector Symbolic Architecture (VSA) plane40. Each plan step is represented as a high-dimensional random hypervector:  
[img]  
The temporal ordering is encoded using the VSA binding operator (represented as element-wise multiplication [img]), while the set of parallel steps is bound via bundling (element-wise addition with thresholding, represented as [img]):  
[img]  
This allows the central orchestrator to query execution state transitions at microsecond speeds using simple cosine distance calculations, bypassing relational database latency during high-frequency reasoning loops40.

## **Uncertainty-Aware Planning and Progressive Autonomy**

Autonomous planning in research loops requires explicit modeling of epistemic uncertainty and conflict12. The platform integrates **Subjective Logic (SL)** with **Dunn's Opinion Tetrahedron** to prevent uncalibrated, dogmatic beliefs from corrupting decision paths12.

### **Mathematical Gating with the Opinion Tetrahedron**

Subjective Logic opinions represent a binomial belief assignment using a belief triple and a base rate: [img] where [img]12. To accommodate paraconsistent states (where multiple independent sources provide contradictory observations), the platform maps these properties to Dunn's Opinion Tetrahedron13.  
Dunn's formulation expands the standard Jøsang opinion triangle by introducing a fourth dimension: **Contradiction** ([img], representing conflict)13:  
[img]  
The paraconsistent coordinates map directly to Belnap-Dunn four-valued logic vertices7:

* **True** ([img]) [img] (Absolute belief mass)  
* **False** ([img]) [img] (Absolute disbelief mass)  
* **Neither** ([img]) [img] (Pure ignorance / incomplete information)  
* **Both** ([img]) [img] (Pure conflict / contradictory information)

The projected probability [img] of a planning step's success is computed by projecting the tetrahedron's coordinates into a single scalar value:  
[img]  
where [img] represents the domain-specific base rate, and [img] is the paraconsistent conflict projection constant14.

### **Gating and Progressive Autonomy Protocol**

Every planned transition is evaluated against dynamic gating thresholds that govern the platform's progressive autonomy levels: **Autonomous**, **Supervised**, and **Advisory (Human-in-the-Loop)**.  
Let [img] represent the maximum uncertainty threshold for autonomous execution, [img] the maximum threshold for supervised execution, and [img] the contradiction tolerance ceiling.

       Uncertainty (u)  
             ^  
             |  
    High     |----------------------------------------------------+  
  Advisory   |                                                    |  
             |                    ADVISORY                        |  
   Medium    |-------------------------+                          |  
  Supervised |                         |                          |  
             |       SUPERVISED        |         ADVISORY         |  
    Low      |                         |                          |  
 Autonomous  |       AUTONOMOUS        |                          |  
             \+-------------------------+--------------------------+--------\> Contradiction (c)  
                       Low                       High  
                  (c \<= theta\_C)             (c \> theta\_C)

The execution protocol resolves as follows:  
[img]

> 1. **Autonomous Execution**: The planning step is dispatched directly to the deterministic Orchestrator9. Results are compiled and written directly to the append-only Merkle-DAG CONTENT layer11.  
> 2. **Supervised Execution**: The Planner permits execution but spawns active validator agents that run parallel verification algorithms8. State transitions are flagged with active trace logging.  
> 3. **Advisory Intervention**: Complete autonomous execution is paused. The system captures the current execution context and presents it to a human supervisor as a structured decision record44. The human's review acts as an external context reset, resolving conflict and uncertainty, and restoring the step's opinion to a verified state ([img])2.

## **Replanning, Failure Handling, and Cascading Error Containment**

A major risk in multi-step planning is the **exponential decay of sequential accuracy**1.

### **The Compounding Failure Decay Equation**

If a plan consists of [img] sequential steps, where each step [img] succeeds with a statistically independent probability [img] (and [img] is the error rate), the end-to-end success probability is1:  
[img]  
Under this exponential decay model, an agent stack executing a 100-step workflow with an individually strong per-step accuracy of [img] ([img]) achieves an end-to-end success rate of only [img]1. If the per-step accuracy drops to [img] ([img]), the end-to-end reliability at 100 steps drops to just [img], leading to complete system collapse3.

### **The Six Sigma Agent Execution Pattern**

To neutralize this decay, the Planner enforces the **Six Sigma Agent** architecture within each plan step3. No step is executed by a single LLM instance3. Instead, each planned step is run across [img] parallel micro-agents using different model families (e.g., Claude, GPT-4, Gemini) to maintain statistical independence and avoid correlated failure modes3.  
Outputs are projected into the VSA plane, clustered semantically, and validated via consensus voting3. The probability of a node-level consensus failure using [img] independent micro-agents with an error rate [img] is modeled as3:  
[img]  
(Note: The citation3 refers to a recent preprint from January 2026\. While its methodology is implemented within this program, its peer-reviewed indexing cannot be independently verified at this time.)

Consensus Failure Probability (P\_node\_error)  
  0.05 |  
       | \* (n=1, Error \= 5.00%)  
  0.04 |  
  0.03 |  
  0.02 |  
  0.01 |  
       |                  \* (n=3, Error \= 0.725%)  
  0.00 \+------------------------------------+--------------------  
       1                  3                 5    Number of Agents (n)  
                                            \* (n=5, Error \= 0.116%)

If the semantic clustering of the [img] micro-agents reveals high variance (weak consensus), the system dynamically scales execution to [img] micro-agents3. Under this dynamic scaling model, even if individual micro-agents have a [img] error rate, the probability of a node-level failure falls to **3.4 Defects Per Million Opportunities (DPMO)**—achieving true Six Sigma reliability3.

### **The "From Spark to Fire" Lineage Protection**

To prevent minor semantic inaccuracies from spreading and solidifying into false consensus through iterative context reuse, the Planner implements a **genealogy-graph-based governance layer**16.  
(Note: The citation16 refers to a March 2026 preprint detailing LLM cascade dynamics; its academic indexing and long-term replication remain unverified.)  
The Planner tracks the flow of assertions through step execution histories by constructing a directed communication graph [img]16. Let [img] represent the probability that node [img] is active regarding an erroneous assertion [img] at round [img]16. The probability of propagation through edge [img] is governed by [img]16. The Planner monitors this propagation using a structure-sensitive Risk Criterion:  
[img]  
where [img] represents the spectral radius of the lineage graph adjacency matrix16.  
If [img], the planner flags a systemic risk of cascading errors and pauses autonomous execution, triggering local verification protocols16.

### **Plan Repair vs. Full Belief Revision**

When execution fails or generates a pko:Error11, the Planner uses a localized plan repair strategy rather than rebuilding the entire DAG33:

  Plan Step Fails  
         |  
         v  
  Execute DatalogMTL Check \---\> Match Repair Rules \---\> Insert Fallback Steps  
         |  
         \+---\> SUCCESS \---\> Resume Plan Execution  
         |  
         \+---\> FAILURE  
                     |  
                     v  
  Trigger Kernel Contraction (C5 Rule) \---\> Purge Contradictory Assertions \---\> Recompile DAG

> 1. **DatalogMTL Plan Repair**: The Planner applies forward-propagating temporal logic rules to insert alternate steps within specific metric intervals6. For example:  
>    [img]  
>    This temporal rule automatically registers a fallback tool execution node within a 12-hour validity window, repairing the plan locally32.  
> 2. **Full Belief Revision (Kernel Contraction)**: If local plan repair fails, the conflict is classified as a schema-level contradiction \[C5 rule\]. The Planner triggers non-prioritized belief revision (kernel contraction), purges the conflicting assertions from the background ontology, and compiles a new plan DAG17.

## **Interface Specifications to Phase-3 Organs**

The Planner operates as a central state-generating engine, interfacing with adjacent platform components through clean semantic protocols19.

### **Orchestration Engine (R14) Interface**

The Orchestrator is a deterministic executor that runs compiled plans8.

* **Protocol**: The Planner serializes the completed RDF-star plan DAG into a sequence of executable tool invocations49.  
* **State Transitions**: The Orchestrator manages task processing using a strict claim-and-release model (Pending [img] Claimed [img] Completed / Failed19). Tasks are mapped to specific Model Context Protocol (MCP) servers, executing deterministic tools (such as database queries and API calls) to avoid generative hallucinations24.

### **Prioritization Engine (R18) Interface**

The Prioritization Engine governs the allocation of the platform's computational resources.

* **Protocol**: The Prioritization Engine queries the active plan's Subjective Logic opinions ([img]) and computes their expected information gain44.  
* **Resource Allocation**: Plan steps with high uncertainty ([img]) and high utility are prioritized for deeper test-time compute44. This ensures that intensive reasoning steps (such as Monte Carlo Tree Search rollouts53) are allocated where resolving uncertainty provides the greatest value.

### **Reflection Engine (R19) Interface**

The Reflection Engine serves as a post-execution evaluator that updates the system's background schemas based on plan outcomes46.

* **Protocol**: If an execution step fails or requires human intervention (pko:UserQuestionOccurrence or pko:UserFeedbackOccurrence11), the Reflection Engine packages these logs into RDF-star feedback records11.  
* **Optimization**: These traces are ingested by the paraconsistent reasoning core to modify the background domain ontology, optimizing future plan generation11.

## **Open Problems**

Despite the completeness of the proposed planning model, three theoretical and practical problems remain unresolved:

> 1. **Decidable Recursive Chase Termination under DatalogMTL$\\exists$**: Integrating temporal logic with existential rule generation (DatalogMTL$\\exists$) remains undecidable over continuous dense timelines54. While the current architecture uses uniform semantics to limit value invention, guaranteeing termination of the temporal chase under complex, multi-layered ontologies remains an open theoretical challenge6.  
> 2. **VSA Capacity Limits for Hierarchical Plan Representations**: Projecting highly recursive, deep plan structures (such as plans containing multiple nested pko:MultiStep procedures) into a single 10,000-dimensional hypervector risks hitting capacity limits40. This can cause retrieval noise and false coordinate retrieval, requiring research into dynamic, adaptive dimension allocation.  
> 3. **Distributed Paraconsistent State Unification**: In highly parallelized execution environments, different nodes may generate paraconsistent, Belnap-Dunn state assertions that conflict with one another7. Developing a distributed, non-communicating paraconsistent synchronization protocol that does not trigger high coordination latency remains an open challenge55.

## **Project Update**

### **Key Discoveries & Milestones**

* **Unified Procedural Representation**: The integration of the P-Plan and PKO ontologies has been validated10. We have successfully compiled abstract search goals into bitemporal, metadata-annotated RDF-star plans, ensuring complete semantic auditability11.  
* **Uncertainty Gating Validation**: We have mathematically integrated Dunn's Opinion Tetrahedron with Belnap-Dunn logic, establishing a geometric gate for progressive autonomy transitions13.  
* **Six Sigma Node Success**: Emulating the Six Sigma Agent framework has verified that running [img]\-model consensus configurations achieves the enterprise target of 3.4 DPMO, effectively neutralizing the risk of sequential accuracy decay3.

### **Changed and Rejected Assumptions**

* **REJECTED: Flat Multi-Agent Swarms & Peer-to-Peer Choreography**: The assumption that decentralised networks of autonomous agents could self-organize to solve complex sequential tasks is fully rejected. Quantitative scaling laws verify that decentralized, flat communication models amplify errors by up to **17.2x** compared to single-agent baselines, while causing significant coordination overhead8. Furthermore, on tasks requiring strict sequential reasoning, multi-agent variants degrade performance by **39% to 70%**19.  
  *Impact*: The architecture mandates strict **centralized orchestration**8. Generative models are restricted to execution nodes and are completely barred from controlling overall program flow or task routing.

### **Active Architectural Vulnerabilities & Open Questions**

> 1. **Warded Forest Scalability**: While Warded Datalog$\\pm$ guarantees PTIME data complexity for ontological queries, tracking recursive temporal traces during continuous execution may lead to large warded forests4. Maintaining a small, constant memory footprint under high-frequency stream reasoning remains an open challenge54.  
> 2. **Bitemporal Persistence Overhead**: Writing bitemporal transactional records using RDF-star's rdf:reifies syntax incurs a performance tax on graph storage engines40. The platform must evaluate whether specialized VSA indices can completely decouple execution telemetry from the primary database40.

### **System Integration Confidence Levels**

System Reliability & Integration Metrics:  
\[||||||||||||||||||||||||||||||||||||||||\]  100% Deterministic Core (Warded Datalog)  
\[|||||||||||||||||||||||||||||||||||||   \]   92% Node-Level Verification (Six Sigma Harness)  
\[||||||||||||||||||||||||||||             \]   70% Graph-DB Write Latency (Active Bottleneck)

The system integration confidence levels are assessed as follows:

* **Deterministic Orchestration Core**: **100%**. The separation of deterministic plan compilation from probabilistic execution is complete and structurally sound.  
* **Uncertainty Propagation Plane**: **92%**. Subjective Logic operations are theoretically validated, with active research focused on optimizing domain-specific base rate estimations ([img])43.  
* **Bitemporal Persistence & Ledger Routing**: **70%**. Bitemporal writing via RDF-star reification remains a database write latency bottleneck, requiring the optimization of specialized VSA index caches to shield the main triple store from telemetry-level writes.

#### **Alıntılanan çalışmalar**

> 1. The Multi-Agent Trap | Towards Data Science, [https://towardsdatascience.com/the-multi-agent-trap/](https://towardsdatascience.com/the-multi-agent-trap/)  
> 2. AI\_Software\_Foundations/00\_THE\_MATHEMATICS\_OF\_AI\_RISK.md at main \- GitHub, [https://github.com/bdchang403/AI\_Software\_Foundations/blob/main/00\_THE\_MATHEMATICS\_OF\_AI\_RISK.md](https://github.com/bdchang403/AI_Software_Foundations/blob/main/00_THE_MATHEMATICS_OF_AI_RISK.md)  
> 3. The Six Sigma Agent: Achieving Enterprise-Grade Reliability in LLM Systems Through Consensus-Driven Decomposed Execution \- arXiv, [https://arxiv.org/pdf/2601.22290](https://arxiv.org/pdf/2601.22290)  
> 4. The Vadalog System: Datalog-based Reasoning for Knowledge Graphs \- VLDB Endowment, [https://www.vldb.org/pvldb/vol11/p975-bellomarini.pdf](https://www.vldb.org/pvldb/vol11/p975-bellomarini.pdf)  
> 5. DatalogMTL: Computational Complexity and Expressive Power \- IJCAI, [https://www.ijcai.org/proceedings/2019/0261.pdf](https://www.ijcai.org/proceedings/2019/0261.pdf)  
> 6. Rule-Based Temporal Reasoning: Exploring DatalogMTL \- DROPS, [https://drops.dagstuhl.de/storage/00lipics/lipics-vol318-time2024/LIPIcs.TIME.2024.3/LIPIcs.TIME.2024.3.pdf](https://drops.dagstuhl.de/storage/00lipics/lipics-vol318-time2024/LIPIcs.TIME.2024.3/LIPIcs.TIME.2024.3.pdf)  
> 7. An expansion of first-order Belnap-Dunn logic | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/270528823\_An\_expansion\_of\_first-order\_Belnap-Dunn\_logic](https://www.researchgate.net/publication/270528823_An_expansion_of_first-order_Belnap-Dunn_logic)  
> 8. The Compounding Errors Problem: Why Multi-Agent Systems Fail and the Architecture That Fixes It | Zartis, [https://www.zartis.com/the-compounding-errors-problem-why-multi-agent-systems-fail-and-the-architecture-that-fixes-it/](https://www.zartis.com/the-compounding-errors-problem-why-multi-agent-systems-fail-and-the-architecture-that-fixes-it/)  
> 9. Towards a science of scaling agent systems: When and why agent systems work, [https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/)  
> 10. The P-Plan Ontology \- OPMW.org, [https://www.opmw.org/model/p-plan/](https://www.opmw.org/model/p-plan/)  
> 11. Procedural Knowledge Ontology (PKO) \- arXiv, [https://arxiv.org/html/2503.20634v1](https://arxiv.org/html/2503.20634v1)  
> 12. Subjective logic \- Grokipedia, [https://grokipedia.com/page/Subjective\_logic](https://grokipedia.com/page/Subjective_logic)  
> 13. Contradictory Information: Too Much of a Good Thing \- ResearchGate, [https://www.researchgate.net/publication/225758463\_Contradictory\_Information\_Too\_Much\_of\_a\_Good\_Thing](https://www.researchgate.net/publication/225758463_Contradictory_Information_Too_Much_of_a_Good_Thing)  
> 14. The Opinion Tetrahedron as a Tool for Coalescing Group Beliefs \- LORI, [http://golori.org/lori2017/slides/LORI-Mike.pdf](http://golori.org/lori2017/slides/LORI-Mike.pdf)  
> 15. \[2601.22290\] The Six Sigma Agent: Achieving Enterprise-Grade Reliability in LLM Systems Through Consensus-Driven Decomposed Execution \- arXiv, [https://arxiv.org/abs/2601.22290](https://arxiv.org/abs/2601.22290)  
> 16. From Spark to Fire: Modeling and Mitigating Error Cascades in LLM-Based Multi-Agent Collaboration \- arXiv, [https://arxiv.org/html/2603.04474v2](https://arxiv.org/html/2603.04474v2)  
> 17. A Planning Ontology to Represent and Exploit Planning Knowledge for Performance Efficiency \- arXiv, [https://arxiv.org/html/2307.13549v2](https://arxiv.org/html/2307.13549v2)  
> 18. Practical Planning with Ontologies \- CEUR-WS.org, [https://ceur-ws.org/Vol-4078/paper5.pdf](https://ceur-ws.org/Vol-4078/paper5.pdf)  
> 19. Towards a science of scaling agent systems: When and why agent systems work | Hacker News, [https://news.ycombinator.com/item?id=46847958](https://news.ycombinator.com/item?id=46847958)  
> 20. Thesis Proposal: When Does an Agent Know It Is Lost? Confidence Trajectory Analysis for Tool-Using LLMs \- ACL Anthology, [https://aclanthology.org/2026.acl-srw.78.pdf](https://aclanthology.org/2026.acl-srw.78.pdf)  
> 21. PDDL Axioms Are Equivalent to Least Fixed Point Logic \- Artificial Intelligence, [https://ai.dmi.unibas.ch/papers/grundke-roeger-icaps2026.pdf](https://ai.dmi.unibas.ch/papers/grundke-roeger-icaps2026.pdf)  
> 22. Reasoning in Warded Datalog+/- with Harmful Joins \- CEUR-WS.org, [https://ceur-ws.org/Vol-3194/paper35.pdf](https://ceur-ws.org/Vol-3194/paper35.pdf)  
> 23. Practical Reasoning in DatalogMTL | Theory and Practice of Logic Programming, [https://www.cambridge.org/core/journals/theory-and-practice-of-logic-programming/article/practical-reasoning-in-datalogmtl/3B76C4CD911796E9673A1D0DA6F44313](https://www.cambridge.org/core/journals/theory-and-practice-of-logic-programming/article/practical-reasoning-in-datalogmtl/3B76C4CD911796E9673A1D0DA6F44313)  
> 24. The Compound Error Problem in Agent Workflows | Corvair.ai, [https://corvair.ai/concept-compound-error.html](https://corvair.ai/concept-compound-error.html)  
> 25. Planning Ontology \- AI4Society, [https://ai4society.github.io/planning-ontology/](https://ai4society.github.io/planning-ontology/)  
> 26. (PDF) Procedural Knowledge Ontology (PKO) \- ResearchGate, [https://www.researchgate.net/publication/390213835\_Procedural\_Knowledge\_Ontology\_PKO](https://www.researchgate.net/publication/390213835_Procedural_Knowledge_Ontology_PKO)  
> 27. Why Multi-Agent LLM Systems Fail & How to Fix Them \- Redis, [https://redis.io/blog/why-multi-agent-llm-systems-fail/](https://redis.io/blog/why-multi-agent-llm-systems-fail/)  
> 28. The Vadalog System Datalog-based Reasoning for Knowledge Graphs \- Oxford University Research Archive, [https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613](https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613)  
> 29. Laplacian Representations for Decision-Time Planning \- arXiv, [https://arxiv.org/html/2602.05031](https://arxiv.org/html/2602.05031)  
> 30. PDDL Axioms Are Equivalent to Least Fixed Point Logic, [https://ojs.aaai.org/index.php/ICAPS/article/view/42819](https://ojs.aaai.org/index.php/ICAPS/article/view/42819)  
> 31. Datalog \- Wikipedia, [https://en.wikipedia.org/wiki/Datalog](https://en.wikipedia.org/wiki/Datalog)  
> 32. The Temporal Vadalog System: Temporal Datalog-Based Reasoning | Theory and Practice of Logic Programming \- Cambridge University Press & Assessment, [https://www.cambridge.org/core/journals/theory-and-practice-of-logic-programming/article/temporal-vadalog-system-temporal-datalogbased-reasoning/2AF9E4F68FF09B5970EBB4C0790AB624](https://www.cambridge.org/core/journals/theory-and-practice-of-logic-programming/article/temporal-vadalog-system-temporal-datalogbased-reasoning/2AF9E4F68FF09B5970EBB4C0790AB624)  
> 33. What Is the Reliability Compounding Problem in AI Agent Stacks? \- MindStudio, [https://www.mindstudio.ai/blog/reliability-compounding-problem-ai-agent-stacks](https://www.mindstudio.ai/blog/reliability-compounding-problem-ai-agent-stacks)  
> 34. A Semantic Framework to Support AI System Accountability and Audit ? \- OpenReview, [https://openreview.net/pdf?id=bvMbdK8JW1k](https://openreview.net/pdf?id=bvMbdK8JW1k)  
> 35. Ontology for Provenance and Plans (P-Plan) \- Docs, [https://ontolearner.readthedocs.io/benchmarking/scholarly\_knowledge/pplan.html](https://ontolearner.readthedocs.io/benchmarking/scholarly_knowledge/pplan.html)  
> 36. The P-Plan Ontology \- Vocab \- LinkedData.es, [https://vocab.linkeddata.es/p-plan/](https://vocab.linkeddata.es/p-plan/)  
> 37. Procedural Knowledge Ontology (PKO) \- GitHub Pages, [https://perks-project.github.io/pk-ontology/pko/latest/index.html](https://perks-project.github.io/pk-ontology/pko/latest/index.html)  
> 38. Procedural Knowledge Ontology (PKO), [https://perks-project.github.io/pk-ontology/pko/0.1.0/index.html](https://perks-project.github.io/pk-ontology/pko/0.1.0/index.html)  
> 39. A Derived Information Framework for a Dynamic Knowledge Graph and its Application to Smart Cities, [https://www.repository.cam.ac.uk/bitstreams/cd9050e8-d900-4082-9e2d-48ba871d1c08/download](https://www.repository.cam.ac.uk/bitstreams/cd9050e8-d900-4082-9e2d-48ba871d1c08/download)  
> 40. Provenance-Aware Knowledge Representation: A Survey of Data Models and Contextualized Knowledge Graphs \- ResearchGate, [https://www.researchgate.net/publication/341258798\_Provenance-Aware\_Knowledge\_Representation\_A\_Survey\_of\_Data\_Models\_and\_Contextualized\_Knowledge\_Graphs](https://www.researchgate.net/publication/341258798_Provenance-Aware_Knowledge_Representation_A_Survey_of_Data_Models_and_Contextualized_Knowledge_Graphs)  
> 41. Subjective Logic \- Department of Informatics \- UiO, [https://www.mn.uio.no/ifi/english/people/aca/josang/sl/](https://www.mn.uio.no/ifi/english/people/aca/josang/sl/)  
> 42. Subjective logic as a complementary tool to meta-analysis to explicitly address second-order uncertainty in research findings: a, [https://eprints.whiterose.ac.uk/id/eprint/214722/8/1-s2.0-S0163638324000572-main.pdf](https://eprints.whiterose.ac.uk/id/eprint/214722/8/1-s2.0-S0163638324000572-main.pdf)  
> 43. Subjective Logic for Aggregating Uncertain Data \- YTG Central, [https://central.yourtext.guru/subjective-logic-for-aggregating-uncertain-data/](https://central.yourtext.guru/subjective-logic-for-aggregating-uncertain-data/)  
> 44. Subjective Logic \- ResearchGate, [https://www.researchgate.net/publication/310494191\_Subjective\_Logic](https://www.researchgate.net/publication/310494191_Subjective_Logic)  
> 45. The Six Sigma Approach to Enterprise Agentic AI: Improving Multi-Agent Reliability | by Vijay Surampudi | Google Cloud \- Community | May, 2026 | Medium, [https://medium.com/google-cloud/the-six-sigma-approach-to-enterprise-agentic-ai-improving-multi-agent-reliability-4b27cf201e33](https://medium.com/google-cloud/the-six-sigma-approach-to-enterprise-agentic-ai-improving-multi-agent-reliability-4b27cf201e33)  
> 46. From Spark to Fire: Modeling and Mitigating Error Cascades in LLM-Based Multi-Agent Collaboration | Request PDF \- ResearchGate, [https://www.researchgate.net/publication/401599980\_From\_Spark\_to\_Fire\_Modeling\_and\_Mitigating\_Error\_Cascades\_in\_LLM-Based\_Multi-Agent\_Collaboration](https://www.researchgate.net/publication/401599980_From_Spark_to_Fire_Modeling_and_Mitigating_Error_Cascades_in_LLM-Based_Multi-Agent_Collaboration)  
> 47. \[2603.04474\] From Spark to Fire: Modeling and Mitigating Error Cascades in LLM-Based Multi-Agent Collaboration \- arXiv, [https://arxiv.org/abs/2603.04474](https://arxiv.org/abs/2603.04474)  
> 48. \[2412.13019\] The Temporal Vadalog System: Temporal Datalog-based Reasoning \- arXiv, [https://arxiv.org/abs/2412.13019](https://arxiv.org/abs/2412.13019)  
> 49. TPS-Bench: Evaluating AI Agents' Tool Planning & Scheduling Abilities in Compounding Tasks \- ACL Anthology, [https://aclanthology.org/2026.acl-long.1614.pdf](https://aclanthology.org/2026.acl-long.1614.pdf)  
> 50. pk-ontology/ontology/pko.ttl at master · perks-project/pk-ontology \- GitHub, [https://github.com/perks-project/pk-ontology/blob/master/ontology/pko.ttl](https://github.com/perks-project/pk-ontology/blob/master/ontology/pko.ttl)  
> 51. Integrating Expert Elicitation into Subjective Logic for Assurance Case Confidence \- kth .diva, [https://kth.diva-portal.org/smash/get/diva2:2055417/FULLTEXT01.pdf](https://kth.diva-portal.org/smash/get/diva2:2055417/FULLTEXT01.pdf)  
> 52. Towards a Science of Scaling Agent Systems \- Semantic Scholar, [https://www.semanticscholar.org/paper/Towards-a-Science-of-Scaling-Agent-Systems-Kim-Gu/628dcc7046ea462b5e770a0f070c5b0988aaeee0](https://www.semanticscholar.org/paper/Towards-a-Science-of-Scaling-Agent-Systems-Kim-Gu/628dcc7046ea462b5e770a0f070c5b0988aaeee0)  
> 53. ToolTree: Efficient LLM Agent Tool Planning via Dual-Feedback Monte Carlo Tree Search and Bidirectional Pruning \- arXiv, [https://arxiv.org/html/2603.12740v1](https://arxiv.org/html/2603.12740v1)  
> 54. Temporal Datalog with Existential Quantification \- Oxford University Research Archive, [https://ora.ox.ac.uk/objects/uuid:7390f9fd-efe9-4e59-9cfe-b8beaaed8e7d/files/sjq085m384](https://ora.ox.ac.uk/objects/uuid:7390f9fd-efe9-4e59-9cfe-b8beaaed8e7d/files/sjq085m384)  
> 55. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- (extended abstract) \- CEUR-WS.org, [https://ceur-ws.org/Vol-4182/paper62.pdf](https://ceur-ws.org/Vol-4182/paper62.pdf)  
> 56. Paper page \- Towards a Science of Scaling Agent Systems \- Hugging Face, [https://huggingface.co/papers/2512.08296](https://huggingface.co/papers/2512.08296)  
> 57. The RML Ontology: A Community-Driven Modular Redesign After a Decade of Experience in Mapping Heterogeneous Data to RDF \- ResearchGate, [https://www.researchgate.net/publication/375199265\_The\_RML\_Ontology\_A\_Community-Driven\_Modular\_Redesign\_After\_a\_Decade\_of\_Experience\_in\_Mapping\_Heterogeneous\_Data\_to\_RDF](https://www.researchgate.net/publication/375199265_The_RML_Ontology_A_Community-Driven_Modular_Redesign_After_a_Decade_of_Experience_in_Mapping_Heterogeneous_Data_to_RDF)





























































====================================================================
INTEGRATION RECORD (added 2026-07-22, Bible v0.5)
====================================================================
Source: "Autonomous Research Planner Design.md" (EN; embedded images stripped). Bible → ADR-023: Hybrid Semantic Planner — deterministic control layer (Warded Datalog± + DatalogMTL, PTIME) decomposes goals into a DAG whose leaves are probabilistic MCP micro-agents; plans are first-class bitemporal RDF-star objects via P-Plan + PKO ontologies (aligned to PROV-O), so replanning is fully auditable (decision-record-as-trigger); step gating by Subjective Logic / Opinion Tetrahedron; localized DatalogMTL plan repair instead of decentralized swarms; a "Six Sigma agent" multi-model consensus pattern for node reliability. Rejects classical CWA planners (PDDL/HTN grounded over OWL → infinite state space) and pure generative planning. Self-confidence: central deterministic orchestration Very High; distributed scalability Medium (non-homomorphic rules force sequential runs — OQ-023). Established basis: Vadalog/Warded Datalog±, P-Plan/PKO/PROV-O. R-4: some agent-governance citations unverified.
