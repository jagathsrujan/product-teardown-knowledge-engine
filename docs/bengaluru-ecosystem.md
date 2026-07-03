# Bengaluru Ecosystem & Sovereign Infrastructure

PTKE is explicitly designed for execution within Bengaluru's deep-tech ecosystem. This is not a preference — it is a core strategic commitment that reduces costs by ~37% vs. US-equivalent resourcing, ensures India-sovereign data compliance, and provides access to world-class physical validation facilities and talent.

---

## India-Sovereign Cloud Infrastructure

PTKE relies on localized, high-performance GPU cloud providers for data sovereignty (proprietary manufacturing IP, government/defense workloads) and DPDP Act 2023 compliance.

| Provider | Focus | Hardware | PTKE Role |
|----------|-------|----------|-----------|
| **[Yotta Shakti Cloud](https://yotta.com)** | Sovereign AI Supercloud | H100, L40S, B200 clusters; InfiniBand fabric; NM-ICPS aligned | **Primary training compute** — VLM fine-tuning, Grounded-VideoLLM training, concurrent FEA simulations. Strict data residency; eliminates cross-region routing latency. |
| **[Neysa Velocis](https://neysa.in)** | AI PaaS & Inference | Bare-metal H100, A100; single-tenant | **Live Agentic RAG endpoints** — eliminates noisy-neighbor bottlenecks. Cost-efficient real-time inference for production engineering Q&A workloads. |
| **[E2E Networks](https://www.e2enetworks.com)** | Domestic Enterprise Cloud | H100, H200, B200; INR billing | **Burst capacity** + government/defense manufacturing workloads requiring strict DPDP Act 2023 compliance and potential air-gapped deployment. |

### Why India-Sovereign?

1. **DPDP Act 2023:** Data of Indian users must be processed within India. Manufacturing IP of Indian OEM clients (future B2B) cannot leave Indian jurisdiction.

2. **Latency:** Training on Yotta (Bengaluru) vs. AWS US-East: eliminates ~180ms cross-Pacific latency for large gradient synchronization steps in distributed training.

3. **Cost:** INR-denominated billing on Yotta/E2E significantly reduces FX exposure vs. USD cloud pricing.

4. **NM-ICPS Alignment:** National Mission on Interdisciplinary Cyber-Physical Systems (NM-ICPS) funds and aligns with Yotta infrastructure — potential grant/co-investment pathway.

---

## Physical Ground-Truth Validation Facilities

The AI ingests public web data, but production-quality PTKE requires **rigorous physical validation** of extracted B-rep models and material identifications against actual hardware. Bengaluru's hardware incubator network provides this.

| Facility | Location | Capabilities | PTKE Application |
|----------|----------|--------------|-----------------|
| **[IKP EDEN](https://ikpeden.com)** | Koramangala, Bengaluru | Full-stack deep science incubator; ATHENA digital milestone tracking; SmartFab guided manufacturing; ISO-capable prototype infrastructure | **Primary teardown ground-truth facility.** Physical disassembly of smartwatches for "Gold Dataset" creation. Digital milestone tracking for MVP phase gates. SmartFab for manufacturing replication to validate AI-suggested design alternatives. |
| **[CMRIT Makerspace](https://cmrit.ac.in)** | CMR University, Bengaluru | Automated turntable scanning; high-res macro photography rig; 3D printing; oscilloscopes; signal processors | **B-rep geometric validation.** Automated turntable captures 360° macro photography and structured-light 3D scans. Ground-truth measurements compared against CADFS-reconstructed B-rep models (target IoU > 0.85). |
| **[Workbench Projects](https://workbenchprojects.com)** | Indiranagar, Bengaluru | Community makerspace; 3D printing; laser cutting; oscilloscopes; electronic diagnostics | **Secondary validation.** Community-accessible teardown facility for expanding validation across team members; electronic diagnostic validation of PCB component extraction accuracy. |

### Validation Workflow at IKP EDEN

```
1. Select target product (e.g., Apple Watch Series 10)
2. Physical disassembly under controlled macro photography setup
3. CMRIT turntable scan → point cloud → B-rep ground truth
4. Measure: wall thickness, TIM thickness, component dimensions
5. Compare against PTKE AI-extracted values
6. Log discrepancies → retrain extraction models
7. ATHENA milestone tracking for reproducibility
```

---

## Talent Pipeline: IISc Strategic Partnerships

PTKE requires multi-disciplinary expertise spanning computer science, mechanical engineering, materials science, and manufacturing. Strategic partnerships with the **Indian Institute of Science (IISc)** provide unmatched access to this talent.

### ARTPARK (AI & Robotics Technology Park)

- **Type:** Section 8 company; seed-funded under NM-ICPS
- **Mission:** Bridge academic AI research and real-world cyber-physical systems deployment
- **PTKE Relevance:** 
  - Recruiting pathway for ML engineers who can translate fundamental AI models into deployable systems
  - Potential co-development agreements for Grounded-VideoLLM and CADFS adaptations
  - Access to ARTPARK's fabrication and robotics infrastructure for automated teardown validation

### CPDM (Centre for Product Design and Manufacturing)

- **Programs:** MDes, MTech Smart Manufacturing, PhD
- **Expertise:** Industrial design, human factors engineering, technology integration, lifecycle management
- **PTKE Relevance:**
  - Domain experts who can validate and extend the Product Modelling Ontology
  - Provide ground-truth labels for manufacturing process signatures (injection molding, die casting)
  - Evaluator panel for RAG precision benchmark (3 CPDM engineers for blind human baseline test)
  - Design engineering perspective for counterfactual generation quality assessment

### DESE (Department of Electronic Systems Engineering)

- **Expertise:** Mixed-signal hardware, PCB design, hardware security, IC characterization
- **PTKE Relevance:**
  - Design semantic rules governing PCB/IC extraction in the EKG ontology
  - Validate EC-YOLO detection accuracy against expert PCB analysis
  - Hardware security analysis module for future supply chain authentication features

---

## Ecosystem Map

```
                    ┌─────────────────┐
                    │  IISc Campus    │
                    │                 │
                    │ ┌─────────────┐ │
                    │ │  ARTPARK    │ │◄── NM-ICPS Funding
                    │ │  (ML/CV/    │ │
                    │ │   Robotics) │ │
                    │ └─────────────┘ │
                    │ ┌─────────────┐ │
                    │ │    CPDM     │ │◄── Mfg. Domain Experts
                    │ │  (Product   │ │
                    │ │   Design)   │ │
                    │ └─────────────┘ │
                    │ ┌─────────────┐ │
                    │ │    DESE     │ │◄── PCB/Electronics
                    │ │ (Electronics│ │
                    │ │  Systems)   │ │
                    │ └─────────────┘ │
                    └────────┬────────┘
                             │ Talent + Research
                             ▼
              ┌──────────────────────────────┐
              │          PTKE Core           │
              │                             │
              │  LangGraph Agent Swarm      │
              │  EKG + Agentic RAG          │
              │  Physics Engine             │
              └──────┬──────────────┬───────┘
                     │              │
           ┌─────────▼──┐    ┌──────▼──────────┐
           │ IKP EDEN   │    │  Cloud Infra    │
           │ Koramangala│    │                 │
           │            │    │ Yotta (Training)│
           │ Physical   │    │ Neysa (Infer)  │
           │ teardowns  │    │ E2E (Burst)    │
           │ Gold data  │    │                 │
           └─────────┬──┘    └─────────────────┘
                     │
           ┌─────────▼──────────┐
           │  CMRIT Makerspace  │
           │  (B-rep validation │
           │   turntable scan)  │
           └────────────────────┘
```

---

## Cost Advantage Analysis

| Resource | Bengaluru (INR) | US Equivalent (USD) | Savings |
|----------|-----------------|---------------------|---------|
| ML Engineer (senior) | ₹3.5L/month (~$4,200) | ~$15,000/month | 72% |
| H100 GPU (Yotta) | ~₹90/GPU-hr | ~$2.50-3.50/GPU-hr | 30-40% |
| Makerspace access | ₹2.5L/16 weeks | ~$15,000 | 70% |
| Legal advisor (IP) | ₹1L/month | ~$25,000/month | 95% |
| **Total MVP Budget** | **₹2.37 Cr (~$283K)** | **~$450K** | **~37%** |
