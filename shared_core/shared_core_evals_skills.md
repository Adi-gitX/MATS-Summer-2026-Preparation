# Evals & Oversight Skills

This file covers the tools, frameworks, and techniques for AI safety evaluation and scalable oversight.

---

## 1. What Evals Are and Why They Matter

**Evaluations (evals)** are systematic tests of AI system behaviour. In the safety context, evals answer questions like:
- Can this model produce dangerous outputs (CBRN, cyber, persuasion)?
- Does this model scheme or fake alignment?
- Can monitors detect harmful behaviour?
- Are safety measures robust to adversarial pressure?

### Types of Safety Evals

| Type | What It Tests | Example |
|------|-------------|---------|
| Capability evals | What the model can do (dangerous abilities) | CBRN knowledge, code exploit generation |
| Alignment evals | Whether the model behaves as intended | Refusal, honesty, helpfulness |
| Scheming evals | Whether the model strategically misrepresents itself | Situation awareness, alignment faking |
| Sabotage evals | Whether the model can undermine oversight | SHADE-Arena, Benton et al. 2024 |
| Control evals | Whether safety protocols work against adversarial AI | Greenblatt et al. 2023 |
| Robustness evals | Whether safety holds under adversarial input | Jailbreaks, prompt injection |
| Monitoring evals | Whether monitors can detect bad behaviour | CoT monitoring, activation-based detection |

---

## 2. Key Frameworks & Tools

### Inspect (UK AI Safety Institute)
**Link**: <https://inspect.ai-safety-institute.org.uk/>

The UK AISI's open-source framework for building and running AI evaluations. Key features:
- Modular task design (define task → scorer → solver pipeline)
- Built-in support for multiple model APIs
- Logging and analysis tools
- Growing library of pre-built evals

**When to use**: Building new evaluations, especially for capability or alignment testing.

### ControlArena
**Link**: <https://github.com/controlai/controlarena>

Environment for testing AI control protocols. Features:
- Simulated deployment environments where agents complete tasks
- Built-in support for monitoring, auditing, and resampling protocols
- Red-team vs. blue-team structure
- Metrics for safety, performance, and cost

**When to use**: Testing control protocols, measuring safety-performance trade-offs.

### SHADE-Arena
**Link**: <https://arxiv.org/abs/2506.15740>

Benchmark for evaluating sabotage detection and monitoring in LLM agents (Benton et al. 2025):
- Agents perform complex tasks while potentially sabotaging
- Monitors attempt to detect sabotage
- Measures both sabotage success rate and monitor detection rate

**When to use**: Evaluating agent monitoring in realistic settings.

### HELM (Holistic Evaluation of Language Models)
**Link**: <https://crfm.stanford.edu/helm/>

Stanford's comprehensive model evaluation framework. Covers accuracy, calibration, robustness, fairness, bias, toxicity, and efficiency.

**When to use**: Broad model comparison, baseline capability assessment.

---

## 3. Core Evaluation Concepts

### Threat Models
Before designing any eval, define the threat model:
- **Who is the adversary?** (the model itself, a malicious user, a data poisoner)
- **What is the adversary trying to do?** (produce harmful output, subvert monitoring, exfiltrate data)
- **What resources does the adversary have?** (compute, knowledge of the safety system, ability to coordinate)
- **What constitutes failure?** (catastrophic single event, gradual degradation, information leak)

### Metrics for Safety Evals

| Metric | What It Measures | When to Use |
|--------|-----------------|-------------|
| Detection rate (recall) | Fraction of bad behaviours caught | Monitor evaluation |
| False positive rate | Fraction of good behaviours flagged | Monitor evaluation |
| AUROC | Overall discriminative ability | Classifier-based detection |
| Attack success rate | Fraction of adversarial attempts that succeed | Robustness testing |
| Safety tax | Performance cost of safety measures | Control protocol evaluation |
| Calibration | Whether confidence matches accuracy | Any prediction task |
| Elicitation gap | Difference between observed and true capability | Capability evaluation |

### The Eval Design Checklist

For every eval you design:
- [ ] Threat model is clearly defined
- [ ] Baseline is established (what happens without the safety measure?)
- [ ] Metric captures what you actually care about
- [ ] Positive and negative controls are included
- [ ] Statistical significance is addressed (confidence intervals, sample size)
- [ ] Failure modes of the eval itself are considered
- [ ] Results are compared to existing benchmarks where possible

---

## 4. Scalable Oversight Techniques

### The Core Problem
As AI systems become more capable, humans can no longer directly verify their outputs. Scalable oversight develops techniques for maintaining oversight despite this capability gap.

### Techniques

| Technique | How It Works | Key Paper |
|-----------|-------------|-----------|
| Debate | Two AI systems argue for opposing answers; human judges | Irving et al. 2018 |
| Recursive reward modelling | AI helps human evaluate AI, recursively | Leike et al. 2018 |
| Market making | AI systems bet on outcomes, revealing information | Christiano 2014 |
| Prover-verifier games | One AI produces proofs, another verifies | Kirchner et al. 2024 |
| CoT monitoring | Read the model's chain-of-thought for harmful intent | Korbak et al. 2025 |
| Activation-based monitoring | Use probes on internal representations | Sam Marks et al. |
| Constitutional AI | Model self-critiques against a constitution | Anthropic 2023 |

### CoT Monitoring: Current State

CoT monitoring is the most practically deployed scalable oversight technique. Key findings:
- **It works now**: Current reasoning models produce readable CoT that reveals intent.
- **It's fragile**: Models can learn to hide reasoning (encoded reasoning, Fabien Roger 2023).
- **It's a "window of opportunity"**: Future models may not produce faithful CoT.
- **Unfaithfulness exists but is rare**: Probing detects unfaithfulness "in the wild" at low rates.

**Reference**: "Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety" (Korbak, Balesni, Barnes, Benton et al., 2025) — <https://arxiv.org/abs/2507.11473>

---

## 5. Progress Tracker

| Milestone | Target Date | Completed |
|-----------|------------|-----------|
| Read "AI Control" paper (Greenblatt et al. 2023) | | [ ] |
| Read "Chain of Thought Monitorability" (Korbak et al. 2025) | | [ ] |
| Set up Inspect framework locally | | [ ] |
| Build one simple eval using Inspect | | [ ] |
| Read SHADE-Arena paper | | [ ] |
| Understand control protocol basics (monitoring, auditing, resampling) | | [ ] |
| Design a simple eval from scratch (threat model → metric → implementation) | | [ ] |
| Run a control evaluation experiment | | [ ] |
