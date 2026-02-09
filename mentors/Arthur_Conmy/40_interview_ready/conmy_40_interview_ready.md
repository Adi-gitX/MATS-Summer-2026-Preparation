# Arthur Conmy — Interview-Ready Talking Points

---

## 1. 60-Second Personal Pitch

> "I'm [your name], a [background] with experience in [ML / interpretability / relevant area]. I'm drawn to Arthur's stream because I care deeply about whether interpretability tools actually work — not just whether they produce interesting features, but whether they give us reliable information for safety decisions.
>
> I've [mention 1-2 concrete things: e.g., replicated ACDC on a small task, trained SAEs and evaluated their features, built a probe for a safety-relevant behaviour]. What excites me most about Arthur's current agenda is the combination of reasoning model interpretability and rigorous evaluation. I think the Thought Anchors work opens a new frontier for understanding multi-step reasoning, and I'd love to extend it to safety-critical settings.
>
> I'm a fast executor who also cares about getting the next experiment right, not just running the most experiments."

Adjust to your real background.

---

## 2. Top 3 Project Pitches

### Pitch A: Thought Anchors in Safety-Critical Reasoning

*Directly extends his most recent paper.*

"The Thought Anchors paper showed that certain sentences in reasoning traces have outsized influence on the final answer. I want to ask: does this hold for safety-relevant reasoning — like when a model deliberates about refusing a harmful request? If safety anchors exist and can be identified, we could build monitors that specifically track these high-importance sentences, making CoT monitoring much more targeted and efficient."

### Pitch B: Secret Elicitation Benchmark Extension

*Builds on his MATS scholar's published work.*

"The Eliciting Secret Knowledge paper established that prefill attacks beat interp-based methods for extracting hidden model knowledge. I want to expand this into a systematic benchmark with more techniques — especially CCS, activation patching, and circuit discovery — and more types of secrets. The goal is a leaderboard that any new interp tool can be evaluated against, telling us exactly where each method works and fails."

### Pitch C: Evaluating SAE Causal Fidelity for Safety

*Connects his SAE benchmarking work to safety applications.*

"Arthur's team helped deprioritise SAEs at DeepMind based on benchmarking evidence. I want to push this further by asking: when SAE features look safety-relevant, are they actually causally important? The experiment compares SAE-feature ablation to direct probing ablation for changing safety behaviours like refusal. If SAE features aren't causally reliable, that's critical information for anyone building safety tools on top of SAEs."

---

## 3. Questions to Ask Arthur

1. **About evaluating interpretability**
   "Your benchmarking work was part of what led DeepMind to deprioritise SAEs. What was that process like — going from benchmark results to a real research strategy change? Are there other interp tools you think are similarly overrated?"

2. **About reasoning model interpretability**
   "Thought Anchors operates at the sentence level. Do you think there's a path to connecting sentence-level importance to token-level or circuit-level understanding, or are these fundamentally different scales?"

3. **About probes in deployment**
   "You helped add probes to Gemini. Without getting into confidential details — what were the biggest surprises? Did the probes behave as expected in production, or were there failure modes you hadn't anticipated?"

4. **About working with Neel**
   "You and Neel are on the same team but run separate MATS streams. How do your research agendas complement each other? When a scholar has an idea, how do you decide which stream it belongs in?"

5. **About project selection**
   "You mentioned you enjoy being pretty involved in projects. If a scholar comes to you with an idea that's exciting but not quite in your three highlighted areas, how do you decide whether to pursue it?"

---

## 4. Key Concepts to Have Ready

| Concept | Definition | Source |
|---------|-----------|--------|
| ACDC | Automatic Circuit Discovery — iterative pruning of computational graph edges based on activation patching | Conmy et al. 2023 |
| Attribution patching (EAP) | Gradient-based approximation of activation patching; faster, often better | Syed, Rager & Conmy 2023 |
| Thought anchors | Sentences in reasoning traces with outsized causal impact on the final answer | Bogdan, Macar, Nanda & Conmy 2025 |
| Secret elicitation | Extracting knowledge a model possesses but denies; prefill attacks work best | Cywiński et al. 2025 |
| Gemma Scope | Open SAEs trained on all layers of Gemma 2; enables large-scale SAE research | Lieberum, Conmy et al. 2024 |
| Gated SAEs | SAE variant that separates feature activation from magnitude | Rajamanoharan, Conmy et al. 2024 |
| JumpReLU SAEs | SAE variant for better reconstruction fidelity | Rajamanoharan, Conmy et al. 2024 |
| SAEBench | Comprehensive multi-metric benchmark for evaluating SAEs | Karvonen, Conmy et al. 2025 |
| SAE dataset dependence | SAE features (including refusal direction) change significantly with training data | Kissane, Conmy et al. 2024 |
| IOI circuit | The circuit for Indirect Object Identification in GPT-2 Small | Wang, Conmy, Shlegeris et al. 2022 |
| Copy suppression | Attention head motif that suppresses copying of incorrect tokens | McDougall, Conmy et al. 2023 |

---

## 5. Understanding Arthur's Evaluation Philosophy

This is the lens through which Arthur sees all research. Internalise it:

1. **Tools must be evaluated, not just demonstrated.** A pretty feature visualization is not evidence that the tool works. A benchmark showing it outperforms a baseline IS evidence.

2. **Baselines matter.** Arthur explicitly cares about comparing interp methods to non-interp alternatives. If a simple probe outperforms an SAE for detecting a behaviour, that's an important result.

3. **Safety relevance is not optional.** He wants work motivated by real safety problems, not pure scientific curiosity.

4. **Real-world deployment experience informs his view.** Having added probes to Gemini, he knows the gap between "works in a notebook" and "works in production."

5. **Benchmarking can change strategy.** His SAE benchmarking literally changed DeepMind's research priorities. He values this kind of rigorous, consequential evaluation.

---

## 6. Success Criteria Before Interview

- [ ] I can explain ACDC and attribution patching and how they differ
- [ ] I understand the Thought Anchors methodology and can propose extensions
- [ ] I know what secret elicitation is and which techniques work best
- [ ] I can articulate why SAE benchmarking matters (led to deprioritisation at DeepMind)
- [ ] I have 3 concrete project ideas with experiment designs
- [ ] I can explain Arthur's evaluation philosophy in my own words
- [ ] I know how his stream differs from Neel's (evaluation vs. exploration)
- [ ] I've practiced a brainstorm: given a new interp tool, how would I evaluate it?
- [ ] I can describe my relevant experience (coding, interp, ML experiments)
- [ ] I have 3 thoughtful questions for him
