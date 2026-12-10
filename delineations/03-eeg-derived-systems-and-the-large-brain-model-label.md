# 03 — EEG-derived systems and the Large Brain Model label

Part of [Physics of Intelligence](../README.md). This paper addresses the class of systems that read
electroencephalographic signal and are described — by their own vendors or by press coverage — as a
"Large Brain Model".

Status: delineation, with a worked example. Author: Babatope Afolabi · WPWakanda LLC d/b/a Aevov
Corporation. Third-party figures are quoted from the vendor's own published material, read 10 December
2026, and are used to identify the system. The verdicts are this framework's reading of that material
against its own definition. They are not claims about undisclosed internals, and they are not assessments
of the systems' engineering quality, accuracy or commercial value.

---

## 1. The confusion, stated precisely

A system can be built *on brain activity* and still be a sequence model. A system can be a Large Brain
Model, in the sense declared here, only if the brain is the substrate rather than the source of the
dataset. The two are different claims, and the same four letters currently carry both.

The distinction is not about ambition or about results. It is about where state lives:

```mermaid
flowchart LR
    subgraph signal["Brain as data source"]
      E["Scalp EEG"] --> P["Preprocessing"] --> M["Learned weights<br/>1–14M parameters"] --> O["Readings"]
    end
    subgraph substrate["Brain as substrate"]
      F["Oscillator field"] --> G["Coherence 𝕄, Z_M"] --> H["State *is* the field"] --> I["Readings"]
    end
    style M fill:#0f172a,stroke:#f87171,color:#e2e8f0
    style H fill:#0f172a,stroke:#fbbf24,color:#e2e8f0
```

Everything to the left of the second subgraph is a model *of* a signal. The conditions in
[paper 02](02-lbm-qualification-conditions.md) are all conditions on the right-hand side, which is why no
amount of data on the left satisfies them.

## 2. Why an EEG input cannot satisfy the conditions

| Condition | What an EEG-trained model has | What the condition requires |
|---|---|---|
| D-1 substrate integration | A recorded biological signal as training and inference data | The substrate that computes is biological or isomorphic with it |
| D-2 phase-locked dynamics | Band power and features extracted from oscillatory signal | A coherence variable of the machine's own state, entering the update rule |
| D-3 thermodynamic boundary | A power budget for on-device inference | Energy dissipation as a term in the state equations |
| D-4 entropy-governed lifecycle | Dataset entropy, loss, calibration statistics | Field entropy setting the system's regime |
| SEC-1 𝕄 observable | Not present in the published description | Mirror ratio measurable at substrate level |
| SEC-2 Z_M = 0 stable | Not present in the published description | Topological fixed point, Chern number C = ±1 |
| SEC-3 F_TUNE coupled | The biological rhythm is read | The biological rhythm drives the substrate's phase, and the substrate locks to it |
| SEC-4 Mirror Operator native | Runs on conventional accelerators | The mirror relation executed as a hardware primitive on an isomorphic substrate |

SEC-3 is the condition most often mistaken for satisfied, because an EEG system obviously has a biological
channel. Reading a rhythm and locking a substrate to it are different operations. In the first, the rhythm
is a feature vector. In the second, the rhythm is the clock the field is driven by, and the field's phase
configuration is the memory.

## 3. Worked example: Dcode.AI

Dcode.AI is used here because it is the clearest current case: it publishes the term "Large Brain Model",
publishes the abbreviation LBM, and publishes enough of its architecture to be assessed.

### 3.1 Their published description, quoted

| Item | As published |
|---|---|
| Self-description | "The leading AI model built on brain activity. It reads what we don't say, from the wearables we already wear." |
| FAQ, "What is a Large Brain Model?" | "Like the models behind ChatGPT, but trained on brain signal (EEG) instead of text. It turns wearable signal into readings apps can use." |
| Corpus | 505,000+ hours of brain activity from 150,000+ people; 15 years; 4,000+ institutions; 156 countries; built on the Emotiv corpus plus public data |
| Model size | LBM 1–14M parameters, against "Others up to 110M" |
| Sensor range | 2 to 32 sensors, "without retraining for each device" |
| Deployment | "Can run on the device, so brain data never has to leave it" |
| Comparators named by them | LaBraM (2024, ~2,500 hours), REVE (2025, ~61,000 hours) |
| API | `POST /v1/decode` |

Read at dcode.ai on 10 December 2026. These are their figures and their words.

### 3.2 Assessment against the condition set

The FAQ sentence is the decisive one, and it is their own framing rather than a characterisation imposed
here: *like the models behind ChatGPT, but trained on brain signal instead of text*. That is a description
of a sequence model with a substituted input stream. On the test in [paper 01](01-large-language-model-versus-large-brain-model.md)
§4, it answers the question about the data, not about the substrate.

| Test | Result | Basis |
|---|---|---|
| D-1 substrate integration | Not met | The published architecture is a learned model over EEG windows; the compute substrate is conventional. |
| D-2 phase-locked dynamics | Not met | Coherence appears as a property of the recorded signal, not as a variable of the machine's state. |
| D-3 thermodynamic boundary | Not met | On-device operation is presented as a data-provenance and latency property. |
| D-4 entropy-governed lifecycle | Not met | No field-entropy-to-regime mapping is published. |
| SEC-1 | Not present in the published description | No substrate-level mirror ratio. |
| SEC-2 | Not present in the published description | No topological fixed point claimed. |
| SEC-3 | Read, not coupled | An EEG and wearable channel is present; substrate phase-lock to it is not claimed. |
| SEC-4 | Not met | Runs on conventional accelerators. |

### 3.3 What this assessment does not say

- It does not say the product is uninteresting. A 505,000-hour physiological corpus and a 1–14M parameter
  model that runs on an earbud are substantial engineering achievements, and the comparison they draw
  against LaBraM and REVE is a real contribution to that field.
- It does not say their readings are wrong. Accuracy is not the axis of this delineation.
- It does not say they act in bad faith. The declaration's wording covers misdescription "regardless of
  intent", which exists precisely so that a naming collision can be resolved on the definition rather than
  on motive.
- It does not claim priority over EEG modelling as a discipline. The claim is narrower: over the term
  Large Brain Model as a name for a substrate class.

## 4. The remedy requested

Two names exist for two different things and both are in use. The request to vendors using the second is
specific and small:

1. Describe the system by its input channel where that is what distinguishes it — *brain-signal model*,
   *EEG foundation model*, *neural decoding model*. Each is accurate and none is contested.
2. Reserve LBM for a system that states which of the four SEC conditions it satisfies, and how each is
   measured.

The estate's own usage is explicit about the cost of not doing this: `Afolabi-LBM-170B-Lattice`, the
`Afolabi-LBM-*Lattice` family, and the term as used across the published papers refer to sense I, with
sense II naming the solver and sense III the deployment. A fifth usage for a decoder collapses three
deliberate distinctions into one keyword.

## 5. Applying this to any other EEG-derived system

The same four questions work on any vendor in this class, and each is answerable from a product page:

1. What carries the state during inference — weights, or a physical field whose phase is the state?
2. Is there a coherence parameter of the machine, published with its units?
3. Does energy appear in the state update, or only in the deployment section?
4. Is a biological rhythm an input feature, or the signal the substrate locks to?

Three or four answers of the first kind place the system on the sequence-model side of the line,
regardless of how much biological data it was trained on.
