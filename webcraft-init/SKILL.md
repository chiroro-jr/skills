---
name: webcraft-init
description: Establish or revise a Webcraft website project's design mode, workspace, framework, and tool access.
---

# Webcraft init

Establish the environment for a marketing website. Produce `00-project.md`; leave application scaffolding and design creation to the relevant later stage.

## Invocation

Inspect the current directory, its instructions, and existing project records before asking questions. Find `00-project.md` in the recorded artifact directory or `docs/webcraft/`; search within the selected project if necessary. If several records could apply, ask which project to use.

Create a record when absent, resume incomplete setup, or apply the user's requested changes. If setup is complete and no change was requested, summarize the recorded choices and ask what to revise. Use a question tool when available. Preserve unrelated decisions; a repeated invocation is not a reset.

An explicit restart may rework this stage; preserve its prior milestone through existing history or a scoped snapshot. Approval belongs to a specific revision and does not automatically carry over to substantive edits.

## Establish the project

- Ask which mode to use unless already specified: **design-only**, **code-only**, or **design-then-code**. Design-only ends with design handoff; code-only refines actual pages; design-then-code uses design software until build.
- If the current directory contains an existing project, identify it and ask whether to work there unless that choice was already explicit. In a monorepo, identify the target app. Otherwise establish the output folder. Do not replace an existing stack or scaffold over unrelated files.
- For either mode involving code, reuse the confirmed project's framework and tooling. For a new project, ask the framework preference; default to vanilla HTML/JavaScript with Vite and Tailwind CSS when the user has none. Keep buildless HTML an explicit exception. Tailwind is the default styling choice for new code projects, not a reason to migrate an existing project or add separate Vite tooling to a framework that already owns its build. Detect an existing package manager from lockfiles and package metadata; resolve conflicting lockfiles instead of guessing. A future package manager can remain undecided until scaffolding. Do not run a framework generator during init.
- For either mode involving design software, establish the tool and existing file or intended new-file location. Inspect the actual available connector/MCP capabilities. Verify a harmless read of the intended document or workspace and record whether create/edit and visual inspection/export are supported. A listed connector, read-only Figma access, or a Pencil skill file alone does not establish editing access. Mark untested write access as unverified; never claim a write test occurred when it did not.
- If required access is unavailable, report the specific limitation and ask for connection repair or an explicit tool/mode change. Save partial setup with the blocker. Do not silently substitute screenshots, code, or another design tool for editable designs.
- Establish the artifact directory, default `docs/webcraft/` relative to the selected project. Design-only projects still need a local folder for records. Record code root separately for design-then-code, even when it will be created later.

## Inspect the existing design system

Inspect component directories, package dependencies, `components.json`, global styles, semantic tokens, fonts, themes, style-guide/Storybook pages, and any linked design-tool libraries. A shadcn configuration is evidence to inspect, not proof that all its components or colors are defaults. Identify the actual shared UI package in a monorepo.

Summarize what exists and ask whether to **preserve**, **extend**, or **redesign** it unless the user has already decided. Preserve reuses existing tokens/components; extend adds missing roles/components; redesign changes only the agreed scope and records affected consumers. If nothing is found, ask whether a system exists elsewhere before selecting **new**. Inspect supplied sources where accessible; record inaccessible sources as unknown rather than declaring no system exists.

For a new system, record [assets/template.css](assets/template.css) as the starter source, using its resolved location so later stages can find it. It is a neutral Tailwind foundation with shadcn-compatible semantic names, not a dependency on shadcn components. Do not copy it into an existing theme or create application files during init. Record authoritative token/component locations, design-system decision, theme scope, and relevant brand inputs. Direction owns visual decisions; design completes component variants and states; build preserves or translates the system.

Use [the project record](references/project-record.md) to save decisions. Record only capabilities and paths actually established; do not store credentials. Existing user authorization persists across reruns.

## Revision and handoff

Changing the mode, framework, design-system decision, or design file may invalidate later artifacts. Identify affected stages in the ledger with reasons; do not automatically migrate code, delete designs, or repeat those stages. A typo correction need not invalidate anything.

Ready means mode and workspace are confirmed, applicable framework and design target are established, and the required tool capabilities have evidence or explicit unresolved limits. A connector requiring a future write cannot be labelled write-tested. Keep overall setup blocked if a required capability is absent.

Finish with the record link, readiness or blocker, and the next command: `/webcraft-brief` for a new project, or the earliest affected stage for a revision. Completing init does not authorize running the next stage.
