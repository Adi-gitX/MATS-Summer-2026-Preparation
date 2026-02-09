# Mechanistic Interpretability Skills — ARENA, TransformerLens, SAEs

This file is your learning tracker and reference for mech interp skills.

**Primary source**: Neel Nanda, "How To Become A Mechanistic Interpretability Researcher" (Sept 2025)
<https://www.alignmentforum.org/posts/jP9KDyMkchuv6tHwm/how-to-become-a-mechanistic-interpretability-researcher>

---

## 1. Neel Nanda's Three-Stage Framework

### Stage 1: Learning the Ropes (Max 1 Month)

**Philosophy**: "Learn the absolute minimal basics as quickly as possible, and then immediately transition to learning by doing research." Do NOT spend months reading papers before writing code.

**Prerequisites** (should already have):
- Basic Python
- Introductory ML concepts
- Linear algebra (watch 3Blue1Brown's "Essence of Linear Algebra" if rusty)

**Essential tasks**:

| Task | Resource | Status |
|------|----------|--------|
| Code a simple Transformer (GPT-2) from scratch | ARENA Chapter 1.1: <https://arena3-chapter1-transformer-interp.streamlit.app/> | [ ] |
| Learn Activation Patching (code it on GPT-2 Small) | ARENA 1.4.1 | [ ] |
| Learn Linear Probes (code it on GPT-2 Small) | ARENA tutorials | [ ] |
| Learn to use Sparse Autoencoders (use pre-trained, don't train) | ARENA 1.3.2 | [ ] |
| Learn Max Activating Dataset Examples | TransformerLens tutorials | [ ] |
| Complete ARENA Chapter 1.2 (first 3 sections) | <https://arena3-chapter1-transformer-interp.streamlit.app/> | [ ] |

**Nice-to-have tasks**:

| Task | Resource | Status |
|------|----------|--------|
| Learn Steering Vectors | ARENA or Neel's blog | [ ] |
| Learn Direct Logit Attribution / Logit Lens | TransformerLens docs | [ ] |
| Make a happiness steering vector (exercise) | See exercise below | [ ] |

**Hands-on exercise — Happiness Steering Vector**:
1. Use an LLM API to generate 32 happy prompts and 32 sad prompts.
2. Run each through GPT-2 Small using TransformerLens.
3. Extract residual stream activations at the middle layer.
4. Compute the mean difference (happy - sad) = steering vector.
5. Add this vector to the model's residual stream during generation.
6. Use an LLM API to rate how happy the outputs seem.
7. Verify that the happiness score increases with steering.

**Self-test**: Explain each core technique (activation patching, linear probes, SAEs, max activating examples) to an LLM with the Ferrando et al. survey in context. Use anti-sycophancy prompting to get honest feedback. Iterate until you get everything right.

### Stage 2: Mini-Projects (1-5 Days Each, 2-4 Weeks)

**Goal**: Learn by doing. Throwaway projects. Fast feedback loops.

**Focus skills**:
- Exploration (make a new plot every few minutes)
- Understanding (form hypotheses, test them, be sceptical)
- Engineering (write code that works, debug efficiently)

**Starter project ideas**:
1. Replicate the Indirect Object Identification circuit in GPT-2 Small
2. Play with open-source model organisms (Cywinski et al.)
3. Find and analyse an interesting attention head in a small model
4. Train a linear probe for sentiment / topic on a small model
5. Use SAEs to find interesting features in Gemma 2 via Gemma Scope

**After each project**: Write a 1-hour post-mortem. What worked? What didn't? What would you do differently?

### Stage 3: Full Projects (1-2 Week Sprints)

**Goal**: Ambitious, end-to-end research. Practice all four research stages: ideation, exploration, understanding, distillation.

**Current hot directions** (as of late 2025, per Neel):
- Model organisms (hidden goals, deceptive behaviours → test interp tools)
- Auditing games (interp vs. black-box for detecting hidden behaviours)
- Emergent misalignment (why training on narrow tasks generalises to broader misalignment)
- Automated interpretability (LLM agents that do interp)
- Reasoning model interpretability (multi-step CoT, Thought Anchors)
- Attribution graph-based circuit analysis

**Fads to avoid** (per Neel):
- Incremental SAE architecture improvements
- "What if we used SAEs for X?" without strong motivation
- Ambitious reverse engineering of full models (currently intractable)

---

## 2. TransformerLens Reference

**GitHub**: <https://github.com/TransformerLensOrg/TransformerLens>
**Docs**: <https://neelnanda-io.github.io/TransformerLens/>

### Key Operations

```python
# Load a model
import transformer_lens as tl
model = tl.HookedTransformer.from_pretrained("gpt2-small")

# Run with cache (stores all intermediate activations)
logits, cache = model.run_with_cache("Hello world")

# Access activations
residual = cache["resid_post", layer]     # Residual stream after layer
attn_out = cache["attn_out", layer]        # Attention output
mlp_out = cache["mlp_out", layer]          # MLP output
pattern = cache["pattern", layer]          # Attention patterns [head, dest, src]

# Activation patching with hooks
def patch_hook(activation, hook):
    activation[:, pos, :] = clean_cache[hook.name][:, pos, :]
    return activation

model.run_with_hooks(corrupted_input, fwd_hooks=[(hook_name, patch_hook)])

# Direct logit attribution
logit_attr = cache.decompose_resid(layer=-1, return_labels=True)
```

### Key Concepts

| Concept | What It Is | When to Use |
|---------|-----------|-------------|
| Residual stream | The main "highway" of information through the transformer | Understanding overall information flow |
| Attention patterns | Which tokens attend to which | Finding copying, induction, positional heads |
| Activation patching | Replace one activation with another, measure effect on output | Localising which components matter for a behaviour |
| Attribution patching | Gradient-based approximation of activation patching | Faster version of activation patching |
| Logit lens | Project intermediate residual stream through the unembed | Seeing what the model "believes" at each layer |
| Linear probe | Train a linear classifier on activations | Testing what information is represented |
| SAE features | Sparse autoencoder decomposition of activations | Finding interpretable features |
| Steering vectors | Add a direction to the residual stream during generation | Controlling model behaviour |
| Ablation | Zero out or replace a component | Testing causal importance |

---

## 3. SAE (Sparse Autoencoder) Notes

### What SAEs Do
SAEs decompose a model's activation vectors into a sparse set of interpretable features. Each feature corresponds to a direction in activation space that (ideally) represents a single concept.

### Key SAE Libraries

| Library | Use Case | Link |
|---------|----------|------|
| SAELens | Training and analysing SAEs | <https://github.com/jbloomAus/SAELens> |
| Gemma Scope | Pre-trained SAEs for Gemma 2 | <https://arxiv.org/abs/2408.05147> |
| Nnsight | Remote model access + interventions | <https://nnsight.net/> |

### SAE Architectures (Know the Differences)

| Architecture | Key Innovation | Paper |
|-------------|---------------|-------|
| Standard (ReLU) | Basic sparse autoencoder | Cunningham et al. 2023 |
| Gated SAE | Separate gate for activation vs. magnitude | Rajamanoharan, Conmy et al. 2024 |
| JumpReLU SAE | Better reconstruction fidelity | Rajamanoharan, Conmy et al. 2024 |
| TopK SAE | Fixed sparsity (top K features active) | Gao et al. 2024 |

### Critical Caveat: SAEs Have Limitations

Arthur Conmy's benchmarking work helped DeepMind **deprioritise** SAEs. Key issues:
- SAE features are **highly dataset-dependent** (refusal direction changes with training data)
- Features that look interpretable may not be **causally important**
- Reconstruction fidelity vs. interpretability trade-off is not well understood
- SAEs are a tool, not a solution — always compare to baselines (linear probes, activation patching)

---

## 4. Recommended Models for Practice

| Model | Size | Why Use It | Access |
|-------|------|-----------|--------|
| GPT-2 Small | 85M | Standard for tutorials, fast, well-understood circuits | TransformerLens |
| GPT-2 Medium | 302M | Slightly more complex, good for scaling experiments | TransformerLens |
| Gemma 2 2B | 2B | Open weights, Gemma Scope SAEs available, modern architecture | HuggingFace / TransformerLens |
| Qwen3 (various) | 0.6B–72B | Neel's recommended default (Sept 2025), dense, reasoning mode | HuggingFace |
| Gemma 3 | Various | Good non-reasoning model | HuggingFace |

**Avoid** (for mech interp practice): MoE models (hard to interpret), very large models (GPU-hungry), GPT-o-series (Neel reports issues).

---

## 5. Progress Tracker

| Milestone | Target Date | Completed |
|-----------|------------|-----------|
| ARENA Ch 0 fundamentals | | [ ] |
| ARENA Ch 1.1 (build transformer) | | [ ] |
| ARENA Ch 1.2 (TransformerLens + mech interp) | | [ ] |
| First activation patching experiment | | [ ] |
| First linear probe experiment | | [ ] |
| First SAE exploration (Gemma Scope) | | [ ] |
| Happiness steering vector exercise | | [ ] |
| Mini-project 1 (1-5 days) | | [ ] |
| Mini-project 2 | | [ ] |
| Mini-project 3 | | [ ] |
| Post-mortem written for each | | [ ] |
| First full project sprint (1-2 weeks) | | [ ] |
| Public write-up (blog post or arXiv) | | [ ] |
