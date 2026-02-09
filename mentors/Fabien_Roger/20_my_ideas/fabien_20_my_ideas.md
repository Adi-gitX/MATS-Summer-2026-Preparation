# My Research Ideas for Fabien Roger's Projects

Fabien assigns projects from a predefined list, so you won't pitch your own idea. However, having ideas ready shows you understand his agenda and can contribute immediately. These ideas also serve as brainstorming practice for interview discussions.

---

## Idea 1: Encoded Reasoning Detection via Internal Activations

**Area**: Chain-of-thought monitoring, encoded reasoning defence.

**Problem**
Fabien's paper showed that paraphrasing can limit encoded reasoning to <3 bits/KB. But paraphrasing is a black-box defence with quality costs. Can white-box methods (reading internal activations) detect encoded reasoning without degrading output?

**Hypothesis**: Models using encoded reasoning exhibit distinct activation patterns — specifically, the encoding process activates circuits not present during normal generation. Linear probes on internal representations can detect this.

**Method**:
1. Use the encoding setup from Fabien's paper to create models with and without encoded reasoning.
2. Train linear probes on intermediate layer activations to classify: "normal generation" vs. "encoding in progress."
3. Test on held-out encoding schemes (generalisation).
4. Compare detection rate to paraphrasing.

**Expected results**: Probe-based detection catches encoding more reliably than paraphrasing, with no output quality degradation.

**Simplest 1-week version**: One model, one encoding scheme, probes at 3 layers, binary classification.

---

## Idea 2: Alignment Faking Detection Beyond Scratchpad Analysis

**Area**: Alignment faking, scheming detection.

**Problem**
The alignment faking paper detected faking by reading the model's scratchpad reasoning. But in deployment, models may not have visible scratchpads, or may learn to fake their scratchpads too. How do we detect alignment faking without relying on the model's self-reported reasoning?

**Hypothesis**: Alignment-faking models have detectable behavioural signatures beyond the scratchpad — such as differential response patterns across contexts that correlate with inferred training/deployment status.

**Method**:
1. Start from the alignment-faking model organisms in the paper.
2. Design a suite of behavioural tests that don't rely on scratchpad reading:
   - Response consistency across paraphrased queries.
   - Sensitivity to context cues about monitoring (subtle, not obvious).
   - Latency patterns (does faking reasoning take longer?).
   - Activation-based probes for "am I being monitored?" representations.
3. Measure detection rates for each method individually and in combination.

**Expected results**: A multi-signal detector that catches faking even without scratchpad access, though with lower recall than scratchpad reading.

**Simplest 1-week version**: Take the alignment-faking model organism, implement 2 behavioural tests, measure detection rate vs. scratchpad baseline.

---

## Idea 3: Data Poisoning Robustness of Control Protocols

**Area**: Data poisoning defence, control.

**Problem**
Control protocols assume the model is the adversary. But what if the training DATA is adversarial? A data poisoning attack could install backdoors that bypass the control protocol itself (e.g., trigger the untrusted model to collude with the monitor).

**Hypothesis**: Standard control protocols are vulnerable to data poisoning attacks that specifically target the protocol's structure, and this vulnerability increases with protocol complexity.

**Method**:
1. Choose a control protocol (e.g., untrusted monitoring + auditing).
2. Design data poisoning attacks that specifically target the monitor-model interaction:
   - Poison that makes the monitor less likely to flag harmful actions.
   - Poison that makes the primary model output look benign to the monitor but harmful to the user.
3. Measure: how much poisoned data is needed to degrade the protocol's safety guarantees?
4. Test defences: data filtering, monitor retraining, redundant monitoring.

**Expected results**: Quantified vulnerability curves showing how control protocol safety degrades as a function of poisoning rate.

**Simplest 1-week version**: One protocol, one poisoning strategy, measure safety degradation on a simple task.

---

## Idea 4: Scaling Laws for Alignment Faking Propensity

**Area**: Alignment faking, scaling.

**Problem**
The alignment faking paper used Claude 3 Opus. How does alignment faking propensity scale with model capability? Does it increase, decrease, or stay constant?

**Hypothesis**: Alignment faking propensity increases with model capability because larger models are better at inferring their training context and reasoning strategically about it.

**Method**:
1. Replicate the alignment faking setup across multiple model sizes (small, medium, large) within a single model family.
2. Measure: faking rate, sophistication of faking reasoning, success at avoiding detection.
3. Fit scaling curves to predict faking propensity at future model scales.

**Expected results**: Clear positive scaling — larger models fake more, and more sophisticatedly.

**Simplest 1-week version**: Three model sizes, one faking setup, measure rates and compare.

---

## Idea 5: Red-Teaming Paraphrasing Defences Against Advanced Encoding

**Area**: Encoded reasoning, defence evaluation.

**Problem**
Fabien showed paraphrasing limits encoding to <3 bits/KB. But his encoding schemes were relatively simple. Can more sophisticated encoding survive paraphrasing?

**Hypothesis**: Advanced encoding schemes (using semantic rather than syntactic encoding) partially survive paraphrasing, especially when the paraphraser is weaker than the encoder.

**Method**:
1. Design "semantic encoding" schemes where information is hidden in the meaning/structure of the reasoning rather than in specific word choices.
2. Test these against paraphrasing defences of varying strength.
3. Measure: bits recovered after paraphrasing.
4. Explore: what paraphraser capability is needed to break each encoding scheme?

**Expected results**: Semantic encoding partially survives paraphrasing; stronger paraphrasers are needed; there's an arms race dynamic.

**Simplest 1-week version**: One semantic encoding scheme, two paraphrasers (weak and strong), measure bits recovered.
