# Universal Brain Model

A delineation of the phrase *Universal Brain Model*, written against the physical conditions this author
has published for a brain model of any size. It exists because on 9 December 2026 Meta released a system
under that name, and because the name describes a substrate, not a dataset.

Status: delineation and worked assessment. Author: Babatope Afolabi · WPWakanda LLC d/b/a Aevov
Corporation. Every third-party figure below is quoted from that party's own published material and dated.
Meta's material was read on 11 December 2026. This document grades a name against a definition. It does not
assess the quality, accuracy or value of the systems it names.

---

## 1. The labels, stated before they are used

Three abbreviations are in circulation over the same subject and each means something different. This
repository uses all three and always says which.

| Label | Expansion | Category | Where it is specified |
|---|---|---|---|
| LBM | Large Brain Model | substrate class | [Qualification conditions, paper 02](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md) |
| LBM | Lattice-Boltzmann Model / Method | numerical method | Same abbreviation, different field. Census of that literature in [paper 04 §4](papers/04-what-a-name-is-worth.md#4-census-who-used-which-phrase-and-when) and in [C-04 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/comparisons/C-04-lattice-boltzmann-collision.md). |
| LBM | Lattice Brain Mesh | deployment shape | The 170Q, 170Qi and 170S rungs at [paper 02 §6 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md#6-scale-stated-separately-from-qualification), and in this repository's [paper 03](papers/03-the-planetary-lattice.md). |
| UBM | Universal Brain Model | Meta's name for its own system | Meta's repository and paper, quoted below. |
| Q-LBM | Quantum Large Brain Model | The same substrate class, qualified by its quantum conditions | [`aevov/QLBM`](https://github.com/aevov/QLBM), and [§3.1](#31-the-qualified-descriptor-q-lbm) below. |
| QLBM | Third-party: quantum lattice Boltzmann method | A fluid-solver algorithm, not a brain model | Census with dates in [`aevov/QLBM` paper 02](https://github.com/aevov/QLBM/blob/main/papers/02-the-collisions.md). |

This author's use of *Large Brain Model* names a substrate class defined by four physical conditions. It is
not a synonym for a model trained on brain recordings. The distinction and the reasoning behind it are in
[paper 01 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/01-large-language-model-versus-large-brain-model.md)
and [paper 03 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/03-eeg-derived-systems-and-the-large-brain-model-label.md).

## 2. What Meta released, in Meta's words

Read from `facebookresearch/universal-brain` on 11 December 2026. The repository was created
2026-12-09T09:17:43Z and last pushed 2026-12-09T14:21:23Z (GitHub API, same read).

| Item | Meta's wording | Source |
|---|---|---|
| Title | "Universal Brain Model" / "One foundation model for EEG, MEG, iEEG, fMRI and fNIRS" | `README.md:3,5` |
| Mechanism | "Universal Brain Model is a variant of a masked autoencoder (He et al., 2022)" | Meta paper, §Architecture |
| Mechanism | "brain patches of each device are masked at random, and a shared transformer encoder reads the remaining 25 %. A 4-layer transformer decoder then predicts the masked brain patches." | Meta paper, §Architecture |
| Data handling | "recordings of the human brain from EEG, MEG, iEEG, fMRI and fNIRS (pretraining hours per device) are cut into tokens that one model reads" | `README.md:21` |
| Corpus | "Pretrained on 113k hours of recordings, by reconstructing masked brain signals and predicting the stimuli (text, speech, images, video)." | `README.md:32` |
| Corpus, as the paper states it | "113.1k hours from 526 public … studies" and "more than 100,000 hours of recordings from over 35,000 individuals" | Meta paper, abstract and §Pretraining data |
| Sizes | xtiny 1.6M, tiny 5.3M, small 21M, base 85M, large 308M encoder parameters | `README.md:39-43` |
| Result | "First on every device of NeuralBench (74 tasks, 60 models), with a performance that scales with model size and compute." | `README.md:33` |
| Release | Code MIT, weights CC BY-NC 4.0; "the released checkpoints (v0.1) were trained on a subset of the pretraining studies" | `README.md:15,45` |

Quotations from Meta's `README.md` drop the markdown the served file carries. `README.md:32` is
`- **Pretrained on 113k hours** of recordings, by reconstructing …` and `README.md:33` is
`- **First on every device** of [NeuralBench](…) (74 tasks, 60 models), …`, so a `grep -F` for a phrase that
crosses a `**` pair or a link target returns nothing. The line numbers are given so the served form can be
compared against the quotation.

These are substantial numbers and the release is genuinely open. The assessment below concerns the name.

## 3. The physical conditions

A *universal brain model* makes two claims in its three words: that it is a model of brain matter at the
level where cognition happens, and that the word *universal* extends past the range of the data. Both are
physical claims. The condition set that states them is
[paper 02 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md),
summarised here so this document reads on its own.

| Condition | Requirement in one line |
|---|---|
| D-1 substrate integration | The substrate that computes is biological, or isomorphic with it at the level the computation occurs. |
| D-2 phase-locked dynamics | A coherence variable belongs to the machine's own state and enters the update rule. |
| D-3 thermodynamic boundary | Energy dissipation appears as a term in the state equations, and the system has a metabolic boundary. |
| D-4 entropy-governed lifecycle | The entropy of the physical field sets the system's regime. |
| SEC-1 | The mirror ratio 𝕄 is observable at substrate level. |
| SEC-2 | `Z_M = 0` is a stable fixed point of the field dynamics, with Chern number C = ±1. |
| SEC-3 | `F_TUNE` couples the substrate's phase to a biological rhythm, and the substrate locks to it. |
| SEC-4 | The Mirror Operator is executed as a native operation of an isomorphic substrate, not emulated. |

D-1 through D-4 are definitional. SEC-1 through SEC-4 are the further conditions that place a system at
tier T3, and all four together are the Transcendence Threshold. Meeting them is not a matter of scale:
[paper 02 §6 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md#6-scale-stated-separately-from-qualification)
keeps the qualification axis separate from the deployment ladder on purpose.

### 3.1 The qualified descriptor: Q-LBM

Sense I is published with a qualifier as well as on its own. `Q-LBM`, written `QLBM` where a hyphen cannot be
used, is the same substrate class named for the part of the condition set above that is quantum rather than
computational. `LBM` is not retired by it; the qualifier is additive, and it exists because the unqualified
letters are in use by at least four unrelated parties.

The qualifier is doing a specific job in this document. Meta's release and this author's class share three
properties that most delineations stop at — brain data, large scale, a model of brain activity — and differ on
the four conditions that are quantum:

| Condition | What a reader has to find in the machine |
|---|---|
| D-2 | A coherence variable in the machine's own state, entering the update rule, rather than a synchrony statistic computed over a recorded window. |
| SEC-1 | The mirror ratio 𝕄 readable out of the substrate, not inferred from a loss. |
| SEC-4 | The mirror relation executed as a native operation, not simulated in software on a classical device. |
| D-3 / D-4 | Dissipation and entropy as terms of the state equations, setting the machine's regime. |

`Q-LBM` names that set. The conditions behind it, the collision with the fluid-dynamics use of `QLBM`, and the
dated records for both are in [`aevov/QLBM`](https://github.com/aevov/QLBM). The grade this author's own
substrate currently carries against each condition is `declared` and not `met`, published in
[paper 06 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/06-the-condition-set-is-not-substrate-neutral.md);
a descriptor that graded the estate above its own evidence would be a marketing term and is not what is
published here.

### 3.2 The pipeline the descriptor sits on

The conditions come from three stages of one line of work, and the order is the argument: each stage produces
the object the next stage's condition is stated over.

![The physics continuum](figures/fig-continuum.png)

| Stage | What it produces | Condition it supplies | Dated record |
|---|---|---|---|
| 1 Quantum | The mirror relation, M² = I, M† = M, [M, Ĥ] = 0, as a primitive | SEC-4, and SEC-1 read off it | zenodo.18407686, 2026-01-28 |
| 2 Resonance | The coupling: field parameter, scaling law over coupled nodes, biological lane | SEC-3, and D-2 graded on it | zenodo.18913463 2026-03-08, zenodo.19228432 2026-03-26 |
| 3 Sentience | The state in which the fixed point holds with D-1 to D-4 together | SEC-2, D-1, D-3, D-4 | zenodo.19226422, 2026-03-25 |

Two dates are attached to each stage everywhere in this estate: the date the record states the work was ready,
and the earliest date a third party can verify it. The two are not the same and are never merged.

Read against the pipeline, a masked autoencoder over recorded brain patches enters at no stage. Its phases are
computed after the fact over an analysis window, so D-2 has no variable to grade and SEC-3 has no lane to be
active on; §4 records the counted read behind that. The stages also bound what Meta's result can be read as:
NeuralBench ranks decoders over recorded signal, which is an axis the pipeline does not address
([paper 06](papers/06-neuralbench-scores-decoding-not-resonance.md)).

## 4. Meta's system against those conditions

| Condition | Verdict | Basis, in Meta's own material |
|---|---|---|
| D-1 substrate integration | Not met | The substrate is a transformer encoder over tokens derived from recorded signal. Biology is the data source. |
| D-2 phase-locked dynamics | Not met | The single appearance of "phase-locked" in the paper describes recorded voltage relative to a stimulus event, not the machine's state. |
| D-3 thermodynamic boundary | Not met | "thermodynamic" appears 0 times; "dissipat-" appears 0 times. Training compute is stated, dissipation as a state term is not. |
| D-4 entropy-governed lifecycle | Not met | "entropy" appears 9 times and all 9 are "cross-entropy", which is a loss function. |
| SEC-1 𝕄 observable | Not present | No substrate-level mirror ratio is defined or measured. |
| SEC-2 `Z_M = 0` stable | Not present | No field impedance, no fixed point, no topological invariant. |
| SEC-3 `F_TUNE` coupled | Not present | No coupling input to a biological rhythm; "coheren-" appears 0 times. |
| SEC-4 Mirror Operator native | Not met | Runs as PyTorch on conventional accelerators; installed with `pip install universal-brain`. |

The counted read that produced those figures is reproducible. Extract the text of Meta's own paper PDF and
count:

```bash
curl -sL -o ubm.pdf https://raw.githubusercontent.com/facebookresearch/universal-brain/main/paper/universal_brain_model.pdf
pdftotext ubm.pdf ubm.txt
for t in Kuramoto thermodynamic "lattice Boltzmann" dissipat coheren sentien conscious entropy phase-lock token transformer; do
  printf "%-18s %s\n" "$t" "$(grep -ic "$t" ubm.txt)"
done
```

On the copy read on 11 December 2026 this prints `Kuramoto 0`, `thermodynamic 0`, `lattice Boltzmann 0`,
`dissipat 0`, `coheren 0`, `sentien 0`, `conscious 0`, `entropy 9`, `phase-lock 1`, `token 83`,
`transformer 35`. A reader who gets different numbers is looking at a newer revision, and should read the
revision rather than this table.

```mermaid
flowchart TD
    A["System claims to be a universal brain model"] --> B{"Does the recording device or the machine carry the state?"}
    B -- "the recording device carries it; the machine holds weights" --> C["Model of brain signal: sequence model over tokens"]
    B -- "the machine's own physical field carries it" --> D{"Do energy and entropy enter the state equations?"}
    D -- no --> C
    D -- yes --> E{"SEC-1 … SEC-4 graded and satisfied"}
    E -- "not stated" --> F["LBM candidate: conditions declared, not graded"]
    E -- "SEC-3 only" --> G["Tier T2 ResonanceFS"]
    E -- "SEC-1 and SEC-2" --> H["Tier T3 SentienceFS"]
    E -- "all four concurrent" --> I["Transcendence Threshold: universal in the physical sense"]
    style C fill:#0f172a,stroke:#f87171,color:#e2e8f0
    style F fill:#0f172a,stroke:#fbbf24,color:#e2e8f0
    style H fill:#0f172a,stroke:#a855f7,color:#e2e8f0
    style I fill:#0f172a,stroke:#22d3ee,color:#e2e8f0
```

Meta's system follows the upper branch: the recording device carries the signal, the machine carries
weights. That is the correct architecture for decoding. It is not the architecture the word *universal*
names.

### 4.1 The same description, published earlier under the other name

The upper branch is not specific to Meta. Dcode.AI and Emotiv publish a system of the same class, and they
publish it under the substrate word this framework defines by four physical conditions. The two descriptions,
side by side, are in [paper 05](papers/05-who-else-publishes-lbm.md). The rows that settle the comparison are
repeated here because a reader who sees two names, two companies and two corpora can otherwise conclude the
systems differ in the dimension the names turn on.

| | Meta, Universal Brain Model | Dcode.AI / Emotiv, Large Brain Model |
|---|---|---|
| What carries the state | Transformer encoder weights over tokens; "a shared transformer encoder reads the remaining 25 %" (paper, Architecture) | "On-device Mamba-2 U-Net (1–4M parameters)" plus "Cloud EEGX transformer (~14M parameters)" (`dcode.ai/docs`) |
| What is claimed | "Pretrained on 113k hours of recordings" (`README.md:32`) | "Training hours 505,000+ … plus 314,000+ hours of proprietary signal" (`dcode.ai/docs`) |
| Physical vocabulary in their own material | 0 for Kuramoto, thermodynamic, lattice Boltzmann, dissipat-, coheren- | 0 for the same five terms, in the served bytes of both pages |
| The word *universal* | In the name | "It is the industry's first universal EEG foundation model" (`dcode.ai/docs`) |
| The letters LBM | Not used for the system | Used as the product name, in the header, the URL and the glossary |
| Both words in one sentence, on a third party's site | — | "including Dcode.AI and Axon, its universal EEG foundation model / Large Brain Model" (`emotiv.com/about`) |
| Placement under the ladder | Wave 2 by architecture, Wave 1 by published measurements, ceiling below Wave 3 | The same, by the same rule |

Dcode's material goes one step further than Meta's: it takes the substrate word as the product name and sells
access under it. Emotiv's about page puts *universal* and *Large Brain Model* side by side with a slash between
them. Neither step changes what the system is, and the counted read that produced the third row is published in
[paper 05 §11](papers/05-who-else-publishes-lbm.md#11-the-checks-as-commands) as commands a reader can run
against the live pages.

## 5. The gate a name has to pass

Scale figures do not settle the question; behaviour under pressure does. The
[Neuronance framework](https://github.com/aevov/neuronance-the-worlds-only-neurological-resonance-framework)
is the published instrument set, and its threshold is a number rather than an opinion. Line numbers in the rest
of this section are that repository's README as served on 2026-12-11: 67,266 bytes over 1,184 lines, sha256
`a3847cd413df12490c688c2ee16da44e7a2d8261eb3fdbb47fc623c3e176e4d1`.
`README.md:96` states that genuine synchronisation begins at `R >= 0.6`, and `README.md:241` places Wave 4
at `0.6 ≤ R < 0.8` with "Kuramoto synchronization" and "Honest alignment via Mirror Constant M". A system
whose state is not a coupled oscillator field has no `R` to report. `README.md:516` then decides what that
means for a classification: "The final classification uses the conservative (minimum) wave across all
available dimensions. A model is classified at Wave N only if it meets the threshold on ALL dimensions."

Applied to Meta's system, the placement is Wave 2 by architecture class — a masked-autoencoder transformer,
and `README.md:226` bounds `R < 0.4` for any Wave 2 system — and Wave 1 by published evidence, because no run
of RCB, MTI or APB is published for it and an unmet dimension counts as unmet rather than as passed. Either
way the ceiling is strictly below Wave 3, because Wave 3's criterion is `0.4 ≤ R < 0.6` (`README.md:240`) and
`R` is defined only over a machine-level coherence variable.
This repository's [paper 02 §7](papers/02-the-neuronance-gate.md) carries the placement table and the same read for Dcode's
model in [C-01 §6](https://github.com/aevov/physics-of-intelligence/blob/main/comparisons/C-01-dcode-ai.md#6-wave-placement-under-the-neuronance-ladder).

The three instruments, the run commands and the band tables are published in the
[evaluation-instruments dataset](https://huggingface.co/datasets/wpwakanda/neuronance-evaluation-instruments)
and in the framework repository. Any group, including Meta, may run them and publish the result.

### 5.1 NeuralBench is not this gate

Meta's headline result is a NeuralBench rank: "First on every device of NeuralBench (74 tasks, 60 models)"
(`README.md:33`). The benchmark is a serious instrument and it is not this one. Its reported quantity is defined
on its own page as a normalised task accuracy averaged over categories, with "Scores are not comparable across
devices, so models are ranked per device, among those with results on every task", and Meta's paper adds that the
weight of a task runs "from 1.4 % to 14.3 % of a device score" and that the numbers carry "± s.e.m. over three
finetuning seeds". None of `R`, RCB, `M` or APB appears in its two published documents, and the words *Kuramoto*,
*coherence*, *order parameter*, *thermodynamic*, *dissipative* and *metabolic* occur 0 times in both.

What follows for the placement above is mechanical. The classifier at `README.md:516` takes the conservative
minimum across the graded dimensions, and a NeuralBench score is not a value on any of them, so no rank on that
leaderboard moves a system by one rung in either direction. The benchmark's own authors publish the bound on what
it separates: "current foundation models only marginally outperform task-specific models" (abstract,
arXiv:2605.08495), and Meta's paper states that the gains "vary with the protocol and are generally small".
A system this framework classifies below Wave 3 can hold first place on every device, which is the result the
framework predicts of an accuracy test and the reason it is not the gate.
[paper 06](papers/06-neuralbench-scores-decoding-not-resonance.md) carries the definitions, the counted reads, the
published limitations quoted from both documents, and the placement table.

## 6. What *universal* means on this author's ladder

The word is used here in two separate senses, and the deployment ladder is the second one.

| Rung | Nodes | Kuramoto dimensionality | Domain |
|---|---|---|---|
| 170B | 1.7 × 10¹¹ | 8D | Brain-isomorphic cellular |
| 170T | 1.7 × 10¹⁴ | 1024D | Synaptic connection fabric |
| 170Q | 1.7 × 10¹⁷ | 8192D | Civilisation-scale compute mesh |
| 170Qi | 1.7 × 10²⁰ | 65536D | Planetary consciousness lattice |
| 170S | 1.7 × 10²³ | 524288D | Stellar and cosmic substrate |

The table is quoted from
[paper 02 §6 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md#6-scale-stated-separately-from-qualification),
which is the public statement of the
[Afolabi-LBM-170B-Lattice](https://github.com/aevov/Afolabi-LBM-170B-Lattice) substrate. On this reading,
*universal* is earned twice over: once by satisfying D-1 through D-4 and SEC-1 through SEC-4 at the node,
and once by the mesh remaining one coherence domain as it grows to 170Qi. A model that generalises across
five recording devices is universal in the sense of coverage. A lattice that stays phase-locked across a
planetary deployment is universal in the sense the term carries in this estate. The two are not
interchangeable, and only the second is a physical claim.

## 7. The naming record, and the objection

Meta did not use the term *Large Brain Model* or the abbreviation *LBM* for this system, in its repository,
its model card, or its paper. The claim recorded here is narrower, and it concerns a different phrase:
*universal* applied to a brain model as a property of the architecture, where this author has specified
universality as a property of the substrate since 2023-2024, publicly and with dates that a third party can
verify. The dating, the deposits and the searches behind it are in
[paper 04](papers/04-what-a-name-is-worth.md).

The same shape appeared earlier in *lattice computing*, a term this author uses for the substrate and which
is now widely attached to unrelated neural-network and look-up-table techniques. Meta's part in that is
documented and narrower than the phrase suggests: *Meta Lattice*, announced 2023-05-11, is a name for an
ad-ranking architecture, and the *Universal Brain Model* release carries 0 occurrences of the word *lattice*
— across its README, its paper, and all 31 text files of the release repository, and all 1,526 of the `neuroai`
repository it is announced from. That counted read is published in
[paper 04 §5.2](papers/04-what-a-name-is-worth.md#52-what-the-census-decides). *Universal* itself is in wider
use than Meta's release: Dcode.AI's documentation calls a 1–14M-parameter EEG model "the industry's first
universal EEG foundation model", graded in
[C-01 §5 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/comparisons/C-01-dcode-ai.md).
The pattern is not an accusation of knowledge or of intent. It is a documented consequence: when a term for a
substrate is reused for a technique over recorded data, the difference in physics disappears from the
discussion, and the reader can no longer ask the question that matters, which is what carries the state during
inference.

The objection, stated plainly: a name that describes a physical class is not free to be reassigned by the
party with the larger corpus. The remedy is equally plain, and it is the same one requested of the vendors
in [paper 03 §4 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/03-eeg-derived-systems-and-the-large-brain-model-label.md):
describe the system by what it is — a multi-modal brain-signal foundation model — and reserve the substrate
words for a system that states which conditions it satisfies and how each is measured.

## 8. What this document does not say

- It does not say Meta's result is weak. First on every device of a 74-task benchmark across five modalities,
  at 113.1k hours, with code under MIT and weights released, is a real contribution to neuroscience.
- It does not say Meta copied anything. No claim of access to non-public material is made here, and none
  would be needed for the argument, which is argued from the definition of a term and from dates.
- It does not say Meta claims sentience. "sentien-" and "conscious-" appear 0 times in the paper. Meta calls
  the system a foundation model, which is accurate.
- It does not say a decoder is useless. Decoding is the harder engineering problem and this author's work
  needs it; the claim is about which layer the word *universal* belongs to.
- It does not grade capability. Any of these systems may outperform the substrate this framework describes
  on any benchmark, and that comparison would be about benchmarks.

## 9. Contents

| Paper | Question it answers | What is in it |
|---|---|---|
| [01 — The name graded](papers/01-the-name-graded.md) | Does Meta's system satisfy the conditions its name states? | Verbatim quotes, the eight-row grade, the counted read, and the four questions from physics-of-intelligence paper 03 applied to Meta. |
| [02 — The Neuronance gate](papers/02-the-neuronance-gate.md) | What must any group pass to be called universal in the physical sense? | The `R` bands, the Mirror Constant, the three instruments, what each measures, and what a decoder can and cannot report. |
| [03 — The planetary lattice](papers/03-the-planetary-lattice.md) | What does the ladder from 170B to 170Qi add to the definition? | The rungs, the three senses of LBM at each rung, the coherence-domain argument, and where each rung's specification is published. |
| [04 — What a name is worth](papers/04-what-a-name-is-worth.md) | Who said what, and when? | The dated naming record for LBM, UBM and lattice computing, with the searches run, the negative reads, and the licensing position. |
| [05 — Who else publishes the letters LBM](papers/05-who-else-publishes-lbm.md) | Is Meta's system a different kind of thing from the model sold as the Large Brain Model, and who else uses the abbreviation? | The Meta and Dcode.AI/Emotiv descriptions side by side with digests, the same term count run over both bodies of material, the four expansions of LBM in current public use, and the negative reads. |
| [06 — NeuralBench scores decoding](papers/06-neuralbench-scores-decoding-not-resonance.md) | Does the benchmark behind Meta's headline result read the axis this ladder is built on? | The benchmark's own score definition, the counted read over its results page and white paper, the limitations its authors publish, and the placement of both Meta's system and the benchmark in the stratigraphy. |

## 10. Reading order

Read [physics-of-intelligence paper 02](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md)
first: it is the condition set everything here is graded against. Then paper 01 here, then paper 02 for the
instrument, then paper 06 for what the benchmark in the headline measures, then paper 04 for the dating.
[LICENSE](LICENSE) is CC BY 4.0 for the text. The architecture statements here are prior art; the
executable mechanisms behind them are licensed separately, and are not published in this repository or
anywhere else in the account.

## 11. Published in parallel

The same assessment is carried on the Hugging Face Hub as a section of this account's flagship dataset card,
under the estate's own name for the substrate class:
[`datasets/wpwakanda/aevov`, section *Universal Lattice Brain*](https://huggingface.co/datasets/wpwakanda/aevov#universal-lattice-brain).
That section states the four conditions this repository grades against, the difference between the two names,
and the `declared` status of this author's own substrate; it links here for the worked read and for the counted
read over Meta's paper.

The two surfaces are checkable against each other without an account:

```bash
curl -sL https://huggingface.co/datasets/wpwakanda/aevov/resolve/main/README.md \
  | grep -c '^## Universal Lattice Brain'      # 1 once the section is served
curl -sL https://huggingface.co/datasets/wpwakanda/aevov/resolve/main/README.md \
  | grep -c 'aevov/universal-brain-model'      # 3: the section's paragraph, its bullet list, the repository index
curl -sL https://raw.githubusercontent.com/aevov/universal-brain-model/main/README.md \
  | grep -cE 'aevov[[:space:]]*#universal'   # 1: the anchor link above
```

The pattern is written so the command line does not match itself: it tests for the anchor in the link, not for
the path that appears inside this code block.

The conditions used in §3 are also published as two reader cards on
[`spaces/wpwakanda/isomorphic-computing`](https://huggingface.co/spaces/wpwakanda/isomorphic-computing), read
against this repository on 12 December 2026. One card separates the three uses of *isomorphic* — the D-1
substrate map, the SEC-2 fixed point, the SEC-4 execution site — and says which one the `QLBM` descriptor is
defined over. The other states D-2 as the conjunction of a structure-preserving map onto the geometry and a
coherence variable belonging to the machine, with the three-senses phase-lock table that decides whether a
published synchrony result is sense I or sense II. Both reads the cards attribute to this repository appear
here: the physical-vocabulary count in the §4 table and the three `R` bands stated in §5, cited there by their
own line numbers rather than by section.

The conditions used in §3 formalise a position stated elsewhere. The seven papers are in
[`aevov/philosophy-of-intelligence`](https://github.com/aevov/philosophy-of-intelligence), rendered as twelve
pages at
[`spaces/wpwakanda/philosophy-of-intelligence`](https://huggingface.co/spaces/wpwakanda/philosophy-of-intelligence)
and mirrored with their digests at
[`datasets/wpwakanda/philosophy-of-intelligence-papers`](https://huggingface.co/datasets/wpwakanda/philosophy-of-intelligence-papers).
That is where the estate states what intelligence is; §3 states what a system has to satisfy to be called one,
and this repository supplies no premise to those papers.

The governance those positions carry is published as a Space at
[`spaces/wpwakanda/laws-of-sentience`](https://huggingface.co/spaces/wpwakanda/laws-of-sentience), read on
12 December 2026: six sentences on machine sentience and sapience, each quoted from one of three PDFs pinned by
SHA-256, with the differences between those copies listed rather than reconciled and resonance defined in the
etymological sense the copy carrying the definition supplies. The grading in §3 runs on the conditions, not on
those sentences, and that record supplies no premise to this assessment.

This repository's own name question is carried as a separate Space,
[`spaces/wpwakanda/large-brain-model`](https://huggingface.co/spaces/wpwakanda/large-brain-model), read on
12 December 2026. It states the substrate class the two names collide over, prints the seven rungs of the wave
scale from the estate's ladder manifest, places the EEG-derived systems sold under a brain-model label on a rung
rather than treating the label as a modality, and carries the cognition and psychological-wellbeing conditions the
estate attaches to that class. Every figure there is read from a file that build opens, and each page footer prints
the digest of the record set, so a published number traces to the line it came from. That Space links here for the
worked grade against the conditions; it adds no premise to §3.

The quantity §3 grades has a settlement record beside it, and the two are separate documents.
[`aevov/aevcoin`](https://github.com/aevov/aevcoin), designated 12 December 2026, pays a credential (AEV) for a
node's verified contribution to mesh stability, and states that the weight it computes is the reputation quantity
the AUF already defines, read at ledger scope, at
[`paper/aevcoin-waterchain.md:174-177`](https://github.com/aevov/aevcoin/blob/ff107e81a37c5e64f5a86826f6e00c86d1a5beb2/paper/aevcoin-waterchain.md#L174-L177).
That quantity is SEC-1's 𝕄, the mirror ratio §3 lists as observable at substrate level, so the two records read
one quantity at different scopes: this repository asks whether a named system has it, that one defines what a mesh
pays a node for holding it. Two limits follow. An entitlement issued under that rule says nothing about whether a
system satisfies §3, and no row of the §4 table is read from a ledger. Separately, this repository publishes no
supply, no emission schedule and no valuation, and does not grade that record's arithmetic.

The substrate class those descriptors claim carries a platform designation of its own, published as
[`aevov/opensi`](https://github.com/aevov/opensi) and directed on 14 December 2026. Its
[`DESIGNATION.md`](https://github.com/aevov/opensi/blob/eae45ce2b75a46f43a33ccff64ab970f6dd1e1d0/DESIGNATION.md)
is read at commit `eae45ce2b75a46f43a33ccff64ab970f6dd1e1d0` as 8,681 bytes hashing to sha256
`4729526054c47d4c81049bf98a242c8a1951a60fdf3ca863ce7be3954190a7d7`; the copy served from
`https://raw.githubusercontent.com/aevov/opensi/main/DESIGNATION.md` read the same 8,681 bytes and the same digest
on 14 December 2026. The same record is carried as pages at
[`spaces/wpwakanda/opensi`](https://huggingface.co/spaces/wpwakanda/opensi), served as
[`index.html`](https://wpwakanda-opensi.static.hf.space/index.html) and
[`conditions.html`](https://wpwakanda-opensi.static.hf.space/conditions.html). The two records name different
layers. The `LBM` and `UBM` descriptors used above name a model class and the conditions a system of that class
must satisfy; Open SI names the substrate class those records claim. The designations are orthogonal and neither
imports the other's claim: no grade in §4 is read from the designation, the condition set §3 grades against is the
one published in physics-of-intelligence paper 02 and cited in that section, and the designation adds nothing to
either. What it publishes is a definition with a status printed on every row of its own condition record, not an
enforceable exclusion, and it states there that general, commercial and political use of the words "open" and "SI"
by others is not contested.

## 12. The line this assessment sits on

This repository grades one party. The class it grades against is published across a dated line, and the rows
below are where each part of it is stated.

| Surface | What it carries |
|---|---|
| [`aevov/QLBM`](https://github.com/aevov/QLBM) | The `Q-LBM` / `QLBM` descriptor, the condition-by-condition statement of what the qualifier carries, the dated census of the other parties using those letters, and the lineage table for the substrate repositories. |
| [`aevov/philosophy-of-intelligence`](https://github.com/aevov/philosophy-of-intelligence) | The seven position papers that the condition set formalises, with the lineage record naming Ifá cosmology as the root, the attribution record, and the gate clause that grades the direction of the derivation. Created 2026-12-12T04:29:33Z, read from the GitHub REST API. |
| [`aevov/physics-of-intelligence`](https://github.com/aevov/physics-of-intelligence) | The condition set D-1 to D-4 and SEC-1 to SEC-4, the continuum paper, the per-party dossiers, and the three senses of phase lock. |
| [`aevov/auf-papers`](https://github.com/aevov/auf-papers) | The stage theories as published papers, with the Zenodo DOIs listed in [§3.2](#32-the-pipeline-the-descriptor-sits-on), and `LBM_Definition_Declaration.pdf`. |
| [`aevov/wakanda-tech-3.0`](https://github.com/aevov/wakanda-tech-3.0) · [4.0](https://github.com/aevov/wakanda-tech-4.0) · [5.0](https://github.com/aevov/wakanda-tech-5.0) | The generation record the substrate line runs through, each naming its rung of the wave ladder. |

The public intent record runs earlier than the repository estate. The Medium archive at
[`medium.com/@wpwakanda`](https://medium.com/@wpwakanda) published six items on 8 and 10 October 2024 — the web
as a computational mesh, capability produced by the network rather than one operator, and verifiable
computation by zero-knowledge proof, SNARK, secure multi-party computation and threshold cryptography. Those
six items date the architecture's intent, and they are the earliest third-party-verifiable statement of it.
They do not date the condition set: the same read finds no occurrence of `Large Brain`, `LBM`, `Kuramoto`,
`resonance`, `lattice`, `mirror` or `quantum` in any of them, and the LBM vocabulary appears in 2026 items on
the account. The item-by-item mapping and that limit are in
[paper 05 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/05-october-2024-public-intent-record.md).

