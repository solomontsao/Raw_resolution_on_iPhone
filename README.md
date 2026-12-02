# RawLab_revised

RawLab 0.14.1 iOS with **only the LibRaw demosaic replaced by Alcedo DemosaicNet camera RGB**.
The native `sony2fuji` RAW pipeline remains active for white balance, camera matrix, tone, LUT,
geometry, **Lensfun lens correction** and export.

## Release

https://github.com/solomontsao/Raw_resolution_on_iPhone/releases/tag/rawlab-revised-v0.14.1

## Assets

- `RawLab_revised.ipa` — unsigned iOS IPA. Sign with Sideloadly and your own Apple ID.
- `RawLab_revised-source.tar.gz` — source, native C++ RGB override, `RawLabNeural` package,
  models, Lensfun build integration and Xcode 16 compatibility patches.
- `RAWWLAB_REVISED.md` — architecture/build/verification notes.
- `SHA256SUMS.txt` — checksums.

## Native integration

- `RAWRGBOverride` in `RAWProcessOptions`.
- `sony2fuji_session_set_rgb_override` C ABI.
- Neural camera RGB is written into LibRaw's post-`dcraw_process` image; active WB multipliers are
  applied by the native core. All later native RAW stages are unchanged.
- 61 MP full resolution uses the band-streamed **linear 16-bit** Alcedo camera-RGB path.
- Any neural failure falls back to the original LibRaw demosaic.

## Lensfun / X-Trans

- Native build now enables **Lensfun 0.3.4 + GLib + pcre2**; Lensfun XML is bundled inside
  `sony2fuji.framework` and the lens correction stage runs.
- Fujifilm X-Trans RAF opens on the physical iPhone 17 (verified with `DSCF9376.RAF`).
- X3F (Sigma) and GPU acceleration remain disabled; Fujifilm X-Trans uses LibRaw and is not
  affected.

## Build / verification

- `sony2fuji` rebuilt under **Xcode 16.4** with LibRaw 0.22.2, Adobe DNG SDK 1.7.1, libtiff 4.7.1,
  OpenCV 4.12, wavelib and Lensfun 0.3.4.
- macOS neural camera-RGB test passed with a real Sony A7CR ARW.
- Installed and launched on iPhone 17; Sony A7CR ARW and Fujifilm X-Trans RAF both display.
- IPA is unsigned; no physical export test was performed in this build environment.

## SHA-256

```
711bc5f8c417f12d8128f1d0de09c01909e5d318d57127f091226fd88b697ade  RawLab_revised.ipa
fad80ee19aead4ad46372647a3ead669367452c113a94272b0316e5a94bb6801  RawLab_revised-source.tar.gz
```
