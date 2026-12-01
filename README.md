# Skills

Personal agent skills I actively maintain and use.

## Installation

Install all skills in one project:

```bash
npx skills add https://github.com/chiroro-jr/skills
```

Install all skills globally:

```bash
npx skills add -g https://github.com/chiroro-jr/skills
```

Install a specific skill:

```bash
npx skills add https://github.com/chiroro-jr/skills --skill sourcerer
npx skills add -g https://github.com/chiroro-jr/skills --skill sourcerer
```

## Available skills

### [`sourcerer`](sourcerer/SKILL.md)

Answer library, framework, and repo questions directly from the source code, with SHA-pinned GitHub permalinks.

- Opens repos via `scripts/repo.sh` into a self-cleaning blobless cache (`/var/tmp/sourcerer` on Linux, `$TMPDIR/sourcerer` on macOS, overridable via `$SOURCERER_REPOS`)
- Isolates refs in per-ref worktrees (`<repo>@<ref>`) with per-repo locking so parallel agents never clobber each other
- Covers git history, blame, PRs, issues, and older versions in [`history.md`](sourcerer/history.md)
- Falls back to official docs and web search only when no usable repo exists

```bash
npx skills add https://github.com/chiroro-jr/skills --skill sourcerer
```

### [`code-quality`](code-quality/SKILL.md)

Rules for writing, changing, debugging, testing, and reviewing code.

- Reuse existing domain modules before adding code; keep refactors separable from behavior changes
- Boundary input validation, real error propagation, authorization checks, and deliberate dependency upgrades
- Behavior-anchored regression tests and obsolete-test cleanup
- Direct verification and read-only structured reviews

```bash
npx skills add https://github.com/chiroro-jr/skills --skill code-quality
```

### [`speed-up-ci`](speed-up-ci/SKILL.md)

Measure where a repo's CI minutes go and cut the biggest measured cost first (user-invoked).

- Profiles GitHub Actions wait, setup, and run times, runs per PR, wasted minutes, flake rate, cache hit rate, and test-process CPU/memory
- Ranks fixes by wall-time saved per day with explicit backfire checks and verification guardrails

```bash
npx skills add https://github.com/chiroro-jr/skills --skill speed-up-ci
```

### [`prune-tests`](prune-tests/SKILL.md)

Audit a test suite and delete tests that guard no behavior (user-invoked; supports `--report`).

- Classifies tests that depend on the past, nothing, implementation details, or duplicate coverage
- Removes test-only production helpers and proves remaining coverage by breaking production code on purpose
- Adapted from [`caldoai/skills`](https://github.com/caldoai/skills/blob/main/skills/prune-tests/SKILL.md) (MIT, see [`LICENSE-caldo`](prune-tests/LICENSE-caldo)) and OpenClaw's CI write-up

```bash
npx skills add https://github.com/chiroro-jr/skills --skill prune-tests
```

### [`ios-on-linux`](ios-on-linux/SKILL.md)

Compile and test iOS apps locally on Linux using [`omarchy-apple-dev`](https://github.com/joshuaswarren/omarchy-apple-dev) and [`agent-sim`](https://github.com/Developing-Gamer/agent-sim) (`x86Sim`). Assumes both tools are installed; local development and testing only (release builds and App Store uploads stay on macOS).

- Cross-compiles Swift/SwiftUI, Flutter, and React Native/Expo arm64 `.ipa` builds on Linux (`build.md`, `rn-expo.md`)
- Boots, installs, drives, screenshots, and collects logs/crashes on the Linux iOS simulator (`simulator.md`)

```bash
npx skills add https://github.com/chiroro-jr/skills --skill ios-on-linux
```

### [`setup-ios-on-linux`](setup-ios-on-linux/SKILL.md)

Install, repair, or upgrade the Linux iOS toolchain (`omarchy-apple-dev`) and simulator (`agent-sim` / `x86Sim`) using upstream installers and docs (user-invoked).

- Delegates installation to upstream `install-toolchain.sh`, `flutter/setup.sh`, and `agent-sim setup` / `doctor`
- Covers recurring workstation gotchas: Swift `--repair`, Flutter SDK bumps, RN/Expo `plutil` shim, Vulkan GPU ICD, and stopping simulators before upgrades

```bash
npx skills add https://github.com/chiroro-jr/skills --skill setup-ios-on-linux
```
