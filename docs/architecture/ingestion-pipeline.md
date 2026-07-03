# Multimodal Ingestion & Extraction Pipeline

The pipeline is a **LangGraph-directed DAG** of microservices. Each stage produces versioned, auditable intermediate artifacts. Every raw media item enters as a stream; only non-copyrightable factual data exits into the EKG.

---

## Pipeline Flow

```
RAW INPUT (Video / Image / Text)
        │
        ▼
PRE-PROCESSING
  ├── Video: transcode to H.264, extract audio track, PySceneDetect scene boundaries
  ├── Image: resolution normalization, Real-ESRGAN super-resolution (if <1080p)
  ├── Text: language detection, encoding normalization, deduplication
  └── Scale calibration: detect ruler/coin in frame for metric grounding
        │
        ▼
PARALLEL MODAL EXTRACTION
  ├── VISION ENGINE
  │     ├── Scene segmentation: PySceneDetect + scene descriptor
  │     ├── Component segmentation: SAM 2 (mask propagation across frames)
  │     ├── PCB detection: EC-YOLO + Balanced-YOLOv3 + DyHead + WIoU-Soft-NMS
  │     ├── Fastener detection: EC-YOLO fine-tuned (50k+ annotated samples)
  │     ├── Manufacturing process ID: ResNet/ViT + DyHead surface classifier
  │     ├── Material BRDF estimation: diffuse/specular analysis from macro flash
  │     ├── B-rep reconstruction: CADFS + B-repLer → STEP file output
  │     └── VideoCADFormer: extract CAD operations from screen-recorded tutorials
  │
  ├── AUDIO ENGINE
  │     ├── ASR: Whisper V3 with word-level timestamps (200ms granularity)
  │     ├── Acoustic event detection: YAMNet fine-tuned on hardware events
  │     │     (snap, crack, drill, plastic fracture, screw stripping)
  │     ├── FFT spectrogram: motor whine, ultrasonic welding tones
  │     └── Audio-visual sync: optical flow spike correlation with acoustic events
  │
  └── TEXT ENGINE
        ├── NER: engineering entity extraction (component names, materials, processes)
        ├── Relation extraction: causal chains (material → failure → symptom)
        ├── ABSA: aspect-based sentiment analysis (maps complaints to subsystems)
        ├── OCR: PaddleOCR for PCB silkscreen, regulatory markings, model numbers
        └── Temporal cohort analysis: separate launch vs. mature production reviews
        │
        ▼
CROSS-MODAL GROUNDING LAYER
  ├── Grounded-VideoLLM: dual-stream encoder (temporal expert + spatial detail)
  │     Treats timestamps as linguistic tokens in unified multimodal vocabulary
  ├── Hierarchical Prototype Alignment:
  │     Local: visual region ↔ textual phrase → object/phrase prototypes
  │     Global: prototypes × time → event prototypes (e.g., "hinge stress" action)
  ├── Cross-modal distillation: preserves modality-specific forensic traces
  └── Output: GroundingToken per assertion (see schema below)
        │
        ▼
SCHEMA INFERENCE & VALIDATION
  ├── JSON-LD generation with embedded @context linking to EKG ontology
  ├── PMO ontology alignment (ISO 10303 STEP + BFO)
  ├── STEP file validation: non-manifold check, open shell detection, face orientation
  └── LLM-based schema extender for novel components (human curator validation)
        │
        ▼
EKG INGESTION (Graph + Vector + Object Store commit)
```

---

## GroundingToken Schema

Every extracted insight produces a structured token linking perception to assertion:

```json
{
  "insight_id": "550e8400-e29b-41d4-a716-446655440000",
  "product_id": "apple_watch_s10_2024",
  "assertion": "retaining_clip_sheared",
  "assertion_class": "FailureMode.Catastrophic",
  "modal_evidence": {
    "text": {
      "source": "youtube_transcript",
      "channel": "JerryRigEverything",
      "video_id": "...",
      "span_start_ms": 263200,
      "span_end_ms": 265800,
      "text_content": "the retaining clip sheared off",
      "confidence": 0.94
    },
    "vision": {
      "source": "video_frame_14291",
      "timestamp_ms": 264100,
      "bbox": {"x1": 412, "y1": 318, "x2": 567, "y2": 421},
      "mask_rle": "...",
      "segmentation_class": "plastic_clip",
      "confidence": 0.91
    },
    "audio": {
      "source": "spectrogram_segment_264.1s",
      "event_class": "plastic_fracture",
      "peak_frequency_hz": 2840,
      "confidence": 0.87
    }
  },
  "causal_inference": "shear_failure_due_to_cyclic_fatigue",
  "causal_confidence": 0.82,
  "brep_reference": "step_uuid_clip_housing_v1",
  "ingested_at": "2026-07-03T16:30:00Z"
}
```

---

## Key Models & Technologies

| Stage | Model / Tool | Notes |
|-------|-------------|-------|
| Scene detection | PySceneDetect | Adaptive threshold; outputs shot boundaries |
| Video grounding | Grounded-VideoLLM | Dual-stream: temporal expert + spatial detail encoder |
| Component segmentation | SAM 2 | Persistent object memory bank across frames |
| PCB detection | EC-YOLO (YOLOv7-based) | Handles dense, multi-scale PCB scenes |
| Fastener detection | Balanced-YOLOv3 + DyHead | Dynamic spatial attention; WIoU-Soft-NMS regression |
| B-rep reconstruction | CADFS + B-repLer | Vision-language CAD; FeatureScript output → STEP |
| CAD operation extraction | VideoCADFormer | Learns from screen-recorded CAD tool sessions |
| ASR | Whisper V3 | Word-level timestamps at 200ms granularity |
| Audio events | YAMNet (fine-tuned) | Hardware-specific event classes: snap, crack, drill |
| OCR | PaddleOCR | PCB silkscreen, regulatory markings, serial numbers |
| Super-resolution | Real-ESRGAN | Applied to <1080p source before vision analysis |
| Depth estimation | Depth Anything V2 | Monocular depth for scale-invariant measurements |

---

## Data Quality Scoring

Each ingested item receives a quality score affecting downstream processing priority:

| Dimension | Score | Impact |
|-----------|-------|--------|
| Video resolution | 4K=1.0, 1080p=0.8, 720p=0.5 | Super-resolution applied if <0.7 |
| Audio SNR | >30dB=1.0 | Low SNR reduces acoustic event confidence |
| Annotation density | Frames with visible components / total frames | Filters out unboxing-only content |
| Transcript availability | Auto-captions=0.7, Manual=1.0 | Manual transcripts preferred for grounding |
| Lighting quality | Macro flash=1.0 | Affects BRDF estimation and surface metrology |

---

## Structure-from-Disassembly

Teardown videos reveal parent-child component relationships through sequential removal order. The pipeline infers BOM hierarchy:

```
Housing removed (t=00:02:10) → parent
  ├── Battery removed (t=00:04:30) → child of housing
  ├── PCB exposed (t=00:05:15) → child of housing
  │     ├── SoC identified (t=00:06:00) → grandchild
  │     ├── PMIC identified (t=00:06:45) → grandchild
  │     └── RF module identified (t=00:07:20) → grandchild
  └── Crown mechanism (t=00:08:10) → child of housing
```

This structural inference drives BOM hierarchy construction in the EKG without requiring manual annotation.
