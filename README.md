# atlas-088-hisstools-granular

**Cloud window** · Scatter overlapping grains from a sample.

![Atlas 088 Cloud window CLAP editor with Tune, Drift, Width and Shape controls](docs/screenshot.png)

[More in Samplers and loops](https://github.com/offlineartisan/gedk-atlas#samplers-and-loops) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [AlexHarker/HISSTools_Granular](https://github.com/AlexHarker/HISSTools_Granular) (BSD-3-Clause) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Academic sample-based granular synth (stream & cloud modes)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-088-hisstools-granular/releases) page:

- **Linux (`x86_64`)**: `atlas-088-hisstools-granular-linux-x86_64.clap.tar.gz` — extract `atlas-088-hisstools-granular.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-088-hisstools-granular-macos-arm64.clap.tar.gz` — extract `atlas-088-hisstools-granular.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=88 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_088_hisstools_granular.so` to `atlas-088-hisstools-granular.clap`.
On macOS, package `target/release/libatlas_088_hisstools_granular.dylib` into `atlas-088-hisstools-granular.clap/Contents/MacOS/atlas-088-hisstools-granular`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
