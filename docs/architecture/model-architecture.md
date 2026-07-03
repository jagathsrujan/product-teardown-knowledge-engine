# Model Architecture: Tri-Modal System

PTKE rejects the false dichotomy of "RAG vs. Fine-tuning." It requires a three-tier compound AI system where each tier has a distinct, non-overlapping role.

---

## Overview

```
User Query
    │
    ▼
┌──────────────────────────────────────┐
│         TIER 1: AGENTIC RAG          │
│                                      │
│  Routing Agent → Query Planner       │
│  ReAct Agents ↔ EKG (tool_use)       │
│  Reciprocal Rank Fusion              │
└──────────────────┬───────────────────┘
                   │ Retrieved evidence + context
                   ▼
┌──────────────────────────────────────┐
│     TIER 2: DOMAIN-ADAPTED LLM       │
│                                      │
│  Llama 3.1 70B / Qwen2-72B           │
│  Fine-tuned on 500M engineering tok  │
│  + 2M multimodal instruction pairs   │
│  + CoT physical causality traces     │
│  SigLIP/DINOv2 multimodal projector  │
└──────────────────┬───────────────────┘
                   │ Generated response
                   ▼
┌──────────────────────────────────────┐
│    TIER 3: PHYSICS CONSTRAINT ENGINE │
│                                      │
│  TAPS (Tensor-decomp surrogates)     │
│  CalculiX / FreeCAD FEA              │
│  SymPy / SciPy symbolic solvers      │
│  Safety classifier (MSDS-trained)    │
└──────────────────┬───────────────────┘
                   │ Validated response
                   ▼
           User (with evidence citations)
```

---

## Tier 1: Agentic Retrieval-Augmented Generation

### Purpose
Grounding in factual, sourced data from the EKG. Prevents hallucination by ensuring all numerical properties (torque specs, CTE values, MTBF figures) are **retrieved**, not generated.

### LangGraph Agent Swarm

| Agent | LangGraph Node | Tools | Escalation Trigger |
|-------|---------------|-------|-------------------|
| **Meta-Architect** | State orchestrator | GitHub Issues, Slack, sprint planner | Daily cycle, >3 open failures |
| **DataScout** | Data ingestion | yt-dlp, Scrapy, Playwright | Rate-limit blocks, CAPTCHA failures |
| **PerceptionParser** | Vision/audio/NLP inference | PyTorch GPU cluster, batch retry | <0.7 confidence on any extraction |
| **SchemaEngineer** | Ontology + validation | Pydantic, Neo4j schema migration | BFO/STEP alignment review needed |
| **KnowledgeWeaver** | EKG construction | Neo4j Cypher, Weaviate, Zingg | Merge conflict on high-value nodes |
| **ReasoningDev** | RAG + fine-tuning + eval | vLLM, DeepSpeed, LlamaIndex | Architecture change decisions |
| **SafetyGuard** | Physics + IP compliance | TAPS, CalculiX, SymPy, DMCA | Safety-critical physics failure |

### Query Flow

```
User: "Why does Apple Watch Series 10 overheat during GPS tracking?"
    │
    ▼
Routing Agent: Classifies as "causal analysis" → Graph DB primary
    │
    ▼
Query Planner: Decomposes into sub-queries:
  1. "Find failure modes for Apple Watch S10 (thermal)"
  2. "Identify components causally linked to ThermalThrottling"
  3. "Find competitive products without this failure mode"
  4. "Retrieve review evidence (sentiment, volume)"
    │
    ▼
ReAct Agents: Execute sub-queries via tool_use:
  tool: neo4j_cypher("MATCH (p:Product)...")
  tool: weaviate_search("thermal throttling smartwatch")
  tool: timescaledb_query("SELECT avg(sentiment)...")
    │
    ▼
RRF Fusion: Merge results from all retrieval paths
    │
    ▼
Context package → Tier 2 LLM
```

### Retrieval Fusion

**Reciprocal Rank Fusion (RRF):**
```
final_score(d) = Σ_i  1 / (k + rank_i(d))
```
Where `k=60` (standard), and `rank_i(d)` is the rank of document `d` in retrieval path `i` (graph, vector, relational).

---

## Tier 2: Domain-Adapted Foundation Model

### Base Model Options

| Model | Parameters | Key Strengths | Notes |
|-------|-----------|---------------|-------|
| Llama 3.1 70B | 70B dense | Strong instruction following, CoT reasoning | Primary candidate |
| Qwen2-72B | 72B dense | Multilingual (Japanese/German/Chinese mfg docs) | Backup / multilingual variant |

### Fine-Tuning Dataset

| Data Type | Volume | Source |
|-----------|--------|--------|
| Engineering text | 500M tokens | Patents (USPTO, EPO), FEA reports, ASM handbooks, material datasheets, IPC standards |
| Multimodal instruction pairs | 2M pairs | Fracture surface image → diagnosis; BOM JSON → manufacturing cost; STEP file → design critique |
| CoT physical causality traces | 50K examples | "If CTE_mismatch > 50 ppm/°C AND thermal_cycles > 1000 → delamination probability increases by..." |
| Failure mode narratives | 500K | Synthetic from EKG + real from repair forums |

### Multimodal Projector

LLaVA-style lightweight adapter:
```
Teardown image
    │
    ▼
SigLIP / DINOv2 vision encoder (frozen)
    │ patch embeddings
    ▼
Linear projection layer (trainable)
    │ projected tokens
    ▼
Llama 3.1 70B token sequence
```

The projector converts visual patch embeddings to the LLM's token space, enabling the model to reason jointly over retrieved EKG context and visual teardown evidence.

---

## Tier 3: Physics Constraint Engine

### Purpose
**Hard constraints** preventing physically impossible or dangerous outputs. All Tier 2 generated content passes through Tier 3 before the user sees it.

### TAPS (Tensor-decomposition A Priori Surrogates)

- Pre-computed physics surrogates for common engineering configurations
- Covers: structural (stress, deflection, fatigue cycles), thermal (steady-state ΔT, transient), fluid (pressure drop, flow rate)
- Real-time evaluation: <10ms per constraint check vs. minutes for full FEA
- False-positive rate target: <5% (validated against CalculiX full FEA)

### FEA Digital Twin Sandbox

For complex geometries where TAPS surrogates are insufficient:
- **CalculiX:** Open-source FEA solver; ABAQUS-compatible input format
- **FreeCAD FEA API:** Automated mesh generation from STEP B-rep models
- **Scope:** Coarse mesh (1,000–10,000 elements) for validation, not precision analysis
- **Trigger:** When TAPS confidence < 0.8 OR when user query involves safety-critical geometry

### Safety Classifier

Trained on Material Safety Data Sheets (MSDS) and UL/IEC safety standards:
- Blocks suggestions placing flammable materials near battery cells
- Blocks structural configurations below safety factor 2.0 for load-bearing applications
- Flags suggestions that may void certifications (IP ratings, MIL-STD-810G)

### Validation Pipeline

```python
# Pseudo-code for Tier 3 validation
def validate_generated_response(response: LLMOutput) -> ValidatedOutput:
    
    # 1. Extract numerical claims
    claims = extract_engineering_claims(response)
    
    # 2. TAPS surrogate check
    for claim in claims:
        taps_result = taps_surrogate.evaluate(claim)
        if taps_result.confidence < 0.8:
            # Escalate to full FEA
            fea_result = calculix.run_fea(claim.geometry, claim.loads)
            if not fea_result.passes_constraints:
                response.flag_claim(claim, reason=fea_result.failure_mode)
    
    # 3. Safety classifier
    safety_result = safety_classifier.check(response.full_text)
    if safety_result.risk_level > RiskLevel.MEDIUM:
        response.block(reason=safety_result.violation)
    
    # 4. Material compatibility
    for material_pair in response.material_combinations:
        compat = material_db.check_compatibility(material_pair)
        if not compat.galvanic_safe or not compat.cte_compatible:
            response.warn(material_pair, reason=compat.reason)
    
    return response.with_confidence_annotations()
```

---

## Uncertainty Quantification

All outputs include calibrated confidence:

- **Extraction confidence:** Set by the vision/audio/NLP models
- **Causal edge confidence:** Derived from evidence count and grounding quality
- **Physics validation confidence:** TAPS surrogate uncertainty bounds
- **Response disclosure:** Low-confidence assertions trigger explicit disclosure:
  > *"Insufficient data to confirm causality; correlation exists in 3 of 12 products with confidence 0.61."*
