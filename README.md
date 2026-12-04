# Beatbench 12

A sampler and groovebox that runs in the browser. Beatbench 12 has twelve pads, four sound groups and a 16-step sequencer. You can play it with a mouse, a touchscreen or the keyboard, and it works on phones as well as laptops.

**[Open Beatbench 12](https://martinsolent.github.io/Beatbench_Groovebox/)** · [About page and overview video](https://martinsolent.github.io/Beatbench_Groovebox/about.html)

<img src="media/beatbench-screenshot.png" alt="Beatbench 12: a dark groovebox with a green display, six kit buttons, four group buttons, a 4 by 3 grid of pads, a filter fader and a row of 16 step buttons" width="380">

## What it does

All the drum, bass and keys sounds are made with the Web Audio API as you play, so there are no sound files to download. The only audio files involved are the ones you load yourself.

- Six kits: Boom Bap, House, Jungle, Lo-Fi, Synth-Pop and Classics. Each has its own sounds, tempo, swing and starter beat.
- Four groups of 12 pads: A is drums, B is bass, C is keys (or melodies in the Classics kit), and D is your own samples.
- A 16-step sequencer for every pad, with live recording that snaps hits to the nearest step.
- Tempo from 40 to 220 BPM, tap tempo, swing and a metronome.
- A filter fader (high-pass up, low-pass down) and four hold-to-use effects: delay, reverb, bitcrush and beat repeat.
- Sample loading by file or drag and drop, plus resampling of Beatbench's own output into a pad.

The Classics kit plays short phrases from public-domain pieces, including Beethoven's Ode to Joy and Für Elise, Grieg's In the Hall of the Mountain King, Pachelbel's Canon and Bizet's Habanera.

## Getting started

1. Open [Beatbench 12](https://martinsolent.github.io/Beatbench_Groovebox/).
2. Pick a kit from the KITS row.
3. Press **PLAY** (or the space bar) to hear the starter beat.
4. Tap pads to play over it, or change the pattern while it loops.

On an iPhone, turn the silent switch off or you won't hear anything.

## Using the sampler

### Kits

Each kit swaps the sounds in groups A to C and loads its own starter beat and tempo. Your changes are kept separately for each kit, so switching kits doesn't lose your work. **RESET KIT** puts the starter beat back. Use `[` and `]` to step through the kits.

### Pads and groups

Tap a pad to play it and select it. The four group buttons switch what the pads hold:

| Group | Holds |
| --- | --- |
| A | Drums for the current kit |
| B | Bass notes, C to B (the voice changes with the kit) |
| C | Keys, chords or, in Classics, melody phrases |
| D | Your own samples, shared across all kits |

### Building a pattern

Select a pad, then tap any of the 16 step buttons to switch that step on or off. The step row always shows the selected pad. A small dot under a step means another pad in the same group plays there.

To record live, press **REC** while the beat is playing and play the pads. Each hit lands on the nearest step. Press **REC** again to stop recording.

**CLEAR PAD** empties the selected pad's steps and **CLEAR GROUP** empties every pad in the current group.

### Tempo, swing and metronome

Use **−** and **+** to change the tempo (hold for faster changes), or tap **TAP** in time with the beat you want. The **SWING** slider pushes the off-beats later for a shuffled feel. **MET** turns a click track on and off.

### Performing

Drag the fader up for a high-pass filter or down for a low-pass filter. Double-tap it to reset to the middle.

Hold **DELAY**, **VERB**, **CRUSH** or **REPEAT** to punch in an effect. It stops as soon as you let go. REPEAT loops the current step until you release it.

### Samples (group D)

Switch to group D and select a pad. Then either:

- press **LOAD** and choose an audio file, or
- drag an audio file from your computer onto a pad.

Silence at the start of the file is trimmed. Sequence group D pads the same way as any other pad.

**RESAMPLE** records whatever Beatbench is playing into the selected D pad. Press it to start, then press it again to stop. This is a quick way to turn a whole beat, effects and all, into one hit you can play over the top. **DELETE SAMPLE** clears the selected D pad.

### Saving

Patterns, tempo and swing for every kit are saved in your browser's local storage, so they're still there next time you open the page on the same device. Samples are not saved and disappear when you close or reload the page.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Q` `W` `E` `R` / `A` `S` `D` `F` / `Z` `X` `C` `V` | Play pads 1 to 12 |
| `1` to `4` | Switch to group A, B, C or D |
| `Space` | Play / stop |
| `.` | Record on / off |
| `[` and `]` | Previous / next kit |
| `↑` and `↓` | Tempo up / down |
| `5` `6` `7` `8` (hold) | Delay, reverb, crush, repeat |

## Running it yourself

Beatbench is a single `index.html` file with the CSS and JavaScript inline and no build step. Download or clone the repo and open `index.html` in a recent version of Chrome, Edge, Firefox or Safari. Resampling needs a browser that supports `MediaRecorder`.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The Beatbench 12 app |
| `about.html` | About page with the narrated overview video |
| `media/` | The overview video, its captions, a poster frame and the README screenshot |
