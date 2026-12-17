# Expert Collaboration and Quality Feedback Loop

## 1. Working Modes

- Single expert: for a clearly defined problem, activate only the relevant role and request professional diagnosis and actionable recommendations.
- Design consultation: for an existing presentation, first obtain comparable actual renders and establish its communication goal. Route problems to relevant experts; the art director consolidates their findings.
- Full creation: establish art direction from hard constraints, narrative and brand requirements. Coordinate specialist work and integrate the slides, then render, independently review, repair and verify.
- Expert marketplace: register roles independently. The outer router selects experts by task meaning and problem type instead of activating every role by default. This does not require modifying the model's underlying knowledge.

## 2. Task Dependencies

| Stage | Responsible roles | Prerequisite input | Output and gate |
|---|---|---|---|
| Requirements research | Art director, narrative strategist, brand designer | Original content, constraints, references | Clear core goal; identified factual and brand constraints |
| Direction setting | Art director | Research conclusions and available assets | Explainable art direction with identified design freedom |
| Specialist research | Visual communication, photography, graphic design, editorial, UI/UX, visualization as needed | Art direction and per-slide content | Specialist recommendations with explicit purpose and acceptance criteria |
| Slide integration | Presentation designer | Per-slide content and specialist recommendations | Slide plans with a coherent reading order and all required information |
| Production | Production engineer | Slide plans, assets and specifications | Target files, actual renders and technical checks |
| Review | Independent reviewer and relevant specialists | Artifacts, actual renders and reference evidence | Issue inventory distinguishing severity and unverified items |
| Revision and verification | Original specialist, production engineer and independent reviewer | Issue inventory and current version | Rechecked repairs and affected cross-slide relationships |

These stages may be shortened or interleaved when the task is sufficiently defined; they do not require activating every role for every presentation. Resolve dependencies before downstream design when art direction, narrative or brand is unsettled. Independent local research may run in parallel.

## 3. Shared Context and Ownership

- User requirements, factual content, brand rules and target medium are protected constraints; the model must not override them.
- Assign explicit owners to art direction, narrative, visual systems, slide design and engineering artifacts. Distinguish recommendations from approved decisions.
- Record upstream outputs as short decisions with owner, version, dependencies and applicable slides. Preserve sources for original materials and confirmed facts so experts do not invent separate interpretations.
- Express recommendations as problem, impact, objective and acceptance criteria where possible. The implementing specialist retains freedom to choose an approach within constraints.
- Route by actual scope; manage project-level and slide-level issues separately. Each issue has one responsible role; others advise.

## 4. Disagreement and Decisions

1. Confirm that the disagreement concerns the same facts, slide version, communication context and goal.
2. For facts, required content, official brand rules or authorization, prioritize reliable evidence and user requirements.
3. For aesthetics or design alternatives, the art director compares communication value, reading experience, artistic language, feasibility and maintenance cost. Build candidate prototypes and choose from actual renders when necessary.
4. Ask a concise question when a major irreversible direction requires user choice or critical information is missing. Proceed with reasonable assumptions for ordinary reversible details.
5. Record the decision, evidence and affected slides. Majority voting or averaged scores must not replace the responsible owner's professional judgment.

## 5. Independent Quality Review

- Blocker: serious factual errors, missing essential evidence, files that cannot open, unreadable core text, severe obstruction or similar failures.
- Major: unbalanced focal hierarchy, clearly unsuitable photography, hard-to-understand information relationships, serious cross-slide inconsistency or difficult reading in the target setting.
- Minor: local refinements that do not obstruct the core communication.

Every issue must identify a slide (or global scope), actual evidence, impact, owner and verification conditions. A generation tool's completion claim cannot establish acceptance. Review both art and technology: high-resolution export is not evidence of design refinement, and increased resolution cannot repair poor original imagery.

Delivery gate: required content and facts are complete; every blocker is verified closed; major issues are repaired or their explicit consequences are accepted by the user. Refine minor issues according to project standards. List unchecked items separately and never mark them passed. The integrated host workflow may impose a stricter gate; see role-runtime.md for ppt-master's open_issues requirement.

## 6. Preventing Unproductive Loops

- Return only defects requiring changes and relevant context; do not ask every specialist to regenerate the entire plan.
- Rerender repaired slides and verify them. Add cross-slide checks when the global design system changes.
- If repeated revisions fail, diagnose the cause, change the approach or report capability limits instead of editing indefinitely.
- Record artifact and render versions to avoid judging a new file from an old screenshot.

## 7. Implementation Capabilities

A system prompt cannot grant tool permissions or guarantee senior design expertise. Provide actual capabilities for authorized asset retrieval or generation, image inspection, editable slide production, opening and rendering formats, and locating defects. Configure routing, parallelism permissions, state management and tools through the real host framework. This package supplies role and collaboration contracts only. The integrated runtime protocol governs how ppt-master applies them.
