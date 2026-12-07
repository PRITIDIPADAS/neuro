# NeuroWeave — 3-minute judge demonstration

## Opening (0:00–0:25)

“NeuroWeave is a computational mind lab. It brings together neural dynamics, a simple learning rule, and Bangla-English text analysis—but it does not pretend that a text classifier can read the brain. Every model is inspectable, every feature is defined, and the limits are part of the interface.”

## 1. Neural dynamics (0:25–1:05)

Open **Neural Dynamics**. Point to input drive and threshold.

“Here is a leaky integrate-and-fire teaching model. Input contributes to membrane potential while leak reduces it. When potential reaches threshold, the model emits a spike and resets. I can increase input drive, run 120 steps, and observe a different spike pattern. Raising the threshold changes the firing behavior again.”

Run the model. Change one slider and run again. Point to the trace and spike count.

“This is a transparent computational demonstration, not a reconstruction of a human brain.”

## 2. Synaptic plasticity (1:05–1:35)

Open **Plasticity**. Point to pre- and post-synaptic activity.

“This sandbox shows a simplified Hebbian co-activation rule. By increasing the two activity values and pairing them, the displayed synaptic weight changes according to the equation. The chart makes that change inspectable.”

Click Pair Activity two or three times.

“It is an educational illustration, not a complete theory of memory formation.”

## 3. Language feature lab (1:35–2:05)

Open **Language** and use the sample text.

“Now we switch evidence types. This panel describes observable text: token count, Bengali-script tokens, Latin-script tokens, lexical diversity, and a script-mixture descriptor. Banglish transliteration appears in Latin script, so script and language are not the same thing.”

Point to the mixture value.

“This number is not a distress score, an emotion label, or a neurological measurement. It is a transparent calculation from the text.”

## 4. Dataset studio (2:05–2:40)

Open **Dataset Studio**. Explain the import flow; import a prepared copy of the licensed CSV only if it is appropriate for the public demo.

“The dataset workspace does not assume my Kaggle file's schema. I import a CSV, select its actual text and annotation columns, and audit missingness and descriptive language features. The file is processed in this browser session; there is no upload endpoint. Existing annotations remain annotations, not diagnoses.”

Do not show personal or identifiable records. Do not invent results if the real dataset has not been analyzed.

## Closing (2:40–3:00)

“NeuroWeave's contribution is the combination of interactivity and scientific restraint: users can explore a neural model, test a learning rule, and inspect multilingual text features without confusing any of them for a clinical conclusion. The goal is to make neuroscience easier to explore—and evidence harder to overstate.”

## Recording checklist

- Use a clean browser window at desktop resolution.
- Start with the hero section visible.
- Move the mouse deliberately and avoid covering charts.
- Demonstrate one parameter change in each simulation.
- Use synthetic text in a public video unless the real dataset is cleared for demonstration.
- Do not display private records, personal identifiers, or confidential annotations.
- Keep the real dataset's license and consent requirements in mind.
- Disclose AI-assisted development in the final submission.
