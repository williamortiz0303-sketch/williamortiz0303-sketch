[Profile](README.md) / Applications

# Desktop and web apps

## Featured Windows apps

- [Codex Bridge](codex-bridge.md) lets me run several coding sessions on one PC and pick up the same work from a phone. I can [follow a task across devices](codex-bridge.md#one-task-across-two-devices), review changes and check the result in a live window.
- [A50 Control Center](a50-control-center.md) gives me a five-band equalizer, microphone settings and stream controls for the Astro A50 Gen 4. It reads the saved settings back from the base station after a change.

## Lilt Voice

**Python · PySide6 · Windows · Speech recognition**

Hold a shortcut to dictate, double-tap for hands-free recording, or select a passage and give a spoken editing instruction. A floating indicator shows when the microphone is listening. The main window can stay out of the way.

The tricky part is where the words land. Lilt tracks the intended text field and caret so I can glance at another window while talking. If it cannot confirm the destination, the result remains available in Recent. A writing pad gives longer passages a place to land before pasting.

## House Auditor

**Python · JavaScript · Maps and imagery**

A map-based workspace for inspecting exterior condition. I can review an area as a list on a phone, select a building on a map and compare street-level and aerial views. Separate queues keep paint wear and larger renovation candidates apart.

I use the imagery to review possible findings before making a judgment. A shadow, blocked view or outdated image can change how a surface looks.

## PC Builder

**React · Three.js · React Three Fiber**

An early 3D configurator study. It places a parts catalog beside an orbitable scene with a case, grid and component labels. I used it to explore how a 2D selector and a 3D view can share a screen.

## Developer utilities

**Python · SQLite · Command-line tooling**

- **Managed CLI Launcher** connects a visible terminal to a session that already has an owner and a recorded conversation ID. It was an earlier step toward the session management in Codex Bridge.
- **Codex and Claude orchestration experiments** use a local queue for tasks with explicit dependencies. A coordinator tracks which tasks can start, limits concurrency and keeps separate results for review. The two versions explore different ways to connect the queue to coding tools.

[Video, Blender and photo tools](creator-tools.md) · [Back to the profile](README.md)
