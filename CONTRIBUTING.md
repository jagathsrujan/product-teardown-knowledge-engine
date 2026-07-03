# Contributing to PTKE

Thank you for your interest in contributing to the **Product Teardown Knowledge Engine**. 

> **Note:** PTKE is currently in **RFC / Concept status** — no production code exists yet. The most valuable contributions right now are architectural thinking, research, and ontology design.

---

## Ways to Contribute

### 🔬 Research Contributions
- Propose better model architectures or newer SOTA papers via [GitHub Discussions](../../discussions)
- Identify gaps in the [research bibliography](./research/papers.md)
- Suggest alternative approaches to cross-modal grounding, B-rep reconstruction, or physics validation
- Point to prior art we may have missed

### 📐 Architecture Critique & Extension
- Open an issue or RFC discussion challenging assumptions in the design
- Propose extensions to the Engineering Knowledge Graph schema
- Suggest improvements to the LangGraph agent swarm topology
- Critique the TAPS + FEA physics validation layer design

### 🗄️ Ontology & Schema Design
- Extend the Product Modelling Ontology (ISO 10303 + BFO)
- Propose new node types, edge types, or properties for the EKG
- Suggest mappings to existing engineering ontologies (IEC CDD, GS1, etc.)

### 🛠️ Prototype Implementations
- Build proof-of-concept implementations of individual pipeline modules
- Implement a minimal cross-modal grounding prototype
- Prototype the B-rep reconstruction pipeline on a single product category
- Build a toy EKG with a subset of the schema

### 📝 Documentation
- Improve technical documentation in `docs/`
- Add worked examples to the architecture docs
- Translate documents to other languages

---

## Contribution Process

1. **Open an Issue or Discussion first** — before writing code or large docs, open a GitHub Issue (for bugs/specific improvements) or GitHub Discussion (for architectural proposals, RFCs, research ideas). This prevents duplicate effort.

2. **Fork the repository** and create a branch:
   ```bash
   git checkout -b feat/your-feature-name
   ```

3. **Make your changes.** For documentation, follow the existing Markdown style. For architecture RFCs, use the [RFC template](./.github/DISCUSSION_TEMPLATE/architecture_rfc.md).

4. **Open a Pull Request** using the [PR template](./.github/PULL_REQUEST_TEMPLATE.md). Link to the issue or discussion it addresses.

5. **Review:** All PRs require review from at least one maintainer. For ontology changes (EKG schema, PMO extensions), a domain expert review is also requested.

---

## What We're NOT Looking For (Right Now)

- Placeholder code files with no implementation
- Vague "I'll implement this later" PRs
- Changes to the core architecture without prior Discussion/RFC
- Contributions that violate the [Code of Conduct](./CODE_OF_CONDUCT.md)

---

## Areas of Highest Interest

If you want to make a high-impact contribution, the following areas are most needed:

| Area | What's Needed |
|------|---------------|
| **B-rep reconstruction** | Survey of CADFS/B-repLer alternatives; anyone with OnShape API or FreeCAD FEA experience |
| **EKG ontology** | ISO 10303 / BFO alignment expertise; knowledge graph schema design |
| **TAPS surrogates** | ML + FEA expertise; experience with CalculiX, OpenFOAM, or surrogate modeling |
| **Legal architecture** | India IP lawyers with Copyright Act 1957 + DPDP Act 2023 expertise |
| **Teardown data curation** | Mechanical engineers who can validate extraction accuracy against physical ground truth |

---

## Community

- **GitHub Discussions** — architecture RFCs, research conversations, Q&A
- **Issues** — specific bugs, doc improvements, feature proposals
- All contributors are expected to follow our [Code of Conduct](./CODE_OF_CONDUCT.md)

---

## License

By contributing, you agree that your contributions will be licensed under the [Apache 2.0 License](./LICENSE).
