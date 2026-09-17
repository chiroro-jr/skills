---
name: webcraft-wireframe
description: Create or revise editable low-fidelity Webcraft pages in the chosen code project or design tool.
---

# Webcraft wireframe

Turn section intent and draft copy into actual low-fidelity pages. `04-wireframes.md` indexes the work; it does not replace visual artifacts.

Use [upstream domain guidance](references/upstream.md) when the relevant UI work begins. Fetch only the needed domain and its supporting references.

## Start or resume

Read `00-project.md`, brief, plan, draft copy, and existing wireframe records. Inspect equivalent supplied artifacts before accepting them. Missing setup, page/section plan, or usable draft copy requires the relevant `/webcraft-init`, `/webcraft-brief`, `/webcraft-plan`, or `/webcraft-copy` input; name what is missing instead of silently running earlier stages.

Create missing wireframes, resume incomplete pages, or revise the requested portion. If ready work exists and no change was requested, ask what to change. Preserve stable section IDs and unrelated work. If pages have already been styled, do not strip their styling merely because this command was invoked; propose structural changes in place or on a scoped copy when comparison is needed.

An explicit restart may rework this stage; preserve its prior milestone through existing history or a scoped snapshot. Approval belongs to a specific revision and does not automatically carry over to substantive edits.

## Compose the wireframes

Match layouts to section purpose, content shape, and visitor action. Reuse suitable components in the project or design file; create a layout only when existing choices do not fit. No proprietary Relume library is required or assumed.

Use meaningful draft headings, CTA labels, realistic copy lengths, and labelled image slots with intended subject and proportions. Use the recorded design-system decision. For a new system, keep typography and color values neutral while retaining semantic roles: a primary action uses primary/primary-foreground even when those values are monochrome. Use background/foreground, muted/muted-foreground, border, input, and ring for their actual roles. In an existing system, reuse components and tokens; simplify presentation with a scoped wireframe theme only when needed, without overwriting global brand values. Establish hierarchy, spacing, navigation, and mobile reflow while deferring decorative styling. A page of empty grey boxes cannot test content fit.

### Code-only

Work in the confirmed code root. If it is new, scaffold the framework chosen in init using current official guidance, or use vanilla HTML/JavaScript with Vite and Tailwind for the default. Use buildless HTML only when explicitly selected. If the directory changed since init or now contains another project, resolve that before scaffolding. Detect and consistently use the package manager and existing scripts.

For a new system using Tailwind, copy the starter theme recorded in `00-project.md` into the project's stylesheet and import it through the normal application entry. It requires Tailwind compilation; a static server alone cannot process it. Follow current official Tailwind integration guidance. For explicitly buildless work, reuse its plain CSS variable values with ordinary CSS rules instead of shipping unprocessed Tailwind directives. Existing token systems take precedence. If the recorded starter path moved, locate the installed webcraft-init asset or report it unavailable; do not fetch an unrelated template. In vanilla Vite, configure all planned HTML entry pages for production output, not just the development preview.

Create actual planned routes and shared sections in the application's normal structure. For repeated content templates, create the template and representative data rather than duplicate every possible entry. These are the pages direction/design/build will refine, not a separate wireframe application. Navigation should work; represent unconnected transactions honestly as prototypes.

Use available code-quality guidance. Before browser work, use hitch when available to inspect running terminals/servers and inspect environment files for configured ports without exposing secrets. Reuse a confirmed server; if status is unclear, ask before starting one. Use the chrome-devtools-cli skill when available for browser inspection. Check the created pages at desktop and mobile widths and fix evident layout failures.

### Design-only or design-then-code

Use the chosen tool's actual available API and relevant tool skill, such as pencil-design, when available. Keep the user's selected framework and neutral wireframe scope over conflicting optional styling prescriptions. Verify access to the target file; do not infer edit capability from a read connector.

For a new design system, represent the starter semantic roles as native design variables/styles with neutral values. For existing libraries, reuse native instances and variables; do not replace the library with a CSS-derived clone.

Create editable wireframe frames for planned pages/templates, with mobile layouts that explain meaningful reflow. Reuse component instances and label frames with page/section IDs. Keep wireframes separate from later concept/design boards. Inspect rendered frames for overflow, order, and legibility. If editing or visual inspection is unavailable, report the blocker rather than substituting a written description.

## Complete and hand off

Use [the wireframe record](references/artifact.md). Ready means the scoped pages are viewable and editable, match the plan and content, and establish responsive hierarchy. If visual checks could not run, record that gap and do not claim visual verification.

Update revision, actual approval, input versions, source pointers, and the ledger in `00-project.md`. Transfer copy authority explicitly if content now lives in pages or frames. Flag affected downstream work without regenerating it. Finish with preview/file links, gaps, and `/webcraft-direction` as the normal next step. Stop at the stage boundary.
