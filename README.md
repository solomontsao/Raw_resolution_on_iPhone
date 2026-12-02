# RawLab_revised

RawLab 0.14.1 iOS with **only the LibRaw demosaic replaced by Alcedo DemosaicNet camera RGB**.
The native `sony2fuji` RAW pipeline remains active for white balance, camera matrix, tone, LUT,
geometry and export.

## Release

https://github.com/solomontsao/Raw_resolution_on_iPhone/releases/tag/rawlab-revised-v0.14.1

## Assets

- `RawLab_revised.ipa` — unsigned iOS IPA. Sign with Sideloadly and your own Apple ID.
- `RawLab_revised-source.tar.gz` — modified source, native C++ RGB override, `RawLabNeural`
  package, model resources and Xcode 16 compatibility patches.
- `RAWWLAB_REVISED.md` — architecture/build notes.
- `SHA256SUMS.txt` — checksums.

## Native integration

- `RAWRGBOverride` in `RAWProcessOptions`.
- `sony2fuji_session_set_rgb_override` C ABI.
- Neural camera RGB is written into LibRaw's post-`dcraw_process` image; active WB multipliers
  are applied by the native core. All later native RAW stages are unchanged.
- 61 MP full resolution uses the band-streamed **linear 16-bit** Alcedo camera-RGB path.
- Any neural failure falls back to the original LibRaw demosaic.

## Build and verification

- `sony2fuji` rebuilt from source under **Xcode 16.4** with LibRaw 0.22.2, Adobe DNG SDK 1.7.1,
  libtiff 4.7.1, OpenCV 4.12 and wavelib.
- Xcode 16 SDK compatibility patches for two new HDR constants.
- Lensfun/X3F/GPU disabled in this native build; they do not affect Alcedo demosaic or the native
  RAW colour/tone path.
- macOS neural camera-RGB test passed with a real Sony A7CR ARW.
- Installed and imported the ARW in an iPhone 16 simulator; CoreML loaded `DemosaicNetBayer`.
- **No physical-iPhone test** in the build environment. IPA is unsigned.

## SHA-256

```
37c8baf498e0ca867d415dd01da0db151a95c41bf061e759cd98fed9b48e9bdc  RawLab_revised.ipa
660564f5a7d89c76d4bff0877e4dd207a2b2b79c1ac1250e59b89ccaa87d3eed  RawLab_revised-source.tar.gz
```
