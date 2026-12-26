# Custom drums and instruments in PHASE Beta

[Quick start](Guide.md) · [Bank Maker](https://github.com/RonitSachdev/phase-vita/releases/download/v0.36-beta/PHASE-Bank-Maker.html) · [Rear controls](Rear.md)

PHASE 0.36 supports two kinds of sound packs. [Bank Maker](https://github.com/RonitSachdev/phase-vita/releases/download/v0.36-beta/PHASE-Bank-Maker.html) runs offline on a computer. Download the HTML file, open it in Chrome and choose the tab that fits your sounds.

| Source | Tab | File for the Vita | Where to play |
| --- | --- | --- | --- |
| One or more drum hits | [Drum kit](#make-a-drum-kit) | .phd | Drum kit → Kit & pads → My kits |
| One or more notes of a pitched instrument | [Instrument](#make-a-bank-from-wav-recordings) | .phb | The instrument family you selected |

All 28 included sounds and the 16 built-in drum kits work without Bank Maker. Use recordings you own or have permission to use.

## Install a pack

1. Open PHASE Beta once to create its folders. Wait for **Saved**, then close it. If a pack came as a ZIP, extract it on your computer.
2. Open VitaShell. Press Start and choose the USB device that holds your active **ux0:** storage. For an SD2Vita setup this is normally **SD2Vita**. Set Select to USB, close settings and press Select.
3. On your computer open the mounted drive. Open **data → PHASE-Public → Banks**. Create **Banks** if missing. Put individual .phb and .phd files directly inside it. Leave the ZIP and any folders on your computer.
4. Eject the drive, leave USB mode and check the file in VitaShell. For example, a piano called Felt Piano should be at `ux0:data/PHASE-Public/Banks/Felt Piano.phb`.
5. Relaunch **PHASE Beta**. Select a track and tap **Instruments**. For drums, choose **Bass & beats → Drum kit → Use sound → Kit & pads → My kits**. For pitched instruments, open the instrument family, find the file name marked **Sample bank**, tap to hear it, then choose **Use sound**. Use **Previous / Next** or **L / R** to see more sounds in a family.
6. Play a note. Hold **R** while you play to record into the chosen loop. Release it to finish.

![The instrument family picker](../screens/families.png)

## Make a drum kit

![The offline Drum kit editor with eight WAVs](../screens/drum-maker.png)

1. Choose **Drum kit** and name it. To change an existing pack, choose **Open .phd**. The top row holds clap, rim, low tom and shaker. The bottom row holds kick, snare, closed hat and open hat, just like the Vita.
2. Drop one WAV directly on a pad. For a batch, use **Add WAV files**. Bank Maker recognizes names such as Kick, SD, Closed Hat, OH, Clap, Rim, Tom and Shaker. Assign duplicates and unidentified sounds under **Choose a pad**, or remove them.
3. Click a waveform to hear it. Drag it onto another pad to swap. Click a file name to replace that hit. Use the slider to turn it down. The volume is applied to the saved samples. Keep the source WAVs if you want the full levels later.
4. For a single kick, fill just **Kick**. For a complete kit, fill all eight pads. Click **Save drum kit**. Copy the .phd to the same Banks folder as melodic instruments. For example, `ux0:data/PHASE-Public/Banks/Low Punch.phd`. Eject and restart PHASE.
5. Select **Instruments → Bass & beats → Drum kit → Use sound → Kit & pads → My kits**. Use **Whole kit** to apply only the included sounds. Or tap **Snare** first to take just the snare from a kit. Choose **Done**. Try the front pads, then [use the rear panel](Rear.md) to play them.

![Whole kit with a full pack and partial packs](../screens/my-kits.png)

On a controller use **L + R** together to switch libraries, **L** or **R** to move between pad names, the D-pad to move between packs and **Cross** to choose one. **Start** previews the beat. **Select** resets the edits. **Triangle** accepts and **Circle** cancels.

Each hit can be 10 ms to 2.5 seconds. A kit can contain up to 10 seconds of sound in total. Long hits need trimming before import. The Vita loads up to 16 additional distinct kits at launch. The pad map shows which sounds a partial pack supplies. If a pack says **No Snare**, choosing it leaves your snare unchanged.

![Drums combining three different packs](../screens/my-drums.png)

## Make a bank from WAV recordings

Download [PHASE-Bank-Maker.html](https://github.com/RonitSachdev/phase-vita/releases/download/v0.36-beta/PHASE-Bank-Maker.html) to a computer and open it in Chrome. Conversion happens locally. Only the resulting .phb goes on your Vita.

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

## Samples and patterns

- **Sampler** records a sound directly. Trim it and play it on the keys or choose **Beat** to make slices. To play your own pitched WAV files as an instrument, make a .phb first.
- **Patterns** saves note and rhythm choices within the project. Include the matching bank in your backup. A pattern does not contain the original samples.

Convert individual WAVs first. PHASE cannot open raw WAV folders, Kontakt libraries, SFZ or SoundFonts directly. Bank Maker accepts WAV samples. Follow the sample creator's license before sharing a pack.

## If a sound is missing

For drums, check that the app is version 0.36 or later and that you copied the file ending in **.phd**. A .phd belongs under **My kits**. If the folder has more than 16 custom kits, move unused files to your backup and restart. A damaged pack is skipped. The factory kits stay under **Built-in**.

Check the spelling of **PHASE-Public**, look for a hidden second extension like .phb.zip, and restart the app after copying. The scanner reads only the top level of **Banks**. A file starting with a dot is hidden. The public library can index 124 additional distinct banks alongside the four included banks. Identical copies count once. A damaged file may appear and fail to load. Try recopying the original.

Projects match banks by content. Keep the exact .phb and .phd files you used alongside your project backup. If a drum pack is missing, the previously recorded audio remains playable. Restore the file before editing its notes or replace the missing pads. A newer recording saved under the same name can have a different ID. Give revisions distinct filenames and retain both versions while older projects need them. To remove an unused sound, close PHASE, back up the file, move it out of Banks and reopen the app.
