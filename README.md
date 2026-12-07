# NeuroWeave — The Computational Mind Lab

**An interactive computational neuroscience playground for neural dynamics, synaptic learning, and Bangla-English language exploration.**

> The mind is not a black box — but a text classifier is not a brain scanner.

NeuroWeave is built for **NeuroQuest 2026: Exploring the Science of the Mind**. It combines an adjustable leaky integrate-and-fire neural-network simulation, a simplified Hebbian plasticity sandbox, a Bangla-English text feature explorer, and a local CSV dataset studio.

## Open the project

- **Project repository:** https://github.com/PRITIDIPADAS/neuro
- **Interactive browser app:** [index.html](./index.html)
- **Complete Devpost project story:** [docs/DEVPOST_COPY.md](./docs/DEVPOST_COPY.md)
- **Prototype plan:** [docs/PROJECT_PLAN.md](./docs/PROJECT_PLAN.md)
- **Scientific notes:** [docs/SCIENCE.md](./docs/SCIENCE.md)
- **Judge demo script:** [docs/DEMO_SCRIPT.md](./docs/DEMO_SCRIPT.md)

- https://pritidipadas.github.io/neuro/

## Run locally

The app is browser-based and requires no package installation, API key, login, or backend.

Run **python -m http.server 8000** from the repository folder, then open **http://localhost:8000** in a modern browser.

## The four interactive labs

| Module | What it does |
|---|---|
| Neural dynamics | Adjust input drive and firing threshold; inspect a leaky integrate-and-fire simulation, network activity, and spike counts |
| Synaptic plasticity | Change pre/post activity and learning rate; observe a bounded Hebbian weight update |
| Language feature lab | Inspect Bengali/Latin script counts, code-mix descriptors, lexical diversity, and token statistics |
| Dataset studio | Import a CSV locally, select text and optional annotation columns, inspect missingness and descriptive summaries |

## Research dataset

The intended optional dataset is the creator's [Code-Switched Psycholinguistic Distress Dataset on Kaggle](https://www.kaggle.com/datasets/pritidipadas/code-switched-psycholinguistic-distress-dataset).

The app does not assume the dataset's schema. Import a CSV, inspect its headers, and select the relevant columns yourself. The actual Kaggle dataset is not bundled or redistributed. Synthetic examples are used for demonstration. Verify the current license, provenance, consent basis, annotation guide, privacy requirements, and ethics requirements before research use.

## Scientific and ethical boundaries

- This is an educational prototype, not a clinical system or medical device.
- It does not diagnose, predict risk, recommend treatment, or infer an individual's mental state from text.
- It does not measure EEG, fMRI, or real neural activity.
- The LIF and Hebbian modules are simplified teaching models, not full biological simulations.
- Text features are descriptive statistics, not psychological or neurological measurements.
- CSV processing is performed in the browser session; the app has no backend upload endpoint.
- Do not put private, identifying, or sensitive participant records in a public repository or demo.
- No human or animal experiments or clinical validation are claimed.

## References

1. Izhikevich (2003), *Simple Model of Spiking Neurons*. https://doi.org/10.1109/TNN.2003.820440
2. Hebb (1949), *The Organization of Behavior*.
3. Gerstner & Kistler (2002), *Spiking Neuron Models*.
4. Le Glaz et al. (2021), NLP in mental health systematic review. https://doi.org/10.2196/15708
5. Chancellor & De Choudhury (2020), predictive techniques for mental-health status on social media: critical review. https://doi.org/10.1038/s41746-020-0233-7

## Attribution

Created by **Pritidipa Das**. AI-assisted development was used and is disclosed in the project materials. Review the source, scientific claims, references, and dataset permissions before presentation.
