# PROJECT_STATE.md

## Done
- Assigned dedicated British voice (`en-GB-RyanNeural`, `rate=+2%`, `pitch=-2Hz`) and antique-bronze instant `t=0.0` hook caption identity in `main.py`.
- Upgraded script prompt to 5–6 scenes / 75–95 words (28–36s target) with `<62`-word retry guard, closing Stoic comment question, and `_clean_stoic_title`.
- Added topic + title token-overlap deduplication (`_is_duplicate_stoic_item`, `_ensure_unique_title`) in `auto_pilot.py` alongside philosopher rotation.
- Focused Shorts to 1x/day US prime-time (`22:00 UTC`, 18h spacing in `uploader.py` & `daily_stoic_shorts.yml`) and reduced `weekly_long_stoic.yml` to 1x/week (Sunday `16:00 UTC`); verified with `py_compile` + unit checks.

- (`2026-12-01`) Tightened script length guard to `64–88` words (`26–33s` sweet spot; Nov 30 `32s` Short hit `85` views in 3h) with `_cap_script_words(max_words=92)`, binary comment CTA, and routed fallback + `_ensure_unique_title` through expanded `_clean_stoic_title`; verified with `py_compile` + unit tests.
- (`2026-12-05`) Moved `.github/workflows/daily_stoic_shorts.yml` cron from `45 17 * * *` (`17:45 UTC`) to `37 9 * * *` (`09:37 UTC`) to absorb GitHub Actions cron lag ahead of the `22:00 UTC` publish slot.
- (`2026-12-09`) Integrated deterministic HyperFrames + GSAP + p5.brush (`stoic_template.html`) renderer into `main.py`, `hyperframes/package.json`, `.gitignore`, and `.github/workflows/daily_stoic_shorts.yml` (with MoviePy fallback). Verified end-to-end render (`Stoic_Why_Marcus_Aurelius_Never_Complaine.mp4`, `24.73s`, `1080x1920 @ 30fps`, `h264 + aac`, zero browser errors) and copied sample to `C:\Users\Admin\Desktop\HyperFrames_Samples\stoic_bot_sample.mp4`.

## Current State
- `youtube-shorts-stoic-bot` upgraded with HyperFrames + GSAP + p5.brush, verified, and pushed to `origin/main` (cron `09:37 UTC` -> publishes `22:00 UTC`).

## Next Step
- Monitor the next scheduled GitHub Actions `daily_stoic_shorts.yml` run for SwiftShader render time and YouTube upload.
