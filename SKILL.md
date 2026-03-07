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
 - The research goal could refer [research_goal.md] in the assets.

---

## Revised Outline

1. **Title & Context**
   - PhD topic and research area  
   - Your role and supervisory team  
   - Academic and institutional context of the work  

2. **Research Background & Motivation**
   - Broader problem space and prior work  
   - Why the problem is important  
   - Scientific, technical, or practical relevance  

3. **Research Focus / Questions**
   - Main research direction  
   - Central research questions or hypotheses  
   - Scope and boundaries of the PhD work  

4. **Overall Research Approach**
   - General methodological strategy  
   - Types of models, systems, or analyses employed  
   - Conceptual approach to addressing the research questions  

5. **Work Completed**
   - Methods, frameworks, or systems developed  
   - Experiments, simulations, or studies conducted  
   - Major milestones achieved and validation activities  

6. **Publications & Outputs**
   - Peer-reviewed publications  
   - Manuscripts under review or in preparation  
   - Other research outputs (e.g., software, datasets, tools)  

7. **Current Work**
   - Active research components  
   - Ongoing experiments, analyses, or refinements  
   - Extensions or deeper exploration of completed work 
   here you could refer to [RDPD.md] in the assets.
8. **Next Research Steps**
   - Immediate next phases of research  
   - Planned extensions, comparisons, or new directions  
   - Preparation for publications, thesis chapters, or dissemination  

9. **Summary & Direction**
   - Overall progress to date  
   - Coherence and integration of the research trajectory  
   - Forward-looking direction toward thesis completion  
---

## Output format (mandatory)

The output MUST be a latex version of slide written on the hard drive.