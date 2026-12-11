# 01 — Large Language Model versus Large Brain Model

Part of [Physics of Intelligence](../README.md). This paper separates two three-letter labels that are
being used for one another.

Status: delineation. Author: Babatope Afolabi · WPWakanda LLC d/b/a Aevov Corporation.
Source of the definition used throughout:
[LBM Definition Declaration](https://huggingface.co/datasets/wpwakanda/aevov-papers/blob/main/standalone/LBM_Definition_Declaration.pdf),
v1.0, May 2026.

---

## 1. The two definitions, quoted

**Large Language Model.** A statistical model of token sequences, trained to predict the next token,
executed as matrix arithmetic over a fixed weight matrix on a conventional memory hierarchy.

**Large Brain Model**, as declared:

> A Large Brain Model is a cognitive architecture that treats intelligence as a physical, metabolic
> process — governed by thermodynamics, fluid dynamics, and continuous equilibrium — rather than as
> statistical prediction over token sequences. It is distinguished from a Large Language Model (LLM) by
> the presence of genuine biological substrate integration, phase-locked oscillatory dynamics,
> thermodynamic boundary conditions, and entropy-governed lifecycle states.

The two sentences are not two emphases on one idea. They differ in what the system is made of and in what
carries state.

## 2. Where the difference is located

It is tempting to place the difference in behaviour: an LLM produces text, an LBM would produce something
else. That placement is wrong and it is the source of the confusion this set exists to end. Two systems
can produce identical output and sit on opposite sides of the line, because the line is drawn on
substrate and state dynamics.

| Axis | LLM | LBM |
|---|---|---|
| What carries state | Weights frozen after training, plus a per-request key-value cache | A field whose phase configuration is the state, held between sessions |
| What advances state | Autoregressive sampling over a conditional distribution | Coupled oscillator dynamics; the D3Q19 lattice Boltzmann step |
| What the data is | Text, or any sequence treated as text | The substrate's own condition, read continuously |
| What energy means | A cost outside the model | A variable inside the model's equations |
| What an error is | A sample from the wrong region of the distribution | A loss of phase coherence, with a measured quantity |
| What scaling buys | More parameters, more data | More coupled nodes, with the collective capacity term growing as the square |
| Where the system ends | At the process boundary | At the metabolic boundary of the organism it is coupled to |

The last two rows are the ones that cannot be faked by a description. A system either has a metabolic
boundary and a measured coherence variable, or it does not.

## 3. Four claims this delineation does not make

1. It does not claim an LLM cannot reason, or that LBM systems can. Capability is not the axis.
2. It does not claim the LBM architecture is built. The condition set is a specification; the status of
   each component is recorded separately in the estate, and the substrate it describes is documented in
   `aevov/lattice-computing-docs`, which answers HTTP 404 to an anonymous request at this paper's read date
   (2026-12-11) and is named rather than linked for that reason.
3. It does not claim the term LBM was invented here and nowhere else. It claims a specific definition,
   publicly declared, with the dating given in [paper 04](04-quantum-resonance-sentience-continuum.md).
4. It does not treat Lattice-Boltzmann usage as evidence of an LBM. A CFD solver inside a language model
   would be sense II without sense I, which is precisely the ambiguity the declaration resolves by naming
   all three senses.

## 4. The test, in one question

Ask of any system that calls itself a Large Brain Model:

> Is there a physical substrate whose phase state *is* the cognitive state, and can that state be
> measured as a coherence parameter of the machine rather than of its input?

If the answer is yes and the four SEC conditions are satisfied concurrently, the system is an LBM in
sense I. If the answer is about a dataset, a model file, or an accuracy figure, the system is a sequence
model and the label is being used for something else.

Paper [02](02-lbm-qualification-conditions.md) turns that question into a condition set with a test per
condition. Paper [03](03-eeg-derived-systems-and-the-large-brain-model-label.md) applies it to the class
of systems that read physiological signal.

---

## 5. Reading the labels correctly

| Label | Refers to | Not to be confused with |
|---|---|---|
| LLM | Large Language Model | LBM in any of its senses |
| LBM (I) | Large Brain Model — the substrate class | LLM; LBM (II); LBM (III) |
| LBM (II) | Lattice-Boltzmann Model / Method — the numerical solver | A claim about substrate |
| LBM (III) | Lattice Brain Mesh — the deployment shape | A single device |
| LBM (related) | Metabolic Boundary Model — the embodied reading | LBM (I), though it describes the same organism |
| LMM, LCM, LSM | Designations held under proprietary declaration with prior art established | Published architectures |
