## Format Tests

**Format A — Labeled fields:**
System prompt used:
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.


Result:
PROFILE: Sophie Bernard is a customer support manager with 3 years of experience and a Bachelor's degree in Business Administration.
STRENGTHS: She brings conflict resolution, CRM tool skills, and fluent English.
WATCH OUT: Her profile does not specify team size, which CRM tools she has used, or measurable achievements.

**Format B — Bullet list:**
System prompt used:
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

Result:
- Sophie Bernard is a customer support manager with 3 years of experience.
- She holds a Bachelor's degree in Business Administration.
- Her key skills are conflict resolution, CRM tools, and fluent English.
- Her profile does not specify team size, which CRM tools she has used, or measurable achievements.

**Format C — One-line verdict:**
System prompt used:
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

Result:
SHORTLIST: Her 3 years as a customer support manager, conflict resolution and CRM skills, fluent English, and business degree make her a solid candidate for customer support leadership roles, pending a check against the specific job requirements.

**My recommendation to the hiring committee:**
I recommend Format A (labeled fields) because the fixed field names (`PROFILE`, `STRENGTHS`, and `WATCH OUT`) make every summary quick for the committee to scan and allow an ATS to extract each piece of information reliably. It strikes the best balance between structure and detail—giving more context than a one-line verdict while staying easier to parse consistently than an open-ended bullet list.

## Template Explanation

Unlike `USER_PROMPT` in `article.py`, which was a single hardcoded request written for one topic, `USER_PROMPT_TEMPLATE` uses a `{candidate_profile}` placeholder so `profile.py` can inject each candidate's text dynamically via `.format()`. This allows the script to loop through multiple candidates and reuse the exact same instructions and structure for every profile without editing the prompt each time.
