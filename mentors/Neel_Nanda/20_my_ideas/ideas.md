\
# My Research Ideas for Neel Nanda’s Agenda

This file is for **brainstormed ideas** tailored specifically to Neel’s current directions.

---

## Idea 1: CoT Faithfulness in a Small Thinking Model

**Direction**: Understanding thinking models; testing assumptions about CoT faithfulness.[web:66][web:90]

**Problem**  
We don’t know whether a reasoning model’s chain‑of‑thought is a faithful description of its internal computation or a post‑hoc story. This matters for monitoring: if we trust CoT but it’s unfaithful, safety evaluations can be badly misled.

**Hypothesis**  
In a small distilled reasoning model (e.g. r1‑distilled Qwen 1.5B), there exist identifiable circuits whose activity correlates with specific reasoning steps, and these are only partially aligned with the surface CoT tokens.

**Method (sketch)**  
- Choose a small reasoning‑style model with available weights.  
- Use TransformerLens to:
  - Identify layers/heads strongly correlated with intermediate reasoning steps (via task design).
  - Perform activation patching: patch internal activations between different prompts with identical CoT but different answers, and vice versa.
- Train lightweight linear probes on internal activations to predict hidden “latent reasoning states” defined by controlled synthetic tasks.
- Measure:
  - When CoT tokens change but internal “reasoning state” does not.
  - When internal state changes but CoT tokens remain similar.

**Expected Results (if true)**  
- Partial decoupling between internal reasoning and CoT text.
- Specific heads/features that track reasoning steps better than CoT tokens do.

**Expected Results (if false)**  
- Strong alignment between CoT content and internal reasoning, with little evidence of decoupling.

**Simplest 1‑Week Version**  
- Synthetic task (e.g. structured arithmetic word problems).
- One small model.
- Basic patching + probes, focusing on a single layer.

---

## Idea 2: Testing Feature Absorption in SAEs on Gemma‑Scale Models

**Direction**: SAEs fundamental issues; testing assumptions.[web:63][web:91][web:92]

**Problem**  
Neel worries that **feature absorption** makes SAE latents hard to trust as clean “concept neurons”. There isn’t yet a clean empirical characterisation of when and how this matters.

**Hypothesis**  
Feature absorption tends to occur systematically in certain regions of the representation space (e.g. high‑magnitude features) and can be reduced by targeted architectural changes or regularisation.

**Method (sketch)**  
- Start from existing SAEs trained on Gemma 2 representations (as in Gemma Scope and related work).[web:91][web:92]  
- Develop metrics for feature absorption:
  - Overlap between latents when probing known features.
  - “Purity” of latents when applied to synthetic concept probes.
- Run controlled experiments with:
  - Different sparsity penalties.
  - Gated vs. standard SAEs.
  - Different dimensions and bottleneck sizes.
- Compare to simpler baselines (linear probes).

**Expected Results**  
- Quantitative relationship between hyperparameters and absorption metrics.
- Evidence that some SAE variants reduce absorption without catastrophic loss of reconstruction quality.

**Simplest 1‑Week Version**  
- Use a smaller open model with existing SAE checkpoints.
- Implement 1–2 metrics and run a small hyperparameter sweep.

---

## Idea 3: Model Diffing Between Base and RLHF‑Tuned Refusal Behaviour

**Direction**: Model diffing; safety‑relevant behaviour (refusal direction).[web:66][web:91]

**Problem**  
We know RLHF changes models’ behaviour, but don’t fully understand what internal directions are added to implement refusals or helpfulness.

**Hypothesis**  
The difference between a base model and an RLHF‑tuned model contains a small number of principal directions that strongly mediate refusal behaviour, similar to the “single refusal direction” observed in Neel’s work.[web:91]

**Method (sketch)**  
- Take a base model and its RLHF‑tuned version (e.g. LLaMA‑style pair).
- Use TransformerLens to:
  - Compute layer‑wise differences in activations for matched prompts.
  - Perform PCA or CCA on the diff to identify dominant directions.
- Test:
  - Whether projecting onto these directions correlates with refusal vs. non‑refusal.
  - Whether patching/removing these directions modulates refusal behaviour.

**Expected Results**  
- A small number of directions explaining a large fraction of refusal variance.
- Similar behaviour to the single refusal direction result.

**Simplest 1‑Week Version**  
- Use a small base/RLHF pair.
- Focus only on one middle layer.

---

## Idea 4: Using Interpretability to Beat a Black‑Box Jailbreak Detector

**Direction**: Being useful; interpretability vs. baselines.[web:63][web:66]

**Problem**  
Black‑box jailbreak detectors can be brittle and miscalibrated. Can interpretability‑based detectors do better?

**Hypothesis**  
Feature‑ or circuit‑based monitors trained on internal activations can detect jailbreak attempts more robustly than a black‑box classifier trained on prompts/outputs alone.

**Method (sketch)**  
- Choose a small‑to‑medium model with known jailbreak attacks.
- Collect:
  - Safe prompts.
  - Harmful/jailbreak prompts.
- Train:
  - Baseline: classifier on prompt/output text.
  - Interp‑based: classifier on selected internal features (using SAEs or linear probes).
- Evaluate robustness:
  - Under distribution shift (new jailbreak styles).
  - Under adversarial attempts targeted to fool the text‑based detector.

**Expected Results**  
- Interp‑based detector yields higher robustness / calibration under shift.
- Identifiable features correlate with harmful intent even when surface text is disguised.

**Simplest 1‑Week Version**  
- Small model; a handful of known jailbreak prompts.
- Simple linear probes vs. logistic regression on text embeddings.

---

## Idea 5: Testing Fundamental Assumptions About Linearity of Features

**Direction**: Testing assumptions; theory‑lite but rigorous experiments.[web:63][web:95]

**Problem**  
Many mech‑interp techniques assume that features are approximately linear and can be added/removed without strong interactions. This assumption is under‑tested.

**Hypothesis**  
In specific controlled settings (e.g. synthetic tasks, interpretable internal representations), linear approximations are valid in restricted subspaces but fail in others.

**Method (sketch)**  
- Use a model trained on a synthetic task with known ground‑truth factors (e.g. modular arithmetic, Othello board states).
- Construct linear probes and intervention directions for known features.
- Systematically test:
  - Linearity: do features combine as expected?
  - Local vs. global behaviour: where does superposition break linear reasoning?
- Compare outcomes with SAE‑based decomposition.

**Expected Results**  
- Clear maps of where linear approximations work vs. fail.
- Empirical constraints for when linear modelling of features is appropriate.

**Simplest 1‑Week Version**  
- Use a tiny toy model and 1–2 ground‑truth features.
- Basic linear probing and patching experiments.

---

*(Add more ideas as you brainstorm. Keep everything tied to his six directions and current “pragmatic” focus.)*
