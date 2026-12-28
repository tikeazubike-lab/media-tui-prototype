# media-tui — prototype (screens & flows)

Interactive mockup for a standalone terminal app for media acquisition:
no agent, no model in the loop — Rust core, engine sidecars (yt-dlp nightly,
gallery-dl, ffmpeg, whisper, WhatsApp protocol), covering YouTube, Twitter/X,
Instagram, Facebook, TikTok and WhatsApp across the eight delivery modes.

**Review it rendered:** open the GitHub Pages URL (About panel → "View it
here"), or download `index.html` and open it in any browser — it is a single
self-contained file, no dependencies.

Six tabs: Jobs dashboard · New job wizard · Session vault · Import wizard
(cookie route + WhatsApp linked-device route) · QC report · Pipeline flow.

This is **layout and flow for approval** — not a final visual style.
Status: awaiting design review before the build phase.
