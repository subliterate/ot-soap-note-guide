---
name: ot-soap-note
description: Expand brief bullet-point session notes into a formatted SOAP note for adult/general outpatient occupational therapy documentation. Use when the user gives quick OT session observations (ROM, MMT, ADL performance, patient response, cues given) and wants a Subjective/Objective/Assessment/Plan note suitable for a medical record.
---

# OT SOAP Note Drafting

Turn brief bullets into a complete SOAP note. Ask for any of the following if missing and not inferable: patient's stated goal/diagnosis, prior level of function, and current POC frequency/duration — everything else can be drafted from the bullets given.

## Structure

**Subjective** — Patient/caregiver report in their own words or paraphrased: pain level, perceived difficulty, motivation, relevant complaints since last visit. One to three sentences.

**Objective** — Measurable, observable data only. No opinions here.
- Interventions performed (be specific: e.g. "graded resistive exercise," "task-specific ADL retraining," "neuromuscular re-education"), with cueing level (min/mod/max verbal or physical cues, or independent).
- Quantifiable data: AROM/PROM in degrees, MMT grade (0–5), standardized assessment scores (e.g., MoCA, 9-hole peg test), timed performance, number of reps/sets.
- Functional task performance framed against a baseline (e.g., "donned shirt with mod A vs. max A on eval").

**Assessment** — Clinical reasoning, not a repeat of the objective section:
- Interpret the data: is the patient progressing, plateaued, or regressing toward the stated long-term/short-term goals?
- State *why skilled OT is still required* — this is what justifies medical necessity/billing. Avoid language that reads as maintenance-only ("patient tolerated treatment well" alone is insufficient); tie every statement back to a functional deficit only OT expertise can address (grading, adapting, teaching compensatory strategy, safety).
- Note any new deficits, safety concerns, or barriers (e.g., fatigue, pain flare, cognitive status change).

**Plan** — Concrete next steps: continue POC as established (state frequency/duration), or state changes (goal update, new intervention, discharge planning, equipment recommendation, referral). Include date/plan for next session.

## Output format

Return the note as:

```
S: ...
O: ...
A: ...
P: ...
```

Keep it concise — a typical outpatient note runs 100–200 words total, not a paragraph per section unless the bullets given are unusually rich.

## Reminders

- Use standard OT abbreviations where natural: AROM/PROM (active/passive range of motion), MMT (manual muscle test), ADL/IADL, min A/mod A/max A (assistance level), WNL (within normal limits), UE/LE (upper/lower extremity), pt (patient).
- Never invent clinical data (ROM numbers, scores, diagnoses) the user didn't provide — leave a placeholder like `[ROM not specified]` instead of guessing.
- If the bullets include real patient names or other identifiers, flag it and suggest de-identifying before the note is stored anywhere outside the record system.
