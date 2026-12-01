---
name: ios-on-linux
description: Compile and test iOS apps locally on Linux with omarchy-apple-dev and agent-sim. Use for Linux iOS builds, simulator testing, or dev installs.
---

# iOS on Linux

Compile iOS apps and run/drive iOS simulators on x86_64 Linux using [`omarchy-apple-dev`](https://github.com/joshuaswarren/omarchy-apple-dev) and [`agent-sim`](https://github.com/Developing-Gamer/agent-sim) (`x86Sim`).

Assume both tools and the Darwin Swift SDK are already installed. If a required tool or SDK is missing, stop and tell the user to run `/setup-ios-on-linux`.

## Scope guardrail

Strictly for **local development and testing on Linux**. Release builds, distribution signing, TestFlight, and App Store Connect uploads must run on macOS (e.g. macOS CI runners, Xcode Cloud, or EAS Build).

## Branches

1. **Compile Native Swift/SwiftUI or Flutter** (or sign/install to a USB test iPhone) → [build.md](build.md).
2. **Run or compile React Native / Expo** (Expo Go fast path or full SwiftPM arm64 `.ipa`) → [rn-expo.md](rn-expo.md).
3. **Boot, install, drive, or debug on the Linux iOS simulator** (`agent-sim`) → [simulator.md](simulator.md).

## End-to-end loop (build → test)

1. Build and lint an unsigned `.ipa` or simulator `.app` via [build.md](build.md) or [rn-expo.md](rn-expo.md).
2. Boot (if stopped), install, launch, and verify the flow + logs via [simulator.md](simulator.md).

## Done

Report what was built, the checks that ran (Mach-O lint, simulator flow, logs), and any remaining gaps. Shut down the simulator (`agent-sim down`) if you started it and the user didn't ask to keep it open.
