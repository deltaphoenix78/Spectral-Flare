# Spectral Flare

An effect for the MPC that splits the sound into frequency bands and gives every band its own delay time. On the screen
the bands are the rays of a sun: the longer the ray, the later that band arrives. Left half = left ear, right half =
right ear, low at the bottom, high at the top.

![The DELAY page](screenshots/sun.png)

Version 1.0.0. Needs MPC OS 3.10.1 or later. Tested on an MPC Live III with MPC OS 3.11.0. After an update, restart the MPC: it keeps
the old screens in memory until then.

## Install

1. On the MPC: Preferences > Enhancements (Beta) > turn on Enable Enhancements and External Plugin Support.
2. Download the zip from Releases, unzip it, and copy the folder "deltaphoenix78 - VST - Spectral Flare" into a "VST2 Plugins" folder on any drive of the MPC.
3. Restart the MPC. Spectral Flare is an insert effect.

On an MPC Sample (firmware 1.4.0 or later) it should load as Knob FX with six knobs; that has not been tried.

This repository holds the finished plugin only. The source is not public. Questions and bugs: open an issue.

## Pages

**DELAY**: the sun, the curves and all main settings.

| Control | What it does |
|---|---|
| Max Delay | 10 ms to 8 s: the time of the longest ray. Also by dragging the middle of the sun |
| Sync, Length, Grid | Sync on: Length sets the longest delay as a note value and every band is rounded to Grid. Rings mark the beats (bars from 6 beats up) |
| Feedback, Mix, Level | At 100 % Feedback the echoes stay |
| Spread | How different the right side's times are |
| Curve buttons | Which band waits how long |
| Freq Curve | Linked (clean) follows the main curve; any other choice gives the notes their own times: Amp Curve says when a band is loud, Freq Curve which moment's notes it plays, and the sound of that moment is also heard, softer, at its own time |
| Stereo | Mono In: left and right are mixed, then spread. True Stereo: each side keeps its own sound |
| Scale | Musical spaces the curves evenly in octaves, Linear evenly in Hz |
| FFT Size | 64 (grainy) to 2048 (smooth). Changing it restarts the echoes with a short fade |

**MODULATION** (keys F3 to F6): nine sources, each with a page of its own; press the key again for the next one. The first row holds the source's settings, the
other three how far it moves each target (-100 to 100 %). The sun shows the result, its core the source itself.

| Source | What it is |
|---|---|
| Orbit A, B | LFOs. Beat locks them to the song; on Free, Rate counts. Drift glides between random values, Steps jumps |
| Corona | Loudness of the input, or of the echoes |
| Helio | Pitch of single notes, about 50 Hz to 1.2 kHz. Center gives 0, Range away from it 100 %. Chords confuse it; it holds the last note it was sure of |
| Prism | Brightness, noisiness (Noise) or how much new sound arrives (Change) |
| Wind X, Y | Solar Wind: the two directions of a strange attractor (Clifford, De Jong, Henon, Ikeda, Duffing). Chaos bends its shape |
| Star A, B | Binary Star: the two arms of a double pendulum. Energy keeps it swinging, Kick lets hits in the sound push it |

| Target | At 100 % |
|---|---|
| Time | All times up to 4 times longer or shorter |
| Feedback, Spread, Mix | Added to the knob |
| Rotate | The curve turns once around the bands |
| Flare | All rays up to 3 times longer, or down to nothing |
| Ripple | The movement travels along the rays, low to high, in Ripple Time (FREQ page) |
| Level | Up 12 dB, down to silence |
| Lows, Low Mids, High Mids, Highs | A quarter of the rays longer or shorter |

**ECLIPSE**: four routes on which one source changes another's rate, size, speed, chaos or energy. By: a second source
opens and closes the route. Routes may go in circles. When Eclipse moves an Orbit's rate, the Orbit leaves the song's grid.

With Sync on, moved times still land on the Grid. The knobs keep their positions while modulation moves the sound.

**DRAW**: your own curve. Drag any ray outwards, anywhere along its length, or turn the Q-Links: 16 pairs of rays in four banks of four, lows first.
A tap selects a ray. The one touched or moved last is outlined, on the sun
and among the dials, and the middle of the sun shows its number and value; its group of four is tinted. This page shows
only the drawing: no lights, no modulation, and both sides alike whatever Spread is. The sound still has them all. Moving a ray switches the curve to Drawn. Copy Curve puts the curve you have now into the drawing. With Spread up, the
right ray of a pair gets shorter (three quarters at 100).

**FREQ** (press F1 again): the Freq Curve buttons, Ripple Time and Ray Lights. A ray lights up when its
bands get louder. Ray Lights off stops all moving pictures, if the screen slows the MPC down; the sound stays the same.

Built-in programs: Scatter, Original (all wet, both sides alike, evenly spaced in Hz), Rain Grid, Laser Drop, Low Bloom, Ping Combs, Smear, Spring,
and with modulation Solar Wind, Breathing Sun, Binary Drift, Pitch Bloom, Eclipse. Choosing a program also sets the drawing.

MPC Sample (Knob FX): Time, Feedback, Mix; with SHIFT: Amp Curve, Spread, Freq Curve.

## Good to know

- Turn the big encoder to change the selected control. Pushing it on a number opens a large knob, on an on/off switch it flips the switch, on a list it does nothing.
- Delay times land on the nearest frame: 6 ms steps at FFT 1024, 12 ms at 2048.
- The shortest possible echo is 29 ms at FFT 1024 and 58 ms at 2048. Longer times are exact, because that is taken off.
- Projects made with earlier versions load. Those that use a separate Freq Curve sound different from 0.2.2 and before.
- **Your presets' names**: the MPC does not tell a plugin what a preset is called, so the plugin looks for the preset's file on your drives
  (in "Plugin Presets") and shows its name, up to 24 letters, in the last program slot, "User Preset". It only reads, and can take a second or
  two after saving. Of two presets with the same settings it shows the newer one's name.
- CPU on an MPC Live III (0.2.2): the MPC's meter went from 12 % to 15 or 16 % with the heaviest settings. Memory: about 12 MB per instance.
- The picture is updated at most 10 times a second. The pictures take about 68 MB of the MPC's memory.
- A ray stands for many bands. With Random each band has its own time, and the ray shows one of them.

## Credits and licence

Inspired by the work of academic spectral delay pioneers like: John Gibson, David Kim-Boyle, Iain McCurdy and others.

Copyright (c) 2026-2027 deltaphoenix78. All rights reserved. Spectral Flare is free, but not open source. You may use it for
any music, also music you sell. Please do not sell the plugin, change it, or pass on changed copies. It comes as it is, without any warranty.

Spectral Flare is built with the MPC Plugin SDK, Copyright (c) 2026 inMusic Brands, Inc., under the MIT License:

> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.
