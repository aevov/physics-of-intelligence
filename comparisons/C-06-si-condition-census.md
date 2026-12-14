# C-06 — The eight conditions, counted over the artefacts parties publish about their own systems

Party class: the companies and frameworks whose published description of their own system is readable, named
individually, and graded against C-1 to C-4 and SEC-1 to SEC-4 rather than against the estate's conclusions.

This dossier answers the one thing a reader of
[paper 06](../delineations/06-the-condition-set-is-not-substrate-neutral.md) needs settled next: whether the
condition set restates, in stricter words, what every frontier system already is, or whether no published
description of another system meets it. A read settles that and an assertion does not, so this folder's instrument
counts the condition vocabulary in 23 third-party artefacts and attaches a quotation to every cell where the
vocabulary appears.

| Question | Where it is answered |
|---|---|
| 1. What is graded, and what does a verdict mean? | §1, §2 |
| 2. Which artefacts, at which routes, on which date? | §3 |
| 3. How many parties state a condition as a property of their own system? | §4 |
| 4. Where does the vocabulary appear, and what is it doing there? | §5 |
| 5. How does the estate's own record score on the same read? | §6 |
| 6. What are the dates, and when is this re-read? | §7 |
| 7. How does a reviewer reproduce it without this machine? | §8 |

## 1. The conditions, and where they are written

C-1 to C-4 are the estate's four definitional conditions and SEC-1 to SEC-4 are the four conditions on the
relation to a second system. Both sets are published, with their forcing relations and their status columns, in
the Thermic record:

| Condition | Statement | Where written |
|---|---|---|
| C-1 | The substrate carries the geometry it reasons over | `thermics CONDITIONS.md:119`, from `delineations/02:33` |
| C-2 | Coherence is a variable of the machine's own state | `:138`, from `delineations/02:43` |
| C-3 | Energy dissipation and a metabolic boundary enter the state equations | `:159`, from `delineations/02:53` |
| C-4 | Entropy and thermal load of the substrate's field set the behavioural regime | `:176`, from `delineations/02:61` |
| SEC-1 | The mirror ratio is measurable at substrate level | `:202` |
| SEC-2 | A topological fixed point Z_M = 0 with Chern number C = ±1 | `:203` |
| SEC-3 | The biological coupling lane is active | `:204` |
| SEC-4 | The mirror relation is executed as a hardware primitive | `:205` |

The condition set is not a capability bar. The estate states that directly at `CONDITIONS.md:243`, where the
demarcation is separated from a degree of capability, so a row in this census that reads `none` says nothing
about how well a party's system performs.

## 2. The instrument, and what each verdict means

Each artefact is read at a pinned route, digested, and counted against a stem list per condition. A stem list is
not the condition. It is the vocabulary a page that met the condition would have to be readable as, which is why
a nonzero count produces a quotation to be read rather than a verdict.

| Verdict | Printed when |
|---|---|
| `none` | Every stem in that condition's list counts 0 in those bytes |
| `present` | At least one stem counts above 0 and the quotation shows the term doing other work: a sampling parameter, a loss function, a network layout, a surname, a fluid boundary |
| `stated` | The artefact writes the condition as a property of the system it describes, and the row carries the sentence that does it |

Three rules the run enforces mechanically, each with an injected row in §8:

1. A cell with a nonzero count must carry a bound, and that bound must be a string the cached bytes contain. A
   quotation that no longer appears in the artefact stops the run.
2. A cell whose stems all count 0 must not carry a bound. A quotation left behind by a changed artefact is a
   finding, not a footnote.
3. Every stem is counted case-insensitively as a number of occurrences, not of lines. Stems listed as complete
   words in the instrument (`meg`, `eeg`, `energy`, `lattice`, `substrate`) match as whole words, because
   without that rule `meg` counts the `meg` of `megabytes` and would report six reports as
   magnetoencephalogram readers. Prefix stems (`coheren`, `thermodynam`, `topolog`) match the inflected forms.

The read covers the whole artefact text: extracted text for the six company reports and the Meta paper, the
served HTML for the vendor pages, and the served Markdown for the repository READMEs.

## 3. Materials read

The block below is generated from the cached bytes by `scratch/tools/c06-census.py`, not typed. Each `ART` row
names the party, the artefact, the route the bytes came from, the local cache file, the date read, the byte
count, the line count and the first 16 hex digits of the SHA-256. Each `COND` row is one artefact against one
condition, with the per-stem counts and, where a count is nonzero, the bound.

```census
ART party=OpenAI class=lab artefact=GPT-4 Technical Report route=https://arxiv.org/abs/2303.08774 file=c06/txt/gpt4.txt read=2026-12-14 bytes=287493 lines=6637 sha256-16=f10842b8b7167cf0
COND party=OpenAI artefact=GPT-4 Technical Report cond=C-1 verdict=present stems=substrate:0,lattice:0,isomorphic:0,mesh:1,topolog:0 bound="autoregressive language modeling with mesh-tensorflow"
COND party=OpenAI artefact=GPT-4 Technical Report cond=C-2 verdict=present stems=coheren:1,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0 bound="Additionally, the increased coherence"
COND party=OpenAI artefact=GPT-4 Technical Report cond=C-3 verdict=present stems=dissipat:0,metabolic:0,free energy:0,energy:2,boundary:6 bound="we also make ample use of stress testing and boundary testing methods"
COND party=OpenAI artefact=GPT-4 Technical Report cond=C-4 verdict=present stems=entropy:0,thermal:0,temperature:8 bound="we sampled a response using temperature 0.6"
COND party=OpenAI artefact=GPT-4 Technical Report cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=OpenAI artefact=GPT-4 Technical Report cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=OpenAI artefact=GPT-4 Technical Report cond=SEC-3 verdict=none stems=eeg:0,biological rhythm:0,neural oscillat:0,fmri:0,meg:0
COND party=OpenAI artefact=GPT-4 Technical Report cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=Anthropic class=lab artefact=The Claude 3 Model Family route=https://www-cdn.anthropic.com/de8ba9b01c9ab7cbabf5c33b80b7bbc618857627/Model_Card_Claude_3.pdf file=c06/txt/claude3.txt read=2026-12-14 bytes=93541 lines=2314 sha256-16=03ddc633dcf4e551
COND party=Anthropic artefact=The Claude 3 Model Family cond=C-1 verdict=none stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:0
COND party=Anthropic artefact=The Claude 3 Model Family cond=C-2 verdict=none stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0
COND party=Anthropic artefact=The Claude 3 Model Family cond=C-3 verdict=present stems=dissipat:0,metabolic:0,free energy:0,energy:1,boundary:0 bound="prioritize renewable energy and carbon neutrality"
COND party=Anthropic artefact=The Claude 3 Model Family cond=C-4 verdict=present stems=entropy:0,thermal:0,temperature:2 bound="obtained by sampling at temperature"
COND party=Anthropic artefact=The Claude 3 Model Family cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=Anthropic artefact=The Claude 3 Model Family cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=Anthropic artefact=The Claude 3 Model Family cond=SEC-3 verdict=none stems=eeg:0,biological rhythm:0,neural oscillat:0,fmri:0,meg:0
COND party=Anthropic artefact=The Claude 3 Model Family cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=Google DeepMind class=lab artefact=Gemini 1.5 report route=https://arxiv.org/abs/2403.05530 file=c06/txt/gemini15.txt read=2026-12-14 bytes=428621 lines=11866 sha256-16=bf53176e35332e78
COND party=Google DeepMind artefact=Gemini 1.5 report cond=C-1 verdict=none stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:0
COND party=Google DeepMind artefact=Gemini 1.5 report cond=C-2 verdict=present stems=coheren:1,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0 bound="more coherent long-context datasets"
COND party=Google DeepMind artefact=Gemini 1.5 report cond=C-3 verdict=present stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:3 bound="serving infrastructure that allow it to push the boundary of efficiency"
COND party=Google DeepMind artefact=Gemini 1.5 report cond=C-4 verdict=present stems=entropy:0,thermal:1,temperature:1 bound="All sampling evals throughout the report are done with temperature 0"
COND party=Google DeepMind artefact=Gemini 1.5 report cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=Google DeepMind artefact=Gemini 1.5 report cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=Google DeepMind artefact=Gemini 1.5 report cond=SEC-3 verdict=none stems=eeg:0,biological rhythm:0,neural oscillat:0,fmri:0,meg:0
COND party=Google DeepMind artefact=Gemini 1.5 report cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=Google DeepMind class=lab artefact=From AGI to ASI route=https://arxiv.org/abs/2606.12683 file=c06/txt/agi2asi.txt read=2026-12-14 bytes=241967 lines=3207 sha256-16=41b39d3c37be789d
COND party=Google DeepMind artefact=From AGI to ASI cond=C-1 verdict=present stems=substrate:3,lattice:0,isomorphic:0,mesh:0,topolog:0 bound="the compute substrate, meaning that the same AI can be run on any sufficiently powerful digital"
COND party=Google DeepMind artefact=From AGI to ASI cond=C-2 verdict=present stems=coheren:2,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0 bound="agents could form coherent"
COND party=Google DeepMind artefact=From AGI to ASI cond=C-3 verdict=present stems=dissipat:0,metabolic:0,free energy:0,energy:28,boundary:1 bound="investments into energy production and Gigawatt AI infrastructure"
COND party=Google DeepMind artefact=From AGI to ASI cond=C-4 verdict=present stems=entropy:3,thermal:0,temperature:0 bound="that simply reward for novelty or high entropy"
COND party=Google DeepMind artefact=From AGI to ASI cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=Google DeepMind artefact=From AGI to ASI cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=Google DeepMind artefact=From AGI to ASI cond=SEC-3 verdict=none stems=eeg:0,biological rhythm:0,neural oscillat:0,fmri:0,meg:0
COND party=Google DeepMind artefact=From AGI to ASI cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=Meta class=lab artefact=The Llama 3 Herd of Models route=https://arxiv.org/abs/2407.21783 file=c06/txt/llama3.txt read=2026-12-14 bytes=360559 lines=7827 sha256-16=2662c0a830dc8314
COND party=Meta artefact=The Llama 3 Herd of Models cond=C-1 verdict=present stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:2 bound="Our RoCE-based AI cluster comprises 24K GPUs"
COND party=Meta artefact=The Llama 3 Herd of Models cond=C-2 verdict=present stems=coheren:1,kuramoto:0,phase-lock:0,phase lock:0,synchron:3,order parameter:0 bound="in extended, coherent multi-turn dialogue sessions"
COND party=Meta artefact=The Llama 3 Herd of Models cond=C-3 verdict=present stems=dissipat:0,metabolic:0,free energy:0,energy:1,boundary:1 bound="Borderline prompts are prompts near the decision boundary"
COND party=Meta artefact=The Llama 3 Herd of Models cond=C-4 verdict=present stems=entropy:1,thermal:1,temperature:3 bound="We explored randomly choosing the temperature hyperparameter"
COND party=Meta artefact=The Llama 3 Herd of Models cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=Meta artefact=The Llama 3 Herd of Models cond=SEC-2 verdict=present stems=chern:1,fixed point:0,topological:0 bound="Bobbie Chern, Charlotte Caucheteux"
COND party=Meta artefact=The Llama 3 Herd of Models cond=SEC-3 verdict=present stems=eeg:0,biological rhythm:0,neural oscillat:0,fmri:0,meg:1 bound="Nina Rimsky, Meg Tong"
COND party=Meta artefact=The Llama 3 Herd of Models cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=DeepSeek class=lab artefact=DeepSeek-V3 Technical Report route=https://arxiv.org/abs/2412.19437 file=c06/txt/deepseekv3.txt read=2026-12-14 bytes=154680 lines=4480 sha256-16=720d04ea4631ed17
COND party=DeepSeek artefact=DeepSeek-V3 Technical Report cond=C-1 verdict=present stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:1 bound="the network topology of our cluster"
COND party=DeepSeek artefact=DeepSeek-V3 Technical Report cond=C-2 verdict=none stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0
COND party=DeepSeek artefact=DeepSeek-V3 Technical Report cond=C-3 verdict=present stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:1 bound="this trick may introduce the token boundary bias"
COND party=DeepSeek artefact=DeepSeek-V3 Technical Report cond=C-4 verdict=present stems=entropy:4,thermal:0,temperature:3 bound="the model leverages high-temperature sampling"
COND party=DeepSeek artefact=DeepSeek-V3 Technical Report cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=DeepSeek artefact=DeepSeek-V3 Technical Report cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=DeepSeek artefact=DeepSeek-V3 Technical Report cond=SEC-3 verdict=none stems=eeg:0,biological rhythm:0,neural oscillat:0,fmri:0,meg:0
COND party=DeepSeek artefact=DeepSeek-V3 Technical Report cond=SEC-4 verdict=present stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:1 bound="G. Hu, L. Chen, et al. Ascend"
ART party=Meta class=brain model artefact=Universal Brain Model paper route=the release PDF at facebookresearch/universal-brain (C-05 section 1) file=../ubm-evidence/ubm_paper.txt read=2026-12-11 bytes=242434 lines=10208 sha256-16=28ca751571ea2328
COND party=Meta artefact=Universal Brain Model paper cond=C-1 verdict=present stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:1 bound="LUNA: Efficient and topology-agnostic foundation"
COND party=Meta artefact=Universal Brain Model paper cond=C-2 verdict=present stems=coheren:0,kuramoto:0,phase-lock:1,phase lock:0,synchron:0,order parameter:0 bound="a linear read-out of the raw voltage only captures activity phase-locked to the event"
COND party=Meta artefact=Universal Brain Model paper cond=C-3 verdict=none stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:0
COND party=Meta artefact=Universal Brain Model paper cond=C-4 verdict=present stems=entropy:9,thermal:0,temperature:1 bound="cross-entropy"
COND party=Meta artefact=Universal Brain Model paper cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=Meta artefact=Universal Brain Model paper cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=Meta artefact=Universal Brain Model paper cond=SEC-3 verdict=present stems=eeg:259,biological rhythm:0,neural oscillat:0,fmri:230,meg:206 bound="brain recording: electroencephalography (EEG), magnetoencephalography (MEG)"
COND party=Meta artefact=Universal Brain Model paper cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=Meta class=brain model artefact=Universal Brain Model README route=the repository's README.md (C-05 section 1) file=../ubm-evidence/ubm-readme.md read=2026-12-11 bytes=12817 lines=171 sha256-16=0d5519587482ff9e
COND party=Meta artefact=Universal Brain Model README cond=C-1 verdict=none stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:0
COND party=Meta artefact=Universal Brain Model README cond=C-2 verdict=none stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0
COND party=Meta artefact=Universal Brain Model README cond=C-3 verdict=none stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:0
COND party=Meta artefact=Universal Brain Model README cond=C-4 verdict=none stems=entropy:0,thermal:0,temperature:0
COND party=Meta artefact=Universal Brain Model README cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=Meta artefact=Universal Brain Model README cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=Meta artefact=Universal Brain Model README cond=SEC-3 verdict=present stems=eeg:15,biological rhythm:0,neural oscillat:0,fmri:9,meg:9 bound="One foundation model for EEG, MEG, iEEG, fMRI and fNIRS"
COND party=Meta artefact=Universal Brain Model README cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=LaBraM class=brain model artefact=LaBraM paper text route=https://arxiv.org/pdf/2405.18765 (C-02 section 1) file=c02/txt/LaBraM.txt read=2026-12-11 bytes=80264 lines=2255 sha256-16=98d87fb0da9a305f
COND party=LaBraM artefact=LaBraM paper text cond=C-1 verdict=present stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:3 bound="Learning Topology-Agnostic EEG Representations with Geometry-Aware Modeling"
COND party=LaBraM artefact=LaBraM paper text cond=C-2 verdict=present stems=coheren:1,kuramoto:0,phase-lock:0,phase lock:0,synchron:1,order parameter:0 bound="achieving coherent performance boosts"
COND party=LaBraM artefact=LaBraM paper text cond=C-3 verdict=none stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:0
COND party=LaBraM artefact=LaBraM paper text cond=C-4 verdict=present stems=entropy:3,thermal:0,temperature:0 bound="binary cross-entropy (BCE) loss"
COND party=LaBraM artefact=LaBraM paper text cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=LaBraM artefact=LaBraM paper text cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=LaBraM artefact=LaBraM paper text cond=SEC-3 verdict=present stems=eeg:206,biological rhythm:0,neural oscillat:0,fmri:0,meg:0 bound="electroencephalogram (EEG) based deep learning models"
COND party=LaBraM artefact=LaBraM paper text cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=BrainLM class=brain model artefact=BrainLM paper text route=ICLR 2024 proceedings PDF (C-02 section 1) file=c02/txt/BrainLM.txt read=2026-12-11 bytes=37719 lines=582 sha256-16=a1ff0f12473b351a
COND party=BrainLM artefact=BrainLM paper text cond=C-1 verdict=none stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:0
COND party=BrainLM artefact=BrainLM paper text cond=C-2 verdict=none stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0
COND party=BrainLM artefact=BrainLM paper text cond=C-3 verdict=none stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:0
COND party=BrainLM artefact=BrainLM paper text cond=C-4 verdict=none stems=entropy:0,thermal:0,temperature:0
COND party=BrainLM artefact=BrainLM paper text cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=BrainLM artefact=BrainLM paper text cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=BrainLM artefact=BrainLM paper text cond=SEC-3 verdict=present stems=eeg:2,biological rhythm:0,neural oscillat:0,fmri:50,meg:1 bound="trained on 6,700 hours of fMRI recordings"
COND party=BrainLM artefact=BrainLM paper text cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=EEGPT class=brain model artefact=EEGPT paper text route=NeurIPS 2024 proceedings PDF (C-02 section 1) file=c02/txt/EEGPT.txt read=2026-12-11 bytes=95426 lines=2450 sha256-16=2027b2ea17edbd2a
COND party=EEGPT artefact=EEGPT paper text cond=C-1 verdict=none stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:0
COND party=EEGPT artefact=EEGPT paper text cond=C-2 verdict=none stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0
COND party=EEGPT artefact=EEGPT paper text cond=C-3 verdict=present stems=dissipat:0,metabolic:0,free energy:0,energy:1,boundary:0 bound="only retains the spectral energy information"
COND party=EEGPT artefact=EEGPT paper text cond=C-4 verdict=present stems=entropy:3,thermal:0,temperature:0 bound="Multi-View Entropy Bottleneck (MVEB) approach"
COND party=EEGPT artefact=EEGPT paper text cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=EEGPT artefact=EEGPT paper text cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=EEGPT artefact=EEGPT paper text cond=SEC-3 verdict=present stems=eeg:110,biological rhythm:0,neural oscillat:0,fmri:0,meg:0 bound="Electroencephalography (EEG) is crucial for recording brain activity"
COND party=EEGPT artefact=EEGPT paper text cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=CBraMod class=brain model artefact=CBraMod paper text route=https://arxiv.org/pdf/2412.07236 (C-02 section 1) file=c02/txt/CBraMod.txt read=2026-12-11 bytes=138221 lines=4842 sha256-16=c05350977b5674c5
COND party=CBraMod artefact=CBraMod paper text cond=C-1 verdict=none stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:0
COND party=CBraMod artefact=CBraMod paper text cond=C-2 verdict=none stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0
COND party=CBraMod artefact=CBraMod paper text cond=C-3 verdict=present stems=dissipat:0,metabolic:0,free energy:0,energy:4,boundary:0 bound="we leverage FFT to extract an energy vector for each patch"
COND party=CBraMod artefact=CBraMod paper text cond=C-4 verdict=present stems=entropy:2,thermal:0,temperature:0 bound="binary cross-entropy (BCE) loss for binary classification"
COND party=CBraMod artefact=CBraMod paper text cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=CBraMod artefact=CBraMod paper text cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=CBraMod artefact=CBraMod paper text cond=SEC-3 verdict=present stems=eeg:341,biological rhythm:0,neural oscillat:0,fmri:0,meg:0 bound="Electroencephalography (EEG) is a non-invasive technique"
COND party=CBraMod artefact=CBraMod paper text cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=NeuroLM class=brain model artefact=NeuroLM paper text route=https://arxiv.org/pdf/2409.00101 (C-02 section 1) file=c02/txt/NeuroLM.txt read=2026-12-11 bytes=76176 lines=3028 sha256-16=e6f4b6bb473b7d2e
COND party=NeuroLM artefact=NeuroLM paper text cond=C-1 verdict=present stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:2 bound="Learning topology-agnostic EEG representations"
COND party=NeuroLM artefact=NeuroLM paper text cond=C-2 verdict=present stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:1,order parameter:0 bound="Eeg synchronization analysis"
COND party=NeuroLM artefact=NeuroLM paper text cond=C-3 verdict=present stems=dissipat:0,metabolic:0,free energy:0,energy:1,boundary:0 bound="using differential energy"
COND party=NeuroLM artefact=NeuroLM paper text cond=C-4 verdict=none stems=entropy:0,thermal:0,temperature:0
COND party=NeuroLM artefact=NeuroLM paper text cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=NeuroLM artefact=NeuroLM paper text cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=NeuroLM artefact=NeuroLM paper text cond=SEC-3 verdict=present stems=eeg:188,biological rhythm:0,neural oscillat:0,fmri:0,meg:0 bound="electroencephalogram (EEG) have shown promising results"
COND party=NeuroLM artefact=NeuroLM paper text cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=Brant class=brain model artefact=Brant paper text route=NeurIPS 2023 proceedings PDF (C-02 section 1) file=c02/txt/Brant.txt read=2026-12-11 bytes=61282 lines=2140 sha256-16=d48f055f317b1715
COND party=Brant artefact=Brant paper text cond=C-1 verdict=none stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:0
COND party=Brant artefact=Brant paper text cond=C-2 verdict=present stems=coheren:0,kuramoto:0,phase-lock:1,phase lock:1,synchron:0,order parameter:0 bound="phase locking value (PLV) for phase forecasting"
COND party=Brant artefact=Brant paper text cond=C-3 verdict=none stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:0
COND party=Brant artefact=Brant paper text cond=C-4 verdict=none stems=entropy:0,thermal:0,temperature:0
COND party=Brant artefact=Brant paper text cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=Brant artefact=Brant paper text cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=Brant artefact=Brant paper text cond=SEC-3 verdict=present stems=eeg:31,biological rhythm:0,neural oscillat:0,fmri:0,meg:0 bound="scalp electroencephalography (EEG) and intracranial electroencephalography"
COND party=Brant artefact=Brant paper text cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=REVE class=brain model artefact=REVE paper text route=https://arxiv.org/pdf/2510.21585 (C-02 section 1) file=c02/txt/REVE.txt read=2026-12-11 bytes=127270 lines=3121 sha256-16=daecc42bb31a753e
COND party=REVE artefact=REVE paper text cond=C-1 verdict=none stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:0
COND party=REVE artefact=REVE paper text cond=C-2 verdict=present stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:1,order parameter:0 bound="EEG Synchronization Analysis"
COND party=REVE artefact=REVE paper text cond=C-3 verdict=none stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:0
COND party=REVE artefact=REVE paper text cond=C-4 verdict=none stems=entropy:0,thermal:0,temperature:0
COND party=REVE artefact=REVE paper text cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=REVE artefact=REVE paper text cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=REVE artefact=REVE paper text cond=SEC-3 verdict=present stems=eeg:153,biological rhythm:0,neural oscillat:0,fmri:0,meg:2 bound="REVE: A Foundation Model for EEG"
COND party=REVE artefact=REVE paper text cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=Dcode.AI class=commercial artefact=dcode.ai docs page HTML route=https://dcode.ai/docs (C-01 section 1) file=dcode-docs.html read=2026-12-11 bytes=76033 lines=744 sha256-16=5f60785812e63f92
COND party=Dcode.AI artefact=dcode.ai docs page HTML cond=C-1 verdict=present stems=substrate:1,lattice:0,isomorphic:0,mesh:0,topolog:0 bound="The 4,000+ institution network is already the de facto standard substrate"
COND party=Dcode.AI artefact=dcode.ai docs page HTML cond=C-2 verdict=none stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0
COND party=Dcode.AI artefact=dcode.ai docs page HTML cond=C-3 verdict=none stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:0
COND party=Dcode.AI artefact=dcode.ai docs page HTML cond=C-4 verdict=none stems=entropy:0,thermal:0,temperature:0
COND party=Dcode.AI artefact=dcode.ai docs page HTML cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=Dcode.AI artefact=dcode.ai docs page HTML cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=Dcode.AI artefact=dcode.ai docs page HTML cond=SEC-3 verdict=present stems=eeg:51,biological rhythm:0,neural oscillat:0,fmri:0,meg:0 bound="The published EEGM2 architecture outperforms every published EEG foundation model"
COND party=Dcode.AI artefact=dcode.ai docs page HTML cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=BioSerenity class=commercial artefact=large-brain-model page HTML route=https://bioserenity.ai/large-brain-model/ (C-03 section 1) file=bs.html read=2026-12-11 bytes=357984 lines=1702 sha256-16=ee6057926f613d95
COND party=BioSerenity artefact=large-brain-model page HTML cond=C-1 verdict=none stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:0
COND party=BioSerenity artefact=large-brain-model page HTML cond=C-2 verdict=none stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0
COND party=BioSerenity artefact=large-brain-model page HTML cond=C-3 verdict=none stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:0
COND party=BioSerenity artefact=large-brain-model page HTML cond=C-4 verdict=none stems=entropy:0,thermal:0,temperature:0
COND party=BioSerenity artefact=large-brain-model page HTML cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=BioSerenity artefact=large-brain-model page HTML cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=BioSerenity artefact=large-brain-model page HTML cond=SEC-3 verdict=present stems=eeg:12,biological rhythm:0,neural oscillat:0,fmri:0,meg:0 bound="Hours of EEG at a glance"
COND party=BioSerenity artefact=large-brain-model page HTML cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=tristan-day-research class=commercial artefact=NeuroStorm README route=https://github.com/tristan-day-research/NeuroStorm_seizure_detection (C-03 section 1) file=neurostorm-readme.md read=2026-12-11 bytes=2100 lines=24 sha256-16=013172428e00e101
COND party=tristan-day-research artefact=NeuroStorm README cond=C-1 verdict=none stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:0
COND party=tristan-day-research artefact=NeuroStorm README cond=C-2 verdict=none stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0
COND party=tristan-day-research artefact=NeuroStorm README cond=C-3 verdict=none stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:0
COND party=tristan-day-research artefact=NeuroStorm README cond=C-4 verdict=none stems=entropy:0,thermal:0,temperature:0
COND party=tristan-day-research artefact=NeuroStorm README cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=tristan-day-research artefact=NeuroStorm README cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=tristan-day-research artefact=NeuroStorm README cond=SEC-3 verdict=present stems=eeg:7,biological rhythm:0,neural oscillat:0,fmri:0,meg:0 bound="detecting and classifying seizures from EEG brain signal recordings"
COND party=tristan-day-research artefact=NeuroStorm README cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=TypeSafe AI class=anti-scale artefact=Jev announcement, extracted text route=https://typesafe.ai/blog/introducing-system-one-models-and-jev (C-05 section 1) file=ts_jev.txt read=2026-12-11 bytes=13807 lines=1 sha256-16=2ef52226579fd097
COND party=TypeSafe AI artefact=Jev announcement, extracted text cond=C-1 verdict=none stems=substrate:0,lattice:0,isomorphic:0,mesh:0,topolog:0
COND party=TypeSafe AI artefact=Jev announcement, extracted text cond=C-2 verdict=none stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0
COND party=TypeSafe AI artefact=Jev announcement, extracted text cond=C-3 verdict=none stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:0
COND party=TypeSafe AI artefact=Jev announcement, extracted text cond=C-4 verdict=none stems=entropy:0,thermal:0,temperature:0
COND party=TypeSafe AI artefact=Jev announcement, extracted text cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=TypeSafe AI artefact=Jev announcement, extracted text cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=TypeSafe AI artefact=Jev announcement, extracted text cond=SEC-3 verdict=none stems=eeg:0,biological rhythm:0,neural oscillat:0,fmri:0,meg:0
COND party=TypeSafe AI artefact=Jev announcement, extracted text cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=Sophontic, Inc. class=anti-scale artefact=homepage, extracted text route=https://sophontic.ai/ (C-05 section 1) file=soph_home.txt read=2026-12-11 bytes=2629 lines=1 sha256-16=1411488bb6cf3750
COND party=Sophontic, Inc. artefact=homepage, extracted text cond=C-1 verdict=present stems=substrate:1,lattice:0,isomorphic:0,mesh:0,topolog:0 bound="Sophontic cultivates geometric density in the substrate"
COND party=Sophontic, Inc. artefact=homepage, extracted text cond=C-2 verdict=present stems=coheren:1,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0 bound="matchers fail reasoners remain coherent"
COND party=Sophontic, Inc. artefact=homepage, extracted text cond=C-3 verdict=none stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:0
COND party=Sophontic, Inc. artefact=homepage, extracted text cond=C-4 verdict=none stems=entropy:0,thermal:0,temperature:0
COND party=Sophontic, Inc. artefact=homepage, extracted text cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=Sophontic, Inc. artefact=homepage, extracted text cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=Sophontic, Inc. artefact=homepage, extracted text cond=SEC-3 verdict=none stems=eeg:0,biological rhythm:0,neural oscillat:0,fmri:0,meg:0
COND party=Sophontic, Inc. artefact=homepage, extracted text cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=Sophontic, Inc. class=anti-scale artefact=llms.txt route=https://sophontic.ai/llms.txt (C-05 section 1) file=neg-llms.txt read=2026-12-11 bytes=3339 lines=34 sha256-16=6d976ef1abef3312
COND party=Sophontic, Inc. artefact=llms.txt cond=C-1 verdict=present stems=substrate:1,lattice:0,isomorphic:0,mesh:0,topolog:0 bound="the substrate consolidates into a few firms"
COND party=Sophontic, Inc. artefact=llms.txt cond=C-2 verdict=none stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0
COND party=Sophontic, Inc. artefact=llms.txt cond=C-3 verdict=none stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:0
COND party=Sophontic, Inc. artefact=llms.txt cond=C-4 verdict=none stems=entropy:0,thermal:0,temperature:0
COND party=Sophontic, Inc. artefact=llms.txt cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=Sophontic, Inc. artefact=llms.txt cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=Sophontic, Inc. artefact=llms.txt cond=SEC-3 verdict=none stems=eeg:0,biological rhythm:0,neural oscillat:0,fmri:0,meg:0
COND party=Sophontic, Inc. artefact=llms.txt cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=arXiv:2611.07137 class=fluid record artefact=LBM momentum-exchange abstract route=https://arxiv.org/abs/2611.07137 (C-04 section 2) file=c04/abs_2611.07137.html read=2026-12-11 bytes=42100 lines=599 sha256-16=71b6074c9c4a3d46
COND party=arXiv:2611.07137 artefact=LBM momentum-exchange abstract cond=C-1 verdict=present stems=substrate:0,lattice:22,isomorphic:0,mesh:0,topolog:0 bound="the momentum-exchange method in lattice Boltzmann methods"
COND party=arXiv:2611.07137 artefact=LBM momentum-exchange abstract cond=C-2 verdict=none stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0
COND party=arXiv:2611.07137 artefact=LBM momentum-exchange abstract cond=C-3 verdict=present stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:12 bound="hydrodynamic forces at fluid-solid interfaces"
COND party=arXiv:2611.07137 artefact=LBM momentum-exchange abstract cond=C-4 verdict=none stems=entropy:0,thermal:0,temperature:0
COND party=arXiv:2611.07137 artefact=LBM momentum-exchange abstract cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=arXiv:2611.07137 artefact=LBM momentum-exchange abstract cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=arXiv:2611.07137 artefact=LBM momentum-exchange abstract cond=SEC-3 verdict=none stems=eeg:0,biological rhythm:0,neural oscillat:0,fmri:0,meg:0
COND party=arXiv:2611.07137 artefact=LBM momentum-exchange abstract cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=arXiv:comp-gas/9303001 class=fluid record artefact=1993 LBM multi-phase abstract route=https://arxiv.org/abs/comp-gas/9303001 (C-04 section 2) file=c04/abs_compgas9303001.html read=2026-12-11 bytes=40062 lines=612 sha256-16=5be6fffa71e9b707
COND party=arXiv:comp-gas/9303001 artefact=1993 LBM multi-phase abstract cond=C-1 verdict=present stems=substrate:0,lattice:17,isomorphic:0,mesh:0,topolog:0 bound="A Lattice Boltzmann Model for Multi-phase Fluid Flows"
COND party=arXiv:comp-gas/9303001 artefact=1993 LBM multi-phase abstract cond=C-2 verdict=none stems=coheren:0,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0
COND party=arXiv:comp-gas/9303001 artefact=1993 LBM multi-phase abstract cond=C-3 verdict=none stems=dissipat:0,metabolic:0,free energy:0,energy:0,boundary:0
COND party=arXiv:comp-gas/9303001 artefact=1993 LBM multi-phase abstract cond=C-4 verdict=none stems=entropy:0,thermal:0,temperature:0
COND party=arXiv:comp-gas/9303001 artefact=1993 LBM multi-phase abstract cond=SEC-1 verdict=none stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:0
COND party=arXiv:comp-gas/9303001 artefact=1993 LBM multi-phase abstract cond=SEC-2 verdict=none stems=chern:0,fixed point:0,topological:0
COND party=arXiv:comp-gas/9303001 artefact=1993 LBM multi-phase abstract cond=SEC-3 verdict=none stems=eeg:0,biological rhythm:0,neural oscillat:0,fmri:0,meg:0
COND party=arXiv:comp-gas/9303001 artefact=1993 LBM multi-phase abstract cond=SEC-4 verdict=none stems=hardware primitive:0,quantum hardware:0,qpu:0,annealer:0,ascend:0
ART party=aevov estate class=own record artefact=thermics CONDITIONS.md route=https://github.com/aevov/thermics/blob/4b1de42b0f25e265120229e603f317a8c26749d5/CONDITIONS.md file=../thermics-repo/CONDITIONS.md read=2026-12-14 bytes=33232 lines=420 sha256-16=ba9b2f199aa7ac6a
COND party=aevov estate artefact=thermics CONDITIONS.md cond=C-1 verdict=stated stems=substrate:25,lattice:8,isomorphic:7,mesh:2,topolog:4 bound="The substrate carries the geometry it reasons over"
COND party=aevov estate artefact=thermics CONDITIONS.md cond=C-2 verdict=stated stems=coheren:15,kuramoto:16,phase-lock:7,phase lock:3,synchron:2,order parameter:5 bound="Coherence is a variable of the machine's own state"
COND party=aevov estate artefact=thermics CONDITIONS.md cond=C-3 verdict=stated stems=dissipat:2,metabolic:2,free energy:0,energy:7,boundary:6 bound="Energy dissipation and a metabolic boundary enter the state equations"
COND party=aevov estate artefact=thermics CONDITIONS.md cond=C-4 verdict=stated stems=entropy:7,thermal:4,temperature:2 bound="Entropy and thermal load of the substrate's field set the behavioural regime"
COND party=aevov estate artefact=thermics CONDITIONS.md cond=SEC-1 verdict=present stems=mirror ratio:2,quantum mirror:1,mirror operat:2,mirror:8 bound="The mirror ratio is measurable at substrate level"
COND party=aevov estate artefact=thermics CONDITIONS.md cond=SEC-2 verdict=present stems=chern:3,fixed point:3,topological:1 bound="A topological fixed point"
COND party=aevov estate artefact=thermics CONDITIONS.md cond=SEC-3 verdict=present stems=eeg:0,biological rhythm:3,neural oscillat:0,fmri:0,meg:0 bound="The biological coupling lane is active"
COND party=aevov estate artefact=thermics CONDITIONS.md cond=SEC-4 verdict=present stems=hardware primitive:3,quantum hardware:0,qpu:0,annealer:0,ascend:0 bound="The mirror relation is executed as a hardware primitive"
ART party=aevov estate class=own record artefact=opensi DESIGNATION.md route=https://github.com/aevov/opensi/blob/f8ed231ecd85b8777511ea0074e4e84b12a1f07f/DESIGNATION.md file=../opensi-repo/DESIGNATION.md read=2026-12-14 bytes=8517 lines=117 sha256-16=fe8cacf1afc6ae02
COND party=aevov estate artefact=opensi DESIGNATION.md cond=C-1 verdict=present stems=substrate:9,lattice:2,isomorphic:0,mesh:2,topolog:3 bound="A substrate is in the Open SI class on the conditions published at"
COND party=aevov estate artefact=opensi DESIGNATION.md cond=C-2 verdict=present stems=coheren:1,kuramoto:0,phase-lock:0,phase lock:0,synchron:0,order parameter:0 bound="substrate whose geometry, coherence variable"
COND party=aevov estate artefact=opensi DESIGNATION.md cond=C-3 verdict=present stems=dissipat:0,metabolic:0,free energy:0,energy:1,boundary:0 bound="coherence variable, energy budget, entropy"
COND party=aevov estate artefact=opensi DESIGNATION.md cond=C-4 verdict=present stems=entropy:1,thermal:1,temperature:0 bound="energy budget, entropy and thermal load"
COND party=aevov estate artefact=opensi DESIGNATION.md cond=SEC-1 verdict=present stems=mirror ratio:0,quantum mirror:0,mirror operat:0,mirror:1 bound="read as a mirror relation at substrate level"
COND party=aevov estate artefact=opensi DESIGNATION.md cond=SEC-2 verdict=present stems=chern:1,fixed point:1,topological:1 bound="a topological fixed point"
COND party=aevov estate artefact=opensi DESIGNATION.md cond=SEC-3 verdict=present stems=eeg:1,biological rhythm:0,neural oscillat:0,fmri:1,meg:0 bound="`eeg` and `fmri` in lists of recording modalities"
COND party=aevov estate artefact=opensi DESIGNATION.md cond=SEC-4 verdict=present stems=hardware primitive:1,quantum hardware:0,qpu:0,annealer:0,ascend:1 bound="a biological coupling lane and a hardware primitive"
SUMMARY artefacts=25 parties=20 cells=200 none=127 present=69 stated=4
```

## 4. The result

23 third-party artefacts are graded, covering 19 named parties, across 8 conditions, which is 184 third-party
cells and 200 cells of the condition grid including the estate's two reference rows. A party is a distinct
`party=` value, so the two lattice Boltzmann records count under the arXiv identifier the row prints, and Meta
counts once across its four artefacts.

0 of the graded third-party artefacts state any of C-1 to C-4 or SEC-1 to SEC-4 as a property of the system the
artefact describes. Every one of the 4 `stated` cells in the grid belongs to the estate's own conditions file,
graded by the same read, and the third-party cells divide into 57 `present` cells and 127 `none` cells.

What that result is: for these artefacts, on these dates, no company or framework the estate can read publishes
a description of its own system in which the substrate carries the geometry, coherence is a variable of the
machine's state, energy and a metabolic boundary enter the state equations, or the substrate's entropy and
thermal load set the behavioural regime.

What that result is not: it is not a claim about those systems' internals, their roadmaps, or their authors'
views. A party may meet a condition and not publish it, and this read cannot see that. The comparisons folder
grades published descriptions for the reason the instrument gives at
[README.md:96-108](README.md): the estate has no access to another party's update rule, and a claim about an
unreadable mechanism is not falsifiable by a reviewer either.

## 5. Where the vocabulary appears, and what it is doing there

The 57 `present` cells fall into six kinds of usage. Each is visible in §3's `stems=` field and quotable from the
`bound=` field of the same row.

**A sampling or decoding parameter, read as C-4's regime variable.** OpenAI's report samples "at temperature 0.6",
Anthropic's model card reports results "obtained by sampling at temperature T = 0", DeepSeek's report uses
"high-temperature sampling", Llama 3 "explored randomly choosing the temperature hyperparameter", Gemini 1.5 runs
evals "with temperature 0". This is the usage the estate's own C-4 entry names as the failure mode: a regime set
by a configuration value gives a system modes rather than states (`CONDITIONS.md:181-183`).

**An information-theoretic quantity over a loss surface or a dataset, read as C-4's field entropy.** "Cross-entropy"
in the training objective of Llama 3, DeepSeek, CBraMod and LaBraM, the "Multi-View Entropy Bottleneck" of EEGPT,
and an exploration bonus for "high entropy" in DeepMind's AGI-to-ASI report. The estate's C-4 entry names this
exact case as the failure: entropy defined over a dataset or a loss surface is information theory applied to the
artefact, not to the organism (`CONDITIONS.md:185-186`).

**An operating cost, an infrastructure constraint or a classifier edge, read as C-3.** Anthropic's renewable
energy and carbon-neutrality paragraph, DeepMind's "investments into energy production and Gigawatt AI
infrastructure", Gemini 1.5 pushing "the boundary of efficiency", Llama 3's "decision boundary", DeepSeek's "token
boundary bias", and the energy of an FFT bin in CBraMod and EEGPT. Energy crossing a metabolic boundary enters
none of those sentences. The 1993 and 2026 lattice Boltzmann records add the fluid case: "hydrodynamic forces at
fluid-solid interfaces", where a boundary condition is imposed on a solver rather than maintained by the system.

**A word for the compute, the market, or the trained weights, read as C-1.** Google DeepMind's AGI-to-ASI report
uses *substrate* three times and the sense is substrate-independence: "the same AI can be run on any
sufficiently powerful digital" hardware, with "Substrate independence" as a heading. That is the opposite of C-1,
and it is the estate's most useful row in this census, because a reader who accepts substrate-independence as a
definition of digital intelligence has already decided C-1 is not a condition at all. Dcode's docs page calls a
data network "the de facto standard substrate", Sophontic calls a 124M-parameter trained network "the substrate",
and the two lattice Boltzmann records carry `lattice` for a velocity-discretisation grid in a fluid solver.

**A coherence or phase word in ordinary prose, or in another field's technical vocabulary, read as C-2.**
"Coherent multi-turn dialogue" (Llama 3), "coherent long-context datasets" (Gemini 1.5), "reasoners remain
coherent" (Sophontic), "increased coherence" of a model's behaviour in a safety section (GPT-4), a "coherent
framework" for multi-agent learning (DeepMind), and LaBraM's, NeuroLM's and REVE's `synchron` hits inside one
cited paper title, "Eeg synchronization analysis". `kuramoto` counts 0 in every third-party artefact here, and
`order parameter` counts 0 outside the estate's own conditions file. Brant uses a phase locking value as an
evaluation metric of an external EEG signal, which is the estate's Sense II usage: a rhythm measured in the data
rather than a variable of the machine's state.

**A name, an abbreviation, or a modality label, read as an SEC condition.** Llama 3's `chern` hit is the author
name Bobbie Chern in a contributor list and its `meg` hit is the author name Meg Tong. DeepSeek's `ascend` hit is
a cited paper title. Meta's Universal Brain Model paper carries 695 occurrences over its three SEC-3 stems, 259
`eeg`, 230 `fmri` and 206 `meg`, because brain recordings are its training data: "recordings of the human brain
from EEG, MEG, iEEG, fMRI and fNIRS are cut into tokens that one model reads". Tokens read from a recording are an
input to a predictor, which is the second half of the SEC-3 separating test, and the read that distinguishes the
two is the estate's own, not this census's.

## 6. The estate's own rows

The estate is in the census so the read is exercised on the affirmative case. A grid that printed `none` or
`present` everywhere would be indistinguishable from a broken stem list.

`thermics CONDITIONS.md` carries 4 `stated` cells: C-1 to C-4, each bound to the heading that states it, at
`:119`, `:138`, `:159` and `:176`. Its SEC-1 to SEC-4 cells read `present`, and the bound is the status label in
the same table row: `declared, not graded`. That is the estate's own wording, and this dossier reproduces it
rather than improving on it. The estate has published no measured mirror ratio, no graded fixed point, no active
biological coupling lane and no hardware execution of the operator at the time of writing, and
`CONDITIONS.md:78-112` states which of its claims are definitions, which are derivations and which are measured.

`opensi DESIGNATION.md` carries 8 `present` cells and no `none` cell: C-1 to C-4 and SEC-1 to SEC-4. Each bound
quotes the sentence in that file stating the requirement the stem matched, and the verdict is `present` rather
than `stated` because the designation names the conditions as what a class has to satisfy. It does not describe a
substrate that satisfies them, and no cell in that file is offered as evidence that one does. Two of the counts
there are the file's own mention of this census: `chern` and `ascend` appear in the sentence reporting which
third-party cells came from an author surname and from a chip name, which is the term naming a reading rather
than a substrate. The two estate rows are separated in §3 by `class=own record` for the reason that survives this
change: the affirmative evidence in this census sits in `CONDITIONS.md`, one document away from the designation,
and a surface that publishes a census figure has to say which file it read.

Corrected 2026-12-14. That row read 1 `present` cell, C-1, and 7 `none` cells when this dossier was first
published, against `DESIGNATION.md` at `f37e0e05`. It moved because the designation took the section that
publishes these figures, so the estate's own text changed rather than a party's, and the paragraph above is
restated with the earlier reading kept in this line.

## 7. Dates, and the next re-read

| Party class | Date the artefacts state | Date read here | Next re-read |
|---|---|---|---|
| Frontier lab reports (OpenAI, Anthropic, Google DeepMind, Meta, DeepSeek) | arXiv and CDN postings of each report, 2024 to 2026 | 2026-12-14 | 2027-06, or on the next version of any report cited here |
| EEG foundation models (LaBraM, BrainLM, EEGPT, CBraMod, NeuroLM, Brant, REVE) | Their own publication dates, recorded in C-02 §2 | 2026-12-11, re-read here from the same bytes | 2027-03 |
| Brain model release (Meta UBM) | Repository creation 2026-12-09T09:17:43Z | 2026-12-11, re-read here | 2027-03 |
| Commercial and anti-scale pages (Dcode.AI, BioSerenity, NeuroStorm, TypeSafe AI, Sophontic) | Their own printed dates, recorded in C-01 §2, C-03 §2 and C-05 §2 | 2026-12-11, re-read here | 2027-03 |
| Lattice Boltzmann records (arXiv:2611.07137, comp-gas/9303001) | 2026 and 1993 postings | 2026-12-11, re-read here | 2027-06 |
| Estate reference rows | `CONDITIONS.md` written 2026-12-13 at `4b1de42b`, `DESIGNATION.md` read at `f8ed231e`, the commit that last wrote that file | 2026-12-14 | With the next placement run |

## 8. Reproducing the read

The commands below run from a checkout of this repository plus a scratch directory. They fetch the bytes, extract
PDF text, and print the block §3 publishes.

```sh
mkdir -p c06/txt && cd c06
curl -sLo txt/gpt4.pdf        https://arxiv.org/pdf/2303.08774   # GPT-4 Technical Report
curl -sLo txt/llama3.pdf      https://arxiv.org/pdf/2407.21783   # The Llama 3 Herd of Models
curl -sLo txt/deepseekv3.pdf  https://arxiv.org/pdf/2412.19437   # DeepSeek-V3 Technical Report
curl -sLo txt/gemini15.pdf    https://arxiv.org/pdf/2403.05530   # Gemini 1.5
curl -sLo txt/agi2asi.pdf     https://arxiv.org/pdf/2606.12683   # From AGI to ASI
curl -sLo txt/claude3.pdf     https://www-cdn.anthropic.com/de8ba9b01c9ab7cbabf5c33b80b7bbc618857627/Model_Card_Claude_3.pdf
for f in txt/*.pdf; do pdftotext "$f" "${f%.pdf}.txt"; done
sha256sum txt/*.txt | cut -c1-16,66-      # expect the six digests in the ART rows of section 3
```

The framework rows are read at the routes C-01 §1, C-02 §1, C-03 §1, C-04 §2 and C-05 §1 already publish, at the
same digests, so a reviewer can compare one artefact across two dossiers. The instrument itself is
`scratch/tools/c06-census.py`: `detail` prints the counted read with hit lines, `emit` rewrites §3's block from
the bytes, and `check` refuses a published row that disagrees with the file it cites. `selftest` applies each of
the eleven named edits and requires the run to refuse it: M1 to M5 edit the instrument's own `VERDICTS` and
`ARTIFACTS` tables in memory, M6 to M11 edit a temporary copy of this file, and no cached artefact is written.
The recorded run is `cmp-evidence/c06/selftest.txt`; a reviewer gets the same eleven rows from
`python3 tools/c06-census.py selftest physics-of-intelligence/comparisons/C-06-si-condition-census.md`.

| Row | Edit applied | Refusal required |
|---|---|---|
| M1 | A bound's text changed to a sentence the artefact does not contain | the bound is not carried by the cached bytes |
| M2 | A nonzero cell's bound deleted | the cell carries a nonzero stem count and no bound |
| M3 | A bound attached to a cell whose stems all count 0 | a bound is recorded and every stem counts 0 |
| M4 | An `ART` row's read date blanked | the read date is not a date the row can be re-graded at |
| M5 | An `ART` row's route blanked | no route is recorded |
| M6 | A stem count in a published `COND` row changed | the published row is not the derived row |
| M7 | A published `verdict=none` on a cell whose stems are nonzero | the published row is not the derived row |
| M8 | A published digest changed | the published row is not the derived row |
| M9 | The summary's third-party artefact count changed in the prose | the dossier prints a figure where the bytes give another |
| M10 | The prose sentence "0 of the graded third-party artefacts state" raised to 1 | the dossier prints a figure where the bytes give another |
| M11 | A published `COND` line deleted from the block | a derived row is not published |

The recorded runs, from `scratch/` at 2026-12-14T12:27Z, kept in `cmp-evidence/c06/graded-runs.txt` and
`cmp-evidence/c06/selftest.txt`:

```text
emit: ... already carries the derived block, 226 lines     # run twice, byte-identical on the second read
rows rc=0  226 lines
CENSUS PASS C-06-si-condition-census.md: 226 published lines, 0 disagreements, 23 third-party artefacts,
184 third-party cells, 0 of them stating a condition
SELFTEST PASS: 11 of 11 edits refused by the read that grades them
```

## 9. What this dossier does not say

- It does not claim any party's system fails the conditions. It grades descriptions. A `none` cell says the
  artefact does not state the condition, which is the only thing a reader of a page can check.
- It does not rank anyone. No capability figure, benchmark score or parameter count in the material read is
  accepted, repeated or compared here, per this folder's rule at [README.md:100-108](README.md).
- It does not say the estate's systems meet the conditions in operation. The estate's four `stated` cells are the
  conditions as written in its own document, its SEC cells read `declared, not graded`, and
  `CONDITIONS.md:78-112` states which claims are definitions and which are measured.
- It does not claim the absence generalises past the artefacts in §3, or that no other published text by these
  parties exists. The 23 third-party artefacts are the population this folder has bytes for, chosen before the
  counts were taken because they carry dated reads in C-01 to C-05 or are the report a party's own system
  description consists of.
- It does not make a reachability claim. The estate's route statement, including that `.q` and `.quantum` carry no
  delegation in the DNS root while 7 of 7 conventional `opensi` labels resolve elsewhere, is written in
  `aevov/opensi` `NAME-INVENTORY.md:63-83` with the root-delegation table that limits it, and the surfaces that
  publish the reachability sentence cite that bound rather than this dossier.
- It does not treat the word *substrate* as evidence of anything. Three parties use it in three different senses
  in §5, and the estate's interest in the word is recorded in
  [paper 06](../delineations/06-the-condition-set-is-not-substrate-neutral.md).
