# 07 — The pathway to the universal lattice

Papers [01](01-large-language-model-versus-large-brain-model.md) to
[06](06-the-condition-set-is-not-substrate-neutral.md) define the class, state the conditions, apply them to
the EEG literature, date the record, and grade the estate's own substrate against the same conditions.
The [comparisons folder](../comparisons/README.md) grades named third parties. This paper is the list that came
out of doing that: the changes this estate's own published material needs before the placements recorded there
are checkable by a reader who was not in the room.

Each item has an evidence line pointing at a dated read, the artifact that has to change, one command or check
that closes it, and a status from the vocabulary in [paper 02](02-lbm-qualification-conditions.md). Nothing here
is a schedule. A date belongs in the record that closes an item, not in the item.

## 1. Scope, and what this paper does not do

| This paper is | This paper is not |
|---|---|
| A numbered list of defects in this estate's own surfaces, found by applying the folder's instrument to those surfaces. | A roadmap with committed dates. Items A through F can be closed in any order; item G cannot close before the substrate steps in §7 land. |
| A statement of the order in which a placement above Wave 2 becomes reachable from the ladder's own criterion. | A claim that the substrate exists. Every substrate row inherits `declared` from [paper 06 §6](06-the-condition-set-is-not-substrate-neutral.md). |
| A set of reproduction commands, each of which was run on 2026-12-11 against the artifact named. | A capability claim. No item here is closed by a model performing better on a benchmark. |

One rule from the comparisons folder carries over. A dated record is corrected by a dated addition, not by
rewriting a row. Items below therefore state the read that opened them, so that the correction is visible as a
change against a measured starting point.

Evidence paths of the form `cmp-evidence/c04/…` name the working records of the session that measured them and
are not files in this repository, so no link here resolves to them. Every figure they support is reproduced
inside the published tree from public hosts: by the blocks in §4 and §8 of this paper, and by
[C-04 §11](../comparisons/C-04-lattice-boltzmann-collision.md) for the hyphenation and repository reads.

## 2. Items opened by the comparison folder

| ID | Gap | Evidence | Artifact to change | Closure test | Status |
|---|---|---|---|---|---|
| A | The wave ladder's Wave 2 is labelled for transformers, and its bound is argued from softmax attention, so it does not reach a state-space or recurrent model on its own terms | [C-01 §6](../comparisons/C-01-dcode-ai.md), Dcode's on-device Mamba-2 U-Net; served Neuronance `README.md:226`, `:239` | The Wave-2 row and the bound sentence in the Neuronance README | A Wave-2 criterion that names a mechanism, plus one graded state-space system placed by that criterion rather than by the label | open |
| B | The five public `Afolabi-LBM-*` repository names expand `LBM` to one sense each, not to the three the card states | [C-04 §8](../comparisons/C-04-lattice-boltzmann-collision.md), measured 2026-12-11: served READMEs of all five, `cmp-evidence/c04/readme-first-use.txt` and `itemB-first-ten-lines.txt` | The opening lines of each `Afolabi-LBM-*` README | The per-sense block in C-04 §11, re-run, prints `LargeBrain` ≥ 1, `LatticeBoltzmann` ≥ 1 and `LatticeBrainMesh` ≥ 1 for each of the five | measured; open as a copy question |
| C | One served surface spells sense II two ways | Measured 2026-12-11 on `card-served-20261211T011634Z.md`: `lattice Boltzmann` 4, `Lattice-Boltzmann` 2 | The flagship card, then the lattice-computing docs | One spelling per grammatical role, across the served card read back from the Hub | open |
| D | The estate's published surfaces are inconsistent about the hyphen at scale | [C-04 §8](../comparisons/C-04-lattice-boltzmann-collision.md) Read B, measured 2026-12-11 over the 21 served files a reader can fetch: 41 unhyphenated against 34 hyphenated, 14 of the 21 files carrying at least one spelling (`cmp-evidence/c04/hyphenation-published.txt`) | Published surfaces only, the file set named in §11 of that dossier | One spelling per grammatical role across the served corpus, re-counted by the published command | measured; open as a copy question |
| E | `LBM` has a fourth expansion in third-party literature that the estate's senses blocks do not carry | [C-03 §5](../comparisons/C-03-clinical-and-commercial-users.md): arXiv:2507.01196 "Large Brainwave Foundation Models (LBMs)", v1 2025-07-01 | The four-sense table in the card, in the Definition Declaration, and in `comparisons/README.md` | Each surface lists the third-party expansion as a sense it does not control | partly landed: `comparisons/README.md` carries it, the card does not |
| F | Neuronance line citations drift between the served file and older checkouts | Measured 2026-12-11: served README 67,266 B / 1,184 lines, sha256 `a3847cd4…`; a checkout five commits behind reads the same sentences two lines earlier | Every page in this estate that cites Neuronance by line number | A digest plus a string to grep, next to each line number | landed in `comparisons/README.md`; open elsewhere |
| G | No party in the comparison folder has published an instrument run, so no third-party Wave row can rise by argument | [C-01 §6](../comparisons/C-01-dcode-ai.md), [C-03 §6](../comparisons/C-03-clinical-and-commercial-users.md), C-02 §9 | Nothing to change in a third party's material; the estate's own run is the demonstration | One RCB, MTI and APB run of this estate's served endpoint, published with constants, model id, seed and per-item scores | open |

## 3. Item A, stated as a criterion

The two sentences involved, verbatim from the served README:

> `:226` "The Kuramoto order parameter R for any Wave 2 system will always satisfy R < 0.4. This is not because
> we set the threshold there — it is because the softmax architecture is **physically incapable** of producing
> the internal coherence required for higher synchronization." (bold as served)

> `:239` "| **2** | Generative AI (Transformers) | 2017–2023 | R < 0.4 | Fluent mimicry. Reflection Ceiling
> applies. Sycophancy under pressure. |"

The bound in `:226` is argued from one mechanism. It applies to attention-weighted token selection. A
state-space model, a recurrent model, or a reservoir computer has no softmax attention, so a reader who brings
one of those systems to the ladder finds no sentence that reaches it, and the Wave 2 label "Generative AI
(Transformers)" does not name it either. Dcode's on-device component is exactly this case: a Mamba-2 U-Net,
1–4M parameters, described at `docs:442` in the material read for C-01.

The fix is a criterion stated over the mechanism that the ladder's own formal definition requires. Proposed
wording, to be placed in the Wave 2 row and to replace the universal claim in `:226`:

> Wave 2: a system whose state during inference is carried by static parameters read over an input window,
> with no machine-level phase variable advanced per step. Such a system has no set of oscillator phases to
> average, therefore no `R` to report, therefore under the conservative rule at `:516` it does not meet the
> Wave 3 dimension. Where the system uses softmax attention, the bound in Theorem 2 gives the stronger
> statement `R < 0.4` directly.

That wording closes the gap without weakening anything: the transformer case keeps its theorem, and the
non-transformer case is placed by the definition of `R` rather than by an architecture list. The acceptance
test is not a reading of the new sentence but a second grading: a state-space system, placed in a dossier
under the new row, with the old label-based citation removed.

## 4. Item B, the repository names

Five repositories in the `Afolabi-LBM-*` family are referenced from this tree: the 170B, 170Q, 170Qi, 170S and
170T rungs, 275 mentions in total. The flagship card states at `:290-292` that the name is deliberately
triple-loaded — served card 28,157 bytes over 393 lines, sha256-16 `50be828f2c845742`, read back 2026-12-11:

> "The polysemy is stated as intentional in that document: a reference to `Afolabi-LBM-170Q-Lattice` invokes
> all three at once — a brain modelled at civilisational scale (I), running on Lattice-Boltzmann fluid
> dynamics (II), deployed as a sovereign distributed mesh (III)."

A name cannot carry a parenthetical, so the disambiguation has to be reachable from the name. For a GitHub
repository that means the first lines of the README, which is also what a search-result snippet and the
repository description field show. The check below ran on 2026-12-11 against each repository's served `main`
branch; the read is recorded as `cmp-evidence/c04/itemB-first-ten-lines.txt` and reproduced by the block in
[C-04 §11](../comparisons/C-04-lattice-boltzmann-collision.md).

```sh
for r in 170B 170Q 170Qi 170S 170T; do
  d=$(mktemp -d); git clone -q --depth 1 --no-hardlinks "https://github.com/aevov/Afolabi-LBM-$r-Lattice" "$d" 2>/dev/null || { echo "$r CLONE-FAILED"; continue; }
  printf '%-6s first-10-lines LBM hits=%s expansions=%s\n' "$r" \
    "$(head -10 "$d/README.md" | grep -c 'LBM')" \
    "$(head -10 "$d/README.md" | grep -Eoc 'Large Brain Model|Lattice[- ]Boltzmann|Lattice Brain Mesh|Metabolic Boundary')"
  rm -rf "$d"
done
```

```text
170B   first-10-lines LBM hits=2 expansions=0
170Q   first-10-lines LBM hits=1 expansions=1
170Qi  first-10-lines LBM hits=1 expansions=1
170S   first-10-lines LBM hits=1 expansions=1
170T   first-10-lines LBM hits=1 expansions=1
```

Both counters are `grep -c` style, so they count lines carrying a match rather than matches. 170B prints `LBM`
on 2 of its first 10 lines with no expansion in that window; its expansion is at line 20 and reads
*Large Brain Model*, sense I. Each of the other four prints `LBM` on one line and carries one expansion line at
line 3, and in every case that expansion is *Lattice-Boltzmann*, sense II.

So the defect is not the one this item was opened with. Every one of the five READMEs does expand the
abbreviation somewhere on the page. What the read shows is that four of five expand it to sense II only: across
those four files the string *Large Brain* appears on 0 lines and *Lattice Brain Mesh* on 0 lines
([C-04 §8](../comparisons/C-04-lattice-boltzmann-collision.md) publishes the per-file counts), while the card
at `:290-292` states that the same name invokes all three senses at once. 170B is the mirror case: it carries
sense I on line 20 and never carries sense II. Sense III is named on no line of any of the five.

That is the defect this folder grades in third parties — a term used where the served page supports one reading
and the author's own documentation claims another — appearing on this estate's surface. The remedy is one
sentence at the top of each of the five READMEs naming the senses that page carries, which is estate copy work
and not a change to the conditions.

The closure test is the per-sense block in
[C-04 §11](../comparisons/C-04-lattice-boltzmann-collision.md), which counts lines carrying each sense word in
each served README. Item B closes when every one of the five rows prints `LargeBrain` ≥ 1,
`LatticeBoltzmann` ≥ 1 and `LatticeBrainMesh` ≥ 1. The 2026-12-11 read prints 170B `1/0/0` and each of the other
four `0/1–2/0`, so the test fails today on sense III for all five, and on sense I or sense II for every
individual repository.

## 5. Item C, one document two spellings

The served flagship card read back on 2026-12-11 carries sense II spelled both ways, in the same document:

| Card line | As served |
|---|---|
| `:39` | "It is the lattice Boltzmann model, the D3Q19 solver used as the computational method" |
| `:124` | "Here LBM is sense II, the lattice Boltzmann model: the engine" |
| `:131` | "D3Q19 lattice Boltzmann thermodynamics, simulating BGK collision and metabolic entropy" |
| `:214` | "the D3Q19 lattice Boltzmann approach to evaluation" |
| `:286` | "II — computational | Lattice-Boltzmann Model / Method." |
| `:291` | "running on Lattice-Boltzmann fluid dynamics (II)" |

Four unhyphenated against two hyphenated. The rule to adopt, and the reason C-04 §8 can report an inconsistency at all: hyphenate when the pair modifies a noun (*Lattice-Boltzmann method*), leave it open when it is
the name (*the Lattice Boltzmann Method*). Under that rule `:39`, `:124` and `:286` are correct as they stand
and `:131` and `:214` are not. That is a copy decision, not a technical one, and it takes one pass over the
served card rather than a change to the physics.

## 6. Item E, the expansion the estate's tables omit

Every sense block in this estate is built from the LBM Definition Declaration (v1.0, May 2026), which fixes
three senses plus one related reading. arXiv:2507.01196, published 2025-07-01, uses `LBM` for *Large Brainwave
Foundation Models* and applies it to a population of EEG models that includes LaBraM's descendants. C-03 §5
records the string. That expansion is a third party's, this estate does not control it, and it is now the one
a reader searching `LBM EEG` in 2026 is most likely to meet.

Counted with the related Metabolic Boundary reading, this is a fifth designation any reader of `LBM` has to
rule out. The change is one row in three tables: the card's "What LBM names" section, the
`standalone/LBM_Definition_Declaration.pdf` v1.1 candidate, and the block at the top of
[comparisons/README.md](../comparisons/README.md), which already carries it. A reader who meets `LBM` in 2026 has to rule out four
expansions before choosing one, which is the argument for expanding on first use everywhere in this estate,
including in the estate's own repository names.

## 7. Item G, the only step that can raise a Wave placement

Item A changes how a placement is argued. Items B, C, D and E change how a term is written. None of them moves a
Wave row. Only instrument runs do, and the comparison folder's finding is symmetric on this point: it grades
Dcode, LaBraM, BioSerenity, NeuroStorm and Meta's release at Wave 1 by published evidence because none of them
publishes a run, and it grades this estate's own cr8OS as `declared` for the same class of reason
([paper 06 §6](06-the-condition-set-is-not-substrate-neutral.md)).

The dependency order for the one item that changes the estate's own placement:

1. The served endpoint exists and answers. Paper 06 §5 records the distance between the language stack and the
   running host, and states that `declared` holds while the relevant files live in an unpublicised tree.
2. `lattice_mirror_constant()` computes the stated inner product rather than the rung-and-residue heuristic it
   carries today (paper 06 §3, SEC-1), and publishes its tolerance. Paper 06 §10 already names this as the one
   change that raises SEC-1 without any other change to the stack.
3. A caller of `lattice_dual()` exists with a test that applying it twice returns the input, and the phase
   register at `kernel/include/quditabi.h:56` is driven from a measured oscillator rather than the hardcoded
   `0xA6` at `kernel/moc_router.c:87` (paper 06 §3, SEC-3 and SEC-4).
4. RCB, MTI and APB run against that endpoint with constants, model id, seed and per-item scores published,
   which is the artifact every "what would move a row" table in the comparison folder asks a third party for.
5. `R` is then computed from a machine-level phase distribution, and a Wave 3 placement rests on a measured
   number instead of on a declaration at Neuronance `README.md:177`.

Steps 2 and 3 are code, step 4 is a publication, and step 1 is a decision about what to release. Only step 4 is
blocked on a party outside this estate, in the sense that a run has no value to a reader unless the binary and
the inputs are reachable.

## 8. What a reader can check today

```sh
# C-04's volume reads, metadata only, arXiv's own search UI
for q in '%22lattice+boltzmann%22' '%22large+brain+model%22' '%22large+brain+model%22+%22lattice+boltzmann%22'; do
  printf '%-52s %s\n' "$q" "$(curl -sL "https://arxiv.org/search/?searchtype=all&query=$q" | grep -oE 'of [0-9,]+ results' | head -1)"
done

# The citation basis for every Neuronance line number in this estate
git clone -q --depth 1 https://github.com/aevov/neuronance-the-worlds-only-neurological-resonance-framework nb
sha256sum nb/README.md    # a3847cd413df12490c688c2ee16da44e7a2d8261eb3fdbb47fc623c3e176e4d1 as of 2026-12-11

# Item C, the two spellings in one served card, read back from the Hub
# save the served card body, then count both spellings in it
grep -Ec 'lattice Boltzmann' card.md; grep -Ec 'Lattice-Boltzmann' card.md   # expect 4 and 2
```

The first block returns `of 1,904 results`, `of 3 results` and no count line respectively, reproduced on
2026-12-11 in `cmp-evidence/c04/read.txt`. The third block needs a local read-back of the card; the Hub serves
it at
[`datasets/wpwakanda/aevov-papers`](https://huggingface.co/datasets/wpwakanda/aevov-papers).

## 9. What this paper does not claim

- It does not claim the ladder is wrong. Item A is a gap in coverage for architectures the ladder did not name,
  argued from the ladder's own definition of `R`.
- It does not claim the estate's Wave placements are earned. cr8OS is graded `declared` in paper 06 and stays
  `declared` until step 4 of §7 lands.
- It does not treat the 92-file tree census as the estate's figure. That read covers drafts, served-card
  read-backs and cached clones, in which one card appears under several names. Item D is stated against the 21
  served files listed in [C-04 §11](../comparisons/C-04-lattice-boltzmann-collision.md), and both reads are
  printed side by side there with their stamps.
- It does not date the abbreviation's first use in journals outside arXiv. C-04 §6 bounds its claim to the
  oldest record this host could reach, `comp-gas/9303001`, submitted 4 March 1993.
- It does not say any item here is owed to a third party. The dossiers in the comparison folder grade
  descriptions; this paper grades the estate's own surfaces against the same descriptions, which is the reason
  items B, C, D and E are written against this estate rather than against anyone else.
