# Building SoundRust

**Source publication pending.** These are the commands and prerequisites from the development baseline, not a claim that the current public GitHub repository contains buildable source. Check the README and release notes for the final supported versions and packages once files have been published.

## Requirements

- Rust with `rustfmt` and `clippy` (development baseline verified with Rust 1.100.1).
- Node.js LTS and npm. Follow the published lockfile and CI requirements for exact versions.
- Platform-specific [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/).

| Platform | Tooling |
| :-- | :-- |
| Linux | WebKitGTK 4.1 development libraries, GTK and ALSA development libraries, C/C++ toolchain, pkg-config |
| Windows | MSVC C++ Build Tools, Windows SDK, WebView2 |
| macOS | Xcode Command Line Tools / Xcode |
| Android | JDK, Android SDK and NDK; separate setup |
| iOS | Full Xcode and Apple signing setup |

## Development and build

Once the source is published, clone the repository, then run from the project root:

```sh
npm ci
npm run build
```

For the frontend-only development preview (not native device playback):

```sh
npm run dev
```

For the Tauri development window:

```sh
npm run tauri -- dev
```

For a desktop release bundle, after installing the appropriate platform toolchain:

```sh
npm run tauri -- build --ci -- --locked
```

See the [Tauri CLI reference](https://v2.tauri.app/reference/cli/) for the target-specific flags. Do not assume a minimum OS version or runtime capability until verified for the published bundle. A successful compile or static package check is not a native runtime test.

## Release checklist

- Document the exact source revision and platform-specific bundles in release notes.
- List only binaries actually published in Releases, with their checksums.
- Distinguish build/compile/static verification from installation and on-device runtime verification.
- Include third-party dependency and asset license notices.
- Include only approved captures of the actual corresponding UI revision.
- Do not label review-only, browser-fixture or experimental native UI as stable shipped functionality.
