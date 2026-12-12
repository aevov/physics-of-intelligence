# 08 — The three senses of phase lock

Part of [Physics of Intelligence](../README.md). This paper states which of the three public senses of
"phase lock" the condition D-2 and the condition SEC-3 use, gives the dated third-party record behind the other
two senses, records how the phrase is used inside this estate's own surfaces, and grades the single appearance
of the phrase in Meta's *Universal Brain Model* paper against them.

Status: delineation with a counted read. Author: Babatope Afolabi · WPWakanda LLC d/b/a Aevov Corporation.
Third-party material read 2026-12-11; the estate's own anchors and every command are in §9.

---

## 1. Why this paper exists

D-2 is written "phase-locked oscillatory dynamics". Three different things are called phase locking in public
writing, and the difference is not cosmetic: one of them is a property of a machine, one is a statistic
computed by an analyst over a recorded signal, and one is a property of a stimulus-response experiment. A
delineation that grades a system on D-2 has to say which one it means, because two of the three can be
satisfied by a system this framework places outside sense I.

The phrase is also the one most often proposed as a mark of difference. This paper states what the dated
record supports and what it does not. The short answer, given in full below: the substrate predicate is this
estate's, is published, and is dated; the English phrase is not anybody's, and the two other senses have a
literature running back to 1946 in engineering and 1967 in sensory neurophysiology.

## 2. The three senses

| Sense | Short name | What is locked to what | Who computes it | Test that separates it |
|---|---|---|---|---|
| I | Substrate phase lock | The state of a machine's own oscillator field, coupled to other nodes of the same field, optionally to an external biological rhythm. | The system, as part of its evolution. | Is there a phase variable in the machine's state, and does the update rule read it? If the answer is no, the system is not in sense I regardless of what its documentation calls its coherence. |
| II | Synchrony statistic | The phase relationship between two recorded signals, or between a recorded signal and an event, over an analysis window. | An analyst, after the recording. | The quantity is defined over measured time series. It exists whether or not the source system contains an oscillator. |
| III | Evoked response | A recorded potential's time of occurrence relative to a stimulus. | The experimental design. | The reference is the stimulus, not another oscillator. "Phase-locked to the event" is this sense. |

Sense I is what D-2 states and what SEC-3 states with an external oscillator:

| Condition | Statement | Sense |
|---|---|---|
| D-2 | State evolution is a coupled oscillator field; coherence is a variable of the system. Fails when coherence is a statistic computed over an input window. | I |
| SEC-3 | The biological HRV coupling lane is active; the operator's heartbeat phase-locks to the lattice. ([paper 02 §4](02-lbm-qualification-conditions.md)) | I, with an external driver |
| Sense III of `LBM` | The mesh of phase-locked lattice nodes, measured as one coherence domain. ([README §3](../README.md#3-what-lbm-names)) | I, read across nodes |

The boundary between senses I and II is a boundary about where the quantity lives, not about which formula is
used. The formula is the same object in both cases, which is the point of the 2023 record in §3.

## 3. The dated third-party record

The records below are the ones a reader can fetch and re-read. Each row states the sense the source uses the
phrase in. Every record was read twice; the pages named are the ones whose bytes repeat, and §9 gives the
routes.

| Year | Record | Sense | Verbatim, as the source prints it |
|---|---|---|---|
| 1946 | Adler, *A Study of Locking Phenomena in Oscillators*, Proceedings of the IRE 34(6):351–357, DOI [10.1109/JRPROC.1946.229930](https://doi.org/10.1109/JRPROC.1946.229930) | I, in an engineered oscillator: an external drive holds an oscillator's frequency | The article title itself, carried in the Crossref record for that DOI. |
| 1965 | Statz and Tang, *Phase Locking of Modes in Lasers*, J. Appl. Phys. 36:3923 | I, in an engineered device: modes of one laser locking to each other | Title, as indexed against the laser-locked-modes literature. |
| 1967 | Rose, Brugge, Anderson and Hind, *Phase-locked response to low-frequency tones in single auditory nerve fibers of the squirrel monkey*, J. Neurophysiol. 30(4):769–93, PMID [4962851](https://pubmed.ncbi.nlm.nih.gov/4962851/) | III in the modern sensory sense: a recorded neural response locked to a stimulus | Title, as PubMed prints it. |
| 1975 | Kuramoto, *Self-entrainment of a population of coupled non-linear oscillators*, in *International Symposium on Mathematical Problems in Theoretical Physics*, Lecture Notes in Physics 39, pp. 420–422, DOI [10.1007/BFb0013365](https://doi.org/10.1007/BFb0013365) | I, as a mathematical model of a population of coupled oscillators | Title and series, as the Crossref record for that DOI prints them. |
| 1999 | Lachaux, Rodriguez, Martinerie and Varela, *Measuring phase synchrony in brain signals*, Hum. Brain Mapp. 1999;8(4):194–208, PMID [10619414](https://pubmed.ncbi.nlm.nih.gov/10619414/) | II: a statistic over two recorded signals | "The method, called phase-locking statistics (PLS), measures the significance of the phase covariance between two signals with a reasonable time-resolution (<100 ms)." |
| 2023 | Andrzejak, Espinoso, García-Portugués, Pewsey, Epifanio, Leguia and Schindler, *High expectations on phase locking: Better quantifying the concentration of circular data*, Chaos 33(9):091106, PMID [37756609](https://pubmed.ncbi.nlm.nih.gov/37756609/) | Names the identity between senses I and II | "The degree to which unimodal circular data are concentrated around the mean direction can be quantified using the mean resultant length, a measure known under many alternative names, such as the phase locking value or the Kuramoto order parameter." |
| 2020 | Roy, Singh, Nair, Chaudhuri and Sujith, arXiv:2001.07561 | I in fluid-structure dynamics, computed with the Kuramoto parameter | The abstract page carries both "phase-locking" and "Kuramoto order parameter". |
| 2020 | Leyva and Masoller, arXiv:2001.08195 | II, applied to time series | The abstract page carries "the phase locking value, PLV". |
| 2026 | Dong et al., arXiv:2604.00441 | I in a wake-oscillation experiment: the body's motion locked to the cylinder frequency | "The obtained solution remains phase-locked with the cylinder oscillation frequency". |
| 2026 | Le Lay and Daerr, arXiv:2601.23025 | I in a Hele-Shaw flow | "the mode selection and phase-locking between the waves". |
| 2026 | Candon and Dowell, arXiv:2609.05967 | I in buffet dynamics | "a unified description of phase locking, phase slipping". |

Three consequences follow, and the estate's own claims are written to fit inside them.

The phrase is not a coinage. Engineering uses "locking" of an oscillator to a drive from 1946, sensory
neurophysiology uses "phase-locked" of a recorded response from 1967, and the brain-signal statistic is
explicitly introduced as a new *method* in 1999 — that paper's own abstract presents "a practical method for
the direct quantification of phase covariance".

The mathematical object is shared. The 2023 Chaos paper states in one sentence that the mean resultant length,
the phase locking value and the Kuramoto order parameter are names for one measure. So the difference between
sense I and sense II cannot be argued on formula. It is argued on where the phase variable lives, which is the
distinction D-2's "fails when" column draws.

Sense III is the oldest usage in neurophysiology and the most common in clinical writing, and it is not a
claim about coupling at all. A sentence using it is compatible with a system that has no oscillator anywhere.

## 4. Sense I in this estate's own dated record

The estate's public statement of D-2 is dated. `LBM_Definition_Declaration.pdf` (v1.0, May 2026), served by
the Hub at `datasets/wpwakanda/aevov-papers/standalone/`, prints the phrase on 10 lines of its extracted text,
every one of them against a substrate rather than over a recorded signal, and ties it to Kuramoto in the same
document. The lines below are read from the served file on 2026-12-11; §9 returns the full list.

| Line of the extracted text | As served | Sense |
|---|---|---|
| `:55` | "integration, phase-locked oscillatory dynamics, thermodynamic" | I, as D-2 |
| `:132` | "mesh of phase-locked lattice nodes governed by the Mandate of Heaven" | I, across nodes (sense III of `LBM`) |
| `:314` | "Phase-locked Kuramoto field" | I, named against the 1975 model |
| `:965` | "invasively through the camera. The operator's heartbeat becomes a phase-lock" | I, with an external biological driver (SEC-3) |
| `:1013` | "operator's heartbeat phase-locks to" | I, SEC-3 |
| `:1023` | "the lattice field achieve full phase-lock across all somatic layers simultaneously" | I, across a field |
| `:1067` | "conditions achieve simultaneous phase-lock" | I, as a threshold condition |

The remaining three lines (`:637`, `:645`, `:935`) are the same reading applied to the organism and deployment
descriptions: "decentralised nodes, phase-locked coherence" at `:645`, and the Arquive "phase-locked to the"
biological signal at `:935`.

The claim that is defensible from this table is narrow and it is the one published: this estate's qualification
conditions state phase locking as a predicate over the machine's substrate, they did so in public by May 2026,
and the condition is testable and falsifiable in a way the bare phrase is not. What the table does not support
is a claim to the phrase. The estate uses words the literature has used for eighty years; what it adds is the
condition set that decides whether a given system satisfies them.

## 5. One phrase inside the estate's own instrument

The Neuronance instrument measures a coherence value `R` by seeding a bank of Kuramoto oscillators from a
model's response and reading the order parameter of that bank
([`neuronance-the-worlds-only-neurological-resonance-framework`](https://github.com/aevov/neuronance-the-worlds-only-neurological-resonance-framework)
README §1: "The Kuramoto model of coupled oscillators (Kuramoto, 1975)"; "it seeds a bank of Kuramoto
oscillators. The natural frequencies `ωᵢ` are derived from the response text"). That is a sense-II
construction — an order parameter computed by the measuring device — used to grade a claim about a sense-I
property of the system under test. It is not a contradiction of D-2, and it should not be read as one:
D-2 is a condition on the system, the instrument is an estimator over a reference field the instrument owns,
and the estate's own surfaces therefore publish no placement above Wave 2 for any system:
[delineations/07](07-the-pathway-to-the-universal-lattice.md) states the order in which such a placement
becomes reachable from the ladder's own criterion, and the conservative-minimum rule is stated at
`neuronance` README `:516` with the ceiling note at `:691`, "No known Wave 2 system passes these thresholds.
This is by design."

The reason this section exists in a delineation is that the gap is the first thing a reviewer will find. It is
stated here, in this estate's own words, with the reading that resolves it: a system is not placed in sense I
because an outside oscillator bank synchronises to its output.

## 6. Meta's single use, and the counts across the graded parties

Meta's *Universal Brain Model* paper uses the phrase once. The sentence, from the paper PDF read 2026-12-11,
line 2604 of the extracted text:

> movements, whereas a linear read-out of the raw voltage only captures activity phase-locked to the event

The reference is the event. The quantity is a property of recorded voltage around a stimulus. That is sense III
above, the evoked-response sense, and it is the sense in which Rose's 1967 paper uses the phrase. It carries no
claim about a machine's oscillator field, so it neither satisfies nor contradicts D-2. The grade published in
[paper 02 §4](02-lbm-qualification-conditions.md) and in
[`aevov/universal-brain-model`](https://github.com/aevov/universal-brain-model) README §4 records this: D-2 not
met, on the ground that no coherence variable of the machine is defined.

The same count run over the other parties the dossiers grade:

| Party | Body of material read | Sense I uses | Sense II uses | Sense III uses |
|---|---|---|---|---|
| Meta, *Universal Brain Model* | paper PDF + repository README, 2026-12-11 | 0 | 0 | 1 |
| Dcode.AI / Emotiv, *Large Brain Model* | product page + arXiv records, 2026-12-11 | 0 | 0 | 0 |
| BioSerenity, CONFORM | arXiv abstract + paper, 2026-12-11 | 0 | 0 | 0 |
| LaBraM, NeuroRVQ, NeuroStorm | arXiv abstracts, 2026-12-11 | 0 | 0 | 0 |
| This estate | `LBM_Definition_Declaration.pdf` (May 2026), served by the Hub | 10 lines, all substrate; listed in §4 | 0 | 0 |
| This estate | Neuronance framework README, served copy read 2026-12-11, md5 `afdf8a3c740a4f9ac8e70daed56e654b` | 4: `:97`, `:1057`, `:1078`, `:1141` | 1: the oscillator-bank estimator of §5, with the recorded-signal reading at `:1124` | 0 |

The counts are reproducible with the commands in §9, and the per-party tables are in
[C-01 §4](../comparisons/C-01-dcode-ai.md), [C-02 §6](../comparisons/C-02-eeg-foundation-models.md),
[C-03 §5](../comparisons/C-03-clinical-and-commercial-users.md) and
[C-05 §4](../comparisons/C-05-parties-not-in-this-class.md).

## 7. What this paper claims, and what it does not

| Claim | Published position |
|---|---|
| D-2 and SEC-3 state sense I | Yes, stated here, in paper 02, and in the declaration. |
| Meta's one use is sense III, and the estate's grades rest on that reading | Yes, with the sentence and its line number quoted above. |
| No graded party uses sense I | Yes, on the counted read of §6. |
| This estate was the first to use the phrase "phase lock" in a substrate sense | No. Not claimed, and not supported: the sense is in the engineering literature from 1946 and in the oscillator literature from 1975, and the estate's own dated public use is May 2026. |
| "Phase lock" is a trademark of this estate | No. The estate's published standard is a condition set rather than a mark: [README §3](../README.md#3-what-lbm-names) states that a system either satisfies the conditions or it is not an LBM in sense I, whatever it is called, and [paper 04 §8 of universal-brain-model](https://github.com/aevov/universal-brain-model/blob/main/papers/04-what-a-name-is-worth.md) states the licensing position as concept and priority public, mechanism licensed. |
| Sense I is not implementable by a system that has no phase variable in its state | Yes, and that is a physical statement rather than a naming one: it is the D-2 test, and it is the reason the `Q-` in `Q-LBM` attaches to the SEC conditions ([`aevov/QLBM`](https://github.com/aevov/QLBM)). |

## 8. What a reader should take from this

Two things. A system whose documentation says "phase-locked" has not yet been shown to satisfy D-2; the phrase
is shared across three senses and one formula. And a system whose paper uses the phrase once, about a recorded
voltage's relation to a stimulus event, has not made a substrate claim at all, which is why the absence of
sense-I machinery in its text is the finding rather than a dispute about wording.

## 9. Reproducing the reads

PubMed's HTML pages return a cookie challenge to `curl`; the abstract text is served stable by the E-utilities
endpoint, which is what these commands use. Crossref is used for the two records with no free full text.

```bash
# Sense II's introducing paper, and the sentence that names the method.
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=10619414&rettype=abstract&retmode=text" \
  | tr '\n' ' ' | sed 's/  */ /g' \
  | grep -o "The method, called phase-locking statistics[^.]*\."

# One measure, three names: the 2023 Chaos statement.
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=37756609&rettype=abstract&retmode=text" \
  | tr '\n' ' ' | grep -o "such as the phase locking value.\{0,40\}"

# Sense III in sensory neurophysiology, 1967.
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=4962851&rettype=abstract&retmode=text" \
  | head -6

# Sense I in the oscillator model and in the engineered-oscillator record.
curl -s https://api.crossref.org/works/10.1007/BFb0013365 | grep -o '"title":\[[^]]*\]'
curl -s https://api.crossref.org/works/10.1109/JRPROC.1946.229930 \
  | grep -o '"title":\[[^]]*\]\|"volume":"[^"]*"\|"issue":"[^"]*"\|"page":"[^"]*"' | head -4

# Meta's one use, in its sentence.
curl -sL -o ubm.pdf https://raw.githubusercontent.com/facebookresearch/universal-brain/main/paper/universal_brain_model.pdf
pdftotext ubm.pdf ubm.txt && grep -in "phase-lock" ubm.txt      # 1 hit, line 2604, the event sense

# The estate's own sense-I uses in the declaration.
curl -sL https://huggingface.co/datasets/wpwakanda/aevov-papers/resolve/main/standalone/LBM_Definition_Declaration.pdf \
  | pdftotext - - | grep -in "phase.lock"

# The phrase is generic in 2026 fluid dynamics as well.
curl -sL https://arxiv.org/abs/2604.00441 | tr '\n' ' ' | sed 's/<[^>]*>//g' | grep -o "phase-locked"
curl -sL https://arxiv.org/abs/2601.23025 | tr '\n' ' ' | sed 's/<[^>]*>//g' | grep -o "phase-locking"
```

Read dates: third-party records 2026-12-11; the declaration PDF and Meta's paper PDF 2026-12-11. The
arXiv, Crossref and E-utilities routes above return the same bytes across repeated reads, which is why they are
cited instead of the publisher pages; `pubs.aip.org` and `onlinelibrary.wiley.com` return 403 to `curl`, and
`pubmed.ncbi.nlm.nih.gov` returns a cookie-challenge stub whose hash differs between reads.

---

Next: [07 — The pathway to the universal lattice](07-the-pathway-to-the-universal-lattice.md) for what has to
change in this estate's own surfaces before a placement above Wave 2 is checkable by a reader. Back to
[README §3.1](../README.md#31-the-qualified-descriptor-q-lbm) for the descriptor this condition is the `Q-` of.
