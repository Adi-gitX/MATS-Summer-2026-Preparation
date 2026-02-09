# 🗓️ MATS Summer 2026 — Roadmap & Daily Plan

> **Current phase**: Additional Evaluations (Late Jan → March)
> **Decision date**: Early April 2026
> **Daily commitment**: 4–6 hours/day
> **Single highest-leverage activity**: Research brainstorming practice

---

## ⏰ Daily Routine Template

Use this every single day. Adjust time blocks to your schedule.

```
┌─────────────────────────────────────────────────────────┐
│  MORNING BLOCK (2 hours) — Research Reading              │
│  • Read 1 paper or blog post from today's reading list   │
│  • Take notes using the one-pager template               │
│  • Extract: key claims, methods, open questions           │
├─────────────────────────────────────────────────────────┤
│  AFTERNOON BLOCK (2–3 hours) — Brainstorming + Skills    │
│  • 30 min: Timed brainstorm exercise (details below)     │
│  • 60 min: Technical skills (ARENA/TransformerLens/code) │
│  • 60 min: Write up 1 research idea (use idea template)  │
├─────────────────────────────────────────────────────────┤
│  EVENING BLOCK (1 hour) — Review + Planning              │
│  • Review today's notes, refine ideas                    │
│  • Update mentor folders with new material               │
│  • Plan tomorrow's reading + brainstorm topic            │
└─────────────────────────────────────────────────────────┘
```

### Daily Brainstorm Exercise Protocol

Every day, do this **timed exercise** (the single most important activity):

1. **Pick a mentor** from the rotation schedule below
2. **Read their stream description** (2 min)
3. **Set a 10-minute timer**
4. **Write down**:
   - 3 concrete research questions in their area
   - For each: hypothesis → experiment design → expected results if true vs. false → limitations → simplest 1-week version
5. **Review** (5 min): Which ideas were concrete enough? Where did you get stuck?
6. **Log** the best idea in that mentor's `20_my_ideas/` folder

---

## 📅 Week-by-Week Plan

### Phase 1: Foundation (Week of Feb 9–15)

**Goal**: Cover core reading across both tracks. Get brainstorming muscle warmed up.

#### Day 1 (Mon Feb 9) — Megastream + AI Control Foundations
- **Read**: [Megastream page](https://www.matsprogram.org/stream/megastream) — understand all sub-mentors (Ethan Perez, Buck Shlegeris, Evan Hubinger, Fabien Roger, Joe Benton, Sam Bowman, etc.)
- **Read**: Joe Benton's research page — skim his recent papers: [Sabotage Evaluations](https://arxiv.org/abs/2410.21514), [Reasoning Models Don't Always Say What They Think](https://arxiv.org/abs/2505.05410), [SHADE-Arena](https://arxiv.org/abs/2506.15740)
- **Brainstorm topic**: "How would you detect if a coding agent is sabotaging a codebase while appearing helpful?"
- **Skills**: Install TransformerLens. Load GPT-2 Small. Run a basic activation extraction.

#### Day 2 (Tue Feb 10) — Neel Nanda Deep Dive
- **Read**: [Neel's Research Directions post](https://www.alignmentforum.org/posts/qGKq4G3HGRcSBc94C/mats-applications-research-directions-i-m-currently-excited) — ALL 6 directions
- **Read**: [Neel's MATS 10.0 FAQ](https://www.scribd.com/document/992149499/Neel-Nanda-MATS-10-0-Stream-Admissions-Procedure-FAQ)
- **Read**: [Neel's blog — work task advice](https://www.neelnanda.io/blog/mats-apps-9)
- **Key insight**: Since mid-2024, Neel shifted from ambitious mech interp to pragmatic approaches. Less basic science, more applied interp and model biology. He now thinks SAEs are overrated relative to simpler methods.
- **Brainstorm topic**: "Pick a thinking model behavior (e.g., r1 distilled Qwen 1.5B). What's a tractable mech interp question about its CoT?"
- **Skills**: ARENA 1.1 — start building a transformer from scratch

#### Day 3 (Wed Feb 11) — Compute Governance & Janet Egan
- **Read**: [Computing Power & AI Governance (GovAI)](https://cdn.governance.ai/Computing_Power_and_the_Governance_of_AI.pdf) — Sections 1–3
- **Read**: [Egan & Heim — IaaS chip access paper](https://cdn.governance.ai/Accessing_Controlled_AI_Chips_via_Infrastructure-as-a-Service.pdf)
- **Listen**: [Lennart Heim on Compute Governance (80k Hours)](https://80000hours.org/podcast/episodes/lennart-heim-compute-governance/) — at least the first hour
- **Brainstorm topic**: "How could you technically verify that a country's GPU cluster is being used for the workloads they claim?"
- **Skills**: Practice writing a 1-page policy memo on chip export controls

#### Day 4 (Thu Feb 12) — AI 2027 & Daniel Kokotajlo
- **Read**: [AI 2027 Summary](https://ai-2027.com/summary) (required)
- **Read**: [AI 2027 Takeoff Forecast](https://ai-2027.com/research/takeoff-forecast) (Daniel Kokotajlo & Eli Lifland)
- **Read**: [Daniel Kokotajlo's blog post about AI 2027](https://blog.ai-futures.org/p/our-first-project-ai-2027)
- **Key scenarios**: Race branch (AI takeover) vs. Slowdown branch (human oversight preserved). Key decision points include: US compute centralization, CoT monitoring preservation, external researcher oversight.
- **Brainstorm topic**: "What's the most important governance decision point in the AI 2027 scenario, and how could research inform it?"
- **Skills**: Continue ARENA 1.1

#### Day 5 (Fri Feb 13) — Fabien Roger & AI Control
- **Read**: Fabien Roger's AI control papers — chain-of-thought monitoring attacks, alignment faking detection
- **Read**: [Chain of Thought Monitorability paper](https://arxiv.org/abs/2507.11473) (Korbak et al. 2025 — Joe Benton is a coauthor)
- **Read**: [ControlArena documentation](https://github.com/controlai/controlarena) and [Inspect framework](https://inspect.ai-safety-institute.org.uk/)
- **Brainstorm topic**: "How robust is CoT monitoring to a model that learns steganographic encoding? Design an experiment."
- **Skills**: ARENA 1.2 — Intro to Mech Interp with TransformerLens. Understand induction heads.

#### Day 6 (Sat Feb 14) — Lee Sharkey (SPD) & ARC (MSP)
- **Read**: Lee Sharkey's Sparse Probing Decomposition (SPD) paper — understand the framework
- **Read**: [ARC — Competing with Sampling](https://www.alignment.org/blog/competing-with-sampling/) — understand the Matching Sampling Principle (MSP)
  - ARC's goal: outperform random sampling at estimating neural network properties via mechanistic understanding
  - Current progress: random half-spaces ✓, random MLPs ✓ (empirical), trained 2-layer MLPs (in progress)
- **Brainstorm topic**: "How would you extend SPD to a new class of model components?"
- **Skills**: Finish ARENA 1.1 transformer build

#### Day 7 (Sun Feb 15) — Treaty Verification & Mauricio
- **Read**: "Verifying International Agreements on AI" (search arXiv for latest version)
- **Read**: "Review and Recommendations for a Conditional AI Safety Treaty" (arXiv)
- **Read**: [Mauricio's stream page on MATS](https://www.matsprogram.org/program/summer-2026) — understand his 3 project options + "propose your own"
- **Brainstorm topic**: "Design a technical verification mechanism for AI training compute caps in an international treaty."
- **Skills**: Write a 1-page policy memo on AI treaty verification

---

### Phase 2: Deep Dives (Feb 16–28)

**Goal**: Go deep on your top 4–6 mentors. Produce 3–5 concrete research proposals per mentor.

#### Week of Feb 16–22

| Day | Morning (2h) | Afternoon (2–3h) | Evening (1h) |
|-----|-------------|-------------------|---------------|
| Mon | Anthropic Sleeper Agents paper (model organisms for deception) | Brainstorm: Megastream control ideas (3 proposals) | Refine best Megastream idea into elevator pitch |
| Tue | Refusal direction ablation paper + Neel's commentary | Mini-project: make a steering vector for GPT-2 Small | Write up as potential work task approach |
| Wed | Anthropic SAE scaling papers | ARENA 1.3.2 — Sparse Autoencoders | Log SAE-related ideas for Neel's work task |
| Thu | CoT faithfulness papers (Turpin et al., Lanham et al.) | Brainstorm: Fabien Roger ideas (3 proposals) | Write up team-project pitch for Fabien |
| Fri | Buck Shlegeris AI control research agenda (full read) | ARENA 1.4.1 — Activation patching | Practice explaining an experiment design aloud (record yourself) |
| Sat | Janet Egan: deep dive on global data center buildout + TSMC supply chain | Write 1-page policy analysis: "Remote GPU access in China via cloud" | Add to Janet Egan folder |
| Sun | Review all ideas so far. Rank top 3 per mentor. | Mock brainstorm: have someone give you a random AI safety problem, 10 min to brainstorm | Review recording, identify weak spots |

#### Week of Feb 23–28

| Day | Morning (2h) | Afternoon (2–3h) | Evening (1h) |
|-----|-------------|-------------------|---------------|
| Mon | Arthur Conmy: interp evaluation methods, probing, patching, attribution benchmarks | Brainstorm: "How would you test if an interp technique actually works?" (3 proposals) | Log ideas in Arthur Conmy folder |
| Tue | Emergent misalignment papers (Neel supervised this) | Mini-project: probe a small thinking model's CoT faithfulness (r1 distilled Qwen 1.5B) | Document findings |
| Wed | Evals Science stream: read about monitorability, secret loyalties, automatic auditing | Brainstorm: evals-focused ideas (3 proposals) | Cross-reference with Fabien's stream for overlap |
| Thu | Daniel Kokotajlo: re-read AI 2027 with governance lens. List all key decision points. | Write: "What interventions could change outcomes at each decision point?" | Prepare 3 project pitches for Daniel's stream |
| Fri | Mauricio: read all 3 project directions deeply. Draft proposal for "your own project" option | Write treaty verification technical proposal (2 pages) | Finalize in Mauricio folder |
| Sat | **Full mock interview day**: 3 mock sessions with a friend/study partner | Record all sessions. Review. | Note: which follow-up questions stumped you? |

---

### Phase 3: Sharpening & Readiness (Mar 1–31)

**Goal**: Polish top ideas, stay ready for any work test or interview invitation at a moment's notice.

#### Weekly Structure (Mar 1 onwards)

| Activity | Time | Frequency |
|----------|------|-----------|
| Daily brainstorm exercise | 30 min | Every day |
| Read 1 new paper/post in target area | 60 min | Every day |
| Refine top 3 ideas for each priority mentor | 60 min | 3x/week |
| Mock interview with partner | 90 min | 2x/week |
| Write/publish something (LessWrong post, small experiment) | 2 hrs | 1x/week |
| Review & update mentor folders | 30 min | 2x/week |

#### If You Receive a Work Test (e.g., Neel Nanda's)
1. **Drop everything else immediately**
2. **Use the FULL allowed time** (12–20 hours). Do NOT submit early.
3. For Neel's task specifically:
   - Pick a problem from his research directions list that genuinely excites you
   - Use Cursor + Gemini 2.5 Pro for coding (Neel recommends this)
   - Write-up: executive summary (1–3 pages, max 600 words) + graphs
   - Show your work: pivots, dead ends, thought process visible
   - Be skeptical of your own results — analyze critically
   - Quality of problem choice (taste) matters as much as execution

#### If You Receive an Interview Invitation
1. **Identify which mentor** and review their folder in this vault
2. **Prepare 5 concrete research ideas** for their specific area (not just 1)
3. **Practice the brainstorming flow**: problem → hypothesis → experiment → expected results → limitations → simplest version
4. **Prepare 3 thoughtful questions** to ask them
5. **Have a 60-second elevator pitch** for your most exciting idea
6. **Review their most recent work** — check for papers from the last 3 months

---

## 🧠 Brainstorm Topic Bank

Use these for daily practice. Each maps to at least one mentor stream.

### Mechanistic Interpretability (Neel, Arthur, Lee, ARC)
1. "How faithful are reasoning model chains-of-thought? Compare internal activations during CoT generation to CoT token semantics using linear probes."
2. "Can we detect alignment faking by looking at activation patterns that differ between monitored and unmonitored settings?"
3. "Take the diff between a base model and RLHF-tuned model using crosscoders — what do the new directions correspond to?"
4. "Can interp beat a non-interp baseline at detecting prompt injections in a deployed system?"
5. "Study feature absorption in SAEs — can we quantify how much it affects downstream interpretability claims?"
6. "Can we reverse-engineer what a small thinking model (r1 distilled Qwen 1.5B) computes during its chain of thought?"
7. "Design an experiment to test whether SAE latents correspond to 'real' model concepts vs. compression artifacts."
8. "Use activation patching to find the circuit responsible for a specific safety-relevant behavior (e.g., refusal), then test if ablation removes it without degrading capabilities."

### AI Control & Monitoring (Megastream, Fabien, Scalable Oversight, BlackBox)
9. "How robust is CoT monitoring to steganographic encoding? Train a model to hide info in its CoT and measure detection."
10. "Build a control evaluation where a scheming model must accomplish a subtask without being caught by a monitor."
11. "What's the minimum monitor capability needed to make AI control viable? Characterize theoretically."
12. "Can you build a model organism that exhibits reward hacking in an agentic trajectory, and test monitoring approaches?"
13. "Design a red-team attack against constitutional classifiers (Anthropic's defense). What's the attack surface?"
14. "Test inverse scaling in test-time compute — do safety properties degrade with more thinking?"

### Technical Governance (Janet, Mauricio, Daniel K, Nuclear, Federal Insurance)
15. "How could you technically verify that a country's compute cluster is used for claimed workloads? What are attack vectors?"
16. "What data would you need to track AI-caused job displacement in real time? Methodological challenges?"
17. "How should international AI agreements handle training compute vs. inference compute?"
18. "Design a federal insurance mechanism for AI catastrophes. What's the pricing model for unprecedented events?"
19. "Map the decision tree from AI 2027: at which nodes could governance interventions change the outcome?"
20. "Analyze: if China accesses controlled AI chips via IaaS cloud providers, how effective are current export controls?"

### Evals & Forecasting (Evals Science, Epoch, Dangerous Capability Evals)
21. "How do you evaluate whether a model is sandbagging-proof? Create a benchmark for detection."
22. "Create model organisms that exhibit specific failure modes (deceptive alignment, reward hacking) as test beds for oversight."
23. "Design an evaluation for whether a model's chain-of-thought is faithful to its actual computation."
24. "Build a forecasting model for when specific AI capabilities will emerge, based on Epoch AI's compute trend data."

---

## 📋 Neel Nanda's Work Task — Specific Prep Plan

Since this is your highest-stakes single evaluation, here's a dedicated plan:

### What Neel Evaluates (his own words):
| Criterion | What it means | How to show it |
|-----------|--------------|----------------|
| **Taste** | Interesting, relevant problem choice | Pick from his current 6 research directions, not outdated interests |
| **Evidence & Clarity** | Reviewer can follow what you did and why | Clear write-up with logical flow |
| **Thoughtful Skepticism** | Analyze your own results critically | Include null hypotheses, alternative explanations |
| **Technical Depth** | ML coding, experiment design | Working code, clean experiments, good graphs |
| **Communication** | Clear writing, good visualization | Executive summary ≤ 600 words, intuitive graphs |
| **Well Scoped** | Not too broad, not rabbit-holed | One clear question, answered thoroughly |
| **Show Your Work** | Thought process visible, pivots explained | Document dead ends, explain decisions |
| **Creativity** | Novel angles, original experiments | Surprise him with something new |
| **Practicality** | Hands dirty, running code | Show real results from real models |

### Neel's Current Hot Areas (pick from these):
1. **Understanding thinking models** — r1 distilled Qwen 1.5B is tractable. We know almost nothing about reasoning model internals.
2. **SAE fundamental problems** — Feature absorption, whether SAEs learn "right" concepts, whether interpretations are correct. Fix them or show they can't be fixed.
3. **Model diffing** — What changes during finetuning? Crosscoders between base and finetuned models.
4. **Safety-relevant behavior** — Alignment faking, user modeling, deception, emergent misalignment in real models.
5. **Being useful** — Beat non-interp baselines with interp tools in a fair fight.
6. **Testing fundamental assumptions** — Do the scientific assumptions behind mech interp actually hold?

### Execution Plan (12–20 hours):
```
Hours 1–2:   Problem selection. Read Neel's research directions again.
             Pick ONE specific, well-scoped question.
Hours 3–8:   Core experiments. Use Cursor + Gemini 2.5 Pro.
             Get TransformerLens working. Run experiments. Get results.
Hours 9–12:  Analysis & skepticism. What do results mean?
             Alternative explanations? Null hypothesis tests?
Hours 13–16: Write-up. Executive summary first (600 words max).
             Then full write-up with graphs. Make graphs GOOD.
Hours 17–18: Polish. Proofread. Check that someone unfamiliar
             could follow your reasoning. Optional: Colab notebook.
Hours 19–20: Buffer for debugging, polish, or additional experiments.
```

---

## 📅 Key Timeline

| Date | Event | Your Action |
|------|-------|-------------|
| **Now → Feb 28** | Additional evaluations ongoing | Prepare daily: read, brainstorm, build skills |
| **Feb 9–15** | Foundation week | Cover all core reading per daily plan above |
| **Feb 16–28** | Deep dive weeks | Go deep on top 6 mentors, produce proposals |
| **Mar 1–31** | Sharpening phase | Polish ideas, mock interviews, publish something |
| **Any time Feb–Mar** | Work test / interview invitation | **Drop everything. Focus 100%.** |
| **Early April** | Final decisions | — |
| **Early June** | Program starts (Berkeley & London) | — |

---

## 📝 Mentor Rotation for Daily Brainstorms

Cycle through these to ensure you're prepared across all streams:

| Week | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|------|-----|-----|-----|-----|-----|-----|-----|
| 1 | Megastream | Neel Nanda | Janet Egan | Daniel K. | Fabien Roger | Lee Sharkey | Mauricio |
| 2 | Arthur Conmy | Evals Science | ARC | Scalable Oversight | Epoch AI | Actionable TechGov | (Review best ideas) |
| 3 | Megastream | Neel Nanda | Fabien Roger | Janet Egan | Daniel K. | (Mock interviews) | (Mock interviews) |
| 4+ | Repeat, focusing on mentors where you have interviews scheduled |

---

## 🏁 Success Criteria

Before any interview or work test, confirm:

- [ ] I can brainstorm 3 concrete research ideas in this mentor's area in 10 minutes
- [ ] For each idea, I can describe: hypothesis, experiment, expected results, limitations, simplest version
- [ ] I know this mentor's CURRENT research interests (not just past work)
- [ ] I have 3 thoughtful questions to ask them
- [ ] I have a 60-second elevator pitch for my best idea
- [ ] I've read their 2–3 most recent papers/posts
- [ ] I can explain how my background connects to their work
- [ ] I've practiced explaining an experiment design aloud and it sounds clear

---

*This roadmap is a living document. Update priorities as interviews are scheduled. See individual mentor folders for detailed prep material.*
