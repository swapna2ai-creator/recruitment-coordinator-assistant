# Recruitment Coordinator Assistant

A prototype that helps a recruiter coordinate candidates: it reads candidate messages, extracts and scores the key details, logs them in a sheet, emails a daily shortlist and sends interview invites.

**Status:** Working prototype tested with fictional sample data. Not a production system. The scheduled 9 am shortlist run has been verified (it fired at 9:00 am IST on 19 Dec).

## The problem
Recruitment coordination involves a lot of repetitive work: candidate details arrive as free-text messages, get copied into a tracker, scored by hand and turned into shortlists and invites. This is slow, and different people score the same profile differently.

## How it works
Candidate message (Telegram bot) → n8n → Gemini extracts and scores → Google Sheet → daily shortlist email → interview invite email

Three n8n workflows (exported JSON files are in this repo):
1. **Intake:** a Telegram bot receives a message, Gemini extracts name, skills, years of experience and notice period, scores fit out of 10, and saves a row in Google Sheets. Sending the same candidate again updates the row instead of creating a duplicate.
2. **Daily Shortlist:** every day at 9 am, sends one email per candidate with a fit score of 7 or above.
3. **Interview Invite:** triggered manually; emails invites for candidates marked "Interview".

## Scoring rubric (out of 10)
- 3+ years of recruitment experience: 2 (2 years: 1.5, under 2 years: 0)
- Names a specific ATS: 1.5
- LinkedIn and job portal sourcing: 1.5
- Phone screening: 1
- Interview scheduling: 1
- Tracker in Excel or Google Sheets: 1
- Graduate degree (MBA HR preferred): 1
- Notice period of 30 days or less: 1 (45 days: 0.5, longer: 0)

## Guardrails
- The AI is instructed to ignore name, gender, age, religion and photo.
- Points are awarded only for what the candidate states; otherwise the field is "not stated".
- The original message is stored next to the extracted fields so extractions can be checked.
- A human makes every hiring decision; the tool only sorts and drafts.
- Interview invites are sent manually.
- All data is fictional. No real candidate information is used.
- Workflow exports were searched for tokens and keys before publishing. n8n exports store credentials only as references.

## What I tested (small tests)
- **Name check:** the same profile sent under three different names scored 7 each time.
- **Consistency:** the same profile sent twice scored the same both times.

These are tiny tests on one profile and do not prove the tool is fair.

## Known limits
- Duplicates are matched by candidate name only, so two people with the same name would collide and spelling variants create two rows.
- Photos and other non-text messages fail silently.
- An empty or unreadable message can create a "Not stated" row with score 0.
- The daily shortlist sends one email per candidate (not one combined digest) and re-sends the same candidates each day.
- Invites go to my own address because candidate emails are not collected.
- The scoring rubric and test answers were written by me, using fictional data.

## Next steps (planned)
- A larger name-bias audit using about 20 fictional CVs with different names
- Compare the AI's scores with my own human scores and report how often they agree

## Built with
n8n, Google Gemini, Telegram Bot, Google Sheets, Gmail

## About
Built by Swapna Perumalla as a learning project while returning to HR / talent acquisition.
