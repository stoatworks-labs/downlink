# downlink

Analogue FM satellite television, as an FFGL **effect** for Resolume Arena/Avenue.
C++/GLSL, CMake MODULE → universal `.bundle` (macOS) + Windows `.dll`. MIT.

Read `AGENTS.md` before changing the link library in `source/Shaders.cpp`, anything
in `source/Link.*`, or any check's tolerance.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Universal (what ships): `cmake -B build-universal -DCMAKE_BUILD_TYPE=Release`
- Build: `cmake --build build --parallel`
- Install into Arena: `cmake --install build`. **Do not run this from a session.** It
  writes into `~/Documents/Resolume Arena/Extra Effects`.
- Render a frame offline: `./build/dltest --out /tmp/f.png --size 1920x1080`
- Set anything by name: `--set "CNR=0.3" --set "Clamp=0" --set "Composite=1"`
  (0..1 for sliders, the element index for options, the real value for Noise Seed)
- Other sources: `--source flat --level 128`, `--source quadrants`. A synthetic
  spectrum for Audio Fade: `--audio 1`
- List parameters, kinds, defaults and ranges: `./build/dltest --list`
- Footage through the real shaders — **`--pipe`**, raw RGBA frames in, raw RGBA frames
  out, with `--size WxH`, an optional `--script` of timed `frame Name Value` cues and
  `--audio L`:
  `ffmpeg … -f rawvideo -pix_fmt rgba - | ./build/dltest --pipe --size 1920x1080 [--script cues.txt] | ffmpeg …`
  A cue line is `frame  Parameter Name  value` (`#` starts a comment), in the same
  units as `--set`; `@audio` as the name cues the synthetic spectrum's level. Values
  interpolate linearly between a name's cues and hold before the first and after the
  last. Frame *n* is clocked at `n / 60` s, or `n / N` with `--fps N`. An unknown name exits 2 before any frame;
  a partial frame at EOF ends the stream with exit 0.
- Every shader the plugin compiles, as files: `./build/dltest --dump-shaders DIR`

## Verify
- The demo's shaders are still the plugin's: `python3 demo/tools/check_shaders.py`
- Everything: `tools/verify.sh` (a fresh universal build, the shaders through glslc,
  the offline checks, every GL check at 320x180 AND 1280x720 (`--glstate` and
  `--hostclock` among them), the pipe, the sweep, the bench, the bundle, the Arena
  presets; about three minutes on a quiet machine)
- The shaders alone: `tools/check-shaders.sh build/dltest` (needs `brew install shaderc`)
- F.405 met; pre- then de-emphasis flat: `./build/dltest --emphasis`
- Click counts against the sampled discriminator's exact rate, and Rice at 64x:
  `./build/dltest --clicks`
- More negative clicks near white: `./build/dltest --polarity`
- SNR = CNR + the FM improvement, the knee, threshold extension: `./build/dltest --threshold`
- The dispersal through each clamp, per pixel: `./build/dltest --dispersal`
- A clean link returns the input: `./build/dltest --identity`
- The noise is ( seed, field ) only: `./build/dltest --seed`
- A resize mid-run leaves nothing: `./build/dltest --resize`
- A host's GL state handed back as found (blend, cull, scissor, depth, program, buffers,
  eight texture units with unit 5 active, an unpack buffer, pixel store, clear colour),
  and none of it in the picture: `./build/dltest --glstate`
- No unit hook, Resolume's way: the vote settles on a millisecond and a seconds clock,
  each instant drawn three times byte-identical, a stopped clock: `./build/dltest --hostclock`
- The checks can fail: `./build/dltest --negative`
- The constructor takes microseconds (the slowest of 20 under 2 ms) and touches no disk;
  the first line logged makes the folder, through a quote: `./build/dltest --construct`.
  It must be the first construction in its process, so `main` runs it before any other
  mode; it is offline and opens `--offline`
- Everything with no GL (what CI runs first): `./build/dltest --offline`, 16 checks
  (`--construct --names --clock --emphasis-offline --rice --negative-offline`). CI's
  runner now holds the 2 ms construct limit too; watch for flakes there
- CI's GL step: add `--allow-no-gl`, which SKIPs loudly when there is no context
- Apple's software renderer on a Mac with a GPU: `DLTEST_RENDERER=software`. CI's runner
  falls back to it, and it is far too slow for the link: CI runs only `--emphasis
  --dispersal` rendered; every other GL check and the sweep run in `tools/verify.sh` only
- Quieter: `--quiet` prints failures and the summary only
- No dead controls: `python3 tools/sweep.py --binary build/dltest` (`--size WxH`, `--jobs N`)
- Render cost and per-pass GPU time: `./build/dltest --bench` (`--bench-frames N`)
- What a host sees: `~/Projects/resolume/oxbow/build/oxbow probe build-universal/Downlink.bundle`
- The Arena presets' XML is current: verify.sh's "Arena presets" step, which runs
  `arena_presets.py build . --check` (kit path overridable with `ARENA_PRESETS_KIT`;
  skipped loudly without the backend checkout)

## Arena presets
- Six, Arena-only (no Preset control): Clean Feed, Sparklies, Storm, Threshold
  Extension, Component Sparklies, Cheap Receiver (flicker). Ledger key `DL01`.
- `presets/arena.json` is **edited by hand**: values as Arena's REST API shows them
  (0..1 sliders, options by name, booleans true/false). Each preset writes all ten of
  Deviation, Dispersal, Pre-emphasis On, CNR, IF Bandwidth, Demodulator, Clamp,
  De-emphasis On, Video Bandwidth and Composite. `keep` = Mix, Rain Fade, Audio Fade,
  Audio, Noise Seed, Opacity.
- **Keep "(flicker)" in the last name.** Clamp Slow lifts and drops the whole frame at
  field rate, and the guide treats it like a strobe.
- Then `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  writes `presets/arena/**.xml`. Commit the XML: the build only embeds it
  (`cmake/ArenaPresets.cmake`). verify.sh's "Arena presets" step fails if it's stale.
- `presets/arena-schema.json` is `arena_presets.py harvest`, against a running Arena;
  redo it when a control changes. `check` and `shots` need Arena restarted on the new
  build (it reads the preset folder once, at startup).
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the kit's
  `sync.sh`; edit the master. The constructor calls `installBundled`, which writes only
  inside Arena/Avenue, once per process.

## Notes
- **The link is GPU code, per link sample, in parallel.** The link library
  (`DOWNLINK_LINK_LIBRARY` in `source/Shaders.cpp`) draws the noise in the carrier's own frame from local phase
  DIFFERENCES over the IF filter's half-length. Nothing is integrated along a line.
  Read the comment at its top before touching it.
- **The probe runs the plugin's library.** `kLinkShader` and `kLinkProbeShader` are one
  macro plus two mains; a change to the link changes both.
- **Scan row y is texel row y** in every signal buffer: row 0, the first line, is the
  TOP of the picture. Only `resample` and `output` flip.
- **Nothing absolute crosses from the host clock.** The field index is taken in double
  and only its parity and its low 32 bits (the noise key) reach GLSL; the dispersal is
  a per-row table of small numbers. Resolume's clock has been seen at 499,217 s.
- **Test hooks are always off in the plugin**: `Set*ForTest` on `Downlink`. They exist
  so `--negative` can break the model, not the check.
- **The Slow clamp's history is computed, not remembered**: 576 rows before row 0 come
  from the row table in closed form. The plugin keeps no picture between frames.
- **Until the unit vote settles (about 4 instants) the plugin runs on its own steady
  clock, held over repeat draws** (`kRepeatRaw 0.0005`, `kMaxRepeats 8`; more than 8 in
  a row is a stopped clock and it runs again). Read fresh on every call, Resolume's
  preview and output showed different fields. The demo carries the same change.
- **`HostGLState` (`source/GLState.h`)** wraps InitGL and ProcessOpenGL: saves the
  host's state, puts it back, and draws with blend, depth, cull and scissor off. A
  host-bound `GL_PIXEL_UNPACK_BUFFER` makes `glTexImage2D( nullptr )` read from that
  buffer, so every PassBuffer allocation failed and nothing drew: the guard unbinds it.
- **The constructor touches no disk.** `diag::init()` only arms the log; the first line
  logged makes the folder with mkdir(2). The log is armed once per process. Inside
  Arena/Avenue the first constructor does write the bundled presets, by design.
- **Audio Fade reads the total level only** (RMS of the bins): nobody has measured
  Resolume's 64 bins.
- **Parameter names must be unique**: `--set` and the sweep find them by name.
- `SetParamInfo` clamps a STANDARD default into 0..1, so every slider is 0..1 and
  `Controls.h` holds the units. Options are mapped by index.
- Override `SetTextParameter` to return FF_SUCCESS for the About block, or no host can
  instantiate the plugin at all.
- `downlink_core` is an OBJECT library, not STATIC: the plugin registers itself from a
  file-scope constructor nothing references by name.
- `FFGLScopedFBOBinding.h` is not in the umbrella header; include `<ffglex/FFGLScopedFBOBinding.h>`.
- macOS build must be universal. Verify with `lipo`, never the build log.
- FFGL id is `DL01`, display name `SW Downlink`.

## Not done yet
- **On macOS, Resolume has only checked the presets**: v0.1.1 in Arena 7.29, every
  preset listed and recalled exactly through REST (`arena_presets.py check`), and drawn
  as stills, not checked moving. Everything numeric is measured offline on macOS, plus
  an `oxbow` load. The Windows CI build of v0.1.0 passed the Arena gate
  9 of 9 on win-lab (Arena 7.27.1, llvmpipe) on 2026-09-24; Deviation, Dispersal and
  IF Bandwidth read inconclusive there, and Audio and Audio Fade went untested, because
  win-lab has no sound device. v0.1.1 on Windows: this release's build passed the same gate (Arena 7.27.1, software rendering): all 21 controls as declared, 12 shown moving the picture, the two audio controls skipped, and all 6 presets listed and recalled exactly.
- **The browser demo's CPU half is a port and nothing checks it.** `demo/plugin.js`
  re-implements `Link.cpp`, the conversions in `Controls.h` and `Downlink.cpp`'s
  `resolve()`, clock voting and uniforms in JavaScript. `check_shaders.py` covers the
  GLSL only. Change any of those and change the page by hand to match.
- No OpenFX port, no Preset control (the presets are Arena-only). The user guide is
  `docs/USER-GUIDE.md`; every claim in it is read from the code, so change both together.
- `StoatworksAbout.h` and `ATTRIBUTIONS.md` are generated by stoatworks-backend's
  `sync-about.py` and `sync-attributions.py`; edit the master lists there, not here.

## Browser demo

`demo/` is the page at **downlink-demo.stoatworks-labs.com**, deployed from
`wrangler.toml` in this repo with `cf-run npx wrangler deploy` — no build step; what is
committed is what is served. `demo/vendor/` is the shared kit from
`~/Projects/infrastructure/stoatworks-backend/resolume-demo/` (plus the support footer)
and is not a place to edit. The page has no audio; AGENTS.md, "The browser demo", says
what else it is not.

Verify a deploy **by content, never by status code** — a stale page answers a cheerful 200:

    curl -s 'https://downlink-demo.stoatworks-labs.com/?cb=1' | grep -o '<title>[^<]*'

## Diagnostics

`source/Diag.{h,cpp}`: a log file only, no crash handler (this runs inside Resolume).
A shader that will not compile is logged with the compiler's own message.

    ~/Library/Logs/downlink/downlink.YYYY-MM-DD.log        (macOS)
    %LOCALAPPDATA%\downlink\logs\downlink.YYYY-MM-DD.log   (Windows)
