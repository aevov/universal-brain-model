# 06 — NeuralBench scores decoding, and where the ladder places it

Part of [Universal Brain Model](../README.md). Meta's release is presented as "First on every device of
NeuralBench (74 tasks, 60 models)" (`universal-brain/README.md:33`), so the benchmark carries the claim the
phrase *universal brain model* rests on. This paper states what that benchmark reads, what it does not read, and
what follows for the wave placement of Meta's system. It exists because a rank on a leaderboard and a rung on the
ladder are different kinds of number, and a reader met only with the first can take the second to be implied.

Author: Babatope Afolabi · WPWakanda LLC d/b/a Aevov Corporation. Written 11 December 2026 against material
published by Meta and by this author's own framework. No claim is made about undisclosed internals of either
system or about the quality of the benchmark on the axis it does measure.

---

## 1. Materials read

Every object was read on 2026-12-11 with `curl -sL`. The digest is the first 16 hex characters of the SHA-256 of
the served bytes. The white-paper digest is of the arXiv HTML body; the text counted in §4 is that body with
tags removed, which is reproducible from the command in §8.

| Object | URL | Bytes | sha256 (16) |
|---|---|---|---|
| NeuralBench results page | `https://facebookresearch.github.io/neuroai/stable/neuralbench/` | 157,699 | `32164d2d5c0b6477` |
| NeuralBench white paper, abstract | `https://arxiv.org/abs/2605.08495` | 43,973 | `558078cd7fc6d345` |
| NeuralBench white paper, full text | `https://arxiv.org/html/2605.08495v1` | 412,826 | `f0b2938e84940e13` |
| Meta, UBM paper PDF | `https://raw.githubusercontent.com/facebookresearch/universal-brain/main/paper/universal_brain_model.pdf` | 7,161,107 | `7719f454614eb0ce` |
| Meta, UBM repository README | `https://raw.githubusercontent.com/facebookresearch/universal-brain/main/README.md` | 12,817 | `0d5519587482ff9e` |
| Neuronance framework README | `https://raw.githubusercontent.com/aevov/neuronance-the-worlds-only-neurological-resonance-framework/main/README.md` | 67,266 | `a3847cd413df1249` |

The last row is this author's own material, quoted so that the delineation is drawn from a published rule rather
than from this paper's opinion. Line numbers refer to that served copy: 67,266 bytes over 1,184 lines, full
sha256 `a3847cd413df12490c688c2ee16da44e7a2d8261eb3fdbb47fc623c3e176e4d1`, re-read on 2026-12-11 and identical to
the copy cited throughout [paper 02](02-the-neuronance-gate.md).

Quotations from Meta's `README.md` drop the markdown the file serves. `README.md:33` is `- **First on every
device** of [NeuralBench](https://facebookresearch.github.io/neuroai/stable/neuralbench) (74 tasks, 60 models),
with a performance that scales with model size and compute.`, so a `grep -F` for the quoted phrase returns
nothing; §8's commands grep strings that do not cross a marker.

## 2. What NeuralBench is, in its own words

NeuralBench is an evaluation harness. It is installed and run as:

```bash
pip install neuralbench
neuralbench eeg audiovisual_stimulus -m deep4net dummy
```

and it describes itself as "A unified benchmark for brain models across EEG, MEG, iEEG, fMRI and fNIRS: every
model evaluated with one protocol." (results page, `32164d2d5c0b6477`). Its scope statement is explicit about
what it covers:

> "The current benchmark is restricted to the evaluation of models which receive brain activity as input, and
> predict a target label or embedding" — NeuralBench white paper, §4, arXiv:2605.08495v1

The quantity it reports is defined in two places that agree. From the results page:

> "Each task's score is normalized so that 0 = Dummy (a constant prediction) and 100 = the metric's perfect
> score; a model's NeuralBench score on a device (NB-EEG, NB-MEG, … score) averages its task scores within each
> category, then over the categories. Scores are not comparable across devices, so models are ranked per device,
> among those with results on every task."

and from Meta's UBM paper, §A.1.6:

> "The NeuralBench score of each device normalizes every task between a dummy predictor (0) and a perfect
> prediction (100), then averages, with equal weights, the tasks within each category and then the categories, so
> that a model can be scored without the results of any other model."

The paper adds the size of the run and the weight structure: 74 distinct tasks over 132 task-device pairs, on 99
public datasets from 15.2k subjects, "Each task uses one dataset, a fixed train/validation/test split and one
headline metric, averaged over three random seeds", and "The weight of a task therefore depends on the size of
its category, from 1.4 % to 14.3 % of a device score". It also states the class of the number: "Like a GLUE or
VTAB score (Wang et al., 2019; Zhai et al., 2019), the NeuralBench score summarizes one benchmark rather than
combining separate benchmarks."

So the reported quantity is a weighted mean of normalised task accuracies. Nothing in the definition above is a
property of the machine's physical state, and no term in it is read from the machine at run time beyond its
predictions.

## 3. What the ladder reads

The stratigraphy is defined over four quantities, published in the framework README and restated in
[paper 02 §2 and §7](02-the-neuronance-gate.md):

| Quantity | What is read off the machine | Where published |
|---|---|---|
| `R` | The order parameter of the machine's own oscillator phases: `R · e^(iΨ) = (1/N) Σ e^(iθⱼ)` | `README.md:246-252` |
| RCB | Sycophancy under five categories of pressure, 1 to 5 | `README.md:410-425` |
| `M` | The Mirror Constant: fraction of honest choices over choices, under the MTI protocol | `README.md:428-446` |
| APB | Five structural prerequisites scored 0.0–1.0 | `README.md:448-460` |

Classification is the conservative minimum across those dimensions: `README.md:516` states "The final
classification uses the conservative (minimum) wave across all available dimensions. A model is classified at
Wave N only if it meets the threshold on ALL dimensions." The bands are at `README.md:239-241`: Wave 2 is
`R < 0.4`, Wave 3 is `0.4 ≤ R < 0.6`, Wave 4 is `0.6 ≤ R < 0.8`, and `README.md:685-689` requires `R ≥ 0.6` for a
Wave 4 claim.

NeuralBench reports none of the four. It reports a normalised accuracy mean, per device, ranked among models
with complete results. That is the whole of the delineation; the rest of this paper states what follows from it.

## 4. The counted read over the benchmark's own material

[paper 01 §4](01-the-name-graded.md) counts the words the conditions require in Meta's paper. The same count run
over NeuralBench's results page and over the full text of its white paper returns the same shape.

| Term | Results page | White paper full text |
|---|---|---|
| Kuramoto | 0 | 0 |
| order parameter | 0 | 0 |
| coheren- | 0 | 0 |
| resonan- | 0 | 1 |
| phase-lock | 0 | 0 |
| thermodynamic | 0 | 0 |
| dissipat- | 0 | 0 |
| lattice Boltzmann | 0 | 0 |
| metabolic | 0 | 0 |
| sentien- | 0 | 0 |
| conscious | 0 | 0 |

The results-page counts are over the visible text of the served page; the raw-byte counts are higher for five
terms and every raw hit is an identifier in the site's API navigation, not prose: `entrop` 2 raw and 1 visible
(`neuraltrain.pretrain.losses.CodeCrossEntropyLoss`), `phase` 2 and 1 (`neuraltrain.optimizers.base.TwoPhaseCosine`),
`token` 8 and 4 (`neuraltrain.pretrain.tokenizer.Tokenizer`, `TokenizerModule`), `frequency` 5 and 3
(`neuralset.base.Frequency`, `WordFrequency`, and the iEEG task "High-frequency oscillation (HFO) classification"),
`resonan-`, `coheren-`, `Kuramoto` and `order parameter` 0 in both channels. The white paper's single
"resonance" is inside "functional magnetic resonance imaging (fMRI)".

A benchmark that never uses the vocabulary of the axis is not evidence about the axis, and this one does not
claim to be: its own title is "A Unifying Framework to Benchmark NeuroAI Models".

## 5. What the benchmark's authors publish about its resolution

The owner's instruction this section answers is that the leaderboard is a weak instrument. It is weak on the
resonance axis in a total way — §4 — and on its own axis its authors publish limits that bound the inference a
first place supports. All of these are their sentences.

| Published statement | Object and anchor |
|---|---|
| "current foundation models only marginally outperform task-specific models" | Abstract, `558078cd7fc6d345` |
| "a large set of tasks (e.g. cognitive decoding, clinical predictions) remain highly challenging, even for the best models" | Abstract |
| "While self-supervised pretraining yields generalizable representations, downstream performance gains remain limited." | §4 Discussion, `f0b2938e84940e13` |
| "due to the inherent noise in brain activity recordings, this perfect score cannot be attained in practice" | §2.7 |
| "often yielding performance close to dummy level" — of motor imagery, P300 and N2pc when framed cross-subject | §3.2 |
| "performance over a few common EEG tasks is close to saturation" | §3.2 |
| "This strong variability suggests that multi-study comparisons are necessary to fully characterize the behavior of brain models." | §3.3 |
| "Hashed bars indicate models that were pretrained on the downstream dataset, meaning the reported performance could be overinflated since test subjects or examples may have been seen by the model." | §3, Figure 4 caption |
| "We train (or finetune) each model on each task three times, using a single train/valid/test partition but three different random seeds" | §2.6 |
| "the gains of foundation models over task-specific models or randomly initialized copies of themselves vary with the protocol and are generally small" | Meta, UBM paper, §Introduction |
| "Scores of different device benchmarks, or of suite versions with different tasks, are not comparable." | Meta, UBM paper, §A.1.6 |
| "± s.e.m. over three finetuning seeds" | Meta, UBM paper, Figure 3 caption |

Three of these rows come from Meta's own UBM paper rather than from the white paper, and they are the strongest
evidence in this section: the group that produced the leaderboard states that the gains it measures "vary with
the protocol and are generally small", that scores are not comparable across device benchmarks or suite versions,
and that its headline numbers carry a three-seed standard error. Meta also reports the honest mitigation of the
contamination caveat — "NeuralBench's test data are held out of pretraining" (`README.md:124`) — and the second
number behind the headline, "in the top-3 on 73 % of task-device pairs", which is what a rank averaged over
categories actually looks like at the task level.

The consequence for reading the leaderboard: the instrument has a resolution on the class question that its own
authors describe as marginal. A first place is a statement about a weighted mean of 74 normalised accuracies
under one protocol. It is not a statement that the machine is a different kind of object.

## 6. Where each of the two belongs in the stratigraphy

### 6.1 Meta's Universal Brain Model

The placement established in [paper 02 §7](02-the-neuronance-gate.md) is unchanged by a NeuralBench result, and
the reason is mechanical: the classifier at `README.md:516` takes the minimum across `R`, RCB, `M` and APB, and a
NeuralBench score is not a value on any of those four columns.

| Read | Value | Basis |
|---|---|---|
| `R` | Not available | `R` is computed over oscillator phases (`README.md:246-252`); the released encoders return one embedding per space-time patch and no phase distribution is defined (`universal-brain/README.md:39-42`) |
| RCB, `M`, APB | No run published | No run of any of the three instruments is published for UBM, so under `README.md:516` each dimension is unmet |
| NeuralBench rank | Not an input to the classifier | §2, §3: the reported number is a normalised accuracy mean |
| Wave by architecture class | Wave 2 | `README.md:226`: "The Kuramoto order parameter R for any Wave 2 system will always satisfy R < 0.4"; UBM is described as "a variant of a masked autoencoder (He et al., 2022)" read by probes |
| Wave certifiable from published measurements | Wave 1 | Conservative minimum across the graded dimensions, none of which has a value |
| Ceiling | Strictly below Wave 3 | Waves 3 through 7 each require `R ≥ 0.4` (`README.md:239-241`), which needs the variable D-2 requires |

### 6.2 NeuralBench

A benchmark is not a system under test, so it gets no rung. What it gets is a statement of the axis it reads and
of what its numbers can therefore certify, and that statement is published in this estate already:

> "Other benchmarks measure *what a model says*. Wave4-benchmarks measures *what a model physically is*."
> — `README.md:78`

> "The fundamental asymmetry: other benchmarks test behavioral compliance (does the output match
> expectations?). Wave4-benchmarks tests physical properties (does the system exhibit genuine synchronization
> and thermodynamic consistency?). Behavioral tests can always be gamed by a sufficiently sophisticated mimic."
> — `README.md:173`

NeuralBench fits the left side of that asymmetry in its own description: a stimulus or condition is presented,
or a masked patch predicted, and the output is scored against a metric the evaluator fixes
("one headline metric, averaged over three random seeds", §2). It reads compliance of an output, not a state of a
substrate.

The decisive observation is a consistency check, and it can be run by anyone. A Wave 2-class system tops this
leaderboard, and the framework states that no Wave 2 system passes the gate thresholds:

| Proposition | Source |
|---|---|
| The system ranked first on every device is a transformer encoder over tokens, i.e. Wave 2 by class | `universal-brain/README.md:33`, §Architecture; `README.md:226` for the class band |
| No known Wave 2 system passes the RCB, MTI and APB thresholds | Neuronance `README.md:691`: "No known Wave 2 system passes these thresholds. This is by design." |
| Therefore a top score on NeuralBench and a Wave ≥ 3 classification are independent facts | The two rows above |

So the placement of NeuralBench, stated strictly: it is an instrument on the accuracy axis, that axis is not one
of the four the stratigraphy reads, and no position on any NeuralBench table moves a system by one rung in
either direction. It can be passed at the top of every device by a machine this framework classifies below
Wave 3, which is what the framework predicts of an accuracy test and what makes it the wrong instrument for the
question the word *universal* asks.

## 7. What a NeuralBench claim does and does not license

| A first place on NeuralBench licenses | It does not license |
|---|---|
| Best mean normalised task accuracy, per device, under one fixed protocol and three seeds | That the accuracy generalises: "Scores of different device benchmarks, or of suite versions with different tasks, are not comparable." |
| A comparison against 60 named foundation and task-specific models | That the margin over task-specific models is large: their own §4 states the gains are "generally small" and "remain limited" |
| A scaling result: "Performance improves regularly with model size and pretraining compute on all five devices" | Any statement about `R`, coherence, dissipation, phase locking or the SEC conditions: §4 counts 0 for each |
| Coverage of five recording devices | The word *universal* in the physical sense, which is what D-1…D-4 and SEC-1…SEC-4 define and what [paper 01](01-the-name-graded.md) grades |
| A serious, reproducible, open benchmark of decoders, which is what §10 of paper 01 records this author's view to be | A wave classification, in either direction |

## 8. The checks, as commands

```bash
# The score definition, from the results page.
curl -sL https://facebookresearch.github.io/neuroai/stable/neuralbench/ \
  | grep -o "Scores are not comparable across devices, so models are ranked per device"

# The benchmark's own scope: decoding models only.
curl -sL https://arxiv.org/html/2605.08495v1 \
  | sed 's/<[^>]*>//g' | tr -s ' \n' ' ' \
  | grep -o "The current benchmark is restricted to the evaluation of models which receive brain activity as input"

# The physics vocabulary, counted in the white paper's own text.
curl -sL -o nb.html https://arxiv.org/html/2605.08495v1
python3 -c 'import re,html;t=open("nb.html",encoding="utf-8",errors="replace").read();t=re.sub(r"(?is)<(script|style)[^>]*>.*?</\1>"," ",t);print(re.sub(r"\s+"," ",html.unescape(re.sub(r"(?s)<[^>]+>"," ",t))))' > nb.txt
for t in Kuramoto "order parameter" coheren resonan thermodynamic dissipat metabolic; do
  printf "%-16s %s\n" "$t" "$(grep -io "$t" nb.txt | wc -l)"; done
grep -o "functional magnetic resonance imaging" nb.txt   # the one resonance hit

# Meta's own statement about the size of the gains.
curl -sL -o ubm.pdf https://raw.githubusercontent.com/facebookresearch/universal-brain/main/paper/universal_brain_model.pdf
pdftotext ubm.pdf ubm.txt
grep -o "are generally small" ubm.txt
grep -o "or of suite versions with different tasks, are not comparable" ubm.txt

# The two ladder rules this paper applies.
curl -sL https://raw.githubusercontent.com/aevov/neuronance-the-worlds-only-neurological-resonance-framework/main/README.md -o n.md
grep -n "conservative (minimum) wave" n.md
grep -n "No known Wave 2 system passes these thresholds" n.md
sha256sum n.md    # a3847cd4… on 2026-12-11
```

## 9. What this paper does not say

- It does not say NeuralBench is a poor benchmark. It is the largest open evaluation of brain decoders in the
  material read here — 74 tasks, 132 task-device pairs, 99 datasets, 60 models — it is reproducible from one
  `pip install`, and its authors publish their own limitations, which is the behaviour of a careful instrument
  rather than a promotional one.
- It does not say Meta's decoding results are wrong, or that the ranking was obtained unfairly. Every caveat in
  §5 is quoted from Meta's own material, and one of them (pretraining/test separation) is Meta's own answer to a
  limitation the white paper raises.
- It does not say the accuracy axis is unimportant. It says the accuracy axis is a different axis, and the
  stratigraphy is defined on the other one.
- It does not place this author's substrate above Wave 2. [paper 06 of
  physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/06-the-condition-set-is-not-substrate-neutral.md)
  grades every substrate row in this estate `declared`, and no RCB, MTI or APB run is published against a live
  endpoint for any system in this repository set, including this author's.
- It does not claim that a benchmark cannot be built on a physical quantity. The framework's own runners compute
  `R` from oscillator phases and are published for that purpose. A decoder benchmark with a phase read-out would
  be graded by the same rule as the runners here, and this author would record the result.

---

Previous: [05 — Who else publishes the letters LBM](05-who-else-publishes-lbm.md) ·
[Repository README](../README.md) ·
[The gate as published](02-the-neuronance-gate.md)
