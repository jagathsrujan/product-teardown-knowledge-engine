# PTKE Roadmap

> **Status:** Concept / RFC — No implementation exists yet. This roadmap describes the intended build sequence.

This roadmap tracks the phased development of the Product Teardown Knowledge Engine from open architecture specification through multi-vertical production deployment.

---

## Phase 0 — Architecture Specification *(Current)*

- [x] Executive summary and architectural paradigm defined
- [x] Four-dimensional data taxonomy documented (P/E/M/L-Data)
- [x] Multimodal ingestion pipeline architecture designed
- [x] Engineering Knowledge Graph schema specified
- [x] Three-tier model architecture defined (Agentic RAG + LLM + Physics)
- [x] Technical bottleneck and mitigation analysis completed
- [x] MVP smartwatch vertical roadmap drafted
- [x] Agentic coding execution plan documented
- [x] Bengaluru ecosystem and sovereign infrastructure mapped
- [x] 16-week budget estimate completed
- [x] Success metrics and evaluation framework defined
- [x] Public repository created (Apache 2.0)

---

## Phase 1 — Data Foundation *(Weeks 1–4)*

**Goal:** Validate data pipeline and build the "Gold Dataset" ground truth.

- [ ] Assemble core team (Principal Architect + 2 ML Engineers + 1 Data Engineer)
- [ ] Set up Yotta Shakti Cloud environment (H100 cluster + MinIO object store)
- [ ] Deploy LangGraph agent orchestration framework
- [ ] Build `DataScout` agent: YouTube scraper (yt-dlp + API) targeting 50 teardown channels
- [ ] Build iFixit repair guide parser
- [ ] Build Amazon/Reddit review scraper with aspect-based sentiment
- [ ] Curate "Gold Dataset": 20 manually annotated smartwatch teardowns at IKP EDEN
- [ ] Implement data quality scoring (resolution, audio, annotation density)
- [ ] Legal review: India Copyright Act 1957 + transient processing architecture sign-off

**Milestone:** 500 raw teardowns collected, 20 gold-annotated, legal architecture validated.

---

## Phase 2 — Extraction Pipeline *(Weeks 5–8)*

**Goal:** Structured schemas and B-rep models for 100 products.

- [ ] Deploy Whisper V3 for ASR with word-level timestamp alignment
- [ ] Deploy SAM 2 for component instance segmentation across video frames
- [ ] Deploy EC-YOLO + Balanced-YOLOv3 + DyHead for PCB and fastener detection
- [ ] Deploy Grounded-VideoLLM + Hierarchical Prototype Alignment for cross-modal grounding
- [ ] Deploy CADFS + B-repLer for B-rep topological reconstruction from teardown images
- [ ] Build PaddleOCR pipeline for PCB silkscreen and regulatory markings
- [ ] Implement `GroundingToken` schema generation (JSON-LD)
- [ ] Implement STEP file output pipeline per product
- [ ] Deploy `PerceptionParser` and `SchemaEngineer` agents

**Milestone:** 100 products with structured JSON-LD schemas + STEP B-rep files.

---

## Phase 3 — Knowledge Graph Construction *(Weeks 9–11)*

**Goal:** Populate EKG with 100 products, 3,000 components, 500 failure modes, 100 B-rep topologies.

- [ ] Define core Product Modelling Ontology (ISO 10303 + BFO extensions) for smartwatch domain
- [ ] Build ETL pipeline: JSON-LD/STEP → Neo4j
- [ ] Implement vector embeddings (E5-mistral-7b-instruct) for component descriptions and failure modes
- [ ] Deploy Weaviate vector database
- [ ] Build hybrid query interface (Cypher + vector ANN search + Reciprocal Rank Fusion)
- [ ] Implement competitive benchmarking traversal queries
- [ ] Deploy `KnowledgeWeaver` agent with entity disambiguation (SentenceTransformers/Zingg)
- [ ] Validate B-rep geometric accuracy against CMRIT Makerspace 3D scan ground truth

**Milestone:** Queryable EKG with 100 products and functional hybrid retrieval.

---

## Phase 4 — Agentic RAG + Physics Engine *(Weeks 12–14)*

**Goal:** Functional engineering Q&A system benchmarked against human mechanical engineers.

- [ ] Fine-tune Llama 3.1 70B on smartwatch-specific instruction dataset (synthetic + real)
- [ ] Implement full Agentic RAG with LangGraph: Routing Agent → Query Planner → ReAct agents
- [ ] Build TAPS (Tensor-decomposition A Priori Surrogates) validation layer
- [ ] Integrate CalculiX/FreeCAD FEA scripts for digital twin sandbox
- [ ] Build SymPy/SciPy constraint engine for material compatibility and static equilibrium
- [ ] Develop web UI for engineering Q&A with multimodal grounding visualization
- [ ] Deploy `ReasoningDev` and `SafetyGuard` agents
- [ ] Blind benchmark: PTKE answers vs. 3 CPDM/DESE human engineers (20 engineering queries)

**Milestone:** System achieves >70% RAG precision on engineering benchmark.

---

## Phase 5 — Validation & Demo *(Weeks 15–16)*

**Goal:** Demonstrate predictive capability on a newly launched smartwatch.

- [ ] Select a smartwatch launched after Phase 1 data cutoff (no training data leakage)
- [ ] Run PTKE prediction pipeline using only public marketing specs + competitor graph data
- [ ] Perform physical teardown at IKP EDEN; compare AI predictions to actual measurements
- [ ] Generate engineering report: "Design recommendations for sub-$50 smartwatch housing with 5ATM rating"
- [ ] Prepare investor/technical demo package
- [ ] Publish evaluation results and benchmark datasets

**Milestone:** Failure mode prediction accuracy >70% on prospective holdout smartwatch.

---

## v1.0 — Smartwatch Vertical Release

- [ ] Open-source evaluation benchmark (smartwatch engineering Q&A dataset)
- [ ] Public demo endpoint
- [ ] Technical paper / preprint on arXiv

---

## v2.0 — Multi-Vertical Expansion *(Post-MVP)*

- [ ] TWS earbuds vertical (acoustic driver physics, touch capacitive control complexity)
- [ ] Laptop/ultrabook vertical (thermal design, chassis rigidity, hinge fatigue)
- [ ] Industrial sensors vertical (IP67/69K, vibration certification, hazardous environment)
- [ ] API for OEM integration (B2B SaaS layer)
- [ ] Onshape/Fusion 360 plugin for real-time design critique against EKG

---

## Long-Term Vision

- [ ] Real-time failure prediction for unreleased products (using pre-launch CAD files)
- [ ] Generative design synthesis: "Design a housing that avoids the top-5 failure modes of competitor X"
- [ ] Defense/aerospace manufacturing variant (DPDP-compliant air-gapped deployment)
- [ ] Integration with India's NM-ICPS manufacturing intelligence initiatives

---

*This roadmap is a living document. Open a [Discussion](../../discussions) to propose changes or signal interest in contributing to a specific phase.*
