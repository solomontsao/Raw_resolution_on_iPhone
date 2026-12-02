# RawLab_revised — Alcedo neural RAW decode build

## What this is

A modified **RawLab 0.14.1** iOS app whose RAW decode path uses the Alcedo DemosaicNet
neural engine previously ported into LightStudio. The app is packaged as
**RawLab_revised**.

- Base: RawLab 0.14.1 source and the official `sony2fuji.xcframework` extracted from the
  matching unsigned iOS release.
- Added Swift package target `RawLabNeural` (Alcedo DemosaicNet Bayer/X-Trans runtime,
  Sony ARW and DNG loaders, camera colour pipeline).
- Bundled models: `DemosaicNetBayer.mlmodelc`, `DemosaicNetXTrans.mlmodelc`.
- `Sony2FujiProcessor.processRaw` branches for ARW/DNG:
  1. Alcedo neural decode → display sRGB bitmap;
  2. feed the bitmap back through RawLab's native display pipeline so exposure,
     tone, curve, LUT and export controls still work;
  3. if NeuralRaw is unsupported/fails, fall back to RawLab's original native decoder.
- No RUM analytics SDK is linked in this build (the local build does not have the
  Alibaba Cloud RUM SDK); this keeps the app buildable and avoids network analytics.

## Compatibility patches needed for Xcode 16.4

RawLab 0.14.1 requires Xcode 27.1 SDK. This build used Xcode 16.4, so the source was
patched only where the older toolchain rejected it:

- `ExportMetadata.swift` optional color space / bitmap info typing.
- `Adjustments.swift` split a large array expression for the Swift type checker.
- `IOSAdjustmentScopeEditor.swift` split the complex SwiftUI body into subviews.
- `Package.swift` added the `RawLabNeural` product/target.
- Project file: RawLabNeural product dependency, product renamed to RawLab_revised,
  bundle id changed, RUM link phase disabled, SDK 27.1 check relaxed.
- `Sony2FujiProcessor.swift`: neural bridge and fallback branch.

These are local compatibility patches, not upstream changes.

## Build verification

- `swift test --filter RawLabNeuralTests` on macOS: user A7CR ARW decoded through
  Alcedo DemosaicNet at 1200 px in ~12 s; test passed.
- `xcodebuild ... -configuration Release` for iOS: **BUILD SUCCEEDED**.
- App bundle: `RawLab_revised.app`, executable arm64, iOS 18 minimum.
- Not verified on a physical iPhone in this session (the iPhone is not visible to this Mac).

## Install

`build/RawLab_revised.ipa` is **unsigned**. Sign it with Sideloadly using your own Apple
Account, exactly like the official RawLab unsigned IPA. The bundle identifier is
`com.example.RawLab_revised`; change it in Xcode or in the signing tool if your account
requires a unique identifier.

The experimental 10-bit 4:2:2 HEIF path from LightStudio is unrelated to this app.
