# React Native & Expo on Linux

Choose the fast path for JS/UI iteration, or the SwiftPM native path when you need an arm64 `.ipa` with native modules.

## Fast path: Expo Go in `agent-sim`

1. Install Expo Go's simulator `.tar.gz` once via `agent-sim install <Exponent.tar.gz>` (bundle ID `host.exp.Exponent`).
2. Start Metro bound to IPv4:
   ```bash
   npx expo start --lan
   ```
   Use `--lan`, not `--localhost` (on Linux, `--localhost` binds IPv6 `[::1]` only and fails from `x86Sim`).
3. Open in the simulator: `agent-sim open "exp://127.0.0.1:8081"`.

## Full native arm64 `.ipa` (RN 0.88+ / Expo SDK 58+)

Set `OAD="${OMARCHY_APPLE_DEV_DIR:-$HOME/omarchy-apple-dev}"` and `DARWIN_SDK="$HOME/.config/swiftpm/swift-sdks/darwin.artifactbundle"`.

### 1. Host shims on `PATH`

- Prepend `"$OAD/flutter/shims"` (maps `otool` → `llvm-otool`, `install_name_tool`, `lipo`, `strip`).
- Provide a `plutil` shim (supporting `-convert json -o - <file>` and `-extract <key> raw <file>` via Python `plistlib`) in a build-scoped `PATH` dir (keep it off global `PATH` if unwanted).

### 2. SwiftPM mode (never CocoaPods) & upstream Linux patches

Run React Native / Expo SwiftPM autolinking and scaffolding (`react-native spm ...` / Expo's SPM plugin). Before patching `node_modules`, check whether the installed package version already includes these upstream fixes:

- **`expo-modules-autolinking`** (`expo/expo#54506`): remove any `process.platform !== 'darwin'` guard blocking `@ExpoModule` scanning in `apple.js`.
- **`expo`** (`expo/expo#54507`): resolve `ExpoModulesMacros` via `getScannerBinaryPath()` in `scripts/spm/plugin.js` and pass `-Xfrontend -load-plugin-executable -Xfrontend <linux-binary>#ExpoModulesMacros` to `swift build` instead of building `swift-syntax` from source.
- **`expo-modules-jsi`** (`expo/expo#50742`): if `CppError.message` fails access checks, change it to `internal`; stage React/Hermes/Folly public headers, cross-compile `ExpoModulesJSI` with `-I/usr/lib/swift/usr/include`, and package `libExpoModulesJSI.dylib` as `ExpoModulesJSI.framework` (`llvm-install-name-tool -id @rpath/ExpoModulesJSI.framework/ExpoModulesJSI` + `macho-align.py` + `Info.plist`).
- **`react-native-reanimated` & `react-native-worklets`** (`software-mansion/react-native-reanimated#11541`): guard `import CoreFoundation` with `#if canImport(CoreFoundation)` in `Package.swift`.
- **`react-native spm scaffold`** (`react/react-native#60283`): for C/ObjC libs with `<TargetName>.h` beside subdirectories (`RNGestureHandler`, `RNCMaskedView`), point `publicHeadersPath` at a clean `include/<TargetName>/` directory.
- **Libraries predating SwiftPM manifests** (e.g. `@expo/ui`, `RNScreens`, `RNSVG`): fix missing `Package.swift` dependencies; for `.metal` shaders (`RNSVG`), exclude `.metal` sources on Linux and copy precompiled `*.iphoneos.metallib` files into the resource bundle.

### 3. Build the arm64 executable

Wrap `AppDelegate.swift`, `SceneDelegate.swift`, and generated `ExpoModulesProvider.swift` in an executable SwiftPM package depending on `ReactNative`, `Autolinked`, and `React-GeneratedCode`, linking Release arm64 `.framework` slices (including `ExpoModulesJSI.framework`) with `-ObjC -lc++ -rpath @executable_path/Frameworks`. Compile using the `swift build --build-system swiftbuild ...` command in [build.md](build.md).

### 4. Assemble `Payload/<App>.app` & verify

1. JS bundle: `npx expo export:embed` (or Metro) + Linux `hermesc` → `main.jsbundle`.
2. Expo config: `npx expo config --json --type public` → `EXConstants.bundle/app.config`.
3. Resources: `actool` (`Images.xcassets` → `Assets.car`), `ibtool` (`SplashScreen.storyboard` → `SplashScreen.storyboardc`), Python `plistlib` for `Info.plist`.
4. Copy Release arm64 `.framework` slices and plugin resource bundles into `Payload/<App>.app/Frameworks/`.
5. Post-process and lint: `llvm-strip -x`, `macho-align.py`, `weaklink.py` (for weak frameworks newer than the deployment target), zip `Payload/` into `<App>.ipa`, then run `llvm-otool -L` and `macho-lint.py`.
