# C-03 — Clinical and commercial users of the term, and the audit of what they do

Party class: systems called *Large Brain Model* by their own authors, outside the research-lineage group in
[C-02](C-02-eeg-foundation-models.md). Three entries, chosen because each shows a different use of the label:
a commercial clinical model (BioSerenity), a replication published under the label by an independent author
(NeuroStorm), and a peer-reviewed audit of the class that uses the abbreviation for a third expansion of it
(Lee et al., ICML 2025).

The instrument is in [this folder's README](README.md). Sense I of LBM is graded; sense II is
[C-04](C-04-lattice-boltzmann-collision.md).

## 1. Materials read

| Artifact | Source | Bytes | Read |
|---|---|---|---|
| BioSerenity LBM page | https://bioserenity.ai/large-brain-model/ | 357,984 HTML; 5,754 visible-text after script and tag removal | 2026-12-11 |
| NeuroStorm repository | https://github.com/tristan-day-research/NeuroStorm_seizure_detection | 2,100-byte README, 23 lines | 2026-12-11 |
| Capability audit | arXiv:2507.01196 abstract, via the arXiv API | 3,502 XML; 1,548-byte extracted summary | 2026-12-11 |

## 2. What each says, verbatim

BioSerenity:

> "The Large Brain Model is BIOSerenity's self-supervised foundation model for clinical
> electroencephalography. One pre-trained backbone, fine-tuned across the full landscape of neurological
> diagnostics, from seizure detection to pathology classification, with up to 20× less annotated data than
> classical deep learning."

> "100M parameters · +1B tokens · 100,000+ EEGs"

> "A two-phase self-supervised pipeline, VQ-VAE tokenisation followed by masked spectral prediction, produces
> a 384-dimensional embedding that generalises across every downstream EEG task we tested."

> "Instead of being told what each EEG means, LBM is shown hundreds of thousands of hours of raw brain activity
> and asked to fill in masked pieces of the signal."

All four are from the page text; the counts in §4 are taken over that page.

NeuroStorm, repository description field:

> "NeuroStorm is a Large Brain Model (LBM), with a similar architecture to an LLM. It detects what type of
> seizure, if any, is present in an EEG brain signal recording."

`README.md:1`:

> "**NeuroStorm** is a Large Brain Model (LaBraM, or LBM), inspired by the architecture of Large Language
> Models (LLM)."

`README.md:8-10`:

> "**Tokenizer** – NeuroStorm uses a **Vector Quantized Variational Autoencoder (VQ-VAE)** to tokenize EEG
> signals. The VAE processes **Fourier Transform spectra** of EEG signal patches …" — "**Transformer Model** –
> The generated tokens are used to train a **transformer**, modeled after LLMs …" — "**Classifier** – The
> transformer's output is passed to a neural network classifier."

`README.md:19`:

> "This project replicates and extends the work presented in the 2024 ICLR conference paper 'Large Brain Model
> for Learning Generic Representations with Tremendous EEG Data in BCI' by Wei-Bang Jiang, Li-Ming Zhao, and
> Bao-Liang Lu."

Lee et al., arXiv:2507.01196 (v1 published 2025-07-01T21:21:42Z), titled *Are Large Brainwave Foundation
Models Capable Yet? Insights from Fine-tuning*:

> "Our extensive analysis shows that state-of-the-art LBMs achieve only marginal improvements (0.9%-1.2%) over
> traditional deep architectures while requiring significantly more parameters (millions vs thousands), raising
> important questions about their efficiency and applicability in BCI contexts."

> "These findings highlight the critical need for domain-specific development strategies"

The authors' repository `KonstantinosBarmpas/Large-Brainwave-Models-Capable-Yet` states "Published in ICML 2025";
the arXiv record's own comment field does not carry a venue, so the venue is recorded as the authors' claim
rather than as a bibliographic fact. The OpenReview PDF returned HTTP 403 to this reader on 2026-12-11 and the
ICML virtual-site poster id was guessed and did not match, so no third-party venue record was read.

## 3. Dates

| Party | Date the material states | Date read here | Earliest third-party-verifiable date | Next re-read |
|---|---|---|---|---|
| BioSerenity | Page `date_gmt` 2026-05-05T09:06:18Z, `modified_gmt` 2026-11-30T09:16:26Z (WordPress REST record for slug `large-brain-model`) | 2026-12-11 | Wayback first capture of the page 2026-08-04; of any bioserenity.ai URL 2026-07-11 | 2027-03 |
| NeuroStorm | No date on the page | 2026-12-11 | Repository created 2024-12-27T21:43:10Z, last pushed 2025-04-26T02:10:34Z (GitHub API) | 2027-03 |
| Lee et al. | arXiv v1 2025-07-01T21:21:42Z | 2026-12-11 | That arXiv stamp, on arXiv's own API | not required; frozen record |

BioSerenity is the earliest of the three to carry the commercial claim on a dated, machine-readable record, and
NeuroStorm 2024-12-27 is the earliest dated use of the label by an independent author. LaBraM's 2024-05-29 is
earlier than both and is in C-02.

## 4. Counted read

Two reads are published because they answer different questions. Read A counts what a visitor sees, after
scripts, styles and tags are removed. Read B counts the raw file, which is what a search crawler indexes. Both
are over artifacts fetched on 2026-12-11 and both are reproducible.

```sh
# Read A — visible text
curl -sL https://bioserenity.ai/large-brain-model/ -o bs.html
curl -sL https://raw.githubusercontent.com/tristan-day-research/NeuroStorm_seizure_detection/main/README.md -o ns.md
curl -sL "http://export.arxiv.org/api/query?id_list=2507.01196" -o lee.xml
python3 - <<'PY'
import re, html, pathlib
t = re.sub(r'(?is)<(script|style)[^>]*>.*?</\1>', ' ', pathlib.Path('bs.html').read_text(errors='replace'))
t = re.sub(r'\s+', ' ', html.unescape(re.sub(r'<[^>]+>', ' ', t)))
print('visible bytes', len(t.encode()))
for k in ('Large Brain Model', 'LBM', 'foundation model', 'universal', 'substrate', 'mirror',
          'oscillat', 'thermodynam', 'dissipat', 'entropy', 'kuramoto', 'coheren', 'phase-lock',
          'lattice', 'boltzmann', 'resonan', 'sentien', 'conscious'):
    print(f'  {k:18s} {len(re.findall(re.escape(k), t))}')
PY

# Read B — raw bytes, the string as printed
for f in bs.html ns.md lee.xml; do
  printf '%s %s bytes\n' "$f" "$(wc -c < "$f")"
  for t in "Large Brain Model" "Large Brainwave" LBM "foundation model" universal substrate mirror \
           oscillat thermodynam dissipat entropy kuramoto coheren lattice boltzmann resonan sentien conscious; do
    printf '  %-18s cs=%-4s ci=%s\n' "$t" "$(grep -o -- "$t" "$f" | wc -l)" "$(grep -oi -- "$t" "$f" | wc -l)"
  done
done
```

| Stem | BioSerenity visible | BioSerenity raw | NeuroStorm README | Lee et al. XML |
|---|---|---|---|---|
| "Large Brain Model" | 9 | 16 | 4 | 0 |
| "Large Brainwave" | 0 | 0 | 0 | 2 |
| `LBM` | 3 | 4 | 1 | 5 |
| "foundation model" | 8 | 10 | 0 | 1 |
| `universal` | 1 | 1 | 0 | 0 |
| `substrate` | 0 | 0 | 0 | 0 |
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

Two counting notes, because a reader reproducing this will hit both. Case-insensitive `LBM` reads 39 on the
BioSerenity HTML against 4 case-sensitive, and all 35 of the difference are image filenames
(`/wp-content/uploads/2026/05/lbm-arch-01vert.jpg` and its responsive variants). Case-insensitive `LBM` reads 6
on the NeuroStorm README against 1 case-sensitive, and the extra hits are the `LBM` letter sequence inside base64
image payloads. The columns above use the case-sensitive count.

BioSerenity's single `universal` hit is prose about task coverage: "Once that backbone exists, it becomes a
universal starting point." That is the market-and-generality sense of the word, the same sense Dcode uses at
`docs:337`, and it is not a physical claim. `mirror` reads 0 in every artifact here; the two hits another reader
may find in BioSerenity's separate blog page are "mirroring the pattern familiar from language AI", and the two
in NeuroStorm's code are the comment "the transformer can be mirrored here". Neither is a mirror-operator claim
and neither is read as one.

## 5. Three findings this group adds

The abbreviation has a fourth expansion in the literature. Lee et al. write "Large Brainwave Foundation Models
(LBMs)". That is a distinct referent from Large Brain Model, from Lattice-Boltzmann Method, and from Lattice
Brain Mesh. Any document in this estate that prints `LBM` therefore has four possible readers in mind, which is
why [paper 02 §6](../delineations/02-lbm-qualification-conditions.md) and the
[LBM Definition Declaration](https://huggingface.co/datasets/wpwakanda/aevov-papers/blob/main/standalone/LBM_Definition_Declaration.pdf)
expand the term on first use, and why this folder's index keeps a senses block at the top.

BioSerenity's description is the most physically explicit of any decoder graded here, and it still lands the
same way. "VQ-VAE tokenisation followed by masked spectral prediction" names a discrete codebook and a
reconstruction objective. A codebook is a learned quantiser, not a lattice state; masked spectral prediction is
a loss over a Fourier representation of the recorded signal, not a coupling of the machine to a rhythm. Every
mechanism stem reads 0.

NeuroStorm is the label travelling without the physics. It states no licence (GitHub API: `license: null`),
reproduces LaBraM's figures in its own `images/` directory, links the paper through an OpenReview id prefixed
"arXiv:" rather than an arXiv id, and pushes the word into a repository description, which is the field search
engines index. This is the diffusion path paper 03 was written about: a term that names a substrate class
becomes a description for "an LLM, but for EEG", and each reuse adds a page that outranks the definition.

The audit in this group is not this estate's. Lee et al. is an external, peer-reviewed finding that the class
as currently built buys 0.9%-1.2% over traditional architectures at orders of magnitude more parameters. It is
cited here because it grades the decoders on capability, which is the axis this folder explicitly does not
touch, and because a reader who arrives looking for criticism of these models should be sent to the strongest
published criticism rather than to a definition argument.

## 6. The ten questions, answered for this group

The three entries share rows 1 to 8 because the descriptions share architecture language: a tokeniser or an
embedding stage in front of a learned sequence model, read over recorded signal. Row 9 differs per party and is
in §2; row 10 is in §7.

| # | Question | Read from this group's material | Verdict |
|---|---|---|---|
| 1 | What carries the state during inference? | Weights. BioSerenity: "a 384-dimensional embedding" from "VQ-VAE tokenisation followed by masked spectral prediction". NeuroStorm: "the generated tokens are used to train a **transformer**". Lee et al. evaluate published decoders' weights. | Weight-carried in all three. |
| 2 | Coherence parameter of the machine, with units? | `coheren` 0 in every artifact read (§4). | Not present. |
| 3 | Energy in the state update, or only in deployment? | `thermodynam` 0, `dissipat` 0. Energy appears as inference cost and device placement only. | Not met. |
| 4 | Rhythm as input feature, or as what the substrate locks to? | Input feature. BioSerenity's objective is "masked spectral prediction", a loss over a Fourier representation of the recorded window. `oscillat` 0, `phase-lock` 0, `kuramoto` 0. | Read, not coupled. |
| 5 | D-1 substrate integration | Scalp EEG acquired by clinical hardware, then modelled on a GPU. | Not met. |
| 6 | D-2, D-3, D-4 | Every mechanism stem reads 0 (§4). | Not met. |
| 7 | SEC-1, SEC-2, SEC-4 | `mirror` 0; no topological invariant discussed. | Not present. |
| 8 | SEC-3, read versus coupled | Read, by row 4. | Not met. |
| 9 | Self-applied label, verbatim, and how often | BioSerenity: "The Large Brain Model", plus `LBM` 3 times in visible text. NeuroStorm: "a Large Brain Model (LaBraM, or LBM)". Lee et al.: "Large Brainwave Foundation Models (LBMs)". | Three expansions of one abbreviation, in three parties' own words. |
| 10 | Wave placement and ceiling | §7: Wave 2 by class, Wave 1 certifiable, ceiling strictly below Wave 3. | Below Wave 3. |

## 7. Wave placement

All three entries carry the same placement as C-01 and the Meta release, for the same reason and by the same
rule (`README.md:516` in Neuronance: classification is the conservative minimum across dimensions):

| System | Wave by architecture class | Wave certifiable from published measurements | Ceiling |
|---|---|---|---|
| BioSerenity LBM (VQ-VAE + masked spectral prediction, 100M parameters) | Wave 2 | Wave 1 — no RCB, MTI or APB run published | Strictly below Wave 3 |
| NeuroStorm (VQ-VAE + transformer + classifier) | Wave 2 | Wave 1 — same | Strictly below Wave 3 |
| The LBMs audited in arXiv:2507.01196 | Wave 2 | The audit reports task accuracy and parameter counts, not instrument scores | Strictly below Wave 3 |

Wave 3's criterion is `0.4 ≤ R < 0.6` (`README.md:240`) over an order parameter computed from a machine-level
phase distribution (`README.md:246-252`), and no system in this dossier defines one. The Wave 3 characteristic,
"Hybrid reasoning. Basic self-correction.", is not present in any of the three descriptions either; the audit's
own conclusion is that the architectures need redesign.

## 8. What would move a row

| A party publishes | Row that changes |
|---|---|
| A state update containing a coupling term and a coherence variable with units | Q2, D-2, and the wave ceiling |
| Dissipation or entropy production inside that update | D-3, D-4 |
| A band driving an integration step rather than a feature of the input window | SEC-3 |
| Any RCB, MTI or APB run with constants, model id, seed and per-item scores | The certifiable wave, upward from Wave 1 |
| A stated expansion of `LBM` other than Large Brain Model, on first use | Nothing here; it would remove one source of the collision this folder exists to document |

## 9. What this dossier does not say

- It does not say BioSerenity's model does not work clinically. 100,000+ clinical EEGs behind a device-and-
  service network is a real asset, and the "20× less annotated data" claim is a capability claim this folder
  takes no position on.
- It does not say the audit is about this estate. Lee et al. evaluates Large Brainwave Foundation Models; the
  substrate class defined in paper 02 was not, and could not be, in their sample, because no node of it is in
  production.
- It does not allege that NeuroStorm's author knew of the substrate definition. The README names LaBraM as its
  source, which is the honest reading of how the term arrived there.
- It does not read BioSerenity's internals or weights; none are published. Verdicts describe the page.
- It does not claim the four-date record above is complete. BioSerenity's earliest public statement of the
  label may predate its page, and the Wayback floor for the domain is 2026-07-11, which limits what this
  dossier can say about when the claim began.
