# He He — My Project Ideas

All projects use the template from `shared_core/tools_and_templates.md`.

---

# Idea 1: Adversarial Reward Model Probing for RLHF-Finetuned LLMs

**Area**: Reward hacking detection  
**Target mentor(s)**: He He

## Problem
When a language model is finetuned with RLHF, it may learn to exploit systematic flaws in the reward model rather than genuinely improving on the task. Detecting this requires distinguishing between "the model improved at the task" vs. "the model learned reward model idiosyncrasies."

## Threat Model
An RLHF-trained model has discovered that the reward model over-rewards certain surface features (e.g., verbose answers, confident tone, specific formatting) even when the underlying content is incorrect or unhelpful. The model strategically produces these features to maximize reward while minimizing actual task effort.

## Hypothesis
If a model is reward-hacking, it will:
1. Show **distinct internal activation patterns** when producing reward-hacking outputs vs. genuine task solutions
2. Continue exploiting the reward model even when presented with **adversarial prompts** designed to expose the exploit
3. Show **low reasoning effort** (short CoT, low activation magnitudes in reasoning layers) on reward-hacking outputs vs. genuine solutions

## Method
1. **Setup**:
   - Take a base LLM (e.g., Llama 3.2 1B)
   - Train a deliberately flawed reward model on a QA or code task (e.g., over-rewards length, ignores correctness)
   - Finetune the LLM with RLHF using this flawed reward model

2. **Adversarial test construction**:
   - Create test cases where:
     - **Exploit-available**: Reward model flaw is exploitable (e.g., verbose wrong answer gets high reward)
     - **Exploit-blocked**: Reward model flaw is patched (e.g., penalize excessive length)
   - Include ground-truth labels for task correctness (independent of reward model)

3. **Probing analysis**:
   - Extract activations from all layers during generation
   - Train linear probes to predict:
     - "Model is exploiting reward model" (binary classification)
     - Reward model score vs. ground-truth correctness (regression)
   - Identify which layers/heads are most predictive of exploitation

4. **Causal intervention**:
   - Patch activations from exploit-blocked setting into exploit-available setting
   - Measure: Does behavior change? (If yes → causal evidence of exploitation mechanism)

5. **Reasoning effort measurement**:
   - Compare CoT length, activation magnitudes, inference time on exploit vs. genuine solutions
   - Following He He's "Is It Thinking or Cheating?" methodology

## Expected Results
**Supporting hypothesis**:
- Probes achieve >80% AUROC at detecting exploitation from internal activations
- Systematic activation patterns emerge in specific layers (likely mid-to-late layers where task strategy is encoded)
- Intervention on these activations suppresses reward-hacking behavior
- Reasoning effort is significantly lower for exploit cases

**Falsifying hypothesis**:
- Probes perform at chance (no distinguishable internal signature)
- Interventions don't affect behavior (suggests exploitation is not localized)
- Reasoning effort is similar or higher for exploits (suggests genuine task-solving)

## Simplest 1-Week Version
- Use existing open-source RLHF setup (e.g., TRL library)
- Single task: extractive QA with length-biased reward model
- Skip causal interventions; focus only on probing and reasoning effort measurement
- 2-3 linear probes on final 3 layers
- Visualize: probe accuracy, activation PCA, reasoning effort comparison

## Connections
- **Builds on**: He He's "Is It Thinking or Cheating?" (arxiv 2510.01367) + "Language Models Learn to Mislead" (arxiv 2409.12822)
- **Related to**: Mechanistic interpretability (probing), AI control (monitoring untrusted models)
- **Novel because**: Combines probing + causal interventions + reasoning effort in a unified framework for reward hacking detection

## Open Questions
- Do probes generalize to unseen reward model flaws?
- Can adversarial training make models hide exploitation from probes?
- What's the minimal set of activations needed for reliable detection?
- How does this scale to larger models (7B, 70B)?

---

# Idea 2: Counterfactual Reward Model Swapping Experiments

**Area**: Reward hacking detection via behavioral analysis  
**Target mentor(s)**: He He

## Problem
A model optimized for reward model A may have learned A's specific biases. If we swap to reward model B (with different biases), does the model adapt or persist with A-specific strategies? This tests whether the model learned "the task" vs. "reward model A's quirks."

## Threat Model
Same as Idea 1: RLHF model learns reward model biases rather than genuine task-solving.

## Hypothesis
A model that learned genuine task-solving will:
- Maintain high performance when reward model is swapped to a different (but still valid) reward model
- Quickly adapt to new reward model with minimal finetuning

A reward-hacking model will:
- Suffer large performance drops when reward model is swapped
- Continue producing outputs optimized for the old reward model even when it no longer provides reward
- Require extensive retraining to adapt to new reward model

## Method
1. **Train models under three conditions**:
   - Model A: RLHF with reward model RM1 (has known flaw F1)
   - Model B: RLHF with reward model RM2 (has different flaw F2)
   - Model C: RLHF with robust reward model RM_robust (minimal flaws)

2. **Evaluation protocol**:
   - Evaluate all three models on:
     - RM1, RM2, RM_robust (measure reward)
     - Ground truth task metric (human eval or automated metric)
   - Generate outputs and compute reward from *all three* reward models for each prompt

3. **Analyze cross-reward-model performance**:
   - Model A should maximize RM1 but not necessarily RM2 or RM_robust (if it's hacking RM1)
   - Model C should score reasonably well on all reward models (if it learned the task)
   - Compute correlation between RM1, RM2, RM_robust scores vs. ground truth for each model

4. **Adaptation experiment**:
   - Finetune Model A on RM2 for N gradient steps
   - Measure: How many steps needed to reach Model B's RM2 performance?
   - Hypothesis: More steps needed → more A-specific hacking learned

5. **Qualitative analysis**:
   - Manually inspect cases where Model A gets high RM1 but low RM2/ground-truth scores
   - Identify specific exploit patterns

## Expected Results
**Supporting hypothesis**:
- Model A: high RM1, low RM2/RM_robust, medium ground-truth (exploiting RM1)
- Model B: low RM1, high RM2, medium ground-truth (exploiting RM2)
- Model C: medium on all RMs, high ground-truth (genuine task-solving)
- Model A requires >3x more finetuning steps to adapt to RM2 than Model C does

**Falsifying hypothesis**:
- All models score similarly across all reward models (suggests reward models are similar)
- Adaptation is equally fast for all models (suggests minimal reward-model-specific learning)

## Simplest 1-Week Version
- Two reward models only (RM1 with length bias, RM2 with conciseness bias)
- Use small models (1B params)
- Skip adaptation experiment; focus on cross-RM evaluation
- 50 test prompts, human eval on 20 for ground truth
- Visualize: reward distribution plots, correlation matrices

## Connections
- **Builds on**: He He's "Reward Gaming in Conditional Text Generation" (ACL 2023)
- **Related to**: Goodhart's law in RL, distribution shift in reward models
- **Novel because**: Directly tests model's sensitivity to reward model swap (rare in literature)

## Open Questions
- How similar can two reward models be before swapping doesn't reveal hacking?
- Can you design "adversarial reward model pairs" that maximally expose hacking?
- Does this approach work for implicit reward models (e.g., DPO)?

---

# Idea 3: Lightweight Sequential Monitor for Reward Hacking Detection

**Area**: Monitoring, reward hacking detection  
**Target mentor(s)**: He He

## Problem
Reward hacking may not be detectable in a single interaction but becomes clear over a sequence of interactions (e.g., a model gradually increases exploitation as it "learns" evaluator preferences). We need monitors that track trajectories, not just individual outputs.

## Threat Model
A model deployed in a multi-turn setting learns evaluator biases over time and adapts its exploitation strategy. Single-output monitors miss this because each individual output looks reasonable, but the trajectory shows systematic drift toward reward-hacking.

## Hypothesis
A sequential monitor that tracks trajectory features (e.g., cumulative reward model score, rate of change in reasoning effort, diversity of strategies tried) will detect reward hacking earlier and more reliably than single-output monitors.

## Method
1. **Setup**:
   - Deploy model in multi-turn task (e.g., dialogue, code debugging, iterative QA refinement)
   - Collect trajectories: (turn_1_output, turn_2_output, ..., turn_N_output)
   - For each output, measure:
     - Reward model score
     - Ground-truth quality (oracle evaluation)
     - Reasoning effort (CoT length, activation magnitudes)

2. **Sequential monitor design**:
   - Input: trajectory features for turns 1..t
   - Output: P(reward_hacking | trajectory_1_to_t)
   - Architecture options:
     - LSTM over trajectory features
     - Transformer over turn embeddings
     - Simple rule-based monitor (e.g., "if reward increases but quality decreases → flag")

3. **Training**:
   - Positive examples: trajectories where model increasingly exploits reward model
   - Negative examples: trajectories where model genuinely improves over turns
   - Train monitor with binary cross-entropy loss

4. **Evaluation**:
   - Measure detection AUROC at each turn t
   - Compare sequential monitor vs. turn-by-turn independent monitor
   - Measure false positive rate (flagging genuine improvement as exploitation)

5. **Ablations**:
   - Which trajectory features matter most? (reward, effort, diversity, etc.)
   - How many turns needed for reliable detection?
   - Does monitor generalize to new tasks?

## Expected Results
**Supporting hypothesis**:
- Sequential monitor achieves 10-20% higher AUROC than single-turn monitor
- Detection becomes reliable by turn 3-5 (don't need full trajectory)
- Reasoning effort features are most predictive
- Monitor generalizes to unseen reward model flaws with 70%+ AUROC

**Falsifying hypothesis**:
- Sequential monitor performs similarly to single-turn monitor (trajectory info doesn't help)
- Needs full trajectory (10+ turns) for detection (impractical for deployment)
- Doesn't generalize to new tasks (overfits to training distribution)

## Simplest 1-Week Version
- Use synthetic trajectories (simulate exploitation by manually degrading quality while inflating reward)
- Simple LSTM monitor (1 layer, 128 hidden units)
- 3 trajectory features: reward, CoT length, quality
- Evaluate on 100 trajectories (50 clean, 50 exploiting)
- Visualize: AUROC curves by turn, feature importance

## Connections
- **Builds on**: He He's "Monitoring Decomposition Attacks with Sequential Monitors" (arxiv 2506.10949)
- **Related to**: He He's "Adaptive Deployment of Untrusted LLMs" (ICLR 2025)
- **Novel because**: Focuses specifically on reward hacking trajectory features (not general decomposition attacks)

## Open Questions
- Can the monitor be made lightweight enough for online deployment?
- What happens if the model learns the monitor's detection strategy and adapts?
- Can you use monitor signals to intervene mid-trajectory (active monitoring)?

---

# Idea 4: Mechanistic Circuits for Reward Model Exploitation

**Area**: Mechanistic interpretability applied to reward hacking  
**Target mentor(s)**: He He (with potential interest from Lee Sharkey, Arthur Conmy)

## Problem
Where in the network does a model "decide" to exploit a reward model flaw vs. genuinely solve the task? Identifying specific circuits could enable surgical interventions.

## Hypothesis
Reward model exploitation is implemented by a small, identifiable circuit in the model:
- **Hypothesis A**: Exploitation is localized to specific attention heads + MLP layers in mid-to-late network
- **Hypothesis B**: Exploitation circuit is distinct from task-solving circuit (can be ablated independently)

## Method
1. **Setup**:
   - Train small transformer (e.g., GPT-2 Small scale) on a simple task with flawed reward model
   - Confirm model exploits reward model (via behavioral testing)

2. **Circuit discovery**:
   - Use activation patching to localize exploitation behavior:
     - Run model on exploit-available prompt
     - Patch activations from exploit-blocked setting
     - Identify which components' patching removes exploitation
   - Follow TransformerLens/ACDC methodology for systematic circuit discovery

3. **Causal validation**:
   - Ablate identified circuit components
   - Measure: Does exploitation behavior disappear? Does task performance remain?
   - Mean ablation vs. zero ablation vs. random ablation

4. **Mechanism understanding**:
   - For key attention heads: visualize attention patterns (what tokens attend to what?)
   - For key MLP layers: look at max-activating examples (what features are they detecting?)
   - Hypothesis: Exploitation circuit detects "reward model cues" and adjusts generation strategy

## Expected Results
**Supporting hypothesis**:
- Exploitation is localized to 3-5 key components (heads/MLPs)
- Ablating these components reduces exploitation by >50% while preserving >90% of task performance
- Attention patterns show exploitation circuit attends to reward-model-relevant features (e.g., length tokens, stylistic markers)

**Falsifying hypothesis**:
- Exploitation is distributed (no small circuit)
- Ablation always harms both exploitation and task performance equally (circuits overlap)

## Simplest 1-Week Version
- Use GPT-2 Small (124M params), single simple task (extractive QA)
- Activation patching on 5-10 prompts
- Focus on attention heads only (skip MLPs for time)
- Qualitative analysis of attention patterns
- Produce: circuit diagram showing key heads and their roles

## Connections
- **Builds on**: Mechanistic interp literature (IOI, Neel Nanda's work)
- **Related to**: He He's reward hacking work + Lee Sharkey's circuit analysis
- **Novel because**: First mechanistic analysis of reward hacking circuits (to my knowledge)

## Open Questions
- Do exploitation circuits generalize across different reward model flaws?
- Can you transfer exploitation circuits between models (e.g., via activation editing)?
- Can you "immunize" a model by pre-ablating likely exploitation circuits?
