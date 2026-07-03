# MVP Roadmap: Smartwatch Vertical

**Focus Category:** Smartwatches  
**Target Products:** Apple Watch Series 10, Garmin Fenix 8, Samsung Galaxy Watch 7, Google Pixel Watch 3  
**Duration:** 16 weeks  
**Location:** Bengaluru, India

---

## Why Smartwatches First?

| Rationale | Detail |
|-----------|--------|
| **Teardown density** | Highest teardown content per category: iFixit, 52audio, JerryRigEverything, YouTube. 500+ videos available. |
| **Integration complexity** | Dense PCB with SiP architecture, vapor chambers, bio-sensors, MEMS microphones, flex ribbon assemblies — exercises all PTKE subsystems |
| **Thermal constraints** | Extreme power-to-volume ratio makes thermal failures frequent and publicly documented |
| **Mechanical complexity** | Crown mechanisms, case seals, sapphire lens bonding, haptic actuators — rich B-rep reconstruction target |
| **Market data richness** | Strong Amazon/Reddit review data with engineering-specific complaints; strong competitive differentiation between products |
| **Physical validation access** | IKP EDEN has smartwatch teardown capability; CMRIT has 40mm-scale turntable scanning |

---

## Phase 1: Corpus Assembly & Ingestion (Weeks 1–4)

**Goal:** Validated data pipeline + "Gold Dataset" ground truth

### Data Targets

| Source | Volume | Content |
|--------|--------|---------|
| YouTube teardowns | 500 videos | JerryRigEverything, iFixit, 52audio, PBKreviews, HugoTechReviews |
| iFixit repair guides | 200 guides | All major smartwatch models |
| Amazon reviews | 50,000 | 1–2 star reviews parsed for failure modes |
| Reddit | 10,000 posts | r/AppleWatch, r/Garmin, r/GalaxyWatch, r/mobilerepair |
| YouTube comments | 100,000 | From teardown videos |

### Tasks

- [ ] Assemble core team: Principal Architect + 2 ML Engineers + 1 Data Engineer
- [ ] Set up Yotta Shakti Cloud: H100 cluster (8x), MinIO object store, PostgreSQL catalog
- [ ] Deploy LangGraph orchestration framework with PostgreSQL state backend
- [ ] Build `DataScout` agent:
  - YouTube scraper (yt-dlp + YouTube Data API quota)
  - iFixit repair guide parser (Scrapy)
  - Amazon review scraper with pagination
  - Reddit API integration (PRAW)
- [ ] Implement data quality scoring pipeline
- [ ] Curate "Gold Dataset": 20 manually annotated smartwatch teardowns at **IKP EDEN**
  - Physical disassembly under controlled photography
  - Manual annotation of components, materials, fasteners, failure points
- [ ] Legal review: Copyright Act 1957 + DPDP Act 2023 sign-off from Bengaluru IP firm
- [ ] CMRIT Makerspace onboarding for B-rep ground-truth scanning setup

### Milestone Criteria
- [ ] 500+ raw teardown videos in MinIO
- [ ] 20 gold-annotated products with human-labeled ground truth
- [ ] Data quality pipeline operational (scoring all ingested items)
- [ ] Legal architecture signed off

---

## Phase 2: Extraction Pipeline (Weeks 5–8)

**Goal:** Structured JSON-LD schemas + B-rep STEP files for 100 products

### Tasks

- [ ] **ASR pipeline:** Deploy Whisper V3, test word-level timestamp alignment on gold dataset
- [ ] **Segmentation:** Deploy SAM 2, tune component tracking across 500+ frame videos
- [ ] **PCB detection:** Deploy EC-YOLO + Balanced-YOLOv3 + DyHead; evaluate on gold PCB annotations
- [ ] **Fastener detection:** Fine-tune EC-YOLO on 50k+ annotated fastener dataset
- [ ] **Cross-modal grounding:** Deploy Grounded-VideoLLM + Hierarchical Prototype Alignment
  - Tune temporal window (200ms granularity) on gold timestamps
  - Validate grounding IoU > 0.75 on 500 test tokens
- [ ] **B-rep reconstruction:** Deploy CADFS + B-repLer
  - Validate geometric accuracy on CMRIT turntable scans (target IoU > 0.85)
- [ ] **OCR pipeline:** Deploy PaddleOCR for PCB silkscreen, regulatory labels
- [ ] **Audio engine:** Deploy YAMNet fine-tuned on hardware acoustic events
- [ ] **JSON-LD schema generation:** Implement PMO-aligned schema output
- [ ] **STEP validation:** Implement non-manifold, open shell, face orientation checks
- [ ] Deploy `PerceptionParser` and `SchemaEngineer` LangGraph agents

### Milestone Criteria
- [ ] 100 products with complete JSON-LD schemas
- [ ] 100 products with STEP B-rep files (≥ housing + PCB topology)
- [ ] Cross-modal grounding IoU > 0.75 on 500 gold tokens
- [ ] B-rep reconstruction IoU > 0.85 vs. CMRIT scan ground truth (20 products)

---

## Phase 3: Knowledge Graph Construction (Weeks 9–11)

**Goal:** Queryable EKG with 100 products

### Tasks

- [ ] Define core PMO ontology (ISO 10303 + BFO extensions) for smartwatch domain
  - CPDM domain expert validation session
- [ ] Build ETL pipeline: JSON-LD + STEP → Neo4j
- [ ] Implement vector embeddings: E5-mistral-7b-instruct (or fine-tuned domain encoder)
- [ ] Deploy Weaviate vector database; populate with 100,000+ component description embeddings
- [ ] Build hybrid query interface:
  - Cypher query generation from natural language
  - Vector ANN search
  - Reciprocal Rank Fusion
- [ ] Implement competitive benchmarking traversal queries
- [ ] Deploy `KnowledgeWeaver` agent with Zingg entity disambiguation
- [ ] Validate B-rep references in EKG match MinIO STEP files

### Target EKG Scale at Phase 3 End

| Entity | Count |
|--------|-------|
| Products | 100 |
| Components | 3,000+ |
| FailureMode nodes | 500+ |
| Review nodes | 50,000+ |
| MediaAsset nodes | 500+ |
| BrepTopology nodes | 100+ |
| Grounding Tokens | 10,000+ |

### Milestone Criteria
- [ ] Cypher traversal answers "Apple Watch overheating" query with multimodal evidence
- [ ] Hybrid retrieval precision > 85% on 50 manually evaluated test queries
- [ ] Graph completeness: >95% products with BOM, >70% with failure modes, >80% with B-rep

---

## Phase 4: Agentic RAG + Physics Engine (Weeks 12–14)

**Goal:** Functional engineering Q&A, benchmarked against human engineers

### Tasks

- [ ] Fine-tune Llama 3.1 70B on smartwatch instruction dataset
  - 500M engineering token pre-training subset (patents, datasheets)
  - 2M multimodal instruction pairs (synthetic + real)
  - 50K CoT physical causality traces
- [ ] Deploy vLLM serving (Neysa Velocis bare-metal H100)
- [ ] Implement full Agentic RAG with LangGraph:
  - Routing Agent (vector vs. graph vs. relational)
  - Query Planner (sub-query decomposition)
  - ReAct agents with tool_use for Neo4j, Weaviate, PostgreSQL
- [ ] Build TAPS surrogate library (structural, thermal, fatigue domains)
- [ ] Integrate CalculiX FEA sandbox (FreeCAD API + automated mesh)
- [ ] Build SymPy/SciPy constraint engine for material compatibility
- [ ] Deploy SafetyGuard agent (MSDS-trained classifier)
- [ ] Build web UI:
  - Engineering Q&A interface
  - Multimodal grounding visualization (video frames + bounding boxes)
  - Evidence citation panel (review → graph node → video timestamp)
- [ ] **Human baseline benchmark:**
  - 20 engineering queries presented to 3 CPDM/DESE engineers (blind)
  - PTKE answers scored on relevance, correctness, evidence quality

### Milestone Criteria
- [ ] RAG precision > 90% (top-3 evidence relevant) on human evaluator panel
- [ ] Physics engine blocks 100% of structurally invalid suggestions
- [ ] TAPS false-positive rate < 5%
- [ ] PTKE achieves ≥ 70% of human engineer score on benchmark

---

## Phase 5: Validation & Demo (Weeks 15–16)

**Goal:** Prospective failure mode prediction + public demo

### Prospective Validation Protocol

1. Select a smartwatch launched **after** Phase 1 data cutoff (no training data leakage)
2. Run PTKE prediction pipeline using only:
   - Public marketing specs
   - Competitor graph data (Phase 1–3 corpus)
3. Document predicted failure modes with confidence scores
4. Perform physical teardown at **IKP EDEN**
5. Compare AI predictions to actual teardown findings
6. Target: >70% failure mode prediction accuracy

### Deliverables

- [ ] Prospective validation report (5+ products)
- [ ] Engineering report: "Design recommendations for sub-$50 smartwatch housing with 5ATM rating"
- [ ] Public demo environment
- [ ] Technical writeup / arXiv preprint
- [ ] Investor demo package

### Success Metrics (Full Evaluation)

| Metric | Target | Measured By |
|--------|--------|-------------|
| Fastener ID accuracy | > 95% | Human-labeled 100-product ground truth |
| Material ID accuracy | > 80% | Human-labeled ground truth |
| PCB component accuracy | > 90% | EC-YOLO vs. human PCB annotation |
| B-rep reconstruction IoU | > 0.85 | CMRIT scan ground truth |
| Cross-modal grounding IoU | > 0.75 | Manual verification of 500 grounding tokens |
| RAG precision (top-3) | > 90% | CPDM/DESE evaluator panel |
| Physics validity | 100% | Automated constraint engine |
| Predictive accuracy | > 70% | Prospective teardown study (5 products) |
| DMCA takedowns | Zero | Legal audit |
