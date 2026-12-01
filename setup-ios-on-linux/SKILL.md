---
name: setup-ios-on-linux
description: Install, repair, or upgrade Linux iOS build tools (omarchy-apple-dev) and simulator (agent-sim).
disable-model-invocation: true
---

# Setup iOS on Linux

Install, repair, or upgrade local Linux iOS development tooling by following the upstream installers and docs of [`joshuaswarren/omarchy-apple-dev`](https://github.com/joshuaswarren/omarchy-apple-dev) and [`Developing-Gamer/agent-sim`](https://github.com/Developing-Gamer/agent-sim).

Local development and testing only. Never commit `Xcode.xip`, built Apple SDKs, or signing credentials to git.

## 1. Check current state

Probe what is already installed so you only run what is missing or outdated:

- Toolchain: `which swift xtool rcodesign`, `${OMARCHY_APPLE_DEV_DIR:-~/omarchy-apple-dev}`, `~/.config/swiftpm/swift-sdks/darwin.artifactbundle`, and `which flutter`.
- Simulator: `which agent-sim`, `agent-sim --version`, `agent-sim status`, and `agent-sim doctor` (if supported).

Read the current upstream docs in each repo (`README.md`, `GETTING-STARTED.md`, `docs/DISTROS.md`, `--help`) before running commands — upstream flags and version pairings change faster than any static guide.

## 2. Build toolchain (`omarchy-apple-dev`)

Clone or update `OAD="${OMARCHY_APPLE_DEV_DIR:-$HOME/omarchy-apple-dev}"` from `https://github.com/joshuaswarren/omarchy-apple-dev.git`, then follow its upstream scripts:

- **Full mode (SwiftUI, Flutter, RN/Expo):** requires a user-supplied `Xcode.xip` matching the installed Swift toolchain (download manually from Apple Developer). Run `XCODE_XIP=/path/to/Xcode.xip "$OAD/install-toolchain.sh" --mode full`.
- **No-Xcode mode:** `"$OAD/install-toolchain.sh" --mode no-xcode` (smaller framework subset, no `Xcode.xip`).
- **Repair after system Swift upgrades:** `"$OAD/install-toolchain.sh" --repair` re-registers the cached SDK (`~/.cache/xtool/darwin-*.xtoolsdk`). If Swift bumped to a new minor version, ask the user for the matching `Xcode.xip`.
- **Flutter iOS AOT compiler** *(when `flutter` is installed; re-run after every Flutter SDK version bump)*:
  ```bash
  FLUTTER="$(command -v flutter)" "$OAD/flutter/setup.sh"
  ```
- **React Native / Expo host `plutil` shim** *(optional, only when building RN/Expo SwiftPM apps)*: put a small Python `plistlib` shim handling `-convert json -o -` and `-extract <key> raw` in a dedicated dir (e.g. `~/.local/share/ios-linux-shims/plutil`) so builds can prepend it alongside `"$OAD/flutter/shims"` without clobbering global `PATH`.
- **Mach-O lint scratch dir:** `mkdir -p ~/tmp`.
- **USB / tailnet dev device install (optional):** tell the user to run `xtool auth` interactively once (keep credentials out of dotfiles).

## 3. iOS simulator (`agent-sim` + `x86Sim`)

1. If `agent-sim` is already running, stop it first (`agent-sim down`) — never overwrite hook dylibs while a simulator is live.
2. Install or upgrade `agent-sim` using upstream's recommended method in `Developing-Gamer/agent-sim`:
   - Prefer upstream's official installer (`install.sh`) once the latest release includes the features you need.
   - If building from `main` (`cargo build --release`), **symlink** `target/release/agent-sim` into `~/.local/bin/agent-sim` (never copy the standalone binary — it resolves `scripts/` and `hooks/prebuilt/` relative to the executable).
3. **Desktop GPU acceleration (optional, recommended):** check `/usr/share/vulkan/icd.d/` for a hardware Vulkan ICD (Intel/AMD/NVIDIA) and configure `~/.local/share/x86sim/x86sim.env` (`VK_ICD_FILENAMES=<icd-json>` and `X86SIM_METAL=all`) so `x86Sim` uses the GPU instead of software `lavapipe`.
4. Run `agent-sim setup` (idempotent; provisions OS packages, `x86Sim`, Apple's iOS runtime, JIT cache, and default device `p`).

## 4. Verify (done when all requested parts pass)

- **Toolchain:** `swift --version`, `xtool`, `darwin.artifactbundle` + `toolset-swb.json` present, `~/omarchy-apple-dev/tools/macho-lint.py` present (and `flutter/setup.sh` verified if Flutter is used).
- **Simulator:** `agent-sim doctor` exits 0 (and `agent-sim status` succeeds).

Report what was installed/upgraded, what checks passed, and any interactive step left for the user (`Xcode.xip` download or `xtool auth`).
