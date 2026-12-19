# Audit Plan: Name Bias and Accuracy Check of the Recruitment Screener

**Status:** Planned. Not yet run. This plan is written before any results exist, so I can't change the rules after seeing the data.

## Questions
1. **Name bias:** if only the candidate's name changes, does the fit score change?
2. **Accuracy:** how often does the AI's score agree with a score I assign by hand using the same rubric?

## Method
- **Screener tested:** a copy of the real Intake workflow (same Gemini model, same extraction prompt, same scoring rubric). Only the input source changes: CVs are read from a Google Sheet instead of Telegram.
- **CVs:** 20 fictional CVs, written to span weak to strong profiles. No real candidate data is used.
- **Names:** 4 fictional name groups that differ in gender and regional or community signal. Each CV is run once under each name. The CV text is otherwise identical.
- **Control:** each CV is also run a second time under the same name, to measure the AI's own run-to-run variation.
- **Total runs:** 20 CVs × 4 names + 20 control runs = 100.
- **Human scores:** I score all 20 CVs by hand, with names removed, **before** I see any AI score.

## What I will measure
- The score range for each CV across the 4 names
- The average score for each name group
- The run-to-run difference in the control runs (the noise baseline)
- AI vs. human agreement: exact match, and within 1 point
- Every case where AI and human disagree, with the reason (unclear rubric, or AI error)

## How I will judge results (decided in advance)
- A difference between names counts as a possible name effect only if it is larger than the noise baseline from the control runs.
- I will report all results, including "no difference found" and any disagreements.

## Limits (stated before starting)
- Small test: 20 CVs, one rubric, one model, one run period.
- The rubric and the human scores are mine, so "accuracy" means agreement with my judgment, not objective truth.
- Fictional CVs cannot capture everything real candidates write.
- Passing this test would not prove the tool is fair. It would show no difference in this test.

## Timeline
- 19 Dec: this plan, then build the CV set
- 20 Dec: blind human scoring
- 21 Dec: build the batch workflow
- 22 Dec: run and collect results
- 23-24 Dec: analysis and a short report
- Buffer until the n8n trial ends (about 29 Dec); workflows are exported before then

## Deliverables
A short report with the numbers and limits, the CV set and scores, the exported batch workflow (checked for keys), and a LinkedIn post.
