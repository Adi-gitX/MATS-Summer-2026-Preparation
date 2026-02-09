# Empirical Track — Core Skills Checklist

This file tracks the specific skills you need across all empirical streams. Rate yourself 1-5 and identify gaps.

---

## 1. ML Engineering

The foundation for ALL empirical streams. Without this, nothing else works.

### Tier 1: Essential (Must Have Before Applying)

| Skill | Self-Rating (1-5) | Evidence | Gap-Closing Action |
|-------|-------------------|----------|-------------------|
| PyTorch basics (tensors, autograd, nn.Module) | | | |
| Training loops (loss, optimizer, scheduler) | | | |
| Transformer architecture (attention, MLP, residual stream, LayerNorm) | | | |
| GPU usage (CUDA, memory management, mixed precision) | | | |
| Data loading (datasets, dataloaders, tokenizers) | | | |
| Debugging ML code (NaN gradients, memory leaks, shape errors) | | | |
| Git + experiment tracking (wandb, tensorboard) | | | |

**Resource**: ARENA Chapter 0 — <https://arena3-chapter0-fundamentals.streamlit.app/>

### Tier 2: Important (Should Have for Most Streams)

| Skill | Self-Rating (1-5) | Evidence | Gap-Closing Action |
|-------|-------------------|----------|-------------------|
| Fine-tuning language models (LoRA, full fine-tune) | | | |
| Hugging Face ecosystem (transformers, datasets, accelerate) | | | |
| Distributed training basics (DDP, FSDP) | | | |
| Prompt engineering and LLM API usage | | | |
| Evaluation metrics (accuracy, F1, calibration, AUROC) | | | |

### Tier 3: Nice to Have

| Skill | Self-Rating (1-5) | Evidence | Gap-Closing Action |
|-------|-------------------|----------|-------------------|
| JAX / Flax | | | |
| CUDA kernel writing | | | |
| Model serving (vLLM, TGI) | | | |
| Reinforcement learning from human feedback (RLHF) | | | |

---

## 2. Mechanistic Interpretability

Required for: Neel Nanda, Arthur Conmy, Lee Sharkey, ARC, and some Megastream projects.

### Tier 1: Essential

| Skill | Self-Rating (1-5) | Evidence | Gap-Closing Action |
|-------|-------------------|----------|-------------------|
| TransformerLens basics (loading models, hooks, cache) | | | |
| Activation patching (understanding what it measures) | | | |
| Attribution patching (gradient-based approximation) | | | |
| Logit lens / tuned lens | | | |
| Linear probing (training probes on intermediate activations) | | | |

**Resource**: ARENA Chapter 1 — <https://arena3-chapter1-transformer-interp.streamlit.app/>

### Tier 2: Important

| Skill | Self-Rating (1-5) | Evidence | Gap-Closing Action |
|-------|-------------------|----------|-------------------|
| Sparse autoencoders (training, feature analysis, SAELens) | | | |
| Circuit discovery (manual or automated via ACDC) | | | |
| Attention head analysis (pattern visualization, copy/suppression heads) | | | |
| Steering vectors / representation engineering | | | |
| Causal interventions (ablation, activation addition) | | | |

### Tier 3: Advanced

| Skill | Self-Rating (1-5) | Evidence | Gap-Closing Action |
|-------|-------------------|----------|-------------------|
| SAE evaluation (SAEBench metrics, reconstruction vs. interpretability trade-off) | | | |
| Multi-step reasoning analysis (Thought Anchors methodology) | | | |
| Singular learning theory (SLT) basics | | | |
| Superposition theory (toy models, feature splitting) | | | |

---

## 3. Evals & Safety Evaluation

Required for: Evals Science, Scalable Oversight, Reward Hacking, BlackBox Scheming, and parts of Megastream.

### Tier 1: Essential

| Skill | Self-Rating (1-5) | Evidence | Gap-Closing Action |
|-------|-------------------|----------|-------------------|
| Designing evaluations (task selection, metric choice, baseline comparison) | | | |
| Understanding threat models (what failure are you testing for?) | | | |
| Statistical analysis of eval results (confidence intervals, significance) | | | |
| Using eval frameworks (Inspect, HELM) | | | |

**Resource**: UK AISI Inspect — <https://inspect.ai-safety-institute.org.uk/>

### Tier 2: Important

| Skill | Self-Rating (1-5) | Evidence | Gap-Closing Action |
|-------|-------------------|----------|-------------------|
| Capability evaluations (CBRN, cyber, persuasion) | | | |
| Scheming evaluations (alignment faking detection, situation awareness) | | | |
| Sabotage evaluations (SHADE-Arena, ControlArena) | | | |
| Monitoring design (CoT monitors, activation-based monitors) | | | |

---

## 4. AI Control & Red-Teaming

Required for: Megastream (Buck, Fabien, Evan, Joe), Redwood, and control-focused streams.

### Tier 1: Essential

| Skill | Self-Rating (1-5) | Evidence | Gap-Closing Action |
|-------|-------------------|----------|-------------------|
| Understanding the AI control framework (untrusted/trusted models, auditing, resampling) | | | |
| Red-teaming mindset (thinking adversarially about safety measures) | | | |
| Designing control protocols | | | |
| Understanding model organisms (sleeper agents, alignment faking) | | | |

**Resource**: Redwood Research reading list — <https://blog.redwoodresearch.org/p/guide>

---

## 5. Research Brainstorming

This is tested in every MATS interview. Practice daily.

### The 10-Minute Brainstorm Exercise

1. Pick a research area (e.g. "CoT monitoring robustness").
2. Set a 10-minute timer.
3. Generate 3 concrete research ideas, each with:
   - **Problem**: What failure are you addressing?
   - **Hypothesis**: What do you predict?
   - **Experiment**: What would you run? (1 sentence)
   - **Expected result**: What would you learn?
4. Review: are these ideas concrete enough to execute in 1-2 weeks?

### Practice Topics

1. How would you detect if a model is using encoded reasoning in its CoT?
2. Design an evaluation for whether a model is situation-aware (knows it's being tested).
3. Propose 3 ways to improve SAE feature interpretability.
4. How would you test whether a control protocol is robust to a coding agent that spreads sabotage across many small actions?
5. Design an experiment to measure CoT faithfulness in reasoning models.
6. How would you evaluate whether steering vectors are safe to use in deployment?
7. Propose a method for detecting alignment faking without reading the model's scratchpad.
