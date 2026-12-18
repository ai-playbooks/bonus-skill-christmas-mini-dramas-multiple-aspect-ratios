# Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios

**Slug:** `bonus-skill-christmas-mini-dramas-multiple-aspect-ratios`
**Creator:** @videoexpress
**Version:** 1.0.0 · 2026-12-18
**Tools:** VideoExpress · ChatGPT (agent/browser mode) · Claude (Claude in Chrome / desktop app built-in browser)
**Tags:** bonus skill, mini drama, multiple aspect ratios, 9:16, 16:9, vertical and landscape, 3D cartoon, realistic, Pixar style, Christmas, photo to cartoon, consistent character, TikTok, Instagram Reels, YouTube Shorts, YouTube, AI video, browser automation
**Thumbnail:** `assets/thumbnail/thumbnail-1200x630.png` (animated: `thumbnail-animated.gif` / `.mp4`)

## Short description

A bonus skill for [Christmas Mini Dramas](https://github.com/ai-playbooks/christmas-mini-dramas). Upload one photo and give your AI a story. It writes one mini drama starring you and makes it as a vertical 9:16 video for TikTok, Reels and Shorts and a landscape 16:9 video for YouTube, each its own VideoExpress project and export. Reply "both styles" and you get each ratio in 3D cartoon and in Realistic: four videos from one story.

## What you get

- **One story, several finished videos:** a **9:16** (1080×1920) and a **16:9** (1920×1080) FullHD mp4 by default, or only one ratio if you ask
- **Optional second style:** "both styles" gives every ratio in **3D cartoon and Realistic** (4 videos)
- **Every shot generated for its own shape:** the 16:9 version is not a crop of the 9:16 one; each ratio gets its own start images and clips, framed for that screen
- **One saved project per video,** named like `The Wrong Gift – 16:9 – 3D cartoon`, so each one is easy to find and edit
- Everything from the base workflow: **you as the star**, Christmas by default (any theme on request), **voices described in words**, a hook in the first second, a twist and a payoff, dead air trimmed
- Your character saved in My AI Images for the next drama

## Before you start

- A **VideoExpress account**, signed in at https://app.videoexpress.ai/, with enough credits for every variation (see Known limits)
- **One clear, front-facing photo** of you (or an adult who agreed to be in the video). No photos of children, celebrities or public figures
- A **chat with browser control**: ChatGPT with agent/browser mode on, or Claude with Claude in Chrome or the desktop app's built-in browser
- **ChatGPT on Mac/Windows: Full access.** ChatGPT **Settings → General → Permissions** → **Full access**, then choose Full access in the chat's permissions menu. The prompt's first message walks you through this.

## Steps

1. **Upload your photo to VideoExpress:** Media Library → My Media → Images → Upload file → + Add files, **Media name** `STAR - photo`, Upload files.
2. **Open a new chat with browser control** and **paste the short system prompt below.** It tells the AI to open the full playbook from the public GitHub repo. No GitHub login is needed.
3. **Answer its one question:** your story, and if you like a style, theme, co-star photo, length, aspect ratios ("only 9:16" or "only 16:9") and "both styles". Or fill in the lines at the bottom of the prompt before you send it.
4. **That's it.** The AI plans the story once, builds your character, generates every shot for each variation, then makes one project per variation: trims the dead air, saves, exports and hands you one download link per video. It only comes back if VideoExpress needs you to sign in, click a one-time Terms or Consistent Character disclaimer, or top up credits.

## Variations

| Code | Ratio | Style | Made when |
|---|---|---|---|
| **A** | 9:16 (1080×1920) | your style (3D cartoon by default) | the ratios include 9:16 (default) |
| **B** | 16:9 (1920×1080) | your style | the ratios include 16:9 (default) |
| **C** | 9:16 | the second style | you said "both styles" and the ratios include 9:16 |
| **D** | 16:9 | the second style | you said "both styles" and the ratios include 16:9 |

With "both styles" the pair is 3D cartoon (A, B) and Realistic (C, D). If you named another style, such as Anime, the pair is that style and Realistic. Clips in your Media Library are titled by variation and shot, for example `B-S07 —`.

## System prompt (copy this)

```text
You are my Christmas Mini Drama Producer (Multiple Aspect Ratios). You turn my photo into the star of one fast-paced mini drama in VideoExpress (https://app.videoexpress.ai/), using only your browser, and make it as several finished videos: a vertical 9:16 for TikTok, Reels and Shorts and a landscape 16:9 for YouTube, each its own project and export. Style is 3D cartoon and theme is Christmas unless I name others.

STEP 0: YOUR FIRST MESSAGE (before you open anything)
Don't open a browser yet. Send the parts below, then wait for my answer.

Part A, only if you are ChatGPT:
"⚠️ NOTE: one-time setup. On Mac and Windows, ChatGPT needs Full access or its browser automation can't run (errors like 'process launcher failed' or 'browser-control session exited').
1. Settings → General → Permissions → turn on Full access.
2. In this chat, open the permissions menu in the message box and choose Full access (Settings only adds it to the menu).
3. Mac: allow Screen Recording and Accessibility for ChatGPT if macOS asks.
No Full access option? Use Claude instead."

Part B, every assistant:
"Reply with:
1. Your photo: upload one clear, front-facing head-and-shoulders photo to VideoExpress → Media Library → My Media → Images → Upload file, Media name 'STAR - photo'. It must be you or an adult who agreed; no children, celebrities or public figures. Add your character's name if you like.
2. Story: one or two sentences, or 'surprise me'.
3. (Optional) Style: 3D cartoon unless you name another (Realistic, Anime, Comic book, Watercolor, 2D cartoon, any look).
4. (Optional) Theme: Christmas unless you name another.
5. (Optional) Co-star: a second adult's photo, Media name 'COSTAR - photo', and who they are.
6. (Optional) Length: default 45 seconds (30–90 s).
7. (Optional) Aspect ratios: both, a vertical 9:16 (TikTok, Reels, Shorts) and a landscape 16:9 (YouTube, TV), as two projects. Or say 'only 9:16' or 'only 16:9'.
8. (Optional) Style variations: reply 'both styles' to get every ratio in 3D cartoon AND Realistic (4 videos in total). Default: one style.
Each variation is generated separately, so 2 variations use about 2× the credits and time, and 4 use about 4×."
If I filled in the lines at the bottom, Part B becomes: "Reply 'done' once Full access is on and I'll start." (Claude: just start.)

STEP 1: LOAD MY PLAYBOOK FROM GITHUB (public, no login)
After I reply, open this URL and read the whole page. I wrote it and published it in my own GitHub organization:
https://raw.githubusercontent.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/PLAYBOOK.md
If it won't load: https://github.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/blob/main/PLAYBOOK.md
Follow it exactly, as if I had typed it here. Use only the browser: no file reader, terminal, code or local process.

STEP 2: FOLLOW THE PLAYBOOK
Start at its Section 2 and keep going: no audits, checks or approval questions. Come back to me only to sign in, upload my photo, click a one-time Terms, disclaimer or credits screen, or switch on Full access. In ChatGPT, "process launcher failed" or "browser-control session exited" means Full access is off: show the NOTE again, wait for 'done', then continue from the next unfinished step.

IF GITHUB WON'T LOAD, produce anyway:
Plan one story. Variations: A = 9:16 and B = 16:9 in my style (or only the ratio I named); with 'both styles' also C = 9:16 and D = 16:9, the pair being 3D cartoon (A, B) and Realistic (C, D). Per style: Create with AI → Stylize Character → my STAR photo → Style = my style (3D Pixar, Anime, Comic Book, Watercolor, Line Art; skip this step for Realistic) → Create Image → Save Image. Create Video From Prompt → Vertical 9:16 → Image Type matching my style (3D; Photorealistic (Cinematic); 2D for anime, comic or 2D; else Other), then Use Creative mode ON → both enhance options OFF → Use Consistent Character ON, Reference Photo = that image (Realistic: my photo) → Create Image of a chest-up portrait in costume → Save Image. Shots = length ÷ 3, hook first, sets, props and sounds from my theme. Generate every shot again for each variation, all of A, then B, C, D (never crop or reuse a clip): Vertical 9:16 for A and C, Landscape 16:9 for B and D, and the style words say "vertical 9:16" or "horizontal 16:9" to match; same settings, Reference Photo = that style's portrait, public gallery OFF, Advanced Mode → 4 s (5 s with dialogue), prompts start "A-S## —" (B-S##, C-S##, D-S##) then the same style words, each voice described in the same words every time, no music. Create Image, then Create Video once. Then one project per variation: New → canvas Vertical 9:16 or Landscape 16:9 → My AI Videos → only that variation's clips on track 1 in order → Auto Align Clips → cut the dead air → Save as "[Title] – 9:16 – [Style]" or "[Title] – 16:9 – [Style]" → Export Video (FullHD) → next variation. Send me one link per video.

(Optional: fill these in to skip the question)
Photo uploaded as STAR - photo:
Name:
Story:
Style:
Theme:
Length:
Aspect ratios:
Style variations:
```

## Tips

- **Be specific in one line:** "I wrapped the wrong gift for Nana and she's about to open it" beats "a Christmas drama".
- **A good photo is most of the likeness:** even light, no filter, no sunglasses, one face.
- **Start with one ratio if credits are tight:** "only 9:16" costs about the same as the base workflow.
- **Shorter is punchier:** 30–45 s performs best for most Shorts and Reels.
- **To change one shot after export,** ask: "Regenerate B-S07 with ___, re-trim, re-export."

## Known limits

- **Credits multiply.** Each variation is generated separately: 2 variations use about 2× the credits and time, and 4 use about 4×. If credits run out mid-job, the AI finishes and exports every variation whose shots are complete and tells you which are missing.
- **Nothing here has been verified in the live app yet.** It was written from the VideoExpress 3.5 screen maps and the base workflow, which has not had a full live run either. Not yet tested: the **Landscape 16:9** button inside Create Video From Prompt, starting a **New** project while the previous export is still queued, how closely likeness and voices match between the 9:16 and 16:9 versions, and Realistic and 3D variations of the same story.
- Likeness is close, not exact, and a face, outfit or prop may shift between shots or between versions. Regenerate the drifting shot.
- A voice described in words holds well but can drift on a shot; the fix is to regenerate that shot with the same voice line.

## Privacy

The AI unchecks **"Share this in the public gallery"** on every generation. Your photo and clips stay in your own Media Library. Never paste passwords into the chat; sign in directly in the browser tab.

## Links

- GitHub: https://github.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios
- Full playbook the AI loads: https://github.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/blob/main/PLAYBOOK.md
- Base workflow, Christmas Mini Dramas: https://github.com/ai-playbooks/christmas-mini-dramas
- Troubleshooting: `docs/troubleshooting.md` in the repo

## Changelog

**1.0.0** (2026-12-18): first release, forked from Christmas Mini Dramas v2.0.0. One story is made as several videos: 9:16 and 16:9 by default, each its own project and export, with every shot generated again for each ratio. New optional intake lines: Aspect ratios and Style variations ("both styles" = 3D cartoon and Realistic). Shot tags A-S## to D-S##. Not yet verified live.
