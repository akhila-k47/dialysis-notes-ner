# dialysis-notes-ner

Dialysis treatment notes are short and full of abbreviations: weights, blood
pressures, lab values, access details, what went wrong in the session and what
we did about it. If a model is going to pull information out of notes like
these, someone has to label the training data correctly first. I wrote six
example notes in the style we use in hemodialysis units and labelled every
entity in them.

The notes are made up. They aren't copied from any real patient record, but the
numbers and events are the kind I see on the floor as a dialysis technologist.

## Labels

| Label | What it covers | Example |
|---|---|---|
| WEIGHT | Body weights and weight gain | 68.4 kg |
| VITAL | Blood pressure, pulse, temperature | 158/92 |
| ACCESS | The vascular access and its side | Left radiocephalic AVF |
| SYMPTOM | What the patient reports feeling | cramps, palpitations |
| FINDING | What staff observe or test results describe | thrill weak, exit site red |
| LAB_TEST | Name of a blood test or investigation | potassium, ECG |
| LAB_VALUE | The result, with its unit | 5.9 mmol/L |
| MEDICATION | Drugs and fluids given | heparin, normal saline |
| DOSE | Amount of a medication or fluid | 5000 units, 200 mL |
| SETTING | Dialysis machine or prescription settings | 250 mL/min, low potassium bath |
| INTERVENTION | Actions taken by staff | UF stopped, doctor informed |

## Decisions I made

- SYMPTOM vs FINDING. "Patient reports fever" is a SYMPTOM because it comes
  from the patient. "Exit site red" is a FINDING because staff saw it. I kept
  these apart because a model reading notes should know who noticed what.
- Normal findings get labelled too. "Good thrill and bruit" is a FINDING just
  like "thrill weak". Leaving normal findings out teaches a model that only
  problems matter, and the access check is one of the most important lines in
  a note.
- I don't include the word "BP" or "pulse" in the VITAL span, only the value.
  The label already says what it is.
- A unit stays with its value: "5.9 mmol/L", not "5.9".
- Blood flow rate and dialysate bath are SETTING, not VITAL or INTERVENTION,
  because they describe how the machine is running, not the patient.
- "Advised to sit for 10 minutes before standing" is one INTERVENTION. I didn't
  split it, because the advice only makes sense as a whole.

## Files

- annotations.jsonl has each note with its entities as character offsets
  (start, end, text, label)
- annotated_notes.md shows the same notes with the labels inline, which is
  easier to read

6 notes, 63 entities.
