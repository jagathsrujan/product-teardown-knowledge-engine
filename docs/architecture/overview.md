# Architecture Overview

> **Document Status:** v2.0 — Post-Review Integration  
> **Classification:** Technical Design Document

This document provides the complete system architecture for the Product Teardown Knowledge Engine (PTKE). For individual subsystem deep-dives, see the linked documents below.

---

## Architectural Paradigm

**Agentic RAG over Hybrid Graph-Vector Knowledge Base with B-rep Topological Reconstruction and Physics-Informed Deterministic Guardrails**

The PTKE is **not** a general-purpose VLM wrapper. It is an architecture purpose-built for **physical-world causal reasoning** — the ability to trace a qualitative user complaint to a specific engineering root cause, validated by physics, and grounded in multimodal evidence.

---

## System Overview

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   RAW INPUT     │────▶│  PRE-PROCESSING  │────▶│  MODAL EXTRACT  │
│ (Video/Img/TXT) │     │ (Transcode/OCR/  │     │ (Vision/Audio/  │
│                 │     │  Normalize/Scale)│     │  NLP Sub-models)│
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                          │
                    ┌─────────────────────────────────────┼──────────────────────────────────────┐
                    ▼                                     ▼                                      ▼
          ┌─────────────────┐                  ┌─────────────────┐                   ┌─────────────────┐
          │  VISION ENGINE  │                  │  AUDIO ENGINE   │                   │   TEXT ENGINE   │
          │                 │                  │                 │                   │                 │
          │ · SAM 2         │                  │ · YAMNet        │                   │ · NER           │
          │ · EC-YOLO       │                  │ · FFT Spectro   │                   │ · Relation Extr │
          │ · CADFS         │                  │ · Whisper V3    │                   │ · ABSA          │
          │ · B-repLer      │                  │ · ASR alignment │                   │ · Aspect Sent   │
          │ · DyHead        │                  │                 │                   │                 │
          │ · VideoCADFormer│                  │                 │                   │                 │
          └────────┬────────┘                  └────────┬────────┘                   └────────┬────────┘
                   │                                    │                                     │
                   └────────────────────────────────────┼─────────────────────────────────────┘
                                                        ▼
                                             ┌─────────────────────┐
                                             │  CROSS-MODAL        │
                                             │  GROUNDING LAYER    │
                                             │                     │
                                             │ · Grounded-VideoLLM │
                                             │ · Hierarchical      │
                                             │   Prototype Align   │
                                             │ · SAM 2 Object Bank │
                                             │ · Audio-Visual Sync │
                                             └──────────┬──────────┘
                                                        ▼
                                             ┌─────────────────────┐
                                             │  SCHEMA INFERENCE   │
                                             │  & VALIDATION       │
                                             │                     │
                                             │ · JSON-LD / RDF     │
                                             │ · PMO Ontology      │
                                             │ · STEP validation   │
                                             └──────────┬──────────┘
                                                        ▼
                                    ┌───────────────────────────────────────┐
                                    │        ENGINEERING KNOWLEDGE GRAPH    │
                                    │                                       │
                                    │  Neo4j (graph) ◄──CDC──► Weaviate     │
                                    │  PostgreSQL + TimescaleDB             │
                                    │  MinIO object store                   │
                                    └──────────────────┬────────────────────┘
                                                       ▼
                                    ┌───────────────────────────────────────┐
                                    │       AGENTIC RAG + REASONING         │
                                    │                                       │
                                    │  LangGraph DAG Orchestration          │
                                    │  Tier 1: Routing + ReAct Agents       │
                                    │  Tier 2: Fine-tuned 70B LLM           │
                                    │  Tier 3: TAPS + FEA Physics Engine    │
                                    └───────────────────────────────────────┘
```

---

## Core Design Commitments

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Geometric representation** | B-rep (STEP ISO 10303) | Editable, parametric, CAE-compatible — not fragile point clouds |
| **Agent orchestration** | LangGraph | DAG-based, durable execution, deterministic error handling, human-in-the-loop |
| **Physics validation** | TAPS + CalculiX/FreeCAD | Non-negotiable hard filter — prevents dangerous or impossible outputs |
| **Database strategy** | Polyglot (Neo4j + Weaviate + PostgreSQL + MinIO) | No single paradigm handles BOM hierarchies, semantic search, time-series, and raw media |
| **Cloud infrastructure** | Yotta + Neysa + E2E (India-sovereign) | Data residency, DPDP Act 2023, NM-ICPS alignment |
| **Legal architecture** | Transient processing clean-room | Only non-copyrightable facts persist; IP compliance by design |

---

## Subsystem Documentation

| Subsystem | Document |
|-----------|----------|
| Multimodal Ingestion Pipeline | [ingestion-pipeline.md](./ingestion-pipeline.md) |
| Engineering Knowledge Graph | [knowledge-graph.md](./knowledge-graph.md) |
| Model Architecture (Tri-Tier) | [model-architecture.md](./model-architecture.md) |
| Physics Constraint Engine | [physics-engine.md](./physics-engine.md) |

---

## Key Metrics at MVP Target

| Component | Target |
|-----------|--------|
| Fastener identification accuracy | >95% |
| Material identification accuracy | >80% |
| PCB component detection accuracy | >90% |
| B-rep reconstruction IoU | >0.85 |
| Text-to-frame grounding IoU | >0.75 |
| RAG top-3 retrieval precision | >90% |
| Physics validity (generated designs) | 100% pass |
| Failure mode prediction accuracy | >70% prospective |
