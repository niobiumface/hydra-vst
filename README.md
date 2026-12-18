# Hydra

Polyphonic virtual analog synthesizer with a three-headed serpent in a cave as its interface: three oscillators per voice – the heads – morph from sine to pulse and sync, ring- and FM-modulate each other, with up to 16 unison voices each. Two filters per voice with nine types, sub, noise and feedback. SEVER cuts a head off but lets it keep modulating, REGROW grows a new one with a new sound. INIT plus 150 factory presets in six banks.

<img src="docs/screenshot.png" alt="Hydra plugin window" width="720">

Free VST3 instrument for Windows by [n-f.pro](https://n-f.pro/tools/hydra/). Requirements: Windows 10/11 x64; 64-bit DAW with VST3 instrument support or the Standalone x64 executable; Built with C++20 & JUCE.

## Download

| Version | Date | Files |
|---|---|---|
| [0.1.0](https://github.com/niobiumface/hydra-vst/releases/tag/v0.1.0) (latest) | 2026-11-18 | [Hydra-0.1.0-VST3.zip](https://github.com/niobiumface/hydra-vst/releases/download/v0.1.0/Hydra-0.1.0-VST3.zip) · [Hydra-0.1.0-Standalone.exe](https://github.com/niobiumface/hydra-vst/releases/download/v0.1.0/Hydra-0.1.0-Standalone.exe) |

Every version stays available: older builds are kept as releases here and under **Older versions** on the [n-f.pro page](https://n-f.pro/tools/hydra/). All downloads of n-f.pro are also collected in [nf-vst-downloads](https://github.com/niobiumface/nf-vst-downloads). Watch this repository (“Releases only”) to get notified about new versions.

## Install

```powershell
Expand-Archive .\Hydra-0.1.0-VST3.zip -DestinationPath .
Copy-Item ".\Hydra.vst3" "C:\Program Files\Common Files\VST3\" -Recurse
```

PowerShell as administrator, in the folder with the downloaded ZIP. Then rescan plugins in your DAW and load Hydra as an instrument.

Before installing, compare the SHA-256 checksum from the release notes: `Get-FileHash .\<file>` in PowerShell. Guide for all common DAWs: [Installing VST3 plugins on Windows](https://n-f.pro/blog/vst3-plugins-installieren/).

## License

GNU AGPL-3.0 – see [LICENSE](LICENSE).
