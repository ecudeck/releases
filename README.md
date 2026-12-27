# ECUDeck

ECUDeck is a desktop workbench for inspecting CAN frames, decoding signals with a DBC file, and diagnosing ECUs over UDS or DoIP. Start with the built-in simulator or connect a supported adapter.

## Install

- **macOS** — download the universal DMG or run `brew install --cask aleksskoz/tap/ecudeck`.
- **Windows** — install from the [Microsoft Store](https://apps.microsoft.com/detail/9MSMP6X1MGDP) or choose the x64 or ARM64 installer from GitHub.
- **Linux** — choose the DEB, RPM, or tar archive for your architecture.

[Download ECUDeck](https://ecudeck.com/download) · [Latest release and checksums](https://github.com/ecudeck/releases/releases/latest) · [Documentation](https://ecudeck.com/docs/) · [Release history](https://ecudeck.com/changelog)

## Trace Correlation compatibility in ECUDeck 0.1.8

[EVSEDeck 0.8.0](https://github.com/evsedeck/releases/releases/tag/v0.8.0) includes Trace Correlation (TCEF v1) in Free. In EVSEDeck, export a completed charging session’s time window. Open it alongside the CAN recording in ECUDeck and confirm the clocks share a time base. Select a CAN frame and export its marker to review it in EVSEDeck. [Download EVSEDeck](https://evsedeck.com/download).

Two-way exchange was tested on macOS with an EVSEDeck QA build. ECUDeck 0.1.8 on Windows and Ubuntu also opened the station window and exported CAN frame #3. EVSEDeck QA on macOS accepted both markers with distinct UUIDs and the original UTC timestamp intact. A +500 ms display adjustment moved the marker from +2.500000001 s to +3.000000001 s relative to the window start. Reset restored the original offset. This test covered EVSEDeck on macOS only.
