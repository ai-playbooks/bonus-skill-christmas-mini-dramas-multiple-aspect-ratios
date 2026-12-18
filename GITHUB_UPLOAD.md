# Putting v1.0.0 on GitHub

Repo: https://github.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios

The repo exists in the `ai-playbooks` organization and is **public**, so the short prompt can load `PLAYBOOK.md` from the raw link without a login:
`https://raw.githubusercontent.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/PLAYBOOK.md`

This is the first release of the repo: **Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios** v1.0.0, a fork of [Christmas Mini Dramas](https://github.com/ai-playbooks/christmas-mini-dramas) 2.0.0 that makes one story as a 9:16 and a 16:9 video (and, with "both styles", in 3D cartoon and Realistic).

## (a) The repo: file tree

```
bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/
├── README.md               ← start here (what it does, quick start, variations)
├── SYSTEM_PROMPT.md        ← the short copy-paste prompt (loads PLAYBOOK.md from GitHub)
├── PLAYBOOK.md             ← the full instructions the AI reads from GitHub
├── PROMPT_COMPACT.md       ← short version for instruction-length limits
├── CHATGPT_SETUP.md        ← ChatGPT: Full access + optional Project/GPT setup
├── AGENTS.md               ← tells Codex: run nothing, browser only
├── CLAUDE.md               ← tells Claude Code: run nothing, browser only
├── CHANGELOG.md
├── GITHUB_UPLOAD.md        ← this file
├── .gitignore              ← keeps users' photos out of the repo
├── assets/
│   └── thumbnail/
│       ├── thumbnail-1200x630.png
│       ├── thumbnail-animated.gif
│       ├── thumbnail-animated.mp4
│       └── thumbnail.html
├── docs/
│   ├── community-entry.md  ← paste into the DualUp community page
│   └── troubleshooting.md  ← how to run it + symptom → fix
├── examples/
│   ├── README.md
│   ├── variations-the-wrong-gift.md
│   ├── christmas-the-wrong-gift.md
│   └── christmas-snowed-in.md
└── skills/
    └── christmas-mini-dramas-multiple-aspect-ratios/
        ├── SKILL.md
        └── references/
            ├── videoexpress-ui-map.md     ← exact VideoExpress controls
            ├── fast-pacing-and-trim.md    ← pacing + dead-air trimming
            └── cartoon-look-and-voice.md  ← per-style look, theme kit, voice lines
```

Upload **everything inside the `bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/` folder**. The folder is the source of truth if this tree and the folder ever differ. Never upload a real photo of anyone: the examples describe their photos in words.

## (b) Option 1: GitHub website (no terminal)

1. Open https://github.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios.
2. Click **Add file → Upload files** (on an empty repo: **uploading an existing file**). Drag in everything from the folder: the files *and* the `assets`, `docs`, `examples` and `skills` folders. GitHub keeps the folder structure.
3. Commit message: `v1.0.0: Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios`. Click **Commit changes**.
4. Check the tree on GitHub against section (a).
5. **Tag:** **Releases → Draft a new release → Choose a tag →** type `v1.0.0` → **Create new tag** → title `v1.0.0` → **Publish release**.

`.gitignore` starts with a dot and may be hidden in Finder. Press **Cmd+Shift+.** to show it before dragging.

## (b) Option 2: terminal

Run these one at a time from inside the folder.

```bash
git init
```

```bash
git remote add origin https://github.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios.git
```

```bash
git add -A
```

```bash
git status
```

Check that no photo of a real person is listed, then commit:

```bash
git commit -m "v1.0.0: Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios"
```

```bash
git branch -M main
```

```bash
git push -u origin main
```

Tag the release:

```bash
git tag -a v1.0.0 -m "v1.0.0: Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios"
```

```bash
git push origin v1.0.0
```

If the folder is already a git repository, skip `git init`, and skip `git remote add` if `git remote -v` already shows the URL above. If the push is rejected because the GitHub repo already has commits (for example a starter README), use Option 1 instead, or ask whoever manages the repo to merge.

## (c) Add the DualUp community page

Page (new entry): https://community.dualup.com/@videoexpress/workflows/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios

1. Create a new workflow entry with the slug `bonus-skill-christmas-mini-dramas-multiple-aspect-ratios`.
2. Paste the content of **`docs/community-entry.md`**, including the full system prompt in its code block.
3. Set **Version** to `1.0.0`.
4. Set the title, short description and tags from the top of `docs/community-entry.md`.
5. Use the thumbnail `assets/thumbnail/thumbnail-1200x630.png`.
6. Save or publish.

**Rolling back:** every version stays in git history. On GitHub, open **Commits**, find the commit you want, and **Browse files** to see or download it.
