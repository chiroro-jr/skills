---
name: webcraft-build
description: Implement and verify a Webcraft website from completed designs, or finish production behaviour in pages already designed in code.
---

# Webcraft build

Deliver a working marketing website in the selected framework, with observed validation recorded in `07-validation.md`.

Use [upstream domain guidance](references/upstream.md) when the relevant UI work begins. Fetch only the needed domain and its supporting references. For motion work, follow [Emil Kowalski’s upstream guidance](references/motion.md) for this stage.

## Start or resume

Read `00-project.md`, current brief/plan, authoritative copy, and design handoff; inspect the actual design or existing code. Accept equivalent designs only after inspecting their coverage. If required setup or usable designs are missing, name the missing inputs and recommend the relevant Webcraft stages; do not silently invent them.

If mode is **design-only**, explain that build is outside the recorded mode and ask whether to change it via `/webcraft-init`. Do not change the mode implicitly. If code work already exists, resume or revise the requested portion; if build is complete and no change was requested, ask what to change instead of rebuilding the website.

An explicit restart may rework this stage; preserve its prior milestone through existing history or a scoped snapshot. Approval belongs to a specific revision and does not automatically carry over to substantive edits.

## Implement the design

### Code-only

Keep the actual routes, components, tokens, and copy established in earlier stages. Complete missing functionality and production concerns. Replace a prototype only where its structure or behaviour cannot support the required site, not merely because a new stage began.

### Design-then-code

Inspect the current design document through the available connector or local artifact, including component structure, styles, responsive variants, assets, and interaction notes. Use an appropriate available design-to-code skill. Tool-specific suggestions must not replace the framework selected in init.

Work in the confirmed code root. Reuse an existing project; for a new one, scaffold the selected framework using current official guidance or use the selected vanilla Vite + Tailwind default. Buildless HTML remains an explicit exception; do not add separate Vite tooling to an existing framework. For vanilla Vite, include every planned HTML page in the production build. Reuse the existing design system according to the recorded decision. For a new system, the starter theme recorded by init may provide the token structure, but replace its neutral values with the selected design variables before handoff. Preserve semantic names across tool and code; shadcn-compatible tokens do not require installing shadcn. Keep the style-guide view aligned with implemented components. Map the design's page/section IDs, shared components and tokens into the codebase. Preserve traceability to source frames. Compare rendered pages with the design at matching widths, allowing deliberate responsive adaptation rather than tracing fixed screenshot coordinates.

## Finish and verify

Apply available code-quality guidance. Detect the package manager from lockfiles and metadata before JS/TS commands, and prefer existing project scripts. Resolve conflicting tooling rather than generating a second lockfile. Complete scoped navigation, forms/integrations, content loading, metadata, responsive behaviour, accessibility and assets. No invented backend success states: if credentials, services, or approved content are missing, record the affected functionality as blocked and continue independent work.

Before browser testing, inspect running servers through hitch when available and environment files for configured ports without exposing secrets. Reuse an established server. If status is unclear, ask before starting another. Use chrome-devtools-cli when available for browser verification. Check relevant desktop/mobile routes, keyboard navigation, links/CTAs, and form success/failure paths with controlled test data. Avoid real customer submissions or other external actions unless authorized.

Run the relevant existing build/type/lint/test checks. Add tests only for concrete consequential behaviour not already protected; explain the failure and gap before changing tests. Inspect the rendered result and fix observed regressions within scope. Report checks that could not run; a build passing is not visual or functional verification.

Implement the motion handoff and verify it in the browser: normal and reduced-motion settings, relevant pointer/keyboard/touch paths, repeated triggers, and interrupted exits where applicable. Check that decorative reveals do not leave content hidden when animation code fails and that motion does not delay usable controls. Use targeted upstream animation review for the effects actually implemented; diagnose observed performance problems rather than assuming an effect is smooth from its CSS properties. Record playback evidence and any checks that remain unverified.

## Complete and hand off

Use [the validation record](references/artifact.md). Ready means scoped pages and behaviour work, relevant checks have run, observed defects are addressed, and no required integration is being passed off as a mock. If required work is blocked, preserve partial results and identify the exact dependency.

Update revision, input versions, actual approval, source mappings, and `00-project.md`. Include code/preview links, run instructions, checks and remaining limitations. The normal next step is user review or launch preparation, not another mandatory skill. Building does not itself authorize deployment, publication, committing, or external messaging.
