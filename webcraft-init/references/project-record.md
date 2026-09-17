# Project record

Write `00-project.md` in the chosen artifact directory. Adapt these fields to the project; use explicit unknowns rather than invented values.

```markdown
# Project

Revision: 1
Status: draft | ready | blocked | needs-review
Approval: not requested, or the actual user decision and date

## Working environment
- Name:
- Mode: design-only | code-only | design-then-code
- Workspace root:
- Existing project reuse: confirmed by user / new workspace
- Artifact directory:
- Code root and framework: or not applicable
- Styling/build stack:
- Design-system inventory: components, tokens, themes, typography, documentation and design libraries
- Design-system decision: preserve | extend | redesign | new; scope and user confirmation
- Authoritative component/token locations:
- Starter theme source: resolved path to init assets/template.css; only for a new system
- Theme scope: light, dark, both, or existing behaviour
- Package manager: detected / deferred / not applicable
- Design tool and document/workspace identifier: or not applicable
- Design access evidence: read result, available edit operations, visual inspection capability, date
- Access limits: unavailable / supported but untested / verified
- Final deliverable:

## Artifact map
| Stage | Record | Editable visual or code location | Status | Revision | Inputs used / reason for review |
| Init | 00-project.md | n/a | ready | 1 | |
| Brief | 01-brief.md | n/a | not-started | | |
| Plan | 02-site-plan.md | sitemap | not-started | | |
| Copy | 03-copy.md | content source when transferred | not-started | | |
| Wireframe | 04-wireframes.md | routes or design frames | not-started | | |
| Direction | 05-direction.md | concept previews | not-started | | |
| Design | 06-design.md | refined pages or design frames | not-started | | |
| Build | 07-validation.md | working code | not-started or not-applicable | | |

## Authority and decisions
- Current authoritative copy location:
- Current authoritative design/token location:
- Style-guide page/board location:
- Upstream guidance: repository, resolved commit, fetch date/task, skills actually read, unavailable sources
- Selected visual direction: undecided until direction stage
- Confirmed decisions and their rationale:
- Open decisions and blockers:
- Next recommended command:
```

## Artifact conventions

Use these conventions across Webcraft; the stage skills include their own input and output requirements.

- Records track decisions and link to the actual deliverables. A wireframe or design record is not the visual artifact itself.
- Status `ready` means usable by the next stage, not user-approved. Record approval separately, only when actually given, and tie it to the approved revision. Use `draft` for incomplete work, `blocked` for unavailable required input/capability, and `needs-review` for potentially outdated work.
- Increment a record's revision for substantive changes. Record the input revisions or external versions used. Retain stable page and section IDs across wording and ordering changes.
- Update the stage's ledger entry at handoff. Flag existing downstream work only when a change affects it, naming the reason. Do not erase or automatically regenerate it.
- Keep one authoritative copy source and one current visual source. After transferring copy into code or a design file, keep `03-copy.md` as an index with decisions and source links rather than an unsynchronized duplicate.
- Equivalent existing briefs, plans, copy, or designs can satisfy prerequisites after inspecting them. Link and map their contents instead of forcing the user to repeat earlier commands.
- Numbered filenames are the usual sequence, not a requirement to complete unrelated work. Design-only marks build not-applicable. Copy and wireframes may iterate together.
- Preserve previous milestones through existing version history or scoped snapshots when needed. Do not auto-commit or make permanent duplicate applications.
