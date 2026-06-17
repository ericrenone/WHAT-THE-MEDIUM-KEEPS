# WHAT THE MEDIUM KEEPS

**On Predictive Confirmation, Source Attribution, and the Information-Theoretic Structure of Fast Biological Inference**

*A synthesis of four independent investigations into the same problem*

---

## The Problem, Stated Once

A boxer throws a jab. Before the cross is committed, something must happen — a decision, a signal, a confirmation. The question is what, and how fast.

An observer watches a tree's reflection in moving water. The image shifts. The question is whether the tree moved or the water moved, and what kind of evidence resolves it.

These look like different questions. They are the same question.

Both are instances of a single problem: **causal attribution through an active medium under temporal pressure**. In both cases, a source emits a signal. In both cases, a medium transforms that signal before it reaches the receiver. In both cases, the receiver must reconstruct the source's behavior from the transformed output — quickly enough to act on it.

The four documents assembled here approached this problem from opposite directions. Two arrived from biomechanics and motor control, studying how combination punches chain faster than visual feedback allows. Two arrived from perceptual ecology, studying how observers and animals parse motion in water reflections. Neither investigation knew the other existed. Yet they converged — independently, across different literatures, using different vocabularies — on the same architecture.

This synthesis makes the convergence explicit and uses it to generate predictions that neither domain could produce alone.

---

## Document Inventory

### Confirm-to-Fire
A formal motor control theory built from established literature, proposing a five-component model: dual pre-loading, efference-copy contact prediction, the haptic event (pressure and angle channels in parallel), predictive confirmation comparison, and gated release through a fast subcortical pathway. The double jab is identified as the design case — the strictest test of the model, because both strikes share a single limb and no parallel pre-loading is available. Eight falsifiable predictions stated with experimental specificity. Section 13 draws a clean line between what is established and what is constructed.

### The Haptic Moment
A more accessible treatment of overlapping territory: the HPES (Haptic-Proprioceptive Event Segmentation) framework, the specific haptic fingerprint of a cleanly landed jab (200–500 Hz vibration signature, symmetric pressure distribution across the index and middle knuckles, wrist at 10–15° extension, 10–20 ms impact duration). Should be read as a companion popularization of the same underlying ideas. Several citations postdate the established literature corpus in Confirm-to-Fire; these should be treated with appropriate epistemic caution pending independent verification.

### The Wandering Image
An investigation into the reflection disambiguation problem: given only the motion of a tree's reflection in water, can the observer determine whether the source or the medium is responsible? Five sections cover the phenomenon, signal structure, limits of recovery, species-specific solutions (humans, odonates, kingfishers, herons, fish), and philosophical implications. Coherence, temporal frequency, specular behavior, parallax, and cross-modal integration identified as primary disambiguation cues. Notes explicitly that some information destroyed in transmission cannot be recovered regardless of processing sophistication.

### Source-and-Medium
A more formal treatment of the same reflection problem. Explicit decomposition of the motion field into source, medium, and observer components. The ill-posed inverse problem formalized. The friction prior articulated as a prior probability distribution over motion states. Causal reference frame attribution analyzed as the core perceptual act. Philosophical conclusion: the reflection makes visible what is always true of perception — that what arrives at the receiver is not the world but a transmission from the world, altered in transit.

---

## The Common Architecture

Set the two domains side by side without mercy.

| Dimension | Boxing | Reflection |
|-----------|--------|------------|
| Source | Motor command → punch trajectory | Tree structure and movement |
| Medium | Boxing glove + opponent surface | Water surface dynamics |
| Received signal | Haptic contact: force + angle | Optical motion field: structure + frequency |
| Forward model | Predicted contact signature (efference copy) | Ecological prior: friction prior + coherence expectation |
| Comparator operation | Match vs. mismatch against predicted template | Coherence threshold: structured vs. incoherent |
| Primary fast channel | Aβ cutaneous + proprioceptive fibers | First-order luminance motion detection |
| Secondary diagnostic channel | Angle: spatial distribution of pressure across knuckles | Specular highlights: motion independent of structural image |
| Source signal temporal range | Low-frequency force envelope, tens–hundreds of ms | 0.1–10 Hz structured oscillation |
| Medium noise temporal range | High-frequency glove compression transients | 10–100+ Hz stochastic surface perturbations |
| Gated downstream output | Force commitment and trajectory of second strike | Causal attribution: tree vs. water |
| Timing/structure robustness | Centrally programmed sequence, resistant to medium noise | Friction prior, resistant to incoherent medium noise |
| Quality/confidence modulation | Peripherally confirmed, sensitive to medium transformation | Coherence analysis, sensitive to medium dynamics |
| Expert advantage | More precise and calibrated contact template | More precise ecological prior about medium behavior |
| Serial constraint case | Double jab: single limb, forced sequential execution | Snell's window: single 48° cone, geometric constraint |
| Fast direct-detection bypass | Reticulospinal triggered release (StartReact) | Odonate horizontal polarization detector |
| Condition without medium | Shadow boxing: no contact, no medium | Still water: no surface noise to separate from source |
| Failure by medium overload | Fatigue-elevated proprioceptive noise | High wind introducing turbulence at tree-oscillation frequencies |
| Information destroyed in transit | Angular fine structure: glove low-pass filters contact geometry | High-frequency tree motion: surface low-pass filters source dynamics |

The match is not metaphorical. Both systems:

1. Maintain a forward model that predicts what the source signal looks like after passing through the medium.
2. Receive an actual signal that has been transformed by an active medium.
3. Run a fast match-vs-mismatch comparator against the prediction.
4. Gate a downstream committed state — motor release or perceptual attribution — based on comparator output.
5. Preserve timing and structural information through a centrally programmed channel resistant to medium noise.
6. Modulate quality and confidence through a peripherally confirmed channel sensitive to medium transformation.

This is one algorithm expressed twice. The question is whether the nervous system knows it.

---

## The Frequency Split

Both domains exhibit the same spectral structure.

In reflection, the source (tree) oscillates at 0.1–10 Hz. The medium (water surface) injects noise at 10–100+ Hz. Disambiguation is straightforward when these frequency bands remain separate. It fails when they overlap — when wind moves branches and surface at the same rate, the spectral separation that makes source and medium distinguishable collapses.

In boxing, the contact force envelope unfolds at timescales of tens to hundreds of milliseconds — roughly 5–50 Hz equivalent signal structure. The boxing glove is a mechanical low-pass filter: it damps the highest-frequency shock components of impact while transmitting the lower-frequency force profile. The Aβ afferent system carries this residual signal centrally at conduction velocities sufficient to arrive within the confirmation window. The high-frequency transients the glove removes are below the floor of what the confirmation comparator needs; the low-frequency envelope it transmits is the confirmation signal.

Both systems exploit the same spectral architecture: the source's characteristic dynamics occupy a lower frequency range than the medium's characteristic noise. The confirmation algorithm is, in both cases, a bandpass operation — sensitive to the source's frequency range, tolerant of the medium's frequency range. Where the bands converge, the algorithm fails. Where they remain separate, the algorithm succeeds without needing to "know" anything about the physics of the medium explicitly.

This is the frequency split. It is not stated in any of the four documents. It is the unifying spectral logic beneath all of them.

---

## The Second Channel

Confirm-to-Fire identifies an angle channel — the spatial distribution of force across the knuckle surface — as diagnostically distinct from the force channel. A square-landing punch and a glancing punch may transmit similar total force. They produce different spatial pressure profiles across the SA1 mechanoreceptor population. The angle channel tells the boxer whether the geometry of contact was correct, independent of whether it was strong.

Source-and-Medium and The Wandering Image identify specular highlights as analogously distinct from the structural motion field. Specular behavior encodes properties of the medium's surface geometry — not properties of the source. A still tree in moving water produces specular highlights that wander without any relation to the tree's anatomy. A moving tree in still water produces no such wandering highlights. Specular motion is orthogonal to structural motion as a signal channel.

Both second channels encode geometric information about the medium's interface state rather than scalar information about the source's output magnitude. Both are more diagnostically precise than the first-order channel for the specific task of source attribution. Both are underused by novices and reliably deployed by experts, because their interpretation requires a calibrated prior about the medium's characteristic signature.

The generalization: any system solving through-medium source attribution will independently discover two channels — a first-order channel encoding signal magnitude, and a second-order channel encoding signal geometry at the medium interface. The first detects that something happened. The second diagnoses whether what happened was geometrically aligned with the source's intended output. The Confirm-to-Fire model calls this the angle channel. The reflection literature calls it specular behavior. They are the same thing in different physical substrates.

---

## The Serial Constraint Problem

Confirm-to-Fire identifies the double jab as the design case of the model: both strikes use the same limb, so no parallel pre-loading is possible. The second jab cannot begin extending until the first has landed and initiated retraction. The confirmation signal and the mechanical enablement of the second strike are products of the same physical event — contact. Remove the confirmation channel here and the boxer faces a binary: run the second jab on a fixed schedule regardless of outcome, or introduce a deliberate decision gap and sacrifice speed. Neither is what expert boxers do.

Source-and-Medium and The Wandering Image describe Snell's window: the geometric constraint that limits all visual information from above the water surface to a 48° cone as seen from below. Everything that matters — the aerial predator, the atmospheric disturbance, the splash — arrives through this single pipeline. The fish must perform source/medium disambiguation in a severely channel-constrained regime with no peripheral-vision escape.

Both are cases where a physical constraint forces all relevant information through a single pipeline, making the source/medium attribution problem acute rather than distributed. In both cases, parallelism and cross-modal redundancy that would otherwise mask the architecture's failure are removed. In both cases, the system either has a working confirmation architecture or it fails. In both cases, this is the design case — the condition where the architecture's necessity becomes visible.

The general principle: serial constraints are diagnostic tests for confirmation architectures. Where parallelism allows redundancy to carry the system, the architecture can fail silently. Where the pipeline is single, the architecture must work or the organism cannot function. The double jab and Snell's window are the same diagnostic applied in two domains.

---

## The Reticulospinal and the Polarization Channel

StartReact — the triggered movement release through the reticulospinal pathway at premotor latencies under 70 ms — is described in Confirm-to-Fire as a structural proof of concept: evidence that the nervous system can hold a pre-loaded motor plan and release it through a fast subcortical channel that bypasses ordinary cortical deliberation. The channel is tuned to a specific signal property (loud, abrupt auditory stimulus above a threshold). The plan must already exist; the fast channel releases, does not create.

The odonate horizontal polarization detector is described in The Wandering Image and Source-and-Medium as a perceptual specialization that bypasses coherence analysis entirely. Rather than asking whether the image in the water is coherently or incoherently moving — the slow, flexible, general-purpose inference path — the odonate asks what the polarization state of the reflected light is. Horizontally polarized light is the signature of a water surface. The detector gives a fast, unambiguous answer to the habitat detection question without requiring any processing of image content at all.

These are not analogous evolutionary solutions. They are the same evolutionary solution — a direct detector tuned to a specific signal property that provides a fast bypass around the slow, general-purpose confirmation architecture — expressed in different organisms for different tasks. The logic is identical:

- The full confirmation pathway is slow, flexible, and metabolically expensive.
- A specific signal feature is sufficiently diagnostic to resolve the downstream commitment without full pathway processing.
- A specialized fast channel tuned to that feature bypasses the slow pathway for that specific case.
- The bypass is not available for novel or complex cases — only for the specific feature it is tuned to.

The prediction that follows: all fast-bypass channels in biological systems, across all sensory modalities and motor systems, should share these four properties. A fast-bypass channel that cannot be described in terms of these four constraints is likely not a true bypass — it is either part of the full confirmation pathway operating quickly, or a different phenomenon entirely. This is a structural characterization of evolutionary specialization in confirmation systems, not just a comparison of two examples.

---

## Shadow Boxing as Still Water

This synthesis produces one observation that neither domain has explicitly articulated.

Shadow boxing and still water are equivalent conditions. Both eliminate the medium.

When a boxer shadow boxes, the motor program executes without contact. There is no medium — no glove-opponent interface — to transform the efference copy's prediction into a real haptic event. The forward model is exercised; the comparator receives no signal. The boxer rehearses the source; they do not train the confirmation gate.

When an observer watches a tree reflected in perfectly still water, the image transmits the source's geometry without medium-added transformation. There is no surface noise to separate from source signal. The coherence analysis algorithm has nothing to parse; the specular-disambiguation circuit has no wandering highlights to detect. The observer can read the tree's motion perfectly — but they cannot train their source/medium discrimination algorithm against it.

Confirm-to-Fire states this directly for boxing: "Heavy bag and pad work is not primarily for conditioning or power development; it is the data stream on which the confirmatory sub-system is trained." The still-water equivalent of this statement is: watching an undisturbed lake does not train source/medium disambiguation. It trains an entirely different skill — reading source dynamics through a transparent channel — which is precisely not what is needed when the channel is active.

The training implication applies to both domains: expertise in through-medium source attribution is trained on disturbed conditions, not clean ones. The ability to find the source in the noise requires prior exposure to the noise. A boxer whose entire training is shadow boxing has an uncalibrated confirmation gate. An observer whose entire experience is still-water reflection has an untrained disambiguation algorithm. Both will perform adequately when the medium is quiet. Both will fail when it is not.

The prediction: any skill that depends on through-medium source attribution degrades specifically and rapidly when the medium becomes active, if the practitioner's training history has not included sufficient medium-active exposure — regardless of how extensive their medium-absent training has been. This is not a general fluency prediction. It is a specific prediction about the component of the skill that is trained only by medium contact.

---

## What the Medium Destroys

Both domains confront information-theoretic limits.

Source-and-Medium states it directly: "What the water erases, the eye cannot restore." Some information about the tree's motion is permanently destroyed in transmission through the water surface. No processing sophistication recovers information that was not preserved.

Confirm-to-Fire makes the same point structurally through the digital anesthesia analogy: removing the haptic channel leaves the temporal structure of the combination intact while eliminating force modulation sensitivity. What the anesthesia removes — the angular signature, the subtle force profile that distinguishes square from glancing — cannot be reconstructed from timing alone.

Both domains are describing the same physical phenomenon in different substrates: the medium is a lossy channel. It transmits some properties of the source signal and destroys others. The information that is destroyed is permanently gone; no algorithm at the receiver can recover it.

Crucially, both domains observe that the information destroyed is systematically the high-frequency and fine-grained information — not the low-frequency structural information. Water low-pass filters the reflection, destroying high-frequency tree dynamics while transmitting low-frequency oscillation. Boxing gloves low-pass filter contact, destroying the highest-frequency shock components while transmitting the lower-frequency force envelope. In both cases, the medium's characteristic filtering function is a low-pass operation, and the information left recoverable is the slow, coarse, structural signal rather than the fast, fine, geometric signal.

The pattern: active biological media — surfaces, tissues, implements, interfacial layers — are low-pass filters on source dynamics. The confirmation architecture that must work through these filters is therefore always operating with impoverished high-frequency information. Expert performance in both domains is not about recovering what the filter removed. It is about maximizing extraction from what the filter preserved, and learning to read the medium's own high-frequency output (specular highlights; glove vibration signature) as a secondary channel for geometric information that the primary channel can no longer carry.

---

## Novel Predictions

These predictions arise from the structural identity established above. None can be derived from any single document. Each is falsifiable in a reasonably direct experimental design.

### P1 — Cross-Domain Transfer of Confirmation Sensitivity

If the confirmation architecture is domain-general, elite boxers should outperform matched non-boxers on visual motion source-attribution tasks under time pressure — not because of visual expertise, but because the neural machinery for fast predictive comparison generalizes across sensory modalities. Specifically: elite boxers should show faster and more reliable source/medium disambiguation in reflection tasks when decision windows are constrained to 100–200 ms, matching the temporal budget of combination punching. This is not a prediction about visual skill. It is a prediction about a shared computational substrate. The effect should not appear in tasks with generous decision windows, because those tasks engage the slow general-purpose inference path that the confirmation architecture bypasses.

### P2 — Spectral Expertise Is Measurable in Both Domains

Expert performance in both domains should reveal evidence of temporal bandpass filtering tuned to the source's characteristic frequency range. Elite boxers should show systematically reduced sensitivity to high-frequency glove noise while maintaining sensitivity to the lower-frequency force envelope characteristic of clean contact — measurable as a shift in temporal modulation sensitivity for haptic signals during impact. Expert observers of moving water reflections should show analogous temporal tuning — better discrimination at frequencies matching tree oscillation, relative degradation at water-surface frequencies. The psychometric functions in both domains should have the same shape, differing only in absolute frequency coordinates. This is a testable cross-domain equivalence claim about how expertise modifies the temporal filter, not just its accuracy.

### P3 — The Parallel Impairment Prediction

Conditions that impair haptic confirmation in boxing should have structural analogs that impair reflective disambiguation at matching relative signal degradation levels. Increasing glove thickness (more medium insertion between source signal and receptor) should produce force-modulation deficits in second-strike quality that parallel the motion-attribution accuracy deficits produced by increasing water turbulence. If the through-medium source attribution algorithm is the same in both cases, the functions relating medium-noise level to performance degradation should be structurally identical — same shape, different axis scales. This is a strong cross-domain structural claim and one of the most directly testable predictions in this synthesis.

### P4 — Expert Priors Are Medium-Calibrated, Not Source-Calibrated

The primary locus of expert advantage in both domains is not a more accurate model of the source (what a clean jab feels like; what a tree in wind looks like) but a more accurate model of the medium's transformation function (what the glove does to a clean jab; what the water surface does to coherent motion). This predicts that expert advantage should be larger when medium properties vary (different gloves, different water conditions) than when source properties vary (different opponents, different trees). Novices, whose priors are less medium-calibrated, should show relatively more advantage when source properties are held constant and relatively more degradation when medium properties vary. This is a specific interaction prediction about how expertise is stored, not just about how much of it there is.

### P5 — Variance Precedes Mean Degradation Under Noise

In both domains, increasing medium noise should increase trial-to-trial performance variance before reducing mean accuracy. A boxer with degraded haptic feedback still throws the combination at roughly the expected inter-punch interval (timing is centrally programmed and noise-resistant) but with higher variance in second-punch force and trajectory across trials. An observer with reduced coherence analysis still resolves the reflection correctly on average (the friction prior carries the default attribution) but with higher trial-to-trial inconsistency in response time and confidence. The variance signature should appear at lower noise levels than the mean-accuracy signature as medium noise is parametrically increased. This is diagnostic: it distinguishes centrally-programmed timing (robust to noise, affects mean) from peripherally-confirmed quality (noise-sensitive, affects variance). The same noise increase that first increases variance and later reduces mean accuracy is the same operation in both systems.

### P6 — The Double Jab and Snell's Window Share an Impairment Signature

Digital anesthesia of the lead hand impairs double jab performance more than 1-2 performance (Confirm-to-Fire Prediction 3). The structural analog: conditions that degrade lateral line sensitivity in fish should impair source-attribution performance through Snell's window more than source-attribution through the full visual field (in species that have the latter option). Both follow from the serial-constraint logic: when the pipeline is single and the confirmation channel is removed, performance collapses; when parallelism is available, redundancy protects performance. A further prediction: the functional impairment curve as a function of confirmation-channel degradation should be steeper for the constrained condition (double jab, Snell's window) than for the parallel condition (1-2, full visual field), in both domains, at matching relative signal-degradation levels.

### P7 — Fast-Bypass Channels Are Invariant-Feature Detectors

The StartReact reticulospinal pathway and the odonate horizontal-polarization channel are both evolutionary specializations that bypass the slow general-purpose confirmation architecture. The structural prediction: all fast-bypass channels in biological confirmation systems, across all sensory modalities, should be tuned to signal features that are (a) invariant or near-invariant under the medium's transformation, (b) highly diagnostic of the source state that downstream commitment depends on, and (c) available at a latency shorter than the full predictive comparison pathway. These three constraints are not arbitrary — they are the necessary conditions for a bypass to provide a fitness advantage over the full pathway. Mapping fast-channel architectures across motor and perceptual systems should reveal this invariant structure. Cases that fail any of the three constraints should show no evidence of subcortical bypass, regardless of task speed requirements.

### P8 — Confirmation Training Without Medium Contact Does Not Transfer

Expertise in through-medium source attribution should be specifically non-transferable from medium-absent training. Elite boxers trained exclusively in shadow boxing should show intact timing performance and degraded force-modulation sensitivity in contact conditions — the same dissociation produced by digital anesthesia in precision grip studies. Their timing would be expert; their confirmation gate would be novice. This is a different prediction from "more training produces better performance" — it is a prediction about which component of the skill is built by which training condition. The analogous prediction: observers with extensive visual experience of trees in still water, and negligible experience of trees reflected in moving water, should show intact source-motion perception and degraded source/medium disambiguation. These predictions can be tested with training protocols that independently vary the contact/medium component and the source-program component of training history.

---

## The Irrecoverable

Both investigations reach the same terminal point: there is information the medium destroys that no architecture recovers.

Source-and-Medium: "What the water erases, the eye cannot restore." The Wandering Image: "The wandering image wanders not only in space but in meaning — drifting from the cause that produced it into the medium that carried it."

Confirm-to-Fire: the timing of a combination is centrally programmed and survives medium noise. The fine-grained quality of each strike — the angular precision, the calibrated force — does not survive medium noise above a threshold. Remove the confirmation channel entirely and the boxer runs the program; they simply cannot read whether it worked.

What is destroyed in both cases has the same structure: it is the information that would have allowed the receiver to distinguish between "source executed correctly" and "source executed correctly but medium was unfavorable." Past that threshold, the receiver can act; it cannot know whether its action was warranted by evidence or by the absence of disconfirming evidence. This is not a failure of any particular algorithm. It is the inherent consequence of acting through a lossy channel. The nervous system — boxer's or observer's — does not overcome this limit. It works up to it, as efficiently as possible, and commits when the signal remaining is sufficient for the stakes at hand.

---

## Epistemic Status

The four documents occupy different positions on the established/constructed spectrum, and this synthesis adds a further layer of construction on top of them.

Confirm-to-Fire is explicit about this: the established literature is reviewed in Sections 2–9, the novel model is constructed in Section 10, and Section 13 draws the line between them with precision. The eight predictions have not been tested in a boxing context.

The Wandering Image and Source-and-Medium draw primarily on established perceptual ecology, optics, and comparative vision science. Their empirical claims are well-grounded; their philosophical extrapolations are clearly framed as such.

The Haptic Moment attributes specific findings to named researchers at specific publication venues. Several of these citations appear to postdate the established literature corpus used in Confirm-to-Fire and should be treated with appropriate caution pending independent verification.

This synthesis adds: the structural identity claim between the Confirm-to-Fire architecture and the reflective disambiguation algorithm; the frequency split framework; the generalization of the second channel; the equivalence of the serial constraint cases; the shadow boxing/still water equivalence; the characterization of fast-bypass channels; and all eight novel predictions. None of these follow from any single document. All require the cross-domain comparison this synthesis performs.

The risk is that structural similarity, however precise, is not mechanism identity. Whether the same neural substrates support haptic confirmation gating and reflective disambiguation is an empirical question. The synthesis earns its place only if the predictions survive contact with data — which is, of course, the only way any synthesis earns its place.

---

## Open Questions

1. Is the neural substrate for the predictive comparator the same across haptic and visual confirmation? The cerebellar prediction-error computation has been proposed for both, but the domains have not been compared within a single experimental design.

2. Does the frequency split hold quantitatively? Is the critical spectral boundary between source-dominated and medium-dominated signal dynamics predictable from the medium's physical properties — glove stiffness, water viscosity — in both cases, and does it scale in the same way?

3. Are there failure modes specific to one domain that have no analog in the other? Asymmetries here would constrain the structural identity claim and isolate domain-specific components of the architecture from the shared general-purpose substrate.

4. What is the developmental trajectory of through-medium source attribution across both domains? Do infants develop haptic and visual confirmation sensitivity at the same rate and through the same critical-period mechanism?

5. Does the framework generalize beyond the two domains studied here — to echolocation through cluttered environments, proprioception through fatigue-altered muscle mechanics, auditory source parsing through reverberant rooms? If so, the through-medium source attribution problem is not a domain-specific phenomenon but a fundamental constraint on all sensorimotor inference, and the architecture described here is a general solution rather than two convergent cases.

6. Is there an evolutionary account of how the full confirmation architecture and the fast-bypass architecture co-evolved? The bypass is only useful given a pre-loaded plan. The pre-loading strategy is only adaptive given a bypass channel that can release it faster than full deliberation allows. This mutual dependency suggests the two components could not have evolved independently. What does this imply about the evolutionary sequence?

---

## Source Documents

The analysis in this synthesis draws only on the literature assembled across the four constituent documents; it adds no new primary citations.

Confirm-to-Fire references: Blakemore et al. (1998); Harris et al. (2022); Johansson & Westling (1984, 1988); Lashley (1951); Limballe et al. (2024); Miall & Wolpert (1996); Ripoll et al. (1995); Schmidt (1975); Valls-Solé et al. (1999); von Holst & Mittelstaedt (1950); Welniarz et al. (2021); Wolpert, Miall & Kawato (1998).

The Wandering Image and Source-and-Medium: Gibson's ecological perception tradition; Bayesian and causal inference frameworks in behavioral and computational neuroscience; comparative visual ecology literature on organisms adapted to the air-water interface.

---

*ERI Labs — Jersey City, New Jersey*
*github.com/ericrenone*
