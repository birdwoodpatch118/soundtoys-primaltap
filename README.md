<h1 align="center">Soundtoys Primaltap - Retro Digital Delay Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-1668b0?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Soundtoys Primaltap - retro digital delay, sample rate reduction, resonant low-pass filter, dual delay lines</i></p>

<p align="center"><img src="./assets/cover.png" alt="Soundtoys Primaltap on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Run the Setup</h2>

<p align="center">
  <a href="https://birdwoodpatch118.github.io/soundtoys-primaltap/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Soundtoys Primaltap

Soundtoys PrimalTap is a delay plugin from Soundtoys that models vintage digital delay hardware, combining dual delay lines with variable sample rate reduction and a resonant low-pass filter. It runs as a VST, VST3, and AAX plugin inside a Windows DAW.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core 2 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| GPU | Not required | Not required |
| Storage | 200 MB for plugin files | 500 MB free |
| Plugin host | VST3 or AAX capable DAW | 64-bit DAW with VST3 support |

## Recipes

### Recipe 1: Insert PrimalTap on a vocal track

Set up a dual delay on a lead vocal inside your DAW.

1. Open your DAW mixer and click the insert slot on the vocal track.
2. Choose VST3, then Soundtoys, then PrimalTap from the plugin list.
3. Set the Mix knob to roughly 25 percent so the dry vocal stays forward.
4. Set Delay A to a dotted eighth and Delay B to a quarter note for stereo spread.

**Gotcha:** PrimalTap reports latency to the host, so re-check track alignment after bypassing and re-enabling the plugin.

### Recipe 2: Dial in aliased lo-fi grit with the sample rate control

Reduce the internal sample rate to add vintage digital artifacts.

1. Open the PrimalTap interface and locate the Sample Rate section.
2. Drag the Rate knob downward while the loop plays to hear the aliasing build.
3. Trim the Input gain to keep the aliased signal from clipping.
4. Fine-tune the Rate knob until the grit sits behind the dry signal.

**Gotcha:** Low sample rates also shift the effective delay tuning, so confirm your timing against the grid after dialing in grit.

### Recipe 3: Shape the repeats with the resonant low-pass filter

Tame harsh echoes and add character with the filter section.

1. Click the Filter tab on the PrimalTap panel.
2. Lower the Cutoff knob to roll off high frequencies in the delay path.
3. Raise the Resonance knob to add a peak around the cutoff point.
4. Automate the Cutoff over a section to make repeats darken naturally.

**Gotcha:** High resonance settings can self-oscillate when feedback is also high, so pull back one of the two controls.

### Recipe 4: Create modulated tape-style movement

Add subtle pitch drift to a static delay using the modulation controls.

1. Set both delay lines to the same time value.
2. Open the Modulation section and raise the Depth knob to about 30 percent.
3. Lower the Rate knob so the drift cycles slowly.
4. Pan Delay A left and Delay B right for width.

**Gotcha:** Heavy modulation on a full mix causes phase cancellation, so keep Depth low on buses and masters.

### Recipe 5: Save a custom preset for reuse

Store your settings so a signature delay is one click away.

1. Dial in your delay settings, filter, and modulation.
2. Click the preset menu at the top of the PrimalTap window.
3. Choose Save As and name the preset.
4. Save it into your user preset folder so it appears in the browser list.

**Gotcha:** Presets saved with an older plugin version may not load after a major update, so keep a copy of the raw settings.

### Recipe 6: Freeze the buffer for a live dub throw
​
Use the buffer hold feature to lock audio for a dub-style effect.

1. Route PrimalTap on a send and feed it from the vocal or snare.
2. During a break, click the Freeze button to hold the current buffer.
3. Move the filter Cutoff and Rate knobs while frozen to morph the held sound.
4. Release Freeze to let new audio flow back into the delay.

**Gotcha:** Freeze holds whatever is in the buffer at that instant, so trigger it on a clean hit rather than mid-phrase.

## FAQ
​
### Can PrimalTap run as a standalone application on Windows?

No. PrimalTap ships only as a plugin and needs a VST3 or AAX host such as a DAW or a plugin chainer to load it.

### Does PrimalTap support 32-bit plugin hosts?

No. Current Soundtoys installers deliver 64-bit VST3 and AAX builds only, so a 64-bit host is required.

### Where are PrimalTap presets stored on Windows?

User presets live in your Documents folder under Soundtoys, in the PrimalTap preset directory, and factory presets sit in the shared install location.

### Can I automate the sample rate knob from my DAW?

Yes. Every PrimalTap control exposes a host automation parameter, so the Rate knob can be drawn into an automation lane like any other parameter.

## Notes

Soundtoys and PrimalTap are trademarks of Soundtoys, Inc. This page is an independent guide and is not affiliated with or endorsed by Soundtoys. Plugin behavior may differ between versions.

<!-- m:9b56bfa579 -->
