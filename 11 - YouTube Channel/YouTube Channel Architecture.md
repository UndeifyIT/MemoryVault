---
status: active
project: youtube
type: reference
author: junior
created: 2026-10-30
updated: 2026-12-18
---
# YouTube Channel Architecture

> Draft, not confirmed. The renderer is decided (see [[YouTube Channel Renderer Decision]]); the rest is Junior's proposal of 2026-10-30 and not locked.

**Proposed replacement (2026-12-18):** a Blender, Node and FFmpeg studio; see `docs/architecture/REPOSITORY_AUDIT.md` in the repo and [[YouTube Channel Studio Direction Decision]] (draft). What follows describes the old Three.js system.

How episodes get made: two characters and one set are built once in code with three.js, and each episode is a script and timeline that a Node pipeline renders frame by frame in headless Chrome and mixes into a vertical video.

- **Repo:** https://github.com/UndeifyLTD/U-Youtube_animated_Channel1 (default branch `main`). Moved to the Undeify organisation (was Isaac's personal `isaaCecurity` account); private (GitHub answers 404 to an unauthenticated request, checked 2026-11-01).
- **Library (built 2026-11-01, Junior for Tolu):** `lib/characters/builder.js` and `lib/characters/ai.js` (joint hierarchies, the bible's expression/gesture and state tables, deterministic idle motion), `lib/set/workspace.js` (desk, chair, laptop, walls, lights) and `lib/set/cameras.js` (anchor-relative shot machinery, not yet used by an episode). `lib/util.js` holds shared math (seeded hash, smootherstep, no `Math.random`, no clocks — `pose()` is a pure function of time, matching the skill's page contract). `package.json` pins three.js to `0.187.0`, installed from the lockfile. Commit `b060f26`.
- **Verified, not just claimed:** built a throwaway dev preview (`lib/preview.html`/`preview.js`, not the real render pipeline) and actually rendered it with headless Chrome. That caught two real bugs before they shipped: Junior's `pose()` was overwriting his own placement every frame (so "float above the desk" never took effect), and the hair geometry was large enough to swallow the whole face. Both fixed. Playwright's own browser launch failed in this session (exit code 9, not diagnosed); the direct headless-Chrome screenshot flag was used instead.
- **Provisional, not locked:** every proportion, every material colour and the five expressions the bible marks "spec" (no reference image) are Junior's best reading of the bible's text, not traced from art. `CHARACTER_BIBLE.md`, `config/voices.json` and `golden/` were not touched. Needs Isaac's approval through stills (Phase D) before any of it is final.
- **Not built yet:** the actual render pipeline (`film.html`/`scene.js` with the DOF/bloom/composite chain, `timeline.mjs`, the `tools/` scripts, subtitles) — separate work, not part of this pass.
- **Pipeline:** script → voice takes per line with word timings → `timeline.mjs` (single source of truth for cues, gaps, shots) → `film.json` (voice buses, mouth envelopes, subtitle chunks) → three.js page with a pure `setT(t)` rendered one frame at a time in headless Chrome on the GPU → ffmpeg mix (−14 LUFS) and mux to 1080×1920, 30 fps. Defined in the repo skill `.claude/skills/builder-ai-reel/SKILL.md`, our rewrite of a third-party file ("dev-claude-reel", source not recorded).
- **Characters and set:** built from code primitives in a shared library used by every episode (the skill builds them per video; we don't, so they can't drift). Expressions and gestures as named key tables. The AI is our own original character with its own name, not "Claude" (the skill's Claude branding conflicts with the brief). Upgrade path: Blender-modelled characters exported as glTF if the code-built look falls short.
- **Character consistency:** `CHARACTER_BIBLE.md` in the repo is the single source of truth (look, expressions, AI states, voices, personality, change process); code in `lib/characters/` must match it, and approved golden frames catch drift. The repo's `CLAUDE.md` makes every Claude session read it first.
- **Quality checks (from the skill, plus Junior's additions):** still-frame contact sheet approved before any full render; automated motion (jitter, teleports), grounding, penetration, subtitle and audio checks; loudness −14 LUFS, true peak ≤ −1.5 dBTP; golden-frame regression test against approved frames so the characters can't drift.
- **Tools:** Node 22+, three.js (pinned version), Chrome or Edge, ffmpeg, all free. Voices: free local text-to-speech for prototypes; ElevenLabs paid plan once a pilot proves the format (the skill says the free plan has no commercial licence; price and terms Unverified). OBS for tutorial screen recordings. Script punch-up: three skills from jtydhr88/screenwriting-skills (`sw-sitcom-comedy`, `sw-dialogue`, `sw-character-conflict`; MIT, about 1.9k GitHub stars, commit `51115f1`). Junior safety-checked them on 2026-10-30: no scripts, hooks, shell injection, hidden Unicode or injected instructions. They're installed in the channel repo but gitignored because they quote copyrighted books, so install them per machine.
- **Hardware:** renders on the GPU through WebGL; a strong graphics card matters less than it did with Blender. The skill claims 0.15–0.3 s a frame on a mid-range GPU (Unverified); benchmark on the ThinkPad first. The skill stops if Chrome falls back to software rendering.
- **Phases (proposed):** A format proof (scripts, AI character's name, reference breakdown, five cold readers); B repo scaffold and our own skill; C ThinkPad setup and render benchmark; D character and set library, looks locked by Isaac; E Pilot 1 end to end; F Pilots 2–3 and the tutorial path. Junior's estimate: roughly 10–20 working days to Pilot 1 (Unverified).
- **Accounts and credentials:** none yet. API keys (for example ElevenLabs) go in a gitignored `.env` kept outside the folder the render server serves; record where logins are stored, never the values.
- **Security notes:** channel accounts are a prime hijacking target, often through fake sponsorship emails carrying malware: two-step sign-in with a passkey or security key, a Brand Account with a second manager, never open sponsor attachments on the work machine. The render server binds to 127.0.0.1 and must not serve dotfiles; Chrome's debugging port stays local with a throwaway profile. Pin three.js and use a lockfile. Screen recordings for tutorials can leak keys and URLs: scan before publishing.
- **Open questions:** see [[YouTube Channel Status]].

## Render pipeline (built 2026-12-17, uncommitted)
- `node tools/build.mjs <episode>` makes voices, timing, subtitles and the audio mix; `node tools/render.mjs <episode> stills|full` renders through headless Chrome and ffmpeg. Needs Node 22+ and ffmpeg.
- On Isaac's OMEN laptop, Chrome renders on the Intel graphics chip; forcing the RTX 4050 with `--force_high_performance_gpu` broke WebGL. A 26 s episode rendered in under 2 minutes.
- **Kokoro** (`kokoro-js`, free, runs locally) is the prototype voice. Licence reported as Apache-2.0 (Unverified).
- **Sculta** (github.com/wrong-nebula/sculta, GPL-3.0, npm `sculta-3d` 0.4.7) is trialled for props only: it models 3D shapes from code and does not generate video. It runs from a separate folder outside the repo; only the `.glb` and its source script go into the episode. Its npm package was first published 2026-12-07, so pin the version; do not use its pipe-to-shell installer or agent setup prompt.
