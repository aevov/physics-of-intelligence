# C-05 — Parties recorded as negative reads, and the one that uses the word *substrate*

Party class: named systems a reader might expect to find graded against the condition set, and that do not use
the label at all. Two entries, plus a pointer to a third.

| Party | System | What they call it | Why it is here |
|---|---|---|---|
| Sophontic, Inc. | "compact reasoning model", first prototype at 124M parameters | *Geometric reasoning*, *System One*-adjacent vocabulary of their own; no brain word | They use the word *substrate* for a trained network, which is the closest a third-party page comes to the estate's term without the physics |
| TypeSafe AI | Jev, "our first System One Model" | *System One Models* | A 2026 release claiming a new class of model on an architecture argument, with no substrate word and no brain signal |
| Meta | Universal Brain Model | *Universal Brain Model* | Graded in [aevov/universal-brain-model](https://github.com/aevov/universal-brain-model). Only the negative reads on Meta's material are recorded here, in §4 |

A negative read is a result. This folder exists to show that a substrate word is being attached to systems whose
published description contains no substrate claim. The converse case — a page that never uses the word and asks
for nothing from it — is what tells a reader the condition set is not simply a dispute about marketing copy.

## 1. Materials read

| Artifact | URL | Bytes | SHA-256 (first 16) |
|---|---|---|---|
| Sophontic homepage, HTML | https://sophontic.ai/ | 24,806 | `7ff4295cb102a965` |
| Sophontic homepage, extracted text | same, scripts and tags removed | 2,629 | `1411488bb6cf3750` |
| Sophontic `llms.txt` | https://sophontic.ai/llms.txt | 3,339 | `6d976ef1abef3312` |
| TypeSafe blog post, HTML | https://typesafe.ai/blog/introducing-system-one-models-and-jev | 277,588 | `e0f550229dfd83e7` |
| TypeSafe homepage, extracted text | https://typesafe.ai/ | 7,253 | `728bedd5d240a6cb` |
| TypeSafe blog post, extracted text | same URL | 13,807 | `2ef52226579fd097` |
| Meta UBM paper, extracted text | the release PDF at `facebookresearch/universal-brain` | 242,434 (38,130 words) | `28ca751571ea2328` |
| Meta UBM README | the repository's `README.md` | 12,817 (1,286 words) | `0d5519587482ff9e` |

Counts are from `cmp-evidence/c05/read.txt`, generated 2026-12-11, over these eight artifacts. The same
extraction note as C-02 §5 applies: `grep -a` because the PDF text carries NUL bytes, and `hits` counts
occurrences rather than lines.

## 2. Dates

| Party | Date the material states | Date read here | Earliest third-party-verifiable date | Next re-read |
|---|---|---|---|---|
| Sophontic | "© 2026 Sophontic, Inc.", "Founded 2026", "Delaware C-corporation" (colophon); interview "Published August 2026" | 2026-12-11 | The `llms.txt` and homepage carry no earlier date than the 2026 colophon; the YouTube interview id `4S8I22ybG2c` is dated 6 August 2026 in their own file | 2027-03 |
| TypeSafe | Blog post dated "Sep 15, 2026"; "After two years in stealth … today, TypeSafe AI is releasing our first System One Model" | 2026-12-11 | 2026-09-15, the date printed on their own post | 2027-03 |
| Meta | No date on the README read here | 2026-12-11 | The paper's own reference list reaches 2025 records; the release repository is the dated artifact | 2027-03 |

Neither Sophontic nor TypeSafe is in the *Large Brain Model* timeline. Both are 2026 announcements, later than
LaBraM's 2024-05-29 and later than the commercial uses in C-01 and C-03.

## 3. What each says about itself, verbatim

Sophontic, homepage:

> "Sophontic cultivates geometric density in the substrate to achieve reasoning performance exceeding that of
> models up to 60× its size."

> "We have pioneered methods of directly training the internal geometry of the model."

> "Reasoning as geometry, not mass."

> "soph·ont·n. one capable of reason"

> "Our first prototype demonstrates that reasoning need not scale with size."

`llms.txt`:

> "Sophontic's early work indicates that a 124M-parameter model can show meaningful reasoning behavior under the
> right training and evaluation approach."

> "We measure reasoning by flip rate — a paired-item test that precludes the surface-feature heuristics most
> models use to game conventional evaluations."

TypeSafe, Jev announcement:

> "TypeSafe AI is releasing our first System One Model: a new class of frontier models built to make fast,
> structured decisions that software can use directly."

> "We built a new stack entirely focused on automation: with a new model architecture, parallel sampler for
> maximum efficiency, and training method we call Reinforcement Learning for Calibrated Decisions (RLCD)."

> "Think of Jev as a frontier-intelligence function call: unstructured state in, typed probabilistic decisions
> out."

> "While Jev gives up string generation, it's optimized for structured outputs and can't hallucinate."

Homepage:

> "We built a new class of models, System One Models, to be natively used by machines."

> "193.6x Faster, 444.6x Cheaper. *based on workflows for System One tasks (proof)"

## 4. The counted read

| Stem | Sophontic HTML | Sophontic text | `llms.txt` | TypeSafe HTML | TypeSafe home | TypeSafe blog | Meta paper | Meta README |
|---|---|---|---|---|---|---|---|---|
| "Large Brain" | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| "Large Brain Model" | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| `LBM` | 0 | 0 | 0 | 0 | 0 cs / 1 ci | 0 | 0 | 0 |
| `substrate` | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| `lattice` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `boltzmann` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `kuramoto` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `thermodynam` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `dissipat` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `coheren` | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| `phase-lock` | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| `resonan` | 0 | 0 | 0 | 0 | 0 | 0 | 0 cs / 1 ci | 0 |
| `sentien` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `conscious` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `mirror` | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| `geometry` | 6 | 3 | 1 | 0 | 0 | 0 | 2 | 0 |
| "System One" | 0 | 0 | 0 | 0 cs / 28 ci | 0 cs / 5 ci | 0 cs / 11 ci | 0 | 0 |
| `universal` | 0 | 0 | 0 | 0 | 0 | 0 | 10 cs / 127 ci | 50 cs / 57 ci |
| `transformer` | 0 | 0 | 0 | 0 | 0 | 0 | 15 | 0 |

Four notes on counting, each of which a reproducing reader will hit:

1. The single `LBM` hit on TypeSafe's homepage is inside a base64 payload. The surrounding bytes are
   `VHlwZVNhZmUgQUkgSW50ZWxsaWdlbmNlIE5vdw==`, which decodes to "TypeSafe AI Intelligence Now". Exact-case
   `LBM` is 0 across every artifact here.
2. "System One" is 0 in exact case and 28 case-insensitively on the blog HTML because the string is written in
   title case and the lower-cased form appears only in CSS selectors and anchor slugs.
3. Meta's `Large Brain` hits are both in the reference list, at `ubm_paper.txt:3037`
   ("Wei-Bang Jiang, Li-Ming Zhao, and Bao-Liang Lu. Large Brain Model for learning generic representations with…")
   and `:3128` ("large brainwave foundation models capable yet? Insights from fine-tuning…"). Meta cites LaBraM and
   cites the ICML audit of LaBraM's class, and applies neither name to its own system.
4. Meta's non-zero mechanism hits are ordinary usage: `:2599` "right-hemisphere contacts mirrored" is a data
   augmentation, `:2604` "activity phase-locked to the event" is the evoked-response sense, `:3026` is a citation
   of the ADNI paper in *Journal of Magnetic Resonance Imaging*, and `:2769` and `:3062` are citations of
   Riemannian-geometry classifiers. `lattice`, `boltzmann`, `kuramoto`, `thermodynam`, `dissipat`, `coheren`,
   `substrate`, `sentien` and `conscious` are 0 in both Meta artifacts.

## 5. Sophontic's use of *substrate*, read against the definition

This is the row a reader of [paper 06](../delineations/06-the-condition-set-is-not-substrate-neutral.md) will
want, because it is a third-party page that uses the word for the thing being modelled.

| Question | Sophontic's published answer | Verdict |
|---|---|---|
| 1. What carries the state during inference? | "directly training the internal geometry of the model" — the geometry is a property of a 124M-parameter trained network | Weights |
| 2. Coherence parameter of the machine, with units? | One `coheren` hit, in the eval figure caption "reasoners remain coherent". No variable, no units | Not present |
| 3. Energy in the state update? | `thermodynam` 0, `dissipat` 0. Energy appears only as the cost argument against "an ever-larger data centre" | Not met |
| 4. Rhythm as feature or as lock target? | Absent. No brain signal is claimed anywhere in the material read; the subject is reasoning evaluation | Not applicable, and the question is unanswerable from the page |
| D-1 substrate integration | The system is a language-and-reasoning model. No biological signal is described | Not met |
| SEC-1, SEC-2, SEC-4 | `mirror` 0, no invariant, no operator | Not present |
| SEC-3 | No biological rhythm in the description | Not present |
| 9. Self-applied label | *Geometric reasoning*, "compact reasoning model", "System One"-adjacent framing of their own; `substrate` 3 across the three artifacts, never expanded | No substrate word in the estate's sense |
| 10. Wave placement and ceiling | Wave 2 by class (a trained transformer-family network at 124M parameters), Wave 1 certifiable from published measurements | Strictly below Wave 3 |

The word *substrate* does the same work on Sophontic's page that it does on Dcode's, in two different senses.
"The substrate consolidates into a few firms" in their alignment argument means an industry. "Geometric density
in the substrate" means their own model. Neither means a physical medium whose dynamics are the computation, and
the page says so directly: reasoning is "a property of internal geometry rather than size", which is a claim
about weights.

The estate's interest in this page is exact and narrow. A reader who accepts *substrate* as a loose synonym for
*model* has no vocabulary left for the case where the substrate is the claim. That is why every paper here
defines the term on first use, and why
[paper 02](../delineations/02-lbm-qualification-conditions.md) grades conditions rather than words.

## 6. TypeSafe's argument, and why it is not this argument

TypeSafe's case against scale is stated in architecture terms: sequential token generation is the limit, so
"Parallel. Generates all outputs in a single query", and the model "gives up string generation" in exchange for
"Type-safe structured values". Sophontic's case against scale is stated in geometry terms. Both are engineering
proposals inside the weight-carried class.

Neither party claims a physical substrate, and neither is asked to. This dossier records them for two reasons.
First, a reader who wants to know whether the *Large Brain Model* critique is simply hostility to non-transformer
architectures can see that the two most explicit 2026 anti-scale announcements are graded here as *not applicable*
rather than as wrong. Second, the vocabulary is drifting: TypeSafe names "a new class" and Sophontic uses
*substrate* for a network, which is the same displacement C-01 documents for *universal* and *LBM*.

## 7. What this dossier does not say

- It does not compare these systems to anything. The "60×", "193.6x Faster, 444.6x Cheaper" and
  "two orders of magnitude" figures are capability and cost claims belonging to their authors, and no row here
  accepts, rejects or repeats them as measurements.
- It does not say Sophontic's flip-rate method is unsound. It is a published, specific instrument, and it
  measures a different thing than RCB, MTI or APB measure.
- It does not treat the name *Sophontic* as a sentience claim. The dictionary definition on their page — "one
  capable of reason" — is about reasoning capability, and `sentien` and `conscious` read 0 across all three
  artifacts.
- It does not read any weights or run any model. Every verdict here is a read of published text, and for
  Sophontic the product is described as "Releasing soon" with no endpoint to run against.
- It does not grade Meta. Meta's Universal Brain Model is graded in
  [its own repository](https://github.com/aevov/universal-brain-model), against D-1 through D-4 and SEC-1 through
  SEC-4, with the wave placement in paper 02 §7 of that repository. §4's four notes are the only Meta reads
  published here, and they are negative reads on the label.
- It does not claim the absence generalises beyond the eight artifacts in §1.
