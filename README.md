# OpenAM-SP

Clean-room synthesizer plugin modeled on the Slim Phatty, pre-loaded with Alan Marcero's 100-patch Slim Phatty bank. No proprietary firmware or ROM files are required, and the plugin reads and writes native Slim Phatty SysEx dumps.

![OpenAM-SP front panel](docs/screenshots/preview.png)

[Download the latest release](https://github.com/alanmarcero/OpenAM-SP-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins at alanmarcero.com/plugins](https://alanmarcero.com/plugins)

## Beta status

All plugins in this collection are in beta. The Windows build is the main release target for now; macOS and Linux builds may lag behind. Behavior and layout can change between releases as the engine improves.

## Features

- Dual oscillators with continuous WAVE morphing (triangle through sawtooth and square to narrow pulse), OSC 2 FREQ, and hard SYNC.
- Mixer with OVERLOAD drive, 1-to-4-pole ladder filter, per-voice 12 dB/oct Butterworth high-pass filter (20 Hz to 4 kHz), filter and volume envelopes with smooth asymptotic release fade-outs through `-96.5 dB`, glide, 6-source modulation section, and arpeggiator.
- MONO mode like the hardware unit, or POLY mode from 4 to 24 voices in steps of 4, plus variable unison (2 to 24 voices) in OFF, MONO, and POLY modes with front-panel `ANALOG` button/readout, detune, stereo spread, and `Analog (60% detune)` default Unison Model (`Analog 60%` / `Analog Full` / `Classic` plus right-click `Body` & `Vintage` presets).
- Two-page panel: FRONT mirrors the Slim Phatty hardware face with four shared LED-ring encoders and a 16x2 LCD; EDIT gives every parameter its own control and readout. Both pages share a 37-key onscreen keyboard (C2-C5) with amber-backlit spring-return PITCH and latching MOD wheels.
- Pre-loaded with Alan Marcero's 100-patch Slim Phatty factory bank (OS 3.12), plus `.syx` import/export, MIDI PORTS for direct hardware SysEx transfers in any format, OS 3.1 14-bit MIDI CC support, and right-click Lock Param and CC mapping.

## Screenshots

Illuminated FRONT panel with active parameter selections and LCD readout:

![OpenAM-SP illuminated front panel](docs/screenshots/lit.png)

EDIT page with dedicated controls for every synthesis, filter, unison, and modulation parameter:

![OpenAM-SP EDIT page](docs/screenshots/edit.png)

## Formats and installation

Install automatically with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest), or download an archive from [Releases](https://github.com/alanmarcero/OpenAM-SP-releases/releases/latest) and copy the plugin bundle to your system folder:

| Platform | Formats | Standard plugin location |
|---|---|---|
| Windows | VST3, CLAP, Standalone | `C:\Program Files\Common Files\VST3\` and `C:\Program Files\Common Files\CLAP\` |
| macOS | VST3, AU, CLAP, Standalone | `~/Library/Audio/Plug-Ins/VST3/`, `~/Library/Audio/Plug-Ins/Components/` and `~/Library/Audio/Plug-Ins/CLAP/` |
| Linux | VST3, LV2, CLAP, Standalone | `~/.vst3/`, `~/.lv2/` and `~/.clap/` |

User `.syx` patches are read from `Documents/OpenAM-SP/Patches`, and exported banks are saved to `Documents/OpenAM-SP/Banks/`. Source code is available at [alanmarcero/OpenAM-SP](https://github.com/alanmarcero/OpenAM-SP).

## License and notice

Released under the Mozilla Public License 2.0 (MPL-2.0), continuing from KONSEQUENT 73. Bundled UI fonts (`Fira Sans` and `Jost`) use the SIL Open Font License 1.1.
