[Profile](README.md) / Creator tools

# Tools for creators

I build tools for the review steps in creative work. With video, I want to check the exact frame where a cut lands. With a 3D model, I want to see what changed from the same camera angle.

## Clipper

**JavaScript · Node.js · FFmpeg**

I collect source clips, mark promising moments, arrange cuts on a timeline and edit captions for short vertical videos. I can keep different versions of the same edit for review.

An edit can look right in the timeline and still lose a frame or a piece of audio during export. Clipper checks the finished portrait video for duration, frame rate and audio continuity.

## Blender Reference Coach and Reference Scanner

**Blender · Python · NumPy**

I use these tools together to compare a model with drawings and reference views.

1. Lock the camera and frame the feature I’m working on.
2. Compare the projected outline with the reference. The scanner groups differences into regions so I can find the affected area.
3. Inspect the corresponding mesh in a shaded close-up. An outline can reveal a misplaced edge while hiding a missing socket or a gap between two parts.
4. Render the revision from the same angle and recheck neighboring parts before keeping the change.

## AI Photo CLI

**Python · Ollama · ComfyUI**

A local command-line experiment for editing one photo with an optional second reference. It turns an instruction and the image into an editing prompt, prepares a rendering workflow and saves the result separately.

[Explore Codex Bridge](codex-bridge.md) · [Desktop and web apps](applications.md) · [Back to the profile](README.md)
