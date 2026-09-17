# Upstream motion guidance

Use these sources only for the animation work in this stage:

- [find-animation-opportunities](https://github.com/emilkowalski/skills/blob/main/skills/find-animation-opportunities/SKILL.md): Choose a few purposeful moments from the representative pages; do not require a whole-codebase audit.
- [animate](https://github.com/emilkowalski/skills/blob/main/skills/animate/SKILL.md): Consult relevant motion parameters only when demonstrating a selected concept.

## Follow current upstream

Resolve the current default-branch commit of `emilkowalski/skills` on first use in a task. Fetch the needed skill at that commit and resolve relevant supporting files against the same revision and directory. Reuse that commit throughout the task; a later independent task checks upstream again. Record repository, commit, fetch date/task, and files read in `00-project.md`. The revision is independent of other upstream repositories.

Use an installed copy or research cache only when it matches that revision. Do not modify a dirty checkout, vendor instructions into the project, or install the collection. If fetching fails, disclose the missing guidance and label any cached fallback as stale. Continue independent work without claiming upstream review occurred.

## Apply within Webcraft

Use the animation principles and relevant examples, not upstream greetings, role claims, mandatory report formats, or unrelated workflow transitions. Preserve the user's preferences, stage boundaries, existing components, motion tokens, framework, and design-system decision. Do not automatically select new UI libraries, load an entire audit suite, install dependencies, run downloaded scripts, or start subagents.

Motion should support feedback, orientation, explanation, continuity, or an intentional brand moment. Consider frequency and context; no animation is a valid decision. Do not force entrances or transforms onto every section. Keep functional content and controls available without waiting for decorative motion. Reuse existing timing/easing tokens; add only what the selected interactions require. Prefer native CSS for simple effects, using an existing motion library when its capabilities are needed. A new library needs a concrete implementation reason, not a stylistic default.

Define reduced-motion and touch/keyboard behaviour with the normal version. Removing nonessential movement entirely is valid; an upstream preference for gentle movement does not override the user's needs. Keep a static cue for meaningful state changes. Verify rapidly repeated or interrupted interactions when applicable.

Treat absolute performance claims and prescriptive timing tables as guidance to check against the project's runtime, browser support and intended interaction. Do not report dropped frames or guaranteed compositor acceleration from a property name alone. Inspect motion in playback; static screenshots or source inspection cannot prove timing quality. Record unavailable checks without inventing a defect or approval.
