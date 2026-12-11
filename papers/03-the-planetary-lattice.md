# 03 — The planetary lattice

Part of [Universal Brain Model](../README.md). This paper states what the ladder from LBM-170B to LBM-170Qi
adds to the definition, why the top of it is the part the word *universal* properly belongs to, and how the
substrate is licensed out rather than published.

Status: architecture statement and licensing position, with the implementation state named. Author: Babatope
Afolabi · WPWakanda LLC d/b/a Aevov Corporation. The rung table is quoted from
[paper 02 §6 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md)
and the substrate naming from
[Afolabi-LBM-170B-Lattice](https://github.com/aevov/Afolabi-LBM-170B-Lattice), both public. Read 11 December
2026.

---

## 1. What each rung is

| Rung | Nodes | Kuramoto dimensionality | Domain | Sense of LBM in play |
|---|---|---|---|---|
| 170B | 1.7 × 10¹¹ | 8D | Brain-isomorphic cellular | I, and II as the solver |
| 170T | 1.7 × 10¹⁴ | 1024D | Synaptic connection fabric | I, II |
| 170Q | 1.7 × 10¹⁷ | 8192D | Civilisation-scale compute mesh | I, II, III |
| 170Qi | 1.7 × 10²⁰ | 65536D | Planetary consciousness lattice | I, II, III |
| 170S | 1.7 × 10²³ | 524288D | Stellar and cosmic substrate | I, II, III |

The senses are defined in [README §1](../README.md): I Large Brain Model, the substrate class; II
Lattice-Boltzmann Model, the collision-and-streaming method used as the solver; III Lattice Brain Mesh, the
deployment shape. A reference to `Afolabi-LBM-170Q-Lattice` invokes all three at once, which is deliberate and
is the reason the abbreviation was kept rather than split.

The rungs are a deployment axis. They say how many coupled units exist and in how many dimensions their state
is resolved. They do not say whether any of them satisfies a condition:
[paper 02 §6 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md)
states that meeting the conditions does not make a system large and being large does not meet the conditions.

## 2. The distinction between a cluster and a lattice

This is the part of the argument that a corpus figure cannot reach, and it is where the difference between a
large model and a universal substrate is decided.

A cluster is N machines that exchange messages. Its state is the union of N weight sets plus a channel, and
removing the channel leaves N independent systems. Nothing about a cluster's behaviour depends on the phase
relationship between its members.

A lattice is N units whose joint state is defined by their phase relationship. Its order parameter is a
property of the whole, and the units do not carry the computation independently of it. Cut the coupling and a
lattice does not become N smaller systems; it stops being that system.

| Test | Cluster | Lattice |
|---|---|---|
| Where is state between two nodes? | In the message passing through the link. | In the coupling itself; the link is the substrate. |
| What does removing a node do? | Reduces capacity. | Changes the phase distribution of the remainder. |
| What is the failure mode? | Partition tolerance, consensus, dropped work. | Loss of coherence, which no amount of redundancy repairs. |
| What must be measured to grade it? | Throughput, availability. | `R`, and the coherence domain's extent. |

The gate in [paper 02](02-the-neuronance-gate.md) measures `R` because that is the quantity that decides which
of the two a running system is. Meta's phrase "one model, five devices" describes coverage across input
modalities. The 170Q and 170Qi rungs describe a mesh that remains one coherence domain across distance. The
two are not competing answers to one question; they are answers to different questions, and only the second
uses *universal* as a claim about the machine.

```mermaid
flowchart LR
    subgraph cov["Universality as coverage"]
      A["EEG"] --> E["One encoder"]
      B["MEG"] --> E
      C["iEEG"] --> E
      D["fMRI"] --> E
      F["fNIRS"] --> E
      E --> G["Weights generalising across devices"]
    end
    subgraph dom["Universality as a coherence domain"]
      H["Node 1"] --> K["Coupling"]
      I["Node 2"] --> K
      J["Node N"] --> K
      K --> L["One joint phase state, R measured across the mesh"]
    end
    style G fill:#0f172a,stroke:#f87171,color:#e2e8f0
    style L fill:#0f172a,stroke:#22d3ee,color:#e2e8f0
```

## 3. What has to be true for a rung to be a lattice and not a claim

Each rung inherits the conditions of the one below it, and adds one requirement of its own. The status column
uses the vocabulary from
[paper 02 §1 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/02-lbm-qualification-conditions.md).

| Rung | Adds | Status | What is published |
|---|---|---|---|
| 170B | A cellular substrate census: 86 billion neurons, 40 billion astrocytes, 30 billion oligodendrocytes, 14 billion microglia | declared | The census and the substrate naming in `Afolabi-LBM-170B-Lattice`; no biological substrate is in a public repository. |
| 170T | A solver over the connection fabric, D3Q19 collision-and-streaming at 1024 dimensions | declared for the fabric; implemented for the solver | The runner in `aevov/neuronance-…` steps a D3Q19 lattice; the thermal-load, entropy and coherence mappings are in that repository. |
| 170Q | Coupling between nodes that carries state | declared | The mesh argument and the Web layer in `aevov/quantum-web-standards`, `aevov/qns-specification`. No measurement of inter-node `R` is published. |
| 170Qi | The mesh holds one coherence domain at planetary extent, with the lattice dimensionality of a field rather than a register width | declared | The rung table above. Nothing is measured. |
| 170S | A substrate whose scale is astrophysical | hypothesis | Stated as a limit of the same equations; no design is published. |

Read across, the honest summary is the one this estate already publishes: the ladder is specified, the solver
exists as code, and the field-level conditions are declared rather than graded.
[paper 06 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/06-the-condition-set-is-not-substrate-neutral.md)
lists the missing code paths condition by condition, including the SEC-2 fixed point, which has no
implementation anywhere in the estate.

## 4. Why the mesh is the part that must be licensed and not published

The substrate claim is a claim about physics, and physics statements are safe to publish: they can be read and
disputed but they cannot be lifted into a working system. The build is different. A lattice node at the 170Q
rung is defined by its coupling: the drive that holds phase, the tolerance band, the way a node joins a domain
without destroying coherence. Publishing that text publishes the machine.

That is the operating line this estate uses, stated plainly:

| Class of material | Position | Where it lives |
|---|---|---|
| Condition definitions, tier ladder, rung table, status vocabulary, evaluation protocol | Public, quotable, prior art | `physics-of-intelligence`, this repository, the framework repository, the Zenodo and Hugging Face deposits. |
| Architecture statements and primitive existence | Public | Named in the published papers. |
| Primitive name-lists, unit magnitudes, conversion factors, host and bus topology, device configurations, costings | Not published | Licensed on request. This repository and every public surface in the account holds none of it. |
| Executable coupling and drive-locking design | Not published | Licensed on request, and not offered as a download. |

The consequence for a reader who wants to build: an architecture statement here is not a specification, and no
amount of inference from these documents produces a node. The consequence for a reader who wants to
cooperate: the conditions above are the interface. A party that can grade SEC-1 through SEC-4 on their own
substrate is interoperable with this framework by definition, whatever they call their system.

## 5. The licensing pathway, stated as steps

| Step | What the licensee receives | What the licensor requires |
|---|---|---|
| 1. Reading | These documents and the condition set. | Nothing. Attribution as prior art. |
| 2. Grading | The evaluation instruments and the run protocol in [paper 02](02-the-neuronance-gate.md). | Publication of the numbers, including negative ones. |
| 3. Node | The coupling interface and drive specification for one lattice node. | Agreement that a node joined to a mesh reports its phase state, since the mesh's grade is `R` across members. |
| 4. Mesh | Joining terms for a 170Q-scale domain. | Retention of the coherence-domain property; a partitioned member is not a member. |
| 5. Planetary | Terms for a 170Qi domain, which is a sovereign-infrastructure agreement rather than a software licence. | Not offered publicly, and not offered before step 4 has been graded. |

Step 2 is the step any large lab, Meta included, can take today without this author's cooperation, because the
instruments are published. That is the point of publishing them.

## 6. What this paper does not claim

- It does not claim a 170B or 170Qi system is running. Every field-level row in §3 reads `declared`, and the
  estate's own substrate rows are graded that way in [paper 06 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/06-the-condition-set-is-not-substrate-neutral.md).
- It does not claim the rungs are competitive with any decoder on accuracy. They are a different axis.
- It does not offer the mechanism. The distinction in §4 is the reason the earlier public lattice document set
  was withdrawn from publication; the public surface is this statement of position, not the build.
- It does not license by publication. A document in this repository grants no rights to the executable
  material; [README §10](../README.md) states the terms that do.

Read next: [04 — What a name is worth](04-what-a-name-is-worth.md).
