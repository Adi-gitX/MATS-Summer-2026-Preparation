# General Notes — Brainstorming, Interview Patterns, Big Lessons

---

## 1. MATS Interview Patterns

Based on alumni accounts and mentor descriptions, MATS interviews follow consistent patterns across streams.

**Source**: <https://forum.effectivealtruism.org/posts/da8MmRPAB55Fepjjk/my-experience-applying-to-mats-6-0>

### What Interviews Look Like (Most Common → Least Common)

1. **Research idea brainstorming** — You're given a question related to the mentor's research and asked to brainstorm ideas, then make them concrete with follow-ups. This is by far the most common.
2. **Career plans discussion** — Why AI safety? Where do you see yourself? Why this mentor?
3. **Logistics** — Extension program interest, visa, housing.
4. **Your questions about the project** — Some mentors flip the script and just answer your questions.
5. **Technical ML questions** — Rare, but some mentors ask implementation-level questions.
6. **Prior experience** — What have you done? What did you learn?

### What MATS Does NOT Ask

- Behavioural questions ("Tell me about a time...")
- Pure mathematical questions ("What's the formula for KL divergence?")
- Whiteboard coding

### The Key Insight

> "I should have focused my interview prep more on brainstorming good research ideas and follow-up proposals. I probably spent too much time carefully reading each mentor's past papers and trying to understand the details." — MATS 6.0 applicant

**Translation**: Reading papers is necessary background, but the interview is about generating ideas. Practice brainstorming, not memorisation.

### Surprise Factor

> "In some cases, the interviews surprised me by how a mentor's current research interests were unrelated to their existing work."

**Translation**: Don't over-anchor on their published papers. Understand their current direction (stream page, recent posts, talks), which may have shifted.

---

## 2. The 10-Minute Brainstorm Protocol

This is the single most important skill for MATS interviews. Practice daily.

### Protocol

1. **Pick a topic** (use the topic bank below or have a friend give you one).
2. **Set a 10-minute timer.**
3. **Generate 3 ideas**, each with:
   - **Problem**: What specific failure or gap are you addressing? (1 sentence)
   - **Hypothesis**: What do you predict? (1 sentence)
   - **Experiment**: What would you run? (2-3 sentences)
   - **Expected result**: What outcome would support your hypothesis? (1 sentence)
4. **Review**: Are these concrete enough that someone could start coding them tomorrow?
5. **Self-evaluate**: Which idea is strongest? Why? What's the weakest part of each?

### Topic Bank (Rotate Through These)

**Mechanistic Interpretability**
1. How would you find the circuit responsible for a model's ability to do multi-digit addition?
2. Design an experiment to test whether SAE features are causally important for refusal behaviour.
3. How would you detect if a reasoning model's chain-of-thought is unfaithful to its actual computation?
4. Propose a method for interpreting attention patterns in a model processing code.
5. How would you test whether a steering vector for honesty actually makes a model more honest, or just changes its style?

**AI Control**
6. Design a control protocol for a coding agent that might insert subtle backdoors.
7. How would you detect collusion between two untrusted models monitoring each other?
8. Propose an experiment to measure how much safety degrades when a model can spread sabotage across many small actions.
9. How would you red-team a paraphrasing defence against encoded reasoning?
10. Design an experiment to test whether alignment faking increases with model size.

**Evals & Monitoring**
11. How would you evaluate whether a model is situation-aware (knows it's being tested)?
12. Design a benchmark for measuring CoT monitoring robustness.
13. Propose a method to detect reward hacking in an agentic setting.
14. How would you test whether a safety evaluation is actually measuring what it claims to measure?
15. Design an experiment to measure the false positive rate of a scheming detector.

**Technical Governance**
16. Propose a verification mechanism for an international AI compute treaty.
17. How would you design an insurance scheme that incentivises AI labs to invest in safety?
18. Model the strategic dynamics of US-China AI chip export controls.
19. Propose a framework for evaluating whether an AI lab's safety commitments are credible.
20. Design a monitoring system for tracking global AI training runs above 10^26 FLOP.

---

## 3. Big Lessons From Successful MATS Applicants

### Lesson 1: Speed > Perfection
Every empirical mentor values fast execution. "Executing fast on projects is highly important" (Arthur Conmy). "Generally someone who can run a lot of experiments quickly" (Megastream). Practice running complete experiments in a single day.

### Lesson 2: Research Taste > Technical Depth
Knowing which experiment to run next matters more than knowing every technique. When brainstorming, focus on "what would be most informative?" not "what's most technically impressive?"

### Lesson 3: Safety Motivation Matters
Mentors care that you're genuinely motivated by AI safety. "It helps to be motivated to make interpretability useful, and use it for AI Safety, too" (Arthur Conmy). Have a clear, honest answer for "Why AI safety?"

### Lesson 4: Public Output Is the Best Credential
From Neel Nanda's guide: "Public research output is your best credential. It's very clear and concrete proof that you are competent." Even a short blog post replicating a result is better than no public output.

### Lesson 5: Prior Research Experience Matters More Than You Think
"A greater bottleneck was probably having more exciting AI safety research experience in my application" (MATS 6.0 applicant). If you have time before the application deadline, do a small project and publish it.

### Lesson 6: Understand the Mentor's Current Direction, Not Just Their Past
Mentors' interests shift. Read their most recent posts, talks, and stream descriptions, not just their 2023 papers.

### Lesson 7: Have Good Questions Ready
Some interviews are mostly Q&A in the other direction. Having 3-5 thoughtful, specific questions shows you've engaged deeply with their work.

---

## 4. Common Application Mistakes

- Applying to too many streams without tailoring each application
- Generic "I'm interested in AI safety" motivation without specifics
- No public research output or evidence of technical skills
- Over-anchoring on the mentor's old papers instead of current interests
- Not practicing brainstorming before the interview
- Pitching ideas that are too vague ("I want to study interpretability") instead of concrete ("I want to test whether thought anchors generalise to safety-critical reasoning in Qwen3")
- Not knowing the basics of the mentor's recent work (they will notice)
- Underselling relevant experience from other fields

---

## 5. Meta-Strategy: How to Use This Vault

1. **First pass (Week 1-2)**: Read all overview files. Identify your top 5 streams. Fill in self-assessments.
2. **Skill-up (Week 2-4)**: Work through core_skills gaps. Complete ARENA chapters. Read key papers.
3. **Deep dive (Week 3-5)**: Read mentor-specific files for your top 5. Understand their current research.
4. **Idea generation (Week 4-6)**: Brainstorm 5+ ideas per mentor. Write them up in 20_my_ideas/.
5. **Interview prep (Week 5-7)**: Practice 10-minute brainstorms daily. Refine top 3 ideas per mentor.
6. **Application (Week 6-8)**: Write and refine applications. Get feedback from peers.
7. **Interview (if selected)**: Review 40_interview_ready/ files. Practice with a friend.
