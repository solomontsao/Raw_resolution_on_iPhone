# RawLab_revised

RawLab 0.14.1 iOS build with **Alcedo DemosaicNet neural RAW decode**.

## Release

https://github.com/solomontsao/Raw_resolution_on_iPhone/releases/tag/rawlab-revised-v0.14.1

## Artifacts

- `RawLab_revised.ipa` — unsigned iOS IPA. Sign with Sideloadly using your own Apple ID.
- `RawLab_revised-source.tar.gz` — modified RawLab source, `RawLabNeural` package, model resources and Xcode 16 compatibility patches.
- `RAWWLAB_REVISED.md` — build/install notes.

## Build

- Base: RawLab 0.14.1 (official source + official unsigned IPA native framework).
- Neural: Alcedo DemosaicNet Bayer/X-Trans, bundled `.mlmodelc`.
- ARW/DNG: neural decode -> RawLab display pipeline -> export; unsupported inputs fall back to the original native decoder.
- Local build host: Xcode 16.4; RawLab 0.14.1 normally requires Xcode 27.1 SDK, so compatibility patches are included.
- Disabled Alibaba Cloud RUM SDK (unavailable locally); no analytics linked.

## Verification

- macOS neural decode test with a real Sony A7CR ARW passed (~12 s at 1200 px).
- RawLab_revised Release iOS build succeeded.
- **Not tested on a physical iPhone** in the build environment. Use at your own risk; install is unsigned and requires re-signing.

## SHA-256

```
5572d69e708f89096656edf40356fbeb710949937320927d010a5f7aab5b048a  RawLab_revised.ipa
72ed165242f1167d20852101dfab4956d1d84f019881bd73ae627e329238150c  RawLab_revised-source.tar.gz
```
