---
status: idea
project: youtube
type: reference
author: junior
created: 2026-12-18
updated: 2026-12-18
---
# YouTube Channel Studio Direction Decision

> Draft, not confirmed. Recorded from Isaac's written brief of 2026-12-18; waiting for "lock it".

The repo becomes a reusable cinematic video studio for many topics, with Blender as the main 3D engine, and the Builder and Junior become optional legacy assets.

- **Decided by:** Isaac, in his brief of 2026-12-18 (not locked yet)
- **Context:** the two-character low-poly channel is no longer the main direction. The new visual reference is a realistic desert explainer with moving cameras, maps and diagrams.
- **Options considered:** keep Three.js in headless Chrome (EP001 worked, but it used the Intel graphics and can't reach this look); Blender with Python, coordinated by Node and FFmpeg (chosen); HyperFrames (left out until something needs it).
- **Why:** Blender gives realistic environments, uses the RTX 4050, and saves projects Isaac can open and edit.
- **Cost and risk:** free software. The laptop has 6 GB of video memory and 13.7 GB of RAM, so one render runs at a time and heavy scenes may not fit. Real scene render times are Unverified.
- **Replaces if locked:** [[YouTube Channel Renderer Decision]], and puts [[YouTube Channel AI Character Decision]] and [[YouTube Channel Audience Decision]] on hold as defaults.
- **Revisit when:** the desert prototype looks wrong, or takes too long to render on this laptop.
