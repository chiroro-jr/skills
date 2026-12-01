# Building iOS apps on Linux (`omarchy-apple-dev`)

Set `OAD="${OMARCHY_APPLE_DEV_DIR:-$HOME/omarchy-apple-dev}"` and `DARWIN_SDK="$HOME/.config/swiftpm/swift-sdks/darwin.artifactbundle"`.

## Shared toolchain & verification

- **Standard SwiftPM cross-compile:**
  ```bash
  swift build --configuration release --build-system swiftbuild \
    --triple arm64-apple-ios16.4 \
    --toolset "$DARWIN_SDK/toolset-swb.json"
  ```
- **Packaging & Mach-O tools:**
  - Storyboards: `python3 "$OAD/tools/ibtool"`
  - Asset catalogs: `"$OAD/tools/darwin-tools/.build/release/actool"`
  - Alignment & weak-linking: `"$OAD/flutter/tools/macho-align.py"`, `"$OAD/flutter/tools/weaklink.py"`
- **Verify every `.ipa` before installing:**
  - `llvm-otool -L <binary>` — confirm zero unresolved `@rpath/` dependencies.
  - `mkdir -p ~/tmp && python3 "$OAD/tools/macho-lint.py" <app.ipa>` (`~/tmp` must exist).
- **Dev signing & USB/tailnet install (real test iPhone, dev only):**
  - `"$OAD/tools/provision-dev.py"`, `"$OAD/tools/sign-dev.sh"`, `"$OAD/device-run.sh"`.
  - For simulator testing via `agent-sim`, skip signing and pass the unsigned `.ipa` straight to `agent-sim install`.

## Native Swift / SwiftUI

- From an `xtool` project: `xtool dev` or `"$OAD/device-run.sh"`.
- For a minimal simulator `.app` without `xtool`, cross-compile with `swiftc` + `ld64.lld` against `$DARWIN_SDK/Developer/Platforms/iPhoneSimulator.platform/Developer/SDKs/iPhoneSimulator*.sdk` into `<App>.app`, then `agent-sim install <App>.app`.

## Flutter

1. Build the unsigned `.ipa`:
   ```bash
   FLAVOR=<flavor> "$OAD/flutter/build.sh" /path/to/flutter_app
   ```
   Omit `FLAVOR=` for unflavored apps. If `build.sh` fails on a missing Linux `gen_snapshot` (common after upgrading Flutter), stop and tell the user to re-run `/setup-ios-on-linux` (Flutter step).
2. Run `macho-lint.py`, then install into the simulator (`agent-sim install <app.ipa>`) or sign for a dev device (`provision-dev.py` + `sign-dev.sh`).

## Known Linux build limits

- **CocoaPods-only dependencies** with no `Package.swift` that mix Swift + ObjC++ in one target (split into SwiftPM targets or use prebuilt `.xcframework`s).
- **Custom `.metal` shaders** without precompiled `.metallib` artifacts (no Linux `metal` compiler).
- **Custom VM forks** whose runtime expects a non-upstream AOT snapshot hash.
