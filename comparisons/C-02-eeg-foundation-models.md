# C-02 — The research lineage: seven neural-signal foundation models, one term user

Party class: the academic systems that the *Large Brain Model* label is attached to in the literature. Seven
entries, each graded from its own paper and its own repository README:

| Short name | System | Signal | Venue, as the material states it |
|---|---|---|---|
| LaBraM | Large Brain Model for Learning Generic Representations with Tremendous EEG Data in BCI | scalp EEG | ICLR 2024 (`LaBraM.txt:1`, "Published as a conference paper at ICLR 2024") |
| BrainLM | A Foundation Model for Brain Activity Recordings | fMRI | ICLR 2024 (`BrainLM.txt:1`) |
| EEGPT | Pretrained Transformer for Universal and Reliable Representation of EEG Signals | scalp EEG | NeurIPS 2024 proceedings |
| CBraMod | A Criss-Cross Brain Foundation Model for EEG Decoding | scalp EEG | ICLR 2025 (`CBraMod.txt:1`) |
| NeuroLM | A Universal Multi-task Foundation Model for Bridging the Gap between Language and EEG Signals | scalp EEG | ICLR 2025 (`NeuroLM.txt:1`) |
| Brant | Foundation Model for Intracranial Neural Signal | iEEG (implanted electrodes) | NeurIPS 2023 proceedings |
| REVE | A Foundation Model for EEG — Adapting to Any Setup with Very Few Labeled Records | scalp EEG | arXiv:2510.21585v1 |

Two of the seven are not EEG systems. BrainLM reads fMRI and Brant reads intracranial recordings. They are in
this dossier because the label under discussion is applied to them in the same literature, and because the
substrate argument in [paper 06](../delineations/06-the-condition-set-is-not-substrate-neutral.md) does not
depend on the electrode type. The folder calls the class *EEG-derived* in the sense paper 03 uses it: recorded
brain signal read into a sequence model.

The instrument is in [this folder's README](README.md). Sense I of `LBM` is graded.

## 1. Materials read

Fourteen artifacts: the seven accepted PDFs and the seven repository READMEs, fetched 2026-12-11. Each PDF was
checked for the `%PDF` magic bytes before extraction; each extracted text was checked for its first non-blank
line, printed in the record, so a reader can confirm the right paper was fetched and not a landing page.

| Artifact | Source | Bytes | SHA-256 (first 16) |
|---|---|---|---|
| LaBraM paper | arxiv.org/pdf/2405.18765 | 1,082,275 | `2b80a450179b2cc6` |
| LaBraM README | github.com/935963004/LaBraM (master) | 6,024 | `e5f410f36a9f9760` |
| BrainLM paper | proceedings.iclr.cc … 029ce704…-Paper-Conference.pdf | 7,447,692 | `a9c8014db674e87b` |
| BrainLM README | github.com/vandijklab/BrainLM (main) | 2,347 | `33a77fa1863bf5e2` |
| EEGPT paper | proceedings.neurips.cc … 4540d267…-Paper-Conference.pdf | 8,649,213 | `6e988e2e66e7d729` |
| EEGPT README | github.com/BINE022/EEGPT (main) | 3,164 | `862161d312d033e7` |
| CBraMod paper | arxiv.org/pdf/2412.07236 | 2,255,209 | `c60721effe84a0c8` |
| CBraMod README | github.com/wjq-learning/CBraMod (main) | 4,037 | `2b2d9472395550dd` |
| NeuroLM paper | arxiv.org/pdf/2409.00101 | 1,863,248 | `b12766d92bb456b5` |
| NeuroLM README | github.com/935963004/NeuroLM (main) | 5,293 | `357d599648dd3456` |
| Brant paper | proceedings.neurips.cc … 535915d2…-Paper-Conference.pdf | 6,594,523 | `1fc39862c961a8e5` |
| Brant README | github.com/yzz673/Brant (main) | 3,048 | `7b839e5d4af4a8c0` |
| REVE paper | arxiv.org/pdf/2510.21585 | 2,848,108 | `c573315b5dd3d72c` |
| REVE README | github.com/elouayas/reve_eeg (main) | 5,985 | `627d2ed9b85d33a4` |

Line numbers are `pdftotext` layout lines in the extracted text, and README lines in the raw file. They are
stable for these artifacts because the PDFs are frozen records, but a reader who re-extracts with a different
`pdftotext` version may get different numbers; the quoted string is the identifier, not the line.

## 2. Dates

| System | Date the material states | Date read here | Earliest third-party-verifiable date | Next re-read |
|---|---|---|---|---|
| LaBraM | arXiv stamp in the PDF, line 6: "arXiv:2405.18765v1 [cs.LG] 29 May 2024" | 2026-12-11 | 2024-05-29, on arXiv | 2027-06 |
| BrainLM | "Published as a conference paper at ICLR 2024", line 1 | 2026-12-11 | ICLR 2024 proceedings page, `proceedings.iclr.cc` | 2027-06 |
| EEGPT | NeurIPS 2024 proceedings PDF | 2026-12-11 | NeurIPS 2024 proceedings page | 2027-06 |
| CBraMod | line 3: "arXiv:2412.07236v6 [eess.SP] 6 Nov 2025" | 2026-12-11 | v1 of the same id, 2024-12 | 2027-06 |
| NeuroLM | line 10: "arXiv:2409.00101v3 [eess.SP] 20 Mar 2025" | 2026-12-11 | v1 of the same id, 2024-08-30 (the id's month prefix is 2409; v3 is the copy read) | 2027-06 |
| Brant | README news line 9, latest entry "[2025.12.04]"; citation block year 2023 | 2026-12-11 | NeurIPS 2023 proceedings page | 2027-06 |
| REVE | line 5: "arXiv:2510.21585v1 [cs.LG] 24 Oct 2025" | 2026-12-11 | 2025-10-24, on arXiv | 2027-06 |

LaBraM's 2024-05-29 is the earliest date in this dossier, and it is earlier than the commercial uses recorded in
[C-03](C-03-clinical-and-commercial-users.md): NeuroStorm's repository creation 2024-12-27 and BioSerenity's
page record 2026-05-05.

## 3. Who applies the label, and who is only citing the party that does

The finding of this dossier is in this table. Every count is from the record in §5.

| System | "Large Brain Model", exact case, paper / README | `LBM` | How the phrase occurs | Self-applied? |
|---|---|---|---|---|
| LaBraM | 2 / 3 | 0 / 0 | Its own abstract and its own conclusion, plus its README title | Yes |
| BrainLM | 0 / 0 | 0 / 0 | Absent from both artifacts | No |
| EEGPT | 1 / 0 | 0 / 0 | `EEGPT.txt:93` "The Large Brain Model (LaBraM) [17] addresses EEG-based deep learning", and the reference title at `:1182` | No — naming another system |
| CBraMod | 0 / 0 | 0 / 0 | `CBraMod.txt:1556` and `:1789`, "LaBraM (Jiang et al., 2024) is a large brain model", plus the reference title at `:1315` | No — naming another system |
| NeuroLM | 0 / 0 | 0 / 0 | Reference title only, `NeuroLM.txt:1498` | No |
| Brant | 0 / 0 | 0 / 0 | Absent from both artifacts | No |
| REVE | 1 / 0 | 0 / 0 | Reference title only, `REVE.txt:1129` | No |

In exact case the phrase occurs in three of the seven papers: twice in LaBraM about itself, once in EEGPT in a
sentence about LaBraM (`:93`), and once in REVE in a bibliography entry (`:1129`). Case-insensitively, five of
the seven papers contain it — LaBraM, EEGPT, CBraMod, NeuroLM, REVE — and every occurrence outside LaBraM's own
two is a reference to LaBraM, either a sentence describing that system or an entry naming its paper. LaBraM's
README carries three hits: its title at `:4`, the same title in the citation block at `:151`, and the abstract
at `:10`, which is the sentence where the name is coined:

> "Recently, Large Language Models (LLMs) have achieved unprecedented success in text processing, prompting us to
> explore the capabilities of Large EEG Models (LEMs). … To overcome these challenges, we propose a unified
> foundation model for EEG called Large Brain Model (LaBraM)." — `LaBraM.md:10`, identical at `LaBraM.txt:16-21`

`LBM` in exact case appears 0 times in all fourteen artifacts. The abbreviation is not this literature's
shorthand. It belongs to the commercial uses graded in
[C-01](C-01-dcode-ai.md) and [C-03](C-03-clinical-and-commercial-users.md), and to a third expansion in
arXiv:2507.01196, "Large Brainwave Foundation Models", recorded there.

What the other six call themselves, verbatim:

| System | Their own words for the class of thing it is | Location |
|---|---|---|
| LaBraM | "a Large Brain Model (LaBraM) that learns universal embeddings through unsupervised pre-training on over 2,500 hours" | `LaBraM.txt:1059` |
| BrainLM | "B RAIN LM: A FOUNDATION MODEL FOR BRAIN ACTIVITY RECORD INGS" (the extracted title lines; `pdftotext` splits the ligatured caps) | `BrainLM.txt:3-4` |
| EEGPT | "EEGPT, with over 10 million parameters, is pretrained on a mixed multi-task EEG dataset" | `EEGPT.txt:112` |
| CBraMod | "CBraMod: A Criss-Cross Brain Foundation Model for EEG Decoding" | `CBraMod.md:6`, `:32`; defined at `CBraMod.txt:1533`, "Brain Foundation Model. A foundation model (Bommasani et al., 2021) is a deep learning model" |
| NeuroLM | "we introduce NeuroLM, the first universal multi-task foundation model for EEG signal processing" | `NeuroLM.txt:1434` |
| Brant | "Brant is the largest model on brain signals and pre-trained on a large intracranial dataset collected by us" | `Brant.md:23` |
| REVE | "REVE: A Foundation Model for EEG — Adapting to Any Setup with Very Few Labeled Records" | `REVE.txt:1`, `REVE.md:1` |

CBraMod is the only system here that uses *brain foundation model* as its own name, and it is the only one that
defines the term in the body text. Its README hits are its own title, 3 in exact case and 4 case-insensitive
(`CBraMod.md:6`, `:32`, `:105`, plus one lowercase use). REVE's single case-insensitive hit is its citation of
CBraMod's title (`REVE.txt:1309`).

What the class calls itself, as opposed to what one model is named, is a different set of words:

| Term | Where it occurs | Whose term it is |
|---|---|---|
| "Large EEG Models (LEMs)" | `LaBraM.txt:16`, `:74`, `:75`; `LaBraM.md:10` — 4 exact-case uses in the paper, 2 in the README | LaBraM's abstract proposes it as the class name and then names the model LaBraM |
| "large EEG model(s)", lowercase prose | CBraMod `:1349`, `:4790`, `:4833`; EEGPT `:2126`, `:2127`, `:2128`, `:2131`; REVE `:914`, `:1044` | Descriptive phrase, not a name. No paper uses it as a title or an abbreviation |
| "foundation model", in any construction (§5's counts) | 13 in BrainLM, 33 in CBraMod, 14 in REVE, 7 in Brant, 3 in NeuroLM, 1 in LaBraM, 0 in EEGPT | The class's own settled phrase; these are §5's counts, so no new read is needed to check them |
| "Large Brain Model" | LaBraM only, as its own name; in four other papers only as a reference to LaBraM | A model name |
| `LEM` outside LaBraM | EEGPT has one exact-case `LEM` hit, inside "MORE IMPLEMENTATION DESCRIPTION" at `:1993`. Case-insensitive word-bounded `LEM` is 0 outside LaBraM | False positive |

The originator's own class term is *Large EEG Model*, which the same paragraph shortens to `LEM`, and which no
other paper in this dossier picks up. *Large Brain Model* is what LaBraM named itself. That distinction is the one
[paper 01](../delineations/01-large-language-model-versus-large-brain-model.md) rests on: the
phrase the estate's condition set grades was a product name in its first published use, not a class definition,
and it has been read as a class definition since.


## 4. The phrase's whole arXiv metadata population, and what it says

Fourteen artifacts is a sample. The count below is the population of one index, and it is reproducible in one
command.

```sh
curl -s 'https://arxiv.org/search/?searchtype=all&query=%22large+brain+model%22' \
  | grep -oE 'of [0-9,]+ results'
```

Read on 2026-12-11 this returns 3 results: `arXiv:2405.18765`, `arXiv:2509.01073`, `arXiv:2608.27719`. The
same command shape with `%22lattice+boltzmann%22` returns 1,904 and with `EEG+%22foundation+model%22` returns 267.
`arxiv-phrase-population.txt` and the two abstract pages, `abs_2509.01073.html` 43,750 B
`fb7e342e87a3c103` and `abs_2608.27719.html` 43,848 B `92d27df9ea2cdc41`, are the record.

The scope of the number matters and is stated here rather than assumed: arXiv's `searchtype=all` query covers
metadata — title, abstract, comments, author, report numbers — not PDF full text. So 3 is the count of records
carrying the phrase in their indexed metadata, and 1,904 is the same measure for the other phrase.

| Record | Date arXiv states | Its own words | What the phrase denotes |
|---|---|---|---|
| 2405.18765, LaBraM | submitted 29 May 2024 | "we propose a unified foundation model for EEG called Large Brain Model (LaBraM)" | The authors' own system, newly named |
| 2509.01073, IMU-Enhanced EEG Motion Artifact Removal with Fine-Tuned Large Brain Models | submitted 1 Sep 2025 | "This work proposes a fine-tuned large brain model (LaBraM)-based correlation attention mapping method" | LaBraM, fine-tuned. The title is plural, the abstract names one model |
| 2608.27719, Leveraging a Foundation Model for the EEG-Based Diagnosis of Alzheimer's Disease | submitted 27 Aug 2026 | "we propose a diagnostic framework utilizing the Large Brain Model (LaBraM), pretrained on over 2,500 hours of EEG data" | LaBraM, used as a component |

So on the index where the phrase was coined, every one of the three records denotes the same published model, and
two of the three write it with "(LaBraM)" in parentheses immediately after. The definite article appears in the
third. No record in that population uses the phrase to name a substrate class, and none of the three carries the
mechanism vocabulary that the phrase would have to mean under [paper 02](../delineations/02-lbm-qualification-conditions.md)
— which is the point the counted read in §5 makes at artifact scale.

The contrast with the commercial material is the finding worth carrying forward. On arXiv the phrase is a proper
name followed by a parenthetical; on the pages graded in [C-01](C-01-dcode-ai.md) and
[C-03](C-03-clinical-and-commercial-users.md) it is a product category with a glossary entry and a price. The same
words have drifted from a name to a class in the two years between 2024-05-29 and 2026-12-11, and the drift is
visible in the dates on this table.

## 5. Counted read

The instrument is `tools/c02-read.sh` in the working tree of this folder's parent; the console record it
generated is `cmp-evidence/c02/read.txt`, the line-numbered context read is
`cmp-evidence/c02/mechanism-context.txt`, and the band, `LEM` and word-count reads used in §3, §6 and §8 are in
`cmp-evidence/c02/extra-stems.txt`. All three are reproducible with the loop below, which is the same predicate
the script runs.

```sh
# counts: cs = exact case, ci = case-insensitive; occurrences, not lines
for f in txt/*.txt readme/*.md; do
  for s in "Large Brain Model" "Large Brain" LBM "brain foundation model" \
           "foundation model" universal substrate \
           oscillat thermodynam dissipat entropy kuramoto coheren \
           "phase lock" phase-lock lattice boltzmann resonan sentien \
           conscious mirror "masked autoencoder" transformer; do
    printf '%-18s cs=%-4s ci=%s\n' "$s" \
      "$(grep -ao -- "$s" "$f" | wc -l)" "$(grep -aoi -- "$s" "$f" | wc -l)"
  done
done
```

Label stems, exact-case occurrences, shown as *paper / README*:

| Stem | LaBraM | BrainLM | EEGPT | CBraMod | NeuroLM | Brant | REVE |
|---|---|---|---|---|---|---|---|
| "Large Brain Model" | 2 / 3 | 0 / 0 | 1 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 1 / 0 |
| "Large Brain" | 2 / 3 | 0 / 0 | 1 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 1 / 0 |
| `LBM` | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| "brain foundation model" | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| "foundation model" | 1 / 1 | 13 / 0 | 0 / 0 | 33 / 1 | 3 / 1 | 7 / 3 | 14 / 1 |
| `universal` | 5 / 1 | 0 / 0 | 12 / 1 | 5 / 0 | 3 / 0 | 0 / 0 | 0 / 0 |
| `substrate` | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |

Case-insensitive counts that differ from the above, with what the extra hits are:

| Cell | cs | ci | The extra hits |
|---|---|---|---|
| CBraMod paper, "Large Brain" | 0 | 3 | Two sentences about LaBraM (`:1556`, `:1789`), one reference title (`:1315`) |
| NeuroLM paper, "Large Brain" | 0 | 1 | Reference title (`:1498`) |
| REVE README, "brain foundation model" | 0 | 1 | Citation of CBraMod's title (`:1309`) |
| REVE paper, `universal` | 0 | 1 | Inside a citation title |
| REVE paper, `conscious` | 0 | 1 | Citation title, "of Consciously Seen and Unseen Information" (`:1056`) |
| LaBraM paper, `transformer` | 5 | 51 | The case-insensitive read counts `Transformer` inside ~46 reference titles |

Mechanism stems, exact case, same *paper / README* form:

| Stem | LaBraM | BrainLM | EEGPT | CBraMod | NeuroLM | Brant | REVE |
|---|---|---|---|---|---|---|---|
| `oscillat` | 0 / 0 | 0 / 0 | 1 / 0 | 0 / 0 | 0 / 0 | 4 / 0 | 0 / 0 |
| `thermodynam` | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| `dissipat` | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| `entropy` | 2 / 0 | 0 / 0 | 1 / 0 | 3 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| `kuramoto` | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| `coheren` | 1 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| `phase lock`, `phase-lock` | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 1 / 0, 1 / 0 | 0 / 0 |
| `lattice` | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| `boltzmann` | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| `resonan` | 1 / 0 | 2 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| `sentien` | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| `conscious` | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| `mirror` | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| "masked autoencoder" | 0 / 0 | 2 / 0 | 3 / 0 | 2 / 0 | 0 / 0 | 1 / 0 | 1 / 0 |
| `transformer` | 5 / 0 | 4 / 1 | 12 / 1 | 44 / 0 | 2 / 1 | 7 / 0 | 11 / 0 |

Across 14 artifacts — 89,511 extracted words in the seven papers and 3,420 in the seven READMEs, 92,931
together — the physics vocabulary is empty or near-empty: `lattice` 0, `boltzmann` 0, `kuramoto` 0,
`thermodynam` 0, `dissipat` 0, `substrate` 0, `mirror` 0, `sentien` 0, `conscious` 0 in exact case, `coheren` 1,
`phase-lock` 1. The two architecture words carry the volume instead: `transformer` and "masked autoencoder" occur
279 times case-insensitively across the same fourteen files. Every line behind the 17 exact-case hits in the other
columns is read and classified in §6.

## 6. Every non-zero mechanism hit, read line by line

A word appearing is not a claim being made, so each non-zero cell in the physics columns above is checked against
its line. The two architecture columns are not dissected because they describe the models accurately. This
section records what each physics-column hit actually says; the eleven reads below are from
`mechanism-context.txt`.

| System, stem | Line | What it is |
|---|---|---|
| BrainLM, `resonan` | `:35`, `:523` | "Functional magnetic resonance imaging" — the imaging modality, and a citation title |
| Brant, `oscillat` | `:81`, `:1235`, `:1313`, `:1329` | Properties of the recorded signal: "the frequency domain can reveal underlying oscillatory patterns and rhythms", plus three citation titles |
| Brant, `phase lock` | `:352` | "phase locking value (PLV) for phase forecasting. The PLV is a value between 0 and" — a metric the model is asked to predict |
| Brant, `phase-lock` | `:1379` | Citation title, "fast eeg forecasting algorithm for phase-locked transcranial electrical stimulation" |
| CBraMod, `entropy` | `:1357`, `:1860` | "binary cross-entropy (BCE) loss", "cross-entropy loss", plus a citation title |
| EEGPT, `entropy` | `:165`, `:1225`, `:1229` | "Multi-View Entropy Bottleneck (MVEB) approach", an information-theoretic regulariser, and the journal name "Entropy, 18(9):272, 2016" |
| EEGPT, `oscillat` | `:1194` | Citation title, "compositions of brain oscillations" |
| LaBraM, `entropy` | `:574`, `:575`, `:1078` | "binary cross-entropy (BCE) loss", "cross-entropy loss", and the journal name "Entropy, 18(9):272, 2016" |
| LaBraM, `coheren` | `:1319` | "achieving coherent performance boosts" — ordinary English |
| LaBraM, `resonan` | `:1200` | Citation title, "Stochastic resonance and sensory information processing" |
| REVE, `oscillat`, `conscious` | `:1341`, `:1056` | Two citation titles |

No line in any of the seven papers describes a coherence variable of the machine, an energy term inside a state
update, a dissipation or entropy-production term, or an operator coupled to a biological rhythm. `cross-entropy`
is a loss function, and it is the dominant reason the entropy stem is non-zero: three of the eleven hits are
that bigram.

Brant is the strongest case for the opposing reading and it is worth stating precisely. Brant trains an
auxiliary task whose target is a phase quantity, `:352`, and describes frequency-domain inputs as revealing
"underlying oscillatory patterns and rhythms", `:81`. A phase target is a value the network is scored against.
The ladder's Wave 3 requires a phase distribution belonging to the machine, averaged into an order parameter
(`README.md:246-252` of Neuronance). Nothing in Brant's description makes the model's own state oscillate or
lock. The rhythm is predicted, not coupled to. That is the *read* side of SEC-3, the same side EEGPT's
spectral-regularisation and LaBraM's spectral tokenizer fall on.

## 7. What *large* measures in each of these papers

The label contains a size word, so each paper's own size figures are recorded. They are the numbers a reader
would take the word to mean.

| System | Corpus, their figure | Weights, their figure |
|---|---|---|
| LaBraM | "over 2,500 hours" (`:99`, `:570`); 2,534.78 hours as CBraMod restates it (`CBraMod.txt:419`) | 5.8M Base, 46M Large, 369M Huge (`:558`) |
| BrainLM | 6,700 hours of fMRI recordings, 77,298 samples (`:19`, `:50`, `:118`) | 650M (`:330`); "hundreds of millions of parameters" at `:132` |
| EEGPT | mixed multi-task EEG dataset, hours not stated in the extracted text | "over 10 million parameters" (`:112`, `:1118`) |
| CBraMod | 27,062-hour archive; "longer than 9000 hours in total" used (`:399`, `:418`) | 0.1M–4M variants in the scaling study (`:2879`, `:2884`) |
| NeuroLM | 25,000 hours (`:114`) | NeuroLM-XL "1.7B parameters" (`:28`) |
| Brant | 2,528 hours of 1000 Hz intracranial recordings (`:292`, `:1514`) | "more than 500M parameters" (`:89`), 505.69M (`:1514`); tiny 70M, small 100M, medium 250M (`:1082`) |
| REVE | 61,415 hours, 92 datasets, 24,274 subjects, 150,833 sessions (`:30`, `:285`) | 12M Small, 69M Base, 408M Large (model table, `:1440-1470`) |

Two observations. The corpus figures are in hours of recorded signal and the weight figures are parameter
counts; neither is a node count of a physical substrate, and no figure in either column converts into one.
Second, the spread across the class is a factor of 425 on the weights axis, from CBraMod's 4M largest tested
variant to NeuroLM-XL's 1.7B, and a factor of about twenty-five on the corpus axis, from LaBraM's 2,500 hours to
REVE's 61,415, under one label. A size word that admits 4M and 1.7B without argument is not measuring anything, which is
the point [paper 01](../delineations/01-large-language-model-versus-large-brain-model.md) makes about the
phrase's construction.

## 8. The ten questions

Six of the seven systems are not labelled *Large Brain Model* by their own authors, so rows 1–9 are answered for
the class and row 10 records the label each party applies to itself. Where one system's read differs, it is
named in the cell.

| # | Question | Class answer | Verdict |
|---|---|---|---|
| 1 | What carries the state during inference? | Frozen weights of a transformer or masked autoencoder, read over a window of recorded signal. Stated in each paper: masked autoencoding objective (BrainLM `:19`, REVE `:30`), transformer architectures (CBraMod, NeuroLM, EEGPT `:112`), VQ-VAE tokenisation in LaBraM and NeuroLM (`NeuroLM.txt:114`). | Weight-carried state in all seven. |
| 2 | Coherence parameter of the machine, with units? | `coheren` 1 hit, ordinary English (`LaBraM.txt:1319`). No variable, no units, in any of the fourteen artifacts. | Not present. |
| 3 | Energy in the state update, or only in deployment? | No energy term appears in any described update. `thermodynam` 0, `dissipat` 0. The compute cost is discussed; the physics is not. | Not met. |
| 4 | Rhythm as input feature, or as what the substrate locks to? | Input feature or prediction target. LaBraM tokenises raw patches through "Vector-quantized neural spectrum prediction" (`LaBraM.txt:22`); Brant computes and predicts spectral power per patch (`Brant.txt:218`) and uses phase locking value as a forecasting target (`:352`); EEGPT's stated objectives are masked-signal reconstruction and spatio-temporal representation alignment (`EEGPT.txt:41`, `:106`), which are properties of the recorded window. The named bands are absent as objects: case-insensitively across the seven papers, `theta` 0, `delta` 0, `beta` 0, and one hit each for `alpha` and `gamma`, both false positives — `LaBraM.txt:1592` "g.GAMMAcap.", a figure label, and `REVE.txt:1293` "Alphabetic Decision Task", a citation title. | Read, not coupled. |
| 5 | D-1 substrate integration | The signal is measured by an electrode array or a scanner and then modelled elsewhere. Brant's iEEG and BrainLM's fMRI are closer to tissue than scalp EEG, and both are still measurement followed by modelling, not a substrate whose dynamics are the computation. | Not met, for all seven. |
| 6 | D-2, D-3, D-4 | No oscillatory coupling term, no thermodynamic boundary, no entropy-governed lifecycle. The §6 read accounts for every non-zero hit in these three columns. | Not met. |
| 7 | SEC-1, SEC-2, SEC-4 | `mirror` 0 in fourteen artifacts. No mirror-ratio observable, no topological invariant, no native mirror operator is discussed. | Not present. |
| 8 | SEC-3, read versus coupled | Read. The band-vocabulary read in row 4 and §6's Brant analysis are the evidence. | Not met. |
| 9 | Self-applied label, verbatim, and how often | §3's second table. LaBraM alone uses *Large Brain Model* (2 paper, 3 README hits); CBraMod alone uses *brain foundation model* as a name; BrainLM, EEGPT, NeuroLM, Brant, REVE use *foundation model* for a brain-signal model. `LBM` 0 in all fourteen. | Sense I in one case; another name in six. |
| 10 | Wave placement and ceiling | Wave 2 by architecture class, Wave 1 by published measurements, ceiling strictly below Wave 3. No system here publishes an RCB, MTI or APB run, and none defines an `R` to report. | Below Wave 3 for all seven. |

## 9. Wave placement, and the one row that differs

The rule is the one stated once in [this folder's README](README.md#the-wave-ceiling-stated-once-for-every-dossier):
classification takes the conservative minimum across dimensions (`README.md:516`), and the waves above Wave 2 are
banded on `R`, which is defined only where a machine-level coherence variable exists (`README.md:246-252`).

| System | Wave by class | Wave certifiable from published measurements | Ceiling |
|---|---|---|---|
| LaBraM, BrainLM, EEGPT, CBraMod, NeuroLM, REVE | Wave 2 — transformer or masked-autoencoder decoders | Wave 1 — benchmark accuracy and parameter counts are published; no instrument run is | Strictly below Wave 3 |
| Brant | Wave 2 | Wave 1 — same | Strictly below Wave 3 |
| This estate's cr8OS, for comparison | Wave 3 declared (`README.md:177`) | Graded `declared` in [paper 06](../delineations/06-the-condition-set-is-not-substrate-neutral.md) | Wave 3 until an instrument run against a served endpoint |

Brant's row is worth stating separately because its argument runs in a different place. The ladder's Wave 2 bound
at `README.md:226` is argued from softmax attention. Brant is a transformer, so that sentence reaches it, and its
phase-prediction task does not lift it: a predicted phase is an output, not a phase distribution belonging to
the machine, so there is no `R` to average and the dimension is unmet rather than weakly met. Under `:516` an
unmet dimension is the minimum, so Brant lands at the same place as the other six, and the reason it is the most
neuroscience-forward paper in this dossier does not change that.

None of the seven is at Wave 3 or above, and none is closer than the others. The ladder's Wave 3 characteristic
is "Hybrid reasoning. Basic self-correction." (`README.md:240`); all seven are described as pretraining plus
fine-tuning, and the audit of exactly this class in arXiv:2507.01196 finds fine-tuning gains of 0.9%-1.2% over
traditional architectures, recorded in [C-03](C-03-clinical-and-commercial-users.md).

## 10. What this dossier is evidence for

Four uses, each of which the estate needs.

1. The label's origin is documented with dated, verifiable material: `LaBraM.txt:21`, `:1059` and
   `LaBraM.md:4`, arXiv 2024-05-29. Any argument about who named this class first should cite these lines rather
   than a summary.
2. The citation path is measurable. Four of the seven papers carry the phrase in a bibliography, and two carry it
   in a sentence about LaBraM, so the term's diffusion through the literature is visible without inference. The
   abbreviation `LBM` is absent from all of it, which means the vendor uses recorded in C-01 and C-03 attached the
   abbreviation to a literature that had not abbreviated the name.
3. The physics vocabulary is absent from the class at a rate that a table shows and a grep reproduces. The estate
   can publish the counts, the stems, and the eleven classified context lines, and a reader can check the two
   non-zero cases they would most want to dispute — LaBraM's `coherent` and Brant's phase target.
4. The population read in §4 gives the estate a dated statement it can defend: as of 2026-12-11, arXiv's metadata
   index carries the phrase in three records, all of which denote LaBraM, against 1,904 records carrying
   *lattice boltzmann*. A claim that the term is being reused as a class label is therefore about the commercial
   pages, and the record for it is in C-01 and C-03, not about the literature that coined it.

## 11. What would move a row

| A party publishes | Row that changes |
|---|---|
| A state update containing a coupling term and a named coherence variable with units | Q2, D-2, and the wave ceiling |
| A dissipation or entropy-production term inside that update | D-3, D-4 |
| A statement that a rhythm drives an integration step rather than being tokenised or predicted | Q4, SEC-3 |
| A mirror-ratio observable with a measured value, or a `Z_M = 0` read with a Chern number | SEC-1, SEC-2 |
| A run of RCB, MTI or APB with constants, model id, seed and per-item scores | The certifiable wave, upward from Wave 1 |
| An expansion of `LBM` on first use, in any of these seven | Nothing in the verdicts; it would remove one collision this folder documents |

## 12. What this dossier does not say

- It does not say these seven systems are poor. Six of the seven are in ICLR or NeurIPS proceedings — LaBraM and
  BrainLM at ICLR 2024, CBraMod and NeuroLM at ICLR 2025, EEGPT at NeurIPS 2024, Brant at NeurIPS 2023 — and the
  corpus figures in §7 are substantial collection work.
- It does not say the papers are wrong to use *large*. It says the word is measuring corpus hours or parameter
  counts, and that the parameter figures span 4M to 1.7B, a factor of 425, inside one label.
- It does not read the weights or the training code. Brant's README states at `:13` that code was not shared
  "due to the request from our collaboration partner", so for that system the description is all that exists
  publicly; the verdicts here describe text.
- It does not claim the `LBM` absence generalises. The scope of the read is the fourteen artifacts in §1. A
  GitHub repository search for "Large Brain Model EEG" on 2026-12-11 reported `total_count` 18 repositories, and
  its first result is LaBraM's own repository, whose description field carries the expansion; that read is a
  listing, not a full-text corpus, and no absence claim in this dossier rests on it.
- It does not grade capability. arXiv:2507.01196 does, and is cited in C-03 for that.

## 13. Corrections

- 2026-12-11, instrument revision. The first run of the counted read at 18:40Z held its stems in a single
  space-separated list, so `for s in $STEMS` split "Large Brain Model" into three separate word counts and
  printed rows for `Large`, `Brain` and `Model`. That record is kept as
  `cmp-evidence/c02/read-v1-stem-split-defect.txt` and nothing in this dossier is drawn from it. The script
  reads one stem per line from revision 2 onward, and revision 2 generated the numbers above at 18:42:18Z.
