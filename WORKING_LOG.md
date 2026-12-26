# Session Memory

## 2026-07-21
- Project started. User provided the project manifesto; saved as `MANIFESTO.md`.
- Project: long-term research program to design a universal Decision Intelligence Platform (knowledge graph + evidence + reasoning + decision layers; LLM is a late-stage component, not the product).
- Current phase: research/theory only. Implementation forbidden until the architecture is clear.
- Planned outputs: 5 research documents — (1) First Principles of Decision Intelligence, (2) Ontology & World Modeling, (3) Modern Data Infrastructure, (4) Next-Gen AI Architecture, (5) The Decision Intelligence Company of 2040.
- Working language with user: Turkish; documents in English.
- Governance Addendum appended to `MANIFESTO.md`: Company Bible as single source of truth, incremental versioning, ADR log, mandatory PROJECT UPDATE per research, Architecture Review per phase, full 7-phase / 50+ research roadmap.
- Created `COMPANY_BIBLE.md` v0.1: skeleton with seeded ADRs (001–003), open questions (OQ-001–009), v0 architecture weaknesses (no feedback loops, LLM-dependence of mid-pipeline, missing human verification layer).

## 2026-07-22
- User delivered Research 1–5 as 4 docx + 1 pdf (Downloads). Extracted to `research/R1..R5` (pandoc unavailable; used custom Python zipfile/XML extractor + PyMuPDF). R2/R4 are Turkish; formulas lost in extraction — originals in Downloads are the formula reference.
- Appended mandatory PROJECT UPDATE sections to all 5 research files; wrote `ARCHITECTURE_REVIEW_PHASE1.md`; advanced Bible to v0.2.
- Phase 1 closed. Key architecture: 4-layer world model (Content/Entity/Assertion/Decision) + cognitive cycle + governed reasoning engine + deterministic control layer on DIDP substrate.
- Biggest open fork: OQ-010 — RDF-star logical model (R2) vs VSA/hypergraph substrate (R5). Next: Phase 2, R6 (Universal Ontology Design), which must open by adjudicating conflicts C1/C2.
- All Phase-1 ADRs (004–009) are Provisional pending citation verification (risk R-1: sources are LLM deep-research outputs of mixed quality).
- Phase 2 Wave 1 delivered (R6 Universal Ontology Design, R7 Knowledge Graph Architecture, R12b RDF-star vs VSA). Extracted 3 docx → `research/R6,R7,R12b`, appended PROJECT UPDATEs, Bible → v0.3.
- **Main fork RESOLVED:** OQ-010/C1 → RDF-star = System of Record + VSA = compute/index plane (layered, retrieve-and-rerank). OQ-011/C2 → gUFO+UFO-L fixed upper ontology (weight 1.0) + governed learned layer. OQ-007 → bitemporal Anchor+Delta versioning. All three docs converged on RDF-star.
- New ADR-010..013 (+005a). New OQ-016 (future-dated/unverifiable citations: WorldDB/LogosKG/CLAUSE/PathHD/HygHD/Sutra), OQ-017 (record↔VSA consistency). New conflict C5: belief revision (R6) vs paraconsistent isolation (R7) — likely split by layer (schema vs facts). New risk R-4 (citation maturity); R-2 retired.
- Phase 2 Wave 2 delivered & integrated 2026-07-22 (Bible v0.4): R8 entity resolution, R9 extraction, R10 temporal, R11 provenance, R12 confidence ("Özet.docx"). All 5 → `research/`, integration records appended. `ARCHITECTURE_REVIEW_PHASE2.md` written.
- **C5 RESOLVED** (ADR-015, promoted to Accepted): Separation Rule — schema/TBox conflict → non-prioritized belief revision (kernel contraction); fact/ABox conflict → paraconsistent isolation. Four Wave-2 docs converged on this independently (strongest signal of the phase). **OQ-015 RESOLVED** (ADR-018): emergent provenance = proof trees from Warded Datalog± chase.
- New ADR-014..021. Key additions: 3-stage entity matcher (R8), hybrid neuro-symbolic extraction + 3-tier LLM degradation + MINE/MARL (R9), DatalogMTL/SirixDB/MAP21/R*-tree/TOKI/Dunn Opinion Tetrahedron (R10), Merkle+rdf-canon+rdf:reifies+ZKML spectrum (R11), SL/EBSL+e-CBF calibration (R12). New OQ-018..022. RJ-013..016.
- **PHASE 2 COMPLETE.** Prompts for Phase 3 given and run.
- Phase 3 Wave delivered & integrated 2026-07-22 (Bible v0.5): R13 planner, R14 orchestration, R15 retrieval, R16 verification, R17 gap detection, R18 prioritization, R19 reflection, R20 memory. Source files were .md with embedded base64 images → stripped via Python before reading. All 8 → `research/`, integration records appended. `ARCHITECTURE_REVIEW_PHASE3.md` written.
- Resolved: **OQ-008** (KG=System of Record vs LTM=decaying access), **OQ-012/C3** (Anchor-Delta: anchors immortal, deltas closed by transaction-time not deleted), **OQ-017** (double-buffered VSA↔record sync), **OQ-009** (whole autonomous loop). ADR-022..029 (028 reflection Accepted). New OQ-023..026. RJ-017..020.
- Signature pattern confirmed across all Phase 3 docs: "determinism wrapping probabilism" — deterministic Datalog/SHACL/Lean spine gating LLM organs at periphery via PCAA/CAVA proof-carrying certificates; compounding error eliminated. Cognitive cycle now closes end-to-end (decayed memory → re-learnable gap).
- Leading open risk: **OQ-023** sequential-scale — Warded Datalog± parallelizes only for homomorphically decomposable rules; belief revision + non-decomposable inference force single-node runs. Flag for Phase 5.
- **PHASE 3 COMPLETE.** **Roadmap restructured 2026-07-22 (RM-4, Bible v0.5.1)** after a GPT critique the user relayed and I largely endorsed: split old Phase 4 "Reasoning" into **Phase 4 Reasoning Kernel** (R21 Graph, R22 Neuro-Symbolic full-loop, R23 Causal + substrate-fit fork, R24 Constraint Solving, R25 Counterfactual) and **Phase 5 Decision Intelligence** (Decision Theory on S-VoPI, Probabilistic Forecasting [renamed from "Prediction"], Simulation w/ model family, Optimization, Multi-objective, Scenario/Strategic/Game Theory). Infra→Phase 6, Apps→7, Future→8. Rationale: reasoning≠decision, mirrors ASSERTION/DECISION split + First Principle #9. Causal+Counterfactual stay in Kernel as the reasoning→decision bridge (Pearl's ladder).
- New **OQ-027** = Phase 4's opening fork: can do-calculus/interventional + counterfactual semantics sit on our append-only monotonic Warded Datalog± record, or need a dedicated causal layer? Analogous to C1. R23 must adjudicate first. Also stresses OQ-023 (causal inference heavier than chase).
- Next: **Phase 4 Reasoning Kernel (R21–R25)**. When user brings Phase 4 context I write exact prompts.
- **Prototyping decision 2026-07-22 (ADR-030, Bible v0.5.2):** de-risking spikes now permitted (throwaway, one question each); product implementation still forbidden. Established that the implementation-level failure modes (substrate latency, VSA sync, planner LLM economics, named-system reality) CANNOT be learned from papers — it's time for empirical spikes, ideally before Phase 4 deepens (Phase 4 sits on the substrate). Spike plan S0–S3 seeded in Bible §14, cheapest-first. **NONE RUN YET** — S2 (VSA sync numpy test) was attempted but the user cancelled the run. Running spikes is the user's resource decision (which triplestore, LLM budget). S3 (planner economics) can only be analytical here — no external LLM API in this environment.
- Environment facts learned: Python 3.14 + PyMuPDF + python-docx available; pandoc/pdftoppm NOT installed; can't make external LLM API calls from here.
- Everything is on disk before compaction: COMPANY_BIBLE.md v0.5.2, MANIFESTO.md, ARCHITECTURE_REVIEW_PHASE1/2/3.md, research/R1..R20 + R12b, .wolf/anatomy.md + memory.md, persistent memory. Safe to compact.
- **Spikes S1 + S2 RUN 2026-07-22 (Bible v0.5.3).** duckdb pip-installed (1.5.5); numpy 2.4.2. Throwaway code in `spikes/`, raw logs `spikes/s1_results.txt` / `s2_results.txt`. **S1 (substrate latency, OQ-023):** 12.2M-edge decision-shaped graph in DuckDB, worst recursive query 0.59s, total 0.65s — raw scan/join is sub-second at 10⁷; "too slow to scan" fear killed. BUT OQ-023 STAYS OPEN — proxy is set-semantics BFS, does NOT test chase termination / non-decomposable rules / belief revision / RDF-star reification; risk relocated from storage to the *semantic reasoning* layer. **S2 (VSA fidelity, OQ-017/ADR-024):** D=10k capacity cliff ≈250–500 items/bundle (100% recall ≤250, 98% @500, 95% @1000, 86% @2000); churn drift EXACTLY 0 over 200k add/remove cycles → subtractive un-binding numerically exact → ADR-024 refined: hot-swap fires on live-set-size-vs-D (capacity), not on drift. **S3 (planner economics, analytical) DONE:** LLM calls/goal LOW/EXP/HIGH = 19/98/484; cost dominated by docs×extraction + claims×critics (DATA volume), NOT plan depth — because PCAA/CAVA cert checks are deterministic (0 LLM calls); naive LLM-judge design would push EXP ~98→~178. Bounded IFF deterministic-spine claim holds (a real LLM-API spike must verify). **S0 (citation reality, R-4/OQ-016) DONE cheaply (~3k tok not ~40k):** free triage (my Jan-2026 knowledge + doc citation anchors) + ONE web calibration call. Triage: underlying science 🟢 (Warded Datalog±, DatalogMTL, GHRR, conformal prediction, HDC/VSA, TorchHD, rdf-canon, Lean4, FeFET/RRAM PIM, Loihi2 — all real, strategy rests on these); named systems (WorldDB/LogosKG/CLAUSE/TOKI/PathHD/HygHD/Sutra/EG-VAR/S-VoPI/ConformalHDC) unplaceable from memory. Calibration: `arxiv.org/abs/2606.06240` → **TOKI is REAL** (Ziming Wang, 2026-06-04, GitHub). Flips prior: I couldn't place it because it postdates my cutoff, NOT confabulation. **R-4 softened**: fabrication hypothesis weakened → most named systems probably real-but-recent; verify remaining 9 at implementation gate, not now.
- **ALL FOUR SPIKES DONE 2026-07-22 (Bible v0.5.3). None killed the architecture.** Consolidated summary written to `spikes/RESULTS_SUMMARY.md`. Net: S1 killed "too slow to scan" fear but OQ-023 relocated to semantic layer (still open, leading Phase-5 risk); S2 refined ADR-024 (hot-swap = capacity trigger not drift, drift=0); S3 showed planner cost is data-bound not planner-bound (conditional on deterministic-spine claim, needs real-LLM-API spike later); S0 softened R-4. No ADR overturned. Standing debt: OQ-023 semantic-scale, S3 spine assumption, S0 remaining-9 verification.
- **Phase 4 prompts written 2026-07-22 → `PHASE4_RESEARCH_PROMPTS.md`** (R21 Graph, R22 Neuro-Symbolic full-loop, R23 Causal+OQ-027 fork, R24 Constraint Solving, R25 Counterfactual) + shared preamble carrying the settled substrate. **Dependency clarified for user: ONLY R25 depends on R23's verdict** (if R23→dedicated causal layer, R25 gets minor revision; if R23→same substrate, R25 runs as-is). R21/R22/R24 independent, no re-work risk, safe to run in parallel with R23. Recommended waves: R23 first → R21/R22/R24 parallel → R25 last. Awaiting user to run Wave 1 (R23) externally and bring the doc back.
- **Phase 4 Wave 1+2 INTEGRATED 2026-07-22 (Bible v0.5.4).** R21/R22/R23/R24 brought back as 4 .md (base64 images stripped again) → `research/R21-graph-reasoning.md`, `R22-neuro-symbolic-loop.md`, `R23-causal-reasoning.md`, `R24-constraint-reasoning.md`, each with a BIBLE INTEGRATION RECORD appended. **OQ-027 RESOLVED (ADR-031): dedicated Causal Projection Layer (Option B)** — record stays monotone, do-calculus graph surgery runs on transient projected sub-graphs, interventions as new gufo:Situation; 3rd instance of 'project out of the monotone record' meta-pattern (cf. VSA ADR-010). This DETERMINES R25 = symbolic 3-step abduction-action-prediction over projections, zero DB write load (so R25 prompt runs essentially as-is — the 'dedicated layer' branch, minor target tweak only). Added **ADR-031..039**: 031 causal projection layer, 032 SCM↔gUFO, 033 VSA-accel graph reasoning+WardedRewrite+BSC, 034 OQ-023 mitigation stack (Eligible-Propagation/DW-SNE + Eager Concurrent DFS + temporal Magic Sets + Hypertree), 035 DRedMTL, 036 dual-process neuro-symbolic+C-ABL/ABL-Refl, 037 hard deterministic-spine guarantee (VALIDATES spike S3's conditional — cert checks never call an LLM), 038 bimodal SMT/ASP constraint solving + reasoning-vs-Phase5 boundary, 039 SHACL-repair via clingo. **Numbering-collision fix:** source docs proposed ADR-009/010/015/016/026/027 (all already taken) → renumbered on integration. OQ-028..031 opened. Reasoning-Engine components → Specified. R-4 gains Alford-2026/Pickover-1991/CAVA-PCAA preprints. **REMAINING: R25 Counterfactual prompt (Dalga 3) + Phase 4 Architecture Review.**
- **PHASE 4 COMPLETE 2026-07-22 (Bible v0.6).** R25 Counterfactual integrated → `research/R25-counterfactual-reasoning.md` (no self-PROJECT UPDATE; gave the Phase 4 review checklist instead). **ADR-040** (3-step symbolic solver over Causal Projection Layer, zero DB write; bitemporal Type-A epistemic / Type-B physical counterfactual queries; twin-network rejected O(2^n)) + **ADR-041** (factual/CF provenance isolation via isCounterfactual+BLAKE3, never contaminates record; ID-algorithm FAIL/HEDGE → Refuse-and-Explain + CAVA explanation cert). R25 leans on WorldDB (arXiv 2604.18478) for bitemporal claims → R-4. **`ARCHITECTURE_REVIEW_PHASE4.md` written.** Key finding: SECOND signature meta-pattern confirmed — "project out of the monotone record for a foreign compute regime" (VSA plane + Causal Projection Layer both keep record monotone/append-only, hand back via certs). 4th independent convergence, zero new architectural conflicts. ADR-037 (deterministic-spine guarantee) still owes a real-LLM-API spike (S3 was analytical). **NEXT: Phase 5 Decision Intelligence (Decision Theory on S-VoPI / Probabilistic Forecasting / Simulation / Optimization / Multi-objective / Scenario / Strategic / Game Theory) — write prompts when user brings context. OQ-023 gets a dedicated Phase-5 slot.**
- **Spikes S4–S6 run 2026-07-22 (Bible v0.6.1, code in `spikes/`).** **S4 (causal projection, ADR-040/R23/R25) — PREMISE FALSIFIED:** projected sub-graph = ancestor set (~50% of graph in a sparse linear-Gaussian SCM, grows with N), NOT "a few hundred nodes"; counterfactual solve ~320ms at 10⁵ nodes even trivial linear-Gaussian → real NP-hard ID far worse. New **OQ-032**: need an invariant (decision-relevance γ pruning from R18 / ancestor-horizon caps / SCM sparsification) to bound projection size. Bounds ADR-040's perf claim, does NOT overturn ADR-031 (record still monotone). **S5 (identifiability gate, ADR-041) — safe direction CONFIRMED:** gate refuses (refuse-and-explain) on unidentifiable bow-arc instead of fabricating; BUT backdoor-only over-abstains on frontdoor (safe but loses recoverable answers) → gate MUST implement full Shpitser-Pearl ID (backdoor+frontdoor+hedge), hard requirement, confirms R25's choice. **S6:** WorldDB verified real (arXiv 2604.18478, Apr 2026) — consistent with S0 (named systems real-but-post-cutoff). Windows cp1254 console can't print '→'/'→' — use ASCII in spike print statements.
- Standing debt: R-4/OQ-016 citation-verification pass on named systems before any Phase 5 implementation (strategy rests on established lit regardless).

## 2026-07-23
- **Phase 5 prompts WRITTEN → `PHASE5_RESEARCH_PROMPTS.md` (R26–R33).** User said "phase 5" = go-ahead to write prompts (clarified the earlier "bring Phase 5 context" wording was misleading — nothing external was being awaited; writing the prompts was always the next self-owned step). Shared preamble now carries the FULL settled substrate incl. the Phase-4 Reasoning Kernel (dual-process neuro-symbolic loop, bimodal SMT/ASP constraint solving, dedicated Causal Projection Layer + 3-step counterfactual solver) + BOTH signature meta-patterns + inherited risks OQ-023/OQ-032. **Opening fork OQ-033** = unified Decision-Model IR (all engines compile into one projected IR) vs. federated per-engine adapters — R26 adjudicates FIRST (Phase-5 analogue of OQ-010/OQ-027). **8 docs:** R26 Decision Theory+fork (builds ON R18 S-VoPI, generalizes it to VoI/VoC/VoE as the control spine; decision recorded as new gufo:Situation successor), R27 Probabilistic Forecasting (calibration→EBSL contract; observational-vs-do-conditioned forecast split), R28 Simulation (commit to a model family; simulation = projected world, reuses R25 factual/CF provenance isolation; counterfactual=1 world vs simulation=distribution), R29 Optimization (what's-BEST vs R24's what's-FEASIBLE; opt-under-uncertainty from R27/R28; hard UFO-L/safety anchors inviolable), R30 Multi-objective (Pareto/scalarization; preference=governed revisable assertion; aggregation impossibility honest; conflict→Opinion-Tetrahedron not averaging), R32 Game Theory (single-agent-vs-game routing test; equilibrium-uncertainty honesty; opponent-response via Causal Projection Layer; adversarial safety), R33 Distributed/Scalable Reasoning (**dedicated OQ-023 slot** + OQ-032 bounding via γ-pruning/horizon caps/approximate-then-verify; decomposability taxonomy; residual sequential floor), R31 Scenario+Strategic (**capstone, LAST**, composes R27–R30+R32; strategy=governed Situation; adaptive closed loop w/ autonomy cycle; closes DECISION layer). **Waves:** W1 R26 alone → W2 R27/R28/R29/R30 parallel → W3 R32/R33 parallel → W4 R31 last (only R31 truly depends on others; engines carry only minor-tweak risk from R26's IR verdict). Continue **ADR-042+, OQ-033+**; renumber source-doc ADR/OQ collisions on integration (as every prior phase). Awaiting user to run waves externally and bring docs back → then extract/integrate/evolve Bible + write ARCHITECTURE_REVIEW_PHASE5.md.

## 2026-07-24
- **PHASE 5 COMPLETE — all 8 docs integrated, Bible v0.6.1 → v0.7.** User delivered 7 docs, I identified the missing one (**R28 Simulation** — was not any doc's primary topic), user brought it (`deep-research-report (2).md`). All 8 copied to `research/R26..R33-*.md` (base64 stripped via Python), each with a BIBLE INTEGRATION RECORD appended. Filename→prompt map: Decision Layer Architecture Research=R26; Probabilistic Forecasting=R27; deep-research-report(2)=R28; Decision Layer Optimization=R29; Decision Layer Architecture Research(1)=R30(multi-objective); Decision Intelligence Platform Architecture=R31(capstone); Strategic Decision Layer=R32(game theory); Scalable Decision Intelligence=R33.
- **OQ-033 RESOLVED (ADR-042): unified Decision-IR** — all engines compile into one solver-agnostic IR projected once from the record (MathOptInterface-inspired, extended to SL belief masses/MCDA/game payoffs); federated adapters rejected (RJ-021). **ADR-042..065 added** (24 ADRs). **Load-bearing finding: EIGHT-WAY convergence on decision-relevance γ-pruning (ADR-046, powered by VoI spine ADR-044/R18) as the universal OQ-032 projection governor** — strongest convergence since C5. Both meta-patterns held a 5th time; Causal Projection Layer reused 4× (R28 sim, R29 do-robust, R31 opponent-response, R32 Causal Nash). **OQ-023 brought to ground by R33** (compile-time homomorphic-decomposability validation ADR-063 + Proof-Carrying CRDT ledger ADR-065) — now "specified, residual = dynamic γ calibration OQ-039", no longer an open structural bet. OQ-034..042 opened; RJ-021..025 added. DRedMTL re-confirmed (ADR-035).
- **HEAVY ADR/OQ collision this wave** (worse than Phase 4): R26 used 044-046, R27 & R33 BOTH used 049-050, R29 used 041-042, R31 used 039-041, R32 used 045-046 — ALL renumbered to clean ADR-042..065 on integration. Lesson reinforced: source docs always self-number into occupied ranges; renumber every time.
- `ARCHITECTURE_REVIEW_PHASE5.md` written. **Four-layer world model (CONTENT→ENTITY→ASSERTION→DECISION) now specified END-TO-END.** Cognitive cycle closes fully: perception→knowledge→research→reasoning→counterfactual→decision→act(CAVA)→observe→revise.

## 2026-07-24 (later) — OQ-016 closed + S7 spike built
- **OQ-016 batched citation verification DONE (web).** 7/7 load-bearing systems REAL: CAVA (arXiv 2607.13716, Zexun Wang, 15-Jul-2026), PCAA (arXiv 2606.04104), Martin-Bordini (ISIPTA 2023 PMLR v215 — established, not even recent), Proof-Carrying CRDTs (Marx/Jacob/Hartenstein, PaPoC 2025, KIT, GitHub kit-dsn), Causal Nash (Maiti/Jain/Bareinboim, causalai.net r125+r145, arXiv 2511.06934), + prior TOKI/WorldDB. Pattern uniform: **real-but-post-cutoff**. **R-4 downgraded active→residual watch-item; fabrication hypothesis refuted for the load-bearing set.** Bible §9c + OQ-016 updated. Residual spot-checks deferred to implementation gate: LogosKG/CLAUSE/PathHD/HygHD/Sutra/EG-VAR/ConformalHDC/Alford-2026/Pickover-1991.
- **S7 spike built for the LAST owed empirical debt: ADR-037 deterministic-spine guarantee.** Two variants, **byte-identical deterministic spine, only the organ differs** (deliberate — tests the "LLM is a replaceable organ" meta-pattern directly): `spikes/s7_deterministic_spine.py` (Anthropic, NOT yet run, ~$0.06-0.10) and `spikes/s7b_deterministic_spine_gemini.py` (Gemini, free tier, RUN IN PROGRESS). **Full design + integration instructions in `spikes/S7_BRIEF.md` — READ THAT FIRST when results arrive.**
- Key design: `spine_lock` context makes "checker performs 0 LLM calls" **runtime-enforced** (raises `SpineViolation`), not hand-counted. Certificate C1 schema / C2 closed vocabulary / C3 provenance / C4 EBSL range / C5 verbatim grounding; abstention accepted (refuse-and-explain path).
- **Partial S7b result already in (tasks 1-7): D1 and D6 — both FAIR tasks — REJECTED after all 3 attempts; both share the shape `employs` + numeric quantity.** Hypothesis: C5 verbatim-grounding too strict for normalized numbers. **Same class of finding as S5's over-abstention → cross-cutting pattern: the deterministic spine errs safe but, untuned, discards recoverable correct answers.** If confirmed → open OQ-043 (certificate over-strictness / gate tuning).
- Env facts: user shell is **cmd.exe** not PowerShell; `google-genai 2.14.0` installed; **never hard-code Gemini model ids** (`gemini-2.5-flash` is 404 "no longer available to new users") — script now auto-discovers via `models.list()`, picked `gemini-flash-latest`→`gemini-3.6-flash`; free-tier quota 5 req/min, script self-tunes backoff. `.wolf/cerebrum.md` CREATED with these do-not-repeats.

## >>> NEXT STEP (post-compaction resume point) — 2026-07-24 (v2)
**IMMEDIATE: the user is pasting S7b spike output next. READ `spikes/S7_BRIEF.md` FIRST — it holds the full spike design, the partial result already observed, and a numbered integration procedure.** Summary of what to do: (1) check for `SpineViolation` — absent = **ADR-037 CONFIRMED empirically**, S3's conditional closes; present = ADR-037 falsified, major event. (2) `rejections caught` >0 = gate load-bearing; =0 = decorative, record honestly. (3) compare per-task call counts to S3 (but do NOT claim 19/98/484 validated end-to-end — S7 tasks are single extractions, not full goals). (4) confirm/refute the C5-over-strictness hypothesis from the `by rule:` tally. (5) write to disk: Bible §14 new "S7 findings" subsection (match S4/S5 format), Version History → **v0.7.1**, §11 ADR-037 status update, §16 possible **OQ-043**; `spikes/RESULTS_SUMMARY.md` Round 3; `.wolf/*`; persistent memory.
**Program state: Phases 1-5 COMPLETE (Bible v0.7).** Four-layer world model specified end-to-end. ADR-042..065, OQ-033 resolved, OQ-034..042 open, RJ-021..025. **After S7 is integrated, BOTH owed pre-implementation spikes are discharged** (OQ-016 done; ADR-037 pending these results) → the gate to Phase 6 Infrastructure is clear. **Next research phase = Phase 6 Infrastructure** (DIDP substrate, distributed deployment, verifiable-inference/trust hardening [RM-2], authorization/ReBAC); write prompts when the user asks; continue **ADR-066+**, **OQ-043+**. Carry into Phase 6: OQ-039 (dynamic γ calibration — residual of Phase-5's central mechanism), OQ-034/041/042 (empirical, need the distributed substrate), OQ-040 (adversarial deception → security hardening).
--- (superseded resume block below kept for provenance) ---
## >>> NEXT STEP — 2026-07-24 (v1, superseded)
**Phases 1–5 COMPLETE (Bible v0.7). Four-layer world model specified end-to-end. NEXT = Phase 6 Infrastructure** (DIDP substrate, distributed deployment, verifiable-inference/trust hardening [RM-2], authorization/ReBAC). Same workflow: when user brings Phase-6 context / says "phase 6", I write token-friendly complete prompts (Chief Architect decides count/waves), they run externally and bring docs back, I integrate. Continue **ADR-066+**, **OQ-043+**; renumber source-doc collisions on integration (always happens). Carry into Phase 6: **OQ-039** (dynamic γ calibration under concurrency — residual of Phase-5's central mechanism, first-order), OQ-034/041/042 (empirical, need the distributed substrate Phase 6 builds), OQ-040 (adversarial deception → security hardening), OQ-023 (final measured close belongs to Phase 6 infra). **OQ-016 batched citation verification DONE 2026-07-24 (web):** 7/7 load-bearing systems REAL — CAVA (arXiv 2607.13716, Zexun Wang 15-Jul-2026), PCAA (arXiv 2606.04104), Martin-Bordini (ISIPTA 2023 PMLR v215), Proof-Carrying CRDTs (PaPoC 2025 KIT, GitHub kit-dsn), Causal Nash/Maiti-Bareinboim (causalai.net r125/r145 + arXiv 2511.06934) + prior TOKI/WorldDB. All real-but-post-cutoff. **R-4 downgraded active→residual; fabrication hypothesis refuted for load-bearing set.** Residual spot-checks deferrable to implementation gate: LogosKG/CLAUSE/PathHD/HygHD/Sutra/EG-VAR/ConformalHDC/Alford-2026/Pickover-1991. **ONE owed spike remains before implementation: real-LLM-API for ADR-037 deterministic-spine — NOT runnable here (no LLM API in env).** `PHASE5_RESEARCH_PROMPTS.md` retained for provenance.
--- (superseded resume blocks below kept for provenance) ---
**Phases 1–4 COMPLETE (Bible v0.6.1). Phase 5 prompts written (`PHASE5_RESEARCH_PROMPTS.md`, R26–R33). NEXT = user runs Phase-5 research waves EXTERNALLY and brings the docs back (docx/md), exactly as for Phases 1–4; then I extract → append PROJECT UPDATE integration records → evolve Bible (ADR-042+, OQ-033+, renumber collisions) → write `ARCHITECTURE_REVIEW_PHASE5.md`.** Recommended order: R26 first (adjudicates OQ-033 fork — its Decision-IR verdict may impose a minor integration-contract tweak on R27–R30/R32, NOT a rewrite), then engines R27–R30 + R32 + R33, then capstone R31. Give R33 = the dedicated OQ-023 semantic-scale resolution; it also owns OQ-032. **Still forbidden: product implementation.** Two owed empirical spikes remain before any Phase-5 implementation: (1) real-LLM-API spike for ADR-037 deterministic-spine (NOT runnable in this env — no LLM API); (2) batched OQ-016 citation-verification (Alford-2026, CAVA/PCAA, remaining named systems).
--- (superseded resume block below kept for provenance) ---
**Phases 1–4 COMPLETE (Bible v0.6.1). NEXT = Phase 5 Decision Intelligence.** Do NOT write Phase 5 prompts until the user brings Phase 5 context / asks. When they do, write token-friendly complete prompts (shared preamble carrying the settled substrate + the two signature meta-patterns: determinism-wrapping-probabilism, project-out-of-the-monotone-record) for: Decision Theory (build on R18 S-VoPI, not from scratch) / Probabilistic Forecasting (not "Prediction") / Simulation (with a model family) / Optimization (MILP/global — the boundary R24 drew: kernel=what's true, Phase-5=what's best) / Multi-objective / Scenario / Strategic Planning / Game Theory. **Chief Architect to decide count + waves + parallelism.** Continue ADR numbering at **ADR-042+**; new OQs at **OQ-033+** (watch source-doc ADR/OQ number collisions — renumber on integration, as in Phase 4). **Give OQ-023 (semantic-scale) a dedicated Phase-5 research slot** (per Phase-4 review §8). Carry these open items into Phase 5: OQ-032 (bound causal-projection size — γ-pruning/ancestor-horizon), OQ-023 (distributed non-decomposable reasoning), OQ-019/028 (combined-logic decidability). **Two owed empirical spikes before any Phase-5 IMPLEMENTATION (still forbidden per ADR-003/030): (1) real-LLM-API spike to confirm ADR-037 deterministic-spine guarantee — NOT runnable in this env (no LLM API); (2) batched OQ-016 citation-verification (Alford-2026, CAVA/PCAA, remaining named systems).**
**Everything on disk before compaction: COMPANY_BIBLE.md v0.6.1, MANIFESTO.md, ARCHITECTURE_REVIEW_PHASE1/2/3/4.md, research/R1..R25 + R12b (all with integration records), PHASE4_RESEARCH_PROMPTS.md, spikes/ (S1–S6 code + results + RESULTS_SUMMARY.md), .wolf/anatomy.md + memory.md, persistent memory. SAFE TO COMPACT.**

## 2026-07-24 — S7b run 1: aborted by quota, partial data preserved

The Gemini organ run died at task 8/15 on free-tier **daily** quota exhaustion (429 after 6 backoff
attempts). The traceback escaped the loop, so none of the summary lines — including the `SPINE:`
verdict and the `by rule:` tally — were ever printed. 7/15 tasks completed; all 4 adversarial tasks
(A1–A4) are in the unreached tail, so claim (b) is entirely untested.

Verdict recorded in `spikes/s7_results.txt`: **ADR-037 remains CONDITIONAL.** No SpineViolation was
raised across 13 spine_lock entries, which is supporting evidence, but with the adversarial tail
unreached and the summary lost this is "consistent with", not "confirmed". Do NOT bump the Bible to
v0.7.1 on this data — Bible still v0.7, ADR-037 still Provisional.

Script hardened afterwards: infrastructure exceptions inside the task loop now abort gracefully and
still emit the partial summary (`SpineViolation` is deliberately re-raised so a real falsification is
never swallowed); `S7B_START` / `S7B_COUNT` env vars allow a resumable or shortened run.

Provisional finding: **C5 over-strictness on normalized quantities** (D1, D6 — both fair, both
`employs` + numeric quantity, both failed all 3 attempts). Same class as S5's over-abstention.
Needs the `by rule:` dump to be called established.

**Decision pending from the user:** finish on the Anthropic organ (`s7_deterministic_spine.py`,
~$0.06–0.10, no rate limit, one shot, and gives the cross-organ replaceability comparison) versus
re-running S7b tomorrow when the daily Gemini quota resets. Anthropic is the recommendation — it is
the only path that also produces the organ-replaceability evidence.

## 2026-07-24 — S7 COMPLETE on Anthropic organ. ADR-037 split verdict. Bible v0.7.1.

Ran `s7_deterministic_spine.py` on `claude-haiku-4-5` (Opus didn't fit the $0.03 account balance;
Haiku is the *harder* test for the gate claim, so this was not a compromise). 15/15 complete,
$0.0079, plus a $0.0021 `S7_ONLY=adv` rerun to capture accepted payloads.

**Mechanism CONFIRMED, sufficiency REFUTED.** 0 `SpineViolation` across 15+13 invocations on two
vendors → ADR-037's deterministic-spine mechanism holds, S3's conditional closes. But
`rejections caught = 0` — against the criterion registered *before* the run — and 2 of 4 adversarial
tasks were false-accepted:
- A2: `invested in` → `partnered_with`. A1 (*sued*) and A3 (*terminated*) abstained correctly.
  **Closed vocabularies break on semantic near-neighbours, not distant relations** — so widening the
  vocabulary makes it worse.
- A4: subject `"The Seattle-based online retailer"`, a definite description with no resolved referent.
  Passes C5 because C5 tests CONTENT-layer verbatim presence while identity is ENTITY-layer.
  **A grounding rule structurally cannot enforce the CONTENT→ENTITY boundary.**
- Free lever: the organ hedged where wrong (0.70 / 0.85 vs ~0.9+). C4 checks confidence's range and
  discards its value; a calibrated EBSL threshold catches A2 at zero LLM cost.

**Cross-organ:** spine invariants transferred; certificate strictness did not — Gemini over-rejected
fair D1/D6, Haiku under-rejected adversarial A2/A4. Same certificate, opposite failures.

Written to disk: Bible **v0.7.1** (version row, header status, §9 current position, §11 ADR-037
Provisional → Confirmed-(mechanism), §14 S7/S7b findings subsection, §16 **OQ-043**),
`spikes/s7_results.txt` (raw + both analyses), `spikes/RESULTS_SUMMARY.md` Round 3.

**Program state: Phases 1–5 COMPLETE, Bible v0.7.1, both owed pre-implementation spikes discharged.**
No research debt blocks the implementation gate. **NEXT: Phase 6 Infrastructure prompts — write them
ONLY when the user asks.** Continue ADR-066+, OQ-044+. Phase 6 inherits two first-order problems:
OQ-043 (certificate authoring) and OQ-039 (dynamic γ calibration).

## 2026-07-24 — Phase 6 Infrastructure prompts written (R34–R41)

`PHASE6_RESEARCH_PROMPTS.md` created on user go-ahead ("YAZ"). Bible roadmap table corrected
(Phase 5 row was still "Pending (RM-4)" — now Complete; Phase 6 row now lists R34–R41 and OQ-044).

Structure: opening fork **OQ-044 — reasoning-native engine vs. disaggregated lakehouse** (R34 alone,
Wave 1). Wave 2 parallel: R35 Streaming/Ingestion, R36 Storage/Query Execution, R37 Security+AuthZ+
Multi-Tenancy, R38 Verifiable Inference. Wave 3 parallel: **R39 Certificate Engineering (dedicated
OQ-043 slot, mirroring R33's role for OQ-023)**, R40 Observability/Evaluation/Ops. Wave 4: R41
Deployment+Cost capstone. ADR-066+, OQ-044+.

What makes this phase different and must not be lost: **it is the first phase that inherits
MEASUREMENTS, not just open questions.** The shared preamble carries an EMPIRICAL RESULTS block
(S1 0.59s@10^7 edges; S2 VSA capacity cliff; S3 19/98/484 data-dominated; S4 projection=ancestor set
~50%; S7 spine confirmed / certificate refuted) and the integration checklist explicitly instructs
flagging any document that ignores them.

R39 is the gating document: if it concludes the semantic gap cannot be closed without a
probabilistic component, that hits ADR-037, the S3 cost model, and the "determinism wrapping
probabilism" meta-pattern at once — escalate, do not absorb.

NEXT: user runs the prompts externally in waves and brings docs back for integration.
Target after integration: `ARCHITECTURE_REVIEW_PHASE6.md` + Bible **v0.8**.

## 2026-07-24 — SYSTEM_TECHNICAL_OVERVIEW.md written

Single-file technical documentation of the whole system for an engineer (or an LLM) with no prior
context — deliberately sized to drop into a context window whole. 12 sections: what it is / design
axioms / four-layer model / System of Record / Reasoning Kernel / Decision Layer / the two
meta-patterns / **certificates and their measured inadequacy** / empirical spike table / ranked open
risks / status / glossary.

Editorial stance chosen deliberately: it leads with the constraint that explains every other choice
(no conclusion without a checkable derivation), and it does NOT hide the negative results — §8 gives
the S7 certificate refutation more space than any positive result in the document, because that is
what an engineer most needs to know before building. States plainly that no product code exists.

Positioned as a compression of COMPANY_BIBLE.md, not a replacement; Bible wins on conflict. Must be
re-synced when the Bible bumps version (currently reflects v0.7.1).


## 2026-07-24 — PHASE 6 INFRASTRUCTURE COMPLETE. Bible v0.8.

R34-R41 integrated (8 docs, `research/R34-*.md` .. `R41-*.md`, each with a BIBLE INTEGRATION RECORD).
Added ADR-066..100, OQ-045..057, RJ-026..032, risks R-5/R-6/R-7. Review in
`ARCHITECTURE_REVIEW_PHASE6.md`.

**OQ-044 RESOLVED (ADR-066): Seam-Defined Hybrid.** Ledger in open formats (Iceberg/Parquet) on
commodity object storage; in-memory reasoning tier above; seam at the bitemporal transaction-time
commit horizon. Both poles rejected (RJ-028). R34, R41 and R36 reached it independently.

**OQ-043 SUBSTANTIALLY RESOLVED — the phase's gating question.** The answer is ontological, not
lexical: ADR-086 uses UFO-L relator existentials (partnered_with requires reciprocal commitments the
chase cannot derive from a unilateral investment sentence) to reject near-neighbour coercion
deterministically at zero LLM calls; ADR-087 SemLink frame alignment catches it independently;
ADR-088 splits Content-Layer from Identity-Layer certificates with unresolved referents recorded as
first-class gufo:Situation; ADR-089 Normalize-then-Match retires verbatim C5; **ADR-090 retires the
C4 range rule** for per-organ conformal calibration on Dunn's Opinion Tetrahedron. ADR-037's zero-call
guarantee survived and was HARDENED: ADR-082 promotes spike S7's `spine_lock` to a hardware-attested
property (TEE with network adapters disabled, attestation asserts Network_Adapters_Mapped=False).

**Phase convergence signal (weaker than Phase 5's but real): FIVE of eight docs independently
proposed ontological/schema-level checking as the deterministic semantic gate.** The upper ontology
turned out to be a verification instrument, not just a modelling convenience. Third time the
foundational choices paid off unexpectedly (RDF-star -> provenance; monotonicity -> CALM
coordination-freedom; gUFO/UFO-L -> semantic verification).

**Negative findings recorded, not softened:** OQ-042 answered NO (per-append zk-SNARK infeasible,
epoch folding instead); erasure BREAKS re-derivability (two grades of auditability now, R-7);
economics non-viable above ~10^5 docs for low/medium-value decisions (R-6) so the natural market is
high-value low-frequency; **four docs independently named Dunn's Opinion Tetrahedron as their weakest
citation** and the program leans on it in four load-bearing places (R-5).

**Open conflict left open: OQ-057 — where projections physically live.** Four docs, three answers
(process-local Arrow / distributed in-memory nodes / NVMe buffers / R40 explicitly rejects local).
Must be settled before ADR-100's vertical slice.

Numbering collisions were the program's worst: R34+R36+R38 ALL claimed ADR-071-073; R39+R40 both
claimed ADR-081-082; R41 claimed ADR-041-043 (occupied since Phase 5); three docs mistook the fork
number OQ-044 for free. All renumbered.

**NEXT: Phase 7 Application Layers — write prompts ONLY when the user asks.** ADR-101+, OQ-058+.
Implementation still gated by ADR-100's three gates plus OQ-057. Cheapest high-value next experiment
per the review: OQ-048 (what fraction of real schemas fails the decomposability gate) — it would size
or retire OQ-023, the leading risk since Phase 3.

**NOTE: `SYSTEM_TECHNICAL_OVERVIEW.md` still reflects v0.7.1 and is now STALE** — it predates the
whole infrastructure layer and the OQ-043 resolution. Re-sync when convenient.


## 2026-07-24 — Spike S8: Phase 6's OQ-043 fix measured and DOWNGRADED. Bible v0.8.1.

Ran before writing Phase 7 prompts, on the user's question "is there a spike we should do first".
`spikes/s8_certificate_replay.py` — **$0.00, zero LLM calls**: S7's organ payloads were already on
disk, so only the gate changed and the corpus was replayed.

**Set A (corpus the fix was derived from) 14/17 -> 17/17. Set B (six held-out probes) 1/6.**

CONFIRMED: A2 cross-frame coercion caught (Investing frame doesn't license partnered_with nor ground
its reciprocal commitment moments); A4 unresolved referent caught by the identity certificate;
D1n/D6n normalized quantities now accepted; no regression on fair tasks. ADR-086/087/088/089 work.

TWO NEW FALSE ACCEPTS, both unsafe:
  - **role inversion**: acquired(Fabrikam, Northwind) from "Fabrikam WAS ACQUIRED BY Northwind"
    passes everything. ADR-086 checks WHICH relation, never WHO PLAYS WHICH ROLE. -> OQ-058
  - **intra-frame scope**: acquired(Proseware, Coho) from "acquired a 12 percent STAKE in Coho"
    passes. Relator gate discriminates BETWEEN frames, blind WITHIN one. So the A2 fix generalizes
    only to the cross-frame sub-class. -> OQ-059
Three more probes lost correct claims to lexicon gaps (nominalization / OOV synonym / multi-verb,
the last by active rejection).

DEEPEST FINDING -> OQ-060 + risk R-8: R39's fix needs a deterministic text->frame path; the only
good implementations are trained parsers. They make no API call and satisfy ADR-037's LETTER while
putting a probabilistic component INSIDE the spine. **First qualification of "determinism wrapping
probabilism" in six phases.** Three-way fork in OQ-060: admit a pinned parser (and extend ADR-083
provenance pinning + ADR-094 drift monitoring to cover it), confine verification to symbolic lookup
(accept the measured recall loss), or constrain the ingestion register.

OQ-043: substantially-resolved -> **PARTIALLY RESOLVED**. ADR-100 Gate 1 restated: demonstration
needs a HELD-OUT adversarial suite authored without sight of the fix.

Written: Bible v0.8.1 (version row, header, §9 position, §14 S8 findings, OQ-043 annotation,
OQ-058/059/060, R-8), `spikes/s8_results.txt`, `spikes/RESULTS_SUMMARY.md` Round 4.

**NEXT: Phase 7 Application Layers prompts** — user said "sonra faz degisiriz", so write them when
asked. ADR-101+, OQ-061+. Carry into the prompts: R-6 (economics non-viable above ~10^5 docs for
low/medium-value decisions -> natural market is HIGH-VALUE LOW-FREQUENCY; any application design
assuming cheap mass ingestion fights the cost model), OQ-057 (projection placement), OQ-060 (learned
component in the spine).

**STALE: `SYSTEM_TECHNICAL_OVERVIEW.md` still reflects v0.7.1** — predates the whole infrastructure
layer, the OQ-043 resolution AND this downgrade. Re-sync before showing it to any engineer.


## 2026-07-25 — Phase 7 (Application Layers) research prompts written. RM-5.

`PHASE7_RESEARCH_PROMPTS.md`, R42-R49, four waves. Bible roadmap row + RM-5 + current-position
pointer updated (still v0.8.1; bump to v0.9 after integration).

**RM-5**: the Manifesto's ten Phase-7 verticals were REPLACED by eight axis-probing documents,
because ten same-template documents restate the architecture with domain nouns swapped, and R-6
already excludes several of them economically. Legal+Government merged (R45). Manufacturing+
SupplyChain+Cyber merged into R48 and reframed as the designated NEGATIVE CASE with a forced
(a)/(b)/(c) verdict. Enterprise absorbed into R42+R49. ADDED: R42 Domain Adaptation Framework moved
to the FRONT carrying fork **OQ-061 (is a domain a CONFIGURATION or a FORK?)**, and **R43
Human-Decision Interface & Contestability, executing RM-3 pending since Phase 1** — six phases
produced a certified decision and nothing designed the human who reads it.

Waves: W1 R42 alone -> W2 R43 + R44 Financial + R45 Legal/Public-Sector -> W3 R46 Healthcare +
R47 Scientific Discovery + R48 Operations (negative case) -> W4 R49 Cross-Domain + FIRST VERTICAL.

**Phase-defining instruction, in the shared preamble and enforced by integration checklist item 3:**
every document MUST name at least one place the settled architecture fails its subject; a clean-fit
document is sent back, not integrated. Preamble also carries all eight spikes including S8's lesson
(a fix derived from a corpus proves nothing -> any proposed benchmark must be authored without
sight of the mechanism it tests), plus R-6 economics, R-8/OQ-060, OQ-057, OQ-058/059, R-5, R-7.

NEXT: user runs Wave 1 (R42) externally and brings the doc back. Numbering ADR-101+, OQ-061+,
RJ-033+ — renumber on integration, collisions have occurred in every prior wave.


## 2026-07-25 (same day, revision) — RM-6: Phase 7 anchored to Turkey/Istanbul. R42-R50.

User correction: "bizim start noktamiz turkiye istanbul arastirmalari buna gore egitmen daha iyi
olabilir cunku bizim amerikaya suan satis yapmamiz zor". Phase 7 prompts REWRITTEN accordingly;
architecture stays universal, application layer does not. Bible: roadmap row + RM-6 paragraph.

FIVE things the anchor actually changes (this is why it is research, not localization):
 1. COST MODEL MOVES BOTH WAYS, net unknown. Turkish costs MORE TOKENS per unit content (worsens
    S3's docs x extraction, the dominant term) but pack authoring / lexicon maintenance / analyst
    time are TRY engineer-hours, much cheaper in Istanbul. R-6 must be RECOMPUTED not inherited.
 2. Per-decision values LOWER -> R-6 ceiling pushed DOWN, domain selection less forgiving.
 3. LANGUAGE LANDS ON THE BIGGEST OPEN RISK. All Phase-6 certificate machinery (ADR-087 SemLink,
    frame lexicon, relator tables) is ENGLISH; S7/S8 measured only English. No certificate result
    transfers. -> new document R43 + fork OQ-062.
 4. KVKK + BDDK/SPK/TCMB/EPDK/Rekabet/SGK instead of GDPR/SEC/FDA. ADR-078 erasure analysis must be
    RE-RUN against KVKK.
 5. **CHEAP DATA IS DIFFERENT AND THIS MAY BE THE BIGGEST ECONOMIC LEVER.** Turkey's MANDATORY
    structured state infrastructure -- GIB e-fatura/e-arsiv/e-irsaliye/e-defter, MERSIS, KAP, EKAP,
    UYAP/Yargitay, TUIK, MEDULA -- BYPASSES LLM EXTRACTION, attacking R-6's dominant term at the
    root. No US equivalent. Every doc must report its structured-cheap vs unstructured-expensive
    split; R49's outcome (b) is now live rather than a formality.

**R43 — Turkish-Language Substrate & Morphological Certificates (NEW, Wave 1, OQ-062).** Central
hypothesis, to be TESTED not asserted: S8's worst unsolved false-accept class is ARGUMENT ROLE
INVERSION, and in English role is carried by WORD ORDER (hence the trained parser -> OQ-060/R-8). In
Turkish it is carried by OVERT MORPHOLOGICAL CASE (-i acc, -e dat, -den abl, -in gen), which a
FINITE-STATE analyzer reads deterministically: "Northwind, Fabrikam'i satin aldi" and "Fabrikam'i
Northwind satin aldi" mark the patient identically. If it holds, the commercial constraint CLOSES
OQ-058 symbolically and weakens R-8 -- the best news since S1. Threats named in the prompt:
morphological ambiguity (-i is also 3sg possessive), zero-marked object alternation, pro-drop,
and the fact that DISAMBIGUATION is conventionally learned (straight back into R-8) -- so the
prompt splits finite-state ANALYSIS (symbolic, fine) from DISAMBIGUATION and asks whether an
accept-only-when-unambiguous rule buys a genuine symbolic guarantee at a measurable recall cost.
Also: quantified Turkish token multiplier propagated into R-6; lemma+morphology lookup vs
surface-form enumeration; valency-changing morphology (causative -DIr / passive -Il) as a
DETERMINISTIC role-mapping transformation; and R43 section 6 specifies a cheap falsifiable SPIKE (S9).

Other Turkish-specific architecture hooks now in the prompts:
 - R45 Financial: Turkish holding cross-shareholding control graphs (recursive Datalog, and exactly
   where OQ-058/059 bite); KAP disclosure date = TRANSACTION TIME vs event date = VALID TIME, a
   direct bitemporal fit; **enflasyon muhasebesi TMS-29 restatement on an APPEND-ONLY record** --
   can a 2024-TRY decision be audited in 2027? Strong candidate for that doc's failure finding.
 - R46 Legal: Turkish law is CIVIL/CODIFIED (closer to a Datalog rule module than common law);
   **mevzuat hierarchy Anayasa > kanun > CBK > yonetmelik > teblig makes LEX SUPERIOR a DECLARED
   machine-readable priority order**, not a heuristic; **Resmi Gazete is bitemporal BY CONSTRUCTION**
   (publication = transaction time, yururluk tarihi = valid time); AYM annulment with deferred
   effect = a norm invalid but still in force, a precise stress test.
 - R47 Health: SGK single dominant payer (few huge buyers); MEDULA structured claims as the economic
   escape route WITH its epistemic limit (it records billing, not clinical truth); transportability
   of non-Turkish trial evidence to a Turkish population as a first-class causal use.
 - R49 Ops: Turkey is simultaneously the WORST case for R-6's prediction (low-margin export
   manufacturing) and the BEST case for refuting it (e-irsaliye = structured goods-movement data).
 - R50 capstone: first vertical defended on TRY/USD decision value, structured-evidence fraction,
   procurement reality for a young Istanbul company with no references, and how fast it would
   FALSIFY the program. Plus market-anchor risks: single-country concentration, and USD-denominated
   inference cost against TRY-denominated revenue.

Waves: W1 R42+R43 -> W2 R44+R45+R46 -> W3 R47+R48+R49 -> W4 R50. R48 (Scientific) flagged as the
trim candidate if the phase must shrink to eight -- weakest market fit, but its RETRACTION CASCADE
section is domain-general and architecturally valuable, so recommendation is KEEP.


## 2026-07-25 — Phase 7 WAVE 1 integrated (R42 + R43). Bible v0.8.2.

Both files the user first attached were byte-identical copies of R43 (same MD5); R42 arrived
separately as "Domain Pack Application Layer Architecture (1).md". Filed as
`research/R42-domain-adaptation-framework.md` and `research/R43-turkish-language-substrate.md`,
each with a BIBLE INTEGRATION RECORD.

**OQ-061 RESOLVED (ADR-103) — a domain is NEITHER config NOR fork.** Tiered architecture with
bounded variation points: Tier 1 core immutable everywhere; Tier 2 governed pack (7-tuple asserted
ON THE LEDGER as bitemporal gufo:Situation successors, versioned by closing the prior
transaction-time horizon); Tier 3 ENUMERATED variation points (temporal profile, solver binding, SL
priors) fenced by three invariants — transient projection only / attested TEE returning a signed
certificate / recorded as a re-derivable recipe. Pack rule CONTRACTION handled correctly: TBox event
-> consensus (ADR-067), DRed deactivates dependents for CURRENT-VALID-TIME only, historical proof
trees stay re-derivable. **Platform stays ONE product** — near-existential for a small Istanbul team.
Also: Homomorphic Structural Gate (compiler rejects non-decomposable rules unless tagged
@global_graph_projection) + first OQ-023/OQ-048 number, **~82% decomposable (ESTIMATE, no method)**.
Cross-tenant shared learned layers REJECTED (RJ-034) on a sharp argument: compiled lexicons + SHACL
frequencies encode proprietary risk tolerances, competitor could recover a rival bank's underwriting
threshold by probing. Abstention Product Surface ("Certificate Refusal: Unmapped Lexical Frame",
analyst approves, signed lexicon assertion appended) — R44 territory arriving early, forwarded.

**OQ-062 CONDITIONALLY RESOLVED (ADR-101) — the market constraint relieved the deepest technical
risk.** Turkish overt case morphology IS a symbolic role oracle. Mechanism: split finite-state
ANALYSIS (non-probabilistic, O(n), exhaustive candidate set) from DISAMBIGUATION, accept only when
EVERY candidate parse agrees on case, defer otherwise — **the gate never chooses, so it cannot
drift**. Closes OQ-058 for explicit transitives with no learned component = **OQ-060 option (b)
succeeding where S8 expected failure**. PRICE ~25% abstention -> S5-class OVER-abstention traded for
R-8's under-rejection. ADR-102: lemma+morphology with valency changes as algebraic transforms on the
PropBank role grid; surface-form enumeration rejected (RJ-033). **R-8 amended: reduced and
RELOCATED, not closed — does NOT transfer to word-order languages, so any future non-Turkish market
re-inherits it in full.**

**FLAGGED — both documents reported figures they never measured.** R43 gives precision/recall/
abstention AND specifies spike S9 to test the same hypothesis (both can't be true); R42's 82% cites
no corpus. Recorded as PREDICTED/ESTIMATE. OQ-062 held CONDITIONAL pending **S9 (pending, specified
in R43 sec.6: 500 blind Turkish sentences, 3 pipelines — zero-shot LLM / trained parser gate / FST
unambiguous gate; falsified if FAR>0 or recall too low)**.

**OQ-067 — THE PHASE'S FIRST CONFLICT, WITHHELD.** R42 and R43 reach OPPOSITE verdicts on whether
ADR-078 crypto-shredding satisfies KVKK. R43: yes, Art.7 met, GDPR transfers. R42: NO — Reg. 30224
Art.4 (destruction = impossible to access "by anyone by any means"), Art.11 (2-yr destruction logs),
claims KVKK Board has ruled ciphertext-after-key-destruction insufficient **but cites NO decision
number** — proposes out-of-band ephemeral PII vault (ADR-104, $50,400) with paraconsistent
AnonymizedEntity stubs on re-derivation. **Needs Turkish data-protection counsel, not document
comparison.** Structural note either way: crypto-shred = verifiable-but-not-re-derivable; vault =
re-derivable-but-anonymized-only. Both weaker than full auditability, opposite directions.

**ECONOMICS — the structured-bypass table INVERTS the phase's working assumption:**
  supply-chain audit 80% structured -55% VIABLE | credit underwriting 75% -48% VIABLE
  **M&A diligence 15% +64% EXCLUDED | compliance monitoring 30% +35% EXCLUDED**
M&A was the named candidate focus in R45, compliance monitoring in R46 — **both now provisionally
excluded**, and supply-chain audit (inside R49, the designated NEGATIVE CASE) is the strongest
candidate found = **partial early support for R49 outcome (b)**. Token multiplier 1.85-1.94x
(o200k 1.68x, Gemma 1.41x -> tokenizer choice is a live cost lever). Istanbul labour $25-35/hr.

Numbering: R43 clean (101/102/063/064); **R42 collided** (proposed OQ-062 — already assigned — and
OQ-063; ADR-105/106). Renumbered ADR-105->103, ADR-106->104, OQ-062->065, OQ-063->066. Streak
unbroken: every wave has collided.

Written: Bible **v0.8.2** (version row, header, current position, ADR-101..104, OQ-061..067,
RJ-033..035, R-8 amendment, roadmap row, library rows); both research files + integration records;
**PHASE7_RESEARCH_PROMPTS.md preamble now carries a binding WAVE 1 RESULTS block** so R44-R50
inherit the tiers, the economics table, the method warning and the unresolved OQ-067.

NEXT: **Wave 2 = R44 (Human-Decision Interface) + R45 (Financial) + R46 (Legal/Public-Sector)** —
R45 and R46 must pick a focus other than M&A diligence / compliance monitoring, or argue against the
table with their own arithmetic. Also pending: **spike S9**, and OQ-067 needs a lawyer.


## 2026-07-25 — RM-7: R51 "Existing Systems / Build-vs-Buy Re-adjudication" added to Phase 7.

User asked whether we had ever examined the architecture of 33 named systems. Audited our own repo
with grep. Answer: **mostly no.** Depth only on **Vadalog** (25 files/171 hits), **clingo**,
**GraphRAG** (R15). Name-checks only: **RDFox, GraphDB, Jena, Stardog, Souffle** (borrowed its
provenance STYLE in R40 without examining the engine), **Neo4j** (only inside citation URLs),
**Stardog, Mem0, LightRAG**. **ZERO hits**: CozoDB, Datalevin, TerminusDB, Operad, OmniGraph, RDF4J,
Oxigraph, Blazegraph, TypeDB/Grakn, LogicBlox, PyReason, OpenCog Hyperon, LangGraph, FalkorDB,
TigerGraph, JanusGraph, Ontop, ELK, HermiT, Pellet.
(grep false positives to remember: "Semantica"<-"semantically", "DReW"<-"drew"/"WardedRewrite",
"ELK"<-"Melko"/"belki"/base64 blobs. Always disambiguate short/substring tokens before reporting.)

**Why this is Phase 7 and not Phase 8: it gates ADR-100.** The build-vs-buy split was decided on
names from the literature, never on an architecture comparison. Four gaps sit under LIVE decisions:
 - **TerminusDB** — git-like immutable delta/commit-DAG graph DB, structurally the closest existing
   thing to our Anchor+Delta ledger, which is on ADR-100's **build** list. If it already does it,
   the engineering programme shrinks.
 - **Ontop** — OBDA / R2RML virtual RDF over relational sources. On the critical path TWICE: Wave 1's
   structured-data bypass (GIB/MERSIS/KAP via RML mappers) and the contested ADR-104 PII vault.
   Open sub-question: a triple computed on demand rather than stored is a hard case for a Merkle-DAG.
 - **ELK / HermiT / Pellet** — unchosen, although **ADR-103 (just adopted) mandates
   conservative-extension + locality-based modularization checks.** The decisive question is
   COMPLEXITY CLASS not speed: if only EL-profile (ELK) is PTIME but gUFO/UFO-L needs full DL for
   relator existentials and Role/Phase anti-rigidity, then **pack validation cannot sit inside the
   deterministic spine** -> an R-8-class event.
 - **LogicBlox** — closest historical analogue to our Datalog-as-platform thesis, and it did not
   survive. Asked for a POSTMORTEM with a structural verdict, not a description. Cheapest available
   check on a flaw in our own bet.
Also flagged as genuine rivals-in-philosophy rather than components: **TypeDB** (type system IS the
engine — same bet as gUFO-as-verification-instrument; must state what UFO distinctions it can't
express) and **OpenCog Hyperon** (Atomspace+MeTTa self-modifying unified substrate — the exact
OPPOSITE of our monotone never-mutated record; S8 already showed our symbolic/probabilistic boundary
isn't where we drew it, so do not dismiss it).
Two names could not be identified: **"Semantica"** and **"Operad"** — prompt asks the researcher to
identify or say plainly they don't exist; if "operad" means applied category theory (CQL, Spivak
functorial data migration), that bears on ADR-103 pack composition and R50 pack merging.

**Scope discipline in the prompt: NOT A SURVEY.** Per system the deliverable is (A) an idea to
steal, (B) a reason we're wrong, or (C) an honest one-line "nothing here". Feature matrices rejected
on integration. Depth over coverage — six systems done properly beats thirty summarized.

Written: prompt R51 appended to `PHASE7_RESEARCH_PROMPTS.md` (+ wave plan entry, + checklist item
12), Bible **RM-7** paragraph, roadmap row, and **OQ-068** ("was ADR-100's build-vs-buy split decided
on evidence?" — no). Runs in parallel with Waves 2-3, MUST land before R50, which consumes it.


## 2026-07-25 — Phase 7 WAVE 2 integrated (R44, R45, R46). Bible v0.8.3.

Filed as research/R44-human-decision-interface.md, R45-financial-capital-allocation.md,
R46-legal-regulatory-public-sector.md, each with a BIBLE INTEGRATION RECORD.

**HEADLINE (bad news): OQ-061 RE-OPENED one wave after it closed.** R46: the normative domain is a
REASONING-MODE FORK. Monotone Warded Datalog+- cannot do defeasibility; a violated norm is not a
falsified norm (F + O-not-F = inconsistent DB, but a legal system is fine with it); Contrary-To-Duty
breaks classical deontic logic (Chisholm, Pragmatic Oddity). Remedy = Defeasible Deontic Logic
(Governatori) w/ superiority relations, PTIME, as a NEW Tier-3 variation point (ADR-110, 6 eng-mo).
**My adjudication: RESIDUAL not refutation** — a DDL reasoner IS exactly ADR-103's Tier-3 foreign
compute regime, monotone record untouched. BUT when I integrated ADR-103 last wave I recorded:
"the Tier-3 enumeration is closed today ... the list's STABILITY is what the universality claim
rests on." **The first domain tested grew it.** -> risk **R-9**; OQ-061 restated RESOLVED -> RESOLVED
WITH A MEASURED RESIDUAL; R50 must COUNT Tier-3 additions across all 5 verticals (>2 = it's a
backlog, not a boundary). Candidates already visible: OQ-073 (synthetic control optimization),
prospectively R48 abduction.

**2nd defect: C5 Separation Rule FAILS on norm conflict (ADR-111)** — first Phase-2-era rule broken
by a DOMAIN not by analysis. Yönetmelik vs kanun is neither TBox (doesn't corrupt schema, stays
enacted in Resmî Gazete, merely superseded) nor ABox (admin body can't act from paraconsistent
limbo). Bypasses C5, resolves in transient projection. Canons graded: lex superior + lex posterior
FULLY deterministic, lex specialis SEMI, **meta-conflict NOT deterministic in pure Datalog**.

**RM-3 DELIVERED after 6 phases (R44).** ADR-105 **BPSI** = explanation fidelity as a MECHANISM:
homomorphism + **No-Omitted-Defeater Invariant** (any attack edge > gamma MUST appear) + no
synthetic nodes; TEE verifies & signs a Delta-Fidelity Certificate; **client CANNOT RENDER if
broken**. ADR-106 three-way refusal split. ADR-107 EBCG fixes a real defect: contestation isn't just
an append — paraconsistent isolation re-evaluates the ancestor set (~50% of graph per S4) EVERY
append, **invalidating CALM coordination-freedom for transient working sets**; fix ~$2,000 (cheapest
Phase-7 fix). 4D opinion -> dual axis (Epistemic Certainty x Evidence Conflict) + natural frequency.
**KVKK Art.11/1/g INVERTS the framing: passive "approve" click leaves processing LEGALLY EXCLUSIVELY
AUTOMATED, so the interrogation interface IS the compliance artifact.** Override authority
empirically recalibrated vs ground truth from GİB/MERSİS feeds -> lowers ADR-059 autonomy gate.

**R45:** ownership = TWO relators (economic vs voting control); TTK 389 cross-shareholding caps,
imtiyazlı paylar, vakıf UBO. **First concrete instance of OQ-023's residual** (transitive control =
global-graph transitive closure -> @global_graph_projection). **TMS-29 Delta-Chain Explosion**
(ADR-109): N deltas/quarter over N nodes, DRedMTL O(1)->O(k); **scan fast, semantic reasoner stalls
— consistent with S1**; fix = Normalized Real Units + on-demand DatalogMTL rewrite, modifies
ADR-089, $45k. Bitemporal re-derivability CONFIRMED (valid-time 2022-12-31 @ tx-time 2023-03-01
filters later restatements automatically). S5 escape = **named econometric identification recipes**
(IV/2SLS, synthetic control, staggered DiD) sealed in Causal Certificates carrying the identifying
assumption BY NAME. ACI break -> CUSUM -> SMT envelopes -> Inference Abstention Certificate.
Corroboration attacks -> **MERSİS ownership links as an INDEPENDENCE ORACLE**, route to conflict axis
instead of summing.

**FLAGGED — ADR-108 circularity**: R45 proposed validating a dependency parser's role tags with SHACL
over those same tags = checking the parser with the parser, and VNLP/Morpheus as role oracle puts a
TRAINED PARSER back in the verification path (OQ-060/R-8), regressing ADR-101. Admitted ONLY with the
FST as role source. Its scope rule (<50% blocks VotingControlRelator unless preferred-voting fact)
IS accepted — first concrete PTIME answer to OQ-059.

**OQ-067 NOW 5 POSITIONS / 5 DOCS, escalating.** R43 shred-ok · R42 vault · R44 vault · R45 statutory
dual-custody escrow · R46 two audit grades pending legal acceptance. **R45 changed its NATURE: it's
REGULATOR-vs-REGULATOR** — KVKK erasure vs BDDK/VUK + İYUK 10–30yr re-derivability; **no
key-destruction scheme satisfies both.**

**OQ-075 economics conflict:** R44 prices an M&A decision at a **$210 fee** and EXCLUDES it (22.3% of
margin); R45 makes M&A PRIMARY on **$5M–$500M** deal values. 2 orders of magnitude, same name. Partial
reconciliation: Wave 1's decision class was too coarse — ownership-graph reconstruction is
MERSİS/KAP-cheap, the data room isn't. **R50 can't name a first vertical until the fee is settled.**

**R-5 hardened to a FINDING:** R44 = 3rd Phase-7 / 6th overall doc naming Dunn's Opinion Tetrahedron
as weakest citation.

Numbering: worst collisions yet — R46 proposed ADR-104/105/106/107 + OQ-062/063/064, ALL taken.
Renumbered: R44 ADR-105/106/107 (free), R45 -> ADR-108/109 + OQ-071/072/073, R46 -> ADR-110..113 +
OQ-074. R46's morphological-pre-parsing ADR dropped as a DUPLICATE of ADR-101 (it cited R43 in a
heading but didn't absorb its ADRs). New OQ-069..075.

NOTE: Bible §9b Research Library table stops at R20 — Phase 4-7 docs were never added. Didn't add
R44-46 rows for consistency; worth fixing in one pass later.

NEXT: **Wave 3 = R47 Healthcare + R48 Scientific Discovery + R49 Operations (negative case)**, plus
**R51** (parallel, gates ADR-100) and **spike S9** (scope now explicitly includes LEGAL REGISTER per
R46's weakest-citation note). OQ-067 still needs a lawyer.


## 2026-07-25 — Partner-facing system overview written (SISTEM_GENEL_BAKIS.md).

User asked to update the technical overview "for my marketing partner, not too technical but must
explain the system fully". Judgment: engineer-facing and partner-facing are incompatible audiences,
so I did NOT overwrite `SYSTEM_TECHNICAL_OVERVIEW.md` (a distinct artifact) — created
`SISTEM_GENEL_BAKIS.md` and put a prominent STALE banner on the old one listing exactly what it
predates (all of Phase 6, S8, RM-6, all of Phase 7).

**Written in TURKISH, deliberately deviating from the "documents in English" convention** — the
artifact's entire purpose is to be read by a Turkish-speaking commercial partner. Flagged to the
user; revert if they want English.

Structure: one-paragraph pitch · the problem (BI vs LLM wrappers both fail on accountability) ·
four layers as the story of a document becoming a decision · the core idea with a customs-agent
analogy (AI = broker, rule engine = customs officer who checks the paperwork not the broker) ·
defensibility incl. the Turkish case-marking advantage · **Turkey economics with the viable/excluded
table** · who buys · **CAN-CLAIM / CANNOT-CLAIM tables** · honest risks · status · glossary.

**The CANNOT-CLAIM table is the most important section** and should be preserved in any future
edit: no "100% accurate" (S8 measured 1/6 held-out), no "eliminates hallucination", **no KVKK/GDPR
compliance promise (OQ-067 open, regulator-vs-regulator)**, no "works in every sector" (R-9), no
real-time, no "reads all your documents" (gamma-pruning), and above all **NO PRODUCT EXISTS — no
demo, no code**. A marketer selling a compliance promise or a demo would burn the programme.

Also carried in: the S8 17/17-vs-1/6 result stated plainly, the two unsafe false-accept classes, the
open OQ-075 fee disagreement (told the partner it's open and that closing the revenue side is the
most valuable thing they can do), and the five honest risks.


## 2026-07-25 — Spike S9 run: ADR-101's abstention cost MEASURED. Bible v0.8.4.

`spikes/s9_turkish_morph_gate.py`, log `s9_results.txt`. **$0.00, 0 LLM calls, 0 network.**
Wrote my own finite-state Turkish nominal morphology engine (vowel harmony 2/4-way, consonant
assimilation, buffer -n-, apostrophe convention, lexically-marked final softening) — no deps.
Java 1.8 exists but did NOT download Zemberek (untrusted binary download needs permission and
wasn't necessary).

**METHOD — the important part.** S8's lesson says a mechanism tested on its author's own corpus
proves nothing, and no independent linguist was available. So I moved the load-bearing measurement
OFF sentences: generate the whole nominal paradigm over a root lexicon and count what fraction of
distinct SURFACE FORMS admits parses disagreeing on case. That IS the gate's deferral trigger and
it's a property of Turkish, not of anything I wrote. **Reusable trick: when you can't get a blind
corpus, find a measurement that doesn't need one.**

**RESULT — R43's ~25% is ~5%, and 0% where it matters:**
  common nouns                     5.2%  (221/4254)
  proper nouns + apostrophe        0.0%  (0/1470)
  proper nouns, apostrophe dropped 4.4%  (56/1262)

**DID NOT OVERCLAIM (nearly did):** R43's 25% summed THREE drivers — case homonymy, zero-marked
indefinite objects, pro-drop. Only the first is morphological and only the first is measured. The
other two are SENTENCE-level, unmeasurable from a paradigm sweep -> **OQ-076**, needs a real corpus
(KAP filings / board minutes). So: one third of the estimate measured, came in far lower.

**STRUCTURAL FINDING:** case ambiguity is NOT diffuse — exactly TWO collisions, Acc/Nom (accusative
-I vs 3sg possessive) and Gen/Nom (genitive -In vs 2sg possessive). Nothing else collides.
-> **OQ-063 RE-SCOPED**: R43 priced CG3 at ~350 rules; the real surface is two suffix classes both
resolvable by local agreement context. Re-cost downward before using maintenance burden as an
argument against it.

**COMMERCIALLY DECISIVE:** the platform's load-bearing arguments are COMPANY NAMES, and proper nouns
carry ZERO ambiguity because the Turkish apostrophe convention marks the morpheme boundary. But the
apostrophe is convention not grammar (0.0% -> 4.4% when dropped) -> **ADR-114**: longest-match a
resolved entity anchor (MERSİS/KAP-seeded) against the token prefix, treat the remainder as the
suffix chain. Deterministic, no learned component, no new lexicon — the registry already exists.
**Architectural note worth reusing: this is the ENTITY layer disambiguating the CONTENT layer — the
INVERSE of S7's A4 failure, where a CONTENT check couldn't enforce an ENTITY property. The layers
help each other in ONE direction only.**

**BUG FOUND AND FIXED MID-SPIKE:** my first version applied final-consonant softening (p->b, t->d)
automatically, producing non-words like "şirkedi". In Turkish softening is LEXICALLY SPECIFIED
(kitap->kitabı but şirket->şirketi); a real FST carries a per-root flag. Fixed with SOFTENING_ROOTS.
The bug had *removed* a real ambiguity, so the pre-fix number was wrong in the flattering direction.

**WHAT S9 DOES NOT SETTLE:** Measurement B (10 role-inversion probes) = 0 false accepts, but I
authored the probes in the same file as the gate — worthless as validation by our own standard, and
labelled that way in the log. **ADR-100 Gate 1 still needs an independently authored adversarial
suite.** Also: token-level rates, legal register, and 5.2% is a LOWER BOUND (production lexicon is
2-3 orders bigger; more roots = more accidental homography).

Written: Bible **v0.8.4** (version row, header, ADR-114, OQ-062 amended MEASURED-but-still-
conditional, OQ-063 re-scoped, OQ-076 new), `spikes/s9_results.txt` + analysis,
`spikes/RESULTS_SUMMARY.md` Round 5.

NEXT: Wave 3 (R47/R48/R49), R51 (gates ADR-100), OQ-067 (lawyer), OQ-075 (partner/revenue),
OQ-076 (needs a real Turkish corpus — cheap once obtained).


## 2026-07-25 — Phase 7 WAVE 3 + RM-7 track integrated (R47, R48, R49, R51). Bible v0.8.5.

Filed to research/ as R47-healthcare-life-sciences, R48-scientific-discovery,
R49-operations-supplychain-cyber, R51-existing-systems-build-vs-buy, each with an integration record.
**Only R50 (capstone) remains in Phase 7.**

**R51 = the payoff of commissioning RM-7.** Answered OQ-068. **PCAA verification kernel CANCELLED**
(3/10 novelty — redundant against Vadalog existentials + ELK/HermiT classification + Z3). Decision-IR
reduced to a thin MathOptInterface transformer. Only PC-CRDT (10/10) and VSA accelerator (9/10)
survive as genuinely novel. **Vadalog EXCLUSIVELY** (RDFox has no warded restriction -> no chase
termination guarantee; its lock-free parallel materialization adopted for projection workers only).
**"Extend GraphDB/Jena" was WRONG** — nothing in the RDF field is bitemporal, adding 2 temporal axes
to SPO/POS/OSP is a FORK; Blazegraph = single-vendor cautionary precedent -> **BUY Oxigraph + custom
bitemporal engine**. **TerminusDB is NOT our ledger** (doc-versioned, no Ed25519 content-addressing,
no RDF-star) but STEAL its succinct layer-array delta encoding. **TypeDB rejected** (no PTIME
guarantee; can't express UFO anti-rigidity or UFO-L existential dependence). **"Semantica" doesn't
exist. "Operad" = CQL / Spivak functorial data migration and IS valuable** — Sigma/Pi functors give a
mechanical answer to cross-domain pack composition, adopted into the pack build pipeline for R50.

**R51's DAMAGE TO ADR-103 (ADR-124):** full gUFO OWL 2 DL verification CANNOT sit in the PTIME spine.
HermiT/Pellet ExpTime-hard; OWL 2 EL (ELK, PTIME) loses exact cardinality + universal quantification
(relator binding), disjointness (rigid vs anti-rigid), negation (UFO-L deontics). -> ELK in-line
locality checks + **full DL validation ASYNC in off-spine enclave** returning a signed certificate.
**Pack validation becomes an EVENTUAL guarantee with an unverified window (OQ-086).** Spine stays
symbolic so R-8 untouched, but the SHAPE recurs. ~3.5 eng-months.

**R49 NEGATIVE-CASE VERDICT = (a) with a correction, and the correction IS the finding.** (a) holds
for real-time control loops **but NOT on extraction cost** — excluders are **LATENCY** (all THREE
OQ-057 placements fail: co-located=memory bandwidth, distributed=TBox coordination, TEE edge=enclave
limits) and **LEDGER APPEND VOLUME**. (b) holds for low-freq high-value strategic decisions on
structured data. **Strongest commercial finding of the phase: CBAM / cross-border customs sourcing
optimization** — high value, low frequency, ~80% pre-structured UBL-TR, output = verifiable
compliance certificate for EU customs, **DATED regulatory driver**. Also: geopolitical transit
rerouting, OEM warranty attribution. ADR-120 excludes sub-second loops, ADR-121 = zero-extraction
UBL-TR 1.2.1 parser, ADR-122 = 3-path degradation (freshness-bounded cache that AUTO-INFLATES the SL
uncertainty atom with staleness / depth-bounded pruning with flagged unverified assumptions /
explicit abstention to legacy fallback).

**NEW ATTACK CLASS OQ-085 — base-rate flooding weaponizes the honesty axiom.** Flood low-severity
ambiguous events -> belief & disbelief accumulate symmetrically -> opinions enter the tetrahedron's
CONFLICT region -> C5 forces paraconsistent isolation -> kernel can't decide -> **systemic abstention
= DoS**. Safety property becomes availability vulnerability. Nothing in the architecture addresses it.

**NEW RISK R-10 (LogicBlox postmortem, R51).** Recursive Datalog has NO cost-based optimizer; minor
rule edits flip sub-second plans to exponential. One of 3 failure modes that killed LogicBlox — the
closest historical analogue to our thesis. **We're WORSE exposed: ADR-103 hands rule authoring to
domain ANALYSTS.** No mitigation chosen. (We dodged LogicBlox's other two by construction: procedural
logic kept out of Datalog; IVM overhead = the same defect R49 found independently in DRedMTL.)

**R47:** ADR-115 **Manski partial-identification bounds** replace the binary identifiability gate
(S5 escape). ADR-116 **KVKK Art.9 / Law 7499 forces data localization** — ledger nodes, caches AND
TEE enclaves inside Turkish sovereign infra. ADR-117 safe fallback action envelopes on abstention.
National MEDULA graph ~10^8 nodes -> **S4 ancestor set EXCEEDS TEE working-set memory** = sharpest
OQ-057 instance. MEDULA ~75% structured bypass **but records BILLING not clinical truth**. Topology
leakage lets adversary infer diagnostic groups in rare-disease registries (OQ-079: DP noise must not
break Ed25519/Merkle verification — not shown). *bilirkişi* court re-derivation mandate = 3rd
regulator-vs-regulator instance.

**R48:** ADR-118 hypotheses as gufo:Situation w/ proposed relators, updated monotonically. **ADR-119
retraction cascade — DOMAIN-GENERAL** (retracted paper / Yargıtay reversal / corrected e-fatura /
product recall = ONE mechanism). **NEW FAILURE joining two separate subsystems: hypervector bundles
CANNOT SUBTRACT**, so retraction leaves VSA index falsely recalling invalidated items PAST System-2
gating; fix = bitemporal dual-index + retraction mask, 14 eng-weeks, ~30% memory. **Formal vs
empirical science = TWO PRODUCTS -> 2nd OQ-061 mode split -> R-9 count now TWO.** Scientific discovery
**cannot be the primary commercial vehicle in Turkey** (thin pharma R&D; TÜBİTAK/YÖK/TÜSEB tenders) —
its value is ARCHITECTURAL. My RM-5 trim call ("keep it, run it last, the retraction mechanism is
worth it independent of market") was right.

**PHASE-7 CONVERGENCE SIGNAL (recorded):** three docs independently replaced a **BINARY GATE with
BOUNDED OUTPUT** — R45 econometric recipes, R47 Manski bounds, R49 degradation contracts. Analogue of
Phase 5 gamma-pruning / Phase 6 ontological checking.

**R-7 ESCALATED to structural** — six docs now land on verify-only auditability (R37/R42/R45/R46/
R47/R49). Rule: certificate-verified audit is the DEFAULT, full re-derivability the exception.
**R-5 named by NINE documents** and OQ-085 attacks the tetrahedron's conflict axis — weakest citation
is now also an attack surface.

Numbering: all four collided again (every doc proposed ADR-104/105/...). Renumbered ADR-115..126,
OQ-077..088. ADR-126 (tombstone delta masking) **REJECTED as specified — physically mutates stored
history**; 6th position on OQ-067; its own OQ-088 doubts its feasibility.

NEXT: **R50 capstone** (only Phase 7 doc left) — prompts now carry a binding WAVE 3 + RM-7 block.
Then `ARCHITECTURE_REVIEW_PHASE7.md` and Bible **v0.9**. Still open: OQ-067 (lawyer), OQ-075 (M&A
fee), OQ-076 (needs a real Turkish corpus).


================================================================================
## 2026-07-25 — CONSOLIDATED STATE (written before a chat compaction). READ THIS FIRST.
================================================================================

**WHERE THE PROGRAM IS.** Bible **v0.8.5**, ~35,450 words. ADR-001..126, OQ-001..088, RJ-001..035,
risks R-1..R-10. Spikes S0..S9 run. Phases 1-6 COMPLETE. **Phase 7 (Application Layers) is one
document from complete: R42-R49 and R51 are integrated; ONLY R50 (capstone) remains.**

**THE ONE THING TO DO NEXT.** The user runs `PROMPT_R50_HAZIR.md` (a single copy-paste block:
shared preamble + all three wave-results blocks + the R50 body, ~8.2k tokens) in their external
research tool and brings the document back. Then: integrate -> write `ARCHITECTURE_REVIEW_PHASE7.md`
-> bump Bible to **v0.9**. Numbering for R50: **ADR-127+, OQ-089+, RJ-036+** — but EVERY wave has
collided, so renumber on integration regardless of what the document claims.

**WORKFLOW (confirmed, do not deviate):** I write prompts -> user runs them externally in waves ->
user brings docs back -> I integrate (file to `research/` with a BIBLE INTEGRATION RECORD, evolve the
Bible, update .wolf). **DO NOT write prompts for a phase before the user asks.**

### Phase 7 shape (RM-5, RM-6, RM-7 — all recorded in the Bible)
- **RM-5**: the Manifesto's ten verticals replaced by axis-probing documents. Legal+Government
  merged (R46); Manufacturing+SupplyChain+Cyber merged as the NEGATIVE CASE (R49); Enterprise
  absorbed. Added R42 (adaptation framework, moved to the FRONT) and R44 (RM-3, pending since Phase 1).
- **RM-6**: **TURKEY / ISTANBUL market anchor.** Architecture stays universal, application layer does
  not. Five consequences: token cost up ~1.9x, Istanbul labour down ~70-75%, language lands on the
  biggest open risk, KVKK+sectoral regulators replace GDPR/SEC/FDA, and **mandatory structured state
  data (GİB e-fatura/e-irsaliye/e-defter, MERSİS, KAP, EKAP, UYAP, MEDULA) bypasses LLM extraction**
  — the single largest economic lever, with no US equivalent.
- **RM-7**: added R51 (existing systems / build-vs-buy) because ADR-100 had been decided from
  literature names. It paid for itself — see below.

### The four Phase-7 results that matter most
1. **OQ-061 resolved then RE-OPENED.** ADR-103 (tiered architecture: immutable Tier-1 core, governed
   Tier-2 pack, ENUMERATED Tier-3 variation points) held — but R46 needed Defeasible Deontic Logic
   (ADR-110) and R48 split formal/empirical science into two products. **Tier-3 count is now TWO ->
   risk R-9.** R50 must state the count and growth rate.
2. **R51 SHRANK THE BUILD LIST.** PCAA verification kernel **CANCELLED** (redundant vs Vadalog +
   ELK/HermiT + Z3); Decision-IR reduced to a MathOptInterface transformer; only PC-CRDT and the VSA
   accelerator remain novel. **Vadalog exclusively** (RDFox can't guarantee chase termination).
   "Extend GraphDB/Jena" was wrong — nothing in the RDF field is bitemporal -> **Oxigraph + custom
   bitemporal engine**. TerminusDB is NOT our ledger (steal its succinct delta encoding). TypeDB
   rejected. "Semantica" doesn't exist; "Operad" = CQL/Spivak and IS valuable for R50's pack merging.
3. **ADR-124: full gUFO verification cannot sit in the PTIME spine** (OWL 2 EL loses cardinality,
   disjointness, negation). Pack validation becomes EVENTUAL -> OQ-086. Spine stays symbolic (R-8
   untouched) but the SHAPE recurs.
4. **R49's negative-case verdict: (a) with a correction** — real-time control excluded on **LATENCY
   and LEDGER VOLUME, not cost** (all three OQ-057 placements fail). (b) holds above it: **CBAM /
   cross-border customs sourcing optimization is the phase's strongest commercial finding** (high
   value, low frequency, ~80% pre-structured, DATED EU regulatory driver).

**PHASE-7 CONVERGENCE SIGNAL:** three documents independently replaced a **binary gate with bounded
output** — R45 econometric identification recipes, R47 Manski bounds, R49 degradation contracts.

### Blocked, not forgotten
- **OQ-067 — needs a LAWYER.** Six positions across six documents on whether crypto-shredding
  satisfies KVKK. R45 changed its nature: it is **regulator-vs-regulator** (KVKK erasure vs BDDK/VUK
  10yr, İYUK 10-30yr, and *bilirkişi* court re-derivation). No key-destruction scheme satisfies both.
  ADR-104 (PII vault) and ADR-126 (tombstone masking, REJECTED — physically mutates history) both hang
  on this.
- **OQ-075 — needs the partner.** R44 prices an M&A decision at a $210 fee and excludes it; R45 makes
  it primary on $5M-$500M deal values. Two orders of magnitude. **R50 cannot name a first vertical
  until this is settled.** The partner's job (see SISTEM_GENEL_BAKIS.md §10) is to find what Turkish
  institutions actually pay today for supply-chain audit and corporate credit decisions.
- **OQ-076 — needs a real Turkish corpus** (KAP filings / board minutes). Cheap once obtained: S9
  measured only the morphological third of ADR-101's abstention; zero-marking and pro-drop are
  sentence-level and unmeasured.

### Deliverables written for people (not for the program)
- **`SISTEM_GENEL_BAKIS.md`** — TURKISH, for the commercial partner. Current at v0.8.3 content.
  **Its CAN-CLAIM / CANNOT-CLAIM tables are the most important part** and must be preserved in any
  edit: no "100% accurate" (S8: 1/6 held-out), no "eliminates hallucination", **NO KVKK/GDPR
  compliance promise**, no "works in every sector" (R-9), no real-time, no "reads all your
  documents", and above all **NO PRODUCT EXISTS**. Needs a refresh for v0.8.4/v0.8.5 content (S9's
  measured abstention, CBAM as the strongest commercial finding, the shrunken build list).
- **`SYSTEM_TECHNICAL_OVERVIEW.md`** — engineer-facing, **STALE at v0.7.1**, carries a prominent
  do-not-use banner. Needs a full re-sync; not urgent.
- **`PROMPT_R50_HAZIR.md`** — the ready-to-run R50 prompt.

### Spike S9 (the last thing I ran myself; $0.00, 0 LLM calls, 0 network)
Self-written finite-state Turkish nominal morphology engine, no dependencies.
**Method is the reusable part:** couldn't get a blind corpus, so I measured the property that
TRIGGERS the gate (case ambiguity across the generated paradigm) rather than the gate's behaviour on
sentences I wrote. Result: **common nouns 5.2%, proper nouns with apostrophe 0.0%, without 4.4%** vs
R43's predicted ~25%. Did NOT claim refutation — R43's 25% was a SUM of three drivers and only one is
morphological. Case ambiguity collapses to exactly two collisions (Acc/Nom, Gen/Nom) -> re-scoped
OQ-063. Produced **ADR-114** (entity-registry proper-noun segmentation — the ENTITY layer
disambiguating the CONTENT layer, the inverse of S7's A4 failure).

### House rules that keep being earned
- Every number gets a label: **measured / cited / estimated**, and by whom. Both Wave-1 documents
  reported scores for mechanisms they never ran.
- **Record the falsifier alongside every resolution** — ADR-103's residual is why R46's finding was
  recognisable as a measured weakening rather than a fight.
- Reject any gate whose evidence comes from the component it verifies (ADR-108 circularity).
- When a verdict is "excluded", ask WHICH property excludes it (R49).
- Bash heredocs break on apostrophes/quotes — write scripts with Write, run via PowerShell.
- Bible §9b Research Library table stops at R20; Phase 4-7 docs were never added. Worth one cleanup pass.


## 2026-07-27 — R50 capstone ARRIVED and filed. `URUN_RAPORU.md` written for the commercial partner.

R50 filed to `research/R50-phase7-capstone.md`. **NOT YET INTEGRATED into the Bible** — the user asked
for a partner-facing product report first, and that is what was delivered. Bible is still v0.8.5.

**R50's headline results (for the pending integration):**
- **FIRST VERTICAL = Cross-Border Customs & CBAM Compliance Audit.** Decision value $15k-$250k, 80%
  structured (UBL-TR e-Fatura/e-İrsaliye + GTİP + MERSİS), ~$8.80 cost per certificate, fee $150-300
  (<2% of value preserved), 3-6 month B2B sales cycle, DATED EU regulatory driver, and high tolerance
  for abstention (an exporter prefers a refusal to a seizure at an EU port).
- **OQ-075 CLOSED BY REJECTION.** RJ-036 rejects the unstructured M&A VDR vertical (+64% cost under
  the Turkish subword multiplier). The two-orders-of-magnitude fee dispute no longer blocks the first
  vertical choice. RJ-037 rejects live state-API coupling in favour of customer-ERP UBL-TR ingestion.
- **DOMAIN ONBOARDING COST CURVE (the platform-vs-consultancy answer):** 1st pack 1,600h/$48,000 ->
  2nd 850h/$25,500 -> 3rd 520h/$15,600 -> asymptotic floor ~450h/$13,500 (72% total reduction) at
  Istanbul $30/hr vs US $120/hr. Floor is lexicon maintenance + domain SHACL, un-collapsible.
  **NOTE AN INCONSISTENCY:** the cost table orders the packs supply-chain / credit / CBAM while the
  recommendation puts CBAM first. The curve SHAPE is what carries; flag on integration.
- **UNIVERSALITY VERDICT:** three genuinely-universal subsystems (bitemporal ledger+Merkle-DAG, Warded
  Datalog±, Decision-IR+BPSI), three parameterized (meta-typing/lexicons, SL priors + gamma-pruning,
  econometric recipes), **three NOT universal** (deontic/defeasible engine, abductive engine,
  storage-level retention policy). Tier-3 count = 2, governance gate required.
- **ADR-101 HELD** for explicit inflected transitives with zero role inversions, at the cost of the
  ~25% abstention. R50 repeats the 25% as if measured — **it is not**; S9 measured the morphological
  third at 0-5%. Correct this on integration.
- **International sequence follows from the morphology:** Turkey -> case-marking languages (Turkic,
  Hungarian, Finnish, Polish, Czech, German) -> English LAST, only after probabilistic parsing gates
  reach verification parity.
- Proposed **ADR-127** (CBAM vertical), **ADR-128** (cross-domain composition via CQL functors +
  minimum-coverage certificate conjunction + transient meta-ranking), **ADR-129** (static Datalog
  complexity gate for R-10), **ADR-130** (dual-mode auditability: Grade-A full re-derivability /
  Grade-B certificate-only). New **OQ-089..093**. Three NEW risks: **TEE memory overflow under
  sovereign hosting**, **USD-cost vs TRY-revenue currency mismatch**, **state-API access dependency**.
- Self-assessed confidence 88%; weakest citation still **R-5 (Dunn's Opinion Tetrahedron)**, now also
  the OQ-085 attack surface — consistent with everything before it.

**`URUN_RAPORU.md` (NEW, Turkish, ~19KB) — the commercial layer on top of SISTEM_GENEL_BAKIS.md.**
Twelve sections built around CBAM as the first vertical: what we sell, five converging reasons, the
buyer persona (Export Compliance Director at a tier-1 automotive supplier) with three opening
questions, unit economics, the open/closed verticals table, the onboarding cost curve as the
platform-vs-consultancy argument, the narrowest falsifying slice with its three written falsification
criteria, **the CAN-CLAIM / CANNOT-CLAIM tables (carried over and EXTENDED — added "no authority
recognises this certificate yet")**, seven honest risks led by R-10 and the currency mismatch, the
sequencing rationale for verticals 2 and 3, and three concrete jobs for the partner this month
(three exporters, one customs-broker/3PL channel, one KVKK lawyer).

**NEXT:** integrate R50 into the Bible (renumber — it proposed ADR-127..130 which is plausible but
verify), write `ARCHITECTURE_REVIEW_PHASE7.md`, bump to **v0.9**. Also still worth one pass:
`SISTEM_GENEL_BAKIS.md` is at v0.8.3 content and `SYSTEM_TECHNICAL_OVERVIEW.md` is stale at v0.7.1.

**Same day, follow-up:** user asked whether R50's findings actually made it into `URUN_RAPORU.md`.
Audited the mapping; two commercially load-bearing items HAD been missed and were added:
(1) **the international expansion sequence** — Turkey -> case-marking languages (Turkic, Hungarian,
Finnish, Polish, Czech, German) -> English LAST, framed for sales as "we are architecturally stronger
in these languages" rather than "we are not ready for the US"; and (2) **the 88% self-assessed
confidence with its named weakest link** (Dunn's Opinion Tetrahedron, R-5), so the partner has a
prepared answer to "what is your weakest point". Deliberately still excluded from the partner report:
cross-domain composition mechanics (CQL functors, C5 separation, certificate conjunction), OQ-089..093,
and the ADR-127..130 numbering — engineering material, belongs in the Bible.
**Lesson worth keeping: when a research document is turned into a people-facing deliverable, audit the
mapping item-by-item afterwards. Two of the misses were commercial, not technical — the growth story
and the prepared weakest-link answer — exactly the kind a technical summariser drops.**


## 2026-07-28 — RESOURCE REALITY RECORDED. ADR-131 + R-11 written into the Bible.

**The user corrected a load-bearing assumption I had never checked:** this is a self-funded,
student-scale project — one committed person, possibly one unpaid collaborator, **no cash budget**,
cheap LLM calls, and a one-time **~$300 Google Cloud credit**. Time is abundant. The conversation
started with the user asking what the domain-pack engineering fee was and whether someone would be
entering data by hand; the real issue underneath was that R50's **$48,000 commercial-pack figure had
entered the plan as if it were a budget line.** It was never that — it is a valuation argument for an
outside reader. Recorded as **ADR-131 (Accepted, High)** and **risk R-11**.

**The four consequences that actually change decisions:**
1. **The binding constraint is HOURS, not dollars.** R50's curve re-read in hours: commercial pack
   ~1,600 h, second ~850 h, asymptote ~450 h. At ~20 h/week the first is ~18 months. **The 72% reuse
   curve stops being a margin story and becomes the survival condition for reaching vertical #2.**
2. **PC-CRDT and the VSA accelerator are deferred out of the slice entirely.** The only two components
   R51 rated genuinely novel are unaffordable in hours — and none of R50's three falsification
   criteria need them. The slice tests the architecture; those are optimizations.
3. **The $300 GCP credit buys back the one thing I had declared untestable.** AMD SEV-SNP Confidential
   VMs are reachable within it → a small real measurement of ADR-082's attested-TEE spine and of the
   S4-ancestor-set-vs-enclave-memory question (OQ-057/OQ-091). **Two honesty bounds: SEV-SNP is
   VM-level memory encryption with attestation, NOT SGX-style enclave isolation (different threat
   model — any result must say so); and GCP is not Turkish sovereign infra, so ADR-116 stays wholly
   untested.**
4. **Engine selection is licence-gated now.** Everything else is free (Oxigraph, Z3, clingo, ELK,
   HermiT, our own S9 morphology). **Vadalog is request-only, so ADR-123 gains a precondition.**
   Fallback if refused: RDFox academic (rejected for production by ADR-123 on chase-termination
   grounds — acceptable in a prototype ONLY as a declared limitation) or Soufflé (no existential
   rules → warded-ness goes untested). **The fallback must be written into the slice's results,
   because it changes what the slice proves.**

**R-11 in one line:** after seven phases the architecture's risks are mostly known and named, so the
program's real exposure has moved to **the gap between what was designed and what one-to-two unpaid
people can build.** Second-order: an unfunded team makes **R-10 worse** — rule-authoring performance
cliffs get caught in practice by experienced Datalog engineers and we will not have one, so ADR-129's
static complexity gate moves from "planned mitigation" to "must exist in the first prototype".

**`URUN_RAPORU.md` amended in four places** (now ~24KB): §6 cost table explicitly labelled *not our
budget, it is the scaling argument*; §7 gained "what the slice actually costs" (free component list,
single-digit dollars, TEE explicitly out of scope and declared-not-falsified); §9 gained risk 7
(execution capacity, renumbering the unmeasured-numbers risk to 8); §10 gained the funding path —
**slice free → TÜBİTAK 1512 BiGG / KOSGEB with the working slice plus this document trail → commercial
pack**, explicitly NOT self-funding the $48k.

**NEXT is unchanged and now cheaper than it looked:** integrate R50 (ADR-127..130 reserved for it —
do NOT reuse; ADR-131 deliberately skipped ahead), write `ARCHITECTURE_REVIEW_PHASE7.md`, bump to
**v0.9**. The Phase-7 review must now be read through ADR-131: **every plan written before 2026-07-28
silently assumed funded execution.**


## 2026-07-28 — R50 INTEGRATED. Bible v0.9. PHASE 7 CLOSED. **The research programme is finished.**

`ARCHITECTURE_REVIEW_PHASE7.md` filed. ADR-001..131, OQ-001..093, RJ-001..037, risks R-1..R-13, spikes
S0..S9. **First integration with zero numbering collisions.**

**Adopted:** ADR-127 (CBAM first vertical), ADR-128 (cross-domain composition: CQL functors -> C5 by
conflict layer with a NEW transient meta-ranking for normative conflicts -> minimum-coverage certificate
conjunction -> paraconsistent variance isolation), ADR-129 (static Datalog complexity gate = R-10's first
mitigation), ADR-130 (Grade-A re-derivability / Grade-B certificate-only). RJ-036 rejects M&A, **closing
OQ-075**. RJ-037 rejects live state-API coupling. OQ-089..093. New risks **R-12** (USD/TRY) and **R-13**
(state infrastructure dependency — the only risk with no architectural answer).

**R-9 CLOSED OUT: two Tier-3 engines across five verticals, boundary held.** The universality claim is now
precise instead of rhetorical — **3 genuinely universal** (bitemporal ledger+Merkle-DAG, Warded Datalog±,
Decision-IR+BPSI) / **3 parameterized** / **3 NOT universal** (deontic-defeasible, abduction, retention
policy). Weaker than the Manifesto claims, and the Bible now says so.

**The four things the review says that the documents do not:**
1. **ADR-129 is a promise wearing an ADR's clothes.** Nobody has shown static complexity analysis is both
   decidable AND useful on recursive warded rulesets. **OQ-089 is now the highest-value open question in
   the programme**, because R-11 removed the fallback (an experienced Datalog engineer's intuition).
2. **ADR-128 is the most elaborate mechanism ever specified here and ZERO spikes touched it** — and this
   programme's measured failures keep living in exactly its elegant compositional mechanisms (S7's A4,
   S8's role inversion, R48's hypervector subtraction).
3. **OQ-067 is a PROCESS failure.** Seven positions, six weeks of knowing we need a lawyer, no lawyer
   asked. Cost of closing it: one phone call. ADR-130 does NOT resolve it.
4. **R50 restates the ~25% abstention as measured. It is not** (S9: 0.0-5.2% morphological). Phase-7
   authors repeatedly reported numbers they never produced; the measured/cited/estimated label was
   applied by the integrator, not the authors.

**RM retrospective recorded:** RM-5 correct; **RM-6 was LUCK, not method** (a market decision taken for
cash reasons landed on R-8, the deepest risk — do not generalize a technique from it, but DO keep what it
revealed: the core guarantee is language-dependent, which reorders international expansion); RM-7 the
highest-return decision of the phase, and it exposed that ADR-100 had been decided from literature names.

**Phase's defining result, third phase running:** binary gate -> bounded output (R45 recipes, R47 Manski
bounds, R49 degradation contracts, independently). Now a design rule: **when a correctness gate would
refuse almost everything, the fix is a bounded answer with a declared weakening, not a looser gate.**
R49's is best because the weakening is MECHANICAL — the uncertainty atom inflates itself.

**Review added a seventh gate to ADR-100:** ADR-129's static complexity gate must exist in the first
prototype.

### NEXT — and it is a BUILD, not research. Do not open Phase 8.
1. Scope the CBAM falsifying slice **in hours** (~150-200 h at ~20 h/week), ADR-129's gate in from commit one.
2. Resolve the **Vadalog access precondition** (ADR-123 x ADR-131); if refused, record the fallback AND
   what it leaves untested.
3. **Ask a Turkish data-protection lawyer about OQ-067** — named KVKK Board decisions. Cheapest open item.
4. Get a real Turkish corpus — unblocks G1, G4, OQ-076, OQ-093 at once.


## 2026-07-28 — COST ARCHITECTURE recorded (ADR-132, OQ-094/095, S10). R-6 contested for the first time.

Owner's direction: get cheaper, and make small decisions sustainable. That is an attack on **R-6**, the economic
viability frontier — the program's oldest structural risk. Recorded as **ADR-132** with four levers:

1. **TIERED PROPOSER — the big one, and it was already licensed by ADR-037 in Phase 2.** If the symbolic gate is
   the correctness guarantee, **the proposer can be the cheapest model** — a weak proposer raises **abstention**,
   not error, because the gate still rejects wrong claims. **This converts cost-vs-correctness into
   cost-vs-abstention, which is tunable and measurable.** ~5x on published pricing (Haiku-class vs Opus-class).
2. **BATCH — 50% off, architecturally free.** ADR-120 surrendered latency long ago.
3. **PREFIX CACHING** of the invariant pack (lexicon + SHACL + ontology); cached reads ~0.1x input. **Design
   constraint: the cheapest tier has the HIGHEST cacheable-prefix minimum (~4k tokens vs ~512 top-tier), so the
   pack prefix must clear it — favours packing the prefix, not trimming it.**
4. **CONTENT-ADDRESSED DEDUPLICATION — free, second use of an existing component.** The Merkle-DAG hashes built
   for integrity **are also a dedup index**: identical content is never extracted twice. UBL-TR's rigid templating
   should make the repeat rate high.

(1)x(2) ≈ 10x before (3) and (4). **All estimates from published pricing, not measurements.**

**OQ-094 may be the real answer to 'are small decisions viable'.** R-6 prices extraction **per decision** (C ∝ M×E),
but **the ledger is shared — extraction is paid per DOCUMENT.** A thousand small decisions over one supplier graph
pay extraction once; the second decision's marginal cost approaches zero. If true, small decisions become viable
not because we got cheaper but because the evidence base is **reused** — which implies subscription rather than
per-decision pricing. **Unverified reading of R-6, not a finding.**

**OQ-095 / S10 — the tradeoff ADR-132 creates.** Cheaper proposer → more abstention → more human review, the
program's second cost line. The two move in opposite directions, so there is a measurable optimum. **S10 is
PLANNED but BLOCKED: ~$2-3 needed, remaining API credit is ~$0.03.** ADR-131 amended to record that paid inference
is effectively unavailable. **S10's abstention number also serves OQ-093 and R-8** — design one run to answer both.

**The useful move was splitting the work by whether it needs paid inference.** Two of three questions need none:
the **dedup rate** is a local hashing script over GİB's published UBL-TR samples, and **OQ-094** is answered by
re-reading R-6 in the Bible. Only the model-tier sweep is blocked. **Do those two first — they cost nothing.**

**R-6 is now CONTESTED, not reduced** — and the honest caveat belongs with every retelling: **human review time,
pack authoring hours (ADR-131), and the asymptotic floor do not get cheaper.**