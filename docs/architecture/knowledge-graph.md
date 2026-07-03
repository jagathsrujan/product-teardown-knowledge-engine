# Engineering Knowledge Graph (EKG) Architecture

The EKG is the central knowledge store of PTKE. It is a **polyglot persistence** system where four specialized databases work together, synchronized via change-data-capture streams.

---

## Database Strategy

| Store | Technology | Role |
|-------|-----------|------|
| **Graph DB** | Neo4j Enterprise | BOM hierarchies, failure propagation chains, causal relationships, competitive networks |
| **Vector DB** | Weaviate (or pgvector) | Semantic similarity search: "similar failure modes," material analogies, cross-modal retrieval |
| **Relational / Time-Series** | PostgreSQL + TimescaleDB | Quantitative telemetry: prices, review volume, MTBF statistics, market trends |
| **Object Store** | MinIO (on Yotta Shakti) | Immutable raw media: videos, high-res images, audio, STEP files |

**Synchronization:** Change-data-capture (CDC) via Kafka/Redis Streams. Object store updates trigger embedding generation; entity extraction triggers graph updates.

---

## Graph Schema

### Node Types

| Node Type | Key Properties |
|-----------|---------------|
| `Product` | name, brand, form_factor, launch_date, msrp_usd, ip_rating, certifications |
| `Component` | name, type, manufacturer, package, bom_quantity, assembly_order |
| `Material` | name, resin_grade, alloy_designation, density_g_cm3, youngs_modulus_gpa, cte_ppm_k |
| `ManufacturingProcess` | type, machine_class, surface_finish_ra, tolerance_mm, estimated_cycle_time_s |
| `FailureMode` | type, severity, time_to_failure_hrs, frequency_pct, lifecycle_stage |
| `MediaAsset` | url, platform, channel, duration_s, resolution, ingested_at |
| `Review` | platform, rating, text, date, sentiment_polarity, verified_purchase |
| `MarketSegment` | name, price_range_usd, volume_units_annual |
| `Regulation` | standard, body, certification_number, scope |
| `PhysicalProperty` | property_type, value, unit, measurement_method, confidence |
| `BrepTopology` | step_file_uuid, surface_count, shell_count, volume_cm3, is_manifold |

### Edge Types

| Edge | Properties |
|------|-----------|
| `HAS_COMPONENT` | quantity, assembly_order, fastener_torque_nm |
| `MADE_OF` | mass_g, volume_cm3, fill_percentage |
| `MANUFACTURED_BY` | process_params, gate_location, draft_angle_deg |
| `EXHIBITS_FAILURE` | frequency_pct, time_to_failure_hrs, confidence |
| `MENTIONED_IN` | sentiment_polarity, timestamp_ms, grounding_bbox, confidence |
| `VISUALIZED_IN` | frame_number, segmentation_mask_rle, confidence |
| `COMPLIES_WITH` | certification_date, test_standard |
| `COMPETES_WITH` | market_overlap_pct, feature_parity_score |
| `CAUSES` | physics_mechanism, confidence, evidence_count |
| `REQUIRES` | tool_type, torque_nm, skill_level |
| `HAS_BREP` | step_file_uuid, surface_count, reconstruction_confidence |

---

## Sample Traversal: Apple Watch Overheating

**Query:** *"Why does Apple Watch Series 10 overheat during GPS tracking?"*

```cypher
// Step 1: Find the product and its thermal failure mode
MATCH (p:Product {name: "Apple Watch Series 10"})
  -[:EXHIBITS_FAILURE]-> (f:FailureMode {type: "ThermalThrottling"})

// Step 2: Trace the causal chain to components
MATCH (f)-[:CAUSES]-> (sip:Component {name: "S10 SiP"})
  -[:REQUIRES]-> (tim:Component {name: "GraphiteThermalPad"})

// Step 3: Get the B-rep geometry of the TIM
MATCH (tim)-[:HAS_BREP]-> (brep:BrepTopology)

// Step 4: Get visual evidence
MATCH (tim)-[:VISUALIZED_IN]-> (media:MediaAsset)

// Step 5: Get review evidence
MATCH (f)-[:MENTIONED_IN]-> (review:Review)
  WHERE review.sentiment_polarity < -0.8
  AND review.text CONTAINS "GPS"

// Step 6: Get competitive context
MATCH (p)-[:COMPETES_WITH]-> (rival:Product)
  -[:HAS_COMPONENT]-> (vc:Component {type: "VaporChamber"})

RETURN p, f, sip, tim, brep, media, 
       count(review) as negative_review_count,
       avg(review.sentiment_polarity) as avg_sentiment,
       rival, vc
ORDER BY negative_review_count DESC
```

**Result:**
```
Apple Watch S10 → ThermalThrottling → S10 SiP → GraphiteThermalPad
  B-rep: surface_area=12mm², thickness=0.3mm, step_uuid="brep_4821"
  Evidence: teardown_video at 08:42, bbox=[412,318,567,421]
  Reviews: 12,847 negative reviews mentioning GPS + heat (avg sentiment: -0.92)
  Competitor: Garmin Fenix 8 uses VaporChamber (no equivalent ThermalThrottling node)

Answer: "Insufficient TIM thickness (0.3mm vs. industry 0.8mm standard) and absence of 
vapor chamber causes 8°C junction rise during sustained GPS workload. TAPS validation 
confirms thermal resistance R_th = 12.4 K/W → 11.2°C ΔT at 4W GPS load."
```

---

## Hybrid Query Architecture

Queries combine three retrieval modes via **Reciprocal Rank Fusion (RRF)**:

```
User Query
    │
    ▼
Routing Agent (LangGraph)
    ├── Semantic similarity? → Weaviate ANN search (embedding distance)
    ├── Structural/causal? → Neo4j Cypher traversal
    └── Quantitative/time-series? → PostgreSQL/TimescaleDB SQL
    │
    ▼
Results from each path
    │
    ▼
RRF Fusion
  score = Σ 1/(k + rank_i) for each retrieval path
    │
    ▼
Top-K fused results → Tier 2 LLM context
```

---

## Entity Disambiguation

Multiple teardown sources may refer to the same physical component differently:
- "the main chip" / "SiP" / "S10 processor" / "Apple Silicon Watch"

**Disambiguation strategy:**
1. Embedding similarity (SentenceTransformers on component descriptions)
2. Graph context matching (parent component, product, position in BOM)
3. Zingg probabilistic entity matching for high-value nodes (SoC, battery cells)
4. Human curator validation for merge conflicts on high-value components

---

## STEP File Storage

B-rep topological models are stored as STEP (ISO 10303-21) files in MinIO, referenced by UUID in the `BrepTopology` node:

```
MinIO bucket: ptke-step-files/
  └── {product_id}/
        └── {component_id}/
              └── {version}/
                    ├── {uuid}.step      ← STEP AP214 file
                    ├── {uuid}.meta.json ← Extraction metadata + confidence
                    └── {uuid}.thumbnail.png ← Rendered preview
```

STEP validation before ingestion:
- Non-manifold geometry check
- Open shell detection
- Inconsistent face orientation check
- Volume/surface area plausibility vs. photogrammetric estimate
