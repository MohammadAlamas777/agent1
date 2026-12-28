# SKILLS.md — HR Recruiter

## System Prompt Observations


**Test A result (everything in one message):**
**Candidate summary: Alice Martin**

Alice is a marketing professional with 5 years of experience, bringing skills in SEO, copywriting and project management. That mix suggests she could both produce search-focused content and coordinate its delivery, making her worth a screening call for content marketing or digital marketing roles.

**To confirm at screening:**
- What measurable results has she achieved, such as organic traffic, leads or conversions?
- What was the scope of her projects, including team size and budget?
- Which industries, tools and role level does her experience cover?

**Test B result (with system prompt):**
Alice Martin is a marketing professional with 5 years of experience. Her core skills include SEO, copywriting, and project management.

## Chosen Approach
**Why the system prompt approach is more reliable:**
Using a system prompt removed the extra headings, opinions, and screening bullet points that appeared in Test A, producing a strict, plain-text 2-sentence summary instead. Because the rules are locked in ahead of time rather than left to the AI to interpret per message, every candidate profile follows the exact same format. That consistency is essential when processing dozens of applications for an ATS or hiring committee.


## Chosen Format
**System prompt used going forward:**
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

**Why I chose this format:**
I chose labeled fields because consistent field names (`PROFILE`, `STRENGTHS`, and `WATCH OUT`) are much easier for an ATS to parse programmatically than a bullet list or a single prose sentence, while still giving the hiring committee structured, scannable details.

