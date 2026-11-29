# downlink

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. On macOS, **Resolume has only checked
> its presets**: in Arena 7.29 all six are listed and each recalls exactly through Arena's REST
> API, and each was drawn there as a still, never watched moving. Otherwise on macOS it's loaded
> by [oxbow](https://github.com/stoatworks-labs/oxbow), which is a proper FFGL host but isn't
> Resolume. On Windows, a build of v0.1.0 loads, registers and renders in Resolume Arena 7.27.1
> with every control as declared, on software rendering; v0.1.1 on Windows: this release's build passed the same gate (Arena 7.27.1, software rendering): all 21 controls as declared, 12 shown moving the picture, the two audio controls skipped, and all 6 presets listed and recalled exactly. The
> satellite link is measured rather than taken on trust: an offline harness drives the real
> plugin class and the real shaders it runs, and checks each claim against a closed form. The
> clicks counted in the discriminator's own output land on the predicted rate at four
> carrier-to-noise ratios, the knee sits within 0.2 dB of where Rice and Campbell put it, and the
> emphasis networks meet ITU-R F.405 within its own tolerance. Eight negative controls prove the
> checks can fail. The rest of the numbers are under [Status](#status).

Analogue FM satellite television, as an FFGL effect for [Resolume](https://resolume.com)
Arena and Avenue. Your clip goes up to the bird as FM and comes back down through a receiver,
with everything that used to go wrong on the way: sparklies when the link drops below
threshold, whole lines jumping when the clamp catches a click, and a picture that rocks if the
clamp can't keep up with the energy dispersal. There's a slider for rain fade, and the audio
input can fade the link too, for sparklies on the beat.

The [project page](https://stoatworks-labs.com/software/downlink/) has the downloads, the [user guide](https://stoatworks-labs.com/software/downlink/guide/) and the video.

![Colour bars, a grey ramp and a white box on black, received over a satellite link just below threshold: short white and black horizontal streaks scattered over the picture, black ones on the white box and white ones on the black, a few whole lines a shade brighter or darker where the clamp caught a click on the porch](docs/hero.png)

<sub>One frame rendered by `dltest`, the offline harness, rather than captured from
Resolume. The test card at CNR 7.5 dB, just under the knee, with the defaults
otherwise: PAL, 13.5 MHz/V, a 27 MHz IF, Clamp Good.</sub>

<!-- downloads:start -->

## Download

**[v0.1.1](https://github.com/stoatworks-labs/downlink/releases/tag/v0.1.1)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`downlink-0.1.1-macos-universal.dmg`](https://github.com/stoatworks-labs/downlink/releases/download/v0.1.1/downlink-0.1.1-macos-universal.dmg) | 285 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`downlink-macos-universal.zip`](https://github.com/stoatworks-labs/downlink/releases/latest/download/downlink-macos-universal.zip) | 238 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`downlink-0.1.1-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/downlink/releases/download/v0.1.1/downlink-0.1.1-windows-x86_64-setup.exe) | 274 KB |
| x64 · .zip archive | [`downlink-windows-x86_64.zip`](https://github.com/stoatworks-labs/downlink/releases/latest/download/downlink-windows-x86_64.zip) | 149 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/downlink/releases](https://github.com/stoatworks-labs/downlink/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## The one idea

Analogue satellite TV sent its composite video as *frequency modulation* of a
carrier, because FM trades bandwidth for noise. The catch is that the trade has a
cliff. Above the FM threshold the picture is clean, with a little fine coloured
grain. Below it the discriminator starts throwing *clicks*: whenever the noise swings
the received phasor around the origin, the demodulated phase jumps by a whole cycle.
Each click is a short impulse, smeared by the de-emphasis and the video lowpass into
a horizontal streak. Those are the *sparklies* that a dish slightly off-pointing, or a
rain fade, used to fill the picture with.

The plugin builds the link, **PAL → pre-emphasis → FM carrier with energy dispersal →
noisy channel → Gaussian IF → discriminator → lowpass → de-emphasis → clamp → PAL
decoder**, on the GPU, per sample, in parallel. The discriminator runs at 283.75 MHz,
sixteen times the video rate. What reaches the screen is whatever the receiver made
of it.

## What falls out

Nothing here is drawn on. It all comes out of the link:

- **Fine coloured grain above threshold.** FM noise rises with frequency, so after the
  de-emphasis its worst lands at the top of the video band, on the chroma subcarrier,
  and the PAL decoder turns it into colour.
- **Output SNR tracks CNR one-for-one**, 20.6 dB above it at the defaults, then
  collapses: from the knee (8.7 dB CNR here) to 3 dB under it the picture loses 9.7 dB.
- **Sparklies, at Rice's rate.** A few dozen a field at the default 9 dB, thousands at
  4 dB, a handful at 10.
- **Black sparklies on white, white ones on black.** A bright picture holds the carrier
  off the IF's centre, and the extra clicks are all of the sign that pulls it back:
  Rice's modulation term.
- **Whole lines jumping.** A keyed clamp that happens to sample a click on the back
  porch lifts or drops the entire line.
- **The picture rocking.** The uplink sweeps its carrier with a 25 Hz triangle (energy
  dispersal). `Clamp` Good takes it off every line; Slow lags it and the picture
  flickers field against field; Off leaves it all, and the brightness rocks by most of
  its range at the field rate.
- **Threshold extension.** `Demodulator` Threshold Ext. narrows the noise the
  discriminator sees by 3 dB, and the knee drops by 3.9.
- **Rain and music.** `Rain Fade` takes dB off the link; `Audio Fade` does it by the
  level of the audio routed in.

### The honest limit

There's only one receiver design. The IF is Gaussian rather than any particular SAW
filter, and threshold extension is an ideal tracking filter rather than a PLL, so it
has no modulation term. The decoder's colour reference is perfect: there's no burst,
so there's no hue error from noise on it. The discriminator is sampled, and a sampled
discriminator misses clicks that come and go within a sample (3.6% of Rice's rate at
4 dB, 11% at 10 dB), which the harness predicts exactly. Component mode is three
separate carriers, an idealised MAC. Nobody's measured how Resolume lays out its 64
FFT bins, so `Audio Fade` reads their total level and nothing else.

[![Downlink — analogue FM satellite TV, sparklies and all, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=kTOMrJFzvEs)

*[Watch it](https://www.youtube.com/watch?v=kTOMrJFzvEs) (49 seconds): CNR falling
through the FM threshold until the discriminator clicks, white streaks on black and dark
ones on a bright picture, Threshold Ext. moving the knee down, Audio Fade driven by a kick,
Video Bandwidth taking the PAL colour away, and Component mode's coloured clicks. It's all
the plugin's own output. An FFGL plugin doesn't have a window to film, so the footage
comes from this repo's offline harness (`dltest --pipe`, driven by a cue sheet) rather
than a screen, and the clips are Resolume's bundled demo media.*

## Controls

| Group | |
| --- | --- |
| **Uplink** | Deviation (4–24 MHz/V at the pre-emphasis crossover), Dispersal (0–8 MHz p-p), Pre-emphasis On (CCIR 405). |
| **Link** | CNR (0–25 dB in the IF), Rain Fade (0–10 dB), Audio Fade (up to 12 dB at full level), IF Bandwidth (18–36 MHz), Noise Seed. |
| **Receiver** | Demodulator (Discriminator, Threshold Ext.), Clamp (Off, Slow, Good), De-emphasis On, Video Bandwidth (2–6 MHz). |
| **Signal** | Composite (PAL, Component), Mix. |

The defaults are a full-transponder PAL link a little under par: 13.5 MHz/V, 2 MHz of
dispersal, a 27 MHz IF, 9 dB CNR, a good clamp. The picture's clean apart from a few
dozen sparklies a field. Pull CNR down 2 dB and they take over.

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the effect's panel) has
six for SW Downlink. Downlink has no Preset control of its own, so all six live only in that
menu. Each one is the default link with a change or two:

- **Clean Feed**: CNR 12.5 dB, above the knee. Fine coloured grain and no sparklies.
- **Sparklies**: CNR 7.5 dB, the classic marginal dish.
- **Storm**: CNR 5 dB through a wider 31.5 MHz IF. The picture torn into streaks.
- **Threshold Extension**: CNR 6.5 dB with Demodulator on Threshold Ext. Almost clean, where
  the plain discriminator would be full of sparklies.
- **Component Sparklies**: CNR 7 dB with Composite on Component, so the sparklies come out
  coloured. It costs about twice the GPU time.
- **Cheap Receiver (flicker)**: CNR 8 dB with Clamp on Slow. **The whole frame lifts and
  drops at the field rate**: treat it as you would a strobe on a big screen. The name says
  so on purpose.

There's nothing to install: the first time Arena or Avenue loads the effect, it writes them
into `Documents/Resolume Arena/Presets/Video Effects/SW Downlink/` (Avenue's own folder in
Avenue) before Resolume reads that folder. Loaded anywhere but Resolume, it writes nothing.
They set the uplink, the link's CNR and IF and the receiver, and leave Mix, Rain Fade, Audio
Fade, Audio, Noise Seed and Arena's Opacity alone: Rain Fade and Audio Fade are for riding on
top of a preset, and the seed is what keeps two layers' noise apart. Downlink only replaces a
preset it wrote and you haven't changed: edit one and yours stays, delete one and it stays
gone. Delete the `SW Downlink` folder to get all six back, or set
`STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Status

**v0.1.1, and still early days.** v0.1.0 came out on 23 September 2026. v0.1.1 adds the
presets above, and:

- Adding SW Downlink no longer runs a shell command while Resolume creates the effect (about
  6 ms, on the thread where Arena is tearing down the previous instance). The log folder is
  made the first time there is something to log, and a home folder with an apostrophe in its
  name no longer loses the log.
- SW Downlink hands Resolume's OpenGL state back exactly as it found it, and draws its own
  passes with blending, culling and scissoring off, whatever the host left on. No symptom has
  been reported in Arena; this is a precaution, proven in the harness.
- For the first few frames after the effect is added, the preview and the output could show
  different noise. They now agree.

### Measured offline, on macOS

`tools/verify.sh` passes on my Mac (M4 Max, macOS 26.4) against a fresh
universal Release build, running every check at two rasters, 320×180 and
1280×720. Here's what that shows, in numbers:

| check | result |
| --- | --- |
| `--emphasis` | both networks within **0.019 dB** of ITU-R F.405-1's 625-line curve from 0.01 to 5 MHz (its tolerance is 0.10–0.15 dB); pre- then de-emphasis flat to **0.018 dB** across 576 tones from 0.05 to 5.05 MHz (bound 0.021, the two networks' departures summed) |
| `--clicks` | on an unmodulated carrier, **9,115 / 3,407 / 2,031 / 257** clicks at 4 / 6 / 8 / 10 dB, counted in the discriminator's output, against the sampled discriminator's exact **8,983 / 3,378 / 1,975 / 257** (4σ Poisson: 381 / 234 / 179 / 64); at 64× the sampling, **286,302 /s** against Rice's continuous-time **286,665 /s** |
| `--polarity` | near white, positive to negative clicks **0.279** against **0.268** at 6 dB and **0.198** against **0.200** at 8 dB (tolerance 0.030, 0.027) |
| `--threshold` | SNR − CNR measured within **0.08 dB** of the chain's own **20.59 dB** from 14 to 23 dB, **1.007 dB per dB**; the knee at **8.71 dB** against **8.57** (tolerance 0.59, derived from the model's two approximations); Threshold Ext.'s knee at 4.87 against 4.67, moved **3.84 dB** against **3.90** |
| `--dispersal` | with Clamp Off every pixel of a flat grey within **1.8e-5** of the triangle (tolerance 1.1e-4); Slow within 6.0e-4 of a first-order lag (tolerance 1.35e-3); Good within 1.4e-6, its residual 1.7e-3 under the 2.1e-3 per-line bound |
| `--identity` | a noiseless component link returns four saturated quadrants to the same 8-bit code (worst 0; one code allowed) away from the edges |
| `--seed`, `--resize` | the noise is bit-identical for a seed and field, and at both rasters; another seed or field differs; a resize mid-run leaves nothing behind |
| `--construct` | from v0.1.1: twenty constructions, the slowest under 2 ms (17–166 µs here; v0.1.0's first took 5.5–6.2 ms), creating no folder; a log folder with a quote in its name is made by the first line logged, after the build line |
| `--glstate` | from v0.1.1: a host state as far from the default as a host could make it (blending, culling, a scissor, depth, a program and buffers bound, textures on eight units with unit 5 active, a pixel-unpack buffer, odd pixel-store values, a clear colour) comes back unchanged after InitGL and two frames, and the second frame is the picture a default state gives, byte for byte. Under v0.1.0, 209,555 of 230,400 bytes differed at 320×180, and with an unpack buffer bound every buffer allocation failed |
| `--hostclock` | from v0.1.1: on a millisecond clock and on a seconds one, with no unit declared, each instant drawn three times as Resolume does: the vote settles at instant 4 on the host's unit, every instant after shows the field the host's time names, and the three draws of each instant are byte-identical. Under v0.1.0, 5 to 8 of the 8 repeat draws before the vote settled showed a different picture, and none after |
| Arena presets | from v0.1.1: the preset XML compiled into the plugin is exactly what `presets/arena.json` says |
| `--negative` | eight broken models, each failing the check that should catch it: a float clock, a pre-emphasis pole off F.405, a linearised discriminator (no clicks), the noise rotated the wrong way, the Slow clamp's time constant skipped, a de-emphasis pole off, a receiver wrong about the deviation (twice) |
| mutation | one character of the shipped link shader (`1.0 + m.x` to `1.0 - m.x`, which reflects the noise) was caught by `--polarity` alone, at both rasters, then reverted |
| `tools/sweep.py` | all **14** swept controls measurably change the picture |
| shaders | all 12 compile through `glslc`, not merely through Apple's driver |
| the bundle | universal (`x86_64 arm64`), exports `plugMain`, ad-hoc signs; `oxbow` reports `SW Downlink` / `DL01` / `effect` and renders 120 frames through `plugMain` |

Render cost at the defaults, best of three runs of 30 frames after a warm-up,
`glFinish` both sides, on a GPU that was busy with other builds:

| | PAL ms/frame | % of a 60fps frame | Component ms/frame |
| --- | --- | --- | --- |
| 1280×720 | 3.1 | 18.5% | 5.8 |
| 1920×1080 | 3.2 | 19.0% | 5.9 |
| 3840×2160 | 3.7 | 22.3% | 6.5 |

The link runs at its own raster whatever the output size, so the output size hardly
matters, and the numbers move about with whatever else the GPU was doing. The
discriminator is most of it (1.5 ms by timer query for PAL, 4.2 ms for Component's
three carriers). These are macOS figures only.

### In Resolume, on Windows

**Resolume Arena 7.27.1** (win-lab, Mesa llvmpipe, no GPU, 2026-09-24): a CI build of
v0.1.0 loads from Extra Effects, registers as `SW Downlink` / `DL01` / effect, all 21
host controls match the declaration in name, order, type, range and default, it
renders, and Arena's log stays clean: 9 of 9 of the fleet gate's checks. 11 controls
moved the picture, 2 of them under a precondition. Deviation, Dispersal and IF
Bandwidth read inconclusive, because the link's noise changes every frame, and the
two audio controls, Audio and Audio Fade, couldn't be tested, because win-lab has no
sound device. Software rendering says nothing about a GPU or about speed.

v0.1.1 on Windows: this release's build passed the same gate (Arena 7.27.1, software rendering): all 21 controls as declared, 12 shown moving the picture, the two audio controls skipped, and all 6 presets listed and recalled exactly.

### In Resolume, on macOS

**Resolume Arena 7.29**: v0.1.1 loads, and every one of the six presets is
listed under SW Downlink and recalls exactly the values `presets/arena.json` asks for, read
back through Arena's REST API. Each was drawn there as a still; none was watched moving.
That's all Resolume has checked on a Mac.

### Not established

Apart from that preset check, everything above the Windows section was compiled, rendered
and measured offline against the real plugin class in a headless CGL context, plus an
`oxbow` load. Still untested:

- how 15 controls in four groups, one of them the audio input, look in Arena's
  inspector on a Mac
- whether 3 ms of GPU (6 for Component) is comfortable beside other effects on a
  show machine
- what Resolume's FFT bins are, and so how hard `Audio Fade` bites
- what the host's real clock does over a long session

The coloured grain falls out of the chain and you can see it, but no check measures
the noise spectrum's shape. It hasn't been used on a show, and there's no OpenFX
port. The [browser demo](https://downlink-demo.stoatworks-labs.com/) runs the
plugin's own ten shaders, but the link's CPU half (the filter design, the noise
statistics, the per-row dispersal table and the clock) is a hand port to JavaScript
that only a reader checks, and a browser has no audio, so Audio Fade does nothing
there.

The [user guide](docs/USER-GUIDE.md) covers every control, what it does and why.

## Build

You'll need CMake 3.15+, a C++17 compiler and the FFGL SDK submodule.

```bash
git clone --recursive https://github.com/stoatworks-labs/downlink
cd downlink
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
cmake --install build     # into ~/Documents/Resolume Arena/Extra Effects
```

macOS builds are universal (Apple Silicon + Intel) by default. Add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a quicker dev build. Windows needs GLEW via
vcpkg.

## Building and testing

The offline harness renders the plugin class itself, headless, on a synthetic 60 fps
clock:

```bash
./build/dltest --out /tmp/frame.png --size 1920x1080   # the test card, received
./build/dltest --list                                  # every control, kind and default
./build/dltest --offline                               # everything that needs no GL
./build/dltest --emphasis --clicks --polarity          # the link
./build/dltest --threshold --dispersal --identity
./build/dltest --seed --resize --size 320x180          # the picture, at another raster
./build/dltest --glstate --hostclock                   # what a host needs: its GL state, its clock
./build/dltest --negative                              # and the checks can fail
./build/dltest --bench                                 # 720p to 4K, and per pass
python3 tools/sweep.py                                 # no control is silently dead
tools/verify.sh                                        # all of it, on a fresh universal build
```

Every check takes `--size`, so run them at 320×180 as well as whatever raster you care
about. `--pipe` takes raw RGBA frames on stdin and writes them to stdout, with an
optional cue sheet, for rendering footage through the plugin's own shaders.

The presets in Resolume's menu are written down by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit (stoatworks-backend/resolume-presets),
turns that into the XML under `presets/arena/`, which is committed and compiled into the
plugin, and `tools/verify.sh` checks the XML is still what the JSON says.

See [`CLAUDE.md`](CLAUDE.md) for the full command reference and
[`AGENTS.md`](AGENTS.md) for the model, the derivation and the traps.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT — see [LICENSE](LICENSE).
