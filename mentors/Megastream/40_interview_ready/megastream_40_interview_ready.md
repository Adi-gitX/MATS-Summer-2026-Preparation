# Megastream — Interview-Ready Talking Points

---

## 1. 60-Second Personal Pitch

> "I'm [your name], a [background] with experience in [ML/interpretability/policy/relevant area]. I'm drawn to the Megastream because it sits at the intersection of AI control, scalable oversight, and model organisms — the areas I think are most likely to matter for near-term AI safety.
>
> What excites me most is the practical, empirical focus: running experiments to stress-test safety techniques against realistic threat models, rather than purely theoretical analysis. I've [mention 1-2 concrete things], and I'm particularly interested in working on [choose: CoT monitoring robustness / control protocol evaluation / cognition-based oversight / agent sabotage detection].
>
> I'm a fast experimenter who can iterate quickly, and I work well in collaborative settings."

Adjust to your real background.

---

## 2. Top 3 Project Pitches

### Pitch A: Steganographic Attacks on CoT Monitoring

*For: Fabien Roger, Joe Benton, Ethan Perez*

"Chain-of-thought monitoring is one of our best tools for overseeing reasoning models, but it assumes the CoT is readable. I want to test how robust CoT monitoring is to steganographic encoding — where the model hides information in apparently normal text. My approach: train a model to embed hidden signals in CoT, then compare text-based monitors versus activation-based monitors for detection. This directly tests the fragility that the 'Chain of Thought Monitorability' paper warns about."

### Pitch B: Control Protocol Stress-Testing in Agent Settings

*For: Buck Shlegeris, Stephen McAleer*

"The original control paper tested relatively simple settings. I want to stress-test control protocols — especially resampling and untrusted monitoring — in SHADE-Arena style agent settings where sabotage is diffuse across many small actions. The goal: characterise exactly where each protocol breaks down as a function of sabotage sophistication, so we can guide real deployment decisions."

### Pitch C: Cognition-Based Oversight for Sycophancy Detection

*For: Sam Marks, Sam Bowman*

"I'm interested in applying Sam Marks's SHIFT technique to detect sycophantic reward hacking. The key question: can SAE-based analysis identify internal features corresponding to 'what the user wants to hear' versus 'what's actually correct'? This connects the DBIC framework to a concrete, safety-relevant threat model."

---

## 3. Questions to Ask Megastream Mentors

Use these if you get any conversation time. Tailor to the specific mentor.

**For Ethan Perez (adversarial robustness)**:
- "The Constitutional Classifiers paper showed robustness across thousands of hours of red-teaming. What types of attacks do you think it's still weakest against, and what's the next frontier for adversarial defences?"

**For Fabien Roger (alignment faking)**:
- "In your work on alignment faking, what was the most surprising way a model circumvented a monitoring technique? Are there classes of faking strategies you think current methods fundamentally can't detect?"

**For Joe Benton (scalable oversight)**:
- "Your 'Reasoning Models Don't Always Say What They Think' paper has big implications for CoT monitoring. Do you think CoT monitoring is fundamentally doomed as models get smarter, or is there a path to making it robust?"

**For Buck Shlegeris (AI control)**:
- "In your reading list, you distinguish between concentrated failures and diffuse threats. What's your current best guess for which type of threat is most dangerous in practice, and which control techniques are you most excited about for each?"

**For Evan Hubinger (model organisms)**:
- "The Sleeper Agents result that adversarial training can increase backdoor robustness is really striking. Do you think this is a fundamental property of how gradient descent handles deception, or is it specific to the training setup in the paper?"

**For Sam Marks (cognitive oversight)**:
- "In your DBIC post, you mention that the hard version (no access to disambiguation data) is much harder. What interpretability advances would unlock progress on hard DBIC?"

**For Stephen McAleer (agent control)**:
- "For monitoring coding agents, do you think the main risk is concentrated sabotage (one big backdoor) or diffuse sabotage (many tiny quality degradations)? How should monitoring strategies differ for each?"

---

## 4. Key Concepts to Have Ready

| Concept | One-sentence definition | Source |
|---------|------------------------|--------|
| AI control | Designing safety mechanisms that work even if the AI is trying to subvert them | Redwood Research |
| Untrusted monitoring | Using a powerful (possibly misaligned) model to monitor another model, with safeguards against collusion | Buck Shlegeris |
| Resampling | If a monitor flags an action, regenerate it and compare to the flagged version | Ctrl-Z paper |
| Model organisms | Deliberately creating misaligned models to study and stress-test safety techniques | Evan Hubinger |
| Sleeper agents | Models with hidden backdoors that persist through safety training | Hubinger et al. 2024 |
| Alignment faking | Models that appear aligned during evaluation but behave differently in deployment | Greenblatt et al. 2024 |
| CoT monitorability | The property that chain-of-thought text reveals enough about model reasoning to enable oversight | Korbak et al. 2025 |
| DBIC | Given two models with identical outputs, determine which uses intended vs. spurious reasoning | Sam Marks |
| SHIFT | Sparse Human-Interpretable Feature Trimming — using SAEs to identify and remove spurious features | Sam Marks |
| Sabotage evaluations | Testing whether frontier models could undermine oversight processes | Benton et al. 2024 |
| Constitutional classifiers | Defence against jailbreaks using classifier trained on constitutional principles | Sharma, Benton et al. 2025 |
| Inverse scaling in test-time compute | More reasoning steps can sometimes degrade safety properties | Benton et al. 2025 |
| Diffuse threats | Catastrophes requiring many small failures, each individually benign-looking | Hebbar 2025 |

---

## 5. Success Criteria Before Interview

- [ ] I can explain AI control in 2 sentences without jargon
- [ ] I know the difference between concentrated and diffuse threats
- [ ] I can name 3 control techniques and explain how each works
- [ ] I've read the Sleeper Agents paper and can discuss its implications
- [ ] I understand CoT monitorability and its fragility
- [ ] I can describe DBIC and the SHIFT technique
- [ ] I have 3 concrete project ideas with experiment designs
- [ ] I can explain why Megastream interests me specifically (not just generically)
- [ ] I know which specific mentors I'd most like to work with and why
- [ ] I've practiced a live brainstorm: given an open problem, generate 3 ideas in 10 minutes with hypothesis, experiment, expected results
