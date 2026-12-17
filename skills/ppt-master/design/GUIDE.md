# Shared Expert Design Workflow

This is the style-independent overview inside ppt-master. The skill entry point is the parent SKILL.md; workflows/generate-pptx.md owns phase order, confirmations and export. Do not restart routing from this file.

## Seven Stages and Responsibilities

| Stage | Outcome | Execution point |
|---|---|---|
| Research | Audience, decision, facts, evidence boundaries and reference rationale | Strategist handoff A |
| Art direction | Distinct alternatives, proposed system and selection rationale | Before Stage 2 confirmation |
| Information editing | Each slide's question, claim, evidence, relationships and visual intent | Handoffs A/B |
| Assets and composition | Inspection of actual assets, high-risk layout trials and final selection | Handoff C, after asset acquisition |
| Production | SVGs, speaker notes and PPTX following the approved plan | Executor |
| Visual review | Actual renders, defect diagnosis, ownership and verification | After SVG completion and PPTX proof |
| Final verification | Consistency of the current version, repairs and delivery scope | Before finish |

[role-runtime.md](references/role-runtime.md) is the sole owner of full role-prompt loading, role sequence, permissions and independent review rules. See [strategist.md](references/strategist.md) for planning, Design Spec finalization and handoffs; see [run.md](references/run.md) for scripts, record formats and acceptance.

## Single Source for Styles

Built-in styles live in templates/styles/ and personal styles in templates/local/styles/; discovery uses their respective styles_index.json files. Selection and confirmation follow the existing template route. When no Style is selected, use free design, record free-design and do not apply the enterprise style implicitly.

Within a style workspace, templates/design_spec.md alone owns metadata and core methods. Optional references/, examples/ and assets/ are copied by the installer into the project at templates/style-resources/<id>/. Subsequent roles call the skill's scripts/style_resources.py for the project-local paths relevant to their stage; do not scan another catalog or keep reading library originals.

Examples support research into why a composition works; they are not a prescribed slide order or mandatory page prototypes. Supporting assets enter the project asset inventory only after explicit selection for the current design. Compose Brand identity, Layout structure and Style methods according to template ownership rules.

## Design Quality

Every slide plan must preserve its focal point, the explanatory relationship between content and imagery, and its difference from adjacent slides. Write adopted decisions into the project Design Spec's expert extension, not only role logs. The mandatory [Design-to-SVG review](../workflows/stages/design-svg-review.md) compares each actual render with its page contract before export. Reviewers must verify machine signals; technical success does not establish visual quality. Return system or page defects to the responsible role, repair them and rerender; changing review records alone is insufficient.
