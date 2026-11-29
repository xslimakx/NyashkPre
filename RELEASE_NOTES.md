## NyashkPre 1.0.16

- The plugin now reports its latency (3 samples, from the 2x oversampler) to the DAW. It used to report 0: against a parallel copy of the same track (a send, a parallel bus) that made a comb filter above ~7 kHz.

## NyashkPre 1.0.15

- The spectrum on the TONE screen now shows the true level of peaks. Before, narrow peaks (a pure tone, harmonics) were drawn up to ~5 dB too low because of smoothing between neighbouring points, and up to another 1.4 dB was lost when a tone fell between FFT bins. Now a tone is shown at its own level within ±0.5 dB.

## NyashkPre 1.0.14

- The spectrum on the TONE screen is now smooth: a curve between the FFT bins instead of straight segments and corners.

## NyashkPre 1.0.13

- No more random crackles caused by other copies of the plugin: the audio thread took a global lock (left over from the screenshot demo mode) shared by all copies. When Bitwig processed several tracks in parallel, one audio thread could wait for another and miss its deadline. The check is now lock-free.

## NyashkPre 1.0.12

- Several copies of the plugin in one project now open instantly: before, the second window took up to 1.5 s to open, and closing any window blocked the DAW for up to 1 s (a window waited for every window of our plugins in the process to close, not just its own). Because of this the first window in Bitwig could disappear for a second.

## NyashkPre 1.0.11

- New buttons: the key sits in a recess in the panel, convex and matte; when switched on it glows from inside and the light falls softly on the panel around it (before, the glow was clipped by a rectangular frame).

## NyashkPre 1.0.10

- Scales, ticks, LEDs and labels are now anti-aliased (drawn 4 times larger and scaled down), with no jagged edges.
- Additive glow, like real LEDs: a soft halo and a bright core.
- Smooth animations: buttons light up and fade out, the LED rings glide after the knob, the rim around a knob fades in smoothly.
- Optimisation: the screen refreshes 30 times per second (Opto was 60), and the animations add no extra redraws.

## NyashkPre 1.0.9

- Design details: the knob pointer starts at the edge of the cap (like a real engraving), the side walls of the metal knobs catch the light, a thin rim glows around the knob you turn or hover, LED rings without extra ticks on the small knobs, peak-level marks on the LED scales, larger labels.

## NyashkPre 1.0.8

- New design: modern analog hardware. The case, knobs, buttons and screens are rendered as real physical objects: machined aluminium knobs with a knurled wall, three-layer shadows, anodised metal with scratches, dust and worn edges, backlit buttons, LED arcs around the knobs, glass over the screens.
- Knobs: drag up / down (Shift for fine), mouse wheel, double-click for the default value, right-click to type a number. The value is shown on hover.

## NyashkPre 1.0.7

- Oversampling is now flat up to 20 kHz at 44.1 kHz (a new polyphase half-band filter, images more than 100 dB down). Before, the top end was dulled at 44.1 kHz: −0.6 dB at 18 kHz and ≈ −5 dB at 20 kHz.
- Protection against NaN / inf from the host: one "broken" sample no longer breaks the plugin for good (before, the filters stayed stuck at NaN and the sound was gone until a restart).

## NyashkPre 1.0.6

- The Drive on / off fade is S-shaped (no corner at its start or end).

## NyashkPre 1.0.5

- **Parallel Mix fixed:** the dry part of the mix skipped the oversampling filters the saturated part goes through, so the two were out of phase in the highs - a 50 % mix with Drive on dipped 8 dB around 6 kHz. Both now take the same path; the mix is flat (within 0.01 dB) from 1 to 16 kHz.
- **Drive on / off without clicks:** turning Drive up from 0 or back to 0 switched between two different signal paths at once (a click and a jump in the top end). The path stays the same now and the saturation fades in / out over 10 ms.
- New behaviour tests: distortion rises steadily with Drive for every character (Tube up to ~5 %, Iron ~3.5 %, Clean ~2.3 % at -12 dBFS), the tone controls sound exactly like the drawn curve, Auto Level keeps the level within ~2 dB from 0 to +24 dB gain.

## NyashkPre 1.0.4

- Level scale shows a plain 0 instead of +0.

## NyashkPre 1.0.3

A vocal preamp again, not a fuzz.

- **Gentler, bounded saturation:** Drive now spans clean -> warm the way a vocal preamp does. At the defaults (Gain +6 dB, Drive 30 %, Tube) a voice at -12 dBFS gets ~2.7 % THD, mostly 2nd harmonic (was ~11 % with a strong 3rd); 100 % Drive on hot peaks stays bounded (was over 100 % THD on Tube - the curve folded over).
- **Tube:** a biased soft curve - smooth 2nd harmonic first, odd ones only when pushed.
- **Less harshness on S and breaths:** the top end (above ~4.5 kHz) goes into the saturation 6 dB quieter and is lifted back after it, so sibilants make far fewer gritty high harmonics; the tone is unchanged.
- **Auto Level** now takes the whole Gain back off at the output (was a bit over half), so Gain only decides how hard the stage is hit.

## NyashkPre 1.0.2

- **Alt-tab fix (Linux):** after alt-tab, minimising or covering the window, parts of the picture (backgrounds, knobs, images) could stay blank until something on them moved. The window is now drawn again in full whenever the system throws its contents away, and pictures are no longer lost while the window is hidden or a frame is skipped.
- Smoother images in the CPU renderer (used when Vulkan is not available): pictures drawn smaller than their real size, such as knobs and photos, are now scaled with mipmaps instead of picking single pixels, so they no longer look grainy or jagged.
- **Display fix:** the built-in CPU renderer (used when Vulkan is not available) drew pixels on the shared edges of triangles twice, which showed as brighter seams and specks in see-through fills (spectra, curves, bars). It now uses an exact fill rule like a GPU: every pixel is drawn once, without holes.
- The "harmonics vs signal" label no longer runs into the OUT meter.
- Value boxes have a small gap between them, and a value that would not fit its box is drawn smaller instead of running over the frame.
- Clicking a value box and pressing Enter no longer changes a value whose unit matters (for example "1.03 s" was read back as 1.03 ms).
- No more "-0.0" read-outs. (Warmth, Presence, Silk)
- New automatic test: every parameter's text is typed back over its whole range and must give the same value.

## NyashkPre 1.0.1

- **Live spectrum** behind the tone curve.
- **Live trace on the saturation curve:** the newest samples light up on the curve, so you see how hard the preamp is being driven.

## NyashkPre 1.0.0

First release. VST3 for Linux, Windows and macOS.
