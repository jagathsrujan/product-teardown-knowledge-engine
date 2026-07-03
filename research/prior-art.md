# Prior Art & Competitive Landscape

How PTKE differs from existing systems. Understanding what has been built before is essential for scoping where PTKE's genuine innovation lies.

---

## Direct Comparisons

### iFixit
| Dimension | iFixit | PTKE |
|-----------|--------|------|
| **Data type** | Human-written repair guides, photos | Multimodal (video, audio, text, images) |
| **Structured data** | Difficulty score, repairability score | Full BOM, B-rep topology, failure mode graph, material grades |
| **Reasoning** | None — search only | Causal graph traversal + physics-validated generation |
| **Coverage** | ~10,000 products | Target: internet-scale (YouTube, iFixit, Reddit, reviews) |
| **Query capability** | Keyword search | Engineering Q&A with multimodal evidence grounding |
| **Physical validation** | None | TAPS + FEA physics constraint engine |

**PTKE advantage:** iFixit tells you *how* to repair; PTKE tells you *why* it broke and *how* to design it better.

---

### General-Purpose VLMs (GPT-4o Vision, Gemini, Claude)
| Dimension | General VLMs | PTKE |
|-----------|-------------|------|
| **Physical grounding** | Statistical pattern matching | B-rep topology + ISO 10303 STEP compatibility |
| **Factual grounding** | Parametric memory (hallucination-prone for specs) | Tool-use retrieval from graph DB (exact values) |
| **Physics validation** | None | TAPS surrogates + FEA solvers |
| **Evidence attribution** | "I think..." | Grounding Tokens: video frame + bbox + transcript span |
| **Causal reasoning** | Plausible-sounding but unvalidated | Graph-traversal-validated causal chains |
| **Domain depth** | Broad but shallow | Deep engineering — trained on 500M tokens of engineering text |

**PTKE advantage:** A general VLM can describe a teardown image; PTKE can derive the injection molding gate location from the visible flow lines and validate whether the wall thickness will survive 1,000 thermal cycles.

---

### Standard RAG Systems (LlamaIndex, LangChain RAG)
| Dimension | Standard RAG | PTKE |
|-----------|-------------|------|
| **Knowledge representation** | Document chunks in vector DB | Hybrid graph (causal structure) + vector (semantic similarity) |
| **Retrieval** | Vector ANN search | Graph traversal + vector ANN + Reciprocal Rank Fusion |
| **Multimodal** | Text-only (mostly) | Video, audio, image, text — all grounded together |
| **Physics** | None | Tier 3 Physics Constraint Engine |
| **Domain** | General | Deep engineering specialization |

---

### BOM Tools (Arena PLM, Windchill, TeamCenter)
| Dimension | PLM/BOM Tools | PTKE |
|-----------|--------------|------|
| **Data source** | Internal engineering databases | Public teardown internet data |
| **Access** | Requires OEM credentials and internal data | Public-domain open architecture |
| **Reasoning** | None | Engineering Q&A with causal physics |
| **Competitive intelligence** | None | Competitive benchmarking across product graph |
| **Failure mode data** | Internal reliability data only | Crowd-sourced from millions of reviews and repair forums |

---

### Teardown Intelligence Tools (Techinsights, IHS Markit)
| Dimension | Commercial Teardown Intelligence | PTKE |
|-----------|----------------------------------|------|
| **Access** | $10,000–$100,000/year subscriptions | Open architecture (Apache 2.0) |
| **Coverage** | Semiconductors, mobile devices — expert manual analysis | Internet-scale, automated multimodal extraction |
| **Turnaround** | Weeks per teardown | Real-time pipeline (hours per teardown) |
| **Physical reasoning** | Expert opinion | Physics-validated causal graphs |
| **B-rep output** | None | STEP-compatible parametric models |

---

### Academic Systems

#### ComputerVision + Manufacturing
Several academic systems attempt visual BOM extraction or process signature detection:
- **BOM extraction from photos:** Typically rule-based or CNN-based classifiers without graph integration
- **PCB component detection:** Various YOLO variants — PTKE builds on EC-YOLO specifically designed for PCB density and class imbalance
- **Failure mode classification:** Typically image classification without causal graph or physics validation

#### Knowledge Graphs for Manufacturing
- **MASON, KG4MFG:** Manufacturing ontologies without multimodal grounding or physical validation layers
- **Digital Twins:** Typically OEM-internal, require proprietary CAD models — PTKE reconstructs B-rep from public teardown imagery

---

## What Makes PTKE Genuinely Novel

The combination of:

1. **Multimodal grounding at 200ms temporal resolution** (text span → video frame → bounding box → audio event) via Grounded-VideoLLM + Hierarchical Prototype Alignment
2. **B-rep topological reconstruction** from monocular teardown imagery (CADFS + B-repLer) — producing editable, STEP-compatible parametric models from publicly available video
3. **Physics-validated generation** via TAPS surrogates + FEA (not statistical plausibility — actual mechanical/thermal constraint checking)
4. **Causal knowledge graph** linking perception → physical mechanism → failure mode → market impact, across thousands of products
5. **India-sovereign, legally compliant architecture** — transient processing clean-room + DPDP Act 2023 compliance

No existing system combines all five. PTKE's closest academic analog might be systems combining knowledge graphs with physical simulation, but none incorporate multimodal teardown data at internet scale with B-rep reconstruction.
