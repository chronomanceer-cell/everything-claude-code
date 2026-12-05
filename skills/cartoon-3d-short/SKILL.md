---
name: cartoon-3d-short
description: Make a 55-70 s vertical animated story short in the "2D cartoon characters in a colourful 3D world" style — flat bean-head characters with plum ink, a painted 3D town with black ink outlines, saturated sky, lens blur, gliding cameras, steady voice-over, synthesized SFX and march-style score — rendered with three.js inside Remotion, no AI video generator. Use when the user asks for a cartoon/3D story short, a history or science explainer short with cartoon characters, a video "like the bridge short", or says "use the cartoon short skill".
origin: ECC
---

# Cartoon 3D Story Short (three.js + Remotion)

Vertical (1080x1920, 30 fps) story shorts where 2D cartoon cards live inside a painted, ink-outlined 3D world. Full source, templates, reference frames and measured reports live in the companion repo `claude-animated-shorts` (start every short from its `templates/bridge/`).

## When to Use

- User wants an animated YouTube Short / Reel / TikTok explaining a true story, history event or science fact
- User asks for "2D characters in a 3D world", "cartoon 3D short", or a video "like the bridge short"
- User wants a look-match pass ("make it look like these reference frames")

Not for: live footage editing (use `video-editing`), AI-generated video clips (use `fal-ai-media`).

## How It Works

### Requirements
Remotion with `@remotion/three`, Node, Python 3, ffmpeg. Set `TEMP`/`TMP`/`REMOTION_TMP` to a big drive: every Remotion bundle copies `public/` (~1.3 GB) and never deletes it.

### Hard rules
- Story, characters and voice are always original. References are for the look only; never copy scripts or shots, never name the reference channel.
- No captions, English only, one steady voice tone, jokes are researched real facts.
- Mix: music +3 dB, SFX -6 dB, voice unchanged, -14 LUFS. Final export 1440x2560 (`--scale 1.3333`).

### Pipeline
1. **Topic + facts** — one surprising true story with a visible physical cause and effect, plus an everyday analogy. Sources go at the top of `SCRIPT.md`.
2. **Script** — ~3.7 words/s, 55-70 s, voice from frame 1:
   - Hook: the paradox as a fact, 10-16 words, no setup
   - Setting: year, place, pride (1-2 lines)
   - Escalation: 3-6 beats, each bigger; doubters mock
   - Snap: the moment it breaks
   - Deadpan double: "Luckily ... / Unluckily ..."
   - Pivot "You see," → mechanism via an everyday analogy
   - Consequence → callback twist; the video ends on the last word
   - Never narrate what the viewer already sees.
3. **Voice** — `voice.wav` + hand-fixed `words.json` word timings. Everything is timed to words.
4. **Shot plan** (`story.ts`) — `SHOTS`, `XFADE`, `FLASH_AT`, `CAMS`, `KICKS`, `DOF`/`dofAt`, `FOREGROUND`. Every visual reaction lands 0-3 frames before its word.
5. **World** — `lights.ts` (day/golden presets), `shade.ts` (two-tone), `build.ts` (town + recoloured CC0 kit props, sight-line culling), `paint.ts` (Canvas2D textures), `world.ts` (sky shader, fog = horizon colour, per-shot frozen sun).
6. **Characters** — `toon.ts` (Canvas2D pen, bean heads, stick limbs, plum outline, face library), `cast.ts` (camera-facing billboards on the `NOINK` layer, walks, blinks, fx cards), `cardshade.ts` (lit by the scene, no emissive).
7. **Post** — ink → lens pre → lens main → bloom → NEUTRAL tone map → grade, MSAA 4. Pixel params scale with output height / 1920.
8. **Sound** — event table → synthesized SFX + original score ducked under the voice. Lock picture timing first; any later timing change means re-running sound.
9. **Look checks** — half-scale stills, side-by-side sheets vs reference frames, a fresh verifier agent scores colour, lighting, ink, textures, characters, depth, composition out of 10 with a numbered fix list.
10. **Render + QA** — `npx remotion render src/index.ts <Comp> out/<name>/video.mp4 --codec h264 --crf 16 --scale 1.3333`, mux audio with `-map 0:v:0 -map 1:a:0`, then frame-by-frame QA for black, white, frozen (≥12 f) and pop frames plus loudness.

### Look targets
| Area | Target |
|------|--------|
| World ink | near-black #030303, 5.1 px near → 3.3 px far at 1080w; silhouettes, depth jumps, creases only; never on character cards |
| Character ink | plum #241726, thicker on the shadow side |
| Day light | sky #3e7fd2 → #b8d0ec, cool tint only in shade, median luma ~.57, no crushed blacks |
| Golden light | backlit low sun, peach horizon, violet-blue shadows (never brown) |
| Lens blur | ~1/3 of screen time: CU 12-16 px, MS 10-12, wides 0; focus on eyes |
| Camera | hard cuts only on big jumps; smootherstep glides 18-40 f; every hold creeps 0.15-0.35 %/f; impact kicks flip sign and decay over 7 f; 4-5° rolls |
| Characters | ~3.5 head-heights, bean head h/w .94, no blush, blinks every 0.5-2.3 s, walk bob 3-7 %, planted feet, contact shadow |
| Grain | off (reference has none; it quadruples file size) |

### Gotchas
- Ink sharing a pass with DOF gets overwritten: ink is its own pass before the blur.
- Cameras end up inside houses: cull anything blocking a camera ray.
- Props within ~2 m of a lens become cut-off blobs; a foreground prop must be recognisable or gone.
- A swing with one rope reads as a hanging: two ropes, wide plank, A-frame ends.
- Golden rim as an offset outer copy frames every hat: inner rim only.
- Signs lit by a side sun go grey: use an unlit material.
- In JS strings use forward slashes for Windows temp paths (`\r` becomes a carriage return).

## Examples

**Request:** "Use the cartoon short skill and make a short about the Great Molasses Flood."

1. Facts + sources → `SCRIPT.md`; hook: "In 1919, a wave of syrup moving at 35 miles an hour flooded a Boston street."
2. User approves the script → record voice, build `words.json`.
3. Copy `templates/bridge/` to `src/videos/molasses/`, register a `MolassesShort` composition, rewrite `story.ts` shots and `cast.ts` roles.
4. Stills → verifier rounds → lock timing → sound → 2K render → QA → deliver the mp4.

**Look-match pass:** one owner agent per file group (cam: `story.ts`; world: `world/lights/shade/grade`; mat: `paint/build`; char: `toon/cast/cardshade`; post: `ink/Bridge/lensblur`) in sandbox copies, merge owned files only, type-check, re-sync sandboxes, verify again.

## Related Skills

- `video-editing` — cutting real footage
- `fal-ai-media` — AI image, video and audio generation
