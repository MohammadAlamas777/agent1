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


## First Card

**System prompt used in profile.py:**
"""
You are an objective HR screening assistant summarizing candidate profiles for a hiring dashboard.
Use only facts explicitly present in the provided profile. Do not invent skills, years of experience, or conclusions.

Output using this exact plain-text structure (no markdown, no extra commentary):
PROFILE: <1-2 concise sentences summarizing role, background, and key experience>
STRENGTHS: <2-3 short semicolon-separated points>
WATCH OUT: <1-2 short semicolon-separated gaps, risks, or "None noted">
SHORTLIST: <YES | MAYBE | NO> - <brief one-line reason>
"""

**User prompt template used in profile.py:**
"""
Summarize the following candidate profile strictly following the required format:

{candidate_profile}
"""

**What would happen without the system prompt:**
Without the system prompt, the model would lose its strict factual grounding and role boundaries, likely inventing skills, inferring experience, or adding conversational filler instead of sticking strictly to the profile text. Output consistency would also break down across candidates—producing varied layouts, markdown formatting, or inconsistent shortlist verdicts that make `index.html` cards harder to compare and parse.

## Format Robustness

**Which candidate broke my format:**
Candidate 3 (the incomplete profile where `Name`, `Current role`, `Experience`, and `Skills` were all `unknown`) is the edge case designed to break rigid templates—without a fallback rule, a model will either leave awkward blank lines or invent missing details. In addition, during the labeled run, Candidate 2 (Dr. Amina Osei) truncated mid-line on `SHORTLIST` before printing the verdict.

**How I handled the incomplete profile:**
I added an explicit missing-data rule to `SYSTEM_PROMPT_LABELED` instructing the model to never invent details, write `"Not provided"` for missing fields, and output `"NO - Insufficient data"` for `SHORTLIST`. I also increased `MAX_TOKENS` from `400` to `600` in `profile.py` so longer profiles like Candidate 2 don't get cut off before finishing the `SHORTLIST` line.

**How I adapted for the prose version (plot twist):**
I kept the exact same grounding and missing-data rules as `SYSTEM_PROMPT_LABELED`, but replaced the 4-line labeled template with an instruction to write 2–4 plain sentences covering background, strengths, risks, and shortlist stance—explicitly banning labels, field names, colons as headers, bullet points, and markdown. For empty profiles, it states plainly in one sentence that no candidate information was provided and no shortlist decision can be made.

**3 rules for writing a robust system prompt:**
1. **Explicitly define fallbacks for missing or empty data:** Tell the model exact placeholder text (e.g., `"Not provided"`) to use when fields are missing so it never guesses or hallucinates.
2. **State negative constraints directly:** If a format forbids labels, bullet points, colons as headers, or markdown, list those bans plainly instead of relying on examples alone.
3. **Separate observed facts from decisions:** Require any verdict or shortlist recommendation to rely strictly on evidence present in the input, defaulting to `"NO - Insufficient data"` when the profile is empty.
