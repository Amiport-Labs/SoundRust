<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/hero-light.png">
    <img alt="SoundRust — a cross-platform soundboard built in Rust" src="assets/brand/hero-dark.png" width="100%">
  </picture>
</p>

<p align="center">
  <strong>SoundRust</strong> · Open-source soundboard and audio playback application<br>
  Built in Rust by Amiport Labs.
</p>

<p align="center">
  <a href="https://github.com/Amiport-Labs/SoundRust/releases">Releases</a> ·
  <a href="#project">Project</a> ·
  <a href="#platforms">Platforms</a> ·
  <a href="https://github.com/Amiport-Labs/SoundRust/issues">Issues</a> ·
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-171717?style=flat-square">
  <img alt="Core: Rust" src="https://img.shields.io/badge/core-Rust-171717?style=flat-square">
</p>

> **Development in progress.** SoundRust is not yet a public stable release. The source and installers will be published when they are ready. Check **Releases** for verified downloads.

## Project

SoundRust is designed for quick access to short audio clips: organize a local sound library, find the right sound, play it, and stop it without losing your workflow.

| Explore | What SoundRust is being built for |
| :-- | :-- |
| **Library** | Import, organize, search and select local clips. |
| **Playback** | Convenient Play, Pause and immediate Stop controls. |
| **Workspace** | Clear categories, waveform and clip details. |
| **Appearance** | Classic, Material 3 Expressive and Liquid Glass interfaces, with light/dark/system appearance planned. |

These are project goals; feature availability is determined by the published release notes.

## Platforms

| Platform | Public release status |
| :-- | :-- |
| Linux | Targeted · no published installer |
| Windows | Targeted · no published installer |
| macOS | Targeted · no published installer |
| Android | Targeted · no published APK |
| iOS | Planned · no published app |

## Architecture

SoundRust uses a Rust workspace and a Tauri 2 application shell with a TypeScript/Vite interface. The system WebView renders the interface; it does not bundle Electron. All themes share the same playback state.

| Layer | Responsibility |
| :-- | :-- |
| `crates/core` | Local catalog, settings and application state |
| `crates/audio` | Audio decoding, waveform data and device playback |
| Tauri | Platform integration, Rust IPC and permissions |
| TypeScript / Vite | Responsive interaction and presentation |

## Preview

New interface screenshots and short product demonstrations will be added after design approval and verification on the corresponding build. The current brand animation is not a product demonstration.

<p align="center"><a href="assets/brand/brand-motion.gif"><img alt="SoundRust brand mark (static poster; link opens the animated logo)" src="assets/brand/brand-motion-still.png" width="480"></a></p>

## Development

The public repository currently contains the project metadata. Build instructions will accompany the published source; do not install unverified binaries from unofficial mirrors.

See [build prerequisites and commands](docs/BUILD.md) for the development baseline once source is published.

## Project credits

- [@byteKayze](https://github.com/byteKayze) — product direction, requirements, UX and design review.

## Contributing

Report issues, share feedback or suggest improvements through [GitHub Issues](https://github.com/Amiport-Labs/SoundRust/issues). Please include your operating system, the version if applicable, and steps to reproduce the issue; avoid including personal data or secrets.

## License

SoundRust is released under the [MIT License](LICENSE). Third-party dependencies and assets retain their respective licenses.
