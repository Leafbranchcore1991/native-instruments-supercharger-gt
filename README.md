<h1 align="center">Native Instruments Supercharger Gt - Harmonic Distortion Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0891b2?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Native Instruments Supercharger Gt - guitar distortion plugin, bass saturation, harmonic distortion VST, tone and mix controls</i></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Supercharger Gt on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Quick Setup for Windows</h2>

<p align="center">
  <a href="https://leafbranchcore1991.github.io/native-instruments-supercharger-gt/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a mid-band harmonic emphasis control to the tone section for guitar tracks, adjustable from 200 Hz to 2 kHz.
* Fixed an issue where the output could clip when the mix knob was set above 85 percent on high-gain presets.
* Improved oversampling performance by roughly 20 percent in 4x mode, reducing CPU load on dense bass sessions.
* Removed the legacy mono-sidechain routing option from the Input panel; stereo input is now always processed as two linked channels.
* Updated the internal saturation model to eliminate a small DC offset introduced at extreme drive settings.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2.4.0 | 2026-02-18 | Mid-band emphasis control, DC offset fix, faster oversampling |
| 2.3.2 | 2025-11-04 | Mix knob clipping fix, CPU profiling patches, UI scaling correction |
| 2.3.0 | 2025-07-22 | Stereo input default, new preset bank, tone range extended |
| 2.2.1 | 2025-03-09 | Bass mode tuning, preset browser fix, ini path correction |
| 2.2.0 | 2024-12-15 | Dynamic saturation stage, input trim knob, 96 kHz support |

## Core features

* Harmonic distortion and dynamic saturation stage tuned for guitar and bass DI tracks.
* Drive, tone, and mix controls with independent behavior per channel.
* Preset browser filtered by instrument type, including a dedicated bass bank.
* Switchable oversampling at 2x and 4x with automatic latency reporting to the host.
* Input trim and output level controls for gain staging before and after saturation.
* Support for VST3 in 32-bit and 64-bit hosts, plus AAX on Windows 10 and 11.
* Automatic session parameter recall through the host project file, no external state files.

## Migration from previous versions

Version 2.4 moves to the new stereo-linked input model, so any project saved on 2.2 or earlier that used the mono-sidechain option will load with that option disabled and the mix value reset to 100 percent. Preset files from 2.3 and up load without changes; presets exported from 2.2 or earlier are converted on first load and cannot be written back in the old format. The settings location moved from the shared Native Instruments folder to a versioned subfolder under Documents, which means the old configuration file is no longer read automatically.

To upgrade, close the host application, back up the contents of `Documents\Native Instruments\Supercharger Gt` to a separate drive, then run the 2.4 installer. After the first launch, open the preset browser, choose Import Presets, and point it at the backup folder to bring forward any 2.2-era presets. Panic-check one existing project at 4x oversampling before committing to the version switch.
​
## FAQ

### Does Supercharger Gt add latency in 4x oversampling mode?

Yes, 4x mode introduces a small processing delay that the plugin reports to the host, so plug-in delay compensation keeps tracks aligned. At 1x the reported latency is zero samples.

### Can I run the bass preset bank on a guitar track?

You can load any preset on any track. Bass presets use a lower drive curve and a tone center around 80 Hz, so they will sound darker and less saturated on guitar unless you raise the tone knob.

### Where does Supercharger Gt store its configuration on Windows?

The settings file lives in the versioned subfolder under `Documents\Native Instruments\Supercharger Gt`. Per-project state, including drive and mix values, is stored inside the host session file rather than on disk.

### Why does the mix knob reset after loading an older session?

Sessions saved before 2.4 with the mono-sidechain option enabled load with mix at 100 percent because the underlying input stage changed. Set the mix value once and re-save the session.

## Notes

Native Instruments, Supercharger Gt, and related marks are trademarks of Native Instruments GmbH. This page provides release information for Windows 10 and 11 builds only. Plugin behavior can differ between host applications and audio interface drivers.

<!-- m:c48389cc4e -->

