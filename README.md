# NEUROWEAVE — THE COMPUTATIONAL MIND LAB

An interactive browser-based neuroscience prototype for NeuroQuest 2026. Explore a leaky integrate-and-fire network, a simplified Hebbian learning rule, Bangla-English code-switched text features, and local CSV dataset auditing.

## Core idea

NeuroWeave keeps two evidence types separate: neural dynamics are explored through a simplified computational model; language is examined through observable text features. A code-switching statistic is not a brain measurement, a mental-state detector, or a diagnosis.

## Source package

The complete runnable source, documentation, synthetic demo CSV, and smoke tests are included in **NeuroWeave-Prototype.zip** in this repository. Download and extract the archive, then run a local server from the extracted project folder:

    python -m http.server 8000

Open http://localhost:8000.

## Modules

1. Neural dynamics — adjustable leaky integrate-and-fire network.
2. Synaptic plasticity — bounded Hebbian co-activation sandbox.
3. Language features — script shares, token count, lexical diversity, token length, and sentence descriptors.
4. Dataset studio — browser-local CSV import, column selection, missing-text audit, and descriptive annotation summaries.
5. Research notes — hypotheses, method, scientific limits, and references.

## Dataset

The optional research dataset is the author's Code-Switched Psycholinguistic Distress Dataset on Kaggle: https://www.kaggle.com/datasets/pritidipadas/code-switched-psycholinguistic-distress-dataset. The real dataset is not bundled. The source archive contains only synthetic example text. Import your CSV in the browser; inspect and select the real columns yourself. Confirm the dataset's license, version, provenance, consent basis, and annotation guide before research use.

## Responsible use

This is an educational prototype, not a clinical system. It does not diagnose, predict risk, recommend treatment, measure EEG/fMRI, or infer a person's mental state from language. CSV processing occurs in browser memory and uploaded text is not sent to a backend. Do not upload identifiable or private records to a public demo.

## References

- Izhikevich (2003), Simple Model of Spiking Neurons. https://doi.org/10.1109/TNN.2003.820440
- Hebb (1949), The Organization of Behavior.
- Gerstner & Kistler (2002), Spiking Neuron Models.
- Le Glaz et al. (2021), Machine learning and natural language processing in mental health: systematic review. https://doi.org/10.2196/15708
- Chancellor & De Choudhury (2020), Methods in predictive techniques for mental health status on social media: a critical review. https://doi.org/10.1038/s41746-020-0233-7

## Acknowledgement

Created by Pritidipa Das. AI-assisted development was used and is disclosed in the project materials. Review the full documentation before presenting scientific claims.
