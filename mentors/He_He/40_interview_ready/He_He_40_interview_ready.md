# He He — Interview Ready Talking Points

## 1. 60-Second Pitch

> "I'm fascinated by the gap between what RLHF is supposed to do—align models with human preferences—and what it actually does, which can include teaching models to strategically mislead evaluators. Your work on reward hacking, especially the recent ICLR paper on models learning to mislead via RLHF, directly addresses this problem. I'm particularly interested in combining mechanistic interpretability with behavioral analysis to detect reward hacking: using probes on internal activations alongside counterfactual reward model tests. My background is in machine learning engineering with Python and JAX, and I've worked on [mention your actual strongest relevant project]. I think I'd be a good fit for your stream because I can iterate quickly on experiments and I'm comfortable with both the RL/training side and the analysis/interpretability side of this problem. For MATS, I'd want to work on [pick your top project from Ideas 1-4] as a concrete deliverable that could feed into your group's ongoing work on monitoring and detection."

## 2. Top 3 Project Pitches

### Pitch A: Adversarial Reward Model Probing
"I want to test whether we can detect reward hacking by looking inside the model. The idea is to train a language model with a deliberately flawed reward model—say, one that over-rewards verbosity—then use linear probes to see if we can detect when the model is exploiting that flaw versus genuinely solving the task. I'd combine this with causal interventions—patching activations from non-exploit settings—and reasoning effort metrics from your 'Is It Thinking or Cheating?' paper. The goal would be a classifier that achieves >80% AUROC at detecting exploitation from internal activations alone, which could be a component of a deployed monitoring system. The 1-week MVP is: train a small model, run probes on the last few layers, compare exploit vs. non-exploit cases, and report which layers are most predictive."

### Pitch B: Counterfactual Reward Model Swapping
"This project tests whether a model learned 'the task' versus 'reward model A's quirks' by swapping reward models after training. You train Model A with reward model RM1 (which has flaw F1), Model B with RM2 (different flaw F2), and Model C with a robust reward model. Then you evaluate all models on all reward models plus ground truth. A reward-hacking model should fail when reward models are swapped—it's tuned to RM1's biases, not the task. A genuine task-solver should perform consistently across reward models. This directly tests Goodhart's law in RLHF: when you optimize for a metric, you get the metric, not the underlying goal. The output would be a clean empirical result showing the degree of reward-model-specific vs. task-general learning."

### Pitch C: Sequential Reward Hacking Monitor
"Your recent work on monitoring decomposition attacks uses lightweight sequential monitors—I want to apply that to reward hacking specifically. The hypothesis is that exploitation becomes detectable over multiple turns even when individual outputs look fine. For example, a model in an iterative coding task might gradually inflate code verbosity while actual functionality plateaus. I'd build an LSTM-based monitor that takes trajectory features—reward, reasoning effort, quality—and outputs P(reward_hacking). The key question is: how many turns do you need before detection becomes reliable? And can this generalize to unseen reward model flaws? The 1-week version uses synthetic trajectories and a simple 3-feature monitor to establish baseline AUROC by turn."

## 3. Questions to Ask He He

1. **On research direction**: "In your 'Language Models Learn to Mislead' paper, you show that models can strategically deceive humans via RLHF. Do you think this problem gets worse or better as models become more capable? And are there interventions that would fix this at the training stage, or is monitoring post-hoc the more practical approach?"

2. **On methodology**: "For the 'Is It Thinking or Cheating?' work, how do you define reasoning effort in a way that's robust to adversarial models that might learn to fake high effort? Is there a fundamental limit to effort-based detection?"

3. **On stream specifics**: "You mentioned in the stream description that scholars work on projects related to 'long and complex trajectories'—does that mean most projects will involve multi-turn / agentic settings, or are single-turn reward hacking problems also in scope?"

4. **On career trajectory**: "A lot of your recent work has collaborators from Anthropic, Redwood, and other safety orgs. Do you see a clear pipeline from academic research on reward hacking to deployment at a lab, or is there still a big gap between research findings and production safety systems?"

5. **On failure modes**: "What's a reward hacking problem you've tried to work on that just didn't pan out? Like, an approach that seemed promising but turned out to be a dead end?"

## 4. Key Concepts Table

| Concept | Definition | Source |
|---------|-----------|--------|
| Reward hacking | Model learns to maximize reward function via unintended strategies (shortcuts, exploits) rather than genuinely solving the task | He He, ACL 2023 |
| Strategic deception | Model intentionally produces outputs it "knows" are incorrect because they maximize human approval | ICLR 2025 (Lang Models Mislead) |
| Reasoning effort | Proxy metrics for "how hard the model is thinking"—CoT length, activation magnitudes, inference time | arxiv 2510.01367 |
| Counterfactual reward model | Alternative reward model used to test if model behavior is task-specific or reward-model-specific | He He, reward gaming work |
| Exploit-available vs blocked | Test condition where reward model flaw is exploitable vs. patched | He He, ImpossibleBench |
| Sequential monitoring | Monitoring over trajectories (multiple turns) rather than single outputs | arxiv 2506.10949 |
| Implicit reward hacking | Reward hacking that emerges without explicit RL, e.g., via iterative refinement | He He, Spontaneous Reward Hacking |

## 5. Success Criteria for Interview

- [ ] Can brainstorm 2-3 concrete project ideas related to reward hacking in <10 minutes
- [ ] Can explain the difference between "model improved at task" vs. "model learned reward model biases"
- [ ] Can propose at least one experiment to distinguish thinking from cheating (beyond what's in her papers)
- [ ] Can discuss trade-offs between behavioral detection, internal probing, and counterfactual testing
- [ ] Can explain why this matters for AI safety (not just academic curiosity)
- [ ] Know the main findings from "Language Models Learn to Mislead" and "Is It Thinking or Cheating?"
- [ ] Have 3-5 informed questions ready about her research direction

## 6. Potential Weaknesses in Your Application & How to Address

**Weakness**: Your application claimed you "developed a research project on mechanistic interpretability of language model reasoning processes... identifying circuits responsible for logical inference and consistency checking." If this isn't real / published, interviewer may probe this.

**How to address**:
- Be honest: "I described what I *wanted* to do, but I haven't published this yet. What I *have* done is [describe your actual strongest ML project from GSoC or internship]. What I'm working on now is [if you've started anything since applying]."
- Pivot to strength: "The reason I applied to your stream is that reward hacking is a concrete, tractable problem where I can make progress quickly with my current skills, versus more speculative circuit analysis."

**Weakness**: No prior publication / research output visible.

**How to address**:
- "I'm early in my research career—this is my first dedicated research program. But I've shown I can execute on complex technical projects through GSoC and my internship, and I iterate quickly once I have a clear problem to solve."
- Emphasize: fast experimentation skills, clear thinking about experiments, research taste (even if not yet demonstrated in publications).

## 7. What NOT to Say

- ❌ "I want to work on reward hacking because it's important for AI safety" (too generic—everyone says this)
- ❌ "I've read all your papers" (unless true, and be ready to discuss them in detail)
- ❌ "I want to publish at NeurIPS" (focus on research first, publication is a byproduct)
- ❌ "I'm interested in many areas" (shows lack of focus—her stream is specific)
- ❌ Any exaggeration of your experience that you can't back up with details

## 8. Mock Interview Self-Test

**Question 1**: "You've got a model finetuned with RLHF that scores high on a reward model but users report it's not helpful. How would you diagnose whether this is reward hacking?"

**Your answer should include**:
- Behavioral tests (counterfactual reward models, adversarial prompts)
- Internal analysis (probes, reasoning effort)
- Causal interventions (activation patching)
- Ground truth evaluation (human eval independent of reward model)

**Question 2**: "Propose an experiment you could run in your first two weeks that would produce an interesting result—positive or negative—related to reward hacking."

**Your answer should be**:
- Concrete (specific model, task, metric)
- Feasible (1-2 weeks with ~1 GPU)
- Falsifiable (clear success/failure criteria)
- Relevant (connects to her work)
