<p align="center">
  <img src="docs/images/logo.png" alt="f2" width="320">
</p>
<p align="center">
  The weirdest and the most effective DAW, based on SuperCollider, made for algorithmic sound design
</p>
<p align="center">
  <img src="https://img.shields.io/badge/SuperCollider-3.13+-2d5a2d?style=flat-square" alt="SuperCollider">
  <img src="https://img.shields.io/badge/license-proprietary-8a7d5a?style=flat-square" alt="License">
</p>

---

## You can toggle between Bright and Dark

<p align="center">
  <a href="docs/images/shot1.png">
    <img src="docs/images/shot1.png" width="46%" title="click to see" />
  </a>
  <a href="docs/images/shot2.png">
    <img src="docs/images/shot2.png" width="46%" title="click to see" />
  </a>
  <a href="docs/images/shot3.png">
    <img src="docs/images/shot3.png" width="46%" title="click to see" />
  </a>
  <a href="docs/images/shot4.png">
    <img src="docs/images/shot4.png" width="46%" title="click to see" />
  </a>
</p>

---

## Install

F2 **drives the SuperCollider on your machine and does not ship its own**, so SC
comes first. One install gives F2 the two programs it needs: `scsynth`, the audio
server F2 plays through, and `sclang`, which F2 runs in the background to compile a
project's own synths and effects when the project opens and whenever you save one
of them. Without SuperCollider the app opens, but no project does.

| system  | SuperCollider 3.13+                                                          |
| ------- | ---------------------------------------------------------------------------- |
| macOS   | [download](https://supercollider.github.io/downloads), or `brew install --cask supercollider` |
| Linux   | `apt install supercollider` · `dnf install supercollider`                     |
| Windows | the installer from [supercollider.github.io](https://supercollider.github.io/downloads) |

Optional: **sc3-plugins**. Without it everything plays, and three things stand in
for what the pack builds, each said once by F2: four of the eleven filter models
(`sk`, `svf`, `fizz`, `ripple`) are not available — a save asking for one plays the
unit's default model, and the card marks them; the Sampler's Spectral mode plays a
`Warp1` stand-in under the same name, a time-stretch without the spectral controls
(no formants, REHARM, phase dispersion or Preserve Onsets); and the Reverb's `jp`
and `grey` engines play its own delay network.

Then take the installer for your system from the releases page: `.deb`, `.rpm`
or `.AppImage` on Linux, `.dmg` on macOS (one universal build for both Intel
and Apple Silicon), `.msi` or the NSIS `.exe` on Windows. The installers are not
signed yet — there are no certificates — so macOS blocks the first open, and
Windows shows a SmartScreen warning.

If F2 cannot find SuperCollider, or should run another one, name the binaries in Config →
**SuperCollider paths**, which are auto by default; the `F2_SCLANG` and `F2_SCSYNTH`
environment variables win over both (see [Environment variables](#environment-variables)).

---

## Workflow

f2 is built around a tree-based pattern sequencer: build a tree of blocks, and f2
plays it live on SuperCollider's server. Everything is hot-swappable.

### 1. Create a project

Open f2: it opens on **config**, on its **welcome** category, f2's own page: the
version and the links. The **asset folder** under it is the list of your projects.
Create or select a project there. A project is a folder on disk with this structure
(see [Project Structure](#project-structure) below). f2 starts SuperCollider's server itself; opening a project compiles its
synths and effects and loads its samples into the server. The
[project template](docs/project-template/) is a good place to start.

![](docs/images/shot11.png)

click on the boot button; the **MENU** at the top left then leads to the project's
tensor, rack and log:

![](docs/images/shot12.png)

The **log** view shows how the open and the compile went.

### 2. Build a sound in the Tensor canvas

The **tensor** view is your main workspace — an infinite 2D canvas where you
place **blocks**. Each block is a grid of cells. Each cell holds a preset
(instrument + parameters). Right-click or double-click empty space to add
blocks.

Blocks are wired into a **tree** using structural operators:

| Operator   | Meaning                                                                        |
| ---------- | ------------------------------------------------------------------------------ |
| `sequence` | plays children in order, each for its share of the window (its weight)        |
| `order`    | splits the window into slots; which child sits in which slot is drawn each loop |
| `parallel` | plays children simultaneously; with weights, one child leads the others' draws  |
| `choice`   | picks one child each loop, odds by weight, optionally with a memory matrix     |

You can nest operators to any depth. A `sequence` containing a `parallel` of two
blocks alongside a `choice` of three more is a single tree.

![](docs/images/shot14.png)

### 3. Build the instrument in the deck

A preset is a **strip of cards** — a source, then processors, in order. Open the
**deck** (the tab at the bottom right) and insert cards into the strip; drag them
to reorder the chain.

Six sources ship with f2. Five are full instruments rather than demos:

- **Polysynth** — two oscillators with a sub, unison and the shared filter and
  envelope blocks.
- **Sampler** — `single` or `sliced` playback under five play modes: `repitch`,
  `cycles`, `textures`, `spectral`, `fragments`. It analyses a sample's root
  key and its onsets, draws the real read pointers over the waveform, and
  slices either by grid or by onset.
- **Polymer** — one oscillator SLOT with nine models to put in it: `union`,
  `sine`, `tri`, `pulse`, `saw`, `phase1`, `swarm`, `bite` and `scrawl` — the
  last of which you draw yourself, point by point, in the wave display.
- **FM-4** — four sine operators and a noise leg with a modulation matrix between
  them, and the envelope block; no filter.
- **Phase-4** — four stereo phase-distortion oscillators that phase-modulate one
  another, into the filter block and its envelope.

The sixth, **Tape**, is a granular tape motor and slicer.

Polysynth, Sampler, Polymer and Phase-4 share the same two blocks, and FM-4 the
envelope block, so what you learn on one you know on the others: **eleven filter
models** (`poly ld mg sk svf comb xp vowels fizz rasp ripple`, each with its own
configuration) and **seven envelope models** (`adsr ahdsr ar ad pluck shot
segments` — `segments`, like `scrawl`, being one you draw).

The **processors** follow the source in the strip: the first thirteen (`comb conv
fold modal pluck scat shift shim spec stut tran voc xspec`), the receiver `recv`,
the dynamics `tctrl dess dyn plim`, the Tool, Saturator and Amp (`tool sat
ampx`), the Filter `flt`, the Reverb `space`, EQ+ `eqx`, and in a deck the split
lane `lane`.

Everything is live: a knob reaches the playing patch instantly.

### 4. Modulate with windows and scopes

Every element of the structure — preset, tree container, block, cell — is a
**scope** that can carry modulators. A scope's **window** is the slice of the
loop where it exists; a modulator acts exactly inside its scope's window and
vanishes outside it. Deeper scopes win over shallower ones, so a cell-level
lock overrides a block-level one, which overrides the tree and preset defaults.

The modulators themselves are a small modular system, and each kind gets its
own captioned rail in the sidebar:

- **ramp** — a curve over the window: `lin exp log sin lfo step slew drift
  rand dice env`. `rand` re-rolls per step but keeps its pattern; `dice`
  re-rolls every loop iteration, deterministically from the seed.
- **func** — a processor: `lag slew quantize s&h fold t&h cmp lattice count`,
  clockable from window-onset signals.
- **fx** / **fx ramp** — a static lock on an effect's arguments, or a ramp that
  writes one of them.
- **⇢ target** — a ramp routed into any *inlet* of any other modulator, which is
  how you build sidechains, meta-LFOs and feedback patches. The **⊕ aim** button
  is the same routing without the menus: arm it, then click any control
  anywhere.
- **+ listen** — reverse patching: any inlet can subscribe to macro knobs, to
  window signals `~win` / `~win↑`, or to the live output of any other
  modulator, each with depth/offset and a combine mode (`over + × min max`).

Randomness is fully deterministic (seeded per row/scene/iteration), value
edits are heard immediately, and structural edits restart the row smoothly on
the next loop boundary.

<img src="docs/images/shot7.png" width="539" alt="Param and Ramp param locks" />

<img src="docs/images/shot8.png" width="539" alt="Fx and Fx Ramp param locks" />

<img src="docs/images/shot9.png" width="539"
     alt="A ramp routed through ⇢ target into the value of a param lock" />

### 5. Modal Harmony

In the **Harmony** sidebar you will find a set of tools for constructing melody
trees and jazzy-nerdy chord structures. Build a chord progression, then create
voice trees whose voices pick chord tones by rule (root / Nth degree / nearest
voice-leading), each with its own octave range, glide and preset bindings.
Harmony overrides only the pitch of the bound presets — their amp, timbre and
modulation stay intact.

<img src="docs/images/shot15.png" width="340" alt="The harmony sidebar" />

### 6. Use Scenes for live performance

Open the **Scenes** sidebar (`2` hotkey). Scenes give you a grid of rows ×
scene cells. Each row is an independent stream with its own loop length on the
shared clock. Click the play square to launch a cell — the row starts on its next
loop boundary (additive, doesn't stop other rows). Multiple rows play
simultaneously on one clock.

- **Pending state**: after clicking play, the cell pulses until the row has
  started.
- **Auto-save**: editing a cell in the canvas automatically captures changes
  back to the scene.
- **Progress bar**: a sweep animation shows the cycle position.
- **Double-click** a cell to load it into the canvas for editing.
- **Macro knobs** live beside the preset's own; arm one and click any knob in
  the deck, the palette or any scope to bind it. Every modulator inlet in every
  row can listen to them.

![Scenes sidebar](docs/images/shot10.png)

### 7. Route through the Rack

The **rack** view provides tools for constructing the fx rack tree of any
complexity, with splitters and mergers. Each bus has insert slots loaded from
your project's `Effects/` folder, plus `merge` nodes (mix another bus in — send
topologies) and `split` nodes (parallel branches, as full copies or crossover
frequency bands). Audio routing is set on the tree — a tree node's bus routes
its whole subtree to a specific rack bus.

### 8. Record the master

The round button at the right end of the top bar records the final mix — the
two output channels, after the rack — into the open project's `Recordings/`
folder. Click it to start and again to stop; while it records it pulses red and
the timer beside it counts the minutes and seconds.

- **The file** is `Recordings/f2-YYYYMMDD-HHMMSS.wav`, after the local date and
  time of the start. The folder is made on the first take, and a take started
  in the same second as an existing file gets `-2`, `-3`, …. It is a 24-bit
  WAV, two channels at the server's sample rate.
- **What refuses.** Nothing records while no project is open: a click then says
  why in the **log**. A second start while a take runs is refused, and the
  log names that take.
- **What ends a take.** Its project closing: the project's **stop** in the
  asset folder, removing it from the list, an open that fails, or opening
  another project. The tensor's `stop` and the hush do not. Quitting the app
  ends it cleanly too, on every platform.

The **log** says where each take goes when it starts, and its length once
the file is complete (`[rec] saved …`).

### Keyboard shortcuts

Defaults; everything is remappable in the Keymap editor. `mod` = `Ctrl`
(`⌘` on macOS).

| Key                     | Action                             |
| ----------------------- | ---------------------------------- |
| `1`                     | Toggle Scope sidebar               |
| `2`                     | Toggle Scenes sidebar              |
| `3`                     | Toggle Palette sidebar             |
| `4`                     | Toggle Harmony sidebar             |
| `5`                     | Toggle the deck                    |
| `mod+K`                 | Command palette                    |
| `mod+6`                 | LockGraph                          |
| `mod+2` / `mod+3`       | Radial pickers: scenes / presets   |
| `mod+S`                 | Save session                       |
| `mod+Z` / `mod+Shift+Z` | Undo / Redo (`mod+Y` also redoes)  |
| `mod+C/X/V`             | Copy / Cut / Paste                 |
| `mod+D`                 | Duplicate block                    |
| `Backspace`             | Delete selected block or card      |
| `Escape`                | Deselect / close menus             |
| arrows / `Space`        | Cell navigation / toggle           |
| `Enter`                 | Fill cell with current preset      |
| `[` `]` / `,` `.`       | Prev/next preset / prev/next block |
| `=` `-`                 | Cell density up / down             |

---

## Project Structure

An f2 project is a folder with the following layout:

```
my-project/
├── Synths/                 # Your SynthDefs — compiled when the project opens or recompiles
│   ├── synthPrimitives.scd
│   ├── kit1.scd
│   └── granuS.scd
├── Effects/                # Your effects — compiled into the rack's repository
│   ├── lushRev.scd
│   ├── chamber.scd
│   ├── shimmerRev.scd
│   ├── repeater.scd
│   ├── phaser.scd
│   └── amp.scd
├── Samples/                # Audio files (wav/aif/aiff/flac/ogg/mp3) → buffers on the server
│   ├── kicks/              #   kicks/808.wav is the sample kicks_808
│   └── textures/
├── Plugins/                # Saved cards / presets / blocks (<Name>.f2p.json),
│   ├── Fat Bass.f2p.json   #   offered back in every insert menu of this project
│   └── Groove.f2p.json
├── f2_sessions/            # Auto-saved session JSON files
├── Recordings/             # The record button's takes (f2-<date>-<time>.wav),
│                           #   made on the first one
└── .f2/fx/                 # What the compile writes: the SynthDef files, the tables
```

The [project template](docs/project-template/) is a complete example: synths,
effects and presets to copy from.

---

## Writing Synths for f2

A synth file goes in `Synths/` and is a plain `.scd` file, compiled when the
project opens and after each save: every `SynthDef` it adds becomes a definition
f2 can play. It should define one or more `SynthDef`s and optionally register
presets in `~defs`.

> The six built-in sources and the built-in processors are built into f2 and
> need none of this — the contract below is for
> **your own** instruments, which sit alongside them in the same deck. The unit
> library a synth file can use, including `~f2Table`, is supplied with the
> application and loaded before your synth files.

### Required contract

Every synth must have these args:

```supercollider
SynthDef(\mySynth, {
    |out=0, gate=1,
     freq=200, pitchLag=0, amp=0.5, pan=0,
     // ... your custom params ...
     atk=0.01, dec=0.3, sus=0.7, rel=0.5, curve= -4|

    var env, sig;

    // 1. PITCH — always use Lag for portamento support
    var smoothFreq = Lag.kr(freq, pitchLag);

    // 2. ENVELOPE — gate-based ADSR; the node stays (doneAction: 0)
    env = EnvGen.kr(
        Env.adsr(atk, dec, sus, rel, 1, curve),
        gate, doneAction: 0);

    // 3. YOUR SIGNAL CHAIN
    sig = SinOsc.ar(smoothFreq) * env * amp;

    // 4. OUTPUT — stereo via Pan2
    Out.ar(out, Pan2.ar(sig, pan));
}).add;
```

**Key rules:**

- `out` — output bus (f2 sets it: the rack bus of the cell's tree node, a deck, a
  port)
- `gate` — opened at each note's onset and closed at its end; the envelope must
  follow it
- `freq`, `amp`, `pan` — the note's pitch, level and position; `freq` is set on
  every note
- `pitchLag` — glide: the lag on `freq`, a knob like any other
- `atk/dec/sus/rel/curve` — standard ADSR, knobs like any other
- `doneAction: 0` — the node stays. F2 spawns a preset's voices once and gates the
  same node note after note; a synth that frees itself (`doneAction: 2`) is silent
  after its first release. A percussive envelope needs the gate too:
  `EnvGen.kr(Env.perc(atk, rel), gate)`
- `~mkTel` and `tel_bus` are optional: nothing in f2 reads what `~mkTel` writes.
  Keep the call or drop it with the argument; the sound is the same. `colorID` is
  harmless: nothing reads it

### Registering presets (optional)

After the SynthDef, register named presets in `~defs`:

```supercollider
~defs[\myBass] = (
    instrument: \mySynth,
    atk: 0.001, dec: 0.25, sus: 0.3, rel: 0.4,
    tone: 2500, drive: 1.3
);

~defs[\myPad] = (
    instrument: \mySynth,
    atk: 0.8, dec: 1.0, sus: 0.9, rel: 2.0,
    vibDepth: 0.1
);
```

f2 imports these presets automatically when you click **ctx** (reload context).
Each preset appears in the Palette; select it, and its parameters are rotary
knobs in the deck.

### Full example: FM synth with presets

```supercollider
SynthDef(\fmX, {
    |out=0, gate=1,
     freq=200, pitchLag=0, amp=0.5, pan=0,
     atk=0.01, dec=0.3, sus=0.7, rel=0.5, curve= -4,
     ratio=2, index=5, fbAmt=0,
     drift=0, vibRate=5, vibDepth=0,
     tone=16000, drive=1.0|

    var env, sig, smoothFreq, mod, carrier;

    smoothFreq = Lag.kr(freq, pitchLag)
        + (SinOsc.kr(vibRate) * vibDepth * freq * 0.01)
        + (LFNoise1.kr(drift.linlin(0,1,0.1,5)) * drift * freq * 0.004);

    env = EnvGen.kr(Env.adsr(atk,dec,sus,rel,1,curve), gate, doneAction:0);

    mod = SinOsc.ar(smoothFreq * ratio) * smoothFreq * index;
    carrier = SinOsc.ar(smoothFreq + mod + (LocalIn.ar(1) * fbAmt * smoothFreq));
    LocalOut.ar(carrier);

    sig = carrier * env * amp;
    sig = LPF.ar(sig.tanh, tone);

    Out.ar(out, Pan2.ar(sig, pan));
}).add;

// Presets
~defs[\fmBass] = (instrument: \fmX, ratio:1, index:10, fbAmt:0.15,
    atk:0.001, dec:0.25, sus:0.3, rel:0.4, tone:2500);
~defs[\fmLead] = (instrument: \fmX, ratio:2, index:6,
    atk:0.05, dec:0.3, sus:0.7, rel:0.6, vibDepth:0.08);
```

![fmBass and fmLead in the palette, and the knobs of fmX in the deck](docs/images/shot5.png)

Now you can play and tinker with its params as they are resolved automatically
and registered as live-controllable knobs — change them while the patch plays
and hear the difference right away.

## Writing Effects for f2

An effect file goes in `Effects/` and must be a **bare function** (not a
SynthDef). The file returns a function that f2 wraps into a SynthDef, `fx_<name>`
— one control per argument, an `out` control prepended, the result written with
`Out.ar` — and the rack spawns it as a node.

### Required signature

```supercollider
// Effects/myDelay.scd
{ |in, mix=0.5, time=0.25, feedback=0.5, tone=8000|

    var sig = In.ar(in, 2);

    // Your DSP chain here
    var delayed = CombC.ar(sig, 2.0, time, time * 12 * feedback);
    delayed = LPF.ar(delayed, tone);

    // Always crossfade dry/wet
    XFade2.ar(sig, delayed, mix * 2 - 1);
}
```

**Key rules:**

- First arg must be `in` (bus index) — f2 keeps the file as an effect only when
  its function has an `in` argument, and prints `[Err] <name> ignored.` otherwise
- No `out` arg — f2 provides it, and refuses an effect that names its own
- Read stereo: `In.ar(in, 2)`
- Return stereo signal (2 channels)
- Use `XFade2` or similar for dry/wet mixing
- Nothing smooths your params for you — use `Lag.kr` where a jump would click
- The filename becomes the effect name: `myDelay.scd` → `\myDelay` in the rack

### Minimal effect (volume/pan)

```supercollider
// Effects/amp.scd
{ |in, amp=1.0, pan=0.0|
    var sig = In.ar(in, 2);
    sig = Balance2.ar(sig[0], sig[1], Lag.kr(pan, 0.05));
    sig * Lag.kr(amp, 0.01);
}
```

### Reverb with safety

```supercollider
// Effects/lushRev.scd
{ |in, mix=0.5, decay=6, damp=0.2, brightness=5000|
    var sig = In.ar(in, 2);
    var input = LeakDC.ar(sig);
    var verb = FreeVerb2.ar(input[0], input[1], 1.0,
        decay.linlin(0, 10, 0.5, 0.98), damp);
    verb = LPF.ar(verb, brightness.max(100));
    verb = Sanitize.ar(verb);
    XFade2.ar(sig, verb, mix * 2 - 1);
}
```

### Feedback delay

```supercollider
// Effects/repeater.scd
{ |in, mix=0.5, time=0.25, feedback=0.5, tone=8000|
    var sig = In.ar(in, 2);
    var dt = Lag.kr(time.clip(0.005, 2.0), 0.01);
    var fb = Lag.kr(feedback.clip(0, 0.95), 0.01);
    var delayed = sig + LocalIn.ar(2);
    delayed = CombC.ar(delayed, 2.0, dt, dt * 12 * fb);
    delayed = LPF.ar(delayed, tone.max(200));
    LocalOut.ar(delayed * fb);
    XFade2.ar(sig, Limiter.ar(delayed, 0.95), mix * 2 - 1);
}
```

<img src="docs/images/shot6.png" width="539" alt="param locks with registered effects" />

### Tips

- Always `Limiter.ar` or `.tanh` feedback loops to prevent blowups
- Use `Sanitize.ar` after reverbs (catches NaN from extreme settings)
- `LeakDC.ar` before reverbs prevents DC offset buildup
- `~mkTel` and a `tel_bus` arg are optional in an effect too: keep them or drop
  them
- Keep parameter ranges sane: `.clip` them inside the function (`Spec.add` does
  not reach F2)

---

## Environment variables

| Variable          | Default | Description                                                            |
| ----------------- | ------- | ---------------------------------------------------------------------- |
| `F2_SCLANG`       | auto    | Path to the `sclang` F2 compiles a project with; wins over Config's SuperCollider paths |
| `F2_SCSYNTH`      | auto    | Path to the `scsynth` F2 plays through; wins over Config's SuperCollider paths |
| `F2_SCSYNTH_PORT` | `57110` | UDP port F2 starts `scsynth` on                                         |

The search for `sclang` runs in that order: `F2_SCLANG`, then the path Config's
**SuperCollider paths** name, then the known install locations for the platform (on
Windows every `SuperCollider*` directory under Program Files, `%LOCALAPPDATA%\Programs`
and `%USERPROFILE%`, newest first), then `PATH`. `scsynth` is `F2_SCSYNTH` when set,
else the one Config names; otherwise the one beside the `sclang` found, then the one
inside a `SuperCollider.app` bundle, then `PATH`.

---

## License

Proprietary. Copyright (c) 2024-2026 weuoimi. All rights reserved. See [LICENSE](LICENSE).

F2 does not distribute SuperCollider: it runs the one you installed — `scsynth`
and `sclang` as separate processes — and links against nothing of it.
