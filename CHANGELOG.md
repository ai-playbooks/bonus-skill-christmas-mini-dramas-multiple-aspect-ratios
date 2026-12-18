# Changelog

## 1.0.0 (2026-12-18): first release of Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios

Forked from [Christmas Mini Dramas](https://github.com/ai-playbooks/christmas-mini-dramas) 2.0.0. Everything in the base workflow stays (photo → character, style table, Christmas default theme, prompt-designed voices, fast pacing, dead-air trim, no preflight, no approval stops) except the changes below.

- **New repo and name:** product **Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios**, agent persona **Christmas Mini Drama Producer (Multiple Aspect Ratios)**, repo `ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios`, skill `skills/christmas-mini-dramas-multiple-aspect-ratios/`, community slug `bonus-skill-christmas-mini-dramas-multiple-aspect-ratios`.
- **One story, several finished videos ("variations").** Each variation is its own set of shots, its own saved VideoExpress project and its own export.
- **Two new optional intake lines** after Length: **Aspect ratios** (default: both 9:16 and 16:9; or "only 9:16" / "only 16:9") and **Style variations** ("both styles" = 3D cartoon and Realistic; default one style). The intake says plainly that 2 variations use about 2× the credits and time, and 4 use about 4×. The optional fill-in lines in `SYSTEM_PROMPT.md` gain `Aspect ratios:` and `Style variations:`.
- **Variation codes:** A = 9:16 primary style, B = 16:9 primary style, C = 9:16 second style, D = 16:9 second style. 1, 2 or 4 variations, built in order A → B → C → D. With "both styles" the pair is 3D cartoon + Realistic (a named non-Realistic style + Realistic if the user named one).
- **Shared once:** title, script, storyboard, shot list, lines, cast, theme kit, Short Tags, VOICE lines (only the closing clause differs for Realistic), trim targets. **Per style:** Stylize Character, one anchor per character, STYLE TAG, AVOID LINE, Image Type, VOICE and MOUTH clauses. **Per variation:** every start image, every video, the project and the export. A 9:16 clip is never cropped or reused for 16:9.
- **Ratio rules:** the 16:9 variations use **Landscape 16:9** in Create Video From Prompt and in the editor, say `horizontal 16:9` wherever the base says `vertical 9:16`, and add a wide-composition note to image prompts (subject on a third, set visible on both sides, nothing important in the outer 5% of the frame). Export 1080×1920 for 9:16 and 1920×1080 for 16:9.
- **Shot tags carry the variation code:** `A-S07 —`, `B-S07 —`, `C-S07 —`, `D-S07 —`, so each variation's clips can be found in the Media Library.
- **Assembly per variation:** **New** project → canvas format → only that variation's clips on track 1 → **Auto Align Clips** → dead-air trim (variation A's trim amounts as the starting point) → **Save** as `[Title] – 9:16 – [Style]` or `[Title] – 16:9 – [Style]` → **Export Video** → next variation without waiting for the export.
- **Cards:** the production card lists the variations; the final delivery has one line per variation with duration, size, download link and project name.
- **Failure handling:** a failed variation never blocks the others. If credits run out mid-job, the agent stops generating, exports every variation whose shots are complete and says which are missing.
- New example: `examples/variations-the-wrong-gift.md`. README, troubleshooting, AGENTS.md, CLAUDE.md, CHATGPT_SETUP.md and GITHUB_UPLOAD.md updated to match.

### Checked in the live app (2026-12-18)

- **Stylize Character**: the six styles (Realistic, 3D Pixar, Anime, Comic Book, Line Art, Watercolor), **Create Image** and **Save Image**; the result is saved to **My AI Images**.
- **Create Video From Prompt**: the **Landscape 16:9** and **Vertical 9:16** buttons, the five **Image Type** options, **Use Creative mode**, and a 16:9 start image made with **Image Type: 3D**.
- The top-right menu has **New** and **Open**; **Save** and **Export Video** are buttons at the top of the editor.
- Ticking **Use Consistent Character** shows the one-time **Disclaimer** with **I Agree**, which the user must click.

### Not yet verified live

No full run from intake to exported videos has been done yet, for this bonus skill or for the base workflow (Christmas Mini Dramas 2.0.0). It was written from the VideoExpress 3.5 screen maps and the base workflow. These points in particular need a signed-in run to confirm:
- The **New** project step keeping the previous variation's queued export.
- Likeness and voice matching between the 9:16 and 16:9 versions of the same story.
- Realistic and 3D variations of the same story ("both styles").
- Everything listed under the base workflow's own "Not yet verified live" below.

## Base workflow history (Christmas Mini Dramas)

The entries below are the history of the base workflow, [Christmas Mini Dramas](https://github.com/ai-playbooks/christmas-mini-dramas), which this bonus skill was forked from.

## 2.0.0 (2026-12-18): first release as christmas-mini-dramas

- **New repo and name:** product **Christmas Mini Dramas**, agent persona **Christmas Mini Drama Producer**, repo `ai-playbooks/christmas-mini-dramas`, skill `skills/christmas-mini-dramas/`. The history it inherits is listed below.
- **Style is a user input.** The intake asks for an optional **Style**: **3D cartoon** unless the user names another (Realistic, Anime, Comic book, Watercolor, 2D cartoon, or any look such as claymation or line art). One style for the whole drama. PLAYBOOK Section 3 has one row per style: **Stylize Character** preset, **Image Type**, STYLE NOUN, STYLE TAG, STYLE TAG SHORT, STYLE AVOID (plus a COMMON AVOID), the VOICE closing clause and the MOUTH CLAUSE. Rows: 3D cartoon (default), Realistic, Anime, Comic book, Watercolor, Line art, 2D cartoon and Any other look.
- **Use Creative mode is ON for every style**, set after the style's **Image Type** (ticking Creative mode greys out the dropdown).
- **Your photo → a character in your style.** The user uploads one photo to the VideoExpress Media Library as `STAR - photo` (co-star: `COSTAR - photo`). The agent runs **Stylize Character** with the style's preset (**Style: 3D Pixar** by default; Anime, Comic Book, Watercolor, Line Art), or **Smart Edit** for 2D cartoon and other looks; **Realistic** skips the restyle and uses the photo itself as the reference. It then builds a chest-up **character anchor** in *Create Video From Prompt*, with a likeness check (one retry) and fallbacks: Smart Edit → raw photo in **Reference Photo** → Bible-only character.
- **Consent rule (Rule 9):** only the user or an adult who agreed; no photos of children, celebrities or public figures; an affectionate portrayal in the chosen style; every other character invented. New Rule 10: family-friendly.
- **3D cartoon look texts:** a feature-film STYLE TAG ("3D Pixar-style animated feature-film look…"), a STYLE TAG SHORT for video prompts and an AVOID LINE against plastic, photoreal, anime and video-game looks. If a prompt is refused for its wording, `3D Pixar-style` becomes `Premium 3D` (other styles: brand, studio or artist words are replaced by craft words).
- **Reference slots for characters:** each character's anchor goes into **Reference Photo** / **Reference Photo 2**, with "Reference image 1 is NAME…" in the image prompt.
- **Voices designed in the prompt:** a fixed VOICE line per speaking character, pasted verbatim into every video prompt; the line comes "after one quick breath"; an allowed and a banned list of delivery tags. No cloning, no uploads, no music. Realistic swaps the closing clause to natural film acting.
- **Christmas is the default theme**, as a theme kit (story, wardrobe, sets, props, light, palette, sound, THEME TAG, THEME CUE), with rules for swapping in any other theme or "no theme". Twelve Christmas premises for "surprise me".
- **Story structure with heart:** hook, want, escalation, low point, twist at S(round(N × 0.7)), a silent heart beat, payoff and comic button.
- **Length is 30–90 s** (default 45 s), so every drama has room for the full beat structure.
- **Intake:** one question for photo, story, style (optional, default 3D cartoon), theme (optional, default Christmas), co-star and length.
- **Project name:** saved as "[Title] – Mini Drama".
- **Prompt sizes:** `SYSTEM_PROMPT.md` below the line is about 3,700 characters; `PROMPT_COMPACT.md` is under 8,000 characters.
- New examples: `examples/christmas-the-wrong-gift.md` (3D cartoon, 45 s) and `examples/christmas-snowed-in.md` (Anime, 30 s, two photos). New skill reference `cartoon-look-and-voice.md` with the full per-style tables.

### Not yet verified live

Nothing in v2.0.0 has been tested in the live app yet. It was written from the VideoExpress 3.5 screen maps and sibling workflows; a first full test run is still pending. These points in particular need a signed-in run to confirm:
- **Stylize Character** output (likeness quality) and where **Save Image** saves it.
- **Image Type** with **Use Creative mode** ON (whether the greyed-out Image Type still affects the image).
- Likeness carried through the **Reference Photo** slot.
- A prompt-designed voice holding across shots.
- The non-default style rows (Realistic, Anime, Comic book, Watercolor, Line art, 2D cartoon, Any other look): presets, Image Types and style texts.

## Base workflow's inherited history (realistic-mini-dramas)

### 1.1.1 (2026-10-23): Full access note first

- **Root cause confirmed:** on Mac and Windows, ChatGPT's browser automation can't start unless the chat is in **Full access** mode (Settings → General → Permissions, then selected in the chat). The earlier "process launcher failed" errors were this, not VideoExpress and not the long paste.
- The prompt's **first message now shows a Full access NOTE** with a 3-step guide (plus Mac Screen Recording/Accessibility) before asking for the topic. Claude and other assistants skip the note.
- Browser/process errors during a run now trigger the same note and a "reply done" wait, then a new browser session.
- `CHATGPT_SETUP.md`, README, troubleshooting, PROMPT_COMPACT and the community page updated to match.

### 1.1.0 (2026-10-23): load the playbook from GitHub

- **`SYSTEM_PROMPT.md` is now a short prompt (about 2,500 characters)** that tells the AI to open the full instructions from GitHub in its browser: `https://raw.githubusercontent.com/ai-playbooks/realistic-mini-dramas/main/PLAYBOOK.md`, falling back to the github.com page. It's public, so no login is needed. Short enough that ChatGPT keeps it as text instead of turning it into a file.
- **New `PLAYBOOK.md`:** the full instruction set, moved here from the old long SYSTEM_PROMPT. Updating it on GitHub updates every user at once.
- The prompt says which browser to use: the connected external browser if there is one, otherwise the built-in browser, both for reading GitHub and for working in VideoExpress.
- Built-in fallback essentials, so the AI can still produce if GitHub won't load.
- README, CHATGPT_SETUP, AGENTS/CLAUDE.md, the skill, the examples and the community page now point to PLAYBOOK.md.

### 1.0.1 (2026-10-23): ChatGPT paste fix

- **CHATGPT_SETUP.md:** ChatGPT turns long pastes into a file and then fails to open it ("file read is failing", "process launcher failed"). The instructions now go in Project or custom GPT Instructions, and you send a short first message.
- Both prompts now forbid opening "pasted text" attachments or starting local processes, and say how to recover when the browser-control session exits.
- README and troubleshooting point ChatGPT users to the new setup.

### 1.0.0 (2026-10-23): zero-preflight browser workflow

A rewrite that makes the workflow run out of the box in ChatGPT and Claude through browser automation alone.

#### Removed
- The Python CLI (`mini-drama`, `src/mini_drama/`), unit tests (`tests/`) and JSON schemas (`schemas/`). In sandboxed agents like Codex, running these tripped the "process security error" that also took down the browser runtime.
- The capability audit, model-name verification, readiness report, approval gates (A/B/C/E), state machine and operation-count limits.
- Instructions to read other repo files before starting.
- Old example packs (`returned-key`, `farmer-zombie`, `-v2`, `-v3-3d`) and the observation docs (`browser-regression`, `capabilities`, `evidence-ledger`, `run-report`). They remain in git history.

#### Added / changed
- **Self-contained prompt** (`SYSTEM_PROMPT.md`): paste it as text and it carries everything. Browser only: no code, no terminal, no file reading.
- **Compact prompt** (`PROMPT_COMPACT.md`) for platforms with instruction-length limits.
- **One intake question:** topic, style (Realistic / 3D / 2D / other), an optional reference video and an optional length (default 45 s).
- **Style routing:** Realistic → Image Type *Photorealistic (Cinematic)* with Creative mode **off**. 3D / 2D / other → matching Image Type with Creative mode **on**.
- **Consistent characters through VideoExpress** (+ Consistent Character, then Use Consistent Character on each shot), with a verbatim Character Bible as fallback.
- **Fast-paced generation:** clips are generated at 4 s (action) or 5 s (dialogue). Prompts start motion on frame 1 and end on the action. Lines are 8 words or fewer, with one speaker per shot. S01 is the hook.
- **Mandatory dead-air trim pass** in the VideoExpress timeline before export (2.5–3.5 s per clip, no gaps), with a fixed fallback trim when the agent can't play media.
- **9:16 vertical** is the default everywhere, exported at FullHD 1080×1920 mp4.
- **Never-stop error table:** retry another way, switch browser tool, and ask the user only for login, terms or credits.
- `AGENTS.md` (Codex) and `CLAUDE.md` (Claude Code) say run nothing and use the browser.
- New examples, `docs/troubleshooting.md`, an updated `docs/community-entry.md` and `GITHUB_UPLOAD.md`.

### 0.3.0 (2026-10-23)
- Browser-startup recovery branch, and live-default model policy (a hidden model name no longer blocked).
- Still required an audit phase, approval gates and operation limits, and pointed agents at the local CLI.

### 0.2.0 (2026-10-23)
- Live-tested per-shot recipe (three "Hold the Line" pilots), 5-parallel queue cap documented, thumbnail added.

### 0.1.0
- Initial candidate: four-shot dialogue pilot ("The Returned Key"), dry-run CLI only.
