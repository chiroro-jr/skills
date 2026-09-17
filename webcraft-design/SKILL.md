---
name: webcraft-design
description: Apply a selected Webcraft visual direction across responsive website pages in code or design software.
---

# Webcraft design

Produce the complete visual and interaction design, refining actual code pages or editable design frames. Record decisions and evidence in `06-design.md`.

Use [upstream domain guidance](references/upstream.md) when the relevant UI work begins. Fetch only the needed domain and its supporting references. For motion work, follow [Emil Kowalski’s upstream guidance](references/motion.md) for this stage.

## Start or resume

Read `00-project.md`, current plan/copy, wireframes, and selected direction; inspect the actual visual sources. Accept equivalent inspected artifacts and link them. Missing setup, layouts, or a selected direction requires the relevant earlier Webcraft stage. Name the missing input; do not silently run it or pick an unapproved alternative.

Create missing designs, resume unfinished pages, or update the requested part. If designs are ready and no change was requested, ask what to revise. Preserve unrelated work and the selected direction. Resolve material stale-input issues before applying them. Use a question tool when available.

An explicit restart may rework this stage; preserve its prior milestone through existing history or a scoped snapshot. Approval belongs to a specific revision and does not automatically carry over to substantive edits.

## Apply the system

Use available frontend-design guidance for visual judgment within the selected direction. Apply shared typography, section color schemes, spacing, controls, imagery, and reusable components across all scoped pages/templates. Preserve meaningful differences between page purposes rather than making every page look like the homepage.

Complete reusable component variants and states in the existing system, respecting preserve/extend/redesign/new. Keep the style-guide page/board synchronized with the actual components and tokens. Do not copy the starter theme over selected direction values or rename an established token system.

Fit actual copy and assets. Resolve text overflow, empty content, image proportions, hierarchy, and mobile reflow. Design relevant navigation, hover/focus, open/closed, loading, success, error, and reduced-motion states where the site's interactions require them. Avoid producing a catalogue of states for controls the site does not have.

Implement selected motion in code or prototype it in the chosen design tool, using existing motion tokens where available. Specify triggers, start/end states, timing/easing, repetition, interruption/exit behaviour, and reduced-motion treatment for meaningful interactions. Inspect playback rather than judging motion from screenshots. If the design tool cannot reproduce an effect, keep editable state frames and precise implementation notes, identifying what remains unverified. Design-only handoff includes these notes without requiring code.

### Code-only

Refine the existing page routes and shared components from wireframing; do not rebuild them as a second styled application. Bring in selected concept styles and establish authoritative tokens in the project's existing styling system. Preserve functioning behaviour and use the established framework/tooling with available code-quality guidance.

Make local presentation interactions usable. Keep unconnected external transactions explicitly provisional; final integrations belong to build. Before browser checks, inspect running servers via hitch when available and configured environment ports; ask if status is unclear. Use chrome-devtools-cli when available to inspect desktop/mobile layouts, navigation and relevant states. Fix observed issues before handoff.

### Design-only or design-then-code

Create complete designs on separate boards from wireframes/concepts, using the chosen tool's components, variables, and constraints. Use a suitable available tool skill, such as pencil-design, while preserving framework choices and scope. Map page/section IDs to frames. Include responsive variants for distinct layouts and reusable component variants for meaningful states. Annotate behaviour not expressible by the tool's prototype capabilities.

Inspect rendered designs for clipping, missing content, contrast, alignment, and consistency. Identify implementation assets and their export locations. Native editable frames and reusable styles are required deliverables; screenshots alone are evidence, not the design source.

## Complete and hand off

Use [the design record](references/artifact.md). Ready means scoped pages/templates, responsive behaviour, required interaction states, and available assets are represented and visually reviewed. Record actual remaining gaps; design completeness does not imply functional integrations or verified coded accessibility.

Update revision, input versions, actual approval, authoritative sources, and `00-project.md`. Flag affected existing implementation for review if designs changed. In **design-only**, deliver design handoff and mark build not-applicable; do not suggest implementation as required. In **code-only** or **design-then-code**, link the results and recommend `/webcraft-build`. Do not start it automatically.
