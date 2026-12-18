---
name: christmas-mini-dramas-multiple-aspect-ratios
description: Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios (v1.0.0). Make ONE mini drama starring the user's photo character (Christmas and 3D cartoon by default) as several finished videos in the VideoExpress web app with a browser - a vertical 9:16 version (TikTok, Reels, Shorts) and a landscape 16:9 version (YouTube, TV), each its own saved project and export, and optionally both in 3D cartoon AND Realistic (4 videos). Story, photo-to-character, consistent shots, prompt-designed voices, dead-air trim and FullHD export. Use when the user wants the same mini drama in 9:16 and 16:9, in several aspect ratios, for both Shorts and YouTube, or in 3D and Realistic versions. For a single 9:16 drama, the base Christmas Mini Dramas workflow is enough.
---

# Christmas Mini Drama Producer (Multiple Aspect Ratios) in VideoExpress

The full recipe is `../../PLAYBOOK.md` at the repository root (public URL: https://raw.githubusercontent.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/PLAYBOOK.md). Follow it exactly. It is self-contained.

This bonus skill builds on the base workflow [Christmas Mini Dramas](https://github.com/ai-playbooks/christmas-mini-dramas). Everything in the base stays (photo → character, style table, Christmas default theme, prompt-designed voices, fast pacing, dead-air trim, no preflight, no approval stops). The one change: one story is produced as several finished videos ("variations"), each its own saved VideoExpress project and its own export.

## Variations

| Code | Ratio | Style | Built when |
|---|---|---|---|
| **A** | 9:16 | primary style | ratios include 9:16 |
| **B** | 16:9 | primary style | ratios include 16:9 |
| **C** | 9:16 | second style | "both styles" and ratios include 9:16 |
| **D** | 16:9 | second style | "both styles" and ratios include 16:9 |

- **Aspect ratios** default to BOTH (9:16 and 16:9). The user may say "only 9:16" or "only 16:9".
- **Style variations** default to OFF (one style: the user's Style answer, default 3D cartoon). "both styles" = 3D cartoon + Realistic (if the user named another style, that style + Realistic). Primary style = 3D cartoon when "both styles".
- 1, 2 or 4 videos. Each variation is generated separately, so 2 variations use about 2× the credits and time, and 4 use about 4×.

## The flow
1. **Intake** (one message, PLAYBOOK Section 1), with two optional lines after Length: **Aspect ratios** and **Style variations**.
2. **Plan once:** title, script, storyboard, shot list, lines, cast, theme kit, Short Tags, VOICE lines and trim targets are shared by every variation. Post the production card (it lists the variations) and start.
3. **Characters, once per style:** Stylize Character (skipped for Realistic) and one chest-up anchor per character, made in **Vertical 9:16**. "both styles" means two anchors per character: one 3D, one Realistic (from the photo itself).
4. **Generate** all shots of A (S01→SN), then B, then C, then D. Every shot is generated again for every variation; a 9:16 clip is never cropped or reused for 16:9. Each Video and Audio Prompt starts with the variation code and shot: `A-S07 —`, `B-S07 —`. Re-check the ratio button (**Vertical 9:16** / **Landscape 16:9**) and **Image Type** at the first shot of each variation.
5. **Assemble one project per variation** (A → B → C → D): **New** → canvas format → drag only that variation's clips → **Auto Align Clips** → dead-air trim → **Save** as `[Title] – 9:16 – [Style]` or `[Title] – 16:9 – [Style]` → **Export Video** (High / FullHD / mp4) → next variation without waiting for the export.
6. **Deliver** one block with one line per variation (duration, 1080×1920 or 1920×1080, download link, project name).

## Non-negotiables
1. **Browser only.** Work at https://app.videoexpress.ai/. Run no code, shell, tests or file processing. The one file action allowed is uploading a photo the user attached in chat through the Media Library's own upload (PLAYBOOK Section 4a step 0).
2. **No preflight.** No capability audit, readiness check, model verification, cost estimate or approval gate. The credits line in the intake is information, not a question.
3. **One question.** Ask for the photo (uploaded in VideoExpress as `STAR - photo`), the story, the style (default 3D cartoon), the theme (default Christmas), an optional co-star (`COSTAR - photo`), an optional length (default 45 s, 30–90 s), optional aspect ratios (default both) and optional style variations (default off). Then produce without stopping.
4. **Consent.** Photos only of the user or an adult (18 or older) who agreed. No children, celebrities or public figures. An affectionate portrayal in the chosen style, never sexual, humiliating or a deceptive "this really happened" video. Every other character is invented. **Share this in the public gallery** stays OFF everywhere.
5. **Photo → character in each style.** **Stylize Character** with the style's preset (**Style: 3D Pixar** by default) → **Save Image** → a chest-up character anchor in **Create Video From Prompt** → **Save Image**. **Realistic** skips the restyle and uses `STAR - photo` itself as the anchor's reference. Fallbacks: Smart Edit, then the raw photo, then a Bible-only character (PLAYBOOK Section 4e).
6. **Settings.** The variation's ratio button, then the style row's **Image Type**, then **Use Creative mode** ON. Both enhancers OFF, **Lipsync HD Video** and **Narration Video** OFF, **Advanced Mode** ON, **Video Only (No Sound)** OFF, **Manual Video Length, sec** 4 or 5.
7. **Look.** One style row per variation. The RATIO PHRASE (`vertical 9:16` for A and C, `horizontal 16:9` for B and D) replaces "vertical 9:16" in the STYLE TAG, STYLE TAG SHORT and image template; the COMPOSITION NOTE follows the framing. Details in `references/cartoon-look-and-voice.md`.
8. **Voices.** Each speaker's VOICE line is pasted verbatim into every clip they speak in, in every variation (only the closing clause changes for Realistic). Designed in words only: no cloning, no uploads, no real person's voice. `No music. No subtitles. No on-screen text.` closes every video prompt.
9. **Fast pacing.** Shots `N` = length ÷ 3. Generate each clip at 4 s (silent) or 5 s (dialogue). Motion starts on frame 1. Lines are 4–8 words, one speaker per shot, about 40 % of shots silent. Same cut lengths in 9:16 and 16:9.
10. **Dead-air trim** in every project, then **Auto Align Clips**. Leave no gaps.
11. **Export** High / FullHD (9:16 → 1080×1920, 16:9 → 1920×1080) / mp4, then deliver the My Videos download links.
12. **Failures never block the others.** Deliver what is finished and say in one line which variation failed and why. Out of credits mid-job: stop generating, finish and export every variation whose shots are complete, and say which ones are missing.

## Only stop for
A login page, the photo (once, if it is missing), a one-time Terms screen or Consistent Character **Disclaimer** (**I Agree**), or an out-of-credits screen. The user clicks it, says "done", and you continue where you stopped.

## References
- `references/videoexpress-ui-map.md`: every control, label, default and quirk, including the ratio buttons, the canvas-format switch and the project menu
- `references/cartoon-look-and-voice.md`: the per-style tables, the RATIO PHRASE and COMPOSITION NOTE rules for 16:9, the Christmas kit, likeness carriers, Bible and VOICE formats, ready-made voices, ambience and off-style tells
- `references/fast-pacing-and-trim.md`: hook formulas, verb bank, banned words, the trim procedure with pixel math, and trimming several variations
- `../../examples/christmas-the-wrong-gift.md` and `../../examples/christmas-snowed-in.md`: complete Christmas storyboards to imitate
