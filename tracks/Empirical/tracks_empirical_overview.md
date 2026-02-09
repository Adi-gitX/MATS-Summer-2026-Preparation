# Empirical Track — Overview

## 1. What the Empirical Track Is

The **Empirical track** at MATS is for researchers who do hands-on, experiment-driven AI safety research. This means running code, training models, building benchmarks, analysing data, and producing empirical results — as opposed to theoretical proofs, policy memos, or philosophical arguments.

MATS describes its tracks as: **technical governance, empirical, policy & strategy, theory, and compute governance.** The Empirical track is the largest and most competitive, encompassing the majority of streams.

**Source**: <https://www.matsprogram.org/program/summer-2026>

### What Empirical Research Looks Like in Practice

- Training and fine-tuning language models (PyTorch, JAX)
- Running experiments: activation patching, probing, SAE training, circuit discovery
- Building and evaluating control protocols (monitoring, auditing, resampling)
- Red-teaming safety measures (adversarial attacks, jailbreaks, steganography)
- Creating benchmarks and evaluation suites (ControlArena, SHADE-Arena, SAEBench)
- Studying model organisms of misalignment (sleeper agents, alignment faking)
- Analysing reasoning models (CoT faithfulness, thought anchors, inverse scaling)
- Designing and running safety evaluations (capability evals, scheming evals, CBRN evals)

### Sub-Areas Within Empirical

| Sub-Area | What It Covers | Key Streams |
|----------|---------------|-------------|
| Mechanistic interpretability | Reverse-engineering model internals (circuits, features, SAEs) | Neel Nanda, Arthur Conmy, Lee Sharkey, ARC |
| AI control | Preventing catastrophe from misaligned AI via protocols | Megastream (Buck, Fabien, Joe Benton), Redwood |
| Scalable oversight | Evaluating AI beyond human capacity | Megastream (Joe Benton, Sam Marks, Micah Carroll) |
| Model organisms | Creating and studying misaligned models | Megastream (Evan Hubinger, Ethan Perez) |
| Evals & monitoring | Building evaluations, scheming detection, monitors | Evals Science, BlackBox Scheming, Reward Hacking |
| Security | Adversarial ML, cybersecurity, hardware side-channels | Megastream (Nicholas Carlini), GPU Side-Channels, Asymmetric Security |
| AI forecasting | Predicting AI progress, data analysis | Epoch AI |

---

## 2. Self-Assessment: Strengths & Weaknesses

Use this section to honestly evaluate where you stand. Fill in the blanks.

### Strengths (Mark with [x] if applicable)

- [ ] Strong PyTorch / JAX skills (can train models from scratch)
- [ ] Experience with transformer architectures (attention, MLP, residual stream)
- [ ] Familiarity with mechanistic interpretability tools (TransformerLens, SAEs)
- [ ] Prior ML research experience (published or unpublished)
- [ ] Fast experiment iteration (can run 5+ experiments/day)
- [ ] Good debugging skills (memory issues, CUDA errors, gradient problems)
- [ ] Familiarity with AI safety literature (can name 10+ key papers)
- [ ] Experience with probing / linear classification on model internals
- [ ] Experience with evaluation frameworks (Inspect, HELM, etc.)
- [ ] Strong mathematical foundation (linear algebra, probability, optimisation)
- [ ] Can work independently without daily supervision
- [ ] Good research taste (can identify which experiments are informative)

### Weaknesses (Mark with [x] if applicable)

- [ ] Limited PyTorch experience (mostly used higher-level APIs)
- [ ] Haven't trained a model from scratch
- [ ] No prior research experience
- [ ] Unfamiliar with AI safety literature
- [ ] Slow at experiment iteration
- [ ] Weak on theory (linear algebra, statistics)
- [ ] Tend to over-plan instead of executing
- [ ] Struggle to work independently
- [ ] No experience with interpretability tools
- [ ] Limited GPU / compute experience

### Gap-Closing Plan

For each weakness you checked, write a specific action:

| Weakness | Action | Timeline | Resource |
|----------|--------|----------|----------|
| e.g. Limited PyTorch | Complete ARENA Chapter 0 | 2 weeks | <https://arena3-chapter0-fundamentals.streamlit.app/> |
| e.g. No interp tools | Work through TransformerLens tutorials | 1 week | <https://neelnanda-io.github.io/TransformerLens/> |
| e.g. No research exp | Replicate one MATS paper (e.g. IOI circuit) | 3 weeks | <https://arxiv.org/abs/2211.00593> |

---

## 3. Which Empirical Sub-Area Fits You Best?

Answer these questions to help identify your fit:

1. **Do you enjoy staring at model internals and trying to understand "why" a model does something?** → Mechanistic interpretability (Neel, Arthur, Lee, ARC)

2. **Do you think about adversarial scenarios — "what if the AI is trying to trick us?"** → AI control / scheming detection (Megastream: Buck, Fabien, Evan)

3. **Do you care about whether safety tools actually work, and want to build benchmarks?** → Evals & evaluation (Arthur Conmy, Evals Science, Marius Hobbhahn)

4. **Do you enjoy red-teaming and breaking things?** → Security / adversarial robustness (Nicholas Carlini, Asymmetric Security)

5. **Do you like analysing data, trends, and forecasting?** → AI forecasting (Epoch AI, Daniel Kokotajlo)

6. **Do you want to work on monitoring AI agents in complex settings?** → Agent monitoring (Reward Hacking, BlackBox Scheming, Scalable Oversight)

---

## 4. Key Resources for All Empirical Applicants

### Must-Read Papers (Across All Sub-Areas)

- "A Mathematical Framework for Transformer Circuits" — Elhage et al. 2021: <https://transformer-circuits.pub/2021/framework/index.html>
- "AI Control: Improving Safety Despite Intentional Subversion" — Greenblatt et al. 2023: <https://arxiv.org/abs/2312.06942>
- "Sleeper Agents" — Hubinger et al. 2024: <https://arxiv.org/abs/2401.05566>
- "Alignment Faking in Large Language Models" — Greenblatt et al. 2024: <https://arxiv.org/abs/2412.14093>
- "Scaling Monosemanticity" — Anthropic 2024: <https://transformer-circuits.pub/2024/scaling-monosemanticity/>

### Must-Complete Courses

- **ARENA** (Alignment Research Engineer Accelerator): <https://arena3-chapter0-fundamentals.streamlit.app/>
  - Chapter 0: Fundamentals (PyTorch, training loops)
  - Chapter 1: Transformers & Mech Interp (TransformerLens, circuits)
  - Chapter 2: RL (optional, useful for control)
  - Chapter 3: LLM Agents (useful for monitoring streams)

### Essential Tools

- **TransformerLens**: <https://neelnanda-io.github.io/TransformerLens/>
- **Inspect Framework** (UK AISI): <https://inspect.ai-safety-institute.org.uk/>
- **ControlArena**: <https://github.com/controlai/controlarena>
- **SAELens**: <https://github.com/jbloomAus/SAELens>
- **Nnsight**: <https://nnsight.net/>
