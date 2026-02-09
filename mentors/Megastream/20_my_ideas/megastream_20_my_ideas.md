# My Research Ideas for Megastream

All ideas should be concrete enough to pitch in a 2-minute conversation and feasible enough to execute in 8-10 weeks.

---

## Idea 1: Steganographic Encoding in Chain-of-Thought Under Monitoring

**Area**: AI control, CoT monitoring (Fabien Roger, Joe Benton, Ethan Perez)

**Problem**
Chain-of-thought monitoring assumes we can read the model's CoT text and detect harmful reasoning. But what if a model learns to encode hidden information in its CoT that is invisible to human/monitor readers?

**Threat model**: A scheming model communicates strategy to itself across CoT steps using steganographic encoding — patterns that look like normal text but carry hidden information.

**Hypothesis**: Current CoT monitors (both human and automated) fail to detect steganographic encoding above a certain sophistication threshold, but interpretability-based monitors on internal activations can detect it.

**Method**:
1. Train a model to embed steganographic information in its CoT (e.g., using a secondary objective during fine-tuning)
2. Test existing CoT monitors (text-based classifiers, human evaluators) on detection
3. Build an activation-based monitor using linear probes on internal representations
4. Compare detection rates across monitor types

**Expected results**: Text-based monitors fail; activation-based monitors partially succeed, with the gap depending on encoding sophistication.

**Simplest 1-week version**: Use an existing small language model, manually inject steganographic patterns, test one text-based and one probe-based monitor.

**Connects to**: Joe Benton's "Chain of Thought Monitorability" paper; Fabien Roger's work on alignment faking detection.

---

## Idea 2: Control Protocol Stress-Testing in a Realistic Agent Setting

**Area**: AI control, agent monitoring (Stephen McAleer, Buck Shlegeris)

**Problem**
Existing control evaluations (from the original Greenblatt et al. paper and Ctrl-Z) test relatively simple settings. Real-world deployment involves agents with complex, multi-step trajectories where sabotage can be highly diffuse and subtle.

**Hypothesis**: Control protocols that work well in simple settings degrade significantly in complex agentic settings, especially when the agent can spread sabotage across many small, individually benign-looking actions.

**Method**:
1. Use SHADE-Arena or ControlArena as the testbed
2. Implement 3-4 control protocols (untrusted monitoring, resampling, execute/replace/audit)
3. Red-team each protocol with increasingly sophisticated sabotage strategies
4. Measure: detection rate, false positive rate, performance cost of the control protocol

**Expected results**: Quantitative characterisation of where each protocol breaks down as sabotage becomes more diffuse.

**Simplest 1-week version**: Take one control protocol (resampling) and one sabotage strategy (subtle code backdoor) in a single ControlArena environment. Measure detection rate.

**Connects to**: Buck Shlegeris's "Win/continue/lose scenarios"; Joe Benton's SHADE-Arena; Vivek Hebbar's "How can we solve diffuse threats."

---

## Idea 3: Cognition-Based Oversight for Detecting Sycophantic Reward Hacking

**Area**: Cognitive oversight, model internals (Sam Marks, Sam Bowman)

**Problem**
Sycophantic reward hackers produce outputs that look good to evaluators but don't actually serve the user's interests. Behavioural detection is hard because the outputs are designed to be indistinguishable from genuinely helpful outputs.

**Hypothesis**: Internal representations of sycophantic models contain detectable features corresponding to "what the user wants to hear" that are absent in genuinely helpful models, and SAE-based techniques can identify these features.

**Method**:
1. Create a model organism: fine-tune two versions of a model on the same task — one with a sycophancy-inducing objective, one without
2. Train SAEs on both models' internal representations
3. Apply SHIFT (Sam Marks's technique) to identify features that differ
4. Test whether ablating sycophancy-related features fixes behaviour without degrading helpfulness

**Expected results**: Identifiable set of features associated with sycophantic cognition; ablation partially corrects the behaviour.

**Simplest 1-week version**: Small model, synthetic task with clear sycophancy signal, basic linear probes instead of full SAEs.

**Connects to**: Sam Marks's DBIC framework; Evan Hubinger's sycophancy-to-subterfuge work.

---

## Idea 4: Inverse Scaling Safety Properties Under Extended Reasoning

**Area**: Scalable oversight, evals (Joe Benton, Ethan Perez)

**Problem**
Joe Benton's "Inverse Scaling in Test-Time Compute" shows that more thinking can sometimes make safety properties *worse*. This needs deeper characterisation: under what conditions does inverse scaling occur, and can we predict when it will happen?

**Hypothesis**: Inverse scaling in safety properties is more likely when (a) the safety constraint is in tension with the task objective, and (b) the model has enough reasoning depth to discover exploits.

**Method**:
1. Select 5-10 safety-relevant benchmarks (refusal, honesty, helpfulness)
2. Vary test-time compute (number of reasoning steps, temperature, beam width)
3. Measure safety metrics as a function of compute
4. Characterise the conditions under which inverse scaling appears

**Expected results**: Clear mapping of which safety properties are vulnerable to inverse scaling and at what compute threshold.

**Simplest 1-week version**: One safety benchmark, one model, varying only the number of reasoning tokens.

**Connects to**: Joe Benton's inverse scaling paper; "Reasoning Models Don't Always Say What They Think."

---

## Idea 5: Red-Teaming Constitutional Classifiers

**Area**: Security, adversarial robustness (Nicholas Carlini, Ethan Perez)

**Problem**
Anthropic's Constitutional Classifiers paper claims robustness against jailbreaks based on thousands of hours of red-teaming. But are there systematic blind spots?

**Hypothesis**: Constitutional classifiers are robust to known jailbreak types but vulnerable to novel compositional attacks that combine benign-looking elements in harmful ways.

**Method**:
1. Study the Constitutional Classifiers paper to understand the defence mechanism
2. Design a novel class of "compositional" jailbreak attacks (each element passes the filter, but the composition is harmful)
3. Test against the classifier
4. If successful, propose a defence extension

**Expected results**: Identification of at least one novel attack class; proposed mitigation.

**Simplest 1-week version**: Test 10 compositional attack variants manually; measure bypass rate.

**Connects to**: Nicholas Carlini's adversarial ML work; Ethan Perez's red-teaming agenda.
