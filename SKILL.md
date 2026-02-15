---
name: rsp-slide-generator
description: >
  Use this skill exclusively to generate an academic Markdown slide deck for a
  PhD Supervision & Research Studies Panel (RSP) meeting. The slides MUST clearly
  present the user’s research progress so far and their future research plan,
  using existing papers stored in assets/ as evidence. Slide structure is
  flexible, but all required content keypoints must be covered. Do NOT use this
  skill for non-slide outputs.
---

## Scope (strict)

- This skill ONLY generates presentation slides
- Output MUST be Markdown
- Slides are separated using `---`
- No fixed slide count or bullet limit
- Academic and professional tone is mandatory

---

## Authoritative sources for content

You MUST treat all materials in the `assets/` directory as the authoritative
record of the user’s research progress.

From these assets, extract:
- research context and direction
- methods and technical approach
- completed and ongoing contributions
- experimental results and validation
- publication status

Do NOT invent results or publications.
If something cannot be verified, mark it clearly.

---

## Required content keypoints (non-negotiable)

The generated slide deck MUST collectively cover ALL of the following
keypoints. How they are distributed across slides is flexible.

### 1. PhD context and research direction
- Research area and problem domain
- Core motivation and research gap
- Overall thesis direction

### 2. Research objectives / questions
- High-level research questions or hypotheses
- Concrete objectives defining PhD scope
- Criteria for evaluating success

### 3. Research progress so far (critical)
This section MUST be explicit and evidence-based.

Include:
- What has been completed so far(all the paper list on assets are completed except assets\2026Elsevier_Sicheng.pdf)
- What is currently ongoing(the only ongoing paper is assets\2026Elsevier_Sicheng.pdf which I am targetting to Expert Systems with Application journal)
- What outputs have been produced

Progress MUST reference:
- Papers in `assets/` (by filename)
- Implemented methods or systems
- Conducted experiments
- Obtained results (quantitative or qualitative)

---

### 4. Technical contributions
- Novel methods, models, frameworks, or analyses
- What is non-trivial or original
- How the work advances the state of the art (conservatively stated)

Each contribution should be traceable to an asset or ongoing work item.

---

### 5. Evidence and validation
- Experimental setup (datasets, metrics, baselines)
- Key results achieved so far
- What has been validated vs what remains unvalidated
- Limitations discovered through experiments

---

### 6. Publications and outputs
- Published papers
- Papers under review
- Drafts / works in preparation

Each item must include status and relation to thesis progress.

---

### 7. Gaps and open challenges
- Technical or methodological gaps identified so far
- Limitations of current results
- Why these gaps matter for completing the thesis

---

### 8. Future research plan (critical)
This section MUST be concrete and milestone-driven.

Include:
- Short-term plan (next 3–6 months)
- Medium-term plan (6–12 months)
- Remaining PhD work (high-level)

For each planned item:
- Objective
- Expected output (experiment, paper, system)
- Evaluation strategy

---

### 9. Risks and mitigation
- Technical risks
- Data / resource risks
- Timeline risks
- Specific mitigation strategies

---

### 10. Expected thesis outcomes
- Final thesis contributions
- Expected publications
- Broader impact or applicability (if relevant)

---

## Output format (mandatory)

The output MUST be a Markdown slide deck.
