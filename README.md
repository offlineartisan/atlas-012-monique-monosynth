# atlas-012-monique-monosynth

Monique monophonic morphing synthesizer

## Background

Built from [surge-synthesizer/monique-monosynth](https://github.com/surge-synthesizer/monique-monosynth) (MIT / GPL-3.0 (dual)) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-012-monique-monosynth/releases) page:

- **Linux (`x86_64`)**: `atlas-012-monique-monosynth-linux-x86_64.clap.tar.gz` — extract `atlas-012-monique-monosynth.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-012-monique-monosynth-macos-arm64.clap.tar.gz` — extract `atlas-012-monique-monosynth.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=12 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_012_monique_monosynth.so` to `atlas-012-monique-monosynth.clap`.
On macOS, package `target/release/libatlas_012_monique_monosynth.dylib` into `atlas-012-monique-monosynth.clap/Contents/MacOS/atlas-012-monique-monosynth`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
