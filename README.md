<h1 align="center">Soundiron Venus Symphonic Women S Choir - Vowel Morphing Choir Library for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-44cc11?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Soundiron Venus Symphonic Women S Choir - soprano choir samples, alto choir legato, vowel morphing, phrase playback</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Soundiron Venus Symphonic Women S Choir on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Windows 10/11 Download</h2>

<p align="center">
  <a href="https://carlroberts19.github.io/soundiron-venus-symphonic-women-s-choir/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Legato Vowel Morph panel that crossfades between all five vowel positions during live soprano and alto lines.
* Fixed an issue where phrase playback triggered the wrong syllable after a host tempo change above 140 BPM.
* Improved true stereo convolution loading, cutting initial library scan time by roughly a third on SSD installs.
* Removed the deprecated 32-bit VST2 wrapper, leaving VST3 and AAX as the supported plugin targets.
* Updated the Kontakt dependency to version 7.10.2 and rebuilt all NKC/NKI containers for the new engine.

## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 3.2.0 | 2026-06-18 | Legato Vowel Morph panel, faster convolution load, VST2 removed |
| 3.1.2 | 2026-03-04 | Phrase playback tempo sync fix, alto sustain loop cleanup |
| 3.1.0 | 2025-11-19 | New phrase sets, vowel scrub automation, mixer presets |
| 3.0.3 | 2025-08-27 | Convolution IR path fix, 64-bit Windows installer repair |
| 3.0.0 | 2025-05-13 | Rebuilt engine, true stereo convolution, new articulation maps |

## Core features

* Sampled soprano and alto sections recorded in section and solo divisi articulations.
* Vowel morphing legato with real-time crossfade across sustained vowel positions.
* True stereo convolution reverb with loadable hall and chamber impulse responses.
* Phrase playback with tempo-synced syllables and assignable key triggers.
* Sustains, staccatos, marcatos and swells mapped to consistent keyswitch lanes.
* Dual-layer articulation mixer for blending two articulations on one MIDI channel.
* Round-robin syllable and note variations to reduce repetition in extended passages.
* Standalone, VST3 and AAX plugin formats under one shared Windows sample path.

## Migration from previous versions

Version 3.2 drops the 32-bit VST2 wrapper and moves all engine state into the shared VST3 preset folder under ProgramData, so projects saved with the older VST2 DLL will open without their plugin instance and need a manual replace. Convolution impulse responses now load from a single library path, and any custom IR folder pointed at in 2.x is no longer read until it is re-added. Phrase sets keep their names, but the tempo-relative trigger map changed, so custom trigger assignments need re-checking.

Before upgrading, back up your current articulation presets by copying the Venus Symphonic Women S Choir preset folder to a separate drive. Run the 3.2 installer, let it rebuild the library database, then re-add your custom impulse response folder under Options > Convolution and re-save each affected preset. Open older projects in your DAW, swap any missing VST2 instance for the VST3 entry, and confirm keyswitch and phrase triggers against the new map.
​
## FAQ
​
### Can I load my own impulse responses into the convolution slot?

Yes. The convolution browser accepts WAV impulse responses of any length, and custom folders are re-added once from Options > Convolution after the 3.2 upgrade.

### Does vowel morphing work during phrase playback?

Vowel morphing applies to sustained and legato lines. Phrase playback uses its own pre-recorded vowel syllables, though the morph panel can still offset the blend on cue points you assign.

### Which keyswitch lane do the phrase sets use?
​
Phrase sets default to the upper keyswitch lane above the articulation range. You can remap each phrase trigger individually in the Phrase Mapping panel and save the result with the preset.

### Will my 2.x multis still sound identical after upgrading?

Articulation content is unchanged, but the rebuilt convolution and reworked sustain loops can alter the tail and loop point slightly. Audition saved multis and re-save them once you are satisfied with the balance.

## Notes

Soundiron and Venus Symphonic Women's Choir are trademarks of Soundiron LLC. Kontakt is a trademark of Native Instruments GmbH. Windows is a trademark of Microsoft Corporation. Plugin and library behavior described here applies to the official Windows release.

<!-- m:5d7a3533bb -->

