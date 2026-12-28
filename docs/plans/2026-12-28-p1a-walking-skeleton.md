# P1a — Walking Skeleton Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** One real video goes from URL to QC-verified local file through the app — probe, preflight, download, QC, report — plus a minimal TUI with detach/reattach. The core loop of the product, complete and honest, for delivery mode 1.

**Architecture:** Rust cargo workspace. Library `mtui-core` (engines, manifest, qc, jobs, vault, config) is fully testable headless; binary `mtui` (TUI + dev CLI subcommands) is a thin shell over it. Engine adapters spawn external CLIs (yt-dlp, ffmpeg/ffprobe) through `std::process::Command` with typed results — synchronous now; the future runner wraps these in tasks without changing adapters. Vault is a trait with a file-backed implementation (0600, names-only logging); the encryption mechanism is an open decision (BR §10) and plugs in behind the trait.

**Tech Stack:** Rust (stable, rustup) · ratatui + crossterm (TUI) · rusqlite (bundled) · serde/serde_json · clap (CLI) · external engines: yt-dlp **nightly** (+ yt-dlp-ejs, bgutil PO-token), ffmpeg/ffprobe

**Spec:** `/tmp/opencode/tui-mockup/BR.md` (scope contract) and `/tmp/opencode/tui-mockup/docs/WORKFLOW.md` (pipeline contracts)

## Global Constraints

- **Never upload.** No network destination in the app except the platforms' own engines. Media bytes never enter any brief, log, or report.
- **yt-dlp is ALWAYS the latest nightly**, maintained via uv (`uv tool install --force --pre --with bgutil-ytdlp-pot-provider "yt-dlp[default]"`); the app guards on the four-part nightly version stamp (`YYYY.MM.DD.HHMMSS`) and refuses stable (exit code, loud message).
- **QC numbers (exact):** 1 video + 1 audio stream · height ≤ cap · |file duration − manifest| ≤ **2.0 s** · audio/video stream span vs file ≤ **1.5 s** · full decode clean · silence floor **−80 dBFS**. `ALL PASS` or nothing is delivered.
- **Detach semantics:** closing the TUI (`q`) leaves jobs running; relaunch re-attaches (single instance); `Q` + confirmation is the only termination. State survives crashes (SQLite + engine archives).
- **No agent or model dependency anywhere in P1a.** The agent slot is P1c.
- Cookie rule from the template repo: **never point `--cookies` at the only copy** (yt-dlp rewrites the file it is handed) — always run against a vault-managed copy.
- Fits the target box: 4 cores / 8 GB RAM; no heavy local models.
- Lint-clean: `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test` all green before any commit.

## Review Focus

1. **Manifest↔filename matching** — yt-dlp sanitizes filenames; a title with `/` or trailing dots must not cause a spurious QC "missing" (the template hit this trap). Matcher must normalize both sides.
2. **Job-state durability** — kill -9 mid-download must leave SQLite consistent and the archive resumable; no half-recorded "done" states.
3. **Detach/reattach races** — two launches at once, reattach during active download, terminate during QC. Single-instance mechanism must not deadlock.
4. **Cookie file safety** — vault copies only; the original export is never handed to yt-dlp; crash paths must not leave a copied cookie world-readable (0600 enforcement on every write).
5. **Engine output parsing** — yt-dlp progress on stderr, ffprobe JSON variants (missing durations, N/A fields), ffmpeg exit codes with warnings on stderr. Adapters must parse robustly or fail loudly — never silently guess.

---

### Task 1: Workspace scaffold + dev CLI skeleton

**Files:**
- Create: `Cargo.toml` (workspace), `mtui-core/Cargo.toml`, `mtui-core/src/lib.rs`, `mtui/Cargo.toml`, `mtui/src/main.rs`
- Test: `mtui-core/tests/scaffold.rs`

**Interfaces:**
- Produces: workspace layout `mtui-core` (lib) + `mtui` (bin); `mtui --version` prints `<name> <semver> (p1a)`; `mtui_core::VERSION` const used by the binary.

- [ ] **Step 1: Write the failing test** — `scaffold.rs` asserts `mtui_core::VERSION` is non-empty semver; binary smoke: `mtui --version` exit 0 and contains `p1a`.
- [ ] **Step 2: Run to verify fail** — Expected: no workspace exists.
- [ ] **Step 3: Scaffold** — `cargo new --lib mtui-core`, bin crate `mtui`, workspace manifest; clap derive CLI with `--version`.
- [ ] **Step 4: Verify pass** — `cargo test` green; `cargo clippy -- -D warnings` clean.
- [ ] **Step 5: Commit** — `feat: cargo workspace scaffold with dev CLI`.

### Task 2: Engine adapter trait + yt-dlp adapter

**Files:**
- Create: `mtui-core/src/engines/mod.rs`, `mtui-core/src/engines/ytdlp.rs`
- Test: `mtui-core/tests/engine_ytdlp.rs`, fixtures `mtui-core/tests/fixtures/ytdlp_flat.json`, `ytdlp_video.json`

**Interfaces:**
- Produces: `trait Engine { fn probe(&self, input: &Input) -> Result<Probe>; fn fetch(&self, job: &JobSpec, out: &Path) -> Result<FetchResult>; }`
- Shared types (defined here, consumed later): `enum FormatMode { Modern, Compatible }` (Legacy profile lands in P1b with its re-encode path), `enum DeliveryMode { SingleVideo, /* P1b+ */ }`, `struct JobSpec { input: Input, mode: DeliveryMode, options: JobOptions, session: ProfileRef, out_dir: PathBuf }` (`Input::{Url(String), LocalFile(PathBuf), LocalDir(PathBuf)}` — local inputs per BR §3)
- `YtDlp::new(cfg: EngineCfg) -> YtDlp` where `EngineCfg { binary: PathBuf, cookies: Option<PathBuf>, height_cap: u32, mode: FormatMode }`
- `Probe { id, title, duration_s: f64, chapters: Vec<Chapter{start_s, title}>, formats_note: String }`
- `FetchResult { files: Vec<PathBuf>, manifest: Manifest }` (Task 3 owns `Manifest`)
- Version guard: `YtDlp::assert_nightly() -> Result<()>` — four-part stamp regex; **refuses** stable with the message "yt-dlp nightly required".

- [ ] **Step 1: Failing tests** — parse fixture JSON into `Probe` (chapters included); version-guard accepts `2026.12.22.232701`, rejects `2026.12.12`; cookie handling: adapter must copy the cookie file to a temp path before invoking yt-dlp (test: original file's mtime/content unchanged after `fetch` on a stub binary).
- [ ] **Step 2: Verify fail.**
- [ ] **Step 3: Implement** — adapter shells out (`--dump-single-json`, `-f` per FormatMode, `--download-archive` in the job dir, pacing flags per WORKFLOW.md), parses via serde; stderr captured and surfaced on error.
- [ ] **Step 4: Verify pass.**
- [ ] **Step 5: Commit** — `feat: yt-dlp engine adapter with nightly guard and cookie-copy rule`.

### Task 3: Manifest module

**Files:**
- Create: `mtui-core/src/manifest.rs`
- Test: `mtui-core/tests/manifest.rs`, fixtures `manifest_roundtrip.json`, `manifest_sanitized_titles.json`

**Interfaces:**
- Produces: `Manifest { generated: String, source: String, items: Vec<Item{id, index, title, duration_s, chapters}> }` (serde, JSON on disk as `manifest.json`, shape identical to the template repo's)
- `Manifest::match_files(&self, dir: &Path) -> MatchReport` with **normalized matching** (exact stem, then one `NN - ` prefix strip, then sanitized-title normalization: `/`→`-`, trimmed trailing dots/spaces) — Review Focus #1.
- `MatchReport { matched: Vec<(Item, PathBuf)>, missing: Vec<Item>, unmatched: Vec<PathBuf> }`

- [ ] **Step 1: Failing tests** — round-trip; a title `A/B` matches file `A-B.mkv`; `NN - ` prefix fallback works; unmatched/missing reported, never silent.
- [ ] **Step 2: Verify fail.**
- [ ] **Step 3: Implement** (port the template's NaN-safe semantics; no floats compared for equality).
- [ ] **Step 4: Verify pass.**
- [ ] **Step 5: Commit** — `feat: manifest with sanitizer-aware file matching`.

### Task 4: QC module (the gate)

**Files:**
- Create: `mtui-core/src/qc.rs`, `mtui-core/src/engines/ffprobe.rs`
- Test: `mtui-core/tests/qc.rs` (builds synthetic clips with ffmpeg at test time)

**Interfaces:**
- Produces: `QcGate::run(&self, report: &MatchReport, manifest: &Manifest) -> QcReport`
- `QcFileCheck { file, expected_s, actual_s, video_codec, audio_codec, height, max_audio_db, problems: Vec<String>, verdict }`
- `QcReport { files: Vec<QcFileCheck>, missing: Vec<Item>, all_pass: bool }` + `to_markdown() -> String` (same table shape as the template's QC_REPORT.md)
- ffprobe adapter: `fn streams(path) -> Result<Streams>` — must handle missing `duration` fields and `N/A` (Review Focus #5).

- [ ] **Step 1: Failing tests** — synthetic 2 s clip passes; manifest duration 60 s fails with `duration` in problems; silent clip (sine muted) fails the −80 dB floor; truncated audio (1 s audio on 2 s video) fails span; two audio streams fails inventory; an ffprobe fixture with `N/A` duration fields parses without panic and yields a span problem, not a crash. Verdicts and markdown rendered.
- [ ] **Step 2: Verify fail.**
- [ ] **Step 3: Implement** exactly the Global Constraints numbers.
- [ ] **Step 4: Verify pass.**
- [ ] **Step 5: Commit** — `feat: QC gate with the template's exact tolerances`.

### Task 5: Job store + config + engine bootstrap

**Files:**
- Create: `mtui-core/src/jobs.rs`, `mtui-core/src/config.rs`, `mtui-core/src/bootstrap.rs`
- Test: `mtui-core/tests/jobs.rs`

**Interfaces:**
- Produces: `JobStore` (SQLite, `jobs` table: id, created, platform, mode, input, profile, state, archive_path, report_path) with `create/start/pause/done/fail/list`
- `JobState { Queued, Probing, Preflight, Downloading, PostStep, Qc, Delivered, Failed(reason), Detached }` — transitions recorded; **durability**: state written before the side effect it announces (Review Focus #2), tested by kill-mid-write simulation (open store twice, no phantom `Done`).
- `Config` (dirs: data/vault/jobs; height cap; pacing values) loading from a TOML at `~/.config/media-tui/config.toml` with sane defaults.
- `bootstrap::ensure_engines()` → checks yt-dlp nightly + ejs presence, ffmpeg; reports missing pieces with the exact uv command; never auto-installs without `--yes`.

- [ ] **Step 1: Failing tests** — state machine transitions legal/illegal; store reopen after simulated crash; config defaults parse.
- [ ] **Step 2: Verify fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Verify pass.**
- [ ] **Step 5: Commit** — `feat: job store, config, engine bootstrap checks`.

### Task 6: Vault-lite (session profiles) + cookie import

**Files:**
- Create: `mtui-core/src/vault.rs`, `mtui-core/src/engines/cookies.rs` (converter port)
- Test: `mtui-core/tests/vault.rs`, fixtures (the template repo's three synthetic cookie fixtures)

**Interfaces:**
- Produces: `trait Vault { store/load/list/probe_revoke }` + `FileVault { root }` — per-profile file 0600, values never logged (names only), `export_work_copy(profile) -> PathBuf` (always a copy — Review Focus #4).
- `cookies::convert(input, out) -> Result<Format>` — JSON / header-string / Netscape → Netscape (port of the template converter incl. `#HttpOnly_` glue rule; names-only output).
- `probe(profile) -> Health { Live, Degraded, Dead(reason), timestamp }` — one authenticated engine call (for YouTube: the template's session probe).

- [ ] **Step 1: Failing tests** — 3 fixtures convert and reload >0 rows; values never on stdout; work-copy rule (original untouched); vault files 0600; probe states mapped from stub responses.
- [ ] **Step 2: Verify fail.**
- [ ] **Step 3: Implement** (encryption mechanism behind the trait — BR §10 open decision; file backend ships 0600 + names-only now).
- [ ] **Step 4: Verify pass.**
- [ ] **Step 5: Commit** — `feat: session vault-lite with cookie import and probes`.

### Task 7: Headless end-to-end (`mtui job run`)

**Files:**
- Create: `mtui/src/cmd_job.rs`, `mtui-core/src/pipeline.rs`
- Test: `mtui-core/tests/pipeline.rs` (stub engines) + `#[ignore]` live test `mtui-core/tests/live_mode1.rs`

**Interfaces:**
- Produces: `pipeline::run(JobSpec) -> Result<QcReport>` orchestrating: probe → preflight → download → (no post-step in mode 1) → QC → write `QC_REPORT.md` next to files; archive-aware (rerun resumes).
- CLI: `mtui job run <url> --mode 1 --profile <name> [--out DIR]` prints the report summary line `checked=N manifest=N failures=N missing=N`.

- [ ] **Step 1: Failing tests** — stub-engine pipeline passes; a stub preflight failure exits fast with the bot-wall message and writes **nothing**; rerun on archived job skips completed items.
- [ ] **Step 2: Verify fail.**
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Verify pass** — plus the live acceptance (network-gated, run manually): one short public video on this server → `ALL PASS`.
- [ ] **Step 5: Commit** — `feat: headless pipeline for mode 1 with QC report`.

### Task 8: Minimal TUI + detach/reattach runner

**Files:**
- Create: `mtui/src/tui/mod.rs`, `mtui/src/tui/wizard.rs`, `mtui/src/tui/dashboard.rs`, `mtui/src/runner.rs`
- Test: `mtui-core/tests/runner.rs` (headless lifecycle), `mtui/tests/tui_smoke.rs` (rendered buffer assertions)

**Interfaces:**
- Produces: `runner::Runner` — owns the job thread; `detach()` (TUI exits, jobs continue), `reattach()` (second launch finds the instance via socket/pidfile), `terminate()` (confirm-gated). Single-instance lock must survive crash (stale lock detection by pid).
- TUI screens (P1a subset): wizard (URL + mode 1 fields + session pick + codec-profile pick limited to **modern / compatible** — the legacy profile lands in P1b with its re-encode path) and dashboard (job table + engine/session status bar) — rendering testable against a string buffer.

- [ ] **Step 1: Failing tests** — runner: start job → detach → reattach sees running; terminate confirms; two simultaneous launches → second reattaches, never duplicates; stale lock reclaimed. TUI: wizard buffer contains the mode fields; dashboard shows the job row.
- [ ] **Step 2: Verify fail.**
- [ ] **Step 3: Implement** (ratatui; `q` detach / `Q` terminate-confirm per WORKFLOW.md keyboard map).
- [ ] **Step 4: Verify pass** — all suites + fmt + clippy green.
- [ ] **Step 5: Commit** — `feat: minimal TUI with detach/reattach job runner`.

### Task 9: Walking-skeleton acceptance + notes

**Files:**
- Create: `README.md` (operator quickstart for this repo), `docs/P1A-ACCEPTANCE.md`

- [ ] **Step 1:** Record the live acceptance run end to end: import one session → `mtui job run` OR TUI run of a short video → QC `ALL PASS` → detach mid-run on a second video → reattach → complete → report pasted with real output.
- [ ] **Step 2:** Checklist against BR §3 MVP items owned by P1a (mode 1, inputs URL, wizard profile line, vault-lite, dashboard, runner semantics, QC, engine policy, bot-wall behaviour) — every box ticked or explicitly deferred to P1b-d with a line.
- [ ] **Step 3:** `cargo fmt --check && cargo clippy -- -D warnings && cargo test` — paste output.
- [ ] **Step 4: Commit** — `docs: p1a acceptance record`.
