# NeuroQuest 2026 — Devpost submission draft

## Project title

**NeuroWeave: The Computational Mind Lab**

## Elevator pitch

NeuroWeave is an interactive neuroscience playground that lets people perturb a spiking-neuron model, watch a simplified synaptic learning rule in action, and audit Bangla-English code-switched language data—while making it unmistakably clear where computational models end and real-world brain inference begins.

## Inspiration

Neuroscience is full of powerful ideas that are difficult to see. A neuron integrates signals before firing; connections can change with activity; language is a complex behavior shaped by many interacting systems. Yet educational tools often teach these topics separately, while AI-for-mental-health demos can move too quickly from a sentence to a confident label.

We wanted to build a different kind of mind lab: one where users can change the assumptions themselves, inspect the resulting behavior, and understand what a dataset can and cannot establish. Our focus on Bangla-English code-switching also creates an opportunity to examine multilingual text without treating English-only assumptions as universal.

## What it does

NeuroWeave contains four connected experiments:

1. **Neural Dynamics Lab:** an adjustable leaky integrate-and-fire model. Users vary input drive and firing threshold, run the simulation, and inspect membrane traces and spike counts.
2. **Synaptic Plasticity Sandbox:** a simplified bounded Hebbian rule. Users change pre- and post-synaptic activity, apply pairings, and watch the connection weight evolve.
3. **Language Feature Lab:** an inspectable feature extractor for Bengali, English, and mixed writing. It reports token count, script counts, a script-mixture descriptor, lexical diversity, and average token length.
4. **Dataset Studio:** a browser-local CSV workspace. Users choose their actual text and optional annotation columns, then inspect missing text, dataset size, mean script-mixture descriptor, and existing annotation counts.

The project does not diagnose or predict distress, emotion, memory, attention, or any neurological condition. Language descriptors are not brain measurements.

## How we built it

The prototype uses HTML, CSS, and vanilla JavaScript. The neural simulator implements a small discrete leaky integrate-and-fire teaching model. The plasticity sandbox applies a bounded co-activation update. Unicode-aware text processing calculates transparent token and script descriptors. The CSV workspace uses the browser File API and computes summaries locally; there is no backend, model API, account system, or data upload endpoint.

The optional research dataset is the creator's [Code-Switched Psycholinguistic Distress Dataset on Kaggle](https://www.kaggle.com/datasets/pritidipadas/code-switched-psycholinguistic-distress-dataset). The dataset itself is not redistributed in this repository. The app does not assume fixed column names; a researcher imports their licensed copy and selects columns manually.

## Challenges we ran into

- **Separating evidence types:** neural simulations and language observations are related to neuroscience in different ways. We designed separate modules and explicit limitations rather than presenting text statistics as biological evidence.
- **Multilingual text:** Bengali Unicode, Latin script, and Banglish transliteration do not fit a simple English-only pipeline. The first version therefore exposes script-level statistics and documents that Latin script is not synonymous with English.
- **Unknown dataset schema:** instead of hard-coding column names, the CSV workflow lets the user inspect headers and choose the relevant columns.
- **Privacy by design:** the data studio processes CSV content in the browser session and does not send it to a server.
- **Scientific scope:** the simulations are educational models, not full biological accounts. We made the equations and simplifications visible.

## Accomplishments that we're proud of

- A cohesive, interactive neuroscience experience that runs without paid APIs or package installation.
- A working LIF neural-dynamics experiment and live synaptic-weight sandbox.
- A Bangla-English text feature explorer designed around observable, explainable measurements.
- A local CSV audit that does not assume the dataset schema.
- Clear scientific limitations and privacy safeguards embedded in the user experience.

## What we learned

An impressive neuroscience prototype does not need to exaggerate what it knows. It is more useful when users can inspect a model, alter a parameter, reproduce a descriptive calculation, and identify the boundary between a computational demonstration and a scientific conclusion. Multilingual text analysis also requires attention to script, transliteration, annotation, context, and dataset provenance.

## What's next for it

We plan to add systematic tests for Bengali Unicode and CSV edge cases, richer language-specific analysis with linguist review, privacy-preserving aggregate export, and feedback from neuroscience and research-ethics mentors. Any future predictive or clinical direction would require an entirely separate validated research protocol and is outside the scope of this prototype.

## Project materials

- Source: repository `index.html`
- Scientific notes: `docs/SCIENCE.md`
- Prototype plan: `docs/PROJECT_PLAN.md`
- Dataset: linked Kaggle resource above; not bundled
- Demo walkthrough: `docs/DEMO_SCRIPT.md`

## AI disclosure

AI-assisted development tools were used during implementation and drafting. The project owner reviewed and adapted the material; all scientific claims and references should be checked before submission.
