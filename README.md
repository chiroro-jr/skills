# Skills

This repository contains the personal skills I’ve collected into one place.

## Installation

Install all skills in one project:

```bash
npx skills add https://github.com/chiroro-jr/skills
```

Install all skills globally:

```bash
npx skills add -g https://github.com/chiroro-jr/skills
```

Install a specific skill in one project:

```bash
npx skills add https://github.com/chiroro-jr/skills --skill dbml
```

Install a specific skill globally:

```bash
npx skills add -g https://github.com/chiroro-jr/skills --skill dbml
```

## Available Skills

### Webcraft

Eight linked skills for marketing websites, from project setup through working code. Choose **design-only**, **code-only**, or **design-then-code** during initialization. Code work reuses a confirmed existing project or the chosen framework; a new project defaults to vanilla HTML/JavaScript with Vite and Tailwind when there is no preference. Buildless HTML is an explicit option. Design tools need verified access to the required capabilities.

| Skill | Output |
| --- | --- |
| [webcraft-init](webcraft-init/SKILL.md) | `00-project.md`: mode, workspace, tools, artifact locations and stage ledger |
| [webcraft-brief](webcraft-brief/SKILL.md) | `01-brief.md`: audience, goals, scope and evidence |
| [webcraft-plan](webcraft-plan/SKILL.md) | `02-site-plan.md` and visual sitemap |
| [webcraft-copy](webcraft-copy/SKILL.md) | `03-copy.md`: section copy or an index to its authoritative source |
| [webcraft-wireframe](webcraft-wireframe/SKILL.md) | `04-wireframes.md` and editable low-fidelity pages or frames |
| [webcraft-direction](webcraft-direction/SKILL.md) | `05-direction.md` and rendered visual concepts |
| [webcraft-design](webcraft-design/SKILL.md) | `06-design.md` and complete responsive designs |
| [webcraft-build](webcraft-build/SKILL.md) | Working website and `07-validation.md` |

Initialization inspects existing components, token systems, shadcn configuration and design libraries, then establishes **preserve**, **extend**, **redesign**, or **new**. Existing systems take precedence over the [neutral starter theme](webcraft-init/assets/template.css). Direction owns visual-system choices; design completes components and maintains a viewable style guide. No shadcn component dependency is imposed.

UI stages fetch relevant [Jakub Krehel skills](https://github.com/jakubkrehel/skills) from the current upstream default branch on demand, using one resolved commit per task. They do not require installing or vendoring the collection. The project record notes fetched revisions and unavailable guidance.

The copy stage similarly follows [Corey Haines's copywriting guidance](https://github.com/coreyhaines31/marketingskills/tree/main/skills/copywriting). It adds page messaging notes, sourced customer language, headline/CTA alternatives, and relevant metadata while preserving the section plan, evidence requirements, and authoritative copy source. Frameworks are optional aids; they do not justify invented offers or claims.

Motion follows [Emil Kowalski's skills](https://github.com/emilkowalski/skills/tree/main/skills) with the same current-upstream, one-revision-per-task policy: direction selects purposeful opportunities, design implements or prototypes them, and build verifies playback and behaviour. Reduced motion, interruption and input methods are part of the handoff. Design tools without animation support use editable state frames and explicit notes; animation does not require switching to code or installing a library.

Records default to the website project's `docs/webcraft/`, not this skills repository. In code-only mode, wireframe routes evolve into the finished site. In design software, wireframes, concepts and final designs occupy separate boards. Design-only ends at design handoff.

Invoke a stage to create, resume or revise its work. A repeated command preserves existing decisions; if no change is specified, it asks what to revise. Missing prerequisites are reported with the appropriate earlier command; equivalent existing artifacts can satisfy them. Each stage reports affected downstream work and the next step without automatically running it. `ready` does not mean user-approved.

Install the eight skills together using the repository installer above, or select their names with `--skill`. Invoke them using your agent's skill mechanism, such as `$webcraft-init` in Codex or `/webcraft-init` in clients with slash commands. Stage records remain usable across sessions; the skills do not require one another's instruction files to be installed at relative filesystem paths.

The workflow adapts Relume's [section planning](https://www.relume.ai/resources/docs/building-a-sitemap-with-ai), [editable wireframes](https://www.relume.ai/resources/docs/how-to-create-and-edit-wireframes-in-the-relume-site-builder), and [visual concepts](https://www.relume.ai/resources/docs/concept-creation-using-the-relume-style-guide-builder). It does not claim to reproduce Relume's internal agents or require its component library. Instruction structure follows OpenAI's [skill and prompt guidance](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra): focused descriptions, conditional detail, and explicit completion boundaries.

### `better-agent-md`
Helps review and improve repository-level agent instruction files such as `CLAUDE.md` and `AGENT.md`.

Focus areas:
- auditing weak or bloated instructions
- rewriting agent guidance to be more actionable
- keeping agent docs procedural, durable, and repo-specific

Installation:

```bash
npx skills add https://github.com/chiroro-jr/skills --skill better-agent-md
```

### `dbml`
Helps create, refine, and validate database schemas written in DBML.

Focus areas:
- authoring readable DBML schemas
- translating SQL schemas into DBML
- documenting tables, enums, refs, indexes, checks, and related structures

Installation:

```bash
npx skills add https://github.com/chiroro-jr/skills --skill dbml
```

### `oklch`
Helps work with OKLCH colors for CSS, design tokens, and palette design.

Focus areas:
- converting between OKLCH and other color spaces
- building balanced palettes and shade ramps
- handling gamut and chroma issues for display-ready color output

Installation:

```bash
npx skills add https://github.com/chiroro-jr/skills --skill oklch
```

### `pencil-design`
Helps design UIs in Pencil (`.pen` files) and generate production-oriented code from those designs.

Focus areas:
- reusing design system components
- using design tokens instead of hardcoded values
- checking layouts for overflow and visual issues
- supporting design-to-code workflows

Installation:

```bash
npx skills add https://github.com/chiroro-jr/skills --skill pencil-design
```

### `sourcerer`
Helps research libraries, frameworks, packages, and GitHub repositories source-first.

Focus areas:
- searching persistent local clones in `~/.sourcerer/repos`
- cloning missing GitHub repos into the Sourcerer cache
- safely refreshing cached repos with `scripts/update-repos.sh`
- answering from source, docs, tests, and examples with immutable GitHub permalinks
- using git history, blame, PRs, and issues for change/rationale questions
- falling back to ctx7/find-docs only when no usable reference repo exists

Installation:

```bash
npx skills add https://github.com/chiroro-jr/skills --skill sourcerer
```
