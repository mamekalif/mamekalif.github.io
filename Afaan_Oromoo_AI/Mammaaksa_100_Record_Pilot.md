# Afaan Oromoo Proverb Annotation — 100-Record Pilot

**Project type:** Self-directed language-data annotation portfolio project  
**Status:** Pilot completed; independent linguistic review pending.

## Project summary

I completed a structured annotation pilot using 100 records from a user-provided Afaan Oromoo proverb CSV. The work demonstrates text classification, annotation guideline use, controlled taxonomy development, bilingual rationale writing, and dataset quality checks.

## Dataset design

The working master contains **100 records and 27 columns**:
- The original 15 source columns were retained in their original order and values.
- 12 annotation and review fields were appended: `New_Topic`, `New_Theme`, `New_Function`, `New_Sentiment`, `Confidence`, `Rationale_AO`, `Rationale_EN`, `Source`, `Permission_Status`, `Guideline_Version`, `Review_Status`, and `Reviewer_Comments`.

Annotations cover topic, specific theme, communicative function, overall sentiment, and confidence. Rationales are written in Afaan Oromoo and English.

## Annotation and taxonomy decisions

The original source themes were treated as references rather than a rigid label set. More specific topics and themes were proposed when needed and approved by the project owner. Communicative function is kept separate from sentiment.

An approved function label, `Imprecation`, identifies a statement expressing a wish that harm, misfortune, or destruction befall someone. This is distinguished from a warning, which alerts someone to a possible risk or consequence.

The pilot retains both guideline versions 1.1 and 1.2 as historical metadata; they have not been silently normalized.

## Quality checks

- 100 records and 100 unique IDs (001–100).
- No missing or duplicate IDs found.
- All 15 original source columns and values preserved.
- All 12 appended annotation/review fields present.
- Required annotation and bilingual rationale fields populated.

See [the QA report](Mammaaksa_Records_1-100_QA_Report.txt).

## Responsible-use limitations

- This is a self-directed portfolio project, not paid client work or employer-certified experience.
- Independent review by a second fluent Afaan Oromoo speaker has **not** yet been completed.
- Source provenance and redistribution permission are **not assessed**.
- Interpretations may vary by dialect, region, generation, speaker, and usage context.
- The pilot is not a gold-standard corpus and is not the full source dataset.

**Data access note:** The annotated master CSV is not published here because source redistribution permission has not been assessed. It should not be redistributed or used for public training until rights and permissions are clarified.

## Skills demonstrated

Structured text annotation; topic and theme classification; communicative-function and sentiment labeling; taxonomy design; bilingual rationale writing; confidence assessment; source-field preservation; structural QA; documentation; and responsible data handling.
