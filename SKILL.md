---
name: rsp-slide-generator
description:
  Use this skill exclusively to generate an academic Markdown slide deck for a PhD Supervision & Research Studies Panel (RSP) meeting. The slides MUST clearly present the user’s research progress so far and their future research plan, using existing papers stored in assets/ as evidence. Slide structure is flexible, but all required content keypoints must be covered. Do NOT use this  skill for non-slide outputs.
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

## Assets file description
- `2025_CISP_BMEI_Sicheng.pdf`: actually paper
- `2025_AICS_Sicheng.pdf`: actually paper
- `2026_IEMSS_Glacier_3D_Sicheng.pdf`: actually paper
- `2026_Elsevier_Sicheng.pdf`: actually paper
- `paper_list.csv`: a CSV file containing the publication list, status, and filenames for the papers in assets/
- 
---

## Research Goal 
 - The research goal could refer research_goal.md.

---

## Required outline

1. **Title & Context**
   - PhD topic and research area
   - Your role and supervisory team
   - Academic context of the work

2. **Research Background & Motivation**
   - Broader problem space
   - Why the problem is important
   - Practical or scientific relevance

3. **Research Focus / Questions**
   - Main research direction
   - Central questions or hypotheses
   - Scope of the PhD work

4. **Overall Research Approach**
   - General methodology
   - Type of models / systems / analysis used
   - How questions are addressed conceptually

5. **Work Completed**
   - Methods or systems developed
   - Experiments or studies finished
   - Milestones achieved so far

6. **Key Results / Findings**
   - Main observations
   - Performance trends or qualitative insights
   - Evidence of contribution or progress

7. **Publications & Outputs**
   - Peer-reviewed publications
   - Submissions or drafts
   - Other research outputs (software, datasets, etc.)

8. **Current Work**
   - Active research components
   - Ongoing experiments or refinements
   - Extensions of completed work

9. **Next Research Steps**
   - Immediate continuation of research
   - Planned extensions or new directions
   - Preparation for further outputs

10. **Summary & Direction**
    - Overall progress to date
    - Coherence of the research trajectory
    - Forward-looking research direction

---

## Output format (mandatory)

The output MUST be a powerpoint slide file written on the hard drive.