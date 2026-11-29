# gaffer

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The lens is checked numerically by an
> offline harness that drives the real plugin code without a host: the discs that come out are
> measured against an independent C++ implementation of the circle of confusion, and both nulls
> are exact to the byte. In Resolume it's only been driven through Arena's REST API, never
> watched in a show; the only OpenFX host it's rendered in is Resolve's Fusion page, and no
> audio has ever reached it. Check it in your own rig before you trust it in a show. The details are under
> [Status](#status).

A simulated lens on a depth map, with the music holding the camera. It's an
[FFGL](https://github.com/resolume/ffgl) effect for [Resolume](https://resolume.com) Arena
and Avenue, and an [OpenFX](https://openeffects.org) effect for DaVinci Resolve, Nuke, Natron
and Vegas. You get shallow depth of field, a focus puller, and a camera rig that rattles
every time the kick drum hits.

The [project page](https://stoatworks-labs.com/software/gaffer/) has the downloads, the [user guide](https://stoatworks-labs.com/software/gaffer/guide/), the video and the [browser demo](https://gaffer-demo.stoatworks-labs.com/).

![The gaffer browser demo: the synthetic scene through the lens, with the plugin's lens, depth and rig parameters beside it](docs/screenshots/gaffer-demo.png)

<sub>That's the browser demo rather than the plugin: gaffer's own GLSL ported to WebGL2 and running on a scene the page generates, with the same maths as the plugin and the OpenFX build's lens, depth and rig controls on the right (a Tempo and a Kick stand in for audio). It isn't a Resolume capture.</sub>

[![gaffer — depth of field with a rig that rings, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=XUdCae0fhRU)

*[Watch it](https://www.youtube.com/watch?v=XUdCae0fhRU) (55 seconds): the aperture opening and the focal plane sliding out to the corners, a flat field of highlights brought back as discs and then into focus, Luma depth with the plane crossing the lights, Pull racking on the bar with Breathing up, Sweep and Stutter, the rig rung by a synthetic kick on a heavy tripod and a light head, Damping and Roll, and Aperture and Breathing to zero: the pinhole, with the clip untouched. Rendered by the plugin's own harness over Resolume's bundled demo clips rather than captured from Resolume.*

<!-- downloads:start -->

## Download

**[v0.1.5](https://github.com/stoatworks-labs/gaffer/releases/tag/v0.1.5)** — prebuilt for macOS, Windows and Linux. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`gaffer-0.1.5-macos-universal.dmg`](https://github.com/stoatworks-labs/gaffer/releases/download/v0.1.5/gaffer-0.1.5-macos-universal.dmg) | 230 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`gaffer-macos-universal.zip`](https://github.com/stoatworks-labs/gaffer/releases/latest/download/gaffer-macos-universal.zip) | 190 KB |
| Universal (Apple Silicon + Intel) · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`gaffer-ofx-macos-universal.zip`](https://github.com/stoatworks-labs/gaffer/releases/latest/download/gaffer-ofx-macos-universal.zip) | 268 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`gaffer-0.1.5-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/gaffer/releases/download/v0.1.5/gaffer-0.1.5-windows-x86_64-setup.exe) | 227 KB |
| x64 · .zip archive | [`gaffer-windows-x86_64.zip`](https://github.com/stoatworks-labs/gaffer/releases/latest/download/gaffer-windows-x86_64.zip) | 119 KB |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`gaffer-ofx-windows-x86_64.zip`](https://github.com/stoatworks-labs/gaffer/releases/latest/download/gaffer-ofx-windows-x86_64.zip) | 80 KB |

</details>

<details>
<summary><b>Linux</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`gaffer-ofx-linux-x86_64.zip`](https://github.com/stoatworks-labs/gaffer/releases/latest/download/gaffer-ofx-linux-x86_64.zip) | 737 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/gaffer/releases](https://github.com/stoatworks-labs/gaffer/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## What it does

One plane of the picture is sharp and everything else is a disc, sized by how far it is
from that plane. Then two things move it.

**The rattle.** A camera in front of a loud PA doesn't shake in time with the music. It
shakes like a camera: the pressure hits an assembly with a mass and a stiffness of its own,
which answers at *its* frequency and carries on answering after the hit's gone. That's what
the rig here is: four damped oscillators, one per axis, driven by the arrival of the bass
rather than its level, so a kick rings it and a drone doesn't move it. The lens elements are
part of the same assembly, so the frame moves and the focus comes off at the same time.

**The rack.** A focus puller with two marks taped on the barrel:

- **Follow**: the Focus control is where you're *pointing*, and the hand takes time to get
  there. Animate Focus in the host and the lens lags, because a focus puller can't teleport
  and neither can this.
- **Pull**: a rack from one mark to the other on a cue (the bar line, a button, or the kick
  drum).
- **Sweep**: the hand never stops. Slow, it's a searching focus; fast, it's the frame polling
  through every plane in the picture several times a second.
- **Stutter**: a new plane on every cue. Focus as a rhythm part.

The depth comes from one of five places, and they're different things rather than five
settings of one. **Radial** makes up a field and works on any clip at all. **Luma** and
**Alpha** read one out of the picture's own channels. **Split H** and **Split V** read it out
of the other half of a double-width or double-height frame, the only one of the five that can
carry a real, independent depth pass at full resolution.

## Install

**macOS.** Copy `Gaffer.bundle` into

```
~/Documents/Resolume Arena/Extra Effects/
```

(or `Extra Effects` beside `Resolume Avenue`). Restart Resolume and the effect
shows up under Effects as **SW Gaffer**.

macOS artefacts are Developer ID-signed and notarised, so they open without a warning. The
Windows ones are unsigned and SmartScreen will object once;
[docs/UNSIGNED.md](docs/UNSIGNED.md) has the details.

**Windows.** Copy `Gaffer.dll` into

```
%USERPROFILE%\Documents\Resolume Arena\Extra Effects\
```

**OpenFX** (Resolve, Nuke, Natron, Vegas). Copy `Gaffer.ofx.bundle` into
`/Library/OFX/Plugins` (macOS) or `C:\Program Files\Common Files\OFX\Plugins`
(Windows). It shows up under **Stoatworks**.

**Resolve's Fusion page reports the frame rate on the effect but not on its clips.**
The first OpenFX builds read a clip's rate, which Fusion leaves out, and failed every
render there. Now Gaffer asks the output clip, then the source clip, then the effect, so in
Fusion the rack, the Tempo and the Kick run at the timeline's own rate (checked at 24 and
25 fps). It only assumes 24 fps, Resolve's default timeline rate, where a host doesn't report
a rate at all.

## Controls

### Lens

| Control | What it does |
| --- | --- |
| **Focus** | Which depth is sharp. 1 is the nearest surface, 0 the furthest. With the Rack running, this is mark A. |
| **Aperture** | How shallow the depth of field is. Zero is a pinhole, and a pinhole is the null. |
| **Focal Length** | How much the lens cares where it is focused. At zero it is a long lens a long way off and neither the depth of field nor the framing changes as it racks; at the top it is close-focus, where both do — dramatically. |
| **Blades** | The shape of the iris, which is the shape an out-of-focus highlight takes. Round, or 5 to 9. |
| **Rotation** | Which way the iris points. Nothing to do on a round one. |
| **Highlight** | How much an out-of-focus highlight blooms. The gather averages with a power mean rather than a plain one, so a bright thing comes back as a distinct disc instead of a smear. Zero is exactly a plain average, which is the only setting that conserves light; the reason the default is not zero is that film has headroom an 8-bit clip does not. |
| **Breathing** | How much the frame creeps as the focus racks. Real lenses vary from almost none to a lot; the physical amount is at 1. |

### Depth

| Control | What it does |
| --- | --- |
| **Depth** | Radial, Luma, Alpha, Split H or Split V. See above. |
| **Depth Gain** | How much depth the scene has, signed. A quarter of the way up is flat — one distance, one uniform blur — and below that the field inverts, which is what a depth map authored the other way up needs. |
| **Falloff** | Gamma on the depth field: where between the near and far ends most of the scene sits. |
| **Smooth** | Blurs the depth field, not the picture. Nothing in Radial, which is already smooth; on a real depth map it is what stops a hard depth step reading as a cut-out. |

### Rack

| Control | What it does |
| --- | --- |
| **Rack** | Off, Follow, Pull, Sweep or Stutter. |
| **Mark B** | The other mark on the barrel. Focus is mark A. |
| **Speed** | How long a full-barrel move takes: 30 ms to 5 seconds. |
| **Rate** | The cue rate when Sync is not counting bars. Reaches 24 a second, which is what Sweep's fast end is for. |
| **Sync** | What the cues are counted in: Manual, Free, 4 Bars down to 1/16. Manual takes no cues at all in Pull and Stutter — only the button and the music — and runs free at Rate in Sweep. |
| **Ease** | 0 is a motor, 1 is a hand. Real pulls are nearer 1. |
| **Pull** | Fires a cue now. |

### Rattle

| Control | What it does |
| --- | --- |
| **Audio** | The spectrum. Resolume draws this as its audio-source picker. |
| **Drive** | How hard the music shakes the rig. **Zero by default**, and zero is an exact null: the camera does not move at all. |
| **Band** | Which part of the spectrum: Full Range, Low, Mid or High. Low is the default, because this is a plugin about bass. |
| **Threshold** | How big a hit has to be to count. At the top, nothing does. |
| **Release** | How long a hit takes to die away. |
| **Shake** | How far the frame moves at full deflection. |
| **Roll** | How far it rotates: about eight degrees at the top. |
| **Resonance** | The rig's own frequency, 2 to 24 Hz. A heavy tripod on a solid floor is low; a light head on a hollow stage is high. |
| **Damping** | How quickly it settles. At the bottom, one hit rings for whole bars. |
| **Defocus** | How far a hit knocks the focal plane. The lens elements are part of the rig too. |

From v0.1.6 a repeated frame changes nothing. Resolume renders the same frame again for the
preview, the output and a thumbnail, and each of those used to advance the shake, the rack and
the audio envelope, so the rig ran faster while a panel was open.

### Output

| Control | What it does |
| --- | --- |
| **Edges** | What to show where a shake or a breath looks past the picture. |
| **Quality** | How many samples the gather takes: 16, 32, 64 or 128. It does not change the size of the blur or the shape of the bokeh, only how smoothly it is filled — and a small bright thing spread over a big disc is where the difference shows. |

### Presets

Ten, in one dropdown: three rigs (**Kick Rattle**, **Subwoofer**, **Cheap
Tripod**), five racks (**Rack A to B**, **Follow Focus**, **Focus Sweep**,
**Focus Strobe**, **Focus Stutter**), one that ties them together
(**Pull On Kick**: the rack fires on the bass and the camera shakes with it), and one that's
only about the iris (**Bokeh Balls**).

Presets leave the Depth group alone on purpose. Whether a clip carries a usable depth map,
in which channel and which way up, is a fact about the footage, not a look.

**Resolume's own preset menu** (the dropdown at the top of the effect's panel) has fourteen
from v0.1.6: the ten above, which also set the Preset control so the two agree, plus four the
control doesn't have. **Hi-Hat Shimmer** is a light, fast shake driven by the high band;
**Snare Pull** is a focus pull fired by the mid band (the snare) instead of the kick; **Slow
Sweep** is a slow focus sweep across four bars, round aperture; **Nine Blade Bokeh** is wide
open, nine blades, highlights up, no movement. There's nothing to install: the first time
Arena or Avenue loads gaffer, it writes them into `Documents/Resolume Arena/Presets/Video
Effects/SW Gaffer/` before Resolume reads that folder. They leave the Depth group (Depth,
Depth Gain, Falloff, Smooth), Rotation, Edges, Quality, the Audio routing and Arena's Opacity
alone. gaffer only replaces a preset it wrote and you haven't changed: edit one and yours
stays, delete one and it stays gone. Delete the folder to get them all back, or set
`STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Two things worth knowing

**Drive is zero out of the box.** With no audio routed nothing would move anyway, but with
audio routed and Drive up, dropping this on a layer would start shaking the frame before
you'd seen what it does to a still picture. Shake, Roll, Defocus and the rig itself are all
set to something useful, so turning up that one control is all it takes.

**A pinhole is exact.** Aperture at zero with Breathing at zero gives you the picture back
unchanged, byte for byte, and so does a frame with the focal plane exactly on a flat depth
field, with the whole gather running. Both are measured, not just asserted. The catch is
Breathing: it scales the frame with the focus even through a pinhole (1.0079 at the default
Focus 0.55 and Breathing 0.35), so Aperture on its own is only the null with Breathing at
zero or Focus at 0.5.

## Status

Checked offline:

| Check | Result |
| --- | --- |
| Bokeh radius vs `Lens.cpp`, 48 combinations | within 1.5 px, consistently ~0.5 px under (the coverage ramp) |
| Bokeh roundness, x against y | within 0.25 px |
| Light conserved through the lens | 1.0000 of the pinhole |
| Iris symmetry, 5/6/8/9 blades | n-fold signature 0.17 / 0.11 / 0.057 / 0.044, each ≥2× its nearest unrelated harmonic |
| Aperture-closed null | 0 of 921,600 bytes differ |
| Fully-focused null, gather running | 0 of 921,600 bytes differ |
| Follow never exceeds its travel speed | worst frame 0.020833 against a limit of 0.020833 |
| Bar-synced sweep, periodicity | 8.9e-16 |
| Stateless vs stateful rack (OpenFX vs FFGL) | 2.8e-17 over 5,700 frames |
| Rig bounded under 20,000 adversarial frames | never exceeds its travel limit |
| Rig rings at the declared frequency | 8.0 Hz measured against 8.0 declared |
| Drive at zero | exactly still, onsets still detected |
| Every preset × three host behaviours | all survive |
| 180 frames rendered once against three times each | same trace, same picture |
| Resolume's preset menu matches the Preset control | `tools/arena_presets_table.py --check`, and the preset kit's `build . --check` on the compiled-in XML |
| Dead controls | none of 30 |
| OpenFX under `ofxprobe` | loads, renders, both nulls exact, every preset byte-identical to its hand-set equivalent |
| Resolume Arena 7.29, macOS, through its REST API | loads, renders on a test picture, all 14 presets in Resolume's menu listed, recalled exactly and rendered |
| Resolume Arena 7.27.1, a Windows virtual machine with no graphics card (Mesa's software renderer), through its REST API, on the CI build | loads, all 37 controls listed as they should be, renders, every control one still can show changes the picture, Arena stays up, all 14 presets listed and recalled exactly |

What that **doesn't** cover:

- **Resolume has only driven it through its REST API.** It loads, renders and recalls its
  presets in Arena, but nobody has watched it in Arena's own window, on a real depth pass, or
  in a show.
- **In Resolve it's only been a Fusion tool.** v0.1.5 fixes the OpenFX build there (the
  earlier builds failed every render on the Fusion page), and the fix has rendered in a
  Fusion render job in Resolve Studio 21.1. The Edit and Color pages, Nuke, Natron and
  Vegas have never seen it.
- **No audio has ever reached it.** The FFT reader has only seen the harness's
  synthetic kick-and-hat. Whether Resolume's spectrum has the level the onset
  threshold assumes is the first thing to check.
- **It's never seen a real transport.** Every bar-synced mode is driven by a synthetic one.
- **No real depth pass has been through it.** Only a radial card, a luma
  checkerboard and a flat grey half-frame.
- **The Windows build has never been run.** It's compiled in CI and ships with every
  release; v0.1.5 is current.
- **Nothing has been timed.** Extreme is 128 taps, each with its own depth
  fetch, and each of those is a 5-tap when Smooth is up.

## Building

```bash
git clone --recursive https://github.com/stoatworks-labs/gaffer
cd gaffer
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build        # into Resolume's Extra Effects
```

macOS builds are universal (arm64 + x86_64) by default; add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a faster development build. Windows needs
GLEW, which arrives through `vcpkg.json`.

Everything you can check without a host, in about eight seconds:

```bash
tools/verify.sh
```

`AGENTS.md` explains the model and the traps. `CLAUDE.md` is the short command
reference.

## Licence

MIT — see [LICENSE](LICENSE). Third-party components in
[ATTRIBUTIONS.md](ATTRIBUTIONS.md).
