# Arthur Conmy — Evaluating Interpretability for AI Safety

## 1. Who Arthur Conmy Is

Arthur Conmy is a **Senior Research Engineer at Google DeepMind**, on the Language Model Interpretability team led by Neel Nanda. His focus is on **practically useful interpretability and related AI safety research**.

**Source**: <https://www.matsprogram.org/mentor/conmy>

### Key Facts

- **Role**: Senior Research Engineer, Google DeepMind
- **Team**: Language Model Interpretability (same team as Neel Nanda)
- **Focus areas**: Interpretability, red-teaming, monitoring
- **H-index**: 20
- **Google Scholar**: <https://scholar.google.com/citations?user=n4HIyXQAAAAJ&hl=en>
- **GitHub**: <https://github.com/ArthurConmy>

### Career Timeline

1. **Cambridge & early academic work**
   - Research in the Cambridge Image Analysis group (DAMTP) on applications of Generative Adversarial Networks (GANs).
   - Published at IEEE ICASSP 2022: "StyleGAN-induced Data-Driven Regularization for Inverse Problems."

2. **Redwood Research**
   - Worked at Redwood Research (Buck Shlegeris's lab) on interpretability and alignment.
   - Co-authored "Interpretability in the Wild: a Circuit for Indirect Object Identification in GPT-2 Small" (ICLR 2023) — his most cited paper (422 citations). This was done with Kevin Wang, Alexandre Variengien, Buck Shlegeris, and Jacob Steinhardt.

3. **Independent research / NeurIPS breakthrough**
   - First-authored "Towards Automated Circuit Discovery for Mechanistic Interpretability" (NeurIPS 2023 Spotlight, 225+ citations). Introduced the ACDC algorithm for automatically finding circuits in neural networks.
   - This paper systematised the mechanistic interpretability workflow and proposed algorithms that could automate circuit discovery, a major step toward scalable interpretability.

4. **Google DeepMind (current)**
   - Joined the Language Model Interpretability team under Neel Nanda.
   - Was one of the core engineers who **added probes to Gemini deployments** — a direct real-world safety application of interpretability.
   - Co-authored papers on Sparse Autoencoders (Gemma Scope, Gated SAEs, JumpReLU SAEs), SAE evaluation, attention head interpretability, and steering vectors.
   - Led research on reasoning model interpretability ("Thought Anchors") and secret knowledge elicitation from model organisms.
   - Supervises MATS scholars regularly, with successful alumni publishing at NeurIPS, ICML, ICLR, and BlackboxNLP.

### What Makes Arthur Distinct From Neel

Arthur and Neel are on the same team, but their emphases differ:

| | Neel Nanda | Arthur Conmy |
|---|---|---|
| Role | Team Lead, research strategy | Senior Engineer, hands-on execution |
| Style | Broad research directions | Focused on evaluation and benchmarking |
| Current focus | Thinking models, SAE skepticism, model diffing | Evaluating interp tools, reasoning model interp, making probes useful |
| MATS evaluation | Work task only (no interview) | Interview + also interviews Neel's overflow candidates |
| Mentoring | Weekly meeting, Slack | Weekly group meeting + frequent ad-hoc check-ins |

---

## 2. His MATS Stream (Summer 2026)

**Stream page**: <https://www.matsprogram.org/stream/conmy>

### Stream Description

> "Arthur Conmy's MATS Stream focuses on **evaluating interpretability techniques on current and future AI Safety problems**. This can involve creating new safety techniques, as well as creating benchmarks and measuring performance against baseline techniques."

### Three Research Areas He Highlights

In his own words: *"I am broadly interested in research directions scholars are excited about, that can advance the quality of our AI Safety tools, and our confidence in them."* Three particular areas he finds promising:

1. **Interpreting reasoning models** — Understanding how reasoning models (o1, r1, etc.) actually reason internally. His recent paper "Thought Anchors" (arXiv:2506.19143) introduces sentence-level analysis of reasoning traces and identifies "thought anchors" — sentences with outsized impact on the reasoning trajectory.

2. **Evaluating and benchmarking interpretability tools** — His MATS Summer 2024 work on benchmarking SAEs was "one of several lines of evidence we used at DeepMind to deprioritise SAEs." He cares about whether interp tools actually work, not just whether they produce pretty outputs.

3. **Eliciting secret knowledge from model organisms** — His MATS Summer 2025 scholar Bartosz Cywiński published "Eliciting Secret Knowledge from Language Models" (arXiv:2510.01070), which trains models to possess secret knowledge they deny and then evaluates various black-box and white-box techniques for extracting it.

### Important Detail: He Also Interviews Neel's Overflow

> "I will also be interviewing folks doing Neel Nanda's MATS research sprint who Neel doesn't get to work with."

This means if you apply to Neel and don't get selected for his stream, Arthur may interview you separately. He's effectively a second chance at DeepMind interpretability mentorship.

### Mentoring Style

- **Meetings**: 1h/week group meeting (scheduled) + frequent ad-hoc meetings
- **Involvement**: "I enjoy being pretty involved in projects, so it's somewhat easier for me to steer projects than it is for me to teach you how to execute fast from scratch."
- **Collaboration**: Tries to pair scholars with his MATS extension scholars or other scholars in his current cohort
- **Research obstacles**: "I'll help with research obstacles, including outside of meetings."

### What He Values in Applicants

From his stream page (direct quotes):

- **"Executing fast on projects is highly important."**
- **"Having a good sense of which next steps are correct is also valuable."**
- **"It helps to be motivated to make interpretability useful, and use it for AI Safety, too."**

Translation: he wants someone who can ship experiments quickly, has good research taste (knowing what to try next), and is genuinely motivated by safety applications rather than pure curiosity.

---

## 3. Complete Publication Record

### Highest-Impact Papers (by citations)

| Paper | Venue | Year | Citations | Arthur's Role |
|-------|-------|------|-----------|---------------|
| Interpretability in the Wild: IOI Circuit in GPT-2 Small | ICLR 2023 | 2022 | 422 | Co-author (with Redwood) |
| Towards Automated Circuit Discovery (ACDC) | NeurIPS 2023 Spotlight | 2023 | 225+ | First author |
| Stealing Part of a Production Language Model | ICML 2024 Best Paper | 2024 | 71 | Co-author (with N. Carlini) |
| Gemma Scope: Open SAEs on Gemma 2 | BlackboxNLP 2024 Oral | 2024 | 50 | Co-author |
| Improving Dictionary Learning with Gated SAEs | NeurIPS 2024 | 2024 | 49 | Co-author |
| Attribution Patching Outperforms Automated Circuit Discovery | BlackboxNLP 2024 | 2023 | 43 | Advisor / co-author |
| Copy Suppression: Understanding an Attention Head Motif | BlackboxNLP 2024 | 2023 | 32 | Co-author |
| Successor Heads: Recurring, Interpretable Attention Heads | ICLR 2024 | 2023 | 30 | Co-author |
| JumpReLU Sparse Autoencoders | arXiv 2024 | 2024 | 29 | Co-author |
| Interpreting Attention Layer Outputs with SAEs | ICML 2024 MechInterp WS Spotlight | 2024 | 24 | Co-author |

### Recent / MATS-Relevant Papers

| Paper | Year | Key Relevance |
|-------|------|---------------|
| **Thought Anchors: Which LLM Reasoning Steps Matter?** (arXiv:2506.19143) | 2025 | Co-supervised with Neel. Reasoning model interp. Sentence-level analysis of CoT. |
| **Eliciting Secret Knowledge from Language Models** (arXiv:2510.01070) | 2025 | MATS scholar work. Model organisms + interp evaluation. Prefill attacks most effective. |
| **SAEBench**: Comprehensive Benchmark for SAEs (arXiv:2503.09532) | 2025 | Benchmarking SAE quality. Multi-metric evaluation. |
| **Open Problems in Mechanistic Interpretability** (arXiv:2501.16496) | 2025 | Survey co-authored with Lee Sharkey et al. |
| Improving Steering Vectors by Targeting SAE Features | 2024 | Practical SAE application. |
| SAEs (Usually) Transfer Between Base and Chat Models | 2024 | Transfer learning for SAEs. |
| Self-explaining SAE Features | 2024 | Automating SAE interpretation. |
| Applying SAEs to Unlearn Knowledge in LMs | NeurIPS 2024 Workshop | 2024 | Safety application of SAEs. |
| SAEs are Highly Dataset Dependent: Refusal Direction Case Study | 2024 | Important cautionary result. |

### Papers Referenced on His MATS Stream Page

These are the specific papers Arthur chose to highlight — they indicate what projects he's most proud of and what he wants future scholars to build on:

1. **His MATS Winter 2025 paper** — "not as interpretability focused, but we do use probing and this was an important paper increasing confidence about claims of unfaithfulness — we can find unfaithfulness in the wild, but the rates of unfaithfulness are low."
2. **Thought Anchors** (arXiv:2506.19143) — "early reasoning model interpretability work I co-supervised with Neel and Paul and Uzay, MATS Summer 2025."
3. **Benchmarking Interpretability** — "MATS Summer 2024 work evaluating Sparse Autoencoders (SAEs), one of several lines of evidence we used at DeepMind to deprioritise SAEs."
4. **Eliciting Secret Knowledge** (arXiv:2510.01070) — "MATS Summer 2025 scholar Bartosz, which uses model organisms to evaluate interpretability tools."

---

## 4. Why You Would Pick Arthur

- You get **DeepMind mentorship** with someone who is highly involved in your project day-to-day.
- His stream is explicitly about **evaluating whether interp actually works** — grounded, rigorous, and safety-relevant.
- If Neel doesn't pick you from his work task, Arthur may still interview and select you — a real second path.
- His publication record shows breadth: circuits, SAEs, probes, reasoning models, benchmarks, steering vectors, security.
- The collaboration angle is strong: he pairs scholars together and with extension scholars.
- His work has real-world impact (probes in Gemini, SAE deprioritisation based on benchmarking).

---

## 5. Reference Links

- MATS stream page: <https://www.matsprogram.org/stream/conmy>
- MATS mentor page: <https://www.matsprogram.org/mentor/conmy>
- Google Scholar: <https://scholar.google.com/citations?user=n4HIyXQAAAAJ&hl=en>
- GitHub (ACDC): <https://github.com/ArthurConmy/Automatic-Circuit-Discovery>
- Cohere For AI talk (Sep 2024): <https://www.youtube.com/watch?v=ibOceQDRnkI>
- LinkedIn: <https://www.linkedin.com/in/arthur-conmy-a029211a8>
- Thought Anchors paper: <https://arxiv.org/abs/2506.19143>
- Eliciting Secret Knowledge paper: <https://arxiv.org/abs/2510.01070>
- ACDC paper (NeurIPS 2023): <https://arxiv.org/abs/2304.14997>
- Attribution Patching paper: <https://arxiv.org/abs/2310.10348>
- IOI Circuit paper (ICLR 2023): <https://arxiv.org/abs/2211.00593>
- Gemma Scope: <https://arxiv.org/abs/2408.05147>
- Gated SAEs: <https://arxiv.org/abs/2404.16014>
- JumpReLU SAEs: <https://arxiv.org/abs/2407.14435>
- SAEBench: <https://arxiv.org/abs/2503.09532>
- Open Problems in Mech Interp: <https://arxiv.org/abs/2501.16496>
