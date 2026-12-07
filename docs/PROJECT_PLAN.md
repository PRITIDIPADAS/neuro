# NeuroWeave — Prototype and Research Plan

## One-line concept

An inspectable computational neuroscience lab that lets learners perturb neural models, explore a simple learning rule, and audit Bangla-English code-switched text without confusing observable language patterns with brain measurements.

## The research gap

Educational neuroscience demonstrations often sit in separate silos: neural simulations teach membrane dynamics, while language-analysis projects focus on text classifiers. NeuroWeave joins these lenses in one interactive workspace but explicitly separates what each can establish. The aim is not to make a grander diagnostic claim; it is to make assumptions, variables, and inference limits visible.

## Objectives

1. Give users direct control over a small leaky integrate-and-fire model.
2. Demonstrate a bounded Hebbian co-activation update.
3. Expose transparent, reproducible language descriptors for Bengali, English, and mixed-script text.
4. Allow a researcher to inspect their own CSV schema and basic quality indicators without transmitting text to a server.
5. Provide a responsible research protocol and clear public-facing explanation.

## Prototype architecture

- **Presentation:** single-page HTML/CSS interface with responsive sections and accessible form controls.
- **Simulation:** client-side JavaScript implementing a discrete LIF update and simple bounded Hebbian rule.
- **Text feature extraction:** Unicode-aware tokenization and script counting.
- **Dataset import:** File API reads CSV into browser memory; user selects relevant columns; descriptive aggregate summaries are computed locally.
- **Storage/network:** no backend, analytics, remote model call, or data persistence.

## Modules

### A. Neural dynamics

The model updates a teaching membrane state through leak and input. It emits a spike at a user-set threshold and resets. Controls expose input drive and threshold. The display reports step count, spike count, membrane value, and a trace.

### B. Synaptic plasticity

A simple rule updates the connection weight in response to pre- and post-unit activity. Weight is bounded so the demonstration remains stable and easy to inspect. The live history makes the update visible.

### C. Language feature lab

For the entered text, the interface reports token count, Bengali-script and Latin-script counts, their shares, a simple script-mixture descriptor, lexical diversity, and mean token length. This does not estimate a writer's mental state.

### D. Dataset studio

Users import a CSV, inspect headers, select a text column and optional pre-existing annotation column, then inspect row count, missing text, mean script-mixture descriptor, and counts of existing annotations. Annotation names are treated as dataset labels—not diagnoses.

## Mathematical definitions

A simple discrete leaky integrate-and-fire update is used:

`v[t+1] = v[t] - lambda*v[t] + I[t]`

When the state reaches threshold, the model emits a spike and resets. This is a pedagogical simplification.

The toy Hebbian update is:

`w[t+1] = clip(w[t] + eta*x_pre*x_post, 0.1, 1.0)`

For script composition, let `pB` and `pL` be Bengali-script and Latin-script token proportions:

`C = 4*pB*pL`

This descriptor is a deterministic function of text token composition. It is not a psychological or biological measure.

## Dataset protocol

Dataset: [Code-Switched Psycholinguistic Distress Dataset](https://www.kaggle.com/datasets/pritidipadas/code-switched-psycholinguistic-distress-dataset).

Before reporting any result:
1. Record the exact dataset version/date and file hash.
2. Read the data card, license, annotation instructions, collection method, and consent/ethics information.
3. Identify the unit of analysis and remove duplicates where justified.
4. Inspect column names, encoding, missingness, class balance, and language/script coverage.
5. Define the handling of Bengali Unicode, Banglish transliteration, punctuation, emojis, mixed-script tokens, and empty rows.
6. Distinguish original human annotation from any later derived category.
7. Avoid individual-level prediction or clinical interpretation.
8. Report only descriptive findings supported by the actual data and disclose all exclusions.

The Kaggle data is not bundled with this project. The bundled demonstration text is synthetic. No dataset statistics or model performance claims are pre-filled.

## Evaluation plan

- **Model behavior:** change input drive and threshold; record whether expected changes appear in the spike trace and counts.
- **Plasticity behavior:** vary both activity values and verify weight changes are monotonic under the displayed rule and remains bounded.
- **Feature correctness:** test Bengali-only, English-only, mixed-script, punctuation-only, and empty text.
- **CSV integrity:** test quoted commas, escaped quotes, missing values, alternate column orders, and malformed quotes.
- **Privacy:** verify the prototype has no network endpoint or telemetry and imported text remains in the browser session.
- **Usability:** ask a peer to complete the four-module walkthrough and record observed friction.

## Success criteria

- The four interactive modules work without a server backend or paid API.
- The equations and outputs are consistent with the code.
- The CSV import does not assume a fixed dataset schema.
- Every example is labeled as synthetic or user-imported.
- The presentation never equates text features with neurological measurements or clinical diagnoses.
- A judge can complete the demonstration in roughly three minutes.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Language features are over-interpreted | Explicit labels, definitions, and no diagnostic output |
| Dataset schema differs from assumptions | User selects columns after import |
| Labels are treated as ground truth | Show as existing annotations; document provenance |
| Private text is exposed | Local-only processing; warning against identifiable records |
| Toy simulation is presented as a human brain | State scope and simplifications beside each model |
| Unverified results are implied | No fabricated metrics; no classifier in this prototype |

## Future work

- Add unit tests for Unicode classification and CSV edge cases.
- Add downloadable, privacy-preserving aggregate report generation.
- Add language-specific tokenization only after evaluation with native speakers and linguists.
- Add uncertainty and sampling diagnostics for descriptive summaries.
- Seek neuroscience, linguistics, and research-ethics feedback before expanding claims.
