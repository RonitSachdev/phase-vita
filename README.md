![PHASE for PS Vita. Five-track looper with a sampler and 28 instruments.](art/phase-vita-b380943ad4b9.png)

# PHASE for PlayStation Vita

PHASE is a five-track audio looper for PS Vita with a sampler and 28 instruments. Record through the Vita mic, overdub a part on the touchscreen, or slice a recording into drum pads. You can edit each take, add effects and export the mix as a WAV. Everything runs offline.

**[Download 0.36 beta for PS Vita](https://github.com/RonitSachdev/phase-vita/releases/download/v0.36-beta/PHASE-0.36-beta.vpk)** · [itch.io](https://poppy45.itch.io/phase-vita) · [Watch the 15-second demo](https://github.com/RonitSachdev/phase-vita/releases/download/v0.36-beta/PHASE-Night-Bus.mp4) · [Get the illustrated guide](https://github.com/RonitSachdev/phase-vita/releases/download/v0.36-beta/PHASE-Guide.pdf)

**New in 0.36** · [Make a drum kit or change a single pad](docs/Banks.md#make-a-drum-kit) · [Custom instruments](docs/Banks.md) · [Rear touch and retakes](docs/Rear.md)

[Install and record](docs/Guide.md) · [Edit and mix](docs/Playing.md) · [Release notes and checksum](https://github.com/RonitSachdev/phase-vita/releases/tag/v0.36-beta) · [Report a problem](https://github.com/RonitSachdev/phase-vita/issues/new)

![Five tracks playing in the Night Bus demo](screens/deck.png)

## Play with rear touch

Play the back of your Vita while you change chords on the front. Turn on **Settings → Rear touch** and flick the **right stick up** for the controls. Use **Screens** to keep rear touch off on Home while you play instruments.

| Guitar | Rhythm |
| --- | --- |
| ![Brush, Strokes and Pluck](screens/rear-guitar.png) | ![Take menu with undoable clear and retry options](screens/retake.png) |
| Brush across the strings at your own speed or tap a stroke. | Hold a chord to set its length. Stop, undo a gesture or retry a pass. |

## Make a drum kit or an instrument

Open [Bank Maker](https://github.com/RonitSachdev/phase-vita/releases/download/v0.36-beta/PHASE-Bank-Maker.html) in Chrome. Choose **Drum kit** for one-shots or **Instrument** for pitched samples. Copy your .phd or .phb files to `ux0:data/PHASE-Public/Banks/`, then restart PHASE.

| My kits | Play |
| --- | --- |
| ![Full and partial kits](screens/my-kits.png) | ![Drums from three packs on one loop](screens/my-drums.png) |
| Choose a full kit, a pair of hats or a single kick. | Play the eight pads or record them with rear touch. |

[How to map WAVs, install packs and keep your sounds with your projects](docs/Banks.md)

## Make a loop

1. Start with wired headphones at low volume. Press **Start** to hear the click on an empty deck.
2. Hold **R** to record with the mic. Release it to loop. Hold it again on the same track to overdub.
3. Press **Triangle** for another track. Open **Instruments** to play the keys, chord pads or drums.
4. Press **Select** and choose **Export mix** to save a WAV.

## Inside PHASE

| Slice a recording | Play the touchscreen |
| --- | --- |
| ![Four Beat pads and their waveform slices](screens/beat.png) | ![Piano keys with sustain and in-key controls](screens/keys.png) |
| Cut a recording into four pads, change the rhythm and commit it to a track. | Play 28 sounds, from upright piano and nylon guitar to strings, brass and drums. |
| **Edit individual takes** | **Shape a vocal** |
| ![Piano notes and audio on a single track](screens/takes.png) | ![Vocal controls](screens/vocal.png) |
| Keep mic audio and instrument notes together. Open Layers to revisit a take. | Set the level, compression and de-essing. Add four-band EQ and up to three effects. |

## Installation

Use a homebrew-enabled PS Vita with VitaShell. Choose the **.vpk** in the [release assets](https://github.com/RonitSachdev/phase-vita/releases). Copy it to the Vita, then select it in VitaShell to install **PHASE Beta**. The sounds are included.

This is a beta. Host tests passed. Hardware testing of this public build is pending. Back up **ux0:data/PHASE-Public/** before updating. This folder holds projects, settings and exports.

## About this release

This repository contains documentation and public downloads. Application source is private. The screens and Night Bus clip show the native interface rendered on a Mac at 960 × 544. The clip uses the bundled demo and adds one part at a time.

© 2026 Ronit Sachdev. [All rights reserved](LICENSE.txt) · [Third-party credits](docs/Credits.md)

You can release your own music made with PHASE. Please share the official download link. Rehosting, rebranding and selling the app require written permission.
