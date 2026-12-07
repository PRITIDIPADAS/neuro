# NeuroWeave: The Computational Mind Lab

**Tagline:** The mind is not a black box — but a text classifier is not a brain scanner.

**One-line pitch:** NeuroWeave is an interactive computational neuroscience lab where students can experiment with spiking-neuron dynamics, explore a simplified synaptic learning rule, and inspect Bangla-English code-switched language data while seeing exactly where observable text ends and claims about the brain must stop.

---

## About the project

### Inspiration

Some of the most fascinating processes in neuroscience are difficult to observe directly. A neuron accumulates electrical input before firing. Synaptic connections change with activity. Memory, language, attention, and behaviour emerge from complex systems that cannot be reduced to a single visible signal.

At the same time, AI tools are increasingly being used to interpret language, including language associated with mental health. It is tempting to turn a sentence into a confident score and call that score a window into someone's mind. But words are observable behaviour; neural activity is a different kind of evidence.

I wanted to build a project that makes neuroscience more tangible without making its claims bigger than its evidence. NeuroWeave brings a small neural simulation, a synaptic-learning experiment, and a Bangla-English language-analysis workspace into one interactive environment. Its central idea is scientific transparency: let people change the parameters, inspect the calculations, and understand the limitations beside the results.

The multilingual component also matters. Bengali-English code-switching and Banglish transliteration deserve tools that do not silently assume that all language is English or that script and language are interchangeable.

### What it does

NeuroWeave is a browser-based computational mind lab with four connected modules:

**1. Neural Dynamics Lab**

An interactive leaky integrate-and-fire (LIF) network lets users change input drive and firing threshold, step through the simulation, or run a batch of time steps. A network visualization and live counters show simulated activity, spike counts, and time steps. Users can see how changing a model parameter alters its behaviour.

**2. Synaptic Plasticity Sandbox**

A simplified Hebbian co-activation experiment lets users adjust pre-synaptic activity, post-synaptic activity, and learning rate. Pairing activity updates a bounded synaptic weight, and a chart records the weight history. It is a way to explore a learning-rule idea, not a complete biological account of memory formation.

**3. Language Feature Lab**

Users can enter Bengali, English, Banglish, or mixed writing and inspect observable text descriptors: token count, Bengali-script and Latin-script token counts, mixed-script composition, lexical diversity, token length, and sentence-level features. The interface explains that Latin-script Banglish is not automatically English and that script proportions are not psychological measurements.

**4. Dataset Studio**

Researchers can import a CSV, inspect its actual column names, select the text column and an optional existing annotation column, and run a descriptive audit. The workspace is designed for local inspection: row counts, missing text, annotation distribution, and descriptive language summaries are calculated in the browser. The app does not upload the file to a server or train a diagnostic classifier.

**5. Research Notes**

A dedicated research section explains the question, model assumptions, equations, intended dataset workflow, references, limitations, and responsible-use principles.

### How we built it

The prototype is implemented with HTML, CSS, and vanilla JavaScript. It runs in a modern browser without a package installation, paid API key, account, or backend.

The neural module uses a discrete leaky integrate-and-fire teaching model. Its basic update is:

\[
v_{t+1} = v_t - \lambda v_t + I_t
\]

where \(v_t\) is the current membrane-potential state, \(\lambda\) is a leak parameter, and \(I_t\) is the input contribution. When the state reaches the selected threshold, the simulated neuron emits a spike and resets. The implementation includes a simple network visualization and a short refractory state.

The plasticity sandbox uses a bounded co-activation update:

\[
w_{t+1} = \operatorname{clip}\left(w_t + \eta x_{\mathrm{pre}}x_{\mathrm{post}},\,0.1,\,1.0\right)
\]

where \(w\) is the displayed connection weight, \(\eta\) is the learning rate, and \(x_{\mathrm{pre}}\) and \(x_{\mathrm{post}}\) are activity values selected by the user.

For language analysis, a Unicode-aware tokenizer extracts observable text features. A script-mixture descriptor is calculated from the Bengali-script and Latin-script token shares:

\[
C = 4p_Bp_L
\]

where \(p_B\) and \(p_L\) are the respective token proportions. This is a text-composition statistic, not a score for distress, emotion, cognition, memory, attention, or brain activity.

The CSV workflow uses the browser File API and a lightweight CSV parser that handles quoted cells. Users select columns after importing the file because the exact dataset schema should be inspected rather than guessed. The code is browser-first and has no data-upload endpoint.

### Challenges we ran into

**Connecting neuroscience and language without confusing the evidence.** Neural simulations and text descriptors are related to different scientific questions. We kept them in separate modules and explicitly avoided presenting language statistics as direct evidence of biological activity.

**Working with Bengali, English, and Banglish.** Bengali script, Latin script, and transliteration create distinctions that an English-only pipeline can miss. The current prototype makes script-level features visible and states that script is not the same as language identity.

**Avoiding assumptions about the dataset schema.** The Kaggle resource's column guide was not available to the build environment. Rather than invent column names, the Dataset Studio asks the researcher to inspect the CSV headers and select the relevant fields.

**Keeping sensitive data private.** A mental-health-related dataset requires more care than an ordinary toy dataset. The current implementation performs CSV analysis in the browser session and does not send imported text to a backend. It also warns against using identifiable or private records in a public demo.

**Choosing scientific honesty over inflated claims.** The LIF and Hebbian components are deliberately simplified. The language module reports descriptive features only. There are no invented accuracy figures, clinical outcomes, or unsupported claims of predictive performance.

### Accomplishments that we're proud of

- Built a working, interactive neuroscience experience rather than a static slide deck.
- Connected an adjustable spiking-neuron network with an inspectable synaptic-learning experiment.
- Created a Bangla-English text feature explorer that exposes its calculations and language/script distinctions.
- Added a schema-flexible CSV workflow for local dataset inspection.
- Made privacy, scientific limitations, and responsible interpretation part of the interface itself.
- Kept the prototype lightweight: no paid API, backend service, or complex installation is required.
- Prepared a documented research plan, scientific notes, references, and a judge-facing demonstration walkthrough.

### What we learned

A neuroscience project becomes more credible when it makes its assumptions visible. A model that can be changed and inspected is more educational than an unexplained output. A descriptive language feature is useful when its definition is clear—and dangerous when it is presented as something it does not measure.

We also learned that multilingual analysis requires attention to script, transliteration, tokenization, dialect, context, and annotation quality. Bengali written in Latin characters cannot simply be treated as English, and a dataset label should never be assumed to be a clinical diagnosis without understanding how it was created.

Most importantly, we learned that scientific restraint is not a limitation on innovation. It is part of good engineering.

### What's next for it

1. Add dedicated unit tests for Bengali Unicode, Banglish transliteration, mixed-script tokens, punctuation, empty text, and CSV edge cases.
2. Document the dataset release, schema, annotation guide, license, provenance, and consent basis before reporting dataset findings.
3. Conduct a reproducible descriptive analysis only after verifying that the dataset can be used for the intended purpose.
4. Add privacy-preserving aggregate export and clearer uncertainty/sampling diagnostics.
5. Seek feedback from neuroscience, computational-linguistics, and research-ethics mentors.
6. Explore more advanced neural models and language-specific tokenization only when their assumptions can be explained and validated.

Any future predictive or clinical direction would be a separate research project requiring qualified supervision, appropriate ethics review, privacy safeguards, and independent validation. It is outside the scope of this educational prototype.

---

## Scientific scope and responsible use

NeuroWeave is an educational and research-literacy prototype. It is **not** a medical device, screening tool, diagnostic system, or treatment service. It does not diagnose neurological or mental-health conditions, produce an individual risk score, recommend treatment, measure EEG/fMRI, or infer a person's mental state from text.

The LIF and Hebbian models are simplified teaching demonstrations. They are not person-specific brain simulations or complete accounts of biological learning. Language features describe the text that was entered; they do not measure the writer's neural state.

The optional Kaggle resource is the creator's **Code-Switched Psycholinguistic Distress Dataset**. The dataset itself is not redistributed with the prototype. The bundled examples are synthetic. Before using the actual dataset, check its current license, release/version, provenance, consent basis, annotation guide, privacy requirements, and applicable research-ethics expectations. Existing labels must be treated as annotations with their own provenance, not automatically as clinical diagnoses.

No human or animal experiments are included in this project. No experimental results or model-performance figures are claimed.

## Built with

The following is a set of 25 tags suitable for the Devpost **Built with** field:

1. HTML
2. CSS
3. JavaScript
4. HTML5 Canvas
5. Computational Neuroscience
6. Neuroscience
7. Neural Networks
8. Spiking Neural Networks
9. Leaky Integrate-and-Fire
10. Synaptic Plasticity
11. Hebbian Learning
12. Computational Linguistics
13. Natural Language Processing
14. Bengali Language
15. English Language
16. Code-Switching
17. Unicode
18. CSV
19. Data Visualization
20. Data Analysis
21. Privacy by Design
22. Responsible AI
23. Scientific Computing
24. Educational Technology
25. Kaggle

## Try it out

- **Project repository:** https://github.com/PRITIDIPADAS/neuro
- **Interactive app source:** https://github.com/PRITIDIPADAS/neuro/blob/main/index.html
- **Run instructions and scientific overview:** https://github.com/PRITIDIPADAS/neuro#readme
- **Project plan:** https://github.com/PRITIDIPADAS/neuro/blob/main/docs/PROJECT_PLAN.md
- **Dataset resource:** https://www.kaggle.com/datasets/pritidipadas/code-switched-psycholinguistic-distress-dataset

The repository contains the browser app source. To run it locally, clone or download the repository, open a terminal in the project folder, run **python -m http.server 8000**, and visit **http://localhost:8000**.

## References

1. Izhikevich, E. M. (2003). *Simple Model of Spiking Neurons*. IEEE Transactions on Neural Networks, 14(6), 1569–1572. https://doi.org/10.1109/TNN.2003.820440
2. Hebb, D. O. (1949). *The Organization of Behavior: A Neuropsychological Theory*. Wiley.
3. Gerstner, W., & Kistler, W. M. (2002). *Spiking Neuron Models: Single Neurons, Populations, Plasticity*. Cambridge University Press.
4. Le Glaz, A., et al. (2021). Machine learning and natural language processing in mental health: systematic review. *Journal of Medical Internet Research*, 23(5), e15708. https://doi.org/10.2196/15708
5. Chancellor, S., & De Choudhury, M. (2020). Methods in predictive techniques for mental health status on social media: a critical review. *npj Digital Medicine*, 3, 43. https://doi.org/10.1038/s41746-020-0233-7

## Attribution and AI disclosure

Created by **Pritidipa Das** for NeuroQuest 2026. AI-assisted development tools were used during implementation and drafting. The project owner is responsible for reviewing the code, scientific explanations, references, dataset permissions, and final submission.