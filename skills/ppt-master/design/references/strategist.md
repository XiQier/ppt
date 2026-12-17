# Strategist Integration

This file defines the built-in design module's handoffs within ppt-master Default Generate. The current main agent switches professional perspectives sequentially while retaining one factual and design context. Naming a role does not mean an independent subagent has been started.

## Entry Point and Authority

Before executing these handoffs, read the entire [role runtime protocol](role-runtime.md). Following its Section 2, load the corresponding complete role prompts one at a time before each stage in A, finalization in B and asset review in C, then perform the handoffs. Stage descriptions define tasks; specialist prompts come from experts/agents/. Role names in this file cannot replace those prompts.

E is the parent design directory; P is the absolute path to the current project. Follow the active Default Generate route in the skill root SKILL.md. Discover styles only through the formal templates/styles/styles_index.json and templates/local/styles/styles_index.json catalogs, and install them after the existing Stage 1 template confirmation. Do not scan a separate style directory, choose enterprise implicitly or substitute styles during Stage 2. Record style_id as free-design for free design.

First read E/references/run.md. When a Style is installed, run the skill root's scripts/style_resources.py P --id ACTUAL_ID --stage planning and read the returned project-local style specification and stage references. Use --stage composition for asset/composition work and --stage review for review. Inspect returned examples as needed; do not bulk-load every style. For a single-file style without supporting references, use its core specification and the shared role protocol. Free design loads no style files. Execute the seven stages against actual artifacts: Design Spec finalization must not mark production, visual review or delivery complete before they occur.

## A. Developing the Proposal: After Stage 1, Before Stage 2 Recommendations

Execute stages 1–3 of the selected direction in order. For each perspective, record inputs, findings, decisions, downstream handoffs and unresolved items in P/analysis/strategist-review.md.

1. **Research / presentation designer:** Verify sources, audience, decision, evidence boundaries and the conditions under which reference compositions work. Preserve traceable facts and qualifiers; do not infer production steps from screenshots.
2. **Art direction / art director and brand designer:** Across the three alternatives required upstream, compare actual reading entry points, asset needs, lighting, type hierarchy, color roles and whole-deck rhythm. Explain selection rationale and the cost of rejected alternatives. Respect user confirmation; never invent a selection.
3. **Information editing / editorial and information visualization designers:** Establish each slide's unique question, claim, evidence, semantic relationships and transitions. Propose its broad focal point, connection between content and imagery, and different composition alternatives. The Executor determines concrete coordinates and native shapes.

Following run.md, create direction, including style_id, in analysis/editorial.json and run brief. Mark slides awaiting images or actual layout trials as pending asset review; do not claim plan or visual review has passed.

## B. Design Spec Finalization Handoff

After final confirmation, write the sole project design_spec.md according to ppt-master's design_spec_reference.md.

Enable its `expert-design/v1` extension: add the Visual Design Contract marker in §I and retain headings I–X and existing fields. The [Design Spec format](../../templates/design_spec_reference.md#expert-visual-design-profile) alone defines complete fields, constraint strength and validation rules. The following table maps specialist results to their destinations. Do not reduce the entire approved design to one Composition sentence, or merely link role logs and force the Executor to infer the plan.

| Specialist decision | Destination |
|---|---|
| Final art direction, brand language, selection rationale and confirmation evidence | Approved Art Direction and Brand and Visual Language in §III; color values remain in the original table |
| Font and size anchors, CJK/numeric typography and caption relationships | Original table and Editorial Treatment in §IV |
| System component variants, deck rhythm and final cross-role decisions | Visual System and Rhythm and Design Decision Register in §V |
| Photography requirements, asset meaning, protected regions, crop relationships and actual image-selection rationale | Original asset table and Image Direction and Application in §VIII |
| Per-slide content, relationships, focus, reading order, evidence connection, composition, visual treatment, asset use, alternative tradeoffs, constraints, acceptance and decision IDs | Original fields and expert extension fields in §IX |
| Sources, speaker elaboration and qualifiers | §X and the corresponding slide's Content |

This integration requires Composition on every slide, even at brief depth. Keep Composition a broad Reference; mark it binding only when explicitly required by the user, template or resource. Keep style_id, stage logs and all composition drafts in analysis; preserve the selected design and key rejected-alternative tradeoffs in the Design Spec. Project spec_lock from the confirmed Design Spec using upstream syntax only; add no undefined fields.

analysis preserves role work and all drafts; the Design Spec preserves the complete adopted design, key tradeoffs and evidence references. Place explicitly user-approved visual properties in per-slide Design constraints (binding), or register global binding decisions with confirmation sources. Do not drop them merely because the Executor normally has compositional freedom. Mark properties not checked against actual assets as pending verification; never fabricate completed trials.

The art director checks every slide's facts, claim-to-visual connection, adjacent-slide differences and alternative rationale. Resolve factual or confirmation conflicts first. editorial.json is an auxiliary review record; if it conflicts with design_spec, correct the auxiliary record so the Executor receives one consistent slide contract.

## C. Asset Review: After Step 5, Before the Executor

Execute direction stage 4. Inspect actual candidates and verify subject protection boxes, safe text regions, reading direction and the connection between imagery and text. Produce two visible prototypes with real text and images for high-risk slides, save them in analysis and record why the actual winner works. Do not claim to have compared prototypes you have not inspected.

Complete the per-slide editorial.json fields, including composition, visual_center, basis, alternative, visuals and art, then run plan. If assets cannot support an approved claim, return to the Strategist to correct the source or design. Reconfirm changes to approved decisions through the upstream workflow. Synchronize §VIII, §IX and the valid lock projection before handing off to the Executor. Add new styles only through formal Style workspaces and reuse this handoff.

Synchronize actual image choices, protection boxes, two-prototype comparison results and the final selection into the Design Spec's asset and per-slide visual fields. Update decision IDs/versions, then run project_manager.py validate. Gate 1/2 and asset review cannot pass merely because role reports exist: verify that each adopted decision has a destination in the Design Spec, every execution field has an actual source, and editorial.json contains no contradictory focal or asset plan.

Direction stages 5–7 follow actual production, rendered review and delivery. Finalizing the Design Spec is a planning handoff, not evidence of final visual acceptance.
