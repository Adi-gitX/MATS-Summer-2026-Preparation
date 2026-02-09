# Arthur Conmy — Research Notes & Key Papers

---

## 1. Core Concept: Evaluating Interpretability

Arthur's central thesis: **interpretability tools must be rigorously evaluated against baselines and benchmarks before we trust them for safety-critical applications.** This sounds obvious, but most interp research focuses on developing new methods, not on testing whether existing ones actually work.

His career arc tells this story:
- **2022-2023**: Built foundational interp tools (IOI circuit, ACDC algorithm)
- **2024**: Evaluated those tools at scale (Gemma Scope, SAE benchmarking, attribution patching comparison)
- **2025-2026**: Applied evaluation framework to new domains (reasoning models, secret knowledge, model organisms)

---

## 2. Paper Deep Dives

### 2.1 Towards Automated Circuit Discovery (ACDC) — NeurIPS 2023 Spotlight

**Citation**: Conmy, Mavor-Parker, Lynch, Heimersheim, Garriga-Alonso. NeurIPS 2023.
**Link**: <https://arxiv.org/abs/2304.14997>
**Code**: <https://github.com/ArthurConmy/Automatic-Circuit-Discovery>

**Problem**: Manual circuit discovery requires "considerable effort and intuition." It doesn't scale to large models.

**Method**: ACDC algorithm — iteratively prunes edges in a computational graph based on activation patching scores. Tests whether removing an edge changes the model's output on a specific task.

**Key results**:
- Rediscovered 5/5 component types in the IOI circuit in GPT-2 Small automatically
- Systematised the mech interp workflow into: define task → choose metric → choose units → discover connections
- Provided a reusable framework for automated circuit discovery

**Limitations**: Computationally expensive (each edge requires a forward pass). Attribution patching (Syed, Rager & Conmy 2023) later showed a faster approximation.

**Connection to Arthur's current agenda**: ACDC was the first tool; now Arthur focuses on **evaluating** whether tools like ACDC, attribution patching, and SAEs actually give reliable, safety-relevant answers.

---

### 2.2 Attribution Patching Outperforms ACDC — BlackboxNLP 2024

**Citation**: Syed, Rager, Conmy. BlackboxNLP 2024.
**Link**: <https://arxiv.org/abs/2310.10348>

**Problem**: ACDC is slow because each edge evaluation requires a full forward pass.

**Method**: Edge Attribution Patching (EAP) — uses a linear approximation (gradient-based) to estimate each edge's importance. Requires only two forward passes and one backward pass.

**Key results**:
- EAP outperforms ACDC on circuit recovery (higher AUC)
- Running ACDC on the EAP-prepruned subgraph improves results further
- Best practice: run EAP first (fast, approximate), then ACDC on the top candidates (slow, precise)

**Limitations**: Approximation quality varies; the correlation between attribution and activation patching scores is moderate (R² = 0.27).

**Connection**: This is a worked example of Arthur's evaluation philosophy — take two interp methods, compare them rigorously, and establish which one is better and when.

---

### 2.3 Thought Anchors: Which LLM Reasoning Steps Matter? — 2025

**Citation**: Bogdan, Macar, Nanda, Conmy. arXiv:2506.19143.
**Link**: <https://arxiv.org/abs/2506.19143>

**Problem**: Standard mech interp methods analyse single forward passes, but reasoning models compute over many tokens. How do we interpret multi-step reasoning?

**Method**: Sentence-level counterfactual analysis. For each sentence in a reasoning trace:
1. Sample semantically different replacement sentences
2. Continue the chain of thought from the replacement
3. Measure impact on final answer distribution

**Key results**:
- Discovered "thought anchors" — sentences with outsized impact on reasoning trajectory and final answer
- Thought anchors tend to be **planning** or **uncertainty management** sentences
- Specialised attention heads consistently attend from subsequent sentences to thought anchors
- Sentence-sentence causal links within a trace can predict problem difficulty and reasoning structure

**Why this matters for you**: This is Arthur's most recent and directly relevant MATS work. Projects that build on or extend this methodology would be well-received.

**Open questions**:
- Do thought anchors generalise across model families?
- Can manipulating thought anchors steer reasoning towards safer outcomes?
- How do thought anchors relate to CoT faithfulness?

---

### 2.4 Eliciting Secret Knowledge from Language Models — 2025

**Citation**: Cywiński, Ryd, Wang, Rajamanoharan, Nanda, Conmy, Marks. arXiv:2510.01070.
**Link**: <https://arxiv.org/abs/2510.01070>

**Problem**: Can we discover knowledge that an AI possesses but deliberately hides? ("Secret elicitation")

**Method**: Train model organisms — LLMs that possess specific knowledge, apply it downstream, but deny knowing it when asked directly. Then test various elicitation techniques.

**Key results**:
- **Prefill attacks** (black-box) are the most effective technique across all settings — the model reveals secrets when generating completions from predefined prefixes
- **Logit lens** and **SAE-based** white-box techniques consistently improve over baselines, but are less effective than prefill attacks
- Models and code released as a public benchmark

**Why this matters**: This directly evaluates interpretability tools (SAEs, logit lens) on a safety-critical task (detecting hidden knowledge). It's a template for the kind of work Arthur wants scholars to do.

---

### 2.5 SAE Benchmarking & Evaluation Work

Arthur has been central to evaluating SAEs at DeepMind:

- **Gemma Scope** (2024): Trained and released open SAEs across all layers and sub-layers of Gemma 2, enabling the community to study SAE features at scale.
- **Gated SAEs** (NeurIPS 2024): Improved SAE architecture that better separates feature activation from feature magnitude.
- **JumpReLU SAEs** (2024): Further architectural improvement for reconstruction fidelity.
- **SAEBench** (2025): Comprehensive benchmark for evaluating SAEs across multiple metrics.
- **SAEs are Highly Dataset Dependent** (2024): Showed that SAE features — including the refusal direction — can change significantly depending on the training data distribution.

Key takeaway from this body of work: **SAEs are useful but unreliable.** The benchmarking evidence contributed to DeepMind's decision to deprioritise SAEs relative to other methods. This is a powerful example of evaluation informing real research strategy.

---

## 3. Research Notes Template

For each paper you read, use this format in a sub-file:

```
# [Paper Title] — Notes

**Citation**: Authors, venue, year, link.

**1. Problem**: What is this paper trying to solve?

**2. Methods**: What techniques are used?

**3. Key Results**: 3-5 bullet points.

**4. Evaluation**: How were results validated? What baselines?

**5. Connection to Arthur's Agenda**: Which of his 3 areas does this advance?

**6. Follow-Up Ideas**: 2-3 experiments this suggests.
```
