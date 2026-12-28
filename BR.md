# BR — media-tui (working name)

**Business requirements & deliverables checklist — the "don't deviate" contract**
Status: DRAFT for review · 2026-12-28 · supersedes: conversation of 2026-12-28 (screens approved)

> **How to use this document.** This is the source of truth for scope. Any feature,
> change, or "while we're at it" starts here: amend the BR first, then build.
> If a decision is not in this document, it is not yet a decision — ask.

---

## 1. Original intention (north star)

A **standalone terminal application** for acquiring media from the internet:

- **No agent, no model anywhere in the loop.** The app is self-contained from
  intent to verified local file.
- **TUI, Rust core** — fast and lightweight; runs on the Netcup server
  (4 cores · 8 GB RAM · 250 GB disk free — the budget it must fit in).
- **Six platforms** across the same **eight delivery modes**: YouTube,
  Twitter/X, Instagram, Facebook, TikTok, WhatsApp — phased simplest →
  most complex.
- **Sessions are first-class.** Cookies (and linked-device sessions) are the
  load-bearing wall of every platform; the app owns them: guided import, live
  health probes, scoped re-auth. This is not convenience — on a datacenter IP,
  nothing works without a live session.
- **Quality is verifiable, not promised.** A QC gate (the template's contract:
  truncation, audio span, full decode, silence) must pass before any delivery.
- **Local files only. Never upload. Ever.**
- Codec choice is a **named profile** (modern default · compatible ·
  legacy smart TV), never raw codec guessing.

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **Delivery mode** | one of the eight output shapes (see §3) |
| **Job** | one request: platform + URL(s) + mode + options + session profile |
| **Session profile** | a validated login (cookie set or linked device) in the vault |
| **Engine sidecar** | an external specialist binary (yt-dlp, ffmpeg…) driven over JSON/stdio |
| **QC gate** | the verification step that must report ALL PASS before delivery |
| **Codec profile** | modern / compatible / legacy smart TV — a preset over quality+codec+container |

## 3. MVP — what ships first

**In scope (MVP):**

- [ ] **Platform: YouTube only** (fully working beats mostly-working everywhere)
- [ ] **All 8 delivery modes**: 1 single video · 2 timestamp-labelled segments
      (YouTube chapter names) · 3 playlist files · 4 playlist joined ·
      5 single audio · 6 audio playlist · 7 transcribed audio ·
      8 transcribed non-English audio (verbatim or translated)
- [ ] **Options wizard** with codec profiles: modern (AV1/VP9+Opus, mkv) ·
      compatible (H.264/AAC, mp4) · legacy smart TV (480p, H.264 Baseline 3.0 +
      AAC-LC 44.1 kHz, mp4, moov-before-mdat check, re-encode only on device
      rejection) — plus per-mode fields (split source, naming, ranges, format)
- [ ] **Import wizard, variant A (cookies)**: guided per-platform export →
      conversion (JSON/header/Netscape) → **live probe** → vault profile
- [ ] **Session vault**: encrypted at rest, permissions 600, names never values,
      health = timestamped live probe, TTL hints, scoped re-auth wizard
- [ ] **Jobs dashboard**: queue, live progress, per-job state, engine + session
      health in the status bar
- [ ] **QC gate + report** (ALL PASS or nothing; targeted re-download loop)
- [ ] **Engine policy**: yt-dlp **nightly**, kept current automatically;
      `yt-dlp-ejs` + PO-token provider installed; fail-loud version guard
- [ ] Bot-wall behaviour: fail fast at preflight, back off in minutes, never
      tight retry loops

**Out of scope for MVP** (explicitly later, not "maybe never"):

- Twitter/X, Instagram, Facebook, TikTok, WhatsApp (phases P2–P4, §4)
- WhatsApp linked-device (QR) route and its two sub-routes
- Scheduling, watch folders, auto-downloads of new content
- Any upload, sharing, or remote-access feature
- Multi-user / multi-host operation
- Pixel-perfect visual styling (functional TUI layout first; polish pass later)

**MVP acceptance (one sentence):** on this server, a user with one imported
YouTube session can run every one of the 8 modes from the TUI and receive
QC-verified local files, with no manual command-line work.

## 4. Phased platform roadmap

| Phase | Platforms | Exit criteria |
|---|---|---|
| **P1 (MVP)** | YouTube | §3 acceptance met |
| **P2** | TikTok, Facebook | same 8 modes + import variant A; QC green on 10 real jobs per platform |
| **P3** | Twitter/X, Instagram | same, plus degraded-session detection proven live |
| **P4** | WhatsApp | **import variant B (QR linked device)** + two routes: status (24 h) and in-chat media; paced jobs (unofficial protocol — human-paced use only) |

## 5. Tech stack

| Layer | Choice | Notes |
|---|---|---|
| Core | **Rust** (stable toolchain; `ratatui` + `crossterm` for TUI, `tokio` for async job engine) | fast, light, single static binary |
| Jobs / state | SQLite (embedded) | job history, archive-aware resume |
| Vault | local encrypted store (mechanism: open decision §10), files 0600 | cookie sets + linked-device credentials |
| Engines (sidecars, JSON/stdio) | yt-dlp **nightly** + `yt-dlp-ejs` + bgutil PO-token (YouTube, X, TikTok, Facebook video) · gallery-dl (Instagram/X media) · ffmpeg/ffprobe (merge, split, join, QC) · whisper.cpp (transcripts) · WhatsApp protocol lib (P4; Baileys-class) | engines are replaceable adapters; the core owns jobs, vault, QC |
| Language/harness | engine-agnostic; no agent runtime dependency | the app replaces the agent layer, not the extraction layer |
| Test strategy | unit tests per module · engine-contract tests (fixture JSON in → state out) · golden QC reports · TUI logic tested headless | same discipline as the template repo |

## 6. Wireframing artefacts

- [x] **Interactive prototype — 6 screens** (`index.html`, rendered on Pages):
      Jobs dashboard · New job wizard (mode-aware options + codec profiles) ·
      Session vault · Import wizard (cookie + QR variants) · QC report ·
      Pipeline flow. **Approved 2026-12-28.**
- [ ] Visual style pass (colors, typography, keyboard map) — post-design,
      before build polish
- [ ] Keyboard interaction map (the TUI is keyboard-first; a one-page reference)

## 7. Workflow (the pipeline this app runs)

`request → session probe → preflight → download (engine) → post-step (split/join/transcribe) → QC gate → deliver`

Failure loops are features, not exceptions:

1. **Bot wall at preflight** → fail fast · back off in minutes · never tight loops.
2. **Session death mid-job** → pause · re-auth wizard scoped to that platform ·
   resume from the job archive (no re-download).
3. **QC failure** → targeted re-download of that item only → re-verify.

- [ ] `docs/WORKFLOW.md` — the expanded version (states, transitions, per-mode
      post-steps) delivered with the build phase

## 8. Deliverables checklist — after the design phase

**Design phase (this phase — gate before any build code):**

- [x] Requirements & scope contract (this BR)
- [x] Wireframe artefact (interactive prototype, approved)
- [ ] Workflow doc (`docs/WORKFLOW.md`, per §7) — *this is the last design artifact outstanding*
- [ ] Glossary + user-facing help text drafts
- [ ] Risk register (§9 items formalised with mitigations and owners)
- [ ] **Design sign-off** — the human approves this BR; only then: implementation plan (`writing-plans`), then build

**Build phase (per roadmap phase):**

- [ ] P1 source tree (Rust workspace: core · tui · vault · engines · qc)
- [ ] Engine adapters + contract tests
- [ ] Import wizard (variant A) + vault + probes
- [ ] All 8 modes + QC gate + report rendering
- [ ] Packaging: single static binary + engine bootstrap script (uv-managed
      yt-dlp nightly etc.)
- [ ] Operator README (install on a fresh server in ≤10 minutes)
- [ ] P2–P4 per §4, each with its own exit criteria

## 9. Anti-goals & risks (never trade these away)

- **No shady third-party "APIs"** for any platform (the fake WhatsApp-status API
  economy, credential relays, etc.). Engines talk to platforms directly, with
  the user's own sessions.
- **Unofficial protocol caveat (P4 WhatsApp):** personal, human-paced use only;
  paced jobs; bulk automation risks account restriction.
- **Cookie hygiene forever:** values never logged, never committed, never sent
  anywhere; vault 0600; exports validated by probe before use.
- **No uploads / no telemetry / no phone-home.**
- **Engine drift:** nightly yt-dlp and platform churn are constant; the version
  guard and contract tests are the early-warning system.

## 10. Open decisions (asked at the right time, not silently made)

1. **App name** (placeholder `media-tui`) — decide before repo/bin naming lands.
2. **Vault encryption mechanism** (OS keyring vs passphrase-derived key vs
   age-style file encryption).
3. Scheduling/watch folders: P5 or never?
4. Distribution: single static binary only, or also a container image?

## 11. Change control

Amend this BR in the same PR/commit as any scope change. A change that adds a
feature adds it to §3/§4 and a line to §8; a change that removes one strikes it
here first. "Approved" means approved **as written**.
