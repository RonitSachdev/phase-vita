# Custom instruments in PHASE Beta

[Quick start](Guide.md) · [Bank Maker](https://github.com/RonitSachdev/phase-vita/releases/download/v0.35-beta/PHASE-Bank-Maker.html) · [Rear controls](Rear.md)

An instrument bank is a single **.phb** file. PHASE Beta includes four of these and 24 built-in sounds. You can add your own pitched instruments without modifying the VPK. Everything works offline.

## Install a bank you already have

1. Open PHASE Beta once to create its folders. Wait for **Saved**, then close it. If a pack came as a ZIP, extract it on your computer.
2. Open VitaShell. Press Start and choose the USB device that holds your active **ux0:** storage. For an SD2Vita setup this is normally **SD2Vita**. Set Select to USB, close settings and press Select.
3. On your computer open the mounted drive. Open **data → PHASE-Public → Banks**. Create **Banks** if missing. Put the individual .phb files directly inside it. Leave the ZIP and any folders on your computer.
4. Eject the drive, leave USB mode and check the file in VitaShell. For example, a piano called Felt Piano should be at `ux0:data/PHASE-Public/Banks/Felt Piano.phb`.
5. Relaunch **PHASE Beta**. Select a track and tap **Instruments**. Open the instrument family, find the file name marked **Sample bank**, tap to hear it, then choose **Use sound**. Use **Previous / Next** or **L / R** to see more sounds in a family.
6. Play a note. Hold **R** while you play to record into the chosen loop. Release it to finish.

![The instrument family picker](../screens/families.png)

## Make a bank from WAV recordings

Download [PHASE-Bank-Maker.html](https://github.com/RonitSachdev/phase-vita/releases/download/v0.35-beta/PHASE-Bank-Maker.html) to a computer and open it in Chrome. Conversion happens locally. Only the resulting .phb goes on your Vita.

1. Start with recordings of single, tuned notes you have permission to use. Trim silence from the beginning. Try three recordings named **Piano_C3.wav**, **Piano_C4.wav** and **Piano_C5.wav**.
2. Name the instrument and choose a playing surface. This determines its controls and which family it appears in.
3. Drop in the WAV files. Check each pitch against the note that was recorded. Middle C is **C4** or MIDI note 60. Names like **Bell_F#4.wav** and **Bell_Gb4.wav** are recognized. Use the selector for unlabelled samples. The tool reads the filename and lets you choose the pitch manually. It does not detect pitch from audio.
4. Use **Hear** to check each sample. Choose **Save .phb** and follow the installation steps above. One note is enough for a test. Recording multiple pitches makes the changes in tone between keys less pronounced.

| Bank Maker surface | Find it under Instruments |
| --- | --- |
| Keyboard, Harp | Keys & mallets |
| Guitar | Guitars |
| String ensemble, Cello | Strings & choir |
| Flute, Oboe | Winds |
| Horn, Tuba | Brass |
| Bass | Bass & beats |

Use one recording per pitch, up to 64 pitches, each up to 12 seconds. The tool mixes channels to mono and converts them to 24 kHz, 16-bit PCM. The finished bank must fit in 10,487,000 bytes. Long wind and string sounds work best with a steady middle section because PHASE can repeat that section while a key is held. Pick a short, distinct name to make it easy to find on the Vita.

## Drums, samples and patterns

- **Drums** uses its own kit library. Go to **Instruments → Bass & beats → Drums → Kit & pads**. Choose **Whole kit** for all eight pads, or select a pad name to change just that sound. Choose **Done**. You can mix tones from different kits.
- **Sampler** records a sound directly. Trim it and play it on the keys or choose **Beat** to make slices. To play your own pitched WAV files as an instrument, make a .phb first.
- **Patterns** saves note and rhythm choices within the project. Include the matching bank in your backup. A pattern does not contain the original samples.

This version does not import external drum kits, WAV folders, Kontakt libraries, SFZ or SoundFonts directly. Bank Maker accepts WAV samples. Follow the sample creator's license before sharing a pack.

## If a sound is missing

Check the spelling of **PHASE-Public**, look for a hidden second extension like .phb.zip, and restart the app after copying. The scanner reads only the top level of **Banks**. A file starting with a dot is hidden. The public library can index 124 additional distinct banks alongside the four included banks. Identical copies count once. A damaged file may appear and fail to load. Try recopying the original.

Projects match banks by content. Keep the exact .phb you used alongside your project backup. A newer recording saved under the same name can have a different ID. Give revisions distinct filenames and retain both versions while older projects need them. To remove an unused sound, close PHASE, back up the file, move it out of Banks and reopen the app.
