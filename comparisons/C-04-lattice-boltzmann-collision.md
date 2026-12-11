# C-04 — Sense II: the Lattice-Boltzmann method, and the abbreviation collision

Party class: the computational-fluid-dynamics literature, which has used `LBM` for *Lattice Boltzmann
Method* or *Lattice Boltzmann Model* since before this estate's sense I existed. This dossier is about a
collision between two abbreviations, not about a substrate claim, so it does not apply the ten-question
instrument in [this folder's README](README.md). Sense I is what that instrument grades; it is applied in
[C-01](C-01-dcode-ai.md), [C-02](C-02-eeg-foundation-models.md),
[C-03](C-03-clinical-and-commercial-users.md) and [C-05](C-05-parties-not-in-this-class.md).

This folder's contents table describes C-04 as "a different abbreviation collision, with a different
remedy". §7 states why the remedy differs, and §6 is the evidence for it: sense I's earliest record in this
index is dated 2024-05-29, and sense II's is dated 4 March 1993.

## 1. What this dossier grades

Four things, each answerable from a fetched record.

| # | Question | Section |
|---|---|---|
| 1 | How large is sense II's published population, measured the same way sense I's was? | §4 |
| 2 | Do the two senses meet in a single document anywhere in the readable record? | §4 |
| 3 | Does the CFD literature disambiguate on its own, and how often in the sample read? | §5 |
| 4 | How long has sense II held the abbreviation, relative to sense I? | §6 |

Two more sections look inward, because §5 and §6 describe a convention this estate also asks of others: §8
measures this estate's own use of `LBM`, and §9 states what a change in either corpus would do to the rows.

## 2. Materials read

All artifacts fetched and read on 2026-12-11. Four records in the working tree of this folder's parent carry
the reads: `cmp-evidence/c04/read.txt` (volume queries and the abstract parses),
`cmp-evidence/c04/hyphenation.txt` (the spelling census), `cmp-evidence/c04/c02-crosscheck.txt` (the recount
of C-02's label totals over its 14 artifacts) and `cmp-evidence/c04/neuronance-anchor-verify.txt` (the fresh
clone that reproduces this folder's README citation basis for Neuronance line numbers).

| Artifact | Source | Bytes | SHA-256 (first 16) |
|---|---|---|---|
| CFD volume page | `arxiv.org/search/?searchtype=all&query=%22lattice+boltzmann%22` | 254,238 | `a00c809740d38255` |
| Overlap page | `…&query=%22large+brain+model%22+%22lattice+boltzmann%22` | 15,310 | `e45a01d7476281e8` |
| Definition-query page | `…&query=LBM+definition+%22Lattice+Boltzmann%22` | 30,994 | `d685ce38ecfbf3e5` |
| Oldest-record page | `…&query=%22lattice+boltzmann%22&order=announced_date_first` | 119,928 | `7bff356c25fe55b0` |
| 1993 record | arXiv `comp-gas/9303001` abstract page | 40,062 | `5be6fffa71e9b707` |
| 2026 record A | arXiv:2612.12953 abstract page | 42,857 | `71a418782d4fce79` |
| 2026 record B | arXiv:2612.02030 abstract page | 43,947 | `05914b35f79d9078` |
| 2026 record C | arXiv:2611.28609 abstract page | 42,248 | `127c5c57a5e06a86` |
| 2026 record D | arXiv:2611.09245 abstract page | 39,997 | `d8f0d2c596a3dd62` |
| 2026 record E | arXiv:2611.07137 abstract page | 42,100 | `71b6074c9c4a3d46` |
| Flagship card, served | `hf-aevov/card-served-20261211T011634Z.md` | 27,577 | `cde7bb932456d066` |

The five 2026 records were selected by a stated rule rather than by convenience: they are the arXiv
announcements of 4 November to 8 December 2026 that appear in the `"lattice boltzmann" LBM` result set and
whose abstract carries an expansion of the abbreviation. The selection is therefore a sample of records that
already disambiguate, so §5 reports five of five rather than a rate over the set. The expansion rate across
all 366 records in that set is not measured, and no claim in this dossier depends on it.

## 3. Dates

| Item | Date the record states | Date read here | Verifiable from |
|---|---|---|---|
| arXiv:2612.12953 | `[Submitted on 8 Dec 2026]` | 2026-12-11 | the record's own dateline |
| arXiv:2612.02030 | `[Submitted on 1 Dec 2026]` | 2026-12-11 | same |
| arXiv:2611.28609 | `[Submitted on 21 Nov 2026]` | 2026-12-11 | same |
| arXiv:2611.09245 | `[Submitted on 6 Nov 2026]` | 2026-12-11 | same |
| arXiv:2611.07137 | `[Submitted on 4 Nov 2026]` | 2026-12-11 | same |
| arXiv `comp-gas/9303001` | `[Submitted on 4 Mar 1993 (v1), last revised 5 Mar 1993 (this version, v2)]` | 2026-12-11 | same |
| Sense I, earliest record here | arXiv:2405.18765 v1, 2024-05-29 | 2026-12-11 | C-02 §2 |
| LBM Definition Declaration | v1.0, May 2026 | 2026-12-11 | the PDF in `datasets/wpwakanda/aevov-papers` |

The gap that matters: 31 years and 2 months between the oldest arXiv record carrying the phrase
*lattice Boltzmann* (4 March 1993) and the paper that gave sense I the name (29 May 2024). A remedy that asks the CFD literature to
relinquish the abbreviation is not available on those dates.

## 4. Volume, and whether the two senses meet

Counts come from the arXiv HTML search page, parsing the result-count line. This is arXiv metadata — title,
abstract text, comments, subjects — and not PDF full text, so a record that uses a phrase only inside its
body is not counted. One method note: `export.arxiv.org/api/query` returns 0 bytes from this host on
2026-12-11 over both http and https, which is why every volume read here goes through the search UI instead.
The same limit and the same reason are recorded in C-02 §4.

| Query | Result-count line as printed | Recorded in |
|---|---|---|
| `"lattice boltzmann"` | `of 1,904 results` | §4 |
| `"lattice boltzmann method"` | `of 988 results` | §4 |
| `"lattice boltzmann" LBM` | `of 366 results` | §4 |
| `LBM definition "Lattice Boltzmann"` | `of 4 results` | §4 |
| `"large brain model"` | `of 3 results` | C-02 §4 |
| `"large brain model" "lattice boltzmann"` | no count line; the page prints `Sorry, your query for ` | §4 |
| `EEG "foundation model"` | `of 267 results` | C-02 §4 |

Three readings of that table.

Sense II's population in this index is 1,904 metadata records against sense I's 3, a factor of 635. The
366-record set is the population in which both the full phrase and the abbreviation appear in one record's
metadata, which is the closest measurable proxy for "this record uses `LBM` for the method".

The three sense-I records are `2405.18765` (LaBraM, which names itself), `2509.01073` and `2608.27719`, and
[C-02 §4](C-02-eeg-foundation-models.md) quotes each one's own sentence. Two of the three write the phrase as
"large brain model (LaBraM)", and `LBM` occurs 0 times in all three abstracts. The seven systems C-02 grades
are covered by the papers and repositories read there, not by this metadata population.

The two senses do not meet. The compound query returns no records, and the page's response line is printed
above rather than paraphrased, so a reader can see the shape of the read. C-02 §5 supplies the reciprocal
measurement: `lattice` and `boltzmann` each occur 0 times across all 14 artifacts in that dossier, including
every extracted PDF text.

## 5. What the CFD records say, verbatim

Each quote is from the abstract on the record's own arXiv page. All five write the full phrase and put the
abbreviation in parentheses beside it at first mention. Three expand to bare `(LBM)`, B, D and E below.
Record C expands twice, the plural class `(LBMs)` and its own variant `(VDU-LBM)`. Record A expands only a
variant, `(CoSR-LBM)`, and its abstract carries no bare `LBM`; within these five, an abbreviation is
introduced when the phrase is introduced, and it is not used before that point.

arXiv:2612.12953 (record A), submitted 8 Dec 2026:

> "we introduce an inverse-designed co-streamed stress relaxation lattice Boltzmann method (CoSR-LBM), which
> couples physical and auxiliary populations through stress and odd-moment relaxation blocks"

arXiv:2612.02030 (record B), submitted 1 Dec 2026:

> "which casts the Lattice Boltzmann Method (LBM) as a hybrid quantum-classical computation"

arXiv:2611.28609 (record C), submitted 21 Nov 2026:

> "We propose a Viscosity-Decoupled Uzawa Lattice Boltzmann Method (VDU-LBM) in D2Q9 and D3Q19 that
> permanently fixes collision at unit relaxation under smooth harmonic scaling"

The same abstract opens "Conventional lattice Boltzmann methods (LBMs) tie viscosity to collision relaxation",
so the abbreviation is defined twice in one abstract, once for the plural class and once for the named
variant.

arXiv:2611.09245 (record D), submitted 6 Nov 2026:

> "to study the convergence of a lattice Boltzmann method (LBM) for a simple diffusion equation. The LBM is
> proven to be stable and consistent in some sense"

arXiv:2611.07137 (record E), submitted 4 Nov 2026:

> "In the lattice Boltzmann method (LBM), the momentum-exchange method (MEM) is widely used to evaluate
> hydrodynamic forces at fluid-solid interfaces"

Counted reads over the same five pages, case-sensitive, over the raw HTML of the abstract page rather than the
extracted abstract, so each page's count includes the navigation and reference markup:

| Record | `LBM` occurrences, case-sensitive | `LBM`, case-insensitive | "Large Brain" |
|---|---|---|---|
| 2612.12953 | 3 | 3 | 0 |
| 2612.02030 | 6 | 6 | 0 |
| 2611.28609 | 13 | 13 | 0 |
| 2611.09245 | 14 | 14 | 0 |
| 2611.07137 | 7 | 7 | 0 |

The two columns agree on all five pages, which is the check that no count here is inflated by a base64
payload or an image filename. That check mattered in C-03, where case-insensitive `LBM` read 39 on a
commercial page against 4 case-sensitive, and every difference was an upload path.

Set against C-02: across the 14 research artifacts of the sense-I literature, `LBM` occurs 0 times. The full
phrase "Large Brain Model" occurs 7 times exact-case across those 14 artifacts, at most 3 in any one of them
(`readme/LaBraM.md`), which is the recount in `cmp-evidence/c04/c02-crosscheck.txt`. Across five recent
sense-II abstract pages, `LBM` occurs between 3 and 14 times each. The abbreviation is heavily used by one
sense and absent from the other. This is the
measurement behind the claim in [C-02 §10](C-02-eeg-foundation-models.md) that the vendors recorded in C-01
and C-03 attached an abbreviation to a literature that had not abbreviated the name.

## 6. How old sense II is, and what that settles

The oldest arXiv record whose metadata carries the phrase is `comp-gas/9303001`, from the old
computer-gas-automata archive, and its own dateline reads:

> `[Submitted on 4 Mar 1993 (v1), last revised 5 Mar 1993 (this version, v2)]`

Its title is "A Lattice Boltzmann Model for Multi-phase Fluid Flows", its abstract begins "We develop a
lattice Boltzmann equation method for simulating multi-phase immiscible fluid flows", it carries
doi `10.1063/1.858769`, and `LBM` occurs 0 times in that abstract. Two things follow from that single record.

The phrase in full has been in the arXiv record since March 1993, which is 31 years and 2 months before
arXiv:2405.18765 was submitted, and 33 years and 9 months before 2026-12-11, the read date of this folder. The
abbreviation's history in journals outside arXiv is not dated here (§10); what this index can show is that
sense II's dated presence precedes sense I's by three decades.

That first record names the method out in full and prints `LBM` 0 times. Five records from November and
December 2026, in §5, expand the abbreviation in the sentence where they first use it. The two reads together
support a convention that has been stable in this index from 1993 to now. They do not support a claim that
the convention is universal, and the 366-record set was not read for exceptions (§10).

## 7. Why the remedy differs from sense I's

The collision in C-01 to C-03 is between parties using one name for one kind of thing. LaBraM names a model
class; Dcode, BioSerenity and NeuroStorm name products and replications inside that same class, and Dcode and
BioSerenity abbreviate it to `LBM`. There the ask is a substrate claim or a different name, which is
[paper 03 §4](../delineations/03-eeg-derived-systems-and-the-large-brain-model-label.md), and it is an ask
about what a system is.

The collision here is between two referents that share a three-letter string and nothing else. Sense II
names a numerical method with a collision operator, a streaming step and a velocity model; sense I names a
proposed physical substrate class. A reader who meets `LBM` in a fluid-dynamics paper takes the first
reading, and a reader who meets it in a neurotech page takes the second. Neither is wrong and the two
populations do not overlap (§4).

Consequently this dossier asks nothing of the CFD community. Sense II already carries the convention that
resolves the ambiguity, and it carries it without being asked. §8 therefore places the remaining obligation on
the side that attached a new sense to an old abbreviation, which is this estate.

## 8. This estate's own use of `LBM`, measured

Four senses are declared, and the served flagship card states them as a table. From
`card-served-20261211T011634Z.md:277-279`:

> "In this account LBM is not one term. It carries three precise, simultaneous meanings and one related
> expansion, established in
> [`standalone/LBM_Definition_Declaration.pdf`](https://huggingface.co/datasets/wpwakanda/aevov-papers/blob/main/standalone/LBM_Definition_Declaration.pdf)
> (May 2026)."

and from the table at `:286`:

> "II — computational | Lattice-Boltzmann Model / Method. The discrete-lattice collision-and-streaming
> algorithm, applied here to cognitive field dynamics as D3Q19 on the 170T synaptic fabric."

The same card disambiguates the abbreviation inline at `:123-125`, in prose that precedes the senses table:

> "Scoring, dynamic LBM-driven prompt generation, and classification run in a Rust-compiled WebAssembly
> binary with two physics validators. Here LBM is sense II, the lattice Boltzmann model: the engine advances
> a D3Q19 field on every step and reads its state to drive generation"

That is the practice paper 03 asks of third parties — the abbreviation expanded in the sentence after it
appears — applied to this estate's own text, and it is the strongest evidence in this folder that the ask is
a convention rather than a claim on a word.

Two defects are recorded against the same corpus, because the folder's rules require a dossier to grade what
it can measure.

First, hyphenation. This estate's own surfaces hyphenate the pair where it modifies a noun in some places and
leave it open in others, and the same document does both. A census over every `*.md` file in the working tree of this
folder's parent, generated as `cmp-evidence/c04/hyphenation.txt` on 2026-12-11:

| Spelling | Occurrences |
|---|---|
| `Lattice Boltzmann` | 114 |
| `lattice Boltzmann` | 78 |
| `Lattice-Boltzmann` | 53 |
| `lattice-boltzmann` | 9 |
| `lattice boltzmann` | 4 |
| unhyphenated total | 196 |
| hyphenated total | 62 |

The census covers 92 files, including drafts, served-card read-backs and cached clones, so it measures the
working tree and not the published estate. That scope is stated because the same file appears in the tree more
than once under different names — `card-served-*.md`, `card-readback.md`, `rb2.md`, `README-merged.md` are
copies of one card — and a count over the tree therefore weights the card. The published estate needs a
separate read before this row is closed. The five CFD records in §5 print the phrase unhyphenated in every
instance, so the hyphen is this estate's own convention and not a borrowed one.

Second, the repository names. `LBM` is unexpanded inside a name, and a name cannot carry a parenthetical:

| Repository family referenced in this tree | Mentions |
|---|---|
| `Afolabi-LBM-170B-Lattice` | 142 |
| `Afolabi-LBM-170Q-Lattice` | 42 |
| `Afolabi-LBM-170T-Lattice` | 29 |
| `Afolabi-LBM-170S-Lattice` | 27 |
| `Afolabi-LBM-170Qi-Lattice` | 27 |
| `Afolabi-LBM-*` (family, unspecified rung) | 8 |
| total | 275 |

The card makes the triple loading explicit at `:290-292`:

> "a reference to `Afolabi-LBM-170Q-Lattice` invokes all three at once — a brain modelled at civilisational
> scale (I), running on Lattice-Boltzmann fluid dynamics (II), deployed as a sovereign distributed mesh (III)"

An intentional triple sense in a name is a defensible choice for an author who states it. It is only
defensible if the statement is reachable from the name, which for a GitHub repository means the first lines of
its README. Whether each of the five `Afolabi-LBM-*` READMEs expands `LBM` in its opening lines is a check this
folder has not run; no local clone of those repositories was read on 2026-12-11. It is listed in
[delineations/07](../delineations/07-the-pathway-to-the-universal-lattice.md) as estate work, together with the
Wave-2 criterion gap recorded in this folder's README.

## 9. What would move a row

| A change in the record | Row that moves |
|---|---|
| A `large brain model` record that also carries `lattice boltzmann` in its metadata | §4's zero-overlap finding, which is the number the rest of this dossier depends on |
| A sense-I paper that abbreviates its own term to `LBM` in the abstract | C-02 §5's count of 0, and §5's contrast paragraph |
| An arXiv record older than `comp-gas/9303001` carrying the phrase | §3's date gap and §6 |
| A published `Afolabi-LBM-*` README that does not expand the abbreviation in its opening lines | §8's second defect, from listed-to-measured |
| A census over the published estate rather than this working tree | §8's first defect, from tree-scope to published-scope |

## 10. What this dossier does not say

- It does not say the CFD literature is affected by this estate's use of the abbreviation, and it requests
  nothing of it. The 1,904-record population is recorded to size the collision, not to claim that anything is owed to this estate by it.
- It does not claim ownership of `LBM`, of *Lattice Boltzmann*, or of either. Sense II's prior use is stated
  in §6 precisely so that no such claim can be read into this folder.
- It does not grade sense II against D-1 through D-4 or SEC-1 through SEC-4. Those conditions are conditions
  on a substrate class; a numerical method is not a candidate for them, and a verdict of *not met* here would
  be a category error.
- It does not measure the expansion rate across the 366-record set. The five records in §5 were selected
  because their abstracts carry an expansion, and §2 states that selection rule so the reader can weight the
  sample accordingly.
- It does not date the abbreviation's first use in the wider literature. The 1993 date is the oldest record in
  the arXiv index this host could reach, and the collision-and-streaming method is older than its arXiv
  presence.
- It does not treat the 1993 record's abstract as evidence about the abbreviation's later use. That record has
  0 occurrences of `LBM`, which supports §6's point about naming-in-full and nothing further.
