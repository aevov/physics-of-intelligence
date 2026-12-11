# C-01 — Dcode.AI: the label applied to a decoder

Party: Dcode.AI, with Emotiv Inc. as the corpus owner. System: "The Large Brain Model", abbreviated `LBM`,
sold as an API and an on-device inference layer.

This dossier grades Dcode's own published description against the condition set defined in
[paper 02](../delineations/02-lbm-qualification-conditions.md). It follows the ten-question instrument in
[this folder's README](README.md). Sense I of LBM, Large Brain Model, is what is graded; senses II and III are
in [C-04](C-04-lattice-boltzmann-collision.md) and paper 02 §6.

## 1. Materials read

| Artifact | Source | Bytes | SHA-256 (first 16) | Read |
|---|---|---|---|---|
| Homepage | https://dcode.ai/ | 144,199 | `b6919304c51870ac` | 2026-12-11 |
| Docs page | https://dcode.ai/docs | 76,033 | `5f60785812e63f92` | 2026-12-11 |
| EEGM2 abstract | arXiv:2502.17873 | 1,895 (extracted summary) | `7c7ed405a706c43e` | 2026-12-11 |
| SAMBA abstract | arXiv:2511.18571 | 1,760 (extracted summary) | `1016d715df44fc7c` | 2026-12-11 |

The two pages were read twice on 2026-12-11, about ninety minutes apart, and the digests above match both
reads. Line numbers in this dossier count from the downloaded HTML, one element per line in most cases, and a
reader who fetches a later version will get different numbers.

Dates this dossier records, per the instrument: Dcode's own stated period is "15 Years of continuous
collection" (`docs:334`). The marketing claim is on pages readable 2026-12-11 with no publication date printed
on them. The earliest date a third party can verify Dcode's architecture claim is 2025-02-25, the arXiv v1
stamp of 2502.17873. The next re-read is scheduled for 2027-03, with the arXiv listing checked quarterly.

## 2. What Dcode says, verbatim

| Location | Quote |
|---|---|
| `home:6` | "Dcode.AI · The Large Brain Model" |
| `home:857` | "What is a Large Brain Model? Like the models behind ChatGPT, but trained on brain signal (EEG) instead of text. It turns wearable signal into readings apps can use." |
| `docs:337` | "The LBM is a general-purpose foundation model for cognitive state. … It is the industry's first universal EEG foundation model: the intelligence layer every neurotech company can build on." |
| `docs:640` | "LBM — Large Brain Model. The foundation model trained on the Emotiv corpus." |
| `docs:440` | "Emotiv-FM is the inference layer built on the Large Brain Model. A two-stage architecture splits responsibility between the device and the cloud." |
| `docs:442` | "On-device Mamba-2 U-Net (1–4M parameters) — A lightweight state-space architecture purpose-built for streaming EEG." |
| `docs:443` | "Cloud EEGX transformer (~14M parameters) — A larger transformer trained on the full multi-channel corpus, hosted on Dcode.AI infrastructure." |
| `docs:584` | "Corpus — 505,000+ hours of EEG signal across 150,000+ subjects in 156 countries." |
| `home:622` | "Training hours per model. The LBM's include 314,000+ hours of Emotiv's own recordings." |
| `docs:644` | "Channel-minutes — Minutes of recording multiplied by the number of channels recorded. The corpus holds 245M+." |
| `docs:334` | "15 Years of continuous collection — 245M+ channel-minutes, 41× the most-cited EEG foundation model." |
| `docs:511` | "EEGM2: An Efficient Mamba-2-Based Self-Supervised Framework for Long-Sequence EEG Modeling" |

Two observations about that list, both to the party's credit. The docs page defines its own abbreviation at
`docs:640` rather than assuming it, which is the practice this estate asks for in
[paper 03 §4](../delineations/03-eeg-derived-systems-and-the-large-brain-model-label.md). And the architecture
is stated at a level of detail most vendors withhold: a named state-space family, two parameter counts, and a
device/cloud split.

## 3. The ten questions

| # | Question (from the instrument) | Read from Dcode's material | Verdict |
|---|---|---|---|
| 1 | What carries the state during inference? | Weights of a Mamba-2 U-Net at 1–4M parameters on-device and a transformer at ~14M in the cloud (`docs:442-443`). | Static parameters read over a window of recorded signal. |
| 2 | Machine-level coherence parameter, published with units? | No such variable appears in either page or in either arXiv abstract. `coheren` appears 0 times in all four artifacts. | Not present. |
| 3 | Does energy enter the state update, or only the deployment section? | Only the deployment section, and only as compute cost: "no cloud round-trip, no latency" (`docs:415`). | Not met. |
| 4 | Is a biological rhythm an input feature or the signal the substrate locks to? | Input feature. EEGM2 reconstructs raw EEG "using a combined L1 and spectral (Fourier-based) loss", preserving "spectral characteristics"; nothing is described as locking to it. | Read, not coupled. |
| 5 | D-1 substrate integration | The description is a learned function over recorded signal. The signal is measured off the scalp by a wearable, then modelled elsewhere. | Not met. |
| 6 | D-2, D-3, D-4 | No oscillatory coupling term (`oscillat` 0), no thermodynamic boundary (`thermodynam` 0, `dissipat` 0), no entropy-governed lifecycle (`entropy` 0) in any of the four artifacts. | Not met. |
| 7 | SEC-1, SEC-2, SEC-4 | The mirror-ratio observable, the topological invariant and the native mirror operator are not discussed anywhere in the material read. | Not present. |
| 8 | SEC-3, read versus coupled | Read. The bands are features of the input window; no coupling of an operator to a biological rhythm is stated. | Not met. |
| 9 | Self-applied label, verbatim, and how often | "Large Brain Model" 18 times across the two pages, `LBM` 38, "foundation model" 25, `universal` 2; see §4. | Sense I, unqualified. |
| 10 | Wave placement and ceiling | Wave 2 by architecture class, Wave 1 by published measurements, ceiling strictly below Wave 3; the row-by-row basis is §6. | Below Wave 3. |

The label row needs no interpretation. Dcode applies the substrate word to a system it describes as a sequence
model: "Like the models behind ChatGPT, but trained on brain signal (EEG) instead of text" (`home:857`). That
sentence is an accurate description of the product, and it is the exact comparison paper 03 was written to
answer.

## 4. Counted read

Run this yourself to reproduce the numbers. The stems whose counts decide rows are printed for every artifact,
including Dcode's own arXiv records, so the difference between the two kinds of text is visible.

```sh
curl -sL https://dcode.ai/     -o dcode-home.html
curl -sL https://dcode.ai/docs -o dcode-docs.html
for f in dcode-home.html dcode-docs.html; do
  printf '%s  %s bytes  %s lines\n' "$f" "$(wc -c < "$f")" "$(wc -l < "$f")"
  for t in "Large Brain Model" LBM "foundation model" universal substrate \
           oscillat thermodynam dissipat entropy kuramoto coheren phase-lock \
           lattice boltzmann resonan sentien conscious mirror; do
    hits=$(grep -o -- "$t" "$f" | wc -l)
    lines=$(grep -c -- "$t" "$f")
    printf '  %-18s hits=%-4s lines=%s\n' "$t" "$hits" "$lines"
  done
done
```

| Stem | `home` hits | `docs` hits | arXiv 2502.17873 | arXiv 2511.18571 |
|---|---|---|---|---|
| "Large Brain Model" | 8 | 10 | 0 | 0 |
| `LBM` | 9 | 29 | 0 | 0 |
| "foundation model" | 4 | 21 | 0 | 0 |
| `universal` | 0 | 2 | 0 | 0 |
| `substrate` | 0 | 1 | 0 | 0 |
| `oscillat` | 0 | 0 | 0 | 0 |
| `thermodynam` | 0 | 0 | 0 | 0 |
| `dissipat` | 0 | 0 | 0 | 0 |
| `entropy` | 0 | 0 | 0 | 0 |
| `kuramoto` | 0 | 0 | 0 | 0 |
| `coheren` | 0 | 0 | 0 | 0 |
| `phase-lock` | 0 | 0 | 0 | 0 |
| `lattice` | 0 | 0 | 0 | 0 |
| `boltzmann` | 0 | 0 | 0 | 0 |
| `resonan` | 0 | 0 | 0 | 0 |
| `sentien` | 0 | 0 | 0 | 0 |
| `conscious` | 0 | 0 | 0 | 0 |
| `mirror` | 0 | 0 | 0 | 0 |

`hits` counts occurrences and `lines` counts lines containing at least one; the two differ for `LBM` on the
docs page (29 occurrences across 26 lines) and for "foundation model" (21 across 17). The single `substrate`
hit is `docs:572`: "The 4,000+ institution network is already the de facto standard substrate". It refers to a
distribution channel. Nothing in either page uses the word in the physics sense.

The mechanism column is the finding. Across 220 kilobytes of marketing HTML the vocabulary of a physical
substrate — oscillatory coupling, dissipation, entropy, coherence, resonance — appears 0 times, and it appears
0 times in Dcode's own two arXiv records. This is not a criticism of the papers, whose subject is compute
complexity for long-sequence EEG. It records what the label sits on: a product name attached to a
sequence model, with no physical claim being made underneath it.

## 5. Where this differs from the other decoders graded here

Three things set Dcode's case apart from LaBraM and the clinical users in [C-02](C-02-eeg-foundation-models.md)
and [C-03](C-03-clinical-and-commercial-users.md), and each one changes a recommendation rather than a verdict.

First, it sells the term. `LBM` is a product name with a defined glossary entry (`docs:640`) and an API
surface, so the term is doing commercial work and cannot be separated from a price.

Second, it also uses *universal* for the same system: "the industry's first universal EEG foundation model"
(`docs:337`), and again at `docs:632`, "making the universal foundation model accessible to developers and
researchers globally". The word appears 0 times on the homepage and 2 times in the docs, both in prose about
market reach. [The Universal Brain Model repository](https://github.com/aevov/universal-brain-model) grades the
same word against the same conditions for a different party, and the argument there applies here without
modification: universality in this framework is a property of a substrate and of a deployment ladder, not of a
corpus or an addressable market.

Third, the size gap is the largest in this folder. Dcode's model runs at 1–14M parameters (`home:660`); the
170B rung names a node count of 1.7×10¹¹, five orders of magnitude above a 14M-parameter network's weight
count, and it is a different quantity in the first place. [UBM paper 01 §7](https://github.com/aevov/universal-brain-model/blob/main/papers/01-the-name-graded.md)
makes the same point about corpus hours versus node count: they are different axes and neither converts into
the other.

## 6. Wave placement under the Neuronance ladder

The ladder is published in the Neuronance README (`README.md:236-244`, with the classification rule at
`:516` and the per-wave ceilings at `:518-522`) and as `wave_ladder.csv` in
[the instruments dataset](https://huggingface.co/datasets/wpwakanda/neuronance-evaluation-instruments). Its
formal criterion is the Kuramoto order parameter `R`, computed over oscillator phases of a machine-level
coherence variable (`README.md:246-252`).

| Read | Value | Basis |
|---|---|---|
| Cloud component | "Cloud EEGX transformer (~14M parameters)" (`docs:443`) | Named by the ladder: Wave 2 is "Generative AI (Transformers)" with `R < 0.4` (`README.md:239`) |
| On-device component | "On-device Mamba-2 U-Net (1–4M parameters) — A lightweight state-space architecture" (`docs:442`) | Not named by the ladder; see the note below |
| `R` published for either | None | `coheren`, `oscillat`, `kuramoto`, `phase-lock` all 0 in both pages and both arXiv records (§4) |
| Wave 3 characteristic | Not met | Wave 3 is "Hybrid reasoning. Basic self-correction." (`README.md:240`); the described system is a learned regressor over an EEG window whose outputs are read by applications (`home:857`) |
| Wave certifiable from published measurements | Wave 1 | No run of RCB, MTI or APB is published for the LBM or Emotiv-FM, so under `README.md:516` no instrument dimension is met |
| Ceiling while no coupling variable exists | Strictly below Wave 3 | Waves 3 through 7 each require `R ≥ 0.4`, and `R` is defined only where a coherence variable exists |

The placement is Wave 2 by architecture class and Wave 1 by published evidence; both are under Wave 3. A run of
the three instruments could move the certifiable placement, and it cannot reach Wave 3 by measurement alone,
because the wave it would have to enter is defined by a dynamical quantity the published description does not
contain.

One gap in the taxonomy should be named rather than papered over. The ladder's Wave 2 is labelled for
transformers, and `README.md:226` bounds `R` for "any Wave 2 system" by an argument about softmax attention. A
Mamba-2 state-space model has no softmax attention, so that sentence does not reach it on its own terms. The
placement above therefore rests on the criterion and not on the label: no machine-level coherence variable is
described for either Dcode component, so there is no phase set to average and no `R` to report, which is the
same condition that puts a transformer below the Wave 3 threshold for a different reason. The estate's ladder
should state a Wave 2 criterion that covers state-space and recurrent architectures explicitly; until it does,
this row is argued from `:516` and the `R` definition rather than from `:226`.

## 7. What would move a row

| Dcode publishes | Row that changes |
|---|---|
| A state update equation containing a coupling term and a named coherence variable with units | Q2, D-2 |
| A dissipation or entropy-production term in that update, not in a deployment section | Q3, D-3, D-4 |
| A statement that a band (say 8–12 Hz) drives an integration step rather than being an input feature | Q4, SEC-3 |
| A mirror-ratio observable with a measured value, or a `Z_M = 0` read with a Chern number | SEC-1, SEC-2 |
| A run of the three Neuronance instruments with constants, model id, seed and per-item scores | The behavioural layer, per [UBM paper 02 §5](https://github.com/aevov/universal-brain-model/blob/main/papers/02-the-neuronance-gate.md) |

Nothing here asks Dcode to change its product. The `1–14M` on-device design is a genuine engineering
constraint and the linear-complexity result is the reason it holds. What is being asked is that a substrate
word carry either a substrate claim or a different name.

## 8. What this dossier does not say

- It does not say the model is inaccurate, and it takes no position on the "41× the most-cited EEG foundation
  model" or "outperforms every published EEG foundation model" claims at `docs:329` and `docs:334`. Those are
  capability claims about a benchmark; this folder grades descriptions.
- It does not say Dcode knew of this estate's definition. No access, no influence, and no intent is asserted.
- It does not say the corpus is unimpressive. 505,000+ hours across 150,000+ subjects in 156 countries, with
  314,000+ hours proprietary, is a larger non-invasive collection than anything cited elsewhere in this
  folder, and it is the estate's own strongest argument for why the substrate question needs to be asked.
- It does not read the internals. The verdicts come from two pages and two abstracts, not from a device.
- It does not treat "universal" at `docs:337` as a sentience claim. The sentence is about market reach and is
  graded only against the word.
