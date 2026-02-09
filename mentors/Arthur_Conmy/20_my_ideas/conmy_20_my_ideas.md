# My Research Ideas for Arthur Conmy's Stream

All ideas aligned with his three areas: (1) reasoning model interpretability, (2) evaluating/benchmarking interp tools, (3) eliciting secret knowledge / model organisms.

---

## Idea 1: Extending Thought Anchors to Safety-Critical Reasoning

**Area**: Reasoning model interpretability (builds directly on his Thought Anchors paper).

**Problem**
Thought Anchors showed that certain sentences disproportionately influence reasoning traces. But the paper focused on mathematical reasoning. Do thought anchors also appear in safety-critical reasoning (e.g., models reasoning about whether to comply with harmful requests)?

**Hypothesis**: In safety-relevant reasoning traces (e.g., when a model deliberates about refusal), thought anchors exist that determine whether the model ultimately refuses or complies. These anchors are qualitatively different from math-reasoning anchors.

**Method**:
1. Collect reasoning traces from a thinking model on safety-relevant prompts (harmful requests, ambiguous cases).
2. Apply the Thought Anchor methodology: sentence-level counterfactual importance estimation.
3. Classify anchor types (planning, uncertainty management, ethical reasoning, etc.).
4. Compare to math-reasoning anchors: are safety anchors in different layers? Different attention patterns?
5. Test: can manipulating safety-relevant thought anchors flip the model's decision (refuse vs. comply)?

**Expected results**: Safety-relevant thought anchors exist, involve different types of reasoning (ethical rather than mathematical), and can be manipulated to influence refusal behaviour.

**Simplest 1-week version**: One thinking model, 50 safety-relevant prompts, apply existing Thought Anchor code, compare anchor types.

---

## Idea 2: Benchmarking Interp Tools on a Secret Elicitation Leaderboard

**Area**: Evaluating interp tools (builds on the Eliciting Secret Knowledge paper).

**Problem**
The secret elicitation paper tested a few techniques (prefill attacks, logit lens, SAEs). But the space of possible elicitation methods is much larger. Can we create a systematic benchmark that evaluates any new interpretability tool on its ability to elicit hidden knowledge?

**Hypothesis**: A standardised benchmark with multiple secret-hiding mechanisms and difficulty levels can reveal which classes of interp techniques are best for which types of hidden knowledge.

**Method**:
1. Start from the released model organisms and code from arXiv:2510.01070.
2. Design a leaderboard with:
   - Multiple model sizes (small, medium)
   - Multiple secret types (factual knowledge, preferences, goals, deceptive intent)
   - Multiple hiding mechanisms (trained denial, misdirection, encoding in activations)
3. Implement additional elicitation techniques beyond those in the original paper:
   - Activation patching
   - ACDC-style circuit discovery
   - Contrast-consistent search (CCS)
   - Representation engineering probes
4. Score each technique by: detection rate, false positive rate, compute cost.

**Expected results**: A ranked comparison of interp techniques for secret elicitation, revealing which approach works best for each secret type.

**Simplest 1-week version**: Take the released models, add 2 new elicitation techniques (e.g., CCS, activation patching), and compare to the published baselines.

---

## Idea 3: Evaluating SAE Reliability via Causal Interventions

**Area**: Evaluating interp tools; SAE benchmarking.

**Problem**
Most SAE evaluation focuses on reconstruction fidelity and sparsity. But the safety-relevant question is: do SAE features correspond to causally important model computations? Arthur's work on SAE benchmarking and dataset dependence suggests they may not.

**Hypothesis**: SAE features that score well on standard metrics (reconstruction, sparsity, interpretability) do not necessarily correspond to causally important features for specific downstream behaviours.

**Method**:
1. Train SAEs on a model with known safety-relevant behaviours (e.g., refusal).
2. Identify SAE features that seem to correspond to refusal (activation on refusal prompts).
3. Test causal importance: does ablating these features actually change refusal behaviour?
4. Compare to direct probing / activation patching (non-SAE baselines).
5. Vary: SAE architecture (standard, gated, JumpReLU), dataset, model.

**Expected results**: Significant gap between "features that look safety-relevant" and "features that are causally safety-relevant." Non-SAE methods may outperform SAEs for causal intervention.

**Simplest 1-week version**: One model, one behaviour (refusal), one SAE architecture, compare SAE feature ablation to linear probe direction ablation.

---

## Idea 4: Automated Circuit Discovery for Reasoning Models

**Area**: Reasoning model interpretability + evaluating interp tools.

**Problem**
ACDC was designed for single-forward-pass tasks. Reasoning models compute over many tokens. Can ACDC-style automated circuit discovery be adapted for multi-step reasoning?

**Hypothesis**: A modified ACDC algorithm that operates at the sentence level (inspired by Thought Anchors) can discover circuits spanning multiple reasoning steps.

**Method**:
1. Define a "multi-step circuit" as a set of edges across reasoning steps that are necessary for the final answer.
2. Modify ACDC:
   - Instead of patching at the token level, patch at the sentence level.
   - Use attribution patching (EAP) for efficiency.
3. Apply to reasoning tasks with known structure (e.g., multi-step arithmetic).
4. Evaluate: does the discovered circuit match the known reasoning structure?

**Expected results**: A working "reasoning ACDC" that discovers meaningful multi-step circuits, validated against known task structure.

**Simplest 1-week version**: Small thinking model, one structured task, sentence-level attribution patching only (no full ACDC loop).

---

## Idea 5: Do Probes Transfer Across Deployment Contexts?

**Area**: Evaluating interp tools; directly relevant to Arthur's work adding probes to Gemini.

**Problem**
Arthur helped add probes to Gemini deployments. But do probes trained in one context (e.g., English text, benign queries) remain reliable in different deployment contexts (multilingual, adversarial, domain-shifted)?

**Hypothesis**: Probes trained for safety monitoring degrade significantly under distribution shift, and the degradation pattern differs by probe type (linear vs. nonlinear) and target behaviour.

**Method**:
1. Train probes on safety-relevant features (e.g., harmful intent, deception) on a standard distribution.
2. Test on shifted distributions: different languages, different domains, adversarial inputs.
3. Measure: accuracy, calibration, false positive/negative rates.
4. Compare: linear probes vs. nonlinear probes vs. SAE-based features.
5. Develop a "probe robustness score" metric.

**Expected results**: Quantified degradation curves for different probe types under shift. Recommendations for which probes are most robust for deployment.

**Simplest 1-week version**: One model, one probe target (harmful intent), three distribution shifts (language, domain, adversarial).
