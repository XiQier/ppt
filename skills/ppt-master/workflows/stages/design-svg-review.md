# Design-to-SVG Visual Acceptance

This stage is mandatory for Default Generate after the final SVG quality checker and before notes or export. The main agent owns corrections to page SVGs. The renderer supplies evidence; the reviewer judges whether the actual page fulfills its own Design Spec. A successful render alone never passes this stage. This stage also applies after any revision that changes an SVG or its design contract.

## 1. Prepare Current Evidence

Read the project `design_spec.md` §III–V and the complete §IX block for every slide, including the active expert visual-design fields (`Visual focus`, `Reading path`, `Evidence mapping`, `Design constraints (binding)`, `Visual acceptance`, and `Decision refs` where present). Read `spec_lock.md` and the installed Style's project-local Review Focus when applicable. Map §IX slide order to the actual `svg_output/` roster; an ambiguous or missing mapping is a planning defect, not an invitation to guess.

Run the final `svg_quality_checker.py` first. With the project's existing live-preview server, run `python3 ${SKILL_DIR}/scripts/visual_review.py <project_path>` and use only successful records from this run. Inspect each PNG at its actual presentation size and the whole deck at thumbnail scale; inspect details at full resolution where crop, glyphs, overlays or image clarity are uncertain. A failed or blank render is a blocking page defect. The renderer does not read the Design Spec or make an aesthetic verdict.

## 2. Compare Each Page with Its Contract

For every slide, record a page-specific observation for each applicable item. Under the expert visual-design profile, missing `Visual acceptance` or `Evidence mapping` on a page is a planning defect to repair before judging that page. Without that profile, use the available §IX fields and confirmed constraints; do not invent approved design requirements.

| Contract source | What to inspect in the actual PNG |
|---|---|
| Core message, Audience move, Content and Relationships | Can the viewer see the required claim, evidence, qualifiers and the intended relationship? Is an image doing the job the plan assigns it? |
| Composition, visual center, reading path and hierarchy | Where does the eye actually land first and travel next? Does that serve the slide's task? Treat Reference composition as intent to interpret, not exact coordinates. |
| Asset application and image direction | Are the actual subject, crop, protected areas, safe text region and image-to-claim association preserved? A decorative substitute does not satisfy an evidence task. |
| Design constraints (binding), decision refs and lock | Are explicitly approved properties retained? Cite the exact field or decision ID for each deviation. |
| Visual acceptance and Style Review Focus | Are the observable conditions met at final display size? Record a specific unmet condition rather than a generic score. |
| Adjacent slides and deck rhythm | Does this slide contribute a distinct visual and information role? Repeated rectangles, split columns or identical hero silhouettes require a justified comparison or redesign. |

For each page write `analysis/svg-design-review.md` with the SVG and PNG paths, SHA-256 hashes of the current SVG and PNG, applicable §IX slide heading and decision IDs, observed focal point and reading path, claim/evidence/image relationship, binding constraint check, visual acceptance check, neighbor comparison, outcome (`pass` / `revision_required` / `blocked`), and specific issues with evidence, impact, owner and recheck condition. Write observations from the pixels, not from the SVG markup or design intent. A generic “looks good” or a filled checklist does not count as evidence. If independent review is available, follow `design/references/role-runtime.md` stage 6; otherwise name the actual reviewer and mark the check as self-review. Never claim independence by switching roles within the same agent.

## 3. Repair and Verify

Any unmet binding constraint, missing claim/evidence, failed Visual acceptance condition, misleading image or weak repeated page silhouette is `revision_required`; do not enter export. Assign the root cause to its owner through `design/references/role-runtime.md`: repair SVG geometry and visual treatment in the Executor; return missing or conflicting content, assets or approved direction to the corresponding planning layer. A change to a confirmed decision follows the existing confirmation path. Update the Design Spec and editorial plan only when an approved plan actually changes; never rewrite acceptance wording merely to make a failed page pass.

After each consolidated repair pass, rerun the final SVG checker and `visual_review.py` for every changed page. Inspect the new PNG and its affected neighbors. Record before/after evidence and the result for each issue; a fix is closed only when the new render satisfies the cited condition and introduces no regression. Repeat until every page has a current `pass`. If a rendering or inspection capability is unavailable, keep the affected page `blocked`, state the specific missing capability, and do not report visual acceptance.

Before notes/export, confirm every page in the current SVG roster has a `pass` tied to its latest SVG and PNG, all blocking issues are closed, and the deck-level rhythm check is complete. Downstream PPTX proof remains mandatory because export may change fonts, crops or layering; a passed SVG review does not replace `design/scripts/editorial.py proof` and `finish`.
