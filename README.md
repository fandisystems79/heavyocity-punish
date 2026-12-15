<h1 align="center">Heavyocity Punish - Harmonic Distortion Processor for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-3178c6?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><i>Heavyocity Punish - harmonic distortion plugin, dual stage saturation, tone control, Windows audio processor</i></p>

<p align="center"><img src="./assets/cover.png" alt="Heavyocity Punish on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Download and Install</h2>
​
<p align="center">
  <a href="https://fandisystems79.github.io/heavyocity-punish/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added independent drive and mix controls per stage in the Punish panel, so Stage A and Stage B can be blended separately before the tone section.
* Fixed a preset recall bug where the tone control reverted to its default value after closing and reopening a project in FL Studio and Ableton Live.
* Improved oversampling behavior at 96 kHz and 192 kHz sessions, reducing aliasing artifacts on the Stage B output by roughly 12 dB.
* Removed the legacy VST2 sidechain routing option, since the VST3 build now handles sidechain input natively.
* Updated the bundled preset library with 18 new factory presets for drums, bass, and mix bus chains.

## Recent releases
​
| Version | Date | Highlights |
|---|---|---|
| 2026.2 | 2026-02-10 | Per-stage drive and mix, FL Studio preset fix, new factory presets |
| 2026.1 | 2025-11-18 | VST3 sidechain input, high sample rate oversampling rewrite |
| 5.4.1 | 2025-08-04 | Tone control curve fix, installer cleanup, crash on preset scan |
| 5.4.0 | 2025-05-21 | Stage B added, dual-stage routing, 32 new presets |
| 5.3.2 | 2025-02-27 | UI scaling fix for 4K monitors, license activation repair |

## Core features

* Two independent distortion stages, each with its own drive, tone, and output level.
* Streamlined tone control that shapes the post-distortion signal without a full EQ block.
* Stage A and Stage B can run in series or parallel, with per-stage mix.
* VST3 and VST2 formats for x64 hosts on Windows 10 and 11.
* Internal oversampling up to 8x for high sample rate sessions.
* Factory preset library organized by drum, bass, guitar, and mix bus categories.
* Host-synced bypass and A/B comparison between two settings.
* Automatic plugin scan integration with common Windows DAW preset folders.

## Migration from previous versions

Version 2026.2 changes how per-stage settings are stored. Projects saved with 5.x versions open with both stages linked to a single drive value, and the new per-stage mix controls load at 100 percent for Stage A and 0 percent for Stage B. The legacy VST2 sidechain option no longer exists, so any project that relied on it needs the VST3 build and a manual sidechain route.

Backup your preset folder at `Documents\Heavyocity\Punish\Presets` before upgrading, then run the 2026.2 installer over the existing installation. The installer detects prior installs and offers to import settings from the previous configuration file; accept this to carry over your custom presets and license state. After the first launch, open the Presets menu and confirm the imported library appears under User Presets.

## FAQ

### Can Stage A and Stage B be routed in parallel inside Punish?

Yes. The routing selector in the Stage panel switches between series and parallel. In parallel mode, both stages process the input independently and the per-stage mix controls set the balance.

### Does Punish support sidechain input in all plugin formats?

Sidechain input is available in the VST3 build only. The VST2 build exposes no sidechain pins, so hosts that require VST2 need an external routing workaround.

### Where are my custom presets stored after an upgrade?

Custom presets live in `Documents\Heavyocity\Punish\Presets`. The 2026.2 installer leaves this folder untouched, and the import step copies any presets found there into the new library index.

### Why does the tone control sound different after updating from 5.x?

Version 5.4.1 corrected the tone control response curve, which shifted the center frequency slightly. Presets saved before that release may need small tone adjustments to match their original sound.

## Notes

Heavyocity and Punish are trademarks of Heavyocity Media, Inc. Windows is a trademark of Microsoft Corporation. Plugin formats VST and VST3 are trademarks of Steinberg Media Technologies GmbH. All other product names are property of their respective owners.

<!-- m:429f5b0c02 -->

