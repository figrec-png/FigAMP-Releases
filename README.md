# FigAMP downloads

[FigAMP](https://figproaudio.com/) is a guitar amp simulator from Fig Pro Audio. The installers include a 14-day trial and support activation with a purchased license.

**[Download the latest version on GitHub](https://github.com/figrec-png/FigAMP-Releases/releases/latest)** · [Download from Moonbase](https://aldana-consulting-llc.moonbase.sh/download/figamp) · [Get a license](https://aldana-consulting-llc.moonbase.sh/buy/figamp)

## Choose your installer

Quit your DAW before installing. Under **Assets** on the release page, choose the file for your system.

| System | File ending | Includes |
| --- | --- | --- |
| macOS, Apple silicon and Intel | `-Mac.pkg` | Audio Unit, VST®3 and standalone app |
| Windows x64 | `-Windows-Setup.exe` | VST3 and standalone app |

The Mac installer is signed and notarized. **The Windows installer is unsigned.** Windows may show a SmartScreen warning. The release notes include SHA-256 checksums for both downloads.

GitHub generates two source archives automatically. They contain this guide only. The installers are the `.pkg` and `.exe` files.

## FigAMP 3.5.4

FigAMP now reports the saved **On** or **Off** position to your DAW when you reopen a session, even if automation sent a value between the two positions.

This update uses JUCE 9.0.7. The eight amp models, 103 factory presets and plugin IDs are unchanged from 3.5.3. Install over your current version and look for **FigAMP** under **Fig Pro Audio**. Your existing license still works.

### Record a rhythm and play lead

1. Open **Practice**. Leave **Keep amp** selected and press **Record**.
2. Play one or two bars and press **Stop** on the next downbeat. Press **Play loop** when you’re ready. **Stop & loop** starts playback immediately. You can record up to 30 seconds.
3. Choose another amp beside **Live guitar**. The rhythm keeps its original sound. Use **Lead mix** or set the two levels independently.

In the standalone app, **Space** stops the take and a second press plays it. **Restart** returns to the beginning. **Minimize** keeps playback running. Click **Practice** again to exit. **Stop** and **Save WAV** keep the dry take before you quit.

### Amp levels

**Matched Rig** loads the calibrated starting level and cabinet for each of the eight amps. **Head Only** keeps your settings. Use **Gain** to drive the preamp and **Master** to adjust the power stage. Existing sessions and user presets retain their original response. Choose a factory preset or Matched Rig to start from a calibrated level.

[Try a one-bar loop](https://figproaudio.com/guides/getting-started-with-figamp/#practice) · [Installation help](https://figproaudio.com/support.html)

## Rust in the Machine

FigAMP’s **103 factory presets** include three sounds from the song. Open the preset drawer and select **Rust in the Machine**.

- **Rust Machine Rhythm** uses Liquid 100, the Brit 73 preamp and a British 60W 4×12 cabinet.
- **Rust Machine Bends** pairs Black Panel with overdrive, a slow phaser and stereo shift.
- **Rust Machine Original** uses the original Liquid 100 voicing and the recording’s single-mic cabinet capture. The capture is built in.

For the original gain settings, unlock the sections and check **Match song levels** before each selection. Start with a low monitor level. Bends adds 7.1 dB of input gain. Normal browsing keeps your input and output settings.

## Getting started

Open FigAMP from the **Fig Pro Audio** plug-in list or start the standalone app. Select an amp and choose **Classic Tone** to load its matching cabinet and settings.

## Black Panel spring reverb and tremolo

Choose **Black Panel** and click **Classic Tone**. Turn off Delay and the Post FX reverb so you can hear the amp’s spring on its own.

1. Turn **Reverb** to **4.3**. Play a chord and mute the strings to hear the spring decay.
2. Switch on **Tremolo**. Set **Speed** to **4.2 Hz** and **Intensity** to **6.5**. Listen for the pulse in the reverb tail.
3. Flip **FET** next to Bright for more drive before the first tube. In Dual Amp, the FET input feeds both rigs.

[Compare all four sounds](https://figproaudio.com/#new35) · [First session guide](https://figproaudio.com/guides/getting-started-with-figamp/#vibroverb)

[Installation help and support](https://figproaudio.com/support.html)

A paid license covers two of your own computers. [Read the license terms](https://figproaudio.com/terms.html#license).

VST is a registered trademark of Steinberg Media Technologies GmbH.
