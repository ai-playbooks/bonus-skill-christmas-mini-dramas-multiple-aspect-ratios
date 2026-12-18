# Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios (v1.0.0)

**One photo, one story, and you get back the same Christmas mini drama as a vertical 9:16 video for TikTok, Reels and Shorts and a landscape 16:9 video for YouTube and TV.**

This is a bonus skill for [Christmas Mini Dramas](https://github.com/ai-playbooks/christmas-mini-dramas). Everything the base workflow does stays the same: your AI agent works inside [VideoExpress](https://app.videoexpress.ai/), turns your photo into a character in your chosen style (3D cartoon by default) that keeps your likeness, writes a fast hook-first story with heart, gives every character a voice designed in words (no cloning, no uploads), dresses it for Christmas unless you pick another theme, generates every shot, cuts the dead air and exports. No audits, no approval stops.

## What this bonus skill adds

- **Several finished videos from one story.** The story, script, cast, lines and voices are written once. Each version (a "variation") is then generated as its own set of shots, saved as its own VideoExpress project and exported as its own MP4.
- **Both ratios by default:** a vertical **9:16** (1080×1920) and a landscape **16:9** (1920×1080). Say "only 9:16" or "only 16:9" if you want just one.
- **Optional "both styles":** every ratio in **3D cartoon and Realistic**, so 4 videos in total.
- **Shots are made again for each ratio, never cropped.** The 16:9 shots are composed for a wide frame (subject on a third, the set visible on both sides), so nothing important is cut off.
- **Clear names:** every clip starts with its variation code and shot number (`A-S07 —`, `B-S07 —`), and each project is saved as `[Title] – 9:16 – [Style]` or `[Title] – 16:9 – [Style]`.

![Christmas Mini Dramas](assets/thumbnail/thumbnail-1200x630.png)

**Community page:** [Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios](https://community.dualup.com/@videoexpress/workflows/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios) (page coming soon)

## Quick start (3 minutes)

1. **Sign in** to https://app.videoexpress.ai/.
2. **Upload your photo:** one clear, front-facing, head-and-shoulders photo (good light, no filter, one face). In VideoExpress: **Media Library** (right sidebar) → **My Media** → **Images** → **Upload file** → **+ Add files**, set **Media name** to `STAR - photo`, click **Upload files**.
   *By uploading it you confirm it's you, or an adult who agreed to it. No photos of children, celebrities or public figures.*
3. Open a **new chat that can control a browser**:
   - **ChatGPT (Mac/Windows app):** first set **Settings → General → Permissions → Full access** and choose Full access in the chat's permissions menu. Without it the browser automation can't start. See [CHATGPT_SETUP.md](CHATGPT_SETUP.md).
   - **Claude:** Claude in Chrome, or the Claude desktop app's built-in browser.
4. **Paste the short prompt** from [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) (everything below the line). It tells the AI to open the full [PLAYBOOK.md](PLAYBOOK.md) from this public repo in its browser. No GitHub login is needed.
5. **Answer the one question** (or fill in the lines at the end of the prompt):
   - **Your photo:** say it's uploaded as `STAR - photo`, and give your character's name if you like
   - **Story:** e.g. "My grandma swaps my handmade gift with the fancy one", or "surprise me"
   - *(optional)* **Style:** 3D cartoon unless you name another (Realistic, Anime, Comic book, Watercolor, 2D cartoon, or any look)
   - *(optional)* **Theme:** Christmas unless you name another
   - *(optional)* **Co-star:** a second adult's photo, uploaded as `COSTAR - photo`, and who they are to you
   - *(optional)* **Length:** default 45 seconds (30–90 s)
   - *(optional)* **Aspect ratios:** both 9:16 and 16:9 unless you say "only 9:16" or "only 16:9"
   - *(optional)* **Style variations:** reply "both styles" to get every ratio in 3D cartoon and Realistic
6. **Wait.** The agent makes your character, produces every variation, trims and exports each one, then sends you one download link per video.

The agent only comes back to you if it can't find your photo, or if VideoExpress needs you to sign in, accept its one-time Terms or Consistent Character disclaimer, or top up credits.

## Variations

| Code | Ratio | Style | Size | Where it fits |
|---|---|---|---|---|
| **A** | 9:16 vertical | your style (3D cartoon by default) | 1080×1920 | TikTok, Instagram Reels, YouTube Shorts |
| **B** | 16:9 landscape | your style | 1920×1080 | YouTube, TV, websites |
| **C** | 9:16 vertical | second style (only with "both styles") | 1080×1920 | TikTok, Instagram Reels, YouTube Shorts |
| **D** | 16:9 landscape | second style (only with "both styles") | 1920×1080 | YouTube, TV, websites |

- Default: **A and B** (2 videos). "Only 9:16" → A. "Only 16:9" → B.
- "Both styles": A and B in **3D cartoon**, C and D in **Realistic** (4 videos). If you named another style, such as Anime, that style plus Realistic.
- Variations are built in order A → B → C → D.

## How it works

| Stage | What the agent does in VideoExpress |
|---|---|
| Plan (once) | Title, story, script, shot list, lines, cast, theme kit and VOICE lines, shared by every variation |
| Photo → character (once per style) | **Stylize Character** turns your photo into your style (Realistic skips this and uses your photo itself), then a chest-up **character anchor** is made. With "both styles" each character gets two anchors: one 3D, one Realistic |
| Shots (per variation) | Every shot is generated again for every variation: a start image in that ratio (**Vertical 9:16** or **Landscape 16:9** in *Create Video From Prompt*), then the video. All shots of A first, then B, then C, then D |
| Edit (per variation) | **New** project, canvas set to **Vertical 9:16** or **Landscape 16:9**, only that variation's clips on track 1, **Auto Align Clips** |
| **Dead-air trim** (per variation) | Every frozen or silent head and tail cut out, gaps closed, as in the base workflow |
| Save and export (per variation) | Saved as `[Title] – 9:16 – [Style]` or `[Title] – 16:9 – [Style]`, exported at High / FullHD / MP4. The agent starts the next variation without waiting for the export |
| Delivery | One message with one line per variation: duration, size, download link and project name |

If one variation can't be finished, the others are still delivered, with one line saying which one failed and why.

## Credits and time

Each variation is generated separately, so **2 variations use about 2× the credits and time of one video, and 4 use about 4×.** A 45 s drama is about 15 shot images plus 15 videos per variation, plus the character images (once per style) and a few retries. VideoExpress renders up to 5 videos in parallel; the agent waits and retries when the cap is hit. If your credits run out mid-job, the agent stops generating, finishes and exports every variation whose shots are complete, and tells you which ones are missing.

## Examples

| File | What it shows |
|---|---|
| [examples/variations-the-wrong-gift.md](examples/variations-the-wrong-gift.md) | "The Wrong Gift" as 9:16 and 16:9 variations: how the prompts change per ratio and per style |
| [examples/christmas-the-wrong-gift.md](examples/christmas-the-wrong-gift.md) | Complete storyboard, every prompt written out: "The Wrong Gift", 3D cartoon, Christmas, 45 s |
| [examples/christmas-snowed-in.md](examples/christmas-snowed-in.md) | Complete storyboard: "Snowed In", Anime, Christmas, 30 s, two photos (star and co-star) |

## Files

| File | Use it for |
|---|---|
| [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) | **The prompt to paste.** Short, and loads PLAYBOOK.md from GitHub |
| [PLAYBOOK.md](PLAYBOOK.md) | **The full instructions** the AI reads from GitHub |
| [CHATGPT_SETUP.md](CHATGPT_SETUP.md) | **ChatGPT:** the Full access setting it needs, plus an optional Project/custom GPT setup |
| [PROMPT_COMPACT.md](PROMPT_COMPACT.md) | About 11,300 characters, for ChatGPT Project instructions or Claude Project instructions (too long for a custom GPT) |
| [skills/christmas-mini-dramas-multiple-aspect-ratios/](skills/christmas-mini-dramas-multiple-aspect-ratios/) | Agent Skill version with the VideoExpress UI map, the pacing and trim guide and the look and voice guide |
| [AGENTS.md](AGENTS.md) / [CLAUDE.md](CLAUDE.md) | Auto-loaded by Codex / Claude Code: "run nothing, use the browser" |
| [docs/troubleshooting.md](docs/troubleshooting.md) | How to run it in each assistant, plus symptom → fix |
| [docs/community-entry.md](docs/community-entry.md) | Copy-ready text for the DualUp community page |
| [GITHUB_UPLOAD.md](GITHUB_UPLOAD.md) | How the files go into the GitHub repo |

## Make a ChatGPT Project or Claude Project (optional)
Paste [PROMPT_COMPACT.md](PROMPT_COMPACT.md) (the part below the line) into the instructions field and turn on browsing/agent capability. Then every new chat starts with the intake question. Don't put your photo in the project's files: upload it to VideoExpress as `STAR - photo`.

## Good to know
- **No full live run yet.** The photo-to-character step, the **Landscape 16:9** button and the **New** project menu were checked in the live app on 2026-12-18; a full run from intake to exported videos has not been done. Still to confirm: the **New** project step keeping queued exports, likeness and voice matching between the 9:16 and 16:9 versions, and Realistic and 3D variations of the same story (see [CHANGELOG.md](CHANGELOG.md), "Not yet verified live").
- AI can still drift a little between versions: a face, a voice or a small detail may differ between the 9:16 and the 16:9 video, because every shot is generated again. The shared anchors, Character Bible lines and VOICE lines keep that to a minimum.
- Exports stay in **My Videos** for 40 days.
- Your photo and your character stay in your own VideoExpress Media Library (**My AI Images**), ready for your next drama. Nothing is ever shared to the public gallery, and voices are never cloned.

See [CHANGELOG.md](CHANGELOG.md) for what changed in v1.0.0.
