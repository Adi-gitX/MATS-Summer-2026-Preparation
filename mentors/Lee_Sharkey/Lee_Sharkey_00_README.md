# Lee Sharkey — Mechanistic Interpretability & Parameter Decomposition

## 1. Who He Is

- **Founder & Research Lead at Goodfire AI**[web:221][web:245]
- **Background**: Previously at Anthropic (interpretability team); PhD from University of Oxford (computational neuroscience)[web:245]
- **Research focus**: Improving mechanistic interpretability methods, especially **parameter decomposition** (decomposing model weights, not just activations) and **Sparse Autoencoders (SAEs)**[web:221][web:245][web:246]
- **Current work**: Leading development of **Stochastic Parameter Decomposition (SPD)**, a scalable alternative to SAEs that decomposes the "source code" (parameters) rather than runtime (activations)[web:221][web:243][web:244][web:246]
- **Goodfire website**: https://www.goodfire.ai/
- **arXiv**: https://arxiv.org/search/?query=lee+sharkey&searchtype=author

## 2. MATS Summer 2026 Stream

**Stream page**: https://www.matsprogram.org/stream/sharkey

### Research Focus
Improving mechanistic interpretability methods. His team works on:
- **Parameter decomposition** (SPD, Attribution-based Parameter Decomposition / APD)[web:245][web:221][web:246]
- **Sparse Autoencoders** (SAEs) — training, evaluation, theoretical understanding[web:245][web:250]
- **Information-theoretic frameworks** for interpretability (MDL-SAEs)[web:250]
- Applications to **unlearning, monitoring, and model steering**[web:221][web:249]

**Key distinguisher from other mech interp streams**: Lee focuses on **methods research** (making interpretability tools better) rather than **application research** (using existing tools to understand specific behaviors). This is more mathematical and methodologically rigorous.[web:245]

### Stream Structure
- **1 hour per week** — check-in calls[web:245]
- **Daily Slack standup messages** — what you did, what you're stuck on, what's next[web:245]
- **High scholar autonomy** — you drive the research direction within his general agenda[web:245]
- **Collaborative but independent** — you're expected to work largely on your own, with weekly guidance[web:245]

### What He Values in Scholars
Based on stream description and his research style:
- **Strong mathematical background** — especially linear algebra, optimization, information theory[web:245]
- **Methodological rigor** — ability to prove things work, not just show examples[web:245]
- **Independence** — ability to formulate research questions and execute without daily hand-holding[web:245]
- **Critical thinking** — willingness to question whether SAEs/interp tools actually work as claimed[web:250]
- **Theory + empirics** — combining mathematical reasoning with careful experiments[web:245]

## 3. Key Publications (Most Relevant to MATS)

| Paper | Year | Venue | Relevance |
|-------|------|-------|-----------|
| [Stochastic Parameter Decomposition](https://arxiv.org/abs/2506.20790) | 2025 | arXiv | **Core paper**: SPD decomposes weights into causal components, more scalable than APD[web:243][web:244][web:221][web:246] |
| [Interpretability as Compression: MDL-SAEs](https://arxiv.org/abs/2410.11179) | 2024 | arXiv | Information-theoretic view of SAEs; argues for MDL principle over naive sparsity[web:250] |
| Training, Evaluating SAEs on Protein Language Models | 2025 | arXiv | SAE application to biology; shows ~80% of features are interpretable[web:247] |
| Attribution-based Parameter Decomposition (APD) | 2024 | (predecessor to SPD) | Original parameter decomposition method; SPD fixes its scaling issues[web:221][web:246] |

### Key Ideas from His Work

**On Parameter Decomposition vs. SAEs** (from Goodfire blog)[web:221][web:246]:
> "SAEs focus on the activations that flow through a model, rather than directly inspecting the weights that transform inputs. It's like trying to understand a program by only looking at its runtime variables, but never its source code. Parameter decomposition decomposes the parameters—the 'source code'—into components that reveal not only what the network computes, but **how** it computes it."

**On SPD's core insight**[web:221][web:246]:
> "If a parameter component isn't causally necessary for a computation, you should be able to remove it without changing the output. SPD trains a system that learns to predict exactly how much each component can be removed—playing a sort of Jenga with the components."

**On SAE limitations** (Cognitive Revolution podcast)[web:249]:
> "There's a tradeoff between reconstruction loss and causal importance. As you decompose networks more, reconstruction loss may worsen, but interpretability might improve up to a certain point."
> "A function like 'deception' might manifest in many different input directions that SAEs struggle to identify as a single concept, while parameter decomposition might better isolate such functionality."

**On unlearning via parameter decomposition**[web:249]:
> "Parameter decomposition may make unlearning more straightforward than with SAEs because we're already working in parameter space and can directly modify vectors that perform specific functions."

## 4. Why You'd Pick Him

- **Cutting-edge methods research**: SPD is brand new (June 2025) and represents the frontier of interpretability methods
- **Strong theoretical grounding**: His work combines information theory, causal reasoning, and rigorous evaluation—good for building fundamental understanding
- **Autonomy**: Daily standup + weekly calls suit independent researchers who don't need constant supervision
- **Practical applications**: Parameter decomposition opens paths to unlearning, monitoring, and steering that SAEs struggle with
- **Less competitive**: Methods research attracts fewer applicants than applications (e.g., mech-interp-for-alignment-faking), so acceptance rate may be higher

## 5. Honest Assessment of Your Fit

### Strengths
- Your application answer about properties of explanations (causality, modularity, generalizability, interpretability, completeness) aligns well with his emphasis on rigorous evaluation
- Python + JAX experience is directly relevant (SPD implementation uses JAX-like frameworks)
- GSoC background shows you can execute on complex technical projects independently

### Weaknesses
- **Math background**: Your listed math experience is "statistics, linear algebra, probability theory" from coursework. Lee's stream likely expects deeper mathematical maturity (e.g., optimization theory, information theory, formal proofs). You may be at the low end of his typical scholar profile.
- **No prior mech interp work**: Your application claimed you did "mechanistic interpretability of language model reasoning" but didn't provide verifiable evidence. If questioned, you'll need to be honest that this was aspirational.
- **Methods vs. applications**: His focus is making better tools, not using tools to understand specific behaviors. If you're more excited about "find deception circuits" than "prove SPD converges faster than APD," this may not be the best fit.

## 6. Reference Links

- MATS stream: https://www.matsprogram.org/stream/sharkey
- Goodfire AI: https://www.goodfire.ai/
- SPD paper: https://arxiv.org/abs/2506.20790
- SPD blog post: https://www.goodfire.ai/research/stochastic-param-decomp
- MDL-SAEs paper: https://arxiv.org/abs/2410.11179
- Cognitive Revolution podcast (Jan 2026): https://www.cognitiverevolution.ai/untangling-neural-network-mechanisms-goodfires-lee-sharkey-on-parameter-based-interpretability/
- InterProt visualizer (SAE latent explorer): https://interprot.com
