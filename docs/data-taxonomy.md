# Data Taxonomy

PTKE organizes all extracted knowledge into four orthogonal dimensions. Each product instance is a hyper-node in the Engineering Knowledge Graph (EKG) connecting these dimensions through a shared Product Modelling Ontology (PMO) aligned with ISO 10303 STEP and the Basic Formal Ontology (BFO).

---

## P-Data: Perceptual Data

Raw sensory information extracted from teardown media.

| Category | Data Points | Extraction Method | Fidelity Target |
|----------|-------------|-------------------|-----------------|
| **Video Telemetry** | Timestamped scenes, shot transitions, tool interactions, disassembly sequencing, zoom events, on-screen text (OCR), hand/tool tracking trajectories | Scene segmentation (PySceneDetect), Grounded-VideoLLM (dual-stream encoder), pose estimation (MediaPipe/Halpe), tool classification CNN | 30fps keyframe + 1fps analysis |
| **Acoustic Signatures** | Squeaks, clicks, pop sounds during disassembly, motor whine frequency profiles, rattling (loose components), ultrasonic welding activation tones | Audio event detection (YAMNet/AudioSet fine-tuned), FFT spectrogram analysis, ASR alignment with transcript | 48kHz/16-bit minimum |
| **Spatial & Photogrammetric** | Macro photography of fracture surfaces, texture mapping (surface roughness), depth-from-defocus estimates, scale calibration (coin/ruler detection), B-rep topological reconstruction from monocular depth | SAM 2.0 for segmentation, photogrammetry (COLMAP), VideoCADFormer, scale-invariant depth estimation (Depth Anything V2), BRDF inference | 4K source preferred |
| **Thermal & NDE** | IR camera footage of hotspots, X-ray/CT scans (if available), eddy current patterns | Thermal anomaly detection, radiographic segmentation | Rare but high-value |

---

## E-Data: Engineering Technical Data

Structured engineering parameters derived from perceptual data through domain inference.

| Category | Data Points | Inference Source |
|----------|-------------|-----------------|
| **Bill of Materials (BOM)** | Component hierarchy, part numbers (from PCB silkscreen), estimated material volumes, fastener count/types (Phillips, pentalobe, Torx, snap fits), adhesive types | Vision + OCR + domain NER |
| **Boundary Representation (B-rep)** | Parametric surfaces, trimmed curves, NURBS patches, topological shells for housings, heatsinks, and structural ribs | CADFS generative framework, B-repLer language-guided editing, raster-to-FeatureScript conversion |
| **Manufacturing Process Signatures** | Injection molding (gate marks, ejector pins, flow lines), die casting (parting lines, draft angles), CNC (tool marks, surface finish Ra), stamping, overmolding, ultrasonic welding | Visual metrology + DyHead dynamic spatial attention + surface classifier |
| **PCB & Electronics** | Layer count (via edge photography), trace width estimates, BGA vs. QFN packaging, passive component sizing (0201/0402), shielding cans, flex ribbon routing, antenna traces | EC-YOLO + Balanced-YOLOv3 + WIoU-Soft-NMS + PaddleOCR |
| **Thermal Management** | Heatsink geometry (fins, base plate area, interface material), heat pipe count/vapor chamber footprint, thermal pad compression marks, TIM residue patterns | B-rep reconstruction + thermal imagery |
| **Structural Mechanics** | Wall thickness estimates, rib placement, boss design for inserts, snap-fit beam geometry, living hinge presence, stress concentration features | Photogrammetric scale + CAD heuristic engine + B-rep topological analysis |
| **Material Identification** | Resin type (ABS, PC, PA6, PBT), metal alloy (Al 6061, Mg AZ91D), glass fiber content (from fracture surface), anodization type, plating (Ni, Cr) | FTIR proxy via visual texture + contextual priors |

---

## M-Data: Market & Commercial Data

Business context that situates engineering decisions within economic reality.

| Category | Data Points | Source |
|----------|-------------|--------|
| **Commercial Positioning** | MSRP at launch, current street price, BOM cost estimates, margin proxy, target market segment | E-commerce scrapers, press releases, component cost databases |
| **Competitive Benchmarking** | Competing products in same category, feature parity matrix, weight comparison, repairability score | Internal EKG graph relations |
| **Operating Environment** | IP rating (dust/water), drop test certifications (MIL-STD-810G), temperature operating range, humidity, altitude, salt spray | Specification sheets + visual seal/gasket detection |
| **Regulatory & Compliance** | FCC ID (from PCB label), CE marking, UL certification, RoHS/REACH material compliance, WEEE disposal markings, country of manufacture | OCR + regulatory database lookup |
| **Supply Chain Telemetry** | Factory codes (e.g., Foxconn C10), date stamps, lot codes, component vendor logos (Samsung, TI, Murata) | High-res PCB photography + vendor logo detection |

---

## L-Data: Lifecycle & Sentiment Data

Aggregated field intelligence from post-purchase user experience.

| Category | Data Points | Source |
|----------|-------------|--------|
| **Failure Mode Taxonomy** | Catastrophic (cracked housing), degradation (battery swelling), intermittent (touch unresponsive), cosmetic (anodization wear) | iFixit repair guides, Reddit (r/mobilerepair, r/electronics), YouTube comments, 1-star reviews |
| **Failure Correlates** | Time-to-failure, usage intensity (cycles, drops), environmental stress (beach/sweat), manufacturing date correlation (bad batch) | Review temporal analysis + serial number decoding |
| **Sentiment-to-Subsystem Mapping** | Maps qualitative complaints to specific engineering subsystems | Aspect-Based Sentiment Analysis (ABSA) with engineering entity linking |
| **Repair Economics** | Cost of replacement parts, tool specialty required, repair time estimates, glue vs. screw/fastener philosophy | iFixit + repair shop forums |

### Sentiment-to-Subsystem Examples

| Complaint (review language) | Mapped Subsystem |
|-----------------------------|-----------------|
| "Battery dies fast" | PMIC + Cell chemistry + Thermal design |
| "Screen lifts after 6 months" | Adhesive selection + CTE mismatch analysis |
| "Burns my wrist during runs" | Thermal management (TIM, vapor chamber) |
| "Crown stopped working after beach day" | Crown seal design + IP gasket material |
| "Cracked when dropped from waist height" | Housing material + wall thickness + rib design |
| "Touch stops responding in cold" | OLED/touch IC temperature spec + adhesive stiffness |

---

## Data Quality & Uncertainty

Each data point carries a confidence score and provenance chain:

```json
{
  "property": "wall_thickness_mm",
  "value": 1.2,
  "unit": "mm",
  "confidence": 0.78,
  "method": "photogrammetric_depth_estimation",
  "source_asset": "video_uuid_4821",
  "frame": 14291,
  "validated_against": "step_uuid_housing_v1",
  "uncertainty_range": [1.05, 1.35]
}
```

Low-confidence data points are retained in the EKG but flagged in responses:
> *"Wall thickness estimated at 1.2mm ± 0.15mm (confidence: 0.78, method: monocular depth). Validate against physical measurement before production use."*
