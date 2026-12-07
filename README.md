# NEUROWEAVE — THE COMPUTATIONAL MIND LAB

**A transparent neuroscience playground for neural dynamics, synaptic learning, and code-switched language analysis.**

Built for **NeuroQuest 2026: Exploring the Science of the Mind** by Pritidipa Das.

> **The mind is not a black box — but a text classifier is not a brain scanner.**

## Try the prototype

Open **[index.html](./index.html)**. It is a self-contained, responsive browser app: no installation, API key, backend, or account is required. It can also be served locally with:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## The idea

NeuroWeave links two different but carefully separated views of the mind:

1. **A computational model of neural information processing** — an adjustable leaky integrate-and-fire network and an inspectable synaptic co-activation experiment.
2. **A descriptive language-data workspace** — transparent measurements of Bengali/Latin script composition and basic text statistics, plus a local CSV audit designed for the author's Bangla-English code-switched dataset.

This is deliberately not an “AI that reads minds.” Language features are properties of text, not direct measurements of memory, attention, distress, emotion, cognition, or neural activity. The neural simulations are toy teaching models, not reconstructions of a human brain.

## What judges can interact with

| Lab | Interactive proof | Scientific boundary |
|---|---|---|
| Neural dynamics | Adjust input drive and threshold; run or step a LIF model; inspect membrane trace and spike count | Simplified computational model, not a human brain simulation |
| Synaptic plasticity | Change pre/post activity; apply a bounded Hebbian update; inspect weight history | Pedagogical co-activation rule, not a full model of memory |
| Language features | Examine Bengali/Latin script counts, mixture descriptor, lexical diversity, token length | Text composition only; no psychological inference |
| Dataset studio | Import CSV in browser, choose text and optional annotation columns, inspect missingness and label counts | Descriptive audit only; no classifier or diagnosis |
| Research notes | Review hypotheses, methods, references, limits, and safeguards | No fabricated findings or clinical claims |

## Language feature definitions

Let (p_B) and (p_L) be the observed shares of Bengali-script and Latin-script tokens. The displayed composition descriptor is:

[
C = 4p_Bp_L
]

It is highest when the two counted script groups are balanced. It is only a script-mixture statistic. Latin-script Banglish is counted as Latin script. Lexical diversity is unique normalized tokens divided by token count.

## Dataset connection

The intended optional dataset is the creator's Kaggle resource: [Code-Switched Psycholinguistic Distress Dataset](https://www.kaggle.com/datasets/pritidipadas/code-switched-psycholinguistic-distress-dataset).

The app does **not** assume its column schema. Import the CSV, inspect its headers, and select the text column and (optionally) an existing annotation column. The live app processes the file in browser memory; it is not uploaded to a server. Bundled demo examples are synthetic and are not records from the Kaggle dataset.

Before research use or redistribution, verify the dataset's current license, version, provenance, consent basis, annotation guide, and applicable ethics requirements. Do not place identifiable or private participant records in a public repository or demo.

## Research plan

**Question:** How can an educational platform connect transparent neural-dynamics simulations with reproducible descriptive analysis of code-switched text while making the inference boundaries explicit?

**Hypotheses to test:** (1) Input drive and firing threshold will visibly alter spike patterns in the LIF model. (2) Co-activation will increase the toy Hebbian weight. (3) Bengali/Latin script proportions will describe text composition but are insufficient to infer a writer's psychological state.

**Protocol:** Demonstrate the model using controlled parameter changes; inspect the CSV schema and missingness; document the dataset version and label definitions; run descriptive summaries only; report limitations and avoid claims of prediction, diagnosis, causality, or clinical validity.

## Scientific foundations

- Izhikevich, E. M. (2003). *Simple Model of Spiking Neurons*. IEEE Transactions on Neural Networks. https://doi.org/10.1109/TNN.2003.820440
- Hebb, D. O. (1949). *The Organization of Behavior*.
- Gerstner, W. & Kistler, W. M. (2002). *Spiking Neuron Models*.
- Le Glaz et al. (2021). *Machine learning and natural language processing in mental health: systematic review*. https://doi.org/10.2196/15708
- Chancellor & De Choudhury (2020). *Methods in predictive techniques for mental health status on social media: a critical review*. https://doi.org/10.1038/s41746-020-0233-7

## Responsibility, ethics, and AI disclosure

- Educational prototype only. It does not diagnose, predict clinical risk, recommend treatment, or make decisions about people.
- No human or animal experiments are included.
- No backend, analytics, telemetry, or model API is used.
- The sample entries are synthetic. No experimental results or accuracy metrics are invented.
- AI-assisted development was used; this is disclosed rather than presented as unaided work.
- Human-subject research requires appropriate consent, ethical review, privacy safeguards, and qualified supervision.

## Project links

- [Live source: index.html](./index.html)
- [Kaggle dataset](https://www.kaggle.com/datasets/pritidipadas/code-switched-psycholinguistic-distress-dataset)
- [NeuroQuest 2026 rules](https://neuro-quest.devpost.com/rules)

**Made by Pritidipa Das · NeuroQuest 2026**
