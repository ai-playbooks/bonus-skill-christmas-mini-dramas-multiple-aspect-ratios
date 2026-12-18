# Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios (v1.1.0)

**One photo, one story, and you get back the same Christmas mini drama as a vertical 9:16 video for TikTok, Reels and Shorts and a landscape 16:9 video for YouTube and TV.**

This is a bonus skill for [Christmas Mini Dramas](https://github.com/ai-playbooks/christmas-mini-dramas). Everything the base workflow does stays the same: your AI agent works inside [VideoExpress](https://app.videoexpress.ai/), turns your photo into a character in your chosen style (3D cartoon by default) that keeps your likeness, writes a fast hook-first story with heart, gives every character a voice designed in words (no cloning, no uploads), dresses it for Christmas unless you pick another theme, generates every shot, cuts the dead air and exports. No audits and no approval rounds for routine creative steps.

## What this bonus skill adds

- **Several finished videos from one story.** The story, script, cast, lines and voices are written once. Each version (a "variation") is then generated as its own set of shots, saved as its own VideoExpress project and exported as its own MP4.
- **Both ratios by default:** a vertical **9:16** (1080×1920) and a landscape **16:9** (1920×1080). Say "only 9:16" or "only 16:9" if you want just one.
- **Optional "both styles":** every requested ratio in two styles, so 4 videos when both ratios are selected. The primary style is your named non-Realistic style (3D cartoon if you named none, or named Realistic); the second style is always Realistic.
- **Shots are made again for each ratio, never cropped.** The 16:9 shots are composed for a wide frame (subject on a third, the set visible on both sides), so nothing important is cut off.
- **Clear names:** every clip starts with its variation code and shot number (`A-S07 —`, `B-S07 —`), and each project is saved as `[Title] – 9:16 – [Style]` or `[Title] – 16:9 – [Style]`.

![Christmas Mini Dramas](assets/thumbnail/thumbnail-1200x630.png)

**Community page:** [Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios](https://community.dualup.com/@videoexpress/workflows/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios) (page coming soon)

## Quick start (3 minutes)

1. **Sign in** to https://app.videoexpress.ai/.
2. **Upload your photo:** one clear, front-facing, head-and-shoulders photo (good light, no filter, one face). In VideoExpress: **Media Library** (right sidebar) → **My Media** → **Images** → **Upload file** → **+ Add files**, set **Media name** to `STAR - photo`, click **Upload files**.
   *By uploading it you confirm it's you, or an adult who agreed to it. No photos of children, celebrities or public figures.*
3. Open a **new chat that can control a browser** (details in [CHATGPT_SETUP.md](CHATGPT_SETUP.md) and [docs/troubleshooting.md](docs/troubleshooting.md)):
   - **ChatGPT desktop app, Mac or Windows (recommended for ChatGPT):** pick **Work** and use the app's **built-in browser**. First set **Settings → General → Permissions → Full access** and choose Full access in the chat's permissions menu. Without it the browser automation can't start.
   - **ChatGPT web or mobile:** pick **Work** and ask ChatGPT to use its **cloud browser**. It has its own session, so you take over the browser to sign in to VideoExpress there.
   - **ChatGPT Project:** add [PLAYBOOK.md](PLAYBOOK.md) as a Project source and the short loader from [CHATGPT_SETUP.md](CHATGPT_SETUP.md) as the Project instructions.
   - **Codex with browser control:** open this repo and ask it to follow PLAYBOOK.md.
   - **Claude:** Claude in Chrome, or the Claude desktop app's built-in browser.
4. **Paste the short prompt** from [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) (everything below the line). It tells the AI to open the full [PLAYBOOK.md](PLAYBOOK.md) from this public repo in its browser. No GitHub login is needed. If the page comes back cut off, the AI loads the same playbook in four parts (see Files below).
5. **Answer the one question** (or fill in the lines at the end of the prompt):
   - **Your photo:** say it's uploaded as `STAR - photo`, and give your character's name if you like
   - **Story:** e.g. "My grandma swaps my handmade gift with the fancy one". "Surprise me" picks one premise and starts; "give me ideas" offers three one-line premises and waits for your pick
   - *(optional)* **Style:** 3D cartoon unless you name another (Realistic, Anime, Comic book, Watercolor, 2D cartoon, or any look)
   - *(optional)* **Theme:** Christmas unless you name another
   - *(optional)* **Co-star:** a second adult's photo, uploaded as `COSTAR - photo`, and who they are to you
   - *(optional)* **Length:** default 45 seconds (30–90 s)
   - *(optional)* **Aspect ratios:** both 9:16 and 16:9 unless you say "only 9:16" or "only 16:9"
   - *(optional)* **Style variations:** reply "both styles" to get every requested ratio in your style plus Realistic
6. **Wait.** The agent makes your character, then finishes one variation at a time (shots, edit, save, export queued) before it starts the next. It posts a short checkpoint in the chat at least every five shots and at the end of each variation, so a stopped session can be resumed. At the end it reports each variation's real status, with one download link per finished video.

Routine creative and production steps need no approval from you. The agent comes back to you only if it can't find your photo, if VideoExpress needs you to sign in, accept its one-time Terms or the Consistent Character disclaimer, or top up credits, or if your AI assistant itself asks you to confirm an action or take over the browser. For those, take over, do it yourself and hand control back; never type a password or code into the chat. The agent never accepts terms, buys credits, upgrades, changes billing or turns on public sharing for you.

## Variations

| Code | Ratio | Style | Size | Where it fits |
|---|---|---|---|---|
| **A** | 9:16 vertical | your style (3D cartoon by default) | 1080×1920 | TikTok, Instagram Reels, YouTube Shorts |
| **B** | 16:9 landscape | your style | 1920×1080 | YouTube, TV, websites |
| **C** | 9:16 vertical | second style (only with "both styles") | 1080×1920 | TikTok, Instagram Reels, YouTube Shorts |
| **D** | 16:9 landscape | second style (only with "both styles") | 1920×1080 | YouTube, TV, websites |

- Default: **A and B** (2 videos). "Only 9:16" → A. "Only 16:9" → B.
- "Both styles": A and B in the primary style, C and D in **Realistic** (4 videos when both ratios are selected). The primary style is your named non-Realistic style, such as Anime; it is 3D cartoon if you named none or named Realistic. With one ratio you get A and C (9:16) or B and D (16:9).
- Codes are never renumbered: a landscape-only drama is B (and D), never A.
- Variations are built in order A → B → C → D, each one finished (generated, edited, saved, export queued) before the next starts.

## How it works

| Stage | What the agent does in VideoExpress |
|---|---|
| Plan (once) | Title, story, script, shot list, lines, cast, theme kit and VOICE lines, shared by every variation |
| Photo → character (once per style) | **Stylize Character** turns your photo into your style (Realistic skips this and uses your photo itself), then a chest-up **character anchor** is made (framed from mid-chest up, with no trousers or shoes in its prompt, so close-ups stay close). With "both styles" each character gets two anchors: one in the primary style, one Realistic |
| Shots (per variation) | Every shot is generated again for every variation: a start image in that ratio (**Vertical 9:16** or **Landscape 16:9** in *Create Video From Prompt*), then the video. A's shots first; B's start only after A is edited, saved and its export queued, then C, then D |
| Caption check (per variation) | Every spoken clip is played or scrubbed for letters the video model drew into the frame; a clip with a garbled caption is regenerated once with a "heard only, never shown" line |
| Edit (per variation) | **New** project from the **≡** menu at the top right (once the previous variation is saved and its export is queued; a queued export keeps running), canvas set to **Vertical 9:16** or **Landscape 16:9**, only that variation's clips on track 1, **Auto Align Clips** |
| **Dead-air trim** (per variation) | Every frozen or silent head and tail cut out, gaps closed, as in the base workflow |
| Save and export (per variation) | **Save** (a new project asks for its name) as `[Title] – 9:16 – [Style]` or `[Title] – 16:9 – [Style]`, exported at High / FullHD / MP4 with **Create** in the export dialog. Once the export is queued the agent starts the next variation |
| Checkpoints | A progress ledger in the chat (production title and start date, every shot's status and generation ID, next step), posted at least every five shots and at the end of each variation |
| Delivery | One line per requested variation with its real status: exported (with its download link), queued, saved project only, incomplete or blocked (and why), plus duration, size and project name |

If one variation can't be finished, the others are still delivered, with one line saying which one failed and why.

## Credits and time

Each variation is generated separately, so **2 variations use about 2× the credits and time of one video, and 4 use about 4×.** A 45 s drama is about 15 shot images plus 15 videos per variation, plus the character images (once per style) and a few retries. VideoExpress renders up to 5 videos in parallel; the agent waits and retries when the cap is hit, and stops after four tries without progress. If your credits run out mid-job, the agent stops generating, waits for pending renders, edits and exports every variation whose clips have all rendered, and tells you which shots are missing.

## Examples

| File | What it shows |
|---|---|
| [examples/variations-the-wrong-gift.md](examples/variations-the-wrong-gift.md) | "The Wrong Gift" as 9:16 and 16:9 variations: how the prompts change per ratio and per style |
| [examples/christmas-the-wrong-gift.md](examples/christmas-the-wrong-gift.md) | Complete storyboard, every prompt written out: "The Wrong Gift", 3D cartoon, Christmas, 45 s |
| [examples/christmas-snowed-in.md](examples/christmas-snowed-in.md) | Complete storyboard: "Snowed In", Anime, Christmas, 30 s, two photos (star and co-star) |

## Files

| File | Use it for |
|---|---|
| [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) | **The prompt to paste** into a chat. Loads PLAYBOOK.md from GitHub |
| [PLAYBOOK.md](PLAYBOOK.md) | **The full instructions** the AI reads from GitHub (or from a Project source). Its last line is the END OF PLAYBOOK marker |
| `playbook/` part files | The same playbook in four parts, for when the full page comes back cut off: [part 1](https://raw.githubusercontent.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/playbook/part-1-rules-intake-script.md) (Sections 0–2), [part 2](https://raw.githubusercontent.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/playbook/part-2-style-and-character.md) (3–4), [part 3](https://raw.githubusercontent.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/playbook/part-3-shots-and-prompts.md) (5–6), [part 4](https://raw.githubusercontent.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/playbook/part-4-edit-deliver-troubleshoot.md) (7–9) |
| [CHATGPT_SETUP.md](CHATGPT_SETUP.md) | **ChatGPT:** the four routes (desktop built-in browser, cloud browser, Project, Codex), the Full access setting, the Project loader and where each prompt goes |
| [PROMPT_COMPACT.md](PROMPT_COMPACT.md) | About 16,700 characters: a backup reference file next to PLAYBOOK.md in a Project, or a paste when GitHub is unreachable. Too long for Custom Instructions, and not guaranteed to fit Project instructions |
| [skills/christmas-mini-dramas-multiple-aspect-ratios/](skills/christmas-mini-dramas-multiple-aspect-ratios/) | Agent Skill version with the VideoExpress UI map, the pacing and trim guide and the look and voice guide |
| [AGENTS.md](AGENTS.md) / [CLAUDE.md](CLAUDE.md) | Auto-loaded by Codex / Claude Code: read the instructions, run nothing, do the work in the browser |
| [docs/troubleshooting.md](docs/troubleshooting.md) | How to run it in each assistant, plus symptom → fix |
| [docs/community-entry.md](docs/community-entry.md) | Copy-ready text for the DualUp community page |
| [GITHUB_UPLOAD.md](GITHUB_UPLOAD.md) | How the files go into the GitHub repo |

## Make a ChatGPT Project or Claude Project (optional)
Add [PLAYBOOK.md](PLAYBOOK.md) as a Project file (source) and put the short loader from [CHATGPT_SETUP.md](CHATGPT_SETUP.md) in the Project instructions. Then every new chat in the Project can read the full playbook and resume an unfinished production from its checkpoint. [PROMPT_COMPACT.md](PROMPT_COMPACT.md) can sit next to it as a backup file. Don't put either full prompt in ChatGPT's Custom Instructions, and don't put your photo in the Project's files: upload it to VideoExpress as `STAR - photo`.

## Good to know
- **Live checks.** A small full run was done in the live app on 2026-12-18: a 3D cartoon test in 9:16 and 16:9, two shots each, from character anchor to two saved projects and two exports (1080×1920 and 1920×1080). Not yet verified live: a full-length 45-second drama, the Realistic style and 'both styles' (variations C and D), a co-star in the second reference slot, and a real uploaded photo (the test used an AI-generated portrait). See [CHANGELOG.md](CHANGELOG.md) for what is still to confirm.
- AI can still drift a little between versions: a face, a voice or a small detail may differ between the 9:16 and the 16:9 video, because every shot is generated again. The shared anchors, Character Bible lines and VOICE lines keep that to a minimum.
- Exports stay in **My Videos** for up to 50 days.
- Your photo and your character stay in your own VideoExpress Media Library (**My AI Images**), ready for your next drama. Nothing is ever shared to the public gallery, and voices are never cloned.

See [CHANGELOG.md](CHANGELOG.md) for what changed in v1.1.0.
