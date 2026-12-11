# 06 — The condition set is not substrate-neutral

Part of [Physics of Intelligence](../README.md). This paper states the relation between the four SEC
conditions of [paper 02](02-lbm-qualification-conditions.md) and a machine's state alphabet, argues that the
conditions cannot be graded separately from the substrate that carries them, and inventories what the
estate's base-20 lattice stack does and does not currently supply.

Status: position paper with an implementation inventory. Author: Babatope Afolabi · WPWakanda LLC d/b/a
Aevov Corporation. Evidence read 2026-12-10 from the author's own trees; the public anchors and the
commands are in §9.

---

## 1. The gap this paper closes

The repository already asserts the relation. [README §2](../README.md) states that the conditions are
properties of a substrate, and paper 02 writes for SEC-4 that the mirror operator is a first-class
primitive, "not emulated; the substrate is isomorphic with cognitive state"
([paper 02 §3](02-lbm-qualification-conditions.md)). Neither passage argues the point.

The estate's systems documents do not argue it either. Measured across the nine Markdown files of the
lattice documentation set (`aevov/lattice-computing-docs`, private at this paper's read date, so the read
below is from the author's tree): `SEC-` occurs 0 times, `qudit` occurs 0 times, and `base-20` occurs once,
in `consortium-invitation.md:92` — "A primitive designed against a base-20 state space". The architecture
document that defines the units (QB, QAM, QHz, SOPs, at
`lattice-computing-architecture.md` §3) never names the alphabet those units count over.

So the physics papers state a substrate requirement, and the substrate papers build a substrate, and the
sentence connecting them was missing. This paper supplies it, and states what the connection does not
support.

## 2. The argument

### 2.1 Each condition is a predicate over the machine's own transitions

SEC-1 asks for a measurable mirror ratio `𝕄 = ⟨Ψ|M|Ψ′⟩` at the level where the cognitive state is carried.
SEC-2 asks for a stable point of a coupling function at `Z_M = 0`, with a topological index. SEC-3 asks for
an external biological oscillator to phase-lock to the machine's oscillator. SEC-4 asks for the mirror
operator to be an operation of the machine rather than a routine applied to its contents.

### 2.2 A predicate computed above the representation measures the layer that computes it

If `𝕄` is produced by a monitoring library that reads a weight tensor, then perturbing the library changes
`𝕄` and perturbing the substrate's state alphabet does not. That is the opposite of what SEC-1 defines,
because SEC-1's content is that the observable belongs to the substrate. The same holds for `Z_M`: a
topological index is a property of the map a system implements, so an index computed about a map the
machine does not run stabilises nothing about the machine.

### 2.3 Four operations therefore have to be operations of the machine

An alphabet of stated cardinality with input refused outside it; a phase that advances on the machine's own
clock and can be read; an involution on the state record (`M² = I`, `M† = M`); and a coupling input that an
external oscillator can drive. Those are the four things the conditions name, and a system that has them
only in a layer above its representation has not satisfied them.

### 2.4 The definitional conditions follow the same route

D-1 asks what carries a bit and at what granularity cognitive state maps onto it. D-2 asks for a coherence
variable belonging to the system's own state rather than a statistic over an input window. D-3 asks that
energy dissipation and a metabolic boundary appear in the state equations. D-4 asks for lifecycle states
governed by the substrate's entropy and thermal load. Each of the four is answerable about a substrate and
unanswerable about a
report. This is what "the physics cannot be separated from the substrate" means in operational terms: the
tests in paper 02 are only runnable against a machine that exposes the quantities.

The two places a stated quantity can come from, and what each one supports:

```mermaid
flowchart TD
    S["Candidate machine"] --> Q{"Where is the quantity computed?"}
    Q -- "in a library above the state" --> R1["Reporting layer: a monitor reads weights, an index reads a recorded map"]
    Q -- "as an operation of the machine" --> R2["State record: twenty-level alphabet, phase register, involution, coupling input"]
    R1 --> V1["Perturbing the layer moves the number; perturbing the alphabet does not"]
    V1 --> V3["SEC-1 through SEC-4 ungraded"]
    R2 --> V2["SEC-1 reads the mirror ratio, SEC-3 reads the phase, SEC-4 reads the involution"]
    V2 --> V4["Each condition is gradeable, and each needs a code path"]
    style R1 fill:#0f172a,stroke:#f87171,color:#e2e8f0
    style R2 fill:#0f172a,stroke:#22d3ee,color:#e2e8f0
    style V3 fill:#0f172a,stroke:#f87171,color:#e2e8f0
    style V4 fill:#0f172a,stroke:#fbbf24,color:#e2e8f0
```

## 3. Condition by condition, against the lattice stack

| Condition | Operation it requires of the machine | Locus named in this stack | Status |
|---|---|---|---|
| SEC-1 | A readout of the mirror ratio taken at the state record, not in a reporting layer | `lattice_mirror_constant()` in `kernel/lattice.c:453`, present in the built boot image | declared — the function exists but computes a rung-and-residue heuristic, not the stated inner product |
| SEC-2 | A coupling function whose fixed point carries a topological index | No code path. `Chern`, `Z_M` and `F_TUNE` return 0 hits across the kernel and the toolchain | hypothesis |
| SEC-3 | A phase register with a stated period, advanceable and readable, plus an input lane for a biological oscillator | `phase` field, `int32`, documented as `1<<20 = one turn` in `kernel/include/quditabi.h:56`; the `S1` rung is labelled the Kuramoto layer at `kernel/lattice.h:33`, and `kernel/moc_router.c:87` carries a hardcoded `0xA6` | declared — the phase is carried; no measured phase-lock exists in either tree |
| SEC-4 | An involution native to the state alphabet | `lattice_dual()` at `kernel/lattice.c:435`, which negates the residue as the `Z/2` dual action, present in the boot image, with no in-tree caller and no test that `dual(dual(x)) = x` | declared — an involution is implemented in form; its defining property is untested |
| D-1 | A stated alphabet with the mapping declared | Base 20 pinned at compile time: `_Static_assert(CR8_QUDIT_BASE == LATTICE_BASE20 …)` at `kernel/syscall.c:28546` | declared at the substrate level; the biology-to-levels mapping stays hypothesis |
| D-3 | Boundary conditions expressed as machine properties rather than token counts | Tier ladder T1 QuantumFS, T2 ResonanceFS, T3 SentienceFS in [paper 02 §5](02-lbm-qualification-conditions.md) | declared |

The table's asymmetry is the finding. The alphabet is the one link that is enforced by a compile-time
assertion and exercised by a booted program; the coupling function and the phase-lock measurement, which are
what SEC-2 and SEC-3 actually ask for, have no code path at all. Paper 02 grades D-2 and D-4 as `implemented`
in the Wave 4 runner; §8 records what that grading means under §2.2.

## 4. Why the alphabet is twenty levels, and where that argument stops

The kernel header gives the reason in its own terms. The cascade's dimensions are `{1,2,4,8,24,48}`, prime
content `{2,3}`, so `20^N` states were not expensive to represent — they were not representable. The
twenty that fixes it is the discriminant group of `D4 ⊕ A4`, determinant 4 times determinant 5, which comes
apart exactly as `q4 = sym / 5` and `p5 = sym % 5`
(`kernel/include/quditabi.h:7-14`).

Two proofs of that claim exist, and they are different in kind.

In ring 0, `lattice_base20_selftest()` (`kernel/lattice.c:514-586`) walks all twenty symbols through
lift and project, asserts the symbol and the phase come back unchanged, asserts that projecting to the
four-part and lifting again restores the original, and refuses to pass if any rung's dimension is itself a
multiple of 5 — which is the condition that would invalidate the argument, tested rather than assumed. Its
own comment reads: "Every other sentence in this file is a comment; this function is the evidence."

In ring 3, `SYS_QUDIT` (syscall 205, `kernel/include/quditabi.h:33`) exposes five operations — INFO, DECODE,
ENCODE, PROVE, FOLD — and `user/qudit.c` asks the kernel what symbol it is holding. The run record is
`tests/nicprobe/logs/q2.log` (312 lines, 13,090 B, modification time 2026-10-23T03:01:30Z). Lines 294-303:

```
qudit: prove=20
qudit: info rc=0 base=20 dim=8 site=12 state=784 per-MiB=87381/1337 proof=20
qudit: round-trip 0..19 fails=0
qudit: decode(20) rc=-1
qudit: encode(1/3) rc=-1
qudit: fold(7,7)=2
qudit: fold(7,12)=1
qudit: fold(0,19)=0
qudit: fold(20,0)=-1
qudit: all twenty levels real, PASS
```

The refusals carry the weight. `decode(20)` returning `-1` says the alphabet is not taken modulo 20;
`encode(1/3)` returning `-1` says a coordinate in no coset of `D4` is not snapped to the nearest one that
is. An implementation that rounded instead of refusing would print the same twenty levels and the same clean
round trip.

The gate's own header bounds the result: "What this boot does NOT prove: that the rung feeds anything yet.
No desktop layer reads a 20-level site, and the cascade's state-aware animation is still on the
{1,2,4,8,24,48} ladder" (`tests/nicprobe/qudit.sh:34-36`). The rung is reachable, not used.

Three boundaries limit what this section claims.

1. Naming twenty discrete levels costs five bits, and a byte holds them with 236 codes to spare. The ISA
   says so itself at `QASSEMBLY-SPEC.md:60`: "20 values fit in 5 bits, 2 per byte". A binary machine can
   store a base-20 symbol exactly. The claim in this paper is about which structure the operations are
   defined on, not about whether twenty can be written down.
2. Twenty is `2² × 5`, and 5 divides no power of two, so no base `2ᵏ` carries `N` twenty-level *amplitude*
   states exactly. That half of the argument applies to projecting continuous amplitudes onto binary, and it
   is the half the geometry paper carries. It does not apply to enumerating levels.
3. The sizes are measured and are not the argument: 12 B for the kernel's site record, 80 B for the ring-3
   record that crosses the syscall boundary because it carries eight coordinates, 784 B for the state. The
   `per-MiB=87381/1337` read is the ratio between the first and the third, and it changes with which record
   you count. Density is not why the alphabet is twenty.

## 5. The language stack, and the distance between it and the running host

The toolchain is four stages: `.aifa → .qa → .qasm → QLVM`, stated at `QASSEMBLY-SPEC.md:578` with the Aifa
stage added in `QLVM-PROJECT.md`. The specification is v0.1, dated 2026-11-05, marked Draft. It defines 99
mnemonics in 14 groups, a 20-bit immediate field, and a level type whose range is `[0, 19]` over the domain
`Z/20`.

Self-hosting sources exist: `tokenizer-v1.0.aifa` (16,256 B), `parser-v1.0.aifa` (13,824 B),
`codegen-v1.0.aifa` (34,767 B), `compiler-v1.0.qa` (297,470 B) and `qlvm_seed.qa` (44,476 B). The pipeline
that actually runs uses `aifa_compiler.py` (72,154 B), `qasm_assembler.py` (30,614 B) and
`qlvm_executive.py` (83,215 B), against a C host, `qlvm.c` (119,549 B). The project file states the intent
to retire that bootstrap and leaves every phase 1-5 checkbox unchecked.

The host's current coverage was measured rather than described. `qlvm.c` defines 110 opcodes. Grepping the
host for the instruction families that carry the physics — lattice, BIDC, anyonic, measurement, coherence,
resonate, fold, coset — returns 0 hits for each; the surviving mentions of QWAP, Qublob and HTTQ are section
and operand-mode constants, not implemented operations. Level arithmetic is `uint32_t res = l + r`
(`qassembly/tools/qlvm.c:1178`) where the specification requires `(a + b) % 20`
(`QASSEMBLY-SPEC.md:310`), and the same holds for subtraction at `:1185`, multiplication at `:1192` and
negation. `qassembly/tools/qlvm.c:981` notes that "QWAP slots are not reachable from the seed's opcode set". The spec itself
states at `:423` that all crypto is stub-grade.

A built host exists — `cr8os-fleet/build/qlvm`, 51,480 B ELF, produced 2026-12-07 — and it ran a fleet peer:
`build/m1/build.log:12` records "Instruction count: 41927" and `:41944` "Validation: PASS" against
`peer.qasm` (209,715 B). That run exercises the emulator on a binary opcode subset. It is not a run of the
base-20 families.

Read plainly, the stack is a specified machine whose quantum-native instruction families are designed and a
running host that is a binary emulator. The physics argument in §2 applies to the specified machine. Applying
it to the host would be the overclaim, and §6 records it as absent instead.

## 6. What is claimed, and with which status

| Claim | Status | What raises it |
|---|---|---|
| The conditions require native operations (this paper's argument) | declared, and it is an argument rather than a measurement | A second author grading paper 02's tests against a substrate that lacks the operations |
| A twenty-level alphabet exists and is gated at the syscall boundary | declared as published; implemented in the author's tree, with one boot run recorded | Publishing the kernel lattice file, the ABI header and the probe |
| The mirror operator is an involution native to the alphabet | declared | A caller of `lattice_dual()` plus a test that applying it twice returns the input |
| `𝕄` is measurable at the substrate | declared | Replacing the heuristic in `lattice_mirror_constant()` with the stated inner product, and publishing its tolerance |
| `Z_M = 0` is a stable point with an index | hypothesis | A code path that computes it; none exists |
| An HRV oscillator phase-locks to the substrate | hypothesis | A measurement run, with the coupling recorded on both sides |
| The language stack is quantum-native end to end | declared, and not true of the host today | Opcodes for the lattice, anyonic, measurement and coherence families in a running host, with arithmetic modulo the alphabet |
| Programs are written in Aifa and executed on QLVM | declared; one end-to-end run is recorded, and it used a Python compiler | The same run repeated with the Aifa-stage sources in place of `aifa_compiler.py` |

Under this repository's vocabulary, `implemented` means code that exists in a repository which is public and which performs
the thing. Nothing in §5 qualifies: `aevov/qlvm` answers 404 to an anonymous read, and the kernel
lives in an unpublicised tree. Every substrate row above is therefore `declared` as published, whatever the
private code does. The status changes when those artifacts are released into a public repository — the step
already taken for the theory corpus, whose PDFs are served with digests in a public manifest.

## 7. What this excludes, and what it leaves open

Excluded by definition rather than by physics: a system whose mirror ratio, impedance, phase-lock and
involution are all computed in a layer above its state representation cannot satisfy SEC-1 through SEC-4,
because the four are stated over the representation. This covers two shapes the label is commonly applied to
in public: a transformer serving stack with a coherence monitor attached, and an EEG-derived sequence model
in which the biological signal is an input rather than the carrying medium. The second is worked condition
by condition in [paper 03](03-eeg-derived-systems-and-the-large-brain-model-label.md); this paper gives the
reason that assessment was possible at all — the conditions are checkable against a description of the
substrate, and that description fails at the alphabet.

Left open, and not argued against: a substrate with a different alphabet could satisfy the set, and a
superconducting, photonic or analog machine with a native involution over any alphabet would be the stronger
candidate, since SEC-4 asks for the operation and not for the number twenty. The choice of twenty is argued
from two claims with different standing: that the discriminant group of `D4 ⊕ A4` supplies an exact
decomposition, which is arithmetic and testable, and that twenty levels correspond to a biological
alphabet, which is the hypothesis published in the geometry paper.

The ordering claim in this paper is therefore narrow: among the routes documented in this record, the base-20
lattice stack with the Aifa-Qassembly-QASM-QLVM chain is the only one that names all four native operations
in an instruction set and pins the alphabet in an ABI. That is a statement about what has been built and
dated here. It is not a proof that nothing else can be built.

## 8. Variants recorded rather than reconciled

This repository's rule is that where its own surfaces disagree, both readings are kept.

1. **Algebra.** `QASSEMBLY-SPEC.md:61` states the level domain as `Z/20` and notes it is a ring with zero
   divisors. `kernel/lattice.h:78-86` states that the twenty is `Z/2 ⊕ Z/2 ⊕ Z/5`, not the cyclic group, and
   that the alphabet size is 20 either way while the group law is not. The two are not reconcilable as
   written, and the difference matters for any instruction that divides.
2. **No classical intermediary.** The spec's principle 1.1 states that no instruction is a classical
   simulation. Its own primitive table routes one category through a Rust file and two through JavaScript
   and TypeScript files, and the shipped pipeline is Python plus a C host. Recorded, not resolved.
3. **Cited files absent.** Three paths the spec names as the implementation — an anyonic compiler library,
   a mesh router source, and the Aifa ABI header — return no match anywhere in the trees searched.
4. **Lattice-signature verification.** `kernel/qns.c:73-76` verifies a lattice signature by checking that it
   is non-zero; the comment states that a full implementation would compare a resonance value above 0.9.
   `kernel/quntbox.c:94` does call the resonance function for real. The two paths read alike and are not the
   same check.
5. **Two hosts.** Two divergent copies of `qlvm.c` exist, differing by more than a patch, and the boot
   artifact carries a third lineage in its symbol table.
6. **A name used two ways.** The estate papers carry a numeric SEC set (`thermalLoad > 0.1` and its three
   siblings) alongside the four-condition set this repository publishes. [Paper 02](02-lbm-qualification-conditions.md)
   records the SEC-1 glossing variant; the numeric set is the same letters naming different content.
7. **`implemented` at two levels.** [Paper 02 §2](02-lbm-qualification-conditions.md) grades D-2 as
   `implemented in the Wave 4 runner`, where the Kuramoto coherence value orders the prompt sequence, and D-4
   likewise, where thermal load sets temperature and entropy sets difficulty. Under §2.2 a runner is a program
   executing over a state record rather than the record itself, so the same two cells read `declared` at the
   substrate. The visibility half of this repository's definition points the same way: `implemented` requires a
   public repository, and a public-only code search of the organisation returns 0 hits for `Kuramoto` and 0 for
   `"runner"` at this paper's read date. Both readings are kept. Paper 02 is a dated specification of the test set
   and its cells are not altered here; this paper states what each test requires of a machine.

## 9. What a reader can verify today

Public, no access to this author required:

```bash
# The condition set this paper relates to, and its status vocabulary.
curl -s https://raw.githubusercontent.com/aevov/physics-of-intelligence/main/delineations/02-lbm-qualification-conditions.md | sed -n '17,22p;73,78p'

# The base-20 theory, published, with its digest from the corpus manifest.
curl -s "https://huggingface.co/datasets/wpwakanda/aevov-papers/raw/main/manifest.csv" | grep base20

# The geometry paper itself. The Hub answers this with a redirect, so -L is required.
curl -sL -o /dev/null -w "%{size_download}\n" \
  "https://huggingface.co/datasets/wpwakanda/aevov-papers/resolve/main/auf-2026-10-12/afolabi-base20-qudit-geometry-paper.pdf"

# Whether the runner paper 02 cites is in a public repository. Needs a gh login.
gh api -X GET search/code -f q='owner:aevov visibility:public Kuramoto' --jq .total_count
```

The second command should print the manifest row whose SHA-256 begins `0ffb1ee7f50b4f12`, the third should
print 207,201, and the fourth should print 0 — that 0 is the read §8 item 7 cites. A companion paper,
`quantum-qudit-base20-resonance-mechanics-paper.pdf` (212,064 B,
manifest SHA-256 beginning `8150c651f19ef12e`), carries the amplitude half of the argument in §4.

Not public at read date, and therefore not reproducible by a third party: the ISA specification, the kernel
lattice source, the ABI header, the ring-3 probe, the boot log quoted in §4, and the lattice documentation
set whose term counts are given in §1. `github.com/aevov/qlvm` and
`github.com/aevov/lattice-computing-docs` both answer 404 to an anonymous request. Everything in §3 through
§6 that cites a path and a line number is cited from the author's own tree, and should be read as
`declared` until those files are released.

## 10. What would defeat this paper

1. A published system that satisfies all four SEC conditions on a binary alphabet, with the mirror ratio
   shown to move when the substrate is perturbed and not when the measuring library is perturbed. That
   defeats §2.2, the step that decides the rest: if a predicate computed above the representation can
   satisfy SEC-1, then no condition in paper 02 requires anything of a substrate.
2. A demonstration that `lattice_mirror_constant()`'s heuristic and the stated inner product agree within a
   declared tolerance. That would raise SEC-1 from declared without any further change to the stack — and
   until it is done, the name in the kernel overstates what the function computes.
3. Any base-20 arithmetic in a running host. If the level operations stay `uint32` additions, then the ISA
   is a base-20 document executed by a binary machine, and §5's conclusion — that the physics argument
   applies to the specified machine rather than the shipped one — becomes the whole story rather than a
   transitional one.

## 11. Reading this with the rest of the set

[paper 02](02-lbm-qualification-conditions.md) gives the conditions, [paper 03](03-eeg-derived-systems-and-the-large-brain-model-label.md)
applies them to a class that fails at the alphabet, [paper 04](04-quantum-resonance-sentience-continuum.md)
dates the stages, and [paper 05](05-october-2024-public-intent-record.md) supplies the earliest third-party
record of the intent, which is the mesh-and-verified-computation half and not the condition set. This paper
is ordered between 02 and 03: it is the reason the test in 02 is a test of a machine, and the reason the failure in
03 is a failure of substrate rather than of quality.
