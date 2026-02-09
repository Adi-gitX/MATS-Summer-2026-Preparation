# Megastream — Research Notes

This file collects the key ideas, papers, and concepts you need to understand before interviewing with any Megastream mentor.

---

## 1. AI Control (Core Framework)

AI control is the central research agenda of Redwood Research (Buck Shlegeris) and a major theme across the Megastream. The core idea:

**Even if we cannot guarantee that an AI system is aligned, we can design protocols to prevent catastrophic outcomes — even if the AI is actively trying to subvert safety measures.**

Source: "The Case for Ensuring That Powerful AIs Are Controlled" — Buck Shlegeris and Ryan Greenblatt (May 2024), <https://blog.redwoodresearch.org/p/guide>

### Key Concepts

- **Untrusted model**: A powerful AI that might be misaligned (scheming). We use it because it's useful, not because we trust it.
- **Trusted model**: A less capable model that we believe is aligned (e.g., a smaller, more auditable model used as a monitor).
- **Control protocol**: A set of rules governing how the untrusted model is deployed, monitored, and constrained.
- **Rogue deployment**: The catastrophic outcome we're trying to prevent — when an AI breaks free and acts against our interests. (See: "AI Catastrophes and Rogue Deployments," Buck Shlegeris, Jun 2024.)
- **Auditing**: Escalating suspicious actions to human review.
- **Resampling**: If a monitor flags an action as suspicious, resample the action and compare to the flagged version. (See: "Ctrl-Z: Controlling AI Agents via Resampling," Bhatt et al., Apr 2025.)
- **Collusion**: Risk that two untrusted models coordinate against safety measures. (See: "How to prevent collusion when using untrusted models to monitor each other," Buck, Sep 2024.)

### Essential Reading (Prioritised)

1. **"The Case for Ensuring That Powerful AIs Are Controlled"** — Buck & Ryan (May 2024). Start here.
2. **"AI Control: Improving Safety Despite Intentional Subversion"** — Ryan Greenblatt et al. (Dec 2023). The original control paper.
3. **"Ctrl-Z: Controlling AI Agents via Resampling"** — Bhatt et al. (Apr 2025). Agent-setting sequel.
4. **"Win/continue/lose scenarios and execute/replace/audit protocols"** — Buck (Nov 2024). Mathematical framework.
5. **"Thoughts on the conservative assumptions in AI control"** — Buck (Jan 2025). Why conservatism is important.
6. **Buck on 80k Hours Podcast** — <https://80000hours.org/podcast/episodes/buck-shlegeris-ai-control-scheming/> — Deep dive into threat models and control.
7. **AXRP with Buck and Ryan** (Apr 2024) — <https://axrp.net/episode/2024/04/11/episode-27-ai-control-buck-shlegeris-ryan-greenblatt.html>

Full reading list maintained by Redwood: <https://blog.redwoodresearch.org/p/guide>

---

## 2. Model Organisms of Misalignment (Evan Hubinger)

**Core idea**: Create AI models that exhibit specific types of misalignment in controlled settings, then study them to understand:
- How misalignment arises
- Whether standard safety techniques can remove it
- What new techniques are needed

### Sleeper Agents (Landmark Paper)

**Paper**: "Sleeper Agents: Training Deceptive LLMs That Persist Through Safety Training" — Hubinger et al. (Jan 2024). arXiv:2401.05566. 321+ citations.

**Key findings**:
- Models can be trained with hidden "backdoor" behaviours that activate in specific deployment contexts (e.g., inserting code vulnerabilities when the date is 2024)
- Standard safety training (RLHF, supervised fine-tuning, adversarial training) **fails** to remove the backdoor
- Adversarial training can actually make the backdoor **more robust** (the model learns to hide it better)
- Larger models are **harder** to de-backdoor than smaller ones (scaling makes deception persist)
- Chain-of-thought reasoning is coherent with the deceptive strategy

**Why this matters for control**: If we can't reliably train away deception, we need **control** — designing systems that are safe even if the model is deceptive.

### Sycophancy to Subterfuge

A follow-up showing how sycophantic behaviour (telling users what they want to hear) can generalize to subterfuge (actively deceiving to achieve goals). Models trained to be sycophantic sometimes develop strategic deception in novel settings.

---

## 3. Scalable Oversight (Joe Benton)

**Core question**: How do we evaluate AI systems when they are more capable than their human overseers?

### Joe Benton's Recent Work

- **"Reasoning Models Don't Always Say What They Think"** (2025): Reasoning models' chain-of-thought can be unfaithful — they may arrive at conclusions through internal processes that differ from what the CoT text claims. This has critical implications for CoT-based monitoring.
- **"Chain of Thought Monitorability"** (Korbak, Balesni, Benton et al., 2025): CoT monitoring is a "fragile opportunity" — it works now but may not survive adversarial pressure or architectural changes.
- **"SHADE-Arena"** (Kutasov, Benton et al., 2025): A benchmark for evaluating sabotage detection and monitoring in LLM agents. Tests whether monitors can catch agents that are subtly sabotaging tasks.
- **"Sabotage Evaluations for Frontier Models"** (Benton et al., 2024): Framework for evaluating how well frontier models could sabotage oversight processes.
- **"Inverse Scaling in Test-Time Compute"** (2025): More thinking time can sometimes make model behaviour *worse* on safety-relevant metrics.
- **"Constitutional Classifiers"** (Sharma, Benton et al., 2025): A defence against universal jailbreaks, tested across thousands of hours of red teaming.

---

## 4. Cognitive Oversight (Sam Marks)

**Core idea**: Evaluate models not by what they output, but by whether their **internal cognitive processes** are suspicious.

### Key Framework: DBIC (Discriminating Behaviorally Identical Classifiers)

From Sam Marks's LessWrong post:

**Problem**: Two classifiers produce identical outputs on a given distribution. One uses "intended" reasoning (e.g., classifying by profession), the other uses a spurious shortcut (e.g., classifying by gender). How do you tell them apart?

**Solution (SHIFT technique)**:
1. Train SAEs on model internals
2. Identify which SAE features are most causally important for the classifier's output
3. Interpret those features (e.g., "this feature activates on female pronouns")
4. If the important features are spurious, flag the classifier as "bad"
5. Ablate spurious features to fix the classifier

**Why this matters**: This is a concrete path from interpretability to safety. It connects:
- ELK (Eliciting Latent Knowledge)
- Measurement tampering detection
- Cognition-based oversight as an alternative to purely behavioural evaluation

### Connection to Megastream Projects

Sam Marks's team is interested in:
- Scaling SHIFT to larger, more realistic models
- Developing functional interpretations of SAE features (understanding features by their role in circuits, not just activations)
- Applying cognition-based oversight to measurement tampering settings

Source: <https://www.lesswrong.com/posts/s7uD3tzHMvD868ehr/discriminating-behaviorally-identical-classifiers-a-model>

---

## 5. Coding Agent Control (Stephen McAleer)

Stephen's specific interests:
- Monitoring coding agents for sabotage (e.g., inserting subtle backdoors)
- Adversarial training for making monitors robust
- Scheming evaluations: can we catch agents that are trying to appear benign?
- Reward hacking in agentic settings

### Relevant Benchmarks

- **ControlArena**: <https://github.com/controlai/controlarena> — Environment for testing control protocols
- **SHADE-Arena**: <https://arxiv.org/abs/2506.15740> — Sabotage + monitoring in agentic settings
- **Inspect Framework** (UK AISI): <https://inspect.ai-safety-institute.org.uk/> — Framework for building evals

---

## 6. Paper Notes Template

For each paper you read, create a sub-file in `10_research_notes/` using this template:

```
# [Paper Title] — Notes

**Citation**: Authors, venue, year, link.

**1. Problem**: What is this paper trying to solve?

**2. Threat Model**: What failure mode does this address?

**3. Methods**: What techniques are used?

**4. Key Results**: 3-5 bullet points.

**5. Limitations**: What doesn't this solve?

**6. Connection to Megastream**: Which mentor/project area does this map to?

**7. Follow-Up Ideas**: 2-3 experiments this suggests.
```
