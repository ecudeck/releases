# ECUDeck

ECUDeck is a desktop workbench for inspecting CAN frames, decoding signals with a DBC file, and diagnosing ECUs over UDS or DoIP. Start with the built-in simulator or connect a supported adapter.

## Install

- **macOS** — download the universal DMG or run `brew install --cask aleksskoz/tap/ecudeck`.
- **Windows** — install from the [Microsoft Store](https://apps.microsoft.com/detail/9MSMP6X1MGDP) or choose the x64 or ARM64 installer from GitHub.
- **Linux** — choose the DEB, RPM, or tar archive for your architecture.

[Download ECUDeck](https://ecudeck.com/download) · [Latest release and checksums](https://github.com/ecudeck/releases/releases/latest) · [Documentation](https://ecudeck.com/docs/) · [Release history](https://ecudeck.com/changelog)

## Trace Correlation compatibility in ECUDeck 0.1.8

The public EVSEDeck 0.7.0 release does not support Trace Correlation or TCEF. Two-way exchange was tested on macOS with a private EVSEDeck 0.8.0 QA build under the earlier feature name, AKStudio Connect.

After the rename, the original `window.json` and `can-marker.json` were checked against the current code and examples. TCEF still uses JSON version 1. The station window retained references 12 and 56. CAN marker #3 showed +2.500000001 s, shifted to +3.000000001 s with a +500 ms display offset, and returned to +2.500000001 s on reset. This follow-up checked file compatibility. The native two-app test was last run before the rename.
