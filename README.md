<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/padflare/lockup-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/padflare/lockup-light.svg">
    <img alt="Padflare · Signal Split" src="docs/padflare/lockup-dark.svg" width="440">
  </picture>
</p>

<h1 align="center">Padflare</h1>
<p align="center"><strong>Your sounds, one tap away.</strong></p>
<p align="center">A local-first soundboard and audio-routing project by Amiport Labs.</p>

<p align="center">
  <strong>English</strong> · <a href="README.ru.md">Русский</a> ·
  <a href="https://github.com/Amiport-Labs/SoundRust/releases">Releases</a> ·
  <a href="https://github.com/Amiport-Labs/SoundRust/issues">Feedback</a> ·
  <a href="LICENSE">MIT</a>
</p>

> **Design preview · in development.** Padflare is the working name for the SoundRust redesign, pending final name clearance. These images show an interactive browser prototype with silent fixtures. They are not screenshots of a released native application. The new buildable source and installers are not yet published.

## The studio library

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/padflare/studio-1280x800-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/padflare/studio-1280x800-light.png">
    <img alt="Actual browser prototype, 1280 × 800: sound library, category cards, search and separate Play and Stop controls" src="docs/padflare/studio-1280x800-dark.png" width="100%">
  </picture>
  <br><sub>Actual Chromium capture; silent metadata fixtures and local browser preview. Native audio and virtual-mic routing are not available in this prototype.</sub>
</p>

<details>
<summary>Compact layout · 390 × 844</summary>
<p align="center"><img alt="Actual compact browser prototype with two-column sound cards and a persistent transport" src="docs/padflare/studio-390x844-dark.png" width="280"></p>
</details>

## What we're building

Padflare puts the sounds you use most within easy reach, whether you're in a voice chat, playing a game or working on an audio project.

| | Interactive browser review | Native development goal |
| :-- | :-- | :-- |
| **Library** | Search and filter 1,000 silent metadata fixtures; switch grid/list; favorites, collections and recent. | Organize your own local audio files. |
| **Playback** | Separate clip selection and simulated transport; inspect details without starting preview. | Responsive Play, Pause, Stop, seek and volume on real audio devices. |
| **Workspace** | Responsive layout, original illustrative clip art, dark/light and motion settings. | A lightweight, accessible interface for desktop and mobile. |
| **Routing** | Local-file import uses browser media elements; the decoder-error path was tested. | Choose a supported output and explore virtual-microphone routing where possible. |

The browser review exercises interface behavior; it does not establish audible playback, physical device support, OS accessibility or native performance. The sample artwork is illustrative, not measured waveforms or audio recordings.

## Audio routing & platforms

Speaker/headphone playback is different from exposing a virtual microphone to another application. Virtual routing needs a compatible audio device or supported platform mechanism. Its availability is not universal.

| Platform | Target | Virtual mic for other applications |
| :-- | :-- | :-- |
| Linux | Native desktop (planned) | PipeWire-based routing is a candidate; validation pending. |
| Windows | Native desktop (planned) | Compatible virtual audio device required; validation pending. |
| macOS | Native desktop (planned) | Compatible virtual audio device required; validation pending. |
| Android | Native mobile (planned) | OS- and app-dependent; not promised. |
| iOS | Native mobile (planned) | OS- and app-dependent; not promised. |

All are development targets. There are no verified installers for the redesigned prototype. Real playback, permissions and cross-app routing will be verified separately on each supported platform.

## Releases & development

Follow [Releases](https://github.com/Amiport-Labs/SoundRust/releases) for verified builds and platform notes when available. The audio/core layer is kept separate from the interface; audio backends (including CPAL and miniaudio) and the UI stack are still being evaluated.

[Earlier build baseline](docs/BUILD.md) documents a previous prototype, not installation instructions for this redesign. New commands will be published with the corresponding source.

## Project credits

- [@byteKayze](https://github.com/byteKayze): product direction, requirements, UX and design review; documentation and branding.
- [@Begunok](https://github.com/Begunok): initial repository scaffold.

## Contributing

Ideas and reproducible bug reports are welcome through [GitHub Issues](https://github.com/Amiport-Labs/SoundRust/issues). Include the OS, build version (if available) and steps to reproduce. Do not include private audio, credentials or other sensitive data.

[MIT License](LICENSE) · Amiport Labs. Third-party dependencies and assets retain their respective licenses. [Signal Split icon](docs/padflare/app-icon.svg) · [Space Grotesk wordmark font notice (OFL)](docs/padflare/OFL-SpaceGrotesk.txt)
