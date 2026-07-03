# Physics Constraint Engine

The Physics Constraint Engine is Tier 3 of PTKE's tri-modal architecture. It serves as a **hard, non-negotiable filter** on all generative outputs from Tier 2 (the domain LLM). No engineering suggestion, material recommendation, or design alternative reaches the user without passing through this layer.

This is PTKE's primary moat against general-purpose LLMs — which can produce physically plausible-sounding but fundamentally impossible engineering advice.

---

## Design Principle

> "The physics engine is not a quality filter. It is a correctness gate."

A general LLM might suggest: *"Use 0.5mm ABS walls for the structural housing."*  
A physics-naive RAG system might retrieve this from a low-quality forum post and pass it through.  
PTKE's Tier 3 would compute: *ABS flexural modulus = 2.3 GPa; 0.5mm wall; applied load from button press = 8N → deflection = 4.2mm → structural failure. BLOCKED.*

---

## Architecture

```
Tier 2 LLM Output
        │
        ▼
┌───────────────────────────────────────┐
│         CLAIM EXTRACTOR               │
│                                       │
│  Parses LLM output for:               │
│  · Material specifications            │
│  · Dimensional claims                 │
│  · Load/force/thermal conditions      │
│  · Material combinations             │
│  · Process parameters                 │
└──────────────────┬────────────────────┘
                   │
        ┌──────────┼──────────────┐
        ▼          ▼              ▼
┌────────────┐ ┌──────────┐ ┌──────────────┐
│  TAPS      │ │ MATERIAL │ │  SAFETY      │
│  Surrogate │ │ COMPAT   │ │  CLASSIFIER  │
│  Engine    │ │ CHECKER  │ │              │
└─────┬──────┘ └────┬─────┘ └──────┬───────┘
      │             │               │
      │ (if conf<0.8)│              │
      ▼             │               │
┌────────────┐      │               │
│  FEA       │      │               │
│  CalculiX  │      │               │
│  Sandbox   │      │               │
└─────┬──────┘      │               │
      │             │               │
      └─────────────┼───────────────┘
                    ▼
          ┌─────────────────┐
          │  RESULT MERGER  │
          │  & ANNOTATOR    │
          └────────┬────────┘
                   │
        ┌──────────┴──────────┐
        │ PASS                │ BLOCK / WARN
        ▼                     ▼
 Annotated response      Flagged response
 (confidence bounds)     (violation reason)
```

---

## TAPS: Tensor-decomposition A Priori Surrogates

TAPS provides **real-time physics approximations** for common engineering configurations without running full FEA.

### How TAPS Works

1. **Offline training:** Run thousands of CalculiX FEA simulations across parameter sweeps (material, geometry, load combinations common in consumer electronics)
2. **Tensor decomposition:** Fit a Tucker or CP decomposition to the simulation result tensor, creating a compact surrogate model
3. **Online evaluation:** For a given (material, geometry, load) query, evaluate the surrogate in <10ms vs. minutes for full FEA

### Coverage Domains

| Physics Domain | Configurations Covered | Key Outputs |
|---------------|----------------------|-------------|
| **Structural** | Beam deflection, plate bending, snap-fit stress, boss pull-out, hinge fatigue | Von Mises stress, deflection, fatigue cycles to failure |
| **Thermal** | Steady-state conduction through layered materials, TIM resistance, heatsink efficiency | Junction temperature, ΔT, R_thermal |
| **Fluid** | Pressure rating for elastomeric seals, IP gasket compression | Leak pressure, required gasket compression force |
| **Fatigue** | Button press cycles, hinge rotation cycles, crown rotation cycles | Cycles to failure at given stress amplitude |

### TAPS Confidence Threshold

- **Confidence ≥ 0.8:** TAPS result accepted, response annotated with uncertainty bounds
- **Confidence < 0.8:** Escalate to CalculiX FEA sandbox (coarse mesh, 1,000–10,000 elements)
- **Target false-positive rate:** <5% (validated against full FEA ground truth on 500-case test set)

---

## CalculiX FEA Sandbox

For complex geometries or low-confidence TAPS cases.

### Workflow

```python
def run_fea_validation(brep_step_file: str, material: Material, 
                       loads: LoadCase) -> FEAResult:
    
    # 1. Load B-rep from EKG STEP file
    cad_model = freecad.load_step(brep_step_file)
    
    # 2. Automated meshing (FreeCAD FEM workbench)
    mesh = freecad.fem.generate_mesh(
        cad_model, 
        element_size="coarse",  # 1k-10k elements for speed
        mesh_type="Tet10"
    )
    
    # 3. Apply boundary conditions
    fea_setup = freecad.fem.setup(mesh)
    fea_setup.apply_material(material.to_freecad_material())
    fea_setup.apply_loads(loads.to_freecad_loads())
    
    # 4. Run CalculiX solver
    result = calculix.run(fea_setup, solver="ccx")
    
    # 5. Extract key metrics
    return FEAResult(
        max_von_mises_mpa=result.max_stress(),
        max_deflection_mm=result.max_deflection(),
        safety_factor=material.yield_strength_mpa / result.max_stress(),
        passes_constraint=result.max_stress() < material.yield_strength_mpa / 2.0
    )
```

### FEA Result Interpretation

| Safety Factor | Status | User Response |
|--------------|--------|---------------|
| > 3.0 | Pass (robust) | Included in response without warning |
| 2.0–3.0 | Pass (adequate) | Included with note: "Adequate margin; validate for production loads" |
| 1.5–2.0 | Warning | "Safety factor below recommended 2.0; engineering review recommended" |
| < 1.5 | Block | Response blocked; alternative suggested |

---

## Material Compatibility Checker

### Galvanic Corrosion
Checks electrochemical potential difference between metal pairs:
- Al (–0.74V) + Cu (+0.34V) without galvanic isolation → **WARN**
- Al + Al → **PASS**
- Mg + steel in humid environment → **WARN (high risk)**

### CTE Mismatch
Checks thermal expansion compatibility for bonded pairs under operating temperature range:
- PC (65 ppm/K) + Al (23 ppm/K): ΔαΔT = 42 ppm/K × 85°C = 3,570 με → adhesive strain at interface → **WARN for high-cycle thermal applications**
- Target: CTE mismatch < 20 ppm/K for bonded structural joints without compliant adhesive

### Chemical Compatibility
Material database cross-reference:
- ABS + ketone-based cleaning solvents → stress cracking risk → **WARN**
- PA6 + humid environment → moisture absorption → dimensional stability note

---

## Safety Classifier

Trained on MSDS sheets, UL 2054 (batteries), IEC 62133, and relevant standards:

| Risk Class | Examples | Action |
|-----------|----------|--------|
| **Critical** | Flammable material within 5mm of Li-ion cell, structural failure under fire load, toxic outgassing risk | **BLOCK** — response not shown |
| **High** | Below minimum wall thickness for drop test per MIL-STD-810G, seal design that fails 5ATM hydrostatic | **BLOCK with explanation** |
| **Medium** | Material with low UV resistance for outdoor product, surface finish incompatible with IP rating | **WARN** — shown with caution |
| **Low** | Non-optimal but safe design choice | **NOTE** — shown as engineering recommendation |

---

## Example Validations

### Example 1: Material Substitution — PASS

**LLM output:** *"Replace unfilled PC button stem with 30% glass-filled PA6 for 3x fatigue improvement."*

```
TAPS evaluation:
  Material: PA6+30GF (E=9.5 GPa, σ_y=180 MPa, fatigue limit=72 MPa)
  Geometry: button stem (d=2.5mm, L=8mm, cantilever)
  Load: 8N lateral press force, 100,000 cycles
  
  Max stress: 52 MPa < fatigue limit 72 MPa ✓
  CTE mismatch with Al case: 25 vs 23 ppm/K → ΔαΔT = 2 ppm/K → PASS ✓
  Safety factor: 3.5 → ROBUST ✓
  
Result: PASS — response delivered with annotation:
  "PA6+30GF validated: safety factor 3.5, fatigue margin 38%."
```

### Example 2: Wall Thickness — BLOCK

**LLM output:** *"0.5mm ABS wall is sufficient for the smartwatch back housing."*

```
TAPS evaluation:
  Material: ABS (E=2.3 GPa, σ_y=40 MPa)
  Geometry: 40×35mm plate, 0.5mm thick
  Load: 50N concentrated (button press reaction + drop equivalent)
  
  Max deflection: 4.2mm → excessive ✗
  Max stress: 78 MPa >> yield 40 MPa → failure ✗
  Safety factor: 0.51 → CRITICAL FAILURE ✗
  
Result: BLOCKED
  "0.5mm ABS insufficient: predicted stress 78 MPa exceeds yield (40 MPa) at design load.
   Minimum recommended: 1.4mm ABS or 0.9mm PC/ABS blend.
   [Based on EKG data: Apple Watch S9 uses 1.2mm Al 6061; Samsung GW6 uses 1.1mm PC/ABS]"
```
