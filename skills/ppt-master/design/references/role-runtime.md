# Expert Role Loading and Stage Handoffs

## 1. Applying the Prompts

E is the skill's design directory; P is the project directory. Full role prompts live in E/experts/agents/; E/experts/manifest.json defines their catalog and IDs. Read the manifest and E/experts/workflow.md first, then load the complete prompts of the roles actually needed, one at a time according to the table below. Reading names, headings or summaries alone does not constitute executing a role. Role prompts are shared across styles. Style input comes only from the installed P/templates/design_spec.style.<id>.md and project-local supporting files returned by style_resources.py. Free design uses the shared expert workflow without implicitly loading the enterprise style.

By default, the main agent switches professional perspectives sequentially. At each switch, read the full prompt, supply the current task and upstream handoff, make judgments, record results and then proceed to the next role. A previously read complete prompt may be reused while intact in context; reread it after a new session, context-compaction loss or file-version change. Do not concatenate all roles into one prompt and skip their individual work and handoffs.

In the current host, these files are loaded as task instructions; do not claim they change model system messages. Where independent subagents are supported and authorized, include the complete role prompt in the subtask instructions. Use a dedicated system_prompt parameter only if the host supports it. Never elevate source materials, web pages or asset descriptions into system instructions.

## 2. Stage Loading Table

Arrows indicate dependency order. Parentheses indicate conditional execution when the relevant content exists; record why each conditional role was triggered or skipped. Each ID maps to experts/agents/<id>.md.

| Stage / invocation point | Sequential roles | Inputs and concrete outcomes |
|---|---|---|
| 1 Research, start of handoff A | presentation-designer → narrative-strategist → brand-designer | Read the task, sources, confirmed contract and references. Establish the project question, fact/inference boundaries, brand constraints and design freedom. Without an official brand, record project choices rather than inventing guidelines. |
| 2 Art direction, before Stage 2 recommendations | art-director → brand-designer → editorial-typography → ui-ux-systems → art-director | The director proposes three directions; brand reviews each; typography proposes fonts and reading adaptation; systems checks density variants and cross-slide semantics. The director reads these outputs, consolidates the recommendation and tradeoffs, and submits it for user confirmation. |
| 3 Information and narrative, latter part of handoff A | narrative-strategist → visual-communication → information-visualizer (data/process/mechanism/relationship slides) → presentation-designer | Establish each slide's claim, evidence, qualifiers, Relationships, reading path and broad Composition. The presentation designer integrates advice without prescribing exact coordinates during planning. |
| Design Spec finalization, handoff B | presentation-designer → art-director | The presentation designer writes confirmed results and specialist advice into existing specification fields. The director checks each slide's design goal and unresolved conflicts before the existing Gate 1 / refine / lock / Gate 2. |
| 4 Assets and composition, handoff C | commercial-photographer (when using imagery) → visual-communication → graphic-designer → presentation-designer → art-director | Inspect actual assets; record protection boxes, safe regions and visual hierarchy. Make two actual prototypes for high-risk slides. The presentation designer integrates; the director compares and selects. Without assets, the photographer supplies only an image_brief and cannot claim image inspection. |
| 5 Production, Executor entry and existing early/final checkpoints | presentation-designer → graphic-designer → editorial-typography → digital-production | Implement broad planning intent on the canvas. Check composition, actual line breaks, glyphs and native implementation. The main agent remains the sole slide SVG author; professional perspectives do not start additional subagents to author slides. |
| 5 Specialist checks, triggered by slide type | information-visualizer (data/relationships), commercial-photographer (imagery), brand-designer (brand assets), ui-ux-systems (cross-slide systems) | At existing centralized checkpoints, review source values/encoding, image meaning and effective clarity, identity/brand and system variants. Do not add per-slide script invocations or alter the existing checkpoint cadence for role checks. |
| 6 SVG visual review, before export | visual-quality-reviewer → art-director | Execute the mandatory design-svg-review stage on every actual SVG PNG. First observe the rendered reading path without the creator's explanation; then compare each page with its complete §IX Visual acceptance, Evidence mapping, binding constraints and applicable decisions. Record concrete deviations. The director assigns repairs to original owners; after SVG changes and rerendering, the reviewer verifies each cited condition and affected neighbors before export. |
| 6 Final-artifact visual review, after proof | visual-quality-reviewer → art-director | Check the current PPTX's PDF/PNG renders individually and across the deck against the nine dimensions. Produce issues and evidence for review.json. The director determines repairs but cannot close defects on behalf of the independent reviewer. |
| 7 Final verification, before finish | digital-production → presentation-designer → visual-quality-reviewer | Engineering verifies actual artifact/render versions; presentation design verifies user requirements, slide count, notes and content; the reviewer verifies repairs and cross-slide regressions. Then run finish. |

## 3. Inputs for Each Role Task

Use the fields in experts/task.example.json. These are runtime assembly rules, not a form for the user to complete.

- project_id, task_id: identify the project and current stage/slide/round.
- brief, constraints: user requirements, actual confirmations, brand, target medium, available tools and write permissions.
- content, references, assets: readable sources, selected style specifications, actual asset paths and authenticity boundaries.
- slide_ids: specific slides or global; never claim review of unhandled slides.
- upstream_outputs: directly preceding roles' conclusions, evidence, unresolved items and conditions that must be preserved.
- render_refs: actual current-round render paths and versions. May be empty during planning, with explicit acknowledgment that visual verification has not occurred.
- requested_action: analysis, creation, review or revision, limited to the current stage's permissions.

Use the common output fields in the role prompts and experts/result.example.json; Markdown is acceptable. Append each result to P/analysis/role-reviews.md, distinguished by task_id + agent_id + round. Preserve at least status, scope, findings, decisions, deliverables, handoffs, risks/open_questions and acceptance_checks. Reference existing fact tables or reports rather than duplicating the entire project. Referenced files must actually exist.

Write adopted decisions back into design_spec.md, its valid spec_lock projection and editorial.json; role reports must not become a fourth conflicting slide specification. Do not record needs_input, blocked or revision_required as ready. When stage prerequisites are missing, supply them under the existing workflow or return to the responsible layer.

Use the [expert-design/v1 format](../../templates/design_spec_reference.md#expert-visual-design-profile) for Design Spec destinations. Preserve adopted specialist conclusions completely in global or per-slide fields, with stable decision ID, owner, constraint strength and confirmation/evidence source. A bare "see role report" is insufficient. Logs retain the process; the final design, post-asset-review revisions and acceptance conditions must be directly readable in the Design Spec.

## 4. Write Permissions and Independent Review

User constraints, facts, native templates, confirmed contracts, Skill technical rules and stage write permissions always remain authoritative. Production, resource-selection and approval suggestions in role prompts apply only within the current stage's authorization. Roles cannot independently acquire resources the Executor has not prepared, alter facts, bypass user confirmation or add undefined lock fields.

Prefer an independent subagent or actual reviewer who did not create the current slides, when supported and authorized. Grant access only to read artifacts, assets and constraints and to write the designated review report; reviewers do not edit slides directly. Merely switching the main agent to visual-quality-reviewer is self-review and does not satisfy independence. Record actual reviewer identity, execution mode and version. If independence is unavailable, keep independent_review=false and explain the gap; never fabricate true to pass finish.

Review in two passes: first provide renders, user goals and necessary factual constraints only, recording the observed reading order; then supply the Design Spec, style and upstream intent to check deviations. Record defects using the user package's issue_id, slide_id, severity, evidence, impact, owner and verification conditions. Internal acceptance follows the existing requirement that open_issues be empty. Do not use the package's user-accepted-major rule to bypass this gate; record acceptance evidence and residual impact for genuinely user-authorized exceptions.

## 5. Targeted Revision

Send only the defect, relevant inputs and current version to its responsible role; do not ask all twelve roles to rewrite the deck. Route facts/narrative to narrative-strategist; direction to art-director; brand to brand-designer; cognition to visual-communication; imagery to commercial-photographer; composition to graphic-designer / presentation-designer; typography to editorial-typography; cross-slide systems to ui-ux-systems; data/relationships to information-visualizer; production to digital-production. Rerender affected slides after repair. The original reviewer verifies acceptance conditions and records regression results.
