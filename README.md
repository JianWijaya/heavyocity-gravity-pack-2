<h1 align="center">Heavyocity Gravity Pack 2 - Cinematic Pad and Texture Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Heavyocity Gravity Pack 2 - cinematic sound library, evolving pads, trailer textures, Kontakt instruments, film scoring tools</i></p>

<p align="center"><img src="./assets/cover.png" alt="Heavyocity Gravity Pack 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://jianwijaya.github.io/heavyocity-gravity-pack-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added 24 new evolving pad snapshots to the Atmos layer browser, including three bowed-metal drones.
* Fixed a crackle artifact that appeared when switching pulse rates during playback in the Gravity engine.
* Improved sample streaming so that 14 GB libraries load roughly 30 percent faster on secondary drives.
* Removed the legacy 32-bit VST2 wrapper from the installer, leaving VST3 and AAX as the supported plugin formats.
* Updated the bundled Gravity engine to build 2.6.4, which resolves a stuck-note issue after MIDI panic.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2.6.4 | 2026-02-18 | New pad snapshots, faster streaming, MIDI panic fix |
| 2.6.0 | 2025-11-04 | Pulse rate sync, redesigned layer browser, VST3-only installer |
| 2.5.2 | 2025-08-21 | Texture morph fix, reduced memory footprint, AAX stability |
| 2.5.0 | 2025-05-13 | 18 new trailer pulses, snapshot import, UI scaling |
| 2.4.3 | 2025-02-27 | Loop point correction, installer rollback repair, license check fix |

## Core features

* Layers evolving pads, pulses, and textures inside a single Kontakt instrument.
* Ships with the Gravity engine for blending up to four sound sources per patch.
* Includes tempo-synced pulse articulations that follow host project tempo.
* Provides macro controls for motion, tone, and space mapped to a single page.
* Supports snapshot saving and recall for user-defined layer combinations.
* Runs as VST3 and AAX plugins inside Kontakt 7 or later on Windows.
* Stores all library content in a user-selectable location outside the plugin folder.

## Migration from previous versions

Version 2.6 drops the 32-bit VST2 wrapper and moves snapshot storage from the old Documents folder to `C:\Users\<name>\AppData\Roaming\Heavyocity\Gravity2\Snapshots`. Existing projects that reference the VST2 plugin will need their instrument tracks re-pointed to the VST3 build. The Gravity engine also no longer reads the 2.4 snapshot file format directly.

Before upgrading, copy your `Gravity2\Snapshots` folder to a backup location, then run the 2.6 installer and use the Import Snapshots command in the Gravity layer browser to convert and load the old files. After import, reopen each project in your DAW and swap the VST2 instance for the VST3 instance.

## FAQ

### Can Gravity Pack 2 patches be layered with Heavyocity Damage 2 inside one Kontakt instance?

Yes. Load both libraries into the same Kontakt multi and route them to separate outputs, then save the multi as an .nkm file for reuse.

### Does the Gravity engine render pulses offline for bounce or stem export?

Pulses follow host tempo, so offline bounce in your DAW captures them correctly. Freeze or render the track to audio if you need a fixed stem.

### Where are user snapshots stored after the 2.6 update?
​
They live under `C:\Users\<name>\AppData\Roaming\Heavyocity\Gravity2\Snapshots`. The Import Snapshots command in the layer browser converts files from the 2.4 location.

### Can I move the sample content to a different drive without reinstalling?
​
Yes. Use the Library Manager inside Kontakt to relocate the content folder, then re-scan so the Gravity engine finds the new path.

## Notes

Kontakt is a trademark of Native Instruments GmbH. Heavyocity and Gravity Pack 2 are trademarks of Heavyocity Media. Windows is a trademark of Microsoft Corporation. All other product names belong to their respective owners.

<!-- m:6b380c0d87 -->

