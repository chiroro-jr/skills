# Driving the Linux iOS simulator (`agent-sim`)

`agent-sim` drives an Apple iOS simulator runtime on Linux via `x86Sim`.

## T3 Code note

T3 Code's built-in `device_*` tools report iOS simulators unavailable on Linux (they cover local Android emulators and remote macOS SSH hosts). Use `agent-sim` directly when running local Linux iOS verification.

## 1. Boot & status

```bash
agent-sim status               # check running phones (default device: `p`)
agent-sim up                   # boot `p` and wait for Home Screen (~60–90 s)
agent-sim serve                # optional: live browser viewer + interactive input
```

- Skip `agent-sim up` when `status` already reports `running`.
- Target a specific phone with `-d <name>` or `AGENT_SIM_DEVICE=<name>` (or manage parallel phones via `agent-sim pool`).

## 2. Install & launch

```bash
agent-sim install <path-or-url>   # accepts .ipa, .app, .zip, .tar.gz, or URL
agent-sim launch <bundle.id>
```

`agent-sim install` automatically converts device `.ipa` builds for the simulator and thins universal Mach-O binaries.

## 3. Inspect & interact loop

```bash
agent-sim snapshot                      # UI tree with @e1, @e2... refs, roles, labels, coords
agent-sim tap @e3                       # or `tap "Sign In"`, `tap 201 400`, `tap "Settings" --hold-ms 900`
agent-sim type "hello@example.com"      # types into focused field (`\n` = Return; `--keys` for HID keys)
agent-sim scroll down                   # up | down | left | right
agent-sim swipe x1 y1 x2 y2             # drag, back-swipe, pull-to-refresh
agent-sim wait "Home"                   # wait for text (`--gone` to wait for disappearance)
agent-sim screenshot -o shot.png        # capture visual state for layout checks
```

Useful environment controls (run `agent-sim <cmd> --help` for full flags):
- `press home|lock` · `appearance light|dark` · `orientation` / `rotate` · `status-bar`
- `open "<deep-link-or-url>"` · `location set LAT,LON` · `privacy grant|revoke <service> <bundle.id>`
- `addmedia <file>` · `push <bundle.id> <payload.json>` · `clipboard [text]` · `record -o flow.mp4`
- `agent-sim test` — run `XCTest` / `XCUITest` bundles directly (when supported by the installed `agent-sim` version).

## 4. Debug & shut down

```bash
agent-sim logs <bundle.id>       # os_log output + last crash cause/backtrace
agent-sim terminate <bundle.id>  # stop app (also tests cold-restart persistence)
agent-sim down                   # shut the simulator down when done
```

## Gotchas

- **Re-snapshot after mutations:** `@eN` refs come from the latest `snapshot` and go stale after taps or navigation.
- **Cold-launch JIT pause:** If `snapshot` reports `(not answering yet: starting or busy)` right after launch, wait 1–2 s and re-snapshot (`x86Sim` JIT-compiles frameworks on first launch).
- **Never overwrite hook dylibs while running:** Shut down with `agent-sim down` before upgrading `agent-sim` or rebuilding hooks.
