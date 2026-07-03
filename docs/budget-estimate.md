# Resource Requirements & Budget Estimate

**Scope:** 16-week MVP (Smartwatch Vertical)  
**Location:** Bengaluru, India  
**Currency:** Indian Rupees (INR) with USD equivalent at ₹84/$1

---

## Team Composition

| Role | Count | Responsibility | Source |
|------|-------|----------------|--------|
| **Principal AI Architect** | 1 | System design, LangGraph orchestration, technical direction, agent swarm design | Core team |
| **ML Engineer (Multimodal)** | 2 | VLM fine-tuning, cross-modal grounding implementation, RAG pipeline | ARTPARK / IISc ecosystem |
| **Data Engineer** | 2 | Pipeline infrastructure, graph DB, vector DB, ETL, CDC streams | Core team |
| **Full-Stack Engineer** | 1 | Web UI, API layer, multimodal grounding visualization | Core team |
| **Domain Expert (Mech. Eng.)** | 1 (part-time) | PMO schema validation, TAPS/physics engine domain rules, ground truth labeling | CPDM / DESE affiliate |
| **Legal/Compliance Advisor** | 0.5 (contract) | India Copyright Act 1957 review, DPDP compliance, data scraping legality audit | Bengaluru-based IP firm |
| **Product Manager** | 1 | Roadmap, stakeholder communication, demo preparation | Core team |

**Total FTE:** ~8.5

---

## Infrastructure & Compute

| Resource | Provider | Specification | Purpose | Est. Cost (INR) |
|----------|---------|--------------|---------|-----------------|
| **GPU Training Cluster** | Yotta Shakti Cloud | 8× NVIDIA H100 80GB (reserved for 16 weeks) | VLM fine-tuning, B-rep model training, batch video processing | ₹42,00,000 |
| **GPU Inference Cluster** | Neysa Velocis | 4× NVIDIA L40S (bare-metal) | Real-time RAG serving, agent inference, FEA sandbox | ₹12,50,000 |
| **Object Storage** | Yotta | 100TB object (MinIO) + 5TB NVMe hot tier | Raw video, images, model checkpoints, STEP files | ₹4,20,000 |
| **Graph Database** | Self-hosted on Yotta | Neo4j Enterprise (8 vCPU / 64GB RAM) | EKG hosting | ₹8,40,000 |
| **Vector Database** | Self-hosted | Weaviate Enterprise | Embedding index | ₹4,20,000 |
| **Cloud Compute** | E2E Networks | 20 vCPU / 80GB RAM persistent | Microservices, LangGraph orchestration, PostgreSQL, TimescaleDB | ₹6,70,000 |
| **Makerspace Access** | IKP EDEN + CMRIT | 16-week incubator membership + makerspace access | Physical teardowns, 3D scanning, B-rep ground truth, Gold Dataset creation | ₹2,50,000 |

**Total Infrastructure (16 weeks): ₹80,50,000 (~$96,000)**

---

## Data & API Costs

| Resource | Est. Cost (INR) |
|----------|-----------------|
| YouTube Data API (elevated quota, 16 weeks) | ₹1,70,000 |
| Cloud Vision/OCR APIs (Azure/Google, for bootstrap before self-hosted) | ₹2,50,000 |
| Patent database access (USPTO, EPO — optional for training data) | ₹4,20,000 |
| Third-party data (iFixit partnership, industry market reports) | ₹8,40,000 |

**Total Data & APIs: ₹16,80,000 (~$20,000)**

---

## Personnel Costs

*Bengaluru market rates, mid-2026*

| Role | Monthly (INR) | 4-Month Total (INR) |
|------|--------------|---------------------|
| Principal AI Architect | ₹6,00,000 | ₹24,00,000 |
| ML Engineer ×2 | ₹3,50,000 each | ₹28,00,000 |
| Data Engineer ×2 | ₹3,00,000 each | ₹24,00,000 |
| Full-Stack Engineer | ₹2,50,000 | ₹10,00,000 |
| Domain Expert (part-time, 50%) | ₹1,50,000 | ₹6,00,000 |
| Legal Advisor (contract, 50%) | ₹1,00,000 | ₹4,00,000 |
| Product Manager | ₹2,50,000 | ₹10,00,000 |
| **Personnel Subtotal** | | **₹1,06,00,000** |

---

## Total MVP Budget

| Category | INR | USD |
|----------|-----|-----|
| Personnel (8.5 FTE × 4 months) | ₹1,06,00,000 | $126,190 |
| Infrastructure & Compute | ₹80,50,000 | $95,833 |
| Data, APIs | ₹16,80,000 | $20,000 |
| Physical Validation (Makerspaces) | ₹2,50,000 | $2,976 |
| **Subtotal** | **₹2,05,80,000** | **$245,000** |
| Buffer (15%) | ₹30,90,000 | $36,786 |
| **TOTAL** | **₹2,36,70,000** | **~$283,000** |

> **India ecosystem advantage:** Bengaluru-anchored execution reduces effective cost by **~37%** vs. US-equivalent resourcing (~$450,000), driven primarily by personnel costs and INR-denominated sovereign cloud pricing.

---

## Funding Pathways

| Source | Mechanism | Fit |
|--------|-----------|-----|
| **NM-ICPS / DST** | National Mission on Interdisciplinary Cyber-Physical Systems; ARTPARK partnership pathway | High — PTKE aligns with NM-ICPS manufacturing intelligence priorities |
| **SIDBI / DPIIT Startup India** | Recognized startup scheme; up to ₹20L for technology startups | Medium — requires registered entity |
| **NASSCOM DeepTech Club** | Industry acceleration; connects to OEM pilot customers | High — direct B2B customer access |
| **Meity Startup Hub** | Technology startup support under Ministry of Electronics and IT | Medium — relevant for India-sovereign AI systems |
| **Strategic Seed / Pre-Seed** | VC firms with deep-tech focus (Blume, Chiratae, 3one4 Capital) | High — strong narrative for defensible AI system |

---

## Post-MVP Scale Economics

*Projections for v1.0 production (multi-vertical)*

| Resource | Unit Economics Target |
|----------|----------------------|
| Per-product ingestion cost | < ₹500 ($6) per product at scale |
| Per-query inference cost | < ₹2 ($0.024) per engineering Q&A query |
| Annual infrastructure (10,000 products) | ~₹1.2 Cr ($143K) |
| Break-even (B2B SaaS at ₹2L/month enterprise license) | ~6 enterprise customers |
