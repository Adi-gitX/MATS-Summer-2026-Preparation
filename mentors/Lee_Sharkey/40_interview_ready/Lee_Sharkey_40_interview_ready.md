# Lee Sharkey — Interview Ready Talking Points

## 1. 60-Second Pitch

> "I'm drawn to your stream because I want to understand whether current interpretability methods—SAEs especially—are actually giving us the right building blocks for understanding models. Your work on Stochastic Parameter Decomposition offers a fundamentally different approach: instead of decomposing activations, you're decomposing the parameters themselves—the 'source code' rather than the runtime. I think this is especially promising for safety-relevant applications like unlearning, where you mentioned that working in parameter space might make interventions more surgical. My application answer about properties of good explanations—causality, modularity, generalizability—aligns with your emphasis on rigorous evaluation beyond just 'this feature looks interpretable.' I have strong Python and JAX skills, and I've worked on [mention your actual strongest project]. For MATS, I'd want to work on empirically comparing SPD and SAEs on safety-relevant features: which method finds more causally important components? The goal would be a concrete result showing trade-offs between the two approaches, which could inform which method to use for different applications."

## 2. Top 3 Project Pitches

### Pitch A: SPD vs. SAEs on Safety-Relevant Features
"I want to directly compare SPD and SAEs to see which finds more causally important features for safety-relevant behaviors. The hypothesis is that SPD will identify algorithmic components that generalize across inputs, while SAEs will find input-specific patterns. I'd train both on the same model—say, a 2B model with refusal behavior—then do causal validation via ablation: which features, when removed, actually change the behavior? The output would be a clean empirical comparison showing trade-offs: SPD might have higher causal importance per component, SAEs might be easier to interpret per-input. This directly addresses the question of when to use each method."

### Pitch B: MDL-SAEs for Safety Features
"Your MDL-SAEs paper argues that we should use Minimal Description Length instead of naive sparsity when training SAEs. But this has only been tested on MNIST—I want to apply it to safety-relevant features in language models. The hypothesis is that MDL will reduce feature splitting: instead of 'deception type A,' 'deception type B,' etc., you get a single coherent deception feature. I'd implement MDL-SAE training, compare it to vanilla SAEs on refusal/deception/reward-hacking features, and do human eval to see which produces more interpretable features. The result would validate whether MDL is the right objective for LLM interpretability."

### Pitch C: Parameter Decomposition for Surgical Unlearning
"You mentioned in the Cognitive Revolution podcast that parameter decomposition might make unlearning more straightforward because you're already in parameter space. I want to test this. The idea: use SPD to identify parameter components that activate primarily on data you want to forget, then surgically remove those components. Compare forgetting-retention trade-off to gradient ascent unlearning. The hypothesis is that SPD unlearning causes less collateral damage because you're removing specific computational components, not just gradient-nudging the whole model. Even a small improvement would be valuable because current unlearning methods harm related capabilities too much."

## 3. Questions to Ask Lee Sharkey

1. **On SPD vs. SAEs trade-offs**: "In your experience, are there behaviors or tasks where SAEs clearly outperform SPD, or vice versa? I'm trying to build intuition for when parameter decomposition is the right tool vs. activation decomposition."

2. **On the MDL framework**: "The MDL-SAEs paper talks about 'independent additivity'—features should be understandable separately. But for complex behaviors like deception, maybe you *need* multiple features to interact. How do you think about the right level of decomposition granularity?"

3. **On scaling SPD**: "SPD currently works on toy models and seems computationally expensive. What are the main barriers to scaling it to, say, a 70B model? Is it compute, or are there fundamental algorithmic challenges?"

4. **On unlearning applications**: "You mentioned parameter decomposition might help with unlearning. Have you or your team tried this yet? If so, what were the main challenges?"

5. **On the stream**: "Your stream description emphasizes high autonomy—scholars work largely independently with weekly check-ins. What does 'success' look like for a scholar in your stream? Is it a publication, a negative result that rules something out, building infrastructure, or something else?"

## 4. Key Concepts Table

| Concept | Definition | Source |
|---------|-----------|--------|
| Parameter decomposition | Decomposing weight matrices into interpretable components (vs. decomposing activations) | SPD paper (arxiv 2506.20790) |
| Stochastic Parameter Decomposition (SPD) | Learns which parameter components can be masked out (removed) per input, identifying causally important components | SPD paper |
| Causal importance | Whether removing a component changes model behavior (vs. just reconstruction quality) | SPD paper |
| Minimal Description Length (MDL) | Information-theoretic principle: best explanation minimizes description length of data + model | MDL-SAEs paper (arxiv 2410.11179) |
| Feature splitting | One concept split into multiple features due to sparsity pressure | MDL-SAEs paper |
| Independent additivity | Features should be understandable separately, not requiring joint interpretation | MDL-SAEs paper |
| Reconstruction vs. interpretability trade-off | As decomposition becomes finer, reconstruction may worsen but interpretability may improve | Cognitive Revolution podcast |
| InterProt | Visualizer for exploring SAE latents (developed for protein LMs) | https://interprot.com |

## 5. Success Criteria for Interview

- [ ] Can explain SPD's core insight in <2 minutes ("learns which components can be removed")
- [ ] Can articulate why parameter decomposition might be better than SAEs for some use cases (algorithms vs. patterns, unlearning)
- [ ] Can explain MDL principle and why it matters for interpretability
- [ ] Can propose one concrete experiment comparing SPD and SAEs
- [ ] Understand the reconstruction-interpretability trade-off
- [ ] Have read SPD paper and can discuss technical details (rank-one decomposition, masking functions, hyperparameter robustness)
- [ ] Can discuss your application answer (properties of explanations) in relation to his work

## 6. Addressing Your Application Weaknesses

**Weakness 1**: You claimed to have "developed a research project on mechanistic interpretability of language model reasoning processes... identifying circuits responsible for logical inference."

**If asked about this**:
- Be honest: "I described what I wanted to do, not what I've published. I haven't completed that project. What I *have* done is [describe your actual strongest ML work from GSoC/internship]."
- Pivot: "That's why I'm excited about your stream—I want to work on methods research where I can make concrete progress quickly. Comparing SPD and SAEs is a tractable project I could execute in 12 weeks."

**Weakness 2**: Your math background is "statistics, linear algebra, probability theory" from coursework—potentially light for methods research.

**If asked about math depth**:
- Be honest about level: "My math background is from coursework, not research. I'm comfortable with linear algebra and optimization at the level of understanding gradient descent, eigenvalue decomposition, etc. I can read papers with formal proofs, though I'm slower at this than at writing code."
- Emphasize learning ability: "I learn by implementing—when I worked on [GSoC project], I had to understand [specific technical concept], and I got there by reading papers and coding it up."
- Propose practical focus: "For a MATS project, I'd focus on empirical validation of methods rather than theoretical analysis—like, does SPD find more causally important features than SAEs, measured via ablations."

**Weakness 3**: Your interest may seem more applied (reward hacking, safety) than methods-focused (making better interpretability tools).

**If he probes this**:
- Acknowledge it: "I'm more excited about using interpretability to solve safety problems than about interpretability as pure methods research. But I think rigorous methods work is essential—if SAEs are giving us misleading features, applied work built on them is on shaky foundations."
- Connect to his work: "That's why your emphasis on causal importance vs. reconstruction resonates. For safety applications, we need features that are actually causally important, not just reconstructive."

## 7. What NOT to Say

- ❌ "I've done a lot of mechanistic interpretability research" (unless true and verifiable)
- ❌ "I want to understand how transformers work at a deep level" (too vague—everyone says this)
- ❌ "I'm interested in all areas of interpretability" (shows lack of focus)
- ❌ "SAEs are the best interpretability method" (his work questions this)
- ❌ Any claim you can't back up with technical details

## 8. Mock Interview Self-Test

**Question 1**: "Explain SPD in 2 minutes to someone who knows what SAEs are."

**Your answer should include**:
- SAEs decompose activations; SPD decomposes parameters (weights)
- Core idea: learn which parameter components can be removed per input
- Decomposes weights into rank-one subcomponents with learned causal importance masks
- More robust to hyperparameters and scales better than APD (predecessor)
- Advantage: directly identifies algorithms, not input-specific patterns

**Question 2**: "Why might parameter decomposition be better than SAEs for unlearning?"

**Your answer should include**:
- Unlearning = modify model to forget certain data/behaviors
- SAEs work in activation space; editing activations doesn't directly change weights
- SPD works in parameter space; can directly identify and remove components responsible for unwanted behavior
- More surgical: remove specific algorithmic components, not gradient-nudge whole model
- Lee mentioned this as a promising application direction

**Question 3**: "Propose an experiment to test whether MDL is a better objective than sparsity for SAEs."

**Your answer should include**:
- Train two SAEs: one with L1 sparsity penalty, one with MDL penalty
- Evaluate on: feature splitting (how many features per concept?), interpretability (human eval), causal importance (ablation tests)
- Hypothesis: MDL-SAE has fewer, more coherent features
- Measure: description length of model, reconstruction loss, human ratings
- Challenge: defining "complexity" of a feature in LLMs (MNIST used visual complexity)

## 9. Technical Deep-Dive Prep

If Lee asks technical questions, you should be ready to discuss:

### SPD Technical Details
- **Rank-one decomposition**: W = Σ mask_i(x) · (u_i ⊗ v_i)
- **Causal importance function**: mask_i(x) ∈ [0,1], learned via stochastic masking during training
- **Loss function**: Combines reconstruction loss + sparsity penalty on masks
- **Robustness**: SPD handles identity matrices and multi-layer mechanisms (APD failed)
- **Hyperparameters**: Number of components, sparsity penalty strength, learning rate

### MDL-SAEs
- **MDL principle**: Best explanation minimizes L(data|model) + L(model)
- **For SAEs**: reconstruction loss + λ · (model complexity)
- **Model complexity**: Number of features + description length of features
- **Trade-off**: More features = better reconstruction but higher model complexity
- **Independent additivity**: Features should be interpretable without reference to other features

### SAE Architectures (Know the Differences)
- **Standard SAE**: encoder(x) = ReLU(Wx + b), decoder(z) = W^T z
- **Gated SAE**: Separate gating function for whether feature activates
- **TopK SAE**: Fixed sparsity (top-k features active)
- **JumpReLU SAE**: Improved reconstruction (Rajamanoharan, Conmy et al. 2024)

## 10. Honest Self-Assessment

**Your realistic chances with Lee Sharkey**:
- **Moderate** (30-50%)
- **Pros**: Good technical foundation (Python, JAX), thoughtful application answer about explanation properties, genuine interest in methods rigor
- **Cons**: Limited math research background (methods streams often want this), no prior mech interp publications, application claim about "circuits project" may be questioned
- **Best strategy**: Be very honest in interview, focus on projects you can actually execute (empirical comparisons), emphasize learning speed and technical execution ability

**Alternative mentors if Lee doesn't work out**:
- He He (more applied, less math-heavy)
- Arthur Conmy (empirical mech interp, evaluating methods)
- Any evals/monitoring streams (less competitive, more accessible)
