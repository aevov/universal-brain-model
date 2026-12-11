# 05 — Who else publishes the letters LBM, and how the two descriptions compare

This paper answers a question the other four do not: whether Meta's *Universal Brain Model* and the system
Dcode.AI and Emotiv publish as the *Large Brain Model* are different kinds of thing, and who else has put the
letters LBM on a brain model in public. It exists because a reader who sees two different names, two different
corpora and two different companies can conclude the two systems differ in the dimension the names turn on.
They do not differ there, and the evidence for that is in each party's own published sentences.

What is graded is the published description. No claim is made about undisclosed internals, about the quality of
either system, or about whether either party knew of this framework. [C-01 of
physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/comparisons/C-01-dcode-ai.md)
and [C-03](https://github.com/aevov/physics-of-intelligence/blob/main/comparisons/C-03-clinical-and-commercial-users.md)
hold the full dossiers for Dcode.AI and for the clinical users; this paper adds the comparison to Meta and the
label inventory, and it repeats no verdict that is not carried by a quote.

## 1. Materials read

Every row was read on 2026-12-11 with `curl -sL`, and the digest is the first 16 hex characters of the SHA-256
of the served bytes. Two of the objects used later in this paper — the pages at `github.com/ToyotaResearchInstitute`
and `github.com/Autodesk`, and `https://exa.com/powerflow/` — serve a variable body, so two reads on the same day
give different digests. For those three, the repository description or the sentence is cited through a stable
source instead: the GitHub REST API for the two repositories, and the quoted sentence itself for Exa.

| Object | URL | Bytes | sha256 (16) |
|---|---|---|---|
| Meta, repository README | `https://raw.githubusercontent.com/facebookresearch/universal-brain/main/README.md` | 12,817 | `0d5519587482ff9e` |
| Meta, paper PDF | `https://raw.githubusercontent.com/facebookresearch/universal-brain/main/paper/universal_brain_model.pdf` | 7,161,107 | `7719f454614eb0ce` |
| Dcode.AI home | `https://dcode.ai/` | 144,199 | `b6919304c51870ac` |
| Dcode.AI docs | `https://dcode.ai/docs` | 76,033 | `5f60785812e63f92` |
| Emotiv LBM page | `https://www.emotiv.com/lbm` | 1,096,402 | `2c86687ccdcb41dc` |
| Emotiv about page | `https://www.emotiv.com/about` | 1,338,159 | `62115a455cbadd0b` |
| BioSerenity LBM page | `https://bioserenity.ai/large-brain-model/` | 357,984 | `ee6057926f613d95` |
| LaBraM abstract | `https://arxiv.org/abs/2405.18765` | 44,844 | `b5d828e91d308fd6` |
| Capability audit abstract | `https://arxiv.org/abs/2507.01196` | 43,526 | `c09f31e102cb3c4c` |
| NeuroRVQ full text, v3 | `https://arxiv.org/html/2510.13068v3` | 298,166 | `f7efe3f109da1d42` |
| TRI / Boston Dynamics release | `https://www.tri.global/news/ai-powered-robot-boston-dynamics-and-toyota-research-institute-takes-key-step-towards-general` | 25,784 | `05e8ed02d247ade7` |
| `lbm_eval` record | `https://api.github.com/repos/ToyotaResearchInstitute/lbm_eval` | 7,896 | `da1e68785b2b0360` |
| `XLB` record | `https://api.github.com/repos/Autodesk/XLB` | 6,568 | `d50a72b17074fca9` |
| Siemens Simcenter Ultrafluid | `https://www.siemens.com/en-us/products/simcenter/fluids-thermal-simulation/ultrafluid/` | 429,501 | `3b1e7853a3d9c5a4` |
| OpenLB methods page | `https://www.openlb.net/lattice-boltzmann-methods/` | 74,102 | `1922588cfc024840` |
| waLBerla project site | `https://www.walberla.net/` | 38,060 | `a9045b97030c7c20` |
| FluidX3D | `https://fluidx3d.com/` | 150,543 | `69173c8e203e2bc2` |

## 2. The two descriptions side by side

Both columns are what each party publishes about its own system. Nothing in the left column is Meta's view of
Dcode, and nothing in the right column is this author's view of Meta.

| Dimension | Meta, *Universal Brain Model* | Dcode.AI / Emotiv, *Large Brain Model* |
|---|---|---|
| Name as published | "Universal Brain Model" · "One foundation model for EEG, MEG, iEEG, fMRI and fNIRS" (`README.md:3,5`) | "Dcode.AI · The Large Brain Model" (home) · "The Large Brain Model. AI trained on what we experience." (home) |
| What carries the state | Transformer encoder weights read over tokens: "brain patches of each device are masked at random, and a shared transformer encoder reads the remaining 25 %. A 4-layer transformer decoder then predicts the masked brain patches." (paper, Architecture) | Two networks: "On-device Mamba-2 U-Net (1–4M parameters) A lightweight state-space architecture purpose-built for streaming EEG" and "Cloud EEGX transformer (~14M parameters)" (`docs`) |
| Training objective | "by reconstructing masked brain signals and predicting the stimuli (text, speech, images, video)" (`README.md:32`) | "The Large Brain Model learns from EEG at scale" (Emotiv `/lbm`) |
| Corpus figure | "Pretrained on 113k hours of recordings" (`README.md:32`); the paper states "113.1k hours from 526 public … studies" | "Training hours 505,000+ Combined corpus: all major public EEG datasets plus 314,000+ hours of proprietary signal" (`docs`); "240K Hours Across the Broader Emotiv EEG Corpus" (Emotiv `/lbm`) |
| Subject figure | "more than 100,000 hours of recordings from over 35,000 individuals" (paper) | "Subjects 150,000+ Unique individuals across 156 countries" (`docs`) |
| Size figure | 1.6M, 5.3M, 21M, 85M released; 308M announced (`README.md:39-43`) | "LBM 1–14M parameters Others up to 110M" (home) |
| Headline result | "First on every device of NeuralBench (74 tasks, 60 models)" (`README.md:33`) | "+10.96% accuracy and +8.18% AUCROC over baselines" (`docs`) |
| Substrate vocabulary | Not present; see §4 | Not present; see §4 |
| The word *universal* | In the name | "It is the industry's first universal EEG foundation model: the intelligence layer every neurotech company can build on." (`docs`) |
| The letters LBM | Not used as the system's name | Used as the system's name, in the header, the URL and the glossary |

Meta's two quoted lines are served in markdown and the quotations above drop its markup: `README.md:32` is
`- **Pretrained on 113k hours** of recordings, by reconstructing …` and `README.md:33` is
`- **First on every device** of [NeuralBench](…) (74 tasks, 60 models), …`. A `grep -F` for a phrase crossing a
`**` pair or a link target returns nothing, which is why the line numbers are printed with the quotes.

Read down the two middle columns. The systems differ in the family of network and in the size of the corpus.
They do not differ in the one dimension that the two names are about: in each, the state that is carried is a
set of learned weights over tokens derived from a recorded signal, and the recording device, not the machine,
is where the brain activity exists.

Neither headline number in the table above is a reading of that dimension, and the same holds for the benchmark
Meta's row cites. What NeuralBench measures, what its own authors publish about its resolution, and where it
sits relative to the ladder is
[paper 06](06-neuralbench-scores-decoding-not-resonance.md); §6 below uses the placement that paper keeps
unchanged.

## 3. Where the two arguments are the same argument

Both parties make their case for the name out of corpus size and benchmark position. Meta's README leads with
113k hours and with first place on every device; Dcode's home page leads with 505,000 hours and with the line
"The biggest brain dataset in AI. By a long way." Emotiv's page puts the same form of argument in one sentence,
quoted by its own chief executive:

> "The Reason No General-Purpose Neural Foundation Model Exists Is Not A Model Architecture Problem. It Is A
> Data Problem. The Corpus Required To Train One Has Never Existed — Until Now."
> — Tan Le, CEO & Founder Emotiv / Dcode.AI (`emotiv.com/lbm`, read 2026-12-11, `2c86687ccdcb41dc`)

That sentence states the form of argument both releases use, and it is the form the comparison turns on. The
claim being made — for both systems — is that the data now exists, and that the model follows from the data. It is
a claim about a corpus. The condition set in
[paper 02 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md)
is a claim about a machine: D-1 through D-4 and SEC-1 through SEC-4 are predicates over the substrate's own state
transitions, and none of them can be satisfied by collecting more recordings. A reader who accepts that a
foundation model trained on a large EEG corpus is what *Large Brain Model* means has accepted the definition in
Dcode's FAQ, not the definition in the declaration:

> "What is a Large Brain Model? Like the models behind ChatGPT, but trained on brain signal (EEG) instead of
> text." — dcode.ai, read 2026-12-11, `b6919304c51870ac`

## 4. The same nine terms, counted in both bodies of material

[paper 01](01-the-name-graded.md) grades Meta's paper by counting the words the conditions require. The same
count run over Dcode's and Emotiv's published pages returns the same shape: the physics vocabulary is absent
from both. The command is in §11 and the reads below were run on the objects in §1.

| Term | Meta paper PDF | dcode.ai/docs | dcode.ai home | emotiv.com/lbm |
|---|---|---|---|---|
| Kuramoto | 0 | 0 | 0 | 0 |
| thermodynamic | 0 | 0 | 0 | 0 |
| lattice Boltzmann | 0 | 0 | 0 | 0 |
| dissipat- | 0 | 0 | 0 | 0 |
| coheren- | 0 | 0 | 0 | 0 |
| entrop- | 9, all "cross-entropy" | 0 | 0 | 0 |
| phase-lock | 1, of recorded voltage against a stimulus event | 0 | 0 | 0 |
| transformer | 35 | 6 | 0 | 0 |

The Meta column is a count over the extracted text of the PDF; the other three are counts over the served bytes
of an HTML page, which is an upper bound: a raw count of 0 proves the term is not in the page, and a non-zero raw
count still needs the visible text checked. `token` is reported only for completeness — it appears 83 times in
Meta's text, 6 times in Dcode's docs, once in the Dcode home page and 1,352 times in Emotiv's page, where the
overwhelming majority are markup and stylesheet identifiers rather than prose.

## 5. Where Dcode's material goes past Meta's

Meta's release takes one word from this estate's vocabulary. Dcode's and Emotiv's published material takes two,
and sells access under them.

1. The substrate word as the product name: the site header is "Dcode.AI · The Large Brain Model" and the
   glossary line is "LBM — Large Brain Model. The foundation model trained on the Emotiv corpus." (`docs`,
   `5f60785812e63f92`).
2. The word *universal*: "It is the industry's first universal EEG foundation model: the intelligence layer
   every neurotech company can build on." (`docs`). Meta's *universal* is bounded by the device list in its own
   title; Dcode's is a claim about an industry.
3. Both words in one sentence, on a third party's site. Emotiv, which sells the headsets, states the relation
   directly:

   > "Emotiv's platform provides a foundation for cognitive AI infrastructure, including Dcode.AI and Axon, its
   > universal EEG foundation model / Large Brain Model." — `emotiv.com/about`, read 2026-12-11,
   > `62115a455cbadd0b`

   That sentence is the clearest published statement in this comparison of what the two labels are being used for:
   *universal* and *Large Brain Model* are placed side by side, with a slash, as two names for one product.
4. A commercial surface: "Request API access", "Explore a Partnership", "LBM Research Partnership Program"
   (dcode.ai home; emotiv.com/lbm). The label is being licensed, not only used.

So the two releases are the same class of machine, and one of them has additionally attached the substrate
vocabulary to it in marketing. That is the step this framework objects to, and it is the step Meta has not taken:
Meta calls its system a foundation model for five recording devices, which is accurate, and §8 of this
repository's README records that no claim of sentience is made anywhere in its paper.

## 6. Grade: the two are placed together

The condition set is applied to Meta in [paper 01](01-the-name-graded.md) and to Dcode.AI in
[C-01](https://github.com/aevov/physics-of-intelligence/blob/main/comparisons/C-01-dcode-ai.md). Both come out in
the same place, because both fail the same rows for the same stated reason: the biological material appears as the
source of a recorded signal, which is the `Fails` case written into D-1.

| System | D-1 | D-2 | D-3 | D-4 | SEC-1…4 | Ladder placement |
|---|---|---|---|---|---|---|
| Meta, Universal Brain Model | not met | not met | not met | not met | not present | Wave 2 by architecture, Wave 1 by published measurements, ceiling below Wave 3 |
| Dcode.AI / Emotiv, Large Brain Model | not met | not met | not met | not met | not present | Wave 2 by architecture, Wave 1 by published measurements, ceiling below Wave 3 |
| This author's LBM substrate | declared | declared | declared | declared | declared, not graded | Not placed: no instrument run is published against a live endpoint |

The third row is in this table on purpose.
[`delineations/06`](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/06-the-condition-set-is-not-substrate-neutral.md)
grades this estate's own substrate claims as `declared`, and the placements above are ceilings under the same rule
that produces that grade: the
[Neuronance ladder](https://github.com/aevov/neuronance-the-worlds-only-neurological-resonance-framework) takes a
system's wave from the highest dimension with a published run, and no run of RCB, MTI or APB is published for any
of the three rows. A state-space model and a transformer are different architectures; under a conservative reading
of that rule they receive the same placement, which is the honest result and the one the owner of this framework
applies to his own material.

## 7. Who else publishes LBM for a brain model

A reader trying to find out what the letters mean in this field hits several unrelated things at once. The rows
below are the parties that use the letters for a system of this class, each with a date a third party can verify.

| Party | Expansion, in their own words | Verbatim | Dated |
|---|---|---|---|
| Jiang, Zhao and Lu (LaBraM) | "Large Brain Model (LaBraM)" | "a unified foundation model for EEG called Large Brain Model (LaBraM)" | arXiv v1 2024-05-29; repository created 2024-01-17T02:27:42Z, 697 stars, description "[ICLR 2024 spotlight] Large Brain Model for Learning Generic Representations with Tremendous EEG Data in BCI" |
| Dcode.AI, with Emotiv | "Large Brain Model", LBM | "Dcode.AI · The Large Brain Model" | Site read 2026-12-11; docs page carries "VERSION 2026.10" |
| BioSerenity | "The Large Brain Model" | "The Large Brain Model is BIOSerenity's self-supervised foundation model for clinical electroencephalography" | Page read 2026-12-11, `ee6057926f613d95` |
| Emotiv (hardware vendor, first-party page) | "Large Brain Model", LBM | "Build With the Large Brain Model"; "Emotiv is building a foundation model for the human brain" | Page read 2026-12-11, `2c86687ccdcb41dc`; page text: "15+ Years of EEG research · 4K+ Institutions · 23K Scientific Publications · 240K Hours" |
| tristan-day-research (NeuroStorm) | "a Large Brain Model (LBM)" | "NeuroStorm is a Large Brain Model (LBM), with a similar architecture to an LLM." | Repository created 2024-12-27T21:43:10Z; note that the repository the earlier dossiers cited as `NeuroStorm` is now served at `NeuroStorm_seizure_detection`, and the plain name returns HTTP 404 |
| Lee et al. (capability audit) | "Large Brainwave Foundation Models (LBMs)" | "state-of-the-art LBMs achieve only marginal improvements (0.9%-1.2%) over traditional deep architectures while requiring significantly more parameters" | arXiv:2507.01196 v1 2025-07-01; authors' repository created 2025-12-12T19:23:40Z, description "[ICML 2025] Forty-Second International Conference on Machine Learning 2025" |
| Barmpas et al. (NeuroRVQ) | "Large Brainwave Model (LBM)" | "We introduce NeuroRVQ, a scalable Large Brainwave Model (LBM) centered on a codebook-based tokenizer." | arXiv:2510.13068: v1 2025-10-15, v3 2026-02-10 read here, v5 2026-11-07 is the current version |

Three observations that belong with the table rather than with the argument.

* The phrase is not this estate's, and the earliest dated use of it in this class is LaBraM's, in January and May
  2024. [Paper 04 §4](04-what-a-name-is-worth.md) states that plainly and does not claim priority over the string.
* The parties in the table do not agree with each other on what the letters expand to: *Brain*, *Brainwave*,
  singular and plural, in at least four orders. There is no industry definition being appealed to.
* The capability audit and NeuroRVQ share an author, and both expand the abbreviation away from *brain*. That
  audit is the most useful row in the table for a reader deciding what the label buys: it measures the class
  against traditional architectures and finds 0.9%–1.2% gains at several times the parameter count.

## 8. The older and larger owner of the letters

Before a reader chooses a sense of LBM, the sense they are most likely to hit first has to be ruled out. In
computational fluid dynamics the letters are long-standing, in continuous use since the early 1990s, and the
vendors below use them without any reference to brains. This is sense II in
[paper 04 §4](04-what-a-name-is-worth.md) and the subject of
[C-04](https://github.com/aevov/physics-of-intelligence/blob/main/comparisons/C-04-lattice-boltzmann-collision.md);
the rows here are first-party product pages, read 2026-12-11.

| Party | Verbatim | Object |
|---|---|---|
| Siemens, Simcenter Ultrafluid | "Accelerate aeroacoustics simulations with LBM on GPUs"; "Leverage a natively GPU-based Lattice Boltzmann method" | `3b1e7853a3d9c5a4` |
| Dassault Systèmes / Exa, SIMULIA PowerFLOW | "By leveraging our unique, inherently transient Lattice Boltzmann-based physics PowerFLOW CFD software performs fluid flow simulations" | quoted sentence; the page body varies between reads |
| Autodesk, XLB | "XLB is a fully differentiable 2D/3D Lattice Boltzmann Method (LBM) library" — repository description "XLB: Accelerated Lattice Boltzmann (XLB) for Physics-based ML", created 2023-05-04, 527 stars | `d50a72b17074fca9` |
| OpenLB | "What are Lattice Boltzmann Methods (LBM)?" | `1922588cfc024840` |
| waLBerla, University of Erlangen | "waLBerla (widely applicable Lattice Boltzmann from Erlangen)" | `a9045b97030c7c20` |
| FluidX3D / ProjectPhysX | "uses the lattice Boltzmann method (LBM) to simulate fluid flow on GPUs" | `69173c8e203e2bc2` |

Two of these rows carry a second collision worth naming. Autodesk's XLB is a lattice Boltzmann library inside a
"Physics-based ML" collection, and Siemens markets "LBM on GPUs" for aeroacoustics. A reader searching for LBM in
2026 therefore meets fluid solvers, EEG foundation models and robot behaviour policies in the same result set.
This estate's use of sense II is not separate from that literature: the Wave 4 runner steps a D3Q19 field, which is
a lattice Boltzmann model, and says so.

## 9. A fourth expansion, from a much larger company

Robotics has taken the letters for a third meaning, in a release from two organisations that are both larger than
every party above.

> "demonstrating a Large Behavior Model (LBM) powering the Atlas humanoid robot" — Boston Dynamics and Toyota
> Research Institute, 20 August 2025 (`tri.global`, `05e8ed02d247ade7`)

Toyota Research Institute publishes the benchmark as `ToyotaResearchInstitute/lbm_eval`, created 2025-05-08,
pushed most recently 2026-04-20, 127 stars, described as "Simulation benchmark from Toyota Research Institute
containing 49 tasks that measure the performance of Large Behavior Model policies" (`api.github.com`,
`da1e68785b2b0360`).

*Large Behavior Model* is unrelated to brain substrates and to fluid methods. It is listed here because it is the
use of the abbreviation a general reader is now most likely to encounter in an AI context, and because it settles
the point this inventory exists for: the letters are not a term of art in any one field. A party that wants a
phrase to mean something specific has to publish the conditions with it, which is what the dossier set does and
what no row in §7, §8 or §9 does.

## 10. Negative reads

The searches run on 2026-12-11 that produced no first-party use of LBM for a brain model:

| Party | Read |
|---|---|
| Meta | Uses "Universal Brain Model" and "UBM" for the released system; no use of LBM or Large Brain Model was found in the repository README or the paper PDF. |
| Google DeepMind, Microsoft, IBM, NVIDIA, Alibaba, Baidu, Tencent, Huawei | No first-party page found that names a brain model with these letters. NVIDIA's use of LBM is the fluid-dynamics sense in its GPU Gems chapter; see [C-05 §2](https://github.com/aevov/physics-of-intelligence/blob/main/comparisons/C-05-parties-not-in-this-class.md) for the method and the dates. |
| `inbrain.ai` | Present, and does not use the abbreviation for a brain model. |
| NeurIPS | No "Large Brain Model Challenge" or equivalent track found; Dcode's home page states "NeurIPS 2026 Explore SAMBA, our long-context EEG model, hands-on", which is a vendor's own statement about a booth or session and not a venue record for the LBM. |

A negative read is a bounded claim: it records what these searches returned on one date, not that nothing exists.

## 11. The checks, as commands

Run from any directory. No file from this repository is needed.

```bash
# The two names, from each party's own first line.
curl -sL https://raw.githubusercontent.com/facebookresearch/universal-brain/main/README.md | sed -n '3p;5p'
curl -sL https://dcode.ai/ | grep -o "Dcode.AI · The Large Brain Model" | head -1

# The physics vocabulary, counted in Meta's own paper.
curl -sL -o ubm.pdf https://raw.githubusercontent.com/facebookresearch/universal-brain/main/paper/universal_brain_model.pdf
pdftotext ubm.pdf ubm.txt
for t in Kuramoto thermodynamic "lattice Boltzmann" dissipat coheren entrop phase-lock; do
  printf "%-18s %s\n" "$t" "$(grep -ic "$t" ubm.txt)"; done

# The same count over Dcode's docs page.
curl -sL https://dcode.ai/docs -o dd.html
for t in Kuramoto thermodynamic "lattice Boltzmann" dissipat coheren entrop phase-lock; do
  printf "%-18s %s\n" "$t" "$(grep -io "$t" dd.html | wc -l)"; done
sha256sum dd.html | cut -c1-16          # 5f60785812e63f92 on 2026-12-11

# Emotiv putting universal and Large Brain Model in one sentence.
curl -sL https://www.emotiv.com/about | grep -o "universal EEG foundation model / Large Brain Model"

# The third expansion, in a vendor's own release.
curl -sL https://www.tri.global/news/ai-powered-robot-boston-dynamics-and-toyota-research-institute-takes-key-step-towards-general \
  | grep -o "Large Behavior Model (LBM)" | head -1

# The abbreviation's oldest owner, on two product pages.
curl -sL https://www.siemens.com/en-us/products/simcenter/fluids-thermal-simulation/ultrafluid/ \
  | grep -o "GPU-based Lattice Boltzmann method"
curl -sL https://fluidx3d.com/ | grep -o "lattice Boltzmann method (LBM)"
```

Each `grep -o` above prints its own pattern back when the sentence is present and prints nothing when it is not,
so a reader who sees no output is looking at a page that has changed since the date in §1.

## 12. What this paper does not say

* It does not say Meta and Dcode are the same product, the same size, or of the same quality. It says their
  published descriptions place them in the same architectural class, and that class is the one the two names are
  about.
* It does not say either party copied the phrase from anyone. §7 lists parties who published it earlier, and no
  claim of contact is made or needed.
* It does not grade capability. Meta reports first place on 74 tasks across five devices; Dcode reports accuracy
  and AUCROC gains over its baselines; the audit in §7 reports that models of this class beat traditional
  architectures by 0.9%–1.2% at a large increase in parameters. Those are benchmark questions and this paper
  leaves them.
* It does not claim the phrase *Large Brain Model* for this estate. The claim in this repository set is about the
  condition set: a system that satisfies D-1 through D-4 and SEC-1 through SEC-4 qualifies, and a system described
  as a model over recorded signal does not, whichever company is larger.

---

Previous: [04 — What a name is worth](04-what-a-name-is-worth.md) ·
Next: [06 — NeuralBench scores decoding, and where the ladder places it](06-neuralbench-scores-decoding-not-resonance.md) ·
[Repository README](../README.md) ·
[Conditions applied here](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md)
