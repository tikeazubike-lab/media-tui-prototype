# BR — media-tui (working name)

**Business requirements & deliverables checklist — the "don't deviate" contract**
Status: REVISED DRAFT for sign-off · 2026-12-28 · supersedes: draft d1a3e5f · wireframe approved 2026-12-28

> **How to use this document.** This is the source of truth for scope. Any feature,
> change, or "while we're at it" starts here: amend the BR first, then build.
> If a decision is not in this document, it is not yet a decision — ask.
> Decisions made live are recorded in §12 so the trail never gets lost.

---

## 1. Original intention (north star)

A **standalone terminal application** for acquiring media from the internet:

- **The core never requires an agent or a model.** The app is self-contained
  from intent to verified local file and works fully with no AI installed.
  **Optional, user-invoked agents** (OpenCode, Claude, or any configurable CLI)
  may be asked to build or optimize a task — transcription is the flagship —
  but whatever they produce re-enters through the same QC gate. Agents are an
  accelerator, never a dependency.
- **TUI, Rust core** — fast and lightweight; runs on the Netcup server
  (4 cores · 8 GB RAM · 250 GB disk free — the budget it must fit in).
- **Six platforms** across the same **eight delivery modes**: YouTube,
  Twitter/X, Instagram, Facebook, TikTok, WhatsApp — phased simplest →
  most complex.
- **Sessions are first-class.** Cookies (and linked-device sessions) are the
  load-bearing wall of every platform; the app owns them: guided import, live
  health probes, scoped re-auth.
- **Quality is verifiable, not promised.** A QC gate (truncation, audio span,
  full decode, silence) must pass before any delivery.
- **Local files only. Never upload. Ever.**
- Codec choice is a **named profile** (modern default · compatible ·
  legacy smart TV), never raw codec guessing.
- **Closing the app is never destruction.** Work survives the interface.

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **Delivery mode** | one of the eight output shapes (§3) |
| **Job** | one request: platform + input(s) + mode + options + session profile |
| **Session profile** | a validated login (cookie set or linked device) in the vault |
| **Engine** | an external specialist binary (yt-dlp, ffmpeg…) driven through a per-engine adapter in the core |
| **QC gate** | verification that must report ALL PASS before delivery |
| **Codec profile** | modern / compatible / legacy smart TV — a preset over quality+codec+container |
| **Detach** | close the TUI while jobs keep running; relaunch re-attaches |
| **MT slot** | optional machine-translation engine slot (self-hosted open-source REST) |
| **Agent slot** | optional, user-invoked delegation: an external agent CLI builds/adapts a task script (metadata + task only — never media) |
| **Agent brief** | the structured task description handed to an agent: files, durations, language, target format, constraints |

## 3. MVP — what ships first

**In scope (MVP):**

- [ ] **Platform: YouTube only**
- [ ] **All 8 delivery modes**: 1 single video · 2 timestamp-labelled segments
      (YouTube chapter names) · 3 playlist files · 4 playlist joined ·
      5 single audio · 6 audio playlist · 7 transcribed audio ·
      8 transcribed non-English audio
- [ ] **Job inputs**: one URL per job + playlist fan-out, **plus local inputs
      where modes define them** — mode 4 accepts a folder of already-downloaded
      segments; modes 7/8 accept a local media file
- [ ] **Options wizard** with codec profiles: modern (AV1/VP9+Opus, mkv) ·
      compatible (H.264/AAC, mp4) · legacy smart TV (480p, H.264 Baseline 3.0 +
      AAC-LC 44.1 kHz, mp4, moov-before-mdat check, re-encode only on device
      rejection) — plus per-mode fields (split source, naming, ranges, format)
- [ ] **Mode 7/8 fields**: transcript format (txt/srt/vtt/md) · language
      (auto-detect or code) · translate: off **or to English** (whisper-native) ·
      **keep audio: yes (default) / no** — delivery is transcript **and** audio
      when kept; QC covers both
- [ ] **Agent slot for transcription** (offered at job start):
      engine = `whisper.cpp (local)` (default) **or** `delegate to agent` —
      the agent receives an **agent brief** (metadata + task, **never media**),
      builds/adapts an optimized local script (smaller models per segment,
      silence skipping, chunking, batching), the user **confirms the plan
      before it runs**, it executes locally, and its outputs pass the
      **same QC gate**. If the optimal solution needs remote compute, the
      agent says so and the human decides outside the app.
- [ ] **Import wizard, variant A (cookies)**: guided per-platform export →
      conversion (JSON/header/Netscape) → **live probe** → vault profile
- [ ] **Session vault**: encrypted at rest, permissions 600, names never values,
      health = timestamped live probe, TTL hints, scoped re-auth wizard
- [ ] **Jobs dashboard**: queue, live progress, per-job state, engine + session
      health in the status bar
- [ ] **Job runner semantics (protection & robustness)**: single-process
      architecture (option 1) where **closing the TUI detaches** — running and
      queued jobs continue in the background; **relaunching re-attaches**
      (single instance via local socket/pidfile); an explicit
      "terminate and quit" (with confirmation) is the only way to stop jobs;
      all job state in SQLite + engine archives, so even a crash resumes
- [ ] **QC gate + report** (ALL PASS or nothing; targeted re-download loop)
- [ ] **Engine policy**: yt-dlp **nightly**, kept current automatically;
      `yt-dlp-ejs` + PO-token provider installed; fail-loud version guard
- [ ] Bot-wall behaviour: fail fast at preflight, back off in minutes, never
      tight retry loops

**Out of scope for MVP** (explicitly later, not "maybe never"):

- Twitter/X, Instagram, Facebook, TikTok, WhatsApp (phases P2–P4)
- WhatsApp linked-device (QR) route and its two sub-routes
- **Any-target translation** (German→French etc.): needs a machine-translation
  engine; deferred to the optional MT slot (§5, P5). English translation only
  in MVP — RAM is the constraint.
- **MT slot integration** itself (self-hosted open-source REST translator)
- Multi-URL batch jobs (the dashboard queue covers repetition)
- Agent delegation beyond transcription (other complex tasks get the same
  slot later, decided one at a time)
- **Any remote media offload** — absolute: media bytes never leave the machine,
  by agent, engine, or feature alike
- Scheduling, watch folders, auto-downloads of new content
- Any upload, sharing, or remote-access feature
- Multi-user / multi-host operation
- Pixel-perfect visual styling (functional TUI layout first)

**MVP acceptance (one sentence):** on this server, a user with one imported
YouTube session can run every one of the 8 modes from the TUI and receive
QC-verified local files, close the TUI mid-work without losing anything, and
re-attach — with no manual command-line work.

## 4. Phased platform roadmap

| Phase | Platforms / features | Exit criteria |
|---|---|---|
| **P1 (MVP)** | YouTube, all §3 scope | §3 acceptance met |
| **P2** | TikTok, Facebook | 8 modes + import variant A; QC green on 10 real jobs per platform |
| **P3** | Twitter/X, Instagram | same, plus degraded-session detection proven live |
| **P4** | WhatsApp | import variant B (QR linked device) + two routes: status (24 h) and in-chat media; paced jobs (unofficial protocol — human-paced only) |
| **P5 (optional)** | MT slot (self-hosted open-source REST translator, e.g. LibreTranslate-class — engaged only when the user configures one; English-only fallback otherwise) · multi-URL batches · daemon hardening if detach/reattach ever proves insufficient | per-item, decided when reached |

## 5. Tech stack

| Layer | Choice | Notes |
|---|---|---|
| Core | **Rust** (stable; `ratatui` + `crossterm` TUI, `tokio` job engine) | single static binary |
| Process model | one process: TUI detaches on close, job engine keeps running; relaunch re-attaches via local socket/pidfile; explicit terminate is deliberate | complements the operator's own multiplexer (herdr) — belt and suspenders |
| Jobs / state | SQLite (embedded) | job history, archive-aware resume |
| Vault | local encrypted store (mechanism: §10), files 0600 | cookie sets + linked-device credentials |
| Engines (external CLIs, per-engine adapters in core) | yt-dlp **nightly** + `yt-dlp-ejs` + bgutil PO-token (YouTube, X, TikTok, Facebook video) · gallery-dl (Instagram/X media) · ffmpeg/ffprobe (merge, split, join, QC) · whisper.cpp (transcripts + English translation) · WhatsApp protocol lib (P4) | the core spawns CLIs directly; adapters normalize native output (JSON where the tool emits it, parsed progress otherwise) — **no wrapper processes to package or version** |
| MT slot (P5, optional) | self-hosted open-source REST translator (LibreTranslate-class); never a cloud/telemetry service | engages only when configured; otherwise English-only |
| Agent slot (MVP, transcription) | external agent CLI (OpenCode / Claude / any configurable command) driven by an agent brief over the CLI; isolated work dir; plan-confirmation gate; outputs → QC | media never included in the brief — metadata only |
| Test strategy | unit tests per module · engine-adapter contract tests (fixture output in → state out) · golden QC reports · TUI logic tested headless | same discipline as the template repo |

## 6. Wireframing artefacts

- [x] **Interactive prototype — 6 screens** (`index.html`): Jobs dashboard ·
      New job wizard (mode-aware options + codec profiles) · Session vault ·
      Import wizard (cookie + QR variants) · QC report · Pipeline flow.
      **Approved 2026-12-28**, updated 2026-12-28 (mode 7/8 fields: English-only
      translate + keep-audio; detach semantics noted on the flow screen).
- [ ] Visual style pass (colors, typography) — post-design polish
- [x] Keyboard map — folded into `docs/WORKFLOW.md`

## 7. Workflow

`request → session probe → preflight → download (engine) → post-step (split/join/transcribe) → QC gate → deliver`

Failure loops are features: **bot wall** → fail fast, back off in minutes ·
**session death** → pause, scoped re-auth, resume from archive ·
**QC failure** → targeted re-download, re-verify. Detach semantics apply
throughout: closing the TUI pauses nothing.

- [x] `docs/WORKFLOW.md` — states, stage contracts, per-mode post-steps,
      keyboard map, user help draft

## 8. Deliverables checklist — after the design phase

**Design phase (gate before any build code):**

- [x] Requirements & scope contract (this BR)
- [x] Wireframe artefact (interactive prototype, approved)
- [x] Workflow doc (`docs/WORKFLOW.md`)
- [x] Glossary + user-facing help text drafts (§2 + `docs/WORKFLOW.md`)
- [x] Risk register (§9, with mitigations)
- [ ] **Design sign-off** — the human approves this BR; only then:
      implementation plan (`writing-plans`), then build

**Build phase (per roadmap phase):**

- [ ] P1 source tree (Rust workspace: core · tui · runner · vault · engines · qc)
- [ ] Engine adapters + contract tests
- [ ] Import wizard (variant A) + vault + probes
- [ ] Job runner (detach/reattach/resume/terminate)
- [ ] All 8 modes + QC gate + report rendering
- [ ] Packaging: single static binary + engine bootstrap script (uv-managed
      yt-dlp nightly etc.)
- [ ] Operator README (install on a fresh server in ≤10 minutes)
- [ ] Agent slot (transcription): brief builder · agent CLI adapter ·
      plan confirmation UI · isolated workdir · QC reintegration
- [ ] P2–P5 per §4

## 9. Risk register (anti-goals + mitigations)

| Risk / anti-goal | Mitigation |
|---|---|
| Shady third-party "APIs" (fake WhatsApp-status economy, credential relays) | engines talk to platforms directly with the user's own sessions — this is a hard rule, not a preference |
| Unofficial protocol use (P4 WhatsApp) risks account restriction | human-paced jobs only; pacing built in; documented caveat at import |
| Cookie/session leakage | values never logged/committed/sent; vault 0600 + encrypted; probe-before-use |
| Bulk automation trips platform bot walls | preflight fail-fast; back-off in minutes; pacing defaults; archive-aware resume avoids re-fetch storms |
| Engine drift (nightly yt-dlp, platform churn) | version guard; contract tests as early warning; engines are swappable adapters |
| RAM pressure (8 GB box) | no heavy local models in MVP; whisper base-class default; MT is an optional external slot, never resident |
| Accidental uploads / telemetry | none exist in the codebase; release checklist greps for network destinations |
| **Agent-generated code is arbitrary code** | isolated per-job workdir · user confirms the plan before execution · no elevated permissions · the app never feeds media into an agent brief (metadata only) |
| Agent availability varies (not everyone has one installed) | the slot is optional: with no agent CLI present, transcription runs local whisper exactly as before |

## 10. Open decisions

1. **App name** (placeholder `media-tui`) — before repo/bin naming lands.
2. **Vault encryption mechanism** (OS keyring vs passphrase-derived key vs
   file-level encryption).
3. Scheduling/watch folders: beyond P5 or never?
4. Distribution: single static binary only, or also a container image?

## 11. Change control

Amend this BR in the same commit as any scope change. A change that adds a
feature adds it to §3/§4 and a line to §8; a change that removes one strikes it
here first. "Approved" means approved **as written**.

## 12. Decision log

| Date | Decision | Source |
|---|---|---|
| 2026-12-28 | Import wizard: **variant A (cookie import + probe + vault)** chosen over session-capture and hybrid | user |
| 2026-12-28 | WhatsApp = one session (linked device) with **two routes**: status + in-chat media | user |
| 2026-12-28 | Screens & flows wireframe approved | user |
| 2026-12-28 | Wizard options: quality / **codec profile** / container as selectors; legacy smart TV profile preset (480p+mp4) | user |
| 2026-12-28 | Process model: **single process (option 1) with detach-on-close** — jobs continue when the TUI closes, relaunch re-attaches, explicit terminate only with confirmation; complements the operator's multiplexer | user |
| 2026-12-28 | Mode 8 translation: **verbatim + English only** (whisper-native); any-target translation deferred to an optional **MT slot** (self-hosted open-source REST translator) — RAM-first | user |
| 2026-12-28 | Engine boundary: core spawns CLIs through per-engine adapters (no wrapper processes) | builder call |
| 2026-12-28 | Modes 7/8 deliver **transcript + audio** (keep-audio toggle, default yes); QC covers both | builder call |
| 2026-12-28 | Job inputs: one URL + playlist fan-out + local inputs where modes define them; multi-URL batches deferred | builder call |
| 2026-12-28 | **Agent slot added**: optional user-invoked agents (OpenCode/Claude/any CLI) build or optimize transcription scripts; core stays agent-free; outputs pass the same QC gate | user |
| 2026-12-28 | **Media boundary absolute**: agent briefs carry metadata + task only — media bytes never leave the machine; "never upload. Ever." unchanged | user |
