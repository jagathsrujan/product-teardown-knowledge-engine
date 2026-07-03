# Legal Compliance Architecture

PTKE is designed from first principles for India-sovereign legal compliance. This is not a retrofit — it is a core architectural constraint that shapes data pipeline design, storage strategy, and infrastructure choices.

---

## India Copyright Act 1957 — Analysis

### The Challenge
The systematic scraping of public video platforms, repair manuals, and user reviews for commercial AI training presents distinct legal challenges under Indian jurisdiction.

### Section 52 (Fair Dealing) — Exhaustive List Problem
Unlike the US flexible four-factor "Fair Use" test, India employs a **rigid, exhaustive statutory list** of exceptions. Commercial AI training on scraped content likely fails the "private or personal" threshold established in *Civic Chandran v. Ammini Amma*. The list of permitted uses in Section 52 does not explicitly include AI training — making this a legally unresolved area in India.

### Key Precedents Referenced

| Case / Regulation | Jurisdiction | Relevance to PTKE |
|-------------------|-------------|-------------------|
| *Civic Chandran v. Ammini Amma* | India (Kerala HC) | Sets "private or personal use" threshold — commercial AI training likely fails this |
| *hiQ Labs v. LinkedIn* | US (9th Circuit) | Scraping **publicly accessible, logged-out pages** does not constitute unauthorized CFAA access |
| DPDP Act 2023 | India | Data protection obligations for personal data (review text, usernames) |
| IT Act 2000, Section 43A | India | Sensitive personal data handling obligations |

### Legal Risk Assessment

| Activity | Risk Level | Mitigation |
|----------|-----------|------------|
| Scraping logged-out public YouTube pages | Low-Medium | hiQ precedent; public access; no credential use |
| Scraping behind login walls | High | **Prohibited** in PTKE architecture |
| Storing full copyrighted video frames | High | Transient processing only — ephemeral 30-day window |
| Training on scraped content end-to-end | High | Clean-room architecture (only factual data persists) |
| Generating content that substitutes for teardown videos | High | PTKE outputs are derivative analyses, not video reproductions |

---

## Transient Processing Clean-Room Architecture

This is the core legal mitigation. The architecture ensures only **non-copyrightable factual data** persists.

```
┌─────────────────────────────────────────────────────────────┐
│              INGESTION SERVICE (Clean-Room)                  │
│                                                             │
│  Raw Media (video, images, text)                            │
│       │                                                     │
│       ▼                                                     │
│  Extraction Engine                                          │
│  (Vision + Audio + NLP models)                             │
│       │                                                     │
│       ├── Factual Data Output ──────────────────────────┐  │
│       │   · Dimensions (wall_thickness: 1.2mm)          │  │
│       │   · Materials (ABS, Al 6061)                    │  │
│       │   · Temperatures (junction temp: 72°C)          │  │
│       │   · Component values (100nF, 4.7kΩ)            │  │
│       │   · Process signatures (draft angle: 3°)        │  │
│       │   · Aggregate sentiment (score: -0.87)          │  │
│       │                                                  │  │
│       └── Raw Media ──► [30-day ephemeral store] ──► DELETE │
│                         (For re-processing only)            │
└─────────────────────────────────────────────────────────────┘
          │
          ▼ (Only factual data crosses this boundary)
┌─────────────────────────────────────────────────────────────┐
│              EKG (Persistent Store)                          │
│                                                             │
│  · Non-copyrightable facts only                             │
│  · Abstract latent vectors (no raw content)                 │
│  · Semantic relationships                                   │
│  · Grounding Tokens (bbox coordinates, timestamps)         │
│    [not the underlying images/video]                        │
└─────────────────────────────────────────────────────────────┘
```

**Legal basis:** Facts and information are not copyrightable under Indian law (*Eastern Book Company v. D.B. Modak*, 2008 Supreme Court). Only creative expression is protected. Dimensions, temperatures, material grades, and component values extracted from teardown content are factual and not subject to copyright protection.

---

## DPDP Act 2023 Compliance

The Digital Personal Data Protection Act 2023 applies to personal data of Indian citizens.

**Relevant data types in PTKE:**
- Review author names/usernames → Pseudonymized before EKG ingestion
- Review text → Processed for sentiment only; text stored only if publicly attributed
- Geographic data in reviews → Aggregated (city/country level only)

**Compliance measures:**
- All data processed and stored on India-domiciled infrastructure (Yotta/E2E Networks)
- No cross-border transfer of personal data
- Data minimization: only data necessary for engineering analysis retained
- Right to erasure: review data deletable from EKG via product/review ID

---

## Statutory Licensing & Partnerships

To move beyond defensive legal postures toward proactive compliance:

1. **YouTube Data API Official Access:** Use official API quota (not raw scraping) for video metadata and auto-captions. API Terms of Service compliance eliminates CFAA-equivalent risk.

2. **Creator Revenue Sharing:** Proactive partnerships with high-value teardown creators (JerryRigEverything, iFixit, 52audio) with explicit data licensing agreements and revenue sharing tied to database usage.

3. **iFixit Data Partnership:** iFixit has indicated openness to research partnerships. Formal agreement would provide access to repair guide structured data under explicit license.

---

## DMCA Compliance Pipeline

For jurisdictions where DMCA applies (US-hosted content):

1. **Automated takedown monitoring:** Watch for DMCA notices on any content ingested from US-hosted platforms
2. **72-hour response SLA:** Remove flagged content from ephemeral store and notify EKG to invalidate derived extractions
3. **Counter-notice process:** Documented process if content is incorrectly flagged
4. **Audit log:** Immutable log of all DMCA notices and responses (required for legal defense)

---

## Compliance Monitoring

| Metric | Target | Frequency |
|--------|--------|-----------|
| DMCA takedowns received | Zero | Real-time monitoring |
| Copyright infringement claims | Zero | Quarterly legal audit |
| Ephemeral store retention compliance | 100% deletion within 30 days | Monthly automated audit |
| DPDP personal data retention | Zero persistent identifiable data | Quarterly audit |
| Scraping to logged-in pages | Zero incidents | Real-time scraper monitoring |

---

## Disclaimer

> **This document is for informational purposes only and does not constitute legal advice.** PTKE recommends retaining qualified Indian IP counsel (specifically with Copyright Act 1957 and DPDP Act 2023 expertise) before initiating any data collection or model training activities. The legal landscape for AI training data in India is evolving; this analysis reflects the state of law as of mid-2026.
