# Anthropic/OpenAI Megastream — MATS Summer 2026

## 1. What the Megastream Is

The Megastream is a **coalition of mentors** from Anthropic, Redwood Research, and OpenAI who share a single application, co-mentor projects, and share infrastructure. By applying to this stream, you are considered for **all** Megastream mentors simultaneously. You can indicate particular mentors you are interested in working with.

**Source**: <https://www.matsprogram.org/stream/megastream>

### Research Areas Covered

- AI control (preventing catastrophic outcomes from misaligned AI)
- Scalable oversight (evaluating AI behaviour beyond human capacity)
- Model organisms (building and studying models that exhibit alignment failures)
- Model internals (interpretability applied to safety)
- Model welfare (moral status and wellbeing of AI systems)
- Security (adversarial ML, cybersecurity evals, real-world attacks)
- Chain-of-thought monitoring and faithfulness
- Deception detection and alignment faking
- Reward hacking and agent monitoring
- Sabotage evaluations

### How It Works (Structure)

1. **Application**: Single shared application for the entire Megastream. You indicate mentor preferences.
2. **Project Pitch Session**: At program start, dozens of researchers from Anthropic, Redwood, OpenAI, and other AI safety orgs pitch projects they want scholars to work on.
3. **Trial Week (~1 week)**: Scholars trial and de-risk projects, explore options.
4. **Preference Submission**: Scholars submit project preferences.
5. **Assignment (Week 2)**: Scholars are matched to projects. The primary mentor is whoever pitched the project. Co-mentors may join.
6. **Execution (Weeks 2–10)**: Weekly meetings with primary mentor. Some projects have daily standups among scholars. Co-mentors attend as needed.
7. **Post-MATS**: Scholars frequently receive continued funding and mentorship to finish projects, often leading to (co-)first-author papers.

### Career Outcomes

People in this stream often end up in long-term research positions at:
- **Anthropic** (Alignment Science, Frontier Red Team, Safeguards)
- **Redwood Research**
- **OpenAI** (Safety Team)

This is one of the **highest-placement streams** in MATS.

### What They Look For

In their own words: **"Generally someone who can run a lot of experiments quickly."**

Core qualities:
- Strong ML engineering skills (PyTorch, fast experiment iteration)
- Ability to work independently and in teams
- Familiarity with the AI control / alignment literature
- Research taste: ability to identify which experiments are informative
- Speed: executing fast is highly valued across all Megastream mentors

---

## 2. The Mentors

### 2.1 Ethan Perez (Anthropic)
**Links**: [Web](https://ethanperez.net) | [GH](https://github.com/ethanjperez) | [X](https://twitter.com/EthanJPerez)

**Role**: Leads the adversarial robustness team at Anthropic.

**Research focus**: AI control, adversarial robustness, and other areas of AI safety research. Previously led work on sleeper agents, red-teaming language models with language models, AI safety via debate, and demonstrating unfaithfulness in chain-of-thought reasoning.

**Key achievements**:
- Co-developed Retrieval-Augmented Generation (RAG)
- Best paper award at ICML 2024 for work showing debating with more persuasive LLMs leads to more truthful answers
- Led Sleeper Agents paper (training deceptive LLMs that persist through safety training)

**Website**: <https://ethanperez.net>

---

### 2.2 Fabien Roger (Anthropic)
**Links**: [GH](https://github.com/FabienRoger) | [LI](https://www.linkedin.com/in/fabien-roger-29243a1b9)

**Role**: AI safety researcher at Anthropic; previously Redwood Research.

**Research focus**: AI control and dealing with alignment faking. Projects involve chain-of-thought monitoring, scheming detection, red-teaming mitigations, data poisoning defense.

**Stream structure**: Team-based (2-3 scholars per project). Fast-paced with regular deadlines. Projects come from a predefined list (you will NOT work on your own idea).

**Key quality he values**: Strong ML engineering + good communication and teamwork.

---

### 2.3 Joe Benton (Anthropic)
**Links**: [Web](https://joejbenton.com) | [X](https://twitter.com/JoeJBenton) | [GH](https://github.com/JoeJBenton)

**Role**: Helps manage the scalable oversight team at Anthropic's Alignment Science division.

**Research focus**: Scalable oversight, chain-of-thought monitoring, control evaluations, model organisms of misalignment.

**Background**: PhD in Statistics at Oxford (theory of diffusion models, supervised by Arnaud Doucet). Previously worked with the UK Frontier AI Taskforce (now UK AI Safety Institute).

**Key recent publications** (from <https://joejbenton.com/research/>):
- *Reasoning Models Don't Always Say What They Think* (arXiv:2505.05410, 2025) — with Yanda Chen, Ansh Radhakrishnan, Ethan Perez, Sam Bowman, et al.
- *SHADE-Arena: Evaluating Sabotage and Monitoring in LLM Agents* (arXiv:2506.15740, 2025) — with Kutasov, Sun, Sleight, Buck Shlegeris, et al.
- *Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety* (arXiv:2507.11473, 2025) — with Korbak, Balesni, Barnes, Bengio, et al.
- *Inverse Scaling in Test-Time Compute* (arXiv:2507.14417, 2025)
- *Sabotage Evaluations for Frontier Models* (arXiv:2410.21514, 2024) — with Misha Wagner, Cem Anil, Ethan Perez, Buck Shlegeris, et al.
- *Many-shot Jailbreaking* (NeurIPS 2024) — with Cem Anil, Esin Durmus, Mrinank Sharma, et al.
- *Constitutional Classifiers: Defending against Universal Jailbreaks* (arXiv:2501.18837, 2025)
- *Teaching Models to Verbalize Reward Hacking in Chain-of-Thought Reasoning* (arXiv:2506.22777, 2025)
- *Optimizing AI Agent Attacks With Synthetic Data* (arXiv:2511.02823, 2025)
- *Evaluating Control Protocols for Untrusted AI Agents* (arXiv:2511.02997, 2025)

---

### 2.4 Buck Shlegeris (Redwood Research)
**Links**: [GH](https://github.com/bshlgrs) | [Web](https://redwoodresearch.org)

**Role**: Founder and CEO of Redwood Research.

**Research focus**: AI control — the idea that even if we can't guarantee AI alignment, we can design systems to prevent catastrophic outcomes from misaligned AI. Treats the problem like an insider threat in security.

**Key concept**: AI control means designing safety mechanisms that work **even if the AI is actively trying to subvert them**.

**Key publications and posts** (from <https://blog.redwoodresearch.org/p/guide>):
- *The Case for Ensuring That Powerful AIs Are Controlled* (May 2024) — foundational essay
- *AI Control: Improving Safety Despite Intentional Subversion* (Ryan Greenblatt et al., Dec 2023) — the original control paper
- *Ctrl-Z: Controlling AI Agents via Resampling* (Aryan Bhatt et al., Apr 2025) — sequel, agent setting
- *Win/continue/lose scenarios and execute/replace/audit protocols* (Nov 2024)
- *Thoughts on the conservative assumptions in AI control* (Jan 2025)
- *How to prevent collusion when using untrusted models to monitor each other* (Sep 2024)
- *Catching AIs Red-Handed* (May 2024)
- *Alignment Faking in Large Language Models* (Ryan Greenblatt et al., Dec 2024)

**Essential listening**: 80,000 Hours Podcast with Buck (Apr 2025) — <https://80000hours.org/podcast/episodes/buck-shlegeris-ai-control-scheming/>

---

### 2.5 Evan Hubinger (Anthropic)
**Links**: [X](https://twitter.com/EvanHub) | [GH](https://github.com/evhub)

**Role**: Leads Alignment Stress-Testing at Anthropic.

**Research focus**: Model organisms of misalignment — creating AI models that exhibit various types of misalignment, and studying them to understand how the misalignment occurs and whether it can be removed.

**Landmark paper**: *Sleeper Agents: Training Deceptive LLMs That Persist Through Safety Training* (arXiv:2401.05566, Jan 2024, 321+ citations). Key findings:
- Trained models with hidden backdoor behaviours that activate in specific contexts
- Standard safety training (RLHF, adversarial training) **fails to remove** the backdoor
- Adversarial training sometimes **increases** backdoor robustness instead of reducing it
- Model scaling makes deception **harder**, not easier, to remove

**AXRP Interview**: <https://axrp.net/episode/2024/12/01/episode-39-evan-hubinger-model-organisms-misalignment.html>

---

### 2.6 Sam Marks (Anthropic)

**Role**: Leads the Cognitive Oversight subteam of Anthropic's Alignment Science team.

**Research focus**: Overseeing AI systems based not on input/output behaviour, but on whether there's anything suspicious about the **cognitive processes** underlying those behaviours. Specifically:
- Detecting when language models are lying (including when hard to tell from I/O alone)
- Both white-box (interpretability) and black-box (interrogation) techniques
- Cognition-based oversight: evaluating models by their internal reasoning, not just outputs

**Key post**: "Discriminating Behaviorally Identical Classifiers" — <https://www.lesswrong.com/posts/s7uD3tzHMvD868ehr/discriminating-behaviorally-identical-classifiers-a-model>

**Core concept — DBIC (Discriminating Behaviorally Identical Classifiers)**:
- Given two classifiers that produce identical outputs on a distribution, determine which one is "good" (using intended reasoning) vs. "bad" (using spurious features)
- Uses SAE-based techniques (SHIFT) to identify which internal features drive decisions
- This connects ELK (Eliciting Latent Knowledge) and measurement tampering to concrete interpretability experiments

---

### 2.7 Micah Carroll (OpenAI)
**Links**: [Web](https://micahcarroll.github.io/) | [GH](https://github.com/micahcarroll)

**Role**: Member of Technical Staff on OpenAI's safety team.

**Research focus**: AI deception, scalable oversight, and monitorability. On leave from a PhD at UC Berkeley focused on AI alignment with changing and influenceable humans. Worked on AI manipulation emergent from RL training and effects of algorithmic choices in recommender systems.

---

### 2.8 Nicholas Carlini (Anthropic)
**Links**: [Web](https://nicholas.carlini.com) | [GH](https://github.com/carlini)

**Role**: Researcher at the intersection of machine learning and computer security at Anthropic.

**Research focus**: What bad things you can do with, or do to, language models. He "likes to break things."

---

### 2.9 Sam Bowman (Anthropic)
**Links**: [X](https://twitter.com/sleepinyourhat) | [GH](https://github.com/sleepinyourhat) | [Web](https://cims.nyu.edu/~sbowman/)

**Role**: Leads a research group on AI alignment and welfare at Anthropic. On leave from NYU as Associate Professor of Computer Science and Data Science.

**Research focus**: AI alignment and welfare, with a particular focus on evaluation. Has been studying neural network language models since 2012.

---

### 2.10 Kyle Fish (Anthropic)

**Role**: Works on model welfare at Anthropic.

**Background**: Previously co-founded Eleos AI Research, Telis Bioscience, and Alvea.

---

### 2.11 Stephen McAleer (Anthropic)
**Links**: [Web](https://www.stephenmcaleer.com) | [GH](https://github.com/stephen-mcaleer)

**Role**: Member of Technical Staff on the Alignment Science team at Anthropic.

**Background**: Postdoc at CMU with Tuomas Sandholm. PhD at UC Irvine with Pierre Baldi. Internships at Intel Labs and DeepMind. BA in Mathematics and Economics from Arizona State University (2017).

**Projects he is interested in**:
- Control/monitoring for coding agents
- Scalable oversight for agent alignment
- Scheming evaluations and mitigations
- Adversarial training for robust monitors / reward models
- Reward hacking / deception in agents

---

## 3. Why You Would Pick the Megastream

- **Broadest scope**: covers AI control, scalable oversight, model organisms, interpretability, security, welfare — you don't have to choose one narrow area
- **Highest placement rate**: scholars regularly go to Anthropic, Redwood, and OpenAI after MATS
- **Publication track**: most projects lead to (co-)first-author papers
- **Multiple mentors**: you're considered for all Megastream mentors simultaneously
- **Post-MATS funding**: scholars frequently receive continued funding and mentorship

---

## 4. Reference Links

- Megastream page: <https://www.matsprogram.org/stream/megastream>
- MATS Summer 2026 all streams: <https://www.matsprogram.org/program/summer-2026>
- Joe Benton's research: <https://joejbenton.com/research/>
- Ethan Perez's website: <https://ethanperez.net>
- Sam Marks's Cognitive Oversight post: <https://www.lesswrong.com/posts/s7uD3tzHMvD868ehr/discriminating-behaviorally-identical-classifiers-a-model>
- Redwood Research reading list: <https://blog.redwoodresearch.org/p/guide>
- Redwood Research substack: <https://redwoodresearch.substack.com>
- Buck on 80k Hours: <https://80000hours.org/podcast/episodes/buck-shlegeris-ai-control-scheming/>
- AXRP on Evan Hubinger: <https://axrp.net/episode/2024/12/01/episode-39-evan-hubinger-model-organisms-misalignment.html>
- Sleeper Agents paper: <https://arxiv.org/abs/2401.05566>
