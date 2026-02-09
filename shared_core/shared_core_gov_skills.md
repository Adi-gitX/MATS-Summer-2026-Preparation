# Governance Skills — Treaties, Compute Governance, Escalation, Memo Writing

---

## 1. AI Governance Landscape

### Key Institutions

| Institution | Focus | Key Output |
|-------------|-------|-----------|
| Centre for the Governance of AI (GovAI) | Academic AI governance research | Papers, policy briefs |
| RAND Corporation | Policy research, including AI | Reports, testimonies |
| Georgetown CSET | Security implications of emerging tech | Translations, data analysis, policy briefs |
| UK AI Safety Institute (AISI) | Frontier model evaluation | Inspect framework, model reports |
| US AI Safety Institute (NIST) | Standards and evaluation | NIST AI RMF, guidelines |
| SIPRI | Peace research, including AI-nuclear nexus | Reports, databases |
| Epoch AI | AI trends and forecasting | Data, reports, forecasts |
| Oxford Martin AIGI | AI governance research | Papers (Mauricio Baker et al.) |
| Future of Life Institute | Existential risk, including AI | AI Safety Index, advocacy |

### Key Governance Frameworks

| Framework | What It Covers | Link |
|-----------|---------------|------|
| NIST AI Risk Management Framework | Risk assessment for AI systems | <https://www.nist.gov/artificial-intelligence> |
| EU AI Act | Regulatory framework for AI in Europe | <https://artificialintelligenceact.eu/> |
| Bletchley Declaration | International statement on AI safety | G7/summit outcomes |
| Anthropic RSP | Responsible Scaling Policy | <https://www.anthropic.com/responsible-scaling-policy> |
| OpenAI Preparedness Framework | Internal risk assessment for frontier models | OpenAI blog |
| Google DeepMind Frontier Safety Framework | Safety eval and deployment gates | DeepMind blog |

---

## 2. Compute Governance

### Why Compute Matters

AI training requires massive amounts of compute (measured in FLOP). Compute is:
- **Measurable**: You can count chips, measure power consumption, estimate FLOP.
- **Concentrated**: A small number of companies (NVIDIA, TSMC, ASML) control the supply chain.
- **Governable**: Export controls, licensing, monitoring are all feasible.

This makes compute the most tractable lever for AI governance.

### The Chip Supply Chain

```
Design (NVIDIA, AMD, Google, etc.)
    ↓
Manufacturing (TSMC, Samsung, Intel)
    ↓
Equipment (ASML — sole supplier of EUV lithography)
    ↓
Packaging & Testing
    ↓
Cloud Providers (AWS, Azure, GCP, Oracle)
    ↓
AI Labs (Anthropic, OpenAI, Google, Meta)
    ↓
Training Runs
```

**Key bottleneck**: ASML is the sole supplier of extreme ultraviolet (EUV) lithography machines needed for leading-edge chip manufacturing. This creates a single point of leverage.

### US Export Controls on AI Chips

- **October 2022**: Initial controls restricting sale of advanced AI chips (A100, H100) to China.
- **October 2023**: Updated controls closing loopholes, restricting cloud access.
- **2024-2025**: Further tightening, but enforcement challenges remain (smuggling, cloud access via third countries).

### Compute Governance Proposals

| Proposal | How It Works | Proponent |
|----------|-------------|-----------|
| Training run reporting | Mandatory disclosure of training runs above threshold (e.g., 10^26 FLOP) | Various (US EO 14110) |
| On-chip governance | Hardware-level mechanisms that enforce usage policies | Heim et al. |
| Chip tracking / KYC | Track chip sales and verify end users | CSET, GovAI |
| Cloud provider oversight | Require cloud providers to monitor and report large training runs | Various |
| International compute monitoring | Treaty-based verification of AI compute usage | Baker (RAND/Oxford) |
| Compute allocation / licensing | Government controls on who can access large compute | Speculative |

### Essential Reading

- "Computing Power and the Governance of AI" — GovAI
- Lennart Heim's work on compute governance — <https://epochai.org/>
- Mauricio Baker's work on AI hardware governance — <https://aigi.ox.ac.uk/people/mauricio-baker/>
- US Executive Order 14110 on AI Safety (Oct 2023)

---

## 3. Treaty Verification & International Agreements

### Why Treaties for AI?

Nuclear weapons governance provides the closest analogy:
- Technology is dual-use (civilian and military applications)
- Development is concentrated in a few states
- Catastrophic risks from misuse or accidents
- Verification is technically challenging but feasible

### Nuclear Analogies

| Nuclear Concept | AI Analogue |
|----------------|------------|
| Non-Proliferation Treaty (NPT) | International AI safety agreement |
| IAEA inspections | On-site verification of AI labs |
| Fissile material tracking | Compute/chip tracking |
| Comprehensive Test Ban Treaty (CTBT) monitoring | Training run detection via energy/network monitoring |
| Arms control verification | Technical transparency measures for AI labs |

### Verification Challenges for AI

- **Dual-use nature**: The same hardware and algorithms can train safe or dangerous models.
- **Software vs. hardware**: Nuclear weapons require physical material; AI requires only software + compute.
- **Speed of development**: AI capabilities advance much faster than nuclear capabilities.
- **Attribution**: Harder to attribute an AI system to a specific actor than a nuclear weapon.
- **Thresholds**: No clear analogue to "weapons-grade" enrichment for AI.

### Mauricio Baker's Work

Daniel Reuter (MATS Summer 2025 scholar with Mauricio Baker) produced "Technical Transparency for AI Labs" — a framework for how AI labs can demonstrate safety compliance to external auditors.

---

## 4. Escalation Risks & AI-Nuclear Nexus

### How AI Creates Escalation Risks

| Risk Category | Description |
|--------------|-------------|
| AI-enabled targeting | AI improves precision of military targeting, lowering perceived cost of strikes |
| Decision speed compression | AI speeds up decision cycles, reducing time for human deliberation |
| Perception manipulation | AI-generated disinformation could create false perceptions of adversary intent |
| Autonomous weapons | AI-controlled weapons could act without human authorisation |
| Nuclear C2 integration | AI in nuclear command and control could create new failure modes |
| Early warning degradation | AI could generate false positives or be used to spoof early warning systems |

### Key Reference

"Pragmatic Approaches to Governance at the AI-Nuclear Nexus" — SIPRI (2025)
<https://www.sipri.org/>

---

## 5. Policy Memo Writing Guide

### Structure

Every policy memo follows this skeleton:

1. **Header**: To, From, Date, Subject
2. **Executive Summary** (2-3 sentences): Problem + recommendation
3. **Background** (1 paragraph): Context the reader needs
4. **Problem Statement** (1 paragraph): What requires action
5. **Policy Options** (3 options, each with pros/cons)
6. **Recommendation** (1 paragraph): Which option, with justification
7. **Implementation** (bullet list): Timeline, resources, stakeholders, risks

### Writing Principles

- **Lead with the bottom line.** Policymakers read the executive summary and sometimes nothing else.
- **Be specific.** "The US should regulate AI" is useless. "The US should require mandatory reporting of training runs above 10^26 FLOP via an amendment to Executive Order 14110" is actionable.
- **Quantify where possible.** "AI chips are important" → "NVIDIA shipped approximately 3.6 million H100-equivalent GPUs in 2024."
- **Acknowledge trade-offs.** Every policy option has costs. Name them.
- **Write for a non-expert.** The reader knows policy, not AI. Define technical terms on first use.
- **Keep it short.** 1-3 pages. If you need more, write a full paper instead.

### Practice Exercises

1. Write a 1-page memo: "Should the US require KYC (Know Your Customer) rules for GPU sales above $10,000?"
2. Write a 1-page memo: "Should the UK AISI publish its frontier model evaluation results publicly?"
3. Write a 1-page memo: "Should there be an international moratorium on training runs above 10^27 FLOP?"

---

## 6. Progress Tracker

| Milestone | Target Date | Completed |
|-----------|------------|-----------|
| Read GovAI "Computing Power and the Governance of AI" | | [ ] |
| Read Mauricio Baker's key paper | | [ ] |
| Read SIPRI AI-nuclear nexus report | | [ ] |
| Understand US export controls on AI chips | | [ ] |
| Know the chip supply chain (ASML → TSMC → NVIDIA → cloud → labs) | | [ ] |
| Write practice memo 1 | | [ ] |
| Write practice memo 2 | | [ ] |
| Understand nuclear treaty analogy for AI | | [ ] |
| Know 3 compute governance proposals and their trade-offs | | [ ] |
