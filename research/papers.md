# Research Bibliography

All SOTA model architectures, frameworks, and papers that inform the PTKE design. This is a living document — open a PR or Discussion to suggest additions.

---

## Video Grounding & Temporal Understanding

### Grounded-VideoLLM
- **Description:** Video large language model with dual-stream encoder — one stream for inter-frame temporal relationships (temporal expert), one for intra-frame spatial detail. Treats timestamps as linguistic tokens within a unified multimodal vocabulary, enabling generative grounding without specialized detection heads.
- **Relevance:** Core component of the PTKE Cross-Modal Grounding Layer for text-to-video-frame alignment.
- **arXiv:** Search "Grounded-VideoLLM" on arXiv for latest version.

### Hierarchical Prototype Alignment
- **Description:** First aligns local visual regions with textual phrases (object/phrase prototypes), then integrates prototypes along the temporal dimension to form event prototypes. Enables matching continuous actions with diagnostic sentiment.
- **Relevance:** Second stage of cross-modal grounding — required for event-level (not just frame-level) alignment.

### VideoCADFormer
- **Description:** Learns complex UI interactions from video recordings of professional 3D CAD tools. Enables extraction of CAD operations from screen-recorded tutorials.
- **Relevance:** Bootstrapping B-rep reconstruction by learning from publicly available CAD tutorial videos.

---

## Object Detection & PCB Analysis

### EC-YOLO (Enhanced Channel YOLO)
- **Description:** Improved YOLOv7 architecture for dense electronic component detection on PCBs. Addresses severe class imbalance between ubiquitous passive components and rare ICs.
- **Relevance:** Primary PCB component detection model in PTKE's Vision Engine.

### Balanced-YOLOv3
- **Description:** YOLOv3 with class-imbalance handling for PCB assembly scenes where passives (0201/0402) vastly outnumber unique ICs.
- **Relevance:** Complementary to EC-YOLO; handles multi-scale detection in dense PCB assemblies.

### DyHead (Dynamic Head)
- **Description:** Unifies multiple detection head designs through attention mechanisms — scale-aware, spatial-aware, and task-aware attention — applied dynamically to detection features.
- **Relevance:** Used for manufacturing process signature detection (draft angles, parting lines, ejector pin marks) where spatial attention to subtle surface features is critical.
- **Paper:** "Dynamic Head: Unifying Object Detection Heads with Attentions" (CVPR 2021)
- **arXiv:** https://arxiv.org/abs/2106.08322

### WIoU-Soft-NMS
- **Description:** Wise-IoU loss with Soft Non-Maximum Suppression for improved bounding box regression in dense detection scenarios.
- **Relevance:** Reduces false suppression of adjacent components in densely packed PCB assemblies.

---

## Segmentation

### SAM 2 (Segment Anything Model 2)
- **Description:** Universal image and video segmentation with persistent object memory bank. Propagates component masks across video frames with real-time tracking.
- **Relevance:** Core component segmentation model. Tracks "heatsink" or "battery" across all teardown video frames once identified.
- **arXiv:** https://arxiv.org/abs/2408.00714

---

## B-rep & CAD Reconstruction

### CADFS (CAD Feature Script)
- **Description:** Treats generative CAD as a vision-language task. Fine-tuned on hundreds of thousands of real-world CAD models to reconstruct clean, executable FeatureScript programs and B-rep topological models from rasterized images.
- **Relevance:** Primary B-rep reconstruction engine — converts teardown images to STEP-compatible parametric CAD models.

### B-repLer
- **Description:** Language-guided editing of B-rep CAD models. Accepts natural language instructions to modify parametric surfaces, trimmed curves, and NURBS patches.
- **Relevance:** Enables post-hoc refinement of CADFS-reconstructed models using engineer-in-the-loop natural language edits.

---

## Physics & Surrogate Modeling

### TAPS (Tensor-decomposition-based A Priori Surrogates)
- **Description:** Physics-informed surrogate models using tensor decomposition to approximate FEA results at a fraction of the computational cost. Enables real-time physics validation.
- **Relevance:** Tier 3 of PTKE's model architecture — validates all generative engineering outputs against physical constraints before user presentation.

### CalculiX
- **Description:** Open-source FEA solver compatible with ABAQUS input format. Supports linear/nonlinear structural and thermal analysis.
- **Relevance:** Used in PTKE's Digital Twin Sandbox for validating structural and thermal suggestions from the Tier 2 LLM.
- **Website:** http://www.calculix.de

### FreeCAD FEA
- **Description:** Open-source parametric CAD platform with FEM workbench (wrapping CalculiX/Elmer). Provides API for automated FEA setup from B-rep models.
- **Relevance:** Used alongside CalculiX for automated coarse FEA from STEP-compatible B-rep models in the physics constraint engine.

---

## Language Models & Fine-Tuning

### Llama 3.1 70B
- **Description:** Meta's 70B dense language model with strong instruction following and reasoning capabilities.
- **Relevance:** Base model for PTKE Tier 2 domain fine-tuning on engineering text (500M tokens: patents, FEA reports, ASM handbooks, material datasheets) and 2M multimodal instruction pairs.
- **arXiv:** https://arxiv.org/abs/2407.21783

### Qwen2-72B
- **Description:** Alibaba's 72B LLM with strong technical and multilingual capabilities.
- **Relevance:** Alternative to Llama 3.1 70B for domain fine-tuning; particularly relevant for multilingual engineering content (Japanese, German, Chinese manufacturing documentation).

### SigLIP (Sigmoid Loss for Language-Image Pre-training)
- **Description:** Vision-language pre-training with sigmoid loss (removes softmax requirement over full batch). Produces efficient image embeddings.
- **Relevance:** Candidate vision encoder for the multimodal projector connecting teardown imagery to the Tier 2 LLM.
- **arXiv:** https://arxiv.org/abs/2303.15343

### DINOv2
- **Description:** Self-supervised vision transformer with strong spatial feature representations.
- **Relevance:** Alternative vision encoder candidate; particularly strong on fine-grained visual features relevant to manufacturing process identification.
- **arXiv:** https://arxiv.org/abs/2304.07193

---

## Audio

### YAMNet
- **Description:** Deep net for audio event detection trained on AudioSet. 521 audio event classes.
- **Relevance:** Base model fine-tuned on hardware-specific acoustic events (plastic fracture, screw stripping, adhesive peel, ultrasonic welding activation).
- **Paper:** Howard et al., AudioSet classification.

### Whisper V3
- **Description:** OpenAI's multilingual ASR model with word-level timestamp capability.
- **Relevance:** ASR backbone for PTKE transcript extraction with 200ms-granularity temporal alignment for cross-modal grounding.
- **arXiv:** https://arxiv.org/abs/2212.04356

---

## Depth Estimation

### Depth Anything V2
- **Description:** Monocular depth estimation with strong generalization across domains.
- **Relevance:** Estimates component depth and scale from single teardown frames; feeds into photogrammetric scale calibration and B-rep dimensional estimation.
- **arXiv:** https://arxiv.org/abs/2406.09414

---

## OCR

### PaddleOCR
- **Description:** Multilingual OCR toolkit with high accuracy on complex industrial text (PCB silkscreen, small fonts, angled text).
- **Relevance:** Primary OCR engine for PCB silkscreen, component markings, regulatory labels (FCC ID, CE, RoHS), and serial number decoding.
- **GitHub:** https://github.com/PaddlePaddle/PaddleOCR

---

## Agentic Orchestration

### LangGraph
- **Description:** Graph-based agent orchestration framework. Models workflows as DAGs where nodes = agent actions, edges = control flow. Supports durable execution, checkpointing, and deterministic error handling.
- **Relevance:** Definitive orchestration framework for PTKE's agent swarm (DataScout, PerceptionParser, SchemaEngineer, KnowledgeWeaver, ReasoningDev, SafetyGuard).
- **Docs:** https://langchain-ai.github.io/langgraph/

---

## Databases & Infrastructure

### Neo4j
- **Description:** Native graph database; optimal for BOM hierarchy traversal, failure propagation chains, and competitive product networks.
- **Relevance:** Primary EKG store for structural and causal relationships.

### Weaviate
- **Description:** Vector database with hybrid search (BM25 + ANN). Schema-based with module support.
- **Relevance:** Semantic similarity search across component descriptions, failure modes, and cross-modal embeddings.

### TimescaleDB
- **Description:** PostgreSQL extension for time-series data.
- **Relevance:** Market price trends, review volume over time, MTBF statistics.

---

## Related Systems (Prior Art)

See [prior-art.md](./prior-art.md) for a detailed comparison of PTKE against existing systems.
