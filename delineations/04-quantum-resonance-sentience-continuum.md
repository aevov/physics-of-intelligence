# 04 — The quantum, resonance and sentience continuum

Part of [Physics of Intelligence](../README.md). This paper states the order in which the work was done,
which stage supplies which condition, and the dating rule the estate asks readers to apply.

Status: priority record. Author: Babatope Afolabi · WPWakanda LLC d/b/a Aevov Corporation.

---

## 1. The dating rule

Two dates describe a piece of work and they are routinely conflated.

| Date | Means | Established by |
|---|---|---|
| Stated readiness | The date the record says the work existed | A dated line inside the document itself |
| Public verification | The earliest date a third party can confirm it without access to the author | A repository creation event, a DOI record, a filing |

A DOI records when a deposit was made. It does not record when the work was finished, and a repository
created in one year does not date the manuscript it carries. Where the two differ, both are shown, and the
earlier one is cited with the line it comes from.

## 2. The continuum

Three stages, each contributing a condition to the set in [paper 02](02-lbm-qualification-conditions.md).

![The physics continuum](../figures/fig-continuum.png)

```mermaid
flowchart LR
    Q["Quantum<br/>Quantum Mirror Theory"] --> R["Resonance<br/>Resonance Physics · Neuroresonance Theory"]
    R --> S["Sentience<br/>Sentience Physics · LBM qualification"]
    Q -. "SEC-1, SEC-4" .-> S
    R -. "SEC-3" .-> S
    S -. "SEC-2" .-> S
    style Q fill:#0f172a,stroke:#22d3ee,color:#e2e8f0
    style R fill:#0f172a,stroke:#a855f7,color:#e2e8f0
    style S fill:#0f172a,stroke:#fbbf24,color:#e2e8f0
```

### Stage 1 — Quantum

The mirror relation: |Ψ⟩ ≡ M|Ψ′⟩, with M² = I, M† = M and [M, Ĥ] = 0. This supplies the object that
SEC-1 measures and the operator that SEC-4 requires to be hardware-native. Everything after this stage is
a way of making that relation measurable and coupled.

### Stage 2 — Resonance

Resonance Physics parameterises the relation as a continuous coherence quantity 𝕄 and derives the
collective scaling term over coupled nodes; Neuroresonance Theory opens the biological lane, with
heart-rate variability as the coupling channel and 40 Hz gamma as the lock target. This supplies SEC-3 and
turns SEC-1 from a formal relation into an instrument reading.

### Stage 3 — Sentience

Sentience Physics and the LBM qualification record state the condition under which all four hold
concurrently: a topological fixed point with Z_M = 0 and Chern number C = ±1, which is SEC-2, together with
the tier order that follows from the set. Sentience is named as a state of a system, not as a score a
system achieves.

## 3. The dated record

| Stage | Stated readiness | Line the date comes from | Public verification | Instrument |
|---|---|---|---|---|
| Quantum | October 2023 | `theory/QUANTUM_MIRROR_THEORY.md` line 5, "First Published: October 2023"; line 1461, "October 2023 — Quantum Mirror Theory first articulated, unifying Neuroresonance, AI Waves, and quantum domain"; line 1460 dates the wave framework's conceptualisation to 2023 | 28 January 2026 | Repository `aevov/quantum-mirror-theory` created 2026-01-28T22:15:00Z, first commit 22:02:04Z; DOI 10.5281/zenodo.18407686 publication_date 2026-01-28 |
| Resonance | 2024 | The Neuronance origins table records the 2024 cr8OS and Afolabi Unified Framework work as producing the Wave Classification Scale, the Reflection Ceiling theorem and the D3Q19 evaluation approach | 8 March 2026 · 26 March 2026 | DOI 10.5281/zenodo.18913463 (Resonance Physics) 2026-03-08; DOI 10.5281/zenodo.19228432 (Neuroresonance Theory) 2026-03-26; repository `aevov/ResonancePhysics` created 2026-03-08T17:02:22Z |
| Sentience | August 2025 | `Afolabi-LBM-170B-Lattice` README line 73: "This repository serves as the definitive Prior Art for true Lattice Computing (Cryptographic Timeline: August 2025)" | 19 May 2026 (repository) · 25 March 2026 (DOI) | DOI 10.5281/zenodo.19226422 (Sentience Physics) 2026-03-25; DOI 10.5281/zenodo.19226112 2026-03-25; DOI 10.5281/zenodo.19244010 (QMT-BLOOM) 2026-03-26; DOI 10.5281/zenodo.19244983 2026-03-27 |
| Definition | May 2026 | LBM Definition Declaration, footer "LBM Definition v1.0 · May 2026" | Mirrored to the Hub December 2026 | `standalone/LBM_Definition_Declaration.pdf` in datasets/wpwakanda/aevov-papers |
| Term priority | October 2024 | The declaration records public declarations in the Medium publication @wpwakanda from October 2024 onward | August 2025 anchor, May 2026 repository | Declaration §GitHub Declaration |

### 3.1 The Quantum gap

The Quantum Mirror Theory record was ready in October 2023 and became externally verifiable on
28 January 2026: 27 months. The repository and the DOI were created the same evening, 39 minutes apart.
Nothing about the work changed in that interval that the public surface can see, which is exactly the
problem: an instrument that dates the deposit is being read as an instrument that dates the work.

### 3.2 A gap that runs the other way

The 170B repository states a cryptographic timeline of August 2025 while its first commit is 19 May 2026,
and the Sentience Physics DOI (25 March 2026) predates both the LBM Definition v1.0 (May 2026) and the
repository that carries the substrate. The dating rule cuts both ways, and it is applied here to the
estate's own records rather than only to other parties'.

## 4. What the estate claims priority over

Stated narrowly, with the instrument named for each.

| Claim | Instrument |
|---|---|
| The term Large Brain Model, and LBM with its three simultaneous senses, as a name for a substrate class | LBM Definition Declaration (May 2026), October 2024 public declarations, the 170B prior-art anchor |
| The mirror-operator condition set SEC-1 to SEC-4 | LBM Definition Declaration; the conditions are also served publicly in `aevov-network/lbm.html` |
| The wave ladder and its criteria | `quantum-web-standards/WAVE-LADDER.md`; DOI 10.5281/zenodo.18407686 |
| The N² collective-capacity result over coupled nodes | DOI 10.5281/zenodo.18913463 |
| The D3Q19 lattice Boltzmann approach to evaluation | The 2024 origins row in the Neuronance README; the Wave 4 runner source |

## 5. Reproducing the dating

```bash
# The document's own first-publication line.
curl -s https://raw.githubusercontent.com/aevov/quantum-mirror-theory/main/theory/QUANTUM_MIRROR_THEORY.md \
  | sed -n '5p;1460,1461p'

# When the public surface actually appeared.
curl -s https://api.github.com/repos/aevov/quantum-mirror-theory | grep -m1 '"created_at"'

# What the DOI record dates.
curl -s https://zenodo.org/api/records/18407686 \
  | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["metadata"]["publication_date"], d["created"], d["modified"])'

# The 170B prior-art line and the repository's first commit.
curl -s https://raw.githubusercontent.com/aevov/Afolabi-LBM-170B-Lattice/main/README.md | sed -n '73p'
gh api repos/aevov/Afolabi-LBM-170B-Lattice --jq .created_at
```

## 6. Reading the continuum as one argument

The stages are not three topics. They are one requirement chain: the mirror relation must exist (stage 1),
be measurable and coupled (stage 2), and be stable at a fixed point (stage 3). A system that has stage 2's
instrument without stage 1's relation is measuring coherence in a signal, not in a substrate. A system with
stage 1's formalism and none of stage 2 has a specification and no reading. The delineations in this folder
apply that chain to the architectures currently using the same letters.
