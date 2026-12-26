# Record, edit and mix

[Installation and first loop](Guide.md) · [Home](../README.md)

[Rear controls and rhythm retakes](Rear.md) · [Make custom drum kits and instruments](Banks.md)

## Add instruments without losing your take

Choose the destination first. An occupied track receives an overdub. Press **Triangle** on the deck first if you want a separate fader. Open **Instruments** or use **L + Right**.

![Piano chord pads](../screens/chords.png)

- **Play** lets you perform on keys, pads or the instrument’s own surface. Hold **R** to record. On the piano, try **In key**, **Sustain** or **Play chords**.
- **Chords** stores changes with this part. In **Timing → Perform**, hold a pad as long as the chord should last. In **Place**, put a change inside a bar to split it. For five chords across four bars, make four changes at the bar starts, then add one at beat three of the last bar.
- **Rhythm** sets a repeating pattern. Tap its bar count for a length between one and sixteen bars. A one-bar rhythm can play through four bars of changing chords. **Add bar** copies the selected bar. **Delete bar** removes it. If you only shorten the length selector, hidden bars can return when you expand it.
- **To loop** commits a new part. **Overdub** adds a part over audio. Check the destination shown at the top before committing.

![Bass rhythm grid](../screens/rhythm.png)

Tap the small play circle to preview a rhythm and its name to choose it. Compare **Current** and **Shaped** to hear changes in feel. Guitar has separate Strum and Pluck choices. Bass includes an Octave jump rhythm.

![Guitar pluck presets](../screens/pluck.png)

For percussion, choose **Bass & beats → Drum kit → Use sound**. Under **Kit & pads**, select **Whole kit** or a single pad, audition a tone, then choose **Done**. Use **Built-in** for the 16 included kits or **My kits** for your own [drum packs](Banks.md#make-a-drum-kit). A pack that contains only a kick leaves every other pad alone. **Cancel** discards changes. **Reset edits** returns to the sounds you had when you opened the picker.

![Whole kit and per-pad options](../screens/kit.png)

## Turn one recording into a beat

1. Open **Sampler** or use **L + Up**. Record a few separate sounds or copy a track. Trim closely around the part you want.
2. Play it across the keyboard. **Hold** follows your finger and **One shot** lets the sound finish. For a rhythmic sample, try **Beat fit**. For slices, tap **Beat**.
3. Press **Start** or tap the wheel. Stop playback, pick a pad, then tap a different waveform slice to reassign it. Changes made while playing take effect at the next bar.
4. Pick a **Rhythm** or tap **Try another**. **Add reply** lets the ending change every two or four bars. Tap the destination number to change track.
5. Use **To loop** or **Overdub** before leaving. The printed beat becomes audio, so changing the sample later leaves that take intact. Temporary pad assignments go away when you exit Beat.

![Sampler keyboard](../screens/sampler.png)

A sustained sound may give you the same slice on several pads. Try a tighter trim with clear gaps between attacks. Beat considers up to 40 attacks and uses up to 420 ms per hit.

## Edit the take you mean

Open the track’s **… → Layers**. Tap the instrument name for **Notes** and MIDI quantize. Use **Audio quantize** for mic audio. The global **Tempo → Auto quantize** sets the starting choice for new parts. It does not rewrite existing parts.

![Note editor](../screens/notes.png)

Tap empty space to insert a note. Drag the note body to move it, or its end to resize it. Pan on empty space and pinch to zoom. A second finger or Circle cancels a drag. Try **Listen**, then **Update** to apply. On buttons, use the D-pad, Cross to grab or drop, L and R to resize, and Square to delete.

## Mix and export

Use **FX → Vocal** for level and compression. Try **Studio** on a lead or **Beatbox** for a percussive take. Vocal affects the whole track. Keep a vocal on a separate track if you need to process it alone. Wait for the render to finish before exporting.

![Four-band EQ](../screens/eq.png)

**EQ** gives you four bands. The three creative slots are separate. Swipe an effect name up and release after the removal cue to clear it. Move back down before releasing to cancel. Harmony works best on a clear single voice with the project key set.

Choose **Select → Export mix**. Copy the resulting Mix WAV from **ux0:data/PHASE-Public/Exports/**. Back up the entire project directory separately.

## If something sounds wrong

| Symptom | Check |
| --- | --- |
| No mic or clipping | Lower headphone volume. Open Settings, choose the input, then check the meter and gain. Try Vita mic with earbuds plugged in. |
| A take lands late | Use wired headphones, check Mic timing and compare the take with quantize off. Use a simple click for the test. |
| The keyboard waits | Check Settings → Keyboard recording and the active start mode in Tempo. |
| A loop seems silent | Check mute, solo, the selected destination and the track fader. Confirm the part was committed. |
| Export is unavailable | Stop recording, wait for FX to finish, check storage space and try again. |
| A project does not reopen | Stop writing to that project. Back up the whole folder before trying a matching backup. |

[Report an issue](https://github.com/RonitSachdev/phase-vita/issues/new) with Vita model, firmware, app version, input, exact steps and what you heard. Leave personal recordings and private project files out of public issues.
