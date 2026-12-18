# AGENTS.md

This repository is a **prompt package**: **Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios**. It makes one mini drama from the user's photo as several finished VideoExpress videos (9:16 and 16:9 by default, optionally in 3D cartoon and Realistic). It contains no software.

## What to do
1. Open `PLAYBOOK.md` (the full instructions) and follow it exactly, starting at **Section 1 (Intake)**.
2. Do all production work in the VideoExpress web app (https://app.videoexpress.ai/) with your **browser tool**.
3. Optional reading: `examples/` (finished storyboards to imitate) and `skills/christmas-mini-dramas-multiple-aspect-ratios/references/` (UI click map, pacing and trim guide, look and voice guide with every style row).

The drama is a 3D cartoon by default; the user may name another style at intake (Realistic, Anime, Comic book, Watercolor, 2D cartoon or any look), and PLAYBOOK Section 3 gives the settings and texts for each. By default the same story is produced twice, as a vertical 9:16 and a landscape 16:9 video (variations A and B), each with its own shots, its own saved project and its own export; "both styles" adds C and D in a second style. The PLAYBOOK gives the variation rules.

## What NOT to do
- Do not run any commands, scripts, tests, installs, linters, Python, Node or shell.
- Do not build, validate, scan or package anything. There is no CLI.
- Do not run a capability audit, readiness check, model verification or approval gate.
- Do not ask the user for anything except the Section 1 intake, their photo (once, if it is missing), a sign-in, or a Terms/disclaimer/credits screen they must click themselves.

## Why
Earlier versions of this workflow shipped a CLI that sandboxed agents tried to run, which crashed the browser runtime. The only tool you need is the browser.
