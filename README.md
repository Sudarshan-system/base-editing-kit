# Base Video Editing Kit (Unconfigured Starter)

Clean base workspace with the 4 `ytb-edit-kit` agent skills—**not** configured for any specific niche, brand, or format yet.

## Included
- `.agents/skills/` — `about-me`, `design-system`, `edit`, `script-and-audio`
- `skills-lock.json` — skill source metadata (`Mohcen56/ytb-edit-kit`)

## Quick Setup
1. Open this folder in Antigravity IDE (or Claude Code / Cursor).
2. Install **FFmpeg** (required for video/audio processing).
   - Optional for full code-video rendering (`edit` skill): install **Node.js**, **Python**, `faster-whisper`, HyperFrames (`https://github.com/heygen-com/hyperframes`), and the `tools/` scripts from `https://github.com/Mohcen56/ytb-edit-kit`.
3. Tell your AI assistant in order:
   - **`run the about me interview`** → sets up your personal `brand/about_me/` profile
   - **`build my design system`** → sets up your own colors, fonts, captions, and pacing in `brand/design.md` & `brand/design.json`
   - Drop raw footage in the folder and say **`make me a edit`**
