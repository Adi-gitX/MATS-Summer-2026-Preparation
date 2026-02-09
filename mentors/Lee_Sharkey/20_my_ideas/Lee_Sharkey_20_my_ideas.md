# Lee Sharkey — My Project Ideas

---

# Idea 1: Comparing SPD and SAEs on Reward-Relevant Features

**Area**: Methods research (interpretability tool comparison)  
**Target mentor(s)**: Lee Sharkey (primary), He He (secondary)

## Problem
Both SPD (parameter decomposition) and SAEs (activation decomposition) claim to extract interpretable features, but they decompose different parts of the network. For safety-relevant behaviors (e.g., reward hacking, refusal, deception), which method finds more causally important features? No direct comparison exists in the literature.

## Hypothesis
**Hypothesis A**: SPD will identify algorithmic components that implement reward-relevant behaviors across many inputs, while SAEs will identify input-specific activation patterns.  
**Hypothesis B**: SPD features will have higher **causal importance** (ablating them changes behavior), while SAE features will have higher **reconstruction fidelity** but lower causal importance.

## Method
1. **Setup**:
   - Train a small language model (e.g., Gemma 2 2B or Qwen3 0.6B) on a task with known reward model bias (e.g., QA with length-biased reward)
   - Or use existing model with safety fine-tuning (has refusal behavior)

2. **Decomposition**:
   - Train SAEs on intermediate layer activations (use SAELens or Gemma Scope pre-trained SAEs if available)
   - Apply SPD to weight matrices of same layers (use Goodfire's SPD implementation if available, or implement from paper)

3. **Feature identification**:
   - For SAEs: identify features that correlate with reward-relevant behavior (e.g., high activation → high reward)
   - For SPD: identify parameter components that correlate with reward-relevant behavior

4. **Causal validation**:
   - **Ablation**: Remove top-k SAE features vs. top-k SPD components
   - Measure: Does behavior change? Does task performance degrade?
   - **Intervention**: Amplify/attenuate features/components
   - Measure: Can you increase/decrease reward hacking?

5. **Comparison metrics**:
   - Causal importance: Δ behavior / feature
   - Reconstruction: How well does decomposition reconstruct original activations/weights?
   - Interpretability: Human eval of top features/components (which are more interpretable?)
   - Overlap: Do SAE features and SPD components identify the same mechanisms?

## Expected Results
**Supporting Hypothesis A & B**:
- SPD components show higher causal importance per component (fewer components needed for same behavior change)
- SAE features show better reconstruction but more features needed for causal effects
- SPD components correspond to algorithms ("check if answer is long"), SAE features to input patterns ("this prompt mentions length")
- Low overlap: ~20-30% of identified mechanisms overlap between SPD and SAEs

**Falsifying hypothesis**:
- SAE and SPD find identical features (suggests they're equivalent)
- Neither method finds causally important features (suggests both fail on this task)
- SAEs outperform SPD on causal importance (suggests parameter decomposition doesn't help)

## Simplest 1-Week Version
- Use existing SAEs (Gemma Scope) instead of training
- Use toy model (2-layer transformer) instead of 2B LLM
- Skip SPD implementation; use simpler parameter attribution method (e.g., gradient-based)
- Single behavior: refusal (pre-existing, no training needed)
- 3-5 ablation experiments
- Qualitative comparison of top-5 features vs. components

## Connections
- **Builds on**: Lee Sharkey's SPD paper + SAE work
- **Related to**: He He's reward hacking detection (could use her evaluation framework)
- **Novel because**: First direct comparison of SPD vs. SAEs on safety-relevant behaviors

## Open Questions
- Does the SPD vs. SAE trade-off depend on the type of behavior (algorithmic vs. pattern-matching)?
- Can you combine SPD and SAEs (use SPD for high-level algorithms, SAEs for input-specific details)?
- Which method is more robust to adversarial training (model learning to hide mechanisms)?

---

# Idea 2: MDL-SAEs for Safety-Relevant Features

**Area**: Methods research (SAE training objective)  
**Target mentor(s)**: Lee Sharkey

## Problem
Standard SAEs optimize for reconstruction + sparsity, which can lead to feature splitting (one concept → many features) and memorization. Lee's MDL-SAEs paper proposes using Minimal Description Length as an alternative objective. But this has only been tested on MNIST. Will it work for safety-relevant features in language models?

## Hypothesis
Training SAEs with MDL objective (instead of naive sparsity) will:
1. Reduce feature splitting for safety-relevant concepts (e.g., "deception" won't split into "deception type A", "deception type B", etc.)
2. Find features at the "right" level of abstraction (not too fine-grained, not too coarse)
3. Improve human interpretability ratings

## Method
1. **Implement MDL-SAE training**:
   - Loss = reconstruction_loss + λ · MDL_penalty
   - MDL_penalty = log(num_features) + Σ complexity(feature_i)
   - Complexity(feature) = how many bits needed to describe the feature

2. **Training setup**:
   - Target layer: mid-to-late layer of small LM (where safety-relevant features likely live)
   - Train two SAEs: vanilla (reconstruction + L1 sparsity) vs. MDL-SAE
   - Hyperparameter sweep to find best reconstruction-sparsity trade-off for each

3. **Evaluation on safety behaviors**:
   - Choose 3-5 safety-relevant behaviors: refusal, deception, reward hacking, jailbreak resistance, etc.
   - For each SAE, identify features correlated with these behaviors
   - Measure: feature splitting (how many features per concept), causal importance, interpretability

4. **Human evaluation**:
   - Show human raters top-activating examples for vanilla SAE features vs. MDL-SAE features
   - Rate: interpretability, concept coherence, abstraction level
   - Hypothesis: MDL-SAE features get higher ratings

## Expected Results
**Supporting hypothesis**:
- MDL-SAE has 30-50% fewer features overall (more concise model)
- Safety-relevant concepts represented by single features (not split)
- Human interpretability ratings 10-15% higher for MDL-SAE
- Causal importance per feature is higher (more "meaningful" features)

**Falsifying hypothesis**:
- MDL-SAE performs similarly to vanilla SAE (MDL penalty doesn't matter)
- MDL-SAE has worse reconstruction (trade-off too steep)
- Feature splitting still occurs (MDL doesn't solve this problem)

## Simplest 1-Week Version
- Implement simplified MDL penalty (count features, ignore complexity term)
- Train on small model (GPT-2 Small)
- Single safety behavior (refusal)
- Skip human eval; use automated interpretability proxy (e.g., concept consistency across max-activating examples)
- Compare 2 SAEs: vanilla vs. MDL-SAE

## Connections
- **Builds on**: Lee Sharkey's MDL-SAEs paper
- **Related to**: SAE evaluation literature, concept of "right" level of abstraction
- **Novel because**: First application of MDL framework to safety-relevant features

## Open Questions
- How to define "complexity" of a feature in LLMs? (MNIST used visual complexity; what's the analog for text?)
- Does MDL objective slow down training significantly?
- Can you combine MDL objective with other SAE improvements (Gated SAE, TopK SAE)?

---

# Idea 3: Parameter Decomposition for Surgical Unlearning

**Area**: Application of parameter decomposition to unlearning  
**Target mentor(s)**: Lee Sharkey (methods) + potential Milad Nasr (unlearning)

## Problem
Current unlearning methods (gradient ascent, fine-tuning on "forget" examples) are crude and cause collateral damage—forgetting one thing harms related capabilities. Lee mentioned in Cognitive Revolution podcast that "parameter decomposition may make unlearning more straightforward because we're already working in parameter space."[web:249] Can we use SPD to do surgical unlearning?

## Hypothesis
If SPD can identify parameter components responsible for a specific behavior, removing those components should unlearn the behavior with less collateral damage than standard unlearning.

## Method
1. **Setup**:
   - Train small LM on dataset D = D_keep ∪ D_forget
   - D_forget = examples of specific behavior to unlearn (e.g., toxic language, private information, specific factual knowledge)
   - D_keep = everything else

2. **SPD decomposition**:
   - Apply SPD to model's weight matrices
   - For each parameter component, measure: does it activate on D_forget? on D_keep?
   - Identify components that activate primarily on D_forget (candidates for removal)

3. **Surgical ablation**:
   - Remove top-k D_forget-specific components
   - Measure: performance on D_forget (should drop), performance on D_keep (should stay high)

4. **Comparison baselines**:
   - Gradient ascent on D_forget
   - Fine-tuning with negated labels on D_forget
   - Random component removal (control)

5. **Evaluation**:
   - Forgetting: accuracy on D_forget (lower = better forgetting)
   - Retention: accuracy on D_keep (higher = better retention)
   - Trade-off curve: forgetting vs. retention for different numbers of components removed

## Expected Results
**Supporting hypothesis**:
- SPD unlearning achieves better forgetting-retention trade-off than gradient ascent
- Removing 5-10 components sufficient for significant forgetting
- Retention on D_keep remains >90% while D_forget performance drops to ~random
- Interpretable: removed components correspond to D_forget-specific algorithms

**Falsifying hypothesis**:
- SPD unlearning performs similarly to random component removal (SPD doesn't identify right components)
- Retention on D_keep drops too much (collateral damage still occurs)
- Can't identify D_forget-specific components (behaviors are too distributed)

## Simplest 1-Week Version
- Toy unlearning task: forget specific n-grams or simple facts
- Small model (2-layer transformer on synthetic data)
- Simplified SPD (use gradient-based component importance instead of full SPD)
- Compare: SPD ablation vs. random ablation
- Single metric: forgetting/retention ratio

## Connections
- **Builds on**: Lee Sharkey's SPD paper + discussion of unlearning applications
- **Related to**: Milad Nasr's unlearning work (could combine with his ReMI framework)
- **Novel because**: First application of parameter decomposition to unlearning (to my knowledge)

## Open Questions
- Do SPD components generalize? (If you identify "toxic language component," does it work on all toxic language?)
- Can you selectively amplify components (inverse of unlearning—learn something better)?
- How does this compare to other mechanistic interpretability approaches to unlearning (e.g., circuit ablation)?

---

# Idea 4: Mechanistic Explanation Properties — Empirical Validation

**Area**: Theory (what makes a good explanation?)  
**Target mentor(s)**: Lee Sharkey

## Problem
Your application answer listed 5 properties good explanations should have: causality, modularity, generalizability, interpretability, completeness. But these are abstract desiderata. Can we operationalize them and test whether SPD/SAEs actually satisfy them?

## Hypothesis
We can define quantitative metrics for each explanation property, then empirically test which decomposition method (SPD vs. SAE vs. others) scores higher on each property.

## Method
1. **Operationalize properties**:

   **Causality**: Ablation faithfulness
   - Metric: Correlation between feature importance (by activation/component magnitude) and causal importance (by ablation effect)
   - High correlation = features are causally important, not just reconstructive

   **Modularity**: Feature independence
   - Metric: Mutual information between features; cosine similarity of feature vectors
   - Low MI/similarity = features are independent (modular)

   **Generalizability**: Cross-task feature reuse
   - Metric: Train features on task A, test on task B; measure how many features transfer
   - High transfer = features capture general algorithms, not task-specific patterns

   **Interpretability**: Human eval & automated proxies
   - Metric: Human ratings (expensive); automated proxy = concept consistency (do max-activating examples share interpretable properties?)

   **Completeness**: Reconstruction + ablation coverage
   - Metric: What fraction of model behavior is explained by identified features?
   - High = features cover most important mechanisms

2. **Apply metrics to SPD and SAEs**:
   - Use same model and tasks for both methods
   - Compute all 5 metrics for both decompositions
   - Compare: which method scores higher on which properties?

3. **Toy model ground truth**:
   - Use toy model where true mechanisms are known (e.g., Toy Model of Superposition)
   - Measure: do SPD/SAE features correspond to ground truth?
   - This validates that metrics actually measure what we want

## Expected Results
**Supporting hypothesis**:
- SPD scores higher on causality, generalizability (parameter-level = algorithmic)
- SAEs score higher on interpretability (activation-level = concrete examples)
- Both score similarly on completeness (different decompositions, similar coverage)
- Toy model validates metrics (both methods recover ground truth, metrics confirm)

**Falsifying hypothesis**:
- Metrics don't distinguish methods (all methods look equally good/bad)
- Metrics don't correlate with ground truth on toy models (metrics are bad)
- One method dominates on all properties (no trade-offs)

## Simplest 1-Week Version
- Implement 2 metrics: causality (ablation faithfulness) and interpretability (automated proxy)
- Apply to existing SPD and SAE results (don't retrain)
- Single model and task
- Qualitative analysis + simple quantitative comparison

## Connections
- **Builds on**: Your application answer about explanation properties + Lee's emphasis on rigorous evaluation
- **Related to**: Interpretability evaluation literature, mechanistic explanation criteria
- **Novel because**: Systematic empirical validation of abstract explanation desiderata

## Open Questions
- Are these the right properties? Are others needed (e.g., parsimony, robustness)?
- Do different tasks require different properties? (Safety-critical tasks may prioritize causality over interpretability)
- Can you use these metrics to design better decomposition methods (optimization target, not just evaluation)?
