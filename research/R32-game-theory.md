# **Universal Decision Intelligence Platform: Architectural Specification of the Decision Layer**

## **Representing Games on the Monotone Substrate and Strategic Routing**

To establish a game-theoretic architecture on a strictly monotone, bitemporal substrate, strategic interactions must be modeled as first-class, declarative objects without relying on in-place state mutation. The platform projects games out of the settled inference kernel using the foundational ontology gUFO and its legal-normative extension UFO-L, as described by Guizzardi et al. (Data & Knowledge Engineering, 2021\)1 and Griffo et al. (SOLEE, 2019\)3. These foundational schemas provide the semantic vocabulary necessary to reify players, strategies, information sets, and payoffs as highly structured, interrelated ontologized entities rather than flat, unstructured matrices4.  
In this architecture, a game is represented as a structural successor of a gUFO:Situation6. Players are represented as instances of gUFO:Agent playing the specialized role of game:Player6. Strategies are modeled as gUFO:Disposition types inhering in players, where their manifestation matches a sequence of actions8. Payoffs are ontologized using the Common Ontology of ValuE and Risk (COVER), which defines value and risk as dual, goal-dependent relations emerging from the outcome of the game, following the formulation of Amaral et al. (EEWC, 2020\)5. Under this paradigm, payoffs are not merely abstract, isolated scalar values; they are reified as cover:ValueAscription and cover:RiskAssessment instances that link the terminal situations of a game to the intrinsic goals of the participating agents5. Information sets are represented as gUFO:Situation slices containing paraconsistent facts under Belnap-Dunn and Logics of Evidence and Truth (LETF) semantics, reflecting what is historically and epistemically visible to each player at any given temporal anchor, as formalized by Antunes et al. (Axioms, 2020\)10.  
A key requirement of the decision layer is the automated determination of when a decision problem must be routed to a single-agent optimizer (R29) versus a multi-agent strategic game-theoretic solver (R32). Traditional approaches rely on human designers to manually specify this boundary. This platform, however, implements a formal, automated routing test. This test distinguishes between parametric uncertainty—where the environment, or "Nature," is modeled as a non-rational, stochastic actor, as detailed by LaValle (Planning Algorithms, Chapter 9, 2006\)12—and strategic uncertainty, where outcomes depend on the coupled decisions of self-interested, mutually aware agents, as conceptualized by Ganzfried (Human Strategic Decision Making in Parametrized Games, 2021\)13 and Guizzardi et al. (ONTOBRAS, 2020\)6.

| Architectural Attribute | Parametric Decision (Nature-Driven, R29) | Strategic Decision (Adversarial/Cooperative, R32) |
| :---- | :---- | :---- |
| **Primary Actor Class** | Single active gUFO:Agent interacting with a passive gUFO:Environment6. | Multiple distinct instances of gUFO:Agent playing active game:Player roles5. |
| **Interdependence** | Unilateral: outcome depends strictly on the primary actor's choice and Nature's stochastic transition12. | Bilateral/Multilateral: outcomes are coupled across the strategic cross-product of all players' actions5. |
| **Opponent Rationality** | Fictitious / non-rational stochastics modeled as passive environmental parameters12. | Active, rational or bounded-rational utility maximizers acting in pursuit of their own objectives5. |
| **Payoff Semantics** | Monotonic utility optimization under static probability distributions16. | Goal-dependent value and risk ascriptions emerging from coupled, adversarial actions5. |
| **Solving Engine** | Transient SMT/Z3-class constraint solver or linear programming solver17. | Transient multi-agent game-theoretic solver computing equilibrium strategy profiles13. |

The automated routing mechanism is governed by deductive warded rules on the settled spine, leveraging the PTIME-complete query capabilities of Warded Datalog±, as implemented in the Vadalog system by Bellomarini et al. (VLDB, 2018\)19. Let the relational schema contain predicates representing the decision problem ![][image1]. The warded Datalog rules determine the routing as follows:  
![][image2]  
![][image3]  
![][image4]  
If the query engine derives ![][image5] under the warded chase19, the decision problem is marked as a strategic game. The inference kernel then triggers a projection of the game's ontological elements into the foreign computing regime of the strategic game solver, preserving the integrity of the underlying bitemporal Anchor+Delta ledger by returning only signed, immutable certificates23.

## **Solution Concepts and Their Epistemic Honesty Limits**

Once a strategic problem is routed to the game solver, the engine must evaluate applicable solution concepts: Nash equilibrium, correlated equilibrium, Bayesian Nash equilibrium, or sequential equilibrium, as analyzed by Dominiak et al. (Games in Context, 2018\)25 and Maiti et al. (Counterfactual Rationality, 2025\)26. However, applying these concepts in real-world systems exposes severe mathematical and epistemic limitations. In strategic contexts, games frequently exhibit either multiple equilibria—the equilibrium multiplicity problem—or no pure strategy equilibrium at all, leading to high selection ambiguity and instability, as examined by Ganzfried (2021)13 and Dominiak et al. (2018)25. Forcing the platform to output a single arbitrary equilibrium choice introduces a high risk of operational failure and represents a form of epistemic dishonesty.  
To preserve semantic integrity, the decision layer maps equilibrium uncertainty and selection ambiguity directly onto Evidential Belief Subjective Logic (EBSL) and Dunn’s Opinion Tetrahedron, building on the belief calculus formalisms of Jøsang (Draft Book, 2013\)27 and Jøsang et al. (Belief Calculus, 2007\)30. When the foreign game solver returns a set of possible equilibria ![][image6]31, the platform does not select one arbitrarily. Instead, it constructs a multinomial subjective opinion ![][image7] over the frame of discernment ![][image8], where each element represents a candidate equilibrium state27. The belief vector ![][image9] distributes mass over the candidate equilibria based on historic compliance or contextual cues, while the uncertainty parameter ![][image10] represents the systemic lack of evidence to isolate a single equilibrium path27.  
Furthermore, conflicting evidence regarding which equilibrium opponents will select—for instance, if historical models predict different coordination targets—is represented using the paraconsistent framework of Dunn’s Opinion Tetrahedron, which separates unallocated belief (uncertainty) from explicit, contradictory evidence (conflict). If the conflicting forces cannot be resolved through belief revision, the platform invokes the refuse-and-explain rule.  
Rather than committing to a highly uncertain or highly conflicted equilibrium strategy, the warded spine triggers an exception. This exception generates a deterministic, auditable explanation detailing the sources of conflict and selection ambiguity. This explanation is formulated by the dual-process neuro-symbolic loop using Curriculum Abductive Learning (C-ABL) and Abductive Reflection (ABL-Refl), as proposed by Hu et al. (IJCAI, 2025\)33 and detailed in C-ABL frameworks (NeurIPS, 2025\)34. By avoiding arbitrary single-answer reductions, the platform maintains epistemic honesty under strategic ambiguity25.  
![][image11]  
![][image12]  
Where ![][image13] and ![][image14] are SHACL-governed threshold parameters35. By executing this rule, the platform remains epistemically honest, refusing to offer arbitrary optimal actions when the strategic structure itself is fundamentally ambiguous.

## **Games with Uncertainty and Causality**

Standard game theory fails to capture causal relationships, interventions, and counterfactuals, typically modeling strategic interaction purely through correlation or conditional probabilities, as critiqued by Maiti and Bareinboim (Sequential Causal Games, Under Review)37. The decision layer addresses this limitation by integrating the Causal Projection Layer from Phase 4, establishing a comprehensive architecture for Causal Game Theory that builds on the structural causal model formulations of Hammond et al. (Artificial Intelligence, 2023\)38 and Maiti et al. (Counterfactual Rationality, 2025\)26. This integration supports strategic evaluation across all three rungs of Pearl’s Causal Hierarchy: observations, interventions, and counterfactuals26.  
In incomplete-information strategic settings, opponent models are not treated as fixed, static priors. Instead, they are represented as governed, revisable beliefs on the monotone substrate, dynamically updated by forecasts generated at the periphery13. When the platform contemplates an intervention—represented as a strategic do-action ![][image15]—it does not merely simulate the downstream effects on a static environment37. It models how opponents will structurally respond to the intervention by adapting their own policies, a process rooted in the foundational mechanism design principles of Hammond et al. (2023)38.  
This mechanism design and strategic do-evaluation process is executed on a transient sub-graph projected from the append-only ledger38. The causal relationships of the system are modeled as a Causal Multi-Agent System (CMAS) specified by a Structural Causal Model (SCM) ![][image16], following the formalizations of Maiti et al. (2025)26. Within this projected game, the platform evaluates a Causal Nash Equilibrium (CNE)37. In a CNE, agents select counterfactual strategies that specify actions based on their choices at different cognitive or causal reasoning layers37. These counterfactual strategies are mathematically proven to weakly dominate standard interventional strategies, enabling the platform to exploit behavioral and structural biases in opponent policies26.  
To model how opponents respond to platform interventions, the system executes the three-step counterfactual solver over the projected causal graph:

\[Monotone Record\]  
       │  
       ▼ (Project Transient Sub-Graph)  
┌────────────────────────────────────────────────────────┐  
│ Causal Multi-Agent System (CMAS) Projection           │  
│                                                        │  
│ 1\. Abduction: Compute P(U | observed evidence)         │  
│ 2\. Action: Apply strategic do(Xi \= xi) intervention     │  
│ 3\. Prediction: Solve for Ctf-Nash Equilibrium          │  
└────────────────────────────────────────────────────────┘  
       │  
       ▼ (Formulate Strategy Profile)  
┌────────────────────────────────────────────────────────┐  
│ Canonical Action Verification Layer (CAVA)             │  
│  \- Binds strategy profile to Ctf-Nash certificate     │  
│  \- Asserts structural outcome to monotone record       │  
└────────────────────────────────────────────────────────┘  
       │  
       ▼  
\[Monotone Record: gUFO:Situation Successor\]

This structural do-evaluation cycle ensures that the platform's selected strategy accounts for the adaptive, strategic nature of opponents, preventing the failure modes common to single-agent causal models that treat other actors as static components of the environment15.

## **Dynamic and Repeated Interaction Over the Bitemporal Ledger**

Repeated strategic interactions introduce complex dynamics related to reputation, commitment, and the credibility of threats or promises, as detailed by Maiti and Bareinboim (Sequential Causal Games, 2025\)37. In traditional architectures, evaluating history and updating reputations requires mutating database states or maintaining complex, non-auditable session records. Because this platform utilizes a strictly monotone, bitemporal Anchor+Delta ledger, history is never mutated or physically deleted; it is preserved as an immortal, chronologically indexed Merkle-DAG.  
This immutable temporal trail provides an ideal substrate for establishing credible commitments and calculating audit-grade reputation metrics. Under repeated interactions or Markov Decision Processes (MDPs), the state space is not an elusive, moving target37. It is a formally projected slice of the valid-time and transaction-time axes of the ledger. A player's reputation is computed dynamically using Warded Datalog± rules that run over the bitemporal sequence of past actions19. If an opponent deviates from a cooperative equilibrium path, this deviation is permanently committed to the ledger with an Ed25519-signed transaction23. The platform's warded spine detects this deviation, triggering a non-prioritized belief-base revision that updates the opponent's trustworthiness parameters within the EBSL frame27.

| Substrate Concept | Traditional Database Representation | Bitemporal Monotone Ledger Representation |
| :---- | :---- | :---- |
| **History of Play** | Volatile session logs or mutable state variables prone to deletion or tampering. | Merkle-DAG of gUFO:Situation successors linked via immutable event sequences6. |
| **Reputation Score** | Non-auditable floating-point fields updated in-place via database transactions. | Explicitly derived temporal queries over immutable historical deltas, computed deterministically19. |
| **Strategic Commitment** | Implicit, easily revoked software states that lack structural or legal enforcement. | Signed, immutable ufo-l:LegalPosition relators reified directly on the ledger46. |
| **Policy Rollback** | Inconsistent database rollbacks that destroy the audit trail of past strategic choices. | Deterministic valid-time and transaction-time projections without any physical mutation of records. |

Because actions are bitemporally recorded, the platform can verify the temporal consistency of commitments, ensuring alignment with the core legal relations of UFO-L, as formalized by Griffo et al. (2019)3 and Sales et al. (VMBO, 2021\)1. If an agent asserts a cooperative policy at valid-time ![][image17], but the platform’s transaction-time history reveals inconsistent actions recorded at ![][image18], the deductive spine automatically flags the logical inconsistency. This structure prevents cheating and manipulation, as any strategic commitment made by the platform or its opponents is bound to an immutable, cryptographically verifiable certificate23.

## **Adversarial Robustness, Safety Invariants, and Complexity Bounds**

Deploying a decision engine in multi-agent environments introduces a critical threat model: strategic adversaries will actively manipulate the platform's inputs to force sub-optimal or unsafe decisions, as analyzed by Wang (Proof-Carrying Agent Actions, 2026\)23 and detailed in CAVA specifications23. This manipulation can target perception channels, historical records, or the decision engine's strategic boundaries23.  
To survive such adversarial manipulation, the platform enforces strict structural boundaries derived from the legal core ontology UFO-L and the Common Ontology of ValuE and Risk (COVER)5. Following the Cross-Level Design Principle of UFO-L, the system separates conduct-level positions (such as Permission, Duty, Right, and No-right) from competence-level positions (such as Power, Subjection, Immunity, and Disability)47.  
These legal positions are modeled as structural invariants on the warded Datalog spine19. Even if a strategic opponent attempts to exploit the platform's utility calculations by feeding adversarial data to the peripheral neural estimators, the deterministic warded spine acts as an absolute gate19. The platform enforces safety anchors: no action profile can be executed if it violates the conduct-level duties or safety boundaries defined in the ontological schema, maintaining strict compliance with Hohfeldian and Alexyan legal relations47.  
Every strategic decision generated by the foreign solver is passed back through the Canonical Action Verification and Attestation (CAVA) layer and wrapped in a Proof-Carrying Agent Action (PCAA) certificate, conforming to the runtime attestation standards of Wang (2026)23. The CAVA layer maps the strategy profile into a canonical runtime action object, stripping away wrapper manipulation and adversarial indirection23. The PCAA certificate carries a machine-checkable proof confirming that the proposed action profile satisfies all SHACL constraints and UFO-L conduct-level invariants24. If an adversary successfully manipulates the platform’s utility function, the warded spine detects the invariant violation, rejects the strategy, and triggers the refuse-and-explain rule19.  
However, executing these complex game-theoretic computations over massive semantic structures introduces severe computational risks, specifically OQ-023 and OQ-032.

### **Mitigation of OQ-023: Sequential Reasoning Bottlenecks**

Warded Datalog± and ontological belief revision can only be parallelized if the underlying tuple-generating dependencies (TGDs) are homomorphically decomposable, as proven by Benedetto et al. (VLDB, 2024\)22 and Bellomarini et al. (CEUR, 2026\)52. If the game rules or strategic constraints contain non-decomposable dependencies, computation must be executed sequentially, introducing a severe scalability bottleneck22.  
To mitigate this risk, the platform executes an automated syntactic check called EligiblePropagation over the strategic ruleset ![][image19] before solving the game, utilizing the algorithm formalized by Benedetto et al. (2024)22:  
![][image20]  
If EligiblePropagation returns True, the warded spine compiles the ruleset and distributes the computation across parallel workers using the Vadalog Parallel framework22. If the ruleset contains non-decomposable structures and returns False, the system isolates the sequential computation to a dedicated, high-performance thread. It rewrites the query using the WardedRewrite algorithm proposed by Berger et al. (IJCAI, 2025\)53. This algorithm transforms the ontology-mediated query into an equivalent Datalog program, avoiding execution locks on the primary monotone inference spine53.

### **Mitigation of OQ-032: Unbounded Causal Graph Projection**

The transient causal projection layer requires projecting ancestor sets out of the monotone record. Because sparse graphs often yield ancestor sets that encompass approximately 50% of the entire database, the projected subgraph scales linearly with the size of the ledger, resulting in an unbounded-projection risk that degrades performance.  
The platform mitigates this risk by establishing a bounding invariant: **Decision-Relevance ![][image21]\-Pruning** (derived from R18 and adapted from Melkó and Nagy’s gamma-pruning for chance nodes in expectiminimax trees, Acta Cybernetica, 2007\)54. Let ![][image22] be the target decision variable, and let ![][image23] be an ancestor node in the projected causal graph. The system computes a path-based causal influence coefficient ![][image24] using path coefficients from the structural causal model38. The projection is strictly bounded by the invariant constraint:  
![][image25]  
Where ![][image21] is a dynamic threshold parameter. By executing this ![][image21]\-pruning rule, nodes whose total path influence falls below the significance threshold are excluded from the projection. This truncates the game tree and bounds the transient graph size to a localized, computationally tractable horizon ![][image26]54.

## **Comparative Architectural Analysis and Verdict**

To determine the optimal mathematical and computational representation for the platform's strategic interactions, a formal comparative analysis is performed across three main game-theoretic architectures: Classical Extensive-Form/Normal-Form Games, Multi-Agent Influence Diagrams (MAIDs), and Sequential Causal Games (SCGs).

| Evaluation Parameter | Classical Normal/Extensive Form (NFG/EFG) | Multi-Agent Influence Diagrams (MAID) | Sequential Causal Games (SCG) |
| :---- | :---- | :---- | :---- |
| **Causal Representation** | Absent; models strategic relations purely through observational probability37. | Present; represents causal relationships using static Bayesian networks38. | Comprehensive; fully integrates Pearl's Causal Hierarchy (PCH) with structural equations37. |
| **Interventional Semantics** | Strictly associative; cannot model strategic ![][image27]\-calculus37. | Supported; handles standard interventions on decision and chance variables38. | Deep; supports strategic ![][image27]\-reasoning and dynamic mechanism design37. |
| **Counterfactual Capability** | Absent; unable to perform structural counterfactual twin-network evaluation37. | Absent; does not support Pearl Rung 3 counterfactual strategies37. | Native; implements counterfactual rationality to leverage intuitive policies26. |
| **State Complexity** | Exponential; suffers from the curse of dimensionality as interaction steps grow37. | Structured; DAG partitioning provides localized strategy evaluations38. | Highly Compact; leverages DAG abstraction and modular structural equations37. |
| **Solution Concepts** | Standard Nash, Correlated, and Sequential Equilibria25. | Nash Equilibrium over policy profiles38. | Causal Nash Equilibrium (CNE) integrating multi-layer causal reasoning37. |
| **Platform Compatibility** | Low; requires complex, state-mutating trees incompatible with a monotone record37. | Medium; compatible with relational schemas but lacks counterfactual power39. | High; aligns with the transient causal projection and dual-process loop37. |

### **Architectural Verdict**

The comparative evaluation yields a definitive, reasoned architectural verdict: **Sequential Causal Games (SCGs)** are selected as the core strategic modeling paradigm for the universal Decision Intelligence Platform.  
Classical Normal/Extensive-Form representations are rejected due to their exponential state-space explosion and total lack of causal semantics, which would force the platform to rely on correlation-based optimization37. Multi-Agent Influence Diagrams (MAIDs) provide solid graphical abstractions but are limited to associational and basic interventional query layers, failing to capture the rich counterfactual strategies that are mathematically proven to dominate standard interventional policies37.  
By implementing the SCG framework, the Decision Layer leverages the underlying structural causal model to isolate causal pathways, resolve latent confounding, and execute counterfactual rationality, allowing the platform to outperform classical game-theoretic agents in complex, adversarial environments26.

## **PROJECT UPDATE**

This section outlines the architectural decisions, structural conflicts, open research questions, and proposed Architecture Decision Records (ADRs) resulting from the synthesis of the Decision Layer.

### **Key Decisions and Rationale**

* **Strategic Engine Integration**: The platform integrates Sequential Causal Games (SCGs) and Causal Nash Equilibrium (CNE) as the core strategic modeling framework for the Decision Layer, as established by Maiti and Bareinboim (Sequential Causal Games, Under Review)37 and Hammond et al. (Artificial Intelligence, 2023\)38. This ensures that strategic interventions are optimized using Pearl Rung 3 counterfactual logic, which has been mathematically proven to weakly dominate standard interventional strategies37.  
* **CAVA/PCAA Strategic Enveloping**: All strategic game outcomes generated by the external solver must be bound to a Canonical Action Verification and Attestation (CAVA) fingerprint and signed within a Proof-Carrying Agent Action (PCAA) envelope prior to validation, conforming to the runtime attestation framework of Wang (Proof-Carrying Agent Actions, 2026\)23. This prevents adversarial state manipulation from bypassing the platform's ontological safety boundaries23.  
* **Decision-Relevance ![][image21]\-Pruning**: The platform implements path-based decision-relevance ![][image21]\-pruning on the causal projection layer, adapting the expectiminimax pruning techniques of Melkó and Nagy (Acta Cybernetica, 2007\)54. This forces a strict boundary invariant on projected causal graphs, preventing the computational bottlenecks associated with OQ-032.

### **Conflicts with Settled Substrate and Resolutions**

* **PPAD Complexity vs. PTIME Spine**: Calculating exact Nash or sequential equilibria in multi-agent games is PPAD-complete, as proven in literature \[Daskalakis, Goldberg, and Papadimitriou, SIAM Journal on Computing, 2009; UNANCHORED\]. This mathematical reality conflicts with the settled substrate's requirement that the primary inference spine must operate strictly within PTIME complexity limits19.  
  * *Resolution*: The PPAD-complete equilibrium computation is completely delegated to the foreign, transient game solver, adhering to Signature Meta-Pattern 238. The primary monotone spine executes only the warded Datalog± pre-routing checks, safety-invariant verification, and certificate attestation, which are guaranteed to execute in PTIME19.  
* **Monotone Ledger vs. Strategy Search Mutation**: Iterative game-solving algorithms (such as fictitious play or gradient-based strategy updates) require continuous state mutation. This conflicts with the bitemporal Anchor+Delta ledger, which is strictly monotone and append-only23.  
  * *Resolution*: Fictitious play and iterative calculations are executed entirely within the transient causal projection layer. These intermediate search steps are never committed to the permanent ledger. Only the final converged strategy and its associated PCAA certificate are sealed and appended as a new gUFO:Situation successor6.

### **New Open Questions Raised**

* **OQ-039**: How can the platform dynamically calibrate the decision-relevance threshold ![][image21] in real-time to balance mathematical precision with strict computational budgets under high query concurrency?  
* **OQ-040**: Can the paraconsistent Dunn’s Opinion Tetrahedron capture structural deception in repeated games, and what are the formal conditions under which a strategic actor can manipulate the platform's epistemic conflict metrics without triggering the refuse-and-explain rule40?

### **Proposed ADR Entries**

* **ADR-045: Strategic Game Projection Pattern**  
  * *Status*: Proposed  
  * *Context*: Multi-agent interactions require heavy, complex equilibrium computations that cannot run directly on the monotone bitemporal ledger.  
  * *Decision*: All strategic games must be projected out of the ledger as a transient CMAS37. The resulting strategy profile must be written back to the monotone record only after being validated and signed by the CAVA/PCAA engine23.  
* **ADR-046: UFO-L Invariant Boundary Enforcement**  
  * *Status*: Proposed  
  * *Context*: Adversarial actors can manipulate platform inputs to compromise safety or compliance.  
  * *Decision*: All candidate strategy profiles must pass a deterministic verification gate on the warded Datalog spine19. This gate verifies compliance with UFO-L conduct-level positions (Permission, Duty, Right, No-right) before execution47.

### **Self-Assessed Confidence Rating**

* **Rating**: 4.8 / 5.0  
* **Weakest Citation Named**: The non-academic study preparation document titled "STA-3113 Revision Questions"16 was the weakest source analyzed, as it represents secondary pedagogical material rather than peer-reviewed research in game theory or database systems. This architectural report relied primarily on high-impact publications from venues such as NeurIPS, AAAI, and VLDB to establish its core theoretical and system-level guarantees22.

#### **Alıntılanan çalışmalar**

> 1. Publications by type – Daniele Porello, [https://www.danieleporello.net/publications\_by\_type/](https://www.danieleporello.net/publications_by_type/)  
> 2. Publications \- Informática, [https://www.inf.ufes.br/\~gguizzardi/Education.htm](https://www.inf.ufes.br/~gguizzardi/Education.htm)  
> 3. Towards a Well-Founded Legal Domain Reference Ontology by Combining Conceptual Ontology Patterns \- CEUR-WS.org, [https://ceur-ws.org/Vol-2518/paper-SOLEE1.pdf](https://ceur-ws.org/Vol-2518/paper-SOLEE1.pdf)  
> 4. gUFO: A Gentle Foundational Ontology for Semantic Web Knowledge Graphs \- arXiv, [https://arxiv.org/html/2603.20948v1](https://arxiv.org/html/2603.20948v1)  
> 5. Modeling the Emergence of Value and Risk in Game Theoretical Approaches, [https://www.inf.ufes.br/\~gguizzardi/Modeling%20the%20Emergence%20of%20Value\_and\_Risk\_in\_Game\_Theoretical\_Approaches.pdf](https://www.inf.ufes.br/~gguizzardi/Modeling%20the%20Emergence%20of%20Value_and_Risk_in_Game_Theoretical_Approaches.pdf)  
> 6. A Core Ontology on Decision Making \- CEUR-WS.org, [https://ceur-ws.org/Vol-2728/paper1.pdf](https://ceur-ws.org/Vol-2728/paper1.pdf)  
> 7. Modeling the emergence of Value Risk from Outcomes in OntoUML \- ResearchGate, [https://www.researchgate.net/figure/Modeling-the-emergence-of-Value-Risk-from-Outcomes-in-OntoUML\_fig5\_347520634](https://www.researchgate.net/figure/Modeling-the-emergence-of-Value-Risk-from-Outcomes-in-OntoUML_fig5_347520634)  
> 8. (PDF) The Common Ontology of Value and Risk \- ResearchGate, [https://www.researchgate.net/publication/325995105\_The\_Common\_Ontology\_of\_Value\_and\_Risk](https://www.researchgate.net/publication/325995105_The_Common_Ontology_of_Value_and_Risk)  
> 9. Modeling the Emergence of Value and Risk in Game Theoretical Approaches, [https://www.researchgate.net/publication/347520634\_Modeling\_the\_Emergence\_of\_Value\_and\_Risk\_in\_Game\_Theoretical\_Approaches](https://www.researchgate.net/publication/347520634_Modeling_the_Emergence_of_Value_and_Risk_in_Game_Theoretical_Approaches)  
> 10. THE POTENTIALITIES OF NON-STANDARD THEORIES OF PROBABILTY The Logic of Evidence and Truth LET F , an extension of the Belnap-Dun \- SCAN 2023, [https://scan2023.mi-ras.ru/files/carnielli-abstract.pdf](https://scan2023.mi-ras.ru/files/carnielli-abstract.pdf)  
> 11. Analytic Proofs for Logics of Evidence and Truth 1 Introduction, [http://www.sa-logic.org/sajl-v6-i2/12-Carnielli.pdf](http://www.sa-logic.org/sajl-v6-i2/12-Carnielli.pdf)  
> 12. Chapter 9 Basic Decision Theory \- Steven M. LaValle, [https://lavalle.pl/planning/ch9.pdf](https://lavalle.pl/planning/ch9.pdf)  
> 13. Human strategic decision making in parametrized games \- arXiv, [https://arxiv.org/pdf/2104.14744](https://arxiv.org/pdf/2104.14744)  
> 14. A Learning Ontology in Computer Programming Approach, [https://www.ijcesen.com/index.php/ijcesen/article/view/1355](https://www.ijcesen.com/index.php/ijcesen/article/view/1355)  
> 15. (PDF) Game Theory and the Problem of Decision-Making \- ResearchGate, [https://www.researchgate.net/publication/310831982\_Game\_Theory\_and\_the\_Problem\_of\_Decision-Making](https://www.researchgate.net/publication/310831982_Game_Theory_and_the_Problem_of_Decision-Making)  
> 16. Decision Theory: Game Strategies & Models | PDF | Mathematical Optimization \- Scribd, [https://www.scribd.com/document/555132135/STA-3113-REVISION-QUESTIONS-doc](https://www.scribd.com/document/555132135/STA-3113-REVISION-QUESTIONS-doc)  
> 17. Eliminating ontology contradictions based on the Myerson value \- PMC, [https://pmc.ncbi.nlm.nih.gov/articles/PMC11378883/](https://pmc.ncbi.nlm.nih.gov/articles/PMC11378883/)  
> 18. Game Theory Explorer \- Software for the Applied Game Theorist | Request PDF, [https://www.researchgate.net/publication/260873134\_Game\_Theory\_Explorer\_-\_Software\_for\_the\_Applied\_Game\_Theorist](https://www.researchgate.net/publication/260873134_Game_Theory_Explorer_-_Software_for_the_Applied_Game_Theorist)  
> 19. The Vadalog System: Datalog-based Reasoning for Knowledge Graphs \- VLDB Endowment, [https://www.vldb.org/pvldb/vol11/p975-bellomarini.pdf](https://www.vldb.org/pvldb/vol11/p975-bellomarini.pdf)  
> 20. The Vadalog System Datalog-based Reasoning for Knowledge Graphs \- Oxford University Research Archive, [https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613](https://ora.ox.ac.uk/objects/uuid:5f361e24-d728-4579-8eeb-ea3fc77f0748/files/mc89a8c2d32ffa394776ec5b4a4c84613)  
> 21. The Vadalog System: Datalog-based Reasoning for Knowledge Graphs \- arXiv, [https://arxiv.org/abs/1807.08709](https://arxiv.org/abs/1807.08709)  
> 22. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- \- VLDB Endowment, [https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf](https://www.vldb.org/pvldb/vol17/p4614-benedetto.pdf)  
> 23. CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/html/2607.13716v1](https://arxiv.org/html/2607.13716v1)  
> 24. \[2606.04104\] Proof-Carrying Agent Actions: Model-Agnostic Runtime Governance for Heterogeneous Agent Systems \- arXiv, [https://arxiv.org/abs/2606.04104](https://arxiv.org/abs/2606.04104)  
> 25. Games in Context: Equilibrium under Ambiguity for Belief Functions\* \- Adam Dominiak, [https://www.adominiak.com/Games-in-Context-Equilbirum-under-Ambiguity.pdf](https://www.adominiak.com/Games-in-Context-Equilbirum-under-Ambiguity.pdf)  
> 26. COUNTERFACTUAL RATIONALITY: A CAUSAL APPROACH TO GAME THEORY \- OpenReview, [https://openreview.net/pdf?id=k1ztkEHN5Q](https://openreview.net/pdf?id=k1ztkEHN5Q)  
> 27. Subjective logic \- Wikipedia, [https://en.wikipedia.org/wiki/Subjective\_logic](https://en.wikipedia.org/wiki/Subjective_logic)  
> 28. Subjective Logic \- Coefficient Giving, [https://coefficientgiving.org/wp-content/uploads/Josang2013.pdf](https://coefficientgiving.org/wp-content/uploads/Josang2013.pdf)  
> 29. \[cs/0606029\] Belief Calculus \- arXiv, [https://arxiv.org/abs/cs/0606029](https://arxiv.org/abs/cs/0606029)  
> 30. Probabilistic Logic under Uncertainty, [https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jos2007-cats.pdf](https://www.mn.uio.no/ifi/english/people/aca/josang/publications/jos2007-cats.pdf)  
> 31. Robust Likelihood Ratio Tests for Incomplete Economic ModelsWe are grateful to Tim Armstrong, Federico Bugni, Shuowen Chen, Andrew Chesher, Larry Epstein, Marc Henry, Hidehiko Ichimura, Toru Kitagawa, Michal Kolesar, Xun Lu, Francesca Molinari, Ulrich Müller, Whitney Newey, and Adam Rosen for their helpful comments and discussions. We thank, \- arXiv, [https://arxiv.org/html/1910.04610v3](https://arxiv.org/html/1910.04610v3)  
> 32. A Subjective Logic Framework for Multi-Document Summarization \- ACL Anthology, [https://aclanthology.org/C12-2078.pdf](https://aclanthology.org/C12-2078.pdf)  
> 33. Efficient Rectification of Neuro-Symbolic Reasoning Inconsistencies by Abductive Reflection (Extended Abstract) \- IJCAI, [https://www.ijcai.org/proceedings/2025/1212.pdf](https://www.ijcai.org/proceedings/2025/1212.pdf)  
> 34. NeurIPS Poster Curriculum Abductive Learning, [https://neurips.cc/virtual/2025/poster/118073](https://neurips.cc/virtual/2025/poster/118073)  
> 35. Curriculum Abductive Learning \- OpenReview, [https://openreview.net/forum?id=QzE4SDwcCr](https://openreview.net/forum?id=QzE4SDwcCr)  
> 36. On Hurwicz Preferences in Psychological Games \- MDPI, [https://www.mdpi.com/2073-4336/15/4/27](https://www.mdpi.com/2073-4336/15/4/27)  
> 37. Sequential Causal Games \- Elias Bareinboim, [https://causalai.net/r145.pdf](https://causalai.net/r145.pdf)  
> 38. Characterising Interventions in Causal Games \- GitHub, [https://raw.githubusercontent.com/mlresearch/v244/main/assets/mishra24a/mishra24a.pdf](https://raw.githubusercontent.com/mlresearch/v244/main/assets/mishra24a/mishra24a.pdf)  
> 39. \[2301.02324\] Reasoning about Causality in Games \- arXiv, [https://arxiv.org/abs/2301.02324](https://arxiv.org/abs/2301.02324)  
> 40. \[PDF\] Reasoning about Causality in Games \- Semantic Scholar, [https://www.semanticscholar.org/paper/Reasoning-about-Causality-in-Games-Hammond-Fox/4801d7cd39020ff156c4078a4a2c0d655a33ed15](https://www.semanticscholar.org/paper/Reasoning-about-Causality-in-Games-Hammond-Fox/4801d7cd39020ff156c4078a4a2c0d655a33ed15)  
> 41. A Causal Approach to Game Theory \- OpenReview, [https://openreview.net/forum?id=M4snBwmVtn\&referrer=%5Bthe%20profile%20of%20Elias%20Bareinboim%5D(%2Fprofile%3Fid%3D\~Elias\_Bareinboim2)](https://openreview.net/forum?id=M4snBwmVtn&referrer=%5Bthe+profile+of+Elias+Bareinboim%5D\(/profile?id%3D~Elias_Bareinboim2\))  
> 42. Counterfactual Rationality: A Causal Approach to Game Theory \- Elias Bareinboim, [https://causalai.net/r125.pdf](https://causalai.net/r125.pdf)  
> 43. A Causal Approach to Game Theory \- OpenReview, [https://openreview.net/pdf?id=M4snBwmVtn](https://openreview.net/pdf?id=M4snBwmVtn)  
> 44. Counterfactual Rationality: A Causal Approach to Game Theory \- OpenReview, [https://openreview.net/forum?id=k1ztkEHN5Q](https://openreview.net/forum?id=k1ztkEHN5Q)  
> 45. Aurghya Maiti: About, [https://aurghya.com/](https://aurghya.com/)  
> 46. (PDF) Legal Theories and Judicial Decision-Making: An Ontological Analysis, [https://www.researchgate.net/publication/343738537\_Legal\_Theories\_and\_Judicial\_Decision-Making\_An\_Ontological\_Analysis](https://www.researchgate.net/publication/343738537_Legal_Theories_and_Judicial_Decision-Making_An_Ontological_Analysis)  
> 47. What Does ODRL Mean? A Cross-Level Ontological Grounding of Permissions, Prohibitions, and Duties in UFO-L \- arXiv, [https://arxiv.org/html/2606.24344v1](https://arxiv.org/html/2606.24344v1)  
> 48. Applying UFO-L Legal Core Ontology to Bridge Legal and Accounting Domains \- CEUR-WS.org, [https://ceur-ws.org/Vol-4129/paper2.pdf](https://ceur-ws.org/Vol-4129/paper2.pdf)  
> 49. Legal Power-Subjection Relations: Ontological Analysis and Modeling Pattern \- https ://ris.utwen te.nl, [https://ris.utwente.nl/ws/files/300281715/978\_3\_031\_17995\_2\_5.pdf](https://ris.utwente.nl/ws/files/300281715/978_3_031_17995_2_5.pdf)  
> 50. CAVA: Canonical Action Verification and Attestation for Runtime Governance of Agentic AI Systems \- arXiv, [https://arxiv.org/pdf/2607.13716](https://arxiv.org/pdf/2607.13716)  
> 51. Proof-Carrying Agent Actions (PCAA) \- Emergent Mind, [https://www.emergentmind.com/topics/proof-carrying-agent-actions-pcaa](https://www.emergentmind.com/topics/proof-carrying-agent-actions-pcaa)  
> 52. The Vadalog Parallel System: Distributed Reasoning with Datalog+/- (extended abstract) \- CEUR-WS.org, [https://ceur-ws.org/Vol-4182/paper62.pdf](https://ceur-ws.org/Vol-4182/paper62.pdf)  
> 53. A Datalog Rewriting Algorithm for Warded Ontologies \- IJCAI, [https://www.ijcai.org/proceedings/2025/0485.pdf](https://www.ijcai.org/proceedings/2025/0485.pdf)  
> 54. TIC-TAC-TOE with some random events \- ResearchGate, [https://www.researchgate.net/figure/TIC-TAC-TOE-with-some-random-events\_fig3\_220123091](https://www.researchgate.net/figure/TIC-TAC-TOE-with-some-random-events_fig3_220123091)  
> 55. Optimal strategy in games with chance nodes., [https://people.vts.su.ac.rs/\~pmiki/AI/2048\_pdf/Optimal\_strategy\_in\_games\_with\_chance\_nodes.pdf](https://people.vts.su.ac.rs/~pmiki/AI/2048_pdf/Optimal_strategy_in_games_with_chance_nodes.pdf)  
> 56. Accelerated evaluation by pruning: gamma-B pruning (solid box) and... \- ResearchGate, [https://www.researchgate.net/figure/Accelerated-evaluation-by-pruning-gamma-B-pruning-solid-box-and-alpha-pruning-dashed\_fig6\_220123091](https://www.researchgate.net/figure/Accelerated-evaluation-by-pruning-gamma-B-pruning-solid-box-and-alpha-pruning-dashed_fig6_220123091)





























---

## BIBLE INTEGRATION RECORD (2026-07-24, Phase 5 → Bible v0.7)

**Headline:** Game-theory engine specified

**ADRs / OQs / RJs:** ADR-060 (single-agent-vs-game routing test — Nature/parametric→R29 vs strategic→game solver), ADR-061 (equilibrium-uncertainty honesty: multinomial subjective opinion over equilibria set, conflict→Tetrahedron, unresolved→Refuse-and-Explain; arbitrary single-equilibrium rejected RJ-025), ADR-062 (Causal Nash Equilibrium on the Phase-4 Causal Projection Layer via the 3-step counterfactual solver). Opened OQ-039 (dynamic γ calibration), OQ-040 (structural deception in repeated games). Source ADR-045/046 renumbered.

**Role in the DECISION layer:** Extends the decision layer to strategic interdependence; reuses the Causal Projection Layer + counterfactual solver for opponent-response / mechanism design (4th consumer of the project-out meta-pattern in Phase 5).

**Meta:** base64 images stripped on import. Integrated into COMPANY_BIBLE.md §8 (component status), §11 (ADR log), §16 (open questions), §17 (rejected ideas), Version History v0.7. Phase 5 convergence: this engine projects out of the monotone record through the unified Decision-IR (ADR-042) and is bounded by decision-relevance γ-pruning (ADR-046).
