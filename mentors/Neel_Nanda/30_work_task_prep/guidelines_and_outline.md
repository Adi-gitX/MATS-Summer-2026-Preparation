# Neel Nanda — MATS Work Task Prep

The **only evaluation** for Neel’s stream is a **12–20 hour research work task** (no live interview). This file helps you plan and execute it.[web:56][web:66]

---

## 1. Official Task Description (Paraphrased)

From Neel’s MATS application posts and FAQ:[web:56][web:66]

- You get **~12–20 hours** to:
  - Pick a **mechanistic interpretability research question** aligned with his directions.
  - Do real experiments (not just literature review).
  - Write a **short report** explaining what you did and what you learned.
- Deliverables:
  - **Executive summary** (1–3 pages, ≤ 600 words).
  - Main write‑up, including:
    - Motivation and problem statement.
    - Methods and experimental setup.
    - Results (with graphs).
    - Analysis and limitations.
    - Future work.
  - Optional: Colab or repository with code.

He explicitly says:
- Use tools like **Cursor + Gemini** to move quickly.[web:56]
- Focus on a **well‑scoped, tractable problem**, not something that “would be a cool NeurIPS paper in 6 months”.
- Show your **thought process**, including dead ends and pivots.

---

## 2. Evaluation Criteria & How to Hit Them

From his FAQ and interviews (rephrased as a rubric):[web:56][web:66][web:90]

| Criterion | What He Wants | How You Can Demonstrate It |
|----------|----------------|----------------------------|
| **Taste** | Interesting, safety‑relevant question aligned with his current agenda | Pick from his six directions, especially thinking models / pragmatic interp |
| **Evidence & Clarity** | He can follow what you did and why | Clean narrative, clear sectioning, well‑labelled graphs |
| **Thoughtful Skepticism** | You don’t overclaim; you check for artefacts | Include negative results, alternative hypotheses, robustness checks |
| **Technical Depth** | Solid ML engineering, non‑toy experiments | Working code, reproducibility, efficient use of libraries like TLens |
| **Communication** | Good writing, intuitive explanations | Executive summary that a smart non‑expert can follow |
| **Well Scoped** | Not too broad, finishes in 12–20 hours | One main question, maybe one extension, but clear focus |
| **Show Your Work** | Your thought process is visible | Document design choices, failed ideas, and pivots in the main text or appendix |
| **Creativity** | Non‑obvious angles, clever experiments | Combine tools in new ways, or test assumptions others haven’t tested |
| **Practicality** | Real experiments, not just theory | Emphasise how this could be used for safety or future tools |

---

## 3. Step‑by‑Step Execution Plan (20 Hours)

You can adapt this, but **don’t cut corners on problem choice or analysis**.

### Phase 0 — Pre‑Task (Before You Start the Clock)

Do this **before** the 12–20 hours officially start:

- Re‑read:
  - Neel’s **research directions** post.[web:66]
  - His **MATS work task** blog post.[web:66]
- Skim at least:
  - 2–3 of his core papers relevant to your chosen direction.[web:91][web:92]
- Ensure technical setup:
  - Python environment with PyTorch.
  - TransformerLens installed.
  - Access to at least one small open model (e.g. GPT‑2 small, Qwen 1.5B, a small reasoning model).

### Phase 1 — Problem Selection (Hours 0–2)

**Goal**: Choose one **specific, tractable question**.

Checklist:
- It must clearly fit one of his directions.
- You can realistically run 2–4 experiments within 12–16 hours of work.
- You can explain why this matters for **safety** or **interpretability as a tool**.

Write a short internal document (½ page) answering:
- What is the question?
- Why is it interesting?
- Which of Neel’s directions does this advance?
- What is your minimal successful outcome?

### Phase 2 — Core Experiments (Hours 2–10)

**Goal**: Run a small but solid set of experiments.

Guidelines:
- Start with a **simple baseline** (e.g. small model, limited data).
- Prioritise experiments that:
  - Are easy to interpret.
  - Directly test your main hypothesis.
- Log everything:
  - Model versions.
  - Dataset subsets.
  - Hyperparameters.

At the midpoint (around hour 6–7), pause and ask:
- Do I have at least one **interesting result** or clear negative result?
- Do I need to pivot to a simpler variant?

If you pivot, **explain why** in the final write‑up.

### Phase 3 — Analysis & Skepticism (Hours 10–14)

**Goal**: Turn raw results into insight.

Tasks:
- Plot key metrics and activations.
- Check for confounders (e.g. dataset artefacts, measurement noise).
- Ask:
  - What would it look like if this result was a fluke?
  - Is there a simpler explanation?

Write a short “skeptic’s memo”:
- “Here’s why this might be wrong, and what I would do next to check.”

### Phase 4 — Writing (Hours 14–18)

**Goal**: Produce a clear, polished report.

Structure:
1. **Executive Summary (≤ 600 words)**  
   - Motivation, question, very short description of methods, key results, and why they matter.
2. **Introduction**  
   - Context (one of his six directions).
   - Clear problem statement.
3. **Methods**  
   - Models, datasets, metrics, tools.
4. **Results**  
   - Graphs with short commentary.
5. **Discussion**  
   - What did we learn?  
   - Limitations and caveats.  
   - Next steps.
6. **Appendix** (optional but recommended)  
   - Experimental details, extra plots, dead ends.

Use his glossary and favourite paper list to align terminology.[web:93][web:95]

### Phase 5 — Polish & Sanity Checks (Hours 18–20)

- Proofread for clarity and coherence.
- Ensure all figures are readable, appropriately captioned, and referenced in text.
- Double‑check that:
  - The link to your code works.
  - All experiments described actually ran.
  - You didn’t accidentally overclaim.

---

## 4. Personal Preparation Before the Task

Before you get the official task, you should:

- Finish ARENA Chapter 1 and be comfortable with TransformerLens.[web:79][web:92]
- Implement at least one **mini‑project**:
  - Simple activation patching experiment.
  - Small SAE experiment or linear probing.
- Write one **short technical note** for yourself in `10_research_notes/` summarising:
  - A Neel paper.
  - A small interpretability experiment you’ve run.

These will make you much faster and calmer during the real task.

---

## 5. Reference Links

- Neel’s MATS application / work task post: <https://www.neelnanda.io/blog/mats-apps-9>[web:66]  
- Research directions post: <https://www.alignmentforum.org/posts/qGKq4G3HGRcSBc94C/mats-applications-research-directions-i-m-currently-excited>[web:66]  
- Stream description (Summer 2026): <https://www.matsprogram.org/stream/nanda>[web:86]  
- Mentor profile: <https://www.matsprogram.org/mentor/neel>[web:89]  
- Mech‑interp glossary: <https://www.neelnanda.io/mechanistic-interpretability/glossary>[web:95]

