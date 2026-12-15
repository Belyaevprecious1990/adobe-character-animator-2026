<h1 align="center">Adobe Character Animator 2026 - Real-Time 2D Puppet Animation Software for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ff8c00?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Adobe Character Animator 2026 - webcam motion capture, live puppet animation, voice lip sync, 2D character rigging</i></p>

<p align="center"><img src="./assets/cover.png" alt="Adobe Character Animator 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Quick Setup for Windows</h2>

<p align="center">
  <a href="https://belyaevprecious1990.github.io/adobe-character-animator-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Replay buffer length slider in Preferences > Timeline that lets you extend the rolling capture window from 60 seconds to 10 minutes on projects with heavy physics.
* Fixed a crash when applying a Physics behavior to a puppet layer that also carried a Lip Sync behavior and a Mesh Sculpt deformation.
* Improved Scene panel load time by roughly 40 percent for projects containing more than 30 separate scenes with linked puppet instances.
* Removed the legacy Trigger behavior panel from the Behaviors menu; existing triggers are converted automatically to the new Trigger Map asset on open.
* Updated the bundled Media Encoder export presets to support H.264 hardware encoding on Intel Arc and AMD Radeon GPUs under Windows 11.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.1 | 2026-02-04 | Replay buffer slider, physics crash fix, faster scene loading |
| 2026.2.0 | 2026-01-13 | Trigger Map asset, Mesh Sculpt fixes, GPU export presets |
| 2026.1.2 | 2025-11-19 | Lip Sync accuracy tuning, webcam driver fallback, memory use reduced |
| 2026.1.1 | 2025-10-28 | Timeline scrubbing fix, audio device selection, arm IK stability |
| 2026.1.0 | 2025-10-07 | Initial 2026 release, new Scene panel, project format v24 |
​
## Core features
​
* Real-time facial tracking driven by a standard webcam, with head turn, eyebrow, eye gaze, and blink detection mapped to puppet layers.
* Voice driven lip sync using the built-in speech analysis engine, with per-viseme tuning in the Lip Sync behavior.
* Physics behaviors for dangling hair, tails, and accessories, including gravity, stiffness, and wind controls.
* Trigger and pose mapping for keyboard, mouse, and MIDI input.
* Scene panel for switching between shots and puppet setups during a live recording session.
* Live recording of puppet performance to the timeline with a rolling Replay buffer for retrospective capture.
* Export to MP4, MOV, PNG sequence, and direct handoff to Adobe After Effects via Dynamic Link.
* Rig support for layered PSD and AI artwork, including layer ordering and artwork replacement without rebuilding behaviors.

## Migration from previous versions

Project files from Character Animator 2026.0 and 2026.1 are converted to the v24 format on first open and cannot be reopened in 2026.0. Legacy Trigger behaviors are folded into Trigger Map assets, so custom trigger assignments saved as standalone behavior instances should be reviewed after conversion. User presets stored under Documents > Adobe > Character Animator > Presets are carried forward automatically, but the Physics preset folder was renamed and old presets must be re-imported manually.

Before upgrading, copy your project folder and the `%APPDATA%\Adobe\Character Animator` directory to a backup location on Windows. Run the 2026.2 installer, launch the application once, then use File > Import > Character Animator Presets to pull in any custom presets from the backup folder. Open each project in a staging copy first and confirm that trigger maps and physics behaviors resolve before overwriting the originals.

## FAQ

### Why does my puppet look distorted after opening a 2026.1 project?
Mesh Sculpt deformation data from 2026.1 is re-evaluated against the new deformation stack on first open. Re-save the puppet in 2026.2 and the distortion resolves; if it persists, reset the Mesh Sculpt behavior and reapply the deformation.

### Does the webcam tracking work if I have more than one camera connected?
Yes. Choose the active camera in Preferences > Camera, and Character Animator will fall back to the next available device if the selected one is in use by another application. A warning appears in the Scene panel when tracking drops out.

### Can I keep recording while switching puppets mid-take?
Yes. Arm each puppet in the Scene panel before recording, then switch with the configured trigger or keyboard shortcut while the take runs. All puppets share the same timeline and the Replay buffer continues across switches.

### What happens to my Dynamic Link handoff if After Effects is on an older version?
Dynamic Link requires a matching or newer After Effects build. If the installed After Effects is older than the 2026 release, export to PNG sequence or MOV instead and import the result manually.

## Notes

Adobe Character Animator is a trademark of Adobe Inc. This page references the 2026 Windows desktop release and its public release notes. Feature availability can differ between Creative Cloud plans and regional storefronts. All product names and trademarks belong to their respective owners.

<!-- m:cee1b0bf8e -->
