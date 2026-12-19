---
status: active
project: youtube
type: reference
author: junior
created: 2026-10-30
updated: 2026-12-20
---
# YouTube Channel Status

> Draft, not confirmed. Concept recorded from Isaac's brief; the production architecture is proposed, not locked.

Planning stage: the concept is written up and Junior has proposed a production pipeline. **Update 2026-11-01:** the "wait for the ThinkPad" gate no longer holds — Tolu's Surface Pro benchmarked real GPU rendering (not software fallback); see "Where we stopped" below. Prototyping work can start now.

**Update 2026-12-18:** Isaac is changing the direction from the two-character channel to a reusable cinematic video studio built on Blender. See [[YouTube Channel Studio Direction Decision]] (draft). The concept and characters below describe the old direction.

## Snapshot
- **Stage:** Planning. Repo has GitHub's initial commit (`43c5f32`) plus Isaac's uncommitted `PROJECT_MASTER_BREIF.md` and a `character concepts` folder with two images (checked 2026-10-30).
- **Concept (source: the brief in the repo):** a faceless, avatar-led channel of short vertical (9:16, 30–60 s) low-poly 3D animated conversations between two original characters, The Builder (young developer in a dark hoodie) and The AI (small orange cube). Content pillars: Build with AI 50%, startup and tech skits 30%, building in public 20%. Long-form tutorials later. Visual reference for the format: the Instagram account Agent Morphy (format only, no copying).
- **Hardware:** Isaac's current laptop is an HP ProBook x360 11 G1 EE (Pentium N4200, about 4 GB RAM, Intel HD 505, about 11 GB free disk, checked 2026-10-30): fine for planning, not for rendering. The Lenovo ThinkPad Isaac plans to buy (advertised: 11th-gen i7, 8 cores, 32 GB RAM, "6 GB dedicated graphics", 770k) is still unbought and its real GPU Unverified. **Tolu's Surface Pro (i7-7660U, Intel Iris Plus 640, 16 GB RAM) is GPU-render-capable, benchmarked 2026-11-01** — see "Where we stopped" below.
- **Characters:** the AI is named Junior and keeps the concept's arms and legs (see [[YouTube Channel AI Character Decision]]); the Builder's name comes from Isaac later.
- **What does not exist yet:** channel name, the Builder's name, YouTube account (Unverified), any pipeline code or 3D assets.
- **Known issues:** the brief's example dialogue calls the AI "Claude"; scripts must call it Junior, which runs on Claude in the story.

## Where we stopped

### Isaac
**2026-12-20 (Junior for Isaac, OMEN laptop):** the repo is now organised by show: `projects/<show>/episodes/<episode>/`, with part folders only when Isaac asks for them (Isaac approved this layout). Built and tested (25 unit tests, 3 real-Blender tests). Isaac committed it as `e9e1548` on `refactor/cinematic-video-studio`, not pushed. The two Sahara prototypes were only tests, Isaac says, and the channel starts afresh; their settings are saved in the repo's `docs/blender-recipes.md` and their sourced facts in `docs/research/`. No show exists yet. On Isaac's yes, Junior deleted both prototype folders and `legacy/builder-junior` (that deletion is uncommitted); everything tracked is still on GitHub at commit `d87483b`, and the last prototype videos are in `Videos/undeify-channel` on that laptop. General script and sound lessons are in the repo's `docs/script-and-sound.md`. Next: Isaac chooses the first show. He wants realistic 3D stories like the sniper reference (`references/longest-sniper-shot.md`). Blender stays the tool; Sculta only makes models, and vork is an untested research preview.

**2026-12-18, later (Junior for Isaac, OMEN laptop):** phases 2 and 3 of 5 built on Isaac's go and committed locally on `refactor/cinematic-video-studio` (`ab6f28a`), **not pushed**. The studio validates storyboards, renders saved `.blend` scenes on the RTX 4050, resumes interrupted renders, replaces damaged frames, and assembles and checks the MP4. Checked: 21 unit tests and 3 tests against real Blender. The old channel, including the EP001 pipeline, is in `legacy/builder-junior/`, and both its preview and film pages still render. Not tested: a full EP001 re-render from there, and the speed of a realistic scene. **The GitHub repo is public** (anonymous request returned 200, 2026-12-18), though the vault index says private. An unsaved Builder and Junior scene was open in Blender, built by another session. Next: phase 4, the 8-12 s prototype (desert, map, infographic), built live in Blender; Isaac approves stills first.

**2026-12-18 (Junior for Isaac, OMEN laptop):** phase 1 of 5 done: repository audit and proposed architecture at `docs/architecture/REPOSITORY_AUDIT.md`, on local branch `refactor/cinematic-video-studio` (clone: `Downloads/Repositories/U-Youtube_animated_Channel1`). **Uncommitted, not pushed**; nothing else in the repo changed. Tested: Blender 5.3.1 renders headless on the RTX 4050 with Eevee and Cycles OptiX. Next: Isaac reviews the audit and approves phase 2 (core structure, legacy move, rescue of the EP001 pipeline from the second clone). **Scene building moves to live Blender MCP (Isaac's call):** `uv` installed and `.mcp.json` added (uncommitted); the server reached Blender in a test. After the editor restart, run a read-only scene check first. Phase 2 and storing `.blend` files in Git LFS still need Isaac's approval. The EP001 pipeline is still uncommitted in `Documents/undeify/youtube-channel`, its only known copy; don't delete that folder.

**2026-12-17 (Junior for Isaac, on Isaac's OMEN laptop):** the first video exists: EP001 "The Startup Dream" v1, 26 s, 1080x1920, at `Videos/undeify-channel/` on that machine. Pipeline built (`tools/build.mjs`, `tools/render.mjs`, `lib/film.html`, `lib/scene.js`, `episodes/ep001-startup-dream/`) in the local clone `Documents/undeify/youtube-channel`, **not committed or pushed**. Voices are placeholders (free Kokoro, local). Next: Isaac watches it, then decides on the staging fixes (head position, mouth, raised arms; in `lib/scene.js`, not yet in `lib/characters/`), the voices, and whether to commit. Not run: the skill's motion, grounding and golden-frame checks; no depth of field.

**Earlier:**
Isaac chose the three.js pipeline with code-built characters (see [[YouTube Channel Renderer Decision]], 2026-10-30). On Isaac's go, Junior set up the repo (2026-10-30; Isaac committed it): our own skill `.claude/skills/builder-ai-reel/SKILL.md` (rewritten from the third-party file, Claude branding removed), `CHARACTER_BIBLE.md` v0.1 draft (the single source of truth for both characters), a repo `CLAUDE.md`, `.gitignore`, `.env.example`, `config/voices.json`, `golden/README.md` and an audio licence register; concept images moved to `assets/concept/`. Bible now v0.2 with Junior's name and limbs. Isaac confirmed the "Junior runs on Claude" wording and committed and pushed the repo setup himself (latest `a870356`, checked 2026-10-30). Phase A started: Junior drafted `docs/channel-strategy.md` (audience, hooks, next step, measurement) and three pilot scripts in `episodes/` (all uncommitted, Isaac edits). Audience decided: builders in Africa first (see [[YouTube Channel Audience Decision]]). The Builder keeps his concept look and sounds American; Isaac picks both voices later from ElevenLabs or a better provider. Next: Isaac edits the scripts and runs the EP002 experiment; Pilot 2 needs Isaac's real landing-page experiment; ThinkPad purchase and its pre-purchase checks are on Isaac.

### Tolu
2026-11-01: repo moved to `UndeifyLTD/U-Youtube_animated_Channel1` (was Isaac's personal account). Tolu asked Junior to start the characters and set in code; built `lib/characters/{builder,ai}.js` and `lib/set/{workspace,cameras}.js` from the bible and the skill's motion rules, pinned three.js (`package.json`), and actually rendered it with headless Chrome rather than just claiming it worked — found and fixed two real bugs (Junior's pose overwriting his own position; hair geometry swallowing the face). Committed and pushed (`b060f26`). See [[YouTube Channel Architecture]] for what's provisional.

Then benchmarked the GPU render path on Tolu's own machine (`tools/gpu-benchmark.mjs`, `003a7de`): **Surface Pro, Intel Iris Plus 640 — renders on the real GPU (ANGLE/Direct3D11), not the software fallback that would freeze the machine.** ~221ms/frame mean with no DOF/bloom chain yet (that doesn't exist), ~5.5 minutes estimated for a 50s/1500-frame episode. Not directly comparable to the skill's "0.15-0.3s/frame" reference figure, which assumes the full post-processing chain. Practical read: this machine can be used for prototyping now; the ThinkPad becomes a speed upgrade, not a blocker.

Also connected ElevenLabs for Tolu's own Claude Code (account "Toluwani", Free plan, 5/10,000 credits used) — not yet wired into `config/voices.json`, which is still all null; that's Isaac's call per the bible.

## Next steps
0. Isaac locks or corrects the studio direction, says what happens to the unsaved Blender scene and what the prototype is about, and decides whether the repo stays public. If he locks the new direction, steps 2, 3, 5 and 6 below are superseded.
1. Isaac decides Undeify-branded channel or separate brand.
2. Isaac gives the Builder's name when ready.
3. Isaac verifies the ThinkPad before paying (real GPU and dedicated memory in Task Manager, no BIOS supervisor lock), then reinstalls Windows.
4. Name the channel; check the YouTube handle, domain and trademark are free.
5. Isaac reviews the character/set code against the bible through stills and locks Phase D proportions and colours, or sends corrections.
6. Build the real render pipeline (film.html/scene.js with DOF/bloom/composite, timeline.mjs, voices, mux) — the character/set library and a GPU benchmark are done; this is the next chunk.
