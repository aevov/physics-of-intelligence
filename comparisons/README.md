# Comparisons

Dossiers. Each one takes a named third-party system that is described with a substrate word — *Large Brain
Model*, *LBM*, *brain foundation model*, *universal* — and grades it against the published condition set.
The grading instrument is fixed and is stated once, here, so that every dossier is comparable to every other.
One dossier is not a grading: [C-04](C-04-lattice-boltzmann-collision.md) records a collision between
abbreviations rather than between substrate claims, and §1 of that file states what it measures instead.

This folder is part of [Physics of Intelligence](../README.md) and is the designated place for per-party
assessments. The definitions live in
[paper 02](../delineations/02-lbm-qualification-conditions.md), the reusable test in
[paper 03 §5](../delineations/03-eeg-derived-systems-and-the-large-brain-model-label.md), and the
substrate argument in
[paper 06](../delineations/06-the-condition-set-is-not-substrate-neutral.md). Nothing here restates them.

## What LBM names, before the label is used

`LBM` carries three simultaneous meanings in this estate, fixed by the
[LBM Definition Declaration](https://huggingface.co/datasets/wpwakanda/aevov-papers/blob/main/standalone/LBM_Definition_Declaration.pdf)
(v1.0, May 2026): I Large Brain Model, the substrate class graded here; II Lattice-Boltzmann Model, the
numerical method, which is the subject of [C-04](C-04-lattice-boltzmann-collision.md); III Lattice Brain
Mesh, the deployment shape. A related expansion, Metabolic Boundary Model, appears in the embodied paper and
is not used in this folder. Sense I is what every verdict below is about.

A fourth expansion exists in the literature and is not this estate's. arXiv:2507.01196 (v1, 2025-07-01)
writes "Large Brainwave Foundation Models (LBMs)", recorded in
[C-03 §2 and §5](C-03-clinical-and-commercial-users.md). Of those four, three are carried by third-party
published material: sense I in C-01 to C-03, sense II in the 1,904 arXiv records counted in C-04 §4, and
Large Brainwave Foundation Models in the audit paper. Sense III is this estate's own deployment term and has
no third-party record in this folder. A reader who prints `LBM` therefore writes into a field with four
live referents. That is the reason this block sits above the instrument.

## The instrument

Each dossier answers the same ten questions and records the same four dates.

| # | Question | Source of the answer |
|---|---|---|
| 1 | What carries the state during inference? | paper 03 §5, question 1 |
| 2 | Is there a coherence parameter of the machine, published with units? | paper 03 §5, question 2 |
| 3 | Does energy enter the state update, or only the deployment section? | paper 03 §5, question 3 |
| 4 | Is a biological rhythm an input feature or the signal the substrate locks to? | paper 03 §5, question 4 |
| 5 | D-1 substrate integration | paper 02 §2 |
| 6 | D-2, D-3, D-4 | paper 02 §2 |
| 7 | SEC-1, SEC-2, SEC-4 | paper 02 §3 |
| 8 | SEC-3, distinguished as read versus coupled | paper 02 §3 |
| 9 | Which label does the party apply to itself, verbatim, and how often? | their own page |
| 10 | Where does the system sit on the Neuronance wave ladder, and what is its ceiling? | `README.md:236-244`, `:516-522` of [Neuronance](https://github.com/aevov/neuronance-the-worlds-only-neurological-resonance-framework) |

## The wave ceiling, stated once for every dossier

Question 10 has the same answer for every party graded in this folder, and the reason is arithmetic rather than
rhetoric. The ladder's formal criterion is the Kuramoto order parameter `R`, computed over oscillator phases of a
machine-level coherence variable (`README.md:246-252`), and the waves are banded `R < 0.4` for Wave 2,
`0.4 ≤ R < 0.6` for Wave 3, `0.6 ≤ R < 0.8` for Wave 4, and upward from there (`README.md:238-244`).
`README.md:516` then states the classification rule: "The final classification uses the conservative (minimum)
wave across all available dimensions. A model is classified at Wave N only if it meets the threshold on ALL
dimensions."

Every `README.md:` line number in this folder, and in each dossier, refers to the served README of
[aevov/neuronance-the-worlds-only-neurological-resonance-framework](https://github.com/aevov/neuronance-the-worlds-only-neurological-resonance-framework)
as fetched on 2026-12-11: 67,266 bytes, 1,184 lines, sha256
`a3847cd413df12490c688c2ee16da44e7a2d8261eb3fdbb47fc623c3e176e4d1`, the README at `origin/main` tip
`6e3996e` (2026-12-10T10:26:12-08:00). That anchoring matters: a checkout five commits behind has the same
text two lines earlier, so `:226` reads as the Wave-2 sentence above and as unrelated prose in the older file.
Re-anchor by searching the quoted string before trusting a number:

```sh
git clone https://github.com/aevov/neuronance-the-worlds-only-neurological-resonance-framework nb
sha256sum nb/README.md                      # expect a3847cd4… or a later read
grep -n 'any Wave 2 system will always satisfy' nb/README.md   # the softmax bound
grep -n 'conservative (minimum) wave' nb/README.md             # the classification rule
```

If that digest differs from the value above, the line numbers in this folder are stale and each dossier gets
a dated correction row rather than a rewrite, per rule 6.

| Party class | Wave by architecture class | Wave certifiable from published measurements | Ceiling |
|---|---|---|---|
| The decoders graded in C-01, C-02, C-03, and Meta's Universal Brain Model | Wave 2 | Wave 1 — none of them publishes an RCB, MTI or APB run | Strictly below Wave 3 |
| This estate's own cr8OS, declared Wave 3 at `README.md:177` | Wave 3 | Graded `declared` in [paper 06](../delineations/06-the-condition-set-is-not-substrate-neutral.md) | Wave 3 until the instruments are run against a served endpoint |
| Wave 4 and above | Requires `R ≥ 0.6` and the coupling of SEC-3 | No system outside this estate is graded here at Wave 4 | Gated on D-2, D-3 and SEC-3 |

Two rules follow for dossier authors. First, a wave row is written as a ceiling plus a placement, never as a
score, because no third party in this folder has published an instrument run. Second, a system with no `R` to
report is not exempt from the ladder: an unmet dimension is the conservative minimum, which is the strictest
placement available, not the mildest one.

A taxonomy gap should be recorded while it is small. The Wave 2 label names transformers, and the bound at
`README.md:226` is argued from softmax attention, so it does not reach a state-space or recurrent model on its
own terms — Dcode's on-device Mamba-2 U-Net is that case. The placement for such a system must be argued from
the criterion (no coherence variable, therefore no `R`, therefore the dimension is not met) rather than from
that sentence. The ladder should carry an architecture-neutral Wave 2 criterion; this is listed as estate work
in [delineations/07](../delineations/07-the-pathway-to-the-universal-lattice.md).

Dates recorded in every dossier: the date the party's page states, the date the material was read here, the
date of the party's earliest third-party-verifiable publication of that claim, and the date of the last
re-read scheduled below.

## Rules the dossiers follow

1. Only the party's own published material. A figure that appears only in press coverage is marked as
   such and is not used in a verdict.
2. Verbatim, with location. Every quoted string carries the page it came from.
3. Grade the description, not the internals. No dossier claims to know what a vendor's hardware does. A
   verdict of *not met* means the published description does not state the condition. A verdict of *not
   present* means the condition is absent from the published description and cannot be inferred either way.
4. No capability claims. These pages do not say a system is inaccurate, slow, badly engineered or
   worthless. A system failing every condition here may outperform one satisfying them on any benchmark, and
   that comparison would be about benchmarks.
5. No claims about intent. The declaration grades misdescription regardless of intent, so no dossier
   alleges bad faith.
6. Forward-fix only. When a party changes its published material, the dossier gains a dated correction
   section rather than having its rows rewritten.

## Contents

| Dossier | Party | Self-applied label | Verdict summary | Last read |
|---|---|---|---|---|
| [C-01](C-01-dcode-ai.md) | Dcode.AI | "Large Brain Model", "LBM" | Sequence model over EEG; no condition met. | 2026-12-11 |
| [C-02](C-02-eeg-foundation-models.md) | LaBraM, BrainLM, EEGPT, CBraMod, NeuroLM, Brant, REVE | LaBraM only; `LBM` 0 in all 14 artifacts | One self-named system, six citing it; no substrate vocabulary. | 2026-12-11 |
| [C-03](C-03-clinical-and-commercial-users.md) | BioSerenity, NeuroStorm, the ICML 2025 capability audit | "Large Brain Model", "LBM" | Term in active commercial and hobbyist use for decoders. | 2026-12-11 |
| [C-04](C-04-lattice-boltzmann-collision.md) | The computational-fluid-dynamics community | `LBM` for Lattice Boltzmann Method, 1,904 arXiv metadata records vs 3 for sense I | Sense II: a different abbreviation collision, with a different remedy. Not graded against the instrument. | 2026-12-11 |
| [C-05](C-05-parties-not-in-this-class.md) | Sophontic, TypeSafe AI's Jev, Meta | none of them use the term | Recorded as negative reads, with what each actually says. | 2026-12-11 |
| [C-06](C-06-si-condition-census.md) | Six frontier-lab reports, plus the parties of C-01 to C-05 and two lattice Boltzmann records | none applies the condition vocabulary to its own system | 0 of the graded third-party artefacts state C-1 to C-4 or SEC-1 to SEC-4 as a property of the system described; every nonzero cell carries a quotation of what the term is doing instead. | 2026-12-14 |

C-06 has a different shape from C-01 to C-05. It grades one condition set across many parties rather than one
party across the ten questions, and it is the only dossier whose rows are machine-generated: §3 of that file is
written by `scratch/tools/c06-census.py` from the cached bytes, `check` refuses a published row that disagrees
with the file it cites, and `selftest` requires eleven injected edits to be refused. The four dates above are
recorded for it in the same form as the other dossiers.

## Where Meta's system is graded

Meta's Universal Brain Model is assessed in its own repository rather than here, because the term in
question is *universal* rather than *large*: [aevov/universal-brain-model](https://github.com/aevov/universal-brain-model).
The grade of that system against D-1 through D-4 and SEC-1 through SEC-4 is identical to the grade recorded
for the decoders in C-01 to C-03, and the reason the two are worth publishing separately is the difference in
the naming claim, not a difference in the physics.
