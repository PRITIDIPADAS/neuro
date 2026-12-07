# Scientific Notes and Inference Boundaries

## 1. Computational neuroscience module

The neural module is a discrete leaky integrate-and-fire (LIF) teaching model. A state variable accumulates an input contribution while decaying by a leak term. Reaching a threshold generates a spike and resets the state.

`v[t+1] = v[t] - lambda*v[t] + I[t]`

This model is intentionally small. It does not represent detailed ion-channel kinetics, realistic morphology, synaptic conductance, network topology, biological heterogeneity, or a particular person's brain. It is useful for demonstrating thresholding, integration, leak, and parameter sensitivity.

## 2. Synaptic plasticity module

The sandbox uses a bounded co-activation rule:

`w[t+1] = clip(w[t] + eta*x_pre*x_post, 0.1, 1.0)`

The rule illustrates one high-level intuition associated with Hebbian learning: correlated activity can strengthen a connection in a simplified model. Real synaptic plasticity includes timing dependence, multiple molecular pathways, inhibitory regulation, homeostasis, metaplasticity, and many other mechanisms. The sandbox is not a complete theory of learning or memory.

## 3. Text descriptors

The language interface tokenizes text into Unicode letter/number groups and counts tokens containing Bengali-script characters and Latin characters. It reports total tokens, counts, script-mixture descriptor, lexical diversity, and mean token length.

`C = 4*pB*pL`

Where `pB` and `pL` are proportions among all tokens. The measure is only a descriptive script-composition statistic; tokens that include both scripts may contribute to both counts in the current simple implementation. It is not a validated measure of language proficiency, identity, code-switch competence, affect, cognition, distress, or brain function.

Banglish transliteration is written in Latin characters and is therefore counted as Latin script. This does not imply that a Banglish token is English. Language identification, transliteration recognition, code-switch boundary annotation, and sociolinguistic interpretation require more advanced methods and human validation.

## 4. Dataset handling

The optional Kaggle dataset is not copied into the repository. The browser import flow lets the researcher choose the text column and optional annotation column. No model is trained, no diagnostic score is generated, and no causal claim is made.

Before interpreting data, document:
- Dataset source, release/version, and license.
- Collection and consent basis.
- Unit of analysis and sampling method.
- Annotation instructions and inter-annotator reliability, if available.
- Language distribution, script distribution, transliteration, and code-switch patterns.
- Missingness, duplicates, label balance, and exclusions.
- Privacy safeguards and research ethics review status.

An existing dataset label must be described as an annotation with its own provenance. It should not be renamed as a clinical diagnosis unless it was produced under an appropriate validated clinical process.

## 5. Responsible scope

NeuroWeave is an educational prototype, not a medical device, screening service, diagnostic product, or treatment recommendation system. It must not be used to classify, rank, monitor, or make decisions about individuals. No human or animal experiment is part of this build.

A credible future research study would require domain-expert supervision, a preregistered question, suitable ethics approval, legally and ethically sourced data, a robust linguistic protocol, independent validation, and a careful account of limitations.

## References

1. Izhikevich, E. M. (2003). Simple Model of Spiking Neurons. *IEEE Transactions on Neural Networks*, 14(6), 1569–1572. https://doi.org/10.1109/TNN.2003.820440
2. Hebb, D. O. (1949). *The Organization of Behavior: A Neuropsychological Theory*. Wiley.
3. Gerstner, W. & Kistler, W. M. (2002). *Spiking Neuron Models: Single Neurons, Populations, Plasticity*. Cambridge University Press.
4. Le Glaz, A. et al. (2021). Machine learning and natural language processing in mental health: systematic review. *Journal of Medical Internet Research*. https://doi.org/10.2196/15708
5. Chancellor, S. & De Choudhury, M. (2020). Methods in predictive techniques for mental health status on social media: a critical review. *npj Digital Medicine*. https://doi.org/10.1038/s41746-020-0233-7
