# I build Windows apps and web tools

I built [Codex Bridge](codex-bridge.md) to manage coding sessions from my phone, [A50 Control Center](a50-control-center.md) to tune my headset over USB, and [Lilt Voice](applications.md#lilt-voice) to dictate into the app I’m using.

[Desktop and web apps](applications.md) · [Creator tools](creator-tools.md)

## [Codex Bridge](codex-bridge.md)

**Rust · Tauri · React · TypeScript**

I can start work on my PC, close the terminal window, and follow the same conversation on my phone. If a task needs a decision, I can answer it there. If I need to see the result, I can open a live view of the app.

[![Codex Bridge shows three conversations, one running, one waiting for input and one saved](bridge.svg)](codex-bridge.md)

The hard part is keeping several conversations straight. Two sessions can have identical titles and share a project folder. Bridge checks which one is running, which task a correction belongs to, and whether each message reached its destination.

[How Bridge works](codex-bridge.md) · [ScreenView and Remote Desktop](codex-bridge.md#seeing-the-result-from-another-device) · [Project memory](codex-bridge.md#project-memory)

## [A50 Control Center](a50-control-center.md)

**C# · WPF · USB HID · Windows audio**

An independent editor for the Astro A50 Gen 4. I can shape a five-band EQ, compare it with live audio, adjust the microphone and stream mix, then read back the settings stored on the base station.

[![Five equalizer bands with separate draft, active and saved states](equalizer.svg)](a50-control-center.md#saving-a-preset)

[How a preset reaches the headset](a50-control-center.md#saving-a-preset) · [Listening and analysis](a50-control-center.md#listening-and-analysis)

## More tools I’ve built

- [Lilt Voice](applications.md#lilt-voice) follows the intended text field so a dictated sentence lands in the right place.
- [House Auditor](applications.md#house-auditor) brings aerial and street-level imagery together for property review.
- [Clipper](creator-tools.md#clipper) turns source clips into captioned vertical edits and checks the finished video.
- [Blender Reference Coach and Reference Scanner](creator-tools.md#blender-reference-coach-and-reference-scanner) help me compare a model with its reference views after each edit.

This portfolio contains project write-ups and diagrams. I keep the application source code private.
