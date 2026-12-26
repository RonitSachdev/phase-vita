# PHASE • Quick start

[Back to PHASE](../README.md) · [Download the VPK](https://github.com/RonitSachdev/phase-vita/releases/tag/v0.35-beta)

[Rear controls and rhythm retakes](Rear.md) · [Install or create instrument banks](Banks.md)

## Install

1. Use a homebrew-enabled PlayStation Vita with VitaShell. Choose **PHASE-0.35-beta.vpk** under Assets. The source archives contain repository documents only.
2. In VitaShell, connect over USB with your active storage selected. Press **Select** to start USB mode if Select is configured for USB. Copy the VPK to a folder you can find, such as **ux0:VPK/**. Create it if needed.
3. Eject the volume on your computer, leave USB mode and find the file in VitaShell. Press the confirm button and accept installation. Launch **PHASE Beta**. The title ID is **PHSE01002**.
4. Connect wired headphones at low volume. Press **Select → Settings → Mic check & gain**. If the meter stays quiet, set **Mic input** to **Vita mic**, then test again. Try **Headset mic** with a compatible headset.

![Microphone input and timing settings](../screens/settings.png)

## Your first two tracks

On an empty deck, press **Start** to hear the click. Tap the BPM to choose tempo and recording behavior. Hold **R**, wait for any count-in, then make a short sound. Release to close the loop. Its ring follows the recorded phrase. Hold **R** again to add another take.

![The empty deck](../screens/start.png)

Press **Triangle** for a separate track. Open **Instruments**, pick **Upright piano** and choose **Use sound**. Play a few notes. Hold **R** while playing to put them in the loop, then release. If recording waits for a note, check **Settings → Keyboard recording**. Enable **In key** to stay in the project key.

Use **Select → Try demo** to explore the five-track Night Bus session. Try it in a new project. Read the replacement prompt before confirming.

## Deck controls

| Control | On the deck |
| --- | --- |
| Hold R | Record or overdub. Release to finish. |
| Hold L | Solo the selected track. |
| Triangle | Add a track, up to five. |
| Cross | Play, mute or finish a take, depending on state. |
| Circle | Stop playback. |
| Start | Play or pause. On an empty deck, start or stop the click. |
| Select | Open the session menu. |
| L + Up | Open Sampler. |
| L + Right | Open Instruments. |

The controls change with the screen. The footer shows shortcuts. Toggle it in **Settings → Show controls**.

## Save and export

Wait for **Saved** before leaving. Use **Select → Projects** to create and switch projects. **Select → Export mix** writes a 48 kHz, 16-bit mono WAV to `ux0:data/PHASE-Public/Exports/`. An exported mix plays as audio. You need the project to edit the takes.

Close PHASE before copying saves. Back up the entire `ux0:data/PHASE-Public/` directory, including Sessions and settings, and keep the matching VPK. To restore, copy the current folder somewhere safe first, then restore the matching backup with the app closed. Avoid mixing projects from other editions.

[Continue to recording, editing and mixing](Playing.md) · [Illustrated guide](https://github.com/RonitSachdev/phase-vita/releases/download/v0.35-beta/PHASE-Guide.pdf) · [Credits](Credits.md) · [License](../LICENSE.txt)
