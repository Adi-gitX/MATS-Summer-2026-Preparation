# Lee Sharkey — Research Notes & Paper One-Pagers

---

## Paper 1: Stochastic Parameter Decomposition (SPD)

**Authors**: Lee Sharkey, Dan Braun, Beren Millidge  
**Venue/Year**: arXiv 2025 (June)  
**Link**: https://arxiv.org/abs/2506.20790  
**Blog post**: https://www.goodfire.ai/research/stochastic-param-decomp

### Problem
Mechanistic interpretability needs to decompose neural networks into interpretable components. Current methods (SAEs) decompose **activations**, but this only shows "runtime variables," not the underlying computation. We need to decompose **parameters** (the "source code"). Prior parameter decomposition (APD) was too brittle and computationally expensive to scale beyond toy models.

### Method
SPD decomposes weight matrices into **rank-one subcomponents** (W = sum of u_i ⊗ v_i). Core idea: if a component isn't causally necessary, you should be able to remove it without changing outputs.

**Algorithm**:
1. Decompose weights: W = Σ mask_i(x) · (u_i ⊗ v_i)
2. Train causal importance function: mask_i(x) ∈ [0,1] predicts how much component i matters for input x
3. During training, SPD learns to mask out unimportant components while preserving model behavior
4. Loss combines reconstruction loss + sparsity penalty on masks

Think of it as: "Learn a super-granular Mixture-of-Experts where each expert is as atomic as possible in function."

**Key technical details**:
- Uses **stochastic masking** during training (sample from learned importance distribution)
- More robust to hyperparameters than APD (which required careful tuning)
- Handles multi-layer mechanisms (APD struggled with this)

### Key Results
Tested on toy models where ground truth mechanisms are known:

1. **Toy Model of Superposition**: SPD correctly identified each feature direction without parameter shrinkage (APD suffered from this)
2. **Identity matrix challenge**: When identity matrices were added (deliberate hard case), SPD found exactly the expected components
3. **Three-layer networks**: SPD successfully decomposed mechanisms spanning multiple layers (APD failed)
4. **Hyperparameter robustness**: SPD worked across wider range of hyperparameters than APD

### Limitations
- Still exhibits some hyperparameter sensitivity (better than APD, but not hyperparameter-free)
- Tested only on toy models; real-world scaling is unknown
- Computational cost not reported (likely high for large models)
- Interpretation step (what do the components mean?) is separate—SPD only does decomposition

### Connection to Your Prep
- **Which mentor**: Lee Sharkey (core paper for his stream)
- **Research area**: Methods for mechanistic interpretability
- **What you should know**: Why parameter decomposition might be better than SAEs for certain tasks (functions that span many input directions, unlearning applications)
- **Next reading**: APD paper (predecessor), MDL-SAEs (complementary theoretical view)

### Follow-Up Ideas
- Compare SPD vs. SAEs on the same model: which finds more causally important features?
- Apply SPD to safety-relevant behaviors (e.g., refusal, deception) and see if components are interpretable
- Test SPD on larger models (1B+ params)—does it scale?
- Combine SPD with SAEs: use SPD for parameter-level structure, SAEs for activation-level features

---

## Paper 2: Interpretability as Compression — MDL-SAEs

**Authors**: Kola Ayonrinde, Michael T. Pearce, Lee Sharkey  
**Venue/Year**: arXiv 2024 (October)  
**Link**: https://arxiv.org/abs/2410.11179

### Problem
SAEs are optimized for reconstruction loss + sparsity. This leads to preference for extremely wide, extremely sparse SAEs. But is "maximally sparse" actually "maximally interpretable"? Maybe not—there's a danger of **feature splitting** (one concept broken into many features) and memorization.

### Hypothesis
Interpretable explanations should be **concise** (short description length) and **accurate** (low reconstruction loss). The Minimal Description Length (MDL) principle from information theory provides a principled trade-off: best explanation is the one that minimizes **description length of data + description length of model**.

### Method
**MDL framework for SAEs**:
- Description length of data = reconstruction loss (how much error in explaining activations)
- Description length of model = number of features + complexity of features
- Optimal SAE minimizes: reconstruction_loss + λ · (model_complexity)

**Independent additivity property**: Features should be understandable separately. If you need to understand feature A and B together to interpret them, they're not truly independent features.

**Experiment**: Train SAEs on MNIST digit activations with different width/sparsity trade-offs. Evaluate which finds the "best" features according to MDL.

### Key Results
- **Significant line segments** are MDL-optimal features (e.g., vertical edge, horizontal line at top)
- Not memorized digits (too complex for model description)
- Not tiny fragments (too many features needed, high model complexity)
- MDL naturally avoids feature splitting: representing one concept with multiple features increases model complexity

### Limitations
- MNIST is a toy problem; unclear if MDL principle holds for LLM activations
- Computing true MDL is intractable; authors use approximations
- Doesn't provide algorithm for training MDL-SAEs (only evaluation framework)

### Connection to Your Prep
- **Theoretical foundation** for why naive sparsity isn't enough
- Connects interpretability to information theory (rigorous grounding)
- Suggests hierarchical SAE architectures might be more concise
- Relevant if you want to argue about SAE design choices in interviews

### Follow-Up Ideas
- Implement MDL-SAE training (not just evaluation)
- Test MDL framework on language model SAEs
- Compare MDL-SAEs vs. vanilla SAEs on interpretability benchmarks

---

## Paper 3: Training and Evaluating SAEs on Protein Language Models

**Authors**: Lee Sharkey + collaborators  
**Venue/Year**: arXiv 2025  
**Link**: https://pmc.ncbi.nlm.nih.gov/articles/PMC11839115/

### Problem
Protein language models (pLMs) learn powerful representations of protein sequences but are black boxes. Can SAEs extract interpretable features from pLMs like they do for text LLMs?

### Method
- Train TopK SAEs on ESM-2 (650M param protein LLM) residual stream
- Develop **InterProt visualizer** (https://interprot.com) for exploring SAE latents
- Human evaluation study: rate SAE features vs. baseline ESM features for interpretability
- Analyze top-activating protein sequences for each SAE feature

### Key Results
- **~80% of SAE features rated as interpretable** (vs. ~20% for ESM baseline)
- Features correspond to:
  - Secondary structure elements (helices, sheets)
  - Entire protein domains
  - Protein family membership
- Many features are **family-specific** (activate only on certain protein families)
- SAE probes (linear classifiers over SAE features) are more interpretable than probes on raw activations

### Connection to Your Prep
- Demonstrates SAEs work outside of text (generality)
- ~80% interpretability rate is a useful benchmark
- InterProt visualizer methodology could be adapted to language models
- Shows importance of human evaluation for interpretability claims

---

## Key Concepts from Lee Sharkey's Work

### 1. Parameter Decomposition vs. SAEs

| Aspect | SAEs (Activation Decomposition) | SPD (Parameter Decomposition) |
|--------|--------------------------------|------------------------------|
| What's decomposed | Activations (runtime) | Weights (source code) |
| Output | Sparse features per input | Components valid across inputs |
| Captures | What model represents for specific inputs | How model computes (algorithms) |
| Unlearning | Indirect (edit activations → ???) | Direct (edit parameter components) |
| Example | "Feature 1247 activates on Paris mentions" | "Component 23 implements city→country lookup" |

### 2. Causal Importance vs. Reconstruction

SAEs optimize for reconstruction: activations_reconstructed ≈ activations_original.

But high reconstruction ≠ high causal importance. A feature might perfectly reconstruct activations but not matter for output.

SPD optimizes for causal importance: can you remove this component without changing behavior?

**Implication**: SAE features may not be the right units for understanding behavior or for interventions (unlearning, steering).

### 3. The Reconstruction-Interpretability Trade-off

From Cognitive Revolution podcast: "As you decompose networks more, reconstruction loss may worsen, but interpretability might improve up to a certain point."

**Why?**: Perfect reconstruction requires representing **everything**, including noise and irrelevant features. Interpretability might require throwing away detail.

**Implication**: Optimizing SAEs for reconstruction loss might hurt interpretability. MDL framework offers alternative.

### 4. Feature Splitting Problem

Naive sparsity can lead to one concept being split into multiple features. Example:
- Feature A: "Paris" (Europe mentions)
- Feature B: "Paris" (French language)
- Feature C: "Paris" (capital city context)

These should arguably be one "Paris" feature. But sparsity pressure + reconstruction loss can cause splits.

**SPD's advantage**: Parameter components are less prone to splitting because they're defined by computational role, not input-specific activation patterns.

### 5. Independent Additivity

Good interpretability features should be understandable **independently**. You shouldn't need to say "Feature A only makes sense in combination with Feature B."

**Test**: Can you explain each feature separately? If not, decomposition isn't fine-grained enough (or is too fine-grained via splitting).

---

## What to Read Next (Priority Order)

1. **SPD paper** (arxiv 2506.20790) — core technical content[web:243][web:244]
2. **SPD blog post** (Goodfire) — intuitive explanation[web:221][web:246]
3. **Cognitive Revolution podcast** — Lee's own explanations, unlearning discussion[web:249]
4. **MDL-SAEs paper** (arxiv 2410.11179) — theoretical foundation[web:250]
5. **InterProt paper** — practical SAE application[web:247]
6. **APD paper** — predecessor to SPD (to understand what SPD improves)

## Interview Prep Checklist

- [ ] Can explain SPD's core idea in 2 minutes
- [ ] Can explain why parameter decomposition might be better than SAEs for certain use cases
- [ ] Can explain the reconstruction-interpretability trade-off
- [ ] Can propose one experiment comparing SPD and SAEs
- [ ] Understand MDL principle at high level
- [ ] Know what InterProt is and why human evaluation matters
