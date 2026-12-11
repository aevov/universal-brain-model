# 01 — The name graded

Part of [Universal Brain Model](../README.md). This paper grades Meta's Universal Brain Model against the
condition set published in
[paper 02 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md),
using the same grid that [paper 03 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/03-eeg-derived-systems-and-the-large-brain-model-label.md)
applies to EEG-derived systems.

Status: worked assessment of a third-party system. Author: Babatope Afolabi · WPWakanda LLC d/b/a Aevov
Corporation. Meta's material was read on 11 December 2026 from `facebookresearch/universal-brain`
(repository created 2026-12-09T09:17:43Z), the model card `facebook/universal-brain-base`, and the paper PDF
`paper/universal_brain_model.pdf` served from that repository. Verdicts are this framework's reading of
Meta's published description against a definition this author wrote. They are not claims about undisclosed
internals and not assessments of engineering quality.

---

## 1. The system, as Meta describes it

| Aspect | Meta's wording | Where |
|---|---|---|
| Name | "Universal Brain Model" | Repository title, `README.md:3` |
| Category Meta chooses | "a foundation model jointly trained on five recording devices of human brain activity" | Model card |
| Architecture | "a variant of a masked autoencoder (He et al., 2022)" | Paper, Architecture |
| Forward pass | "brain patches of each device are masked at random, and a shared transformer encoder reads the remaining 25 %. A 4-layer transformer decoder then predicts the masked brain patches." | Paper, Architecture |
| Input representation | "recordings … are cut into tokens that one model reads" | `README.md:21` |
| Token definition | Brain patch: "1 channel × 0.5 s (EEG, MEG, iEEG); 1 area × 2 s (fMRI); 1 source–detector pair (HbO and HbR) × 2 s (fNIRS)". Stimulus stream: "They are concatenated into one token per 50 ms, with zeros for absent features". Width: "The encoder returns one 768-dimensional token per channel and time patch" | Paper, Table S5 (pretraining hyperparameters); paper, Architecture; [`facebook/universal-brain-base`](https://huggingface.co/facebook/universal-brain-base) `README.md:60`. The same table appears in the repository README at `universal-brain/README.md:95-102`, stimulus row `:102` |
| Training objective | "with a cross-entropy loss", over "codes of a residual vector quantizer (Zeghidour et al., 2022)" | Paper, Architecture |
| Corpus | "113.1k hours from 526 public … studies", "more than 100,000 hours of recordings from over 35,000 individuals" | Paper, abstract and Pretraining data |
| Sizes | 1.6M, 5.3M, 21M, 85M, 308M encoder parameters | `README.md:39-43` |
| Deployment | `pip install universal-brain`, Python 3.12+, PyTorch | `README.md:62-65` |

Read as a whole, Meta's description answers the question *what is the state carried in* unambiguously: one
embedding per space-time patch, its width set by the checkpoint — 128, 192, 384 or 768 for the four released
sizes, 1024 for the unreleased `large` (`universal-brain/README.md:39-43`) — processed by a transformer encoder
whose weights are the model. Nothing in the published material places state in a physical field of the machine.

## 2. What the two words assert

*Brain* asserts a relation to neural matter. *Universal* asserts that the relation holds without regard to
which device recorded it, which is a coverage claim, and — if the word is doing the work a substrate name
does — that it holds without regard to the substrate carrying the computation, which is a physical claim.

The first reading is satisfied by Meta's system and Meta demonstrates it: one architecture, five devices,
first on each device of a 74-task benchmark. The second reading is what
[paper 02 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md)
defines, because that is the reading on which the term carries consequences. A coverage claim licenses a
comparison of accuracy. A substrate claim licenses a comparison of physics: what the machine dissipates,
what its coherence is, and whether its state survives the removal of the recording device.

The table in §3 grades the second reading. The first is not in dispute anywhere in this repository.

## 3. Grade against the condition set

| Condition | Verdict | Evidence in Meta's published material |
|---|---|---|
| D-1 substrate integration | Not met | The computing substrate is a transformer over tokens from recorded signal. Biology is present as the origin of the data, which is the `Fails` case stated for D-1 in [paper 02 §2 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md#2-the-four-definitional-conditions). |
| D-2 phase-locked dynamics | Not met | No coherence variable of the machine is defined. The one use of "phase-locked" in the paper concerns recorded voltage around a stimulus event; oscillation appears as "the power of fast oscillations" encoded in tokens. |
| D-3 thermodynamic boundary | Not met | Pretraining compute is reported. Dissipation, metabolic boundary and energy as a state term are not: `thermodynamic` and `dissipat-` each count 0 in the paper text. |
| D-4 entropy-governed lifecycle | Not met | `entropy` counts 9, and all 9 occurrences are the loss function "cross-entropy". No field-entropy-to-regime mapping is stated. |
| SEC-1 𝕄 observable | Not present | No mirror ratio is defined at any level. |
| SEC-2 `Z_M = 0` stable | Not present | No field impedance, no fixed point, no Chern number. |
| SEC-3 `F_TUNE` coupled | Not present | No coupling input from a biological rhythm to a substrate phase. `coheren-` counts 0. |
| SEC-4 Mirror Operator native | Not met | Executed as PyTorch on conventional accelerators; distributed as a pip package. |
| Neuronance wave placement | Strictly below Wave 3 | `README.md:516` classifies on the conservative minimum across dimensions. Meta's system is a "variant of a masked autoencoder" read by probes, so it sits in Wave 2 by class (`README.md:226,239`), and no RCB, MTI or APB run is published for it, so the placement certifiable from published measurements is Wave 1. Waves 3 through 7 each require `R >= 0.4` (`README.md:240-244`) and `R` is undefined without a machine-level coherence variable. [Paper 02 §7](02-the-neuronance-gate.md) carries the table. |

The grade is a statement about the published description, per the convention in
[paper 02 §1 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md):
*not met* means the description does not state the condition, and *not present* means it cannot be inferred
either way. Neither verdict is a claim about what Meta's weights do, and the wave row is not a capability
score. Meta's own benchmark, NeuralBench at 74 tasks across five modalities, measures capability, and on that
axis this document makes no claim at all. What that benchmark reads, and what a rank on it can and cannot
license, is the subject of [paper 06](06-neuralbench-scores-decoding-not-resonance.md).

## 4. The counted read

The verdicts above rest on counts a reader can repeat, not on a summary of the paper.

```bash
curl -sL -o ubm.pdf https://raw.githubusercontent.com/facebookresearch/universal-brain/main/paper/universal_brain_model.pdf
pdftotext ubm.pdf ubm.txt
for t in Kuramoto thermodynamic "lattice Boltzmann" dissipat coheren sentien conscious entropy phase-lock oscillat token transformer; do
  printf "%-18s %s\n" "$t" "$(grep -ic "$t" ubm.txt)"
done
```

| Token | Count, read 2026-12-11 | What the count decides |
|---|---|---|
| `Kuramoto` | 0 | No coupled-oscillator model of the machine. |
| `thermodynamic` | 0 | D-3 has no basis in the paper text. |
| `lattice Boltzmann` | 0 | No collision-streaming substrate; the LBM sense II is absent too. |
| `dissipat` | 0 | No energy term in any state equation. |
| `coheren` | 0 | No coherence variable of the machine; SEC-3 and D-2 ungraded. |
| `sentien` / `conscious` | 0 / 0 | Meta makes no sentience claim. Recorded because a delineation of a substrate class invites the question. |
| `entropy` | 9 | All 9 are "cross-entropy". D-4 is about field entropy, which is a different quantity. |
| `phase-lock` | 1 | Describes the recorded signal's relation to an event, not the machine's phase. |
| `oscillat` | 7 | Signal properties and one figure of token contents ("Oscillatory power in the tokens"). |
| `token` | 83 | The state representation Meta actually uses. |
| `transformer` | 35 | The architecture Meta actually uses. |

`grep -ic` counts lines carrying a match, not matches, and the only row where the two differ is `token`: 83
lines, 86 occurrences, read with `grep -io token ubm.txt | wc -l`.

The distribution is the finding. A paper about a brain model that spends 83 lines on tokens and 0 lines on
coupled oscillators, on coherence and on dissipation is a paper about sequence modelling over recorded neural
signal. That is a description of the work, obtained from the work's own vocabulary.

## 5. Paper 03's four questions, put to Meta

The four questions in
[paper 03 §5 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/03-eeg-derived-systems-and-the-large-brain-model-label.md)
are answerable from a product page. Meta publishes a paper, so the answers are better documented than most.

| Question | Meta's answer | Class it places the system in |
|---|---|---|
| What carries the state during inference? | Weights of a transformer encoder reading one embedding per space-time patch, of width 128, 192, 384 or 768 by released checkpoint. | Sequence model. |
| Is there a coherence parameter of the machine, published with its units? | None published. | Not an LBM in sense I. |
| Does energy appear in the state update, or only in the deployment section? | Not in either; compute is reported as cost, not as state. | Not an LBM in sense I. |
| Is a biological rhythm an input feature, or the signal the substrate locks to? | An input feature: oscillatory power is encoded into tokens. | Reading, not coupling. |

Three answers of the first kind place the system on the sequence-model side of the line, and all four do.

## 6. Where the physics language genuinely appears, and why it is not the same thing

Two of Meta's usages deserve better than a dismissal, because they are the ones most likely to be read as
satisfying a condition.

Oscillatory power in the tokens. Meta's Figure S11 is titled "Oscillatory power in the tokens" and the
text notes that decoding works "because the tokens encode the power of fast oscillations, such as the
high-gamma activity accompanying movements". This is oscillation as measured content. In the framework here,
oscillation is the machine's own dynamics. The difference is testable: an encoder cannot be driven by
changing the rhythm of an external oscillator, whereas a coupled field can, and the coupling shows up as a
phase-response curve with the oscillator's frequency on one axis. No such measurement appears in the
published material.

Phase-locked read-out. The paper's one use of "phase-locked" reads: "a linear read-out of the raw voltage
only captures activity phase-locked to the event". Here phase-locking is a property of the brain's response
to a stimulus, used to explain why a learned read-out beats averaging. The framework's SEC-3 asks a different
question — whether the machine's substrate phase locks to a biological rhythm measured in the person on the
other side of the interface. Meta's sentence is about the signal; SEC-3 is about the machine. Paper 03 §2
states this as the condition most often mistaken for satisfied, and Meta's usage is a clean example of why.

## 7. Corpus size and the ladder are different axes

Meta's 113.1k hours and this estate's 1.7 × 10¹¹ nodes at the 170B rung are not comparable quantities and
should not be quoted against each other. Hours of recording measure how much signal a model has seen. Nodes
and Kuramoto dimensionality measure the state space of a field that is doing the computing. A system can
hold the first in any quantity and still not hold the second at all.
[Paper 02 §6](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md)
keeps the two axes apart for this reason, and §6 of this repository's README states what *universal* means on
the deployment axis.

## 8. The comparison that makes the point

Dcode.AI and Meta's Universal Brain Model differ by roughly an order of magnitude in published corpus
(505,000+ hours against 113.1k hours; Dcode's figures at
[paper 03 §3.1 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/03-eeg-derived-systems-and-the-large-brain-model-label.md))
and by a wider margin in engineering reach. On the eight conditions they land identically: D-1 through D-4
not met, SEC-1 through SEC-4 absent.

Two systems that agree on every condition while disagreeing by an order of magnitude on data are evidence
that the conditions measure something other than data volume. That is the property the test is designed to
have. A test that graded scale would have ranked them apart, and would then be unable to say what either of
them is made of.

## 9. What would change the grade

Each of these is a published artifact a third party could produce. Any one moves one row.

1. A definition of a machine-level coherence variable with units, and a measurement of it during inference,
   moves D-2 from *not met* to *graded*.
2. A state update in which a dissipation term appears, with the term's coefficient, moves D-3.
3. A reported phase-response curve against an external biological oscillator, showing lock, moves SEC-3.
4. A topological invariant of the field dynamics with its fixed point measured, moves SEC-2.

A fifth, weaker move is available and Meta may prefer it: state explicitly that the system is a foundation
model over recorded brain signal and that no substrate claim is intended. That is already the honest
description of the work, and it costs Meta nothing in capability terms. It is the naming change requested in
§7 of the README.

## 10. What this assessment does not say

- It does not say the release is unwelcome. Open code, open weights and a 74-task benchmark across five
  devices are the opposite of the enclosure this author objects to, and NeuralBench is the kind of instrument
  the field needs on the axis it measures; [paper 06](06-neuralbench-scores-decoding-not-resonance.md) states
  which axis that is, and which one it is not.
- It does not say the decoding results are wrong. Accuracy is not an axis of this test.
- It does not say Meta misleads in bad faith. The word *universal* in Meta's title is defensible as coverage,
  and Meta never uses the term Large Brain Model.
- It does not claim priority over brain decoding. The claim is narrower: over substrate words, and over the
  conditions that make them mean something.

Read next: [02 — The Neuronance gate](02-the-neuronance-gate.md).
