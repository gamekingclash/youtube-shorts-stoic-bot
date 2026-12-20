# PROJECT_STATE.md

## Done
- Assigned dedicated British voice (`en-GB-RyanNeural`, `rate=+2%`, `pitch=-2Hz`) and antique-bronze instant `t=0.0` hook caption identity in `main.py`.
- Upgraded script prompt to 5–6 scenes / 75–95 words (28–36s target) with `<62`-word retry guard, closing Stoic comment question, and `_clean_stoic_title`.
- Added topic + title token-overlap deduplication (`_is_duplicate_stoic_item`, `_ensure_unique_title`) in `auto_pilot.py` alongside philosopher rotation.
- Focused Shorts to 1x/day US prime-time (`22:00 UTC`, 18h spacing in `uploader.py` & `daily_stoic_shorts.yml`) and reduced `weekly_long_stoic.yml` to 1x/week (Sunday `16:00 UTC`); verified with `py_compile` + unit checks.

- (`2026-12-01`) Tightened script length guard to `64–88` words (`26–33s` sweet spot; Nov 30 `32s` Short hit `85` views in 3h) with `_cap_script_words(max_words=92)`, binary comment CTA, and routed fallback + `_ensure_unique_title` through expanded `_clean_stoic_title`; verified with `py_compile` + unit tests.
- (`2026-12-05`) Moved `.github/workflows/daily_stoic_shorts.yml` cron from `45 17 * * *` (`17:45 UTC`) to `37 9 * * *` (`09:37 UTC`) to absorb GitHub Actions cron lag ahead of the `22:00 UTC` publish slot.
- (`2026-12-09`) Integrated deterministic HyperFrames + GSAP + p5.brush (`stoic_template.html`) renderer into `main.py`, `hyperframes/package.json`, `.gitignore`, and `.github/workflows/daily_stoic_shorts.yml` (with MoviePy fallback).
- (`2026-12-09`) Upgraded `hyperframes/stoic_template.html` to Finance-grade lit 3D classical temple colonnade (`28` marble/bronze columns + scrolling bronze `GridHelper` + `STOIC EQUILIBRIUM` live SVG HUD panel, added `three@^0.183.2` to `hyperframes/package.json` & `package-lock.json`) and verified `stoic_v2_sample.mp4` (`24.73s`, `1080x1920 @ 30fps`, `h264 + aac`, `0` browser errors).

- (2026-12-12) Upgraded `hyperframes/stoic_template.html` to **120 deterministic visual variants** (6 lit 3D scene architectures x 5 curated color palettes x 4 middle HUD panels, seeded by title hash) so consecutive daily uploads never look visually identical; verified 0 lint errors and 0 `PAGEERROR` via 1fps headless Chrome smoke render.

## Current State
- `youtube-shorts-stoic-bot` upgraded with the lit 3D temple colonnade + live equilibrium HUD template, verified locally, and pushed to `origin/main` (cron `09:37 UTC` -> publishes `22:00 UTC`).

## Next Step
- Monitor the next scheduled GitHub Actions `daily_stoic_shorts.yml` run for SwiftShader render time and YouTube upload.

- (`2026-12-20`) Reverted workflow RENDER_ENGINE to moviepy after Dec 9-19 HyperFrames 3D drop (465.6 -> 69.9 -> 39.2 avg views; 15.7m render time) and raised title truncation cap from 52 -> 90 chars in main.py.
