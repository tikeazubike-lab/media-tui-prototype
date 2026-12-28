# media-tui — workflow

The pipeline this app runs, its stage contracts, failure loops, and the
keyboard/user-help draft. Companion to `BR.md` (scope contract) and the
wireframe (`index.html`). Written for builders and operators alike — plain
language, no assumptions about the reader's native language.

## 1. The pipeline

```
request ──▶ session probe ──▶ preflight ──▶ download ──▶ post-step ──▶ QC gate ──▶ deliver
                │                 │            (engine)    (mode)     (ALL PASS)
                └─ failure loops: backoff · scoped re-auth · targeted re-download
```

### Stage contracts

| Stage | In | Out | Fails when |
|---|---|---|---|
| **request** | URL(s)/local input + mode + options | job record (SQLite) | input is ambiguous → wizard fields, never guessing |
| **session probe** | profile + platform | health verdict + timestamp | dead/rotated session → scoped re-auth wizard |
| **preflight** | one cheap engine call | metadata + manifest seed | bot wall / invalid session → fail fast, back off minutes |
| **download** | manifest + engine adapter | media files + manifest.json | engine error → retried with backoff; never a tight loop |
| **post-step** | media + mode | segments / joined file / transcript (+audio) | mode contract unmet → loud error, no silent partials |
| **QC gate** | files + manifest | report (ALL PASS / failures) | any failure → targeted re-download of that item only |
| **deliver** | verified files + report | local files + report rendered in TUI | never uploads, anywhere |

## 2. Per-mode post-steps

| Mode | Post-step | Notes |
|---|---|---|
| 1 single video | — | QC directly |
| 2 segments | split on YouTube chapters (or given timestamps), label `<NN> <HH-MM-SS> <chapter title>` | copy-mode; bounded overlap at boundaries (~0.5 s), never gaps |
| 3 playlist files | one file per item, playlist order | naming: titles or renumbered |
| 4 playlist joined | concat same-codec files; refuse mixed codecs loudly | local folder input supported |
| 5 single audio | stream copy to chosen format | re-encode only if the device demands it |
| 6 audio playlist | as 5, per item (or joined — confirm) | |
| 7 transcribed audio | transcript (txt/srt/vtt/md); audio kept by default | language auto-detect or code · engine: local whisper or agent-built local script |
| 8 non-English transcript | as 7 + optional English translation (whisper-native) | any-target translation: only via configured MT slot (P5) |

## 3. Failure loops (features, not exceptions)

1. **Bot wall at preflight** — fail fast; back off in **minutes**; never a tight
   retry loop; pacing defaults stay on (seconds between requests and items).
2. **Session death mid-job** — pause the job; open the re-auth wizard **scoped to
   that platform** with the exact re-export steps and the failure reason +
   timestamp; resume from the job archive on success (no re-download).
3. **QC failure** — targeted re-download of the failed item only; re-verify;
   the report updates in place.

## 3b. Agent delegation (optional, transcription-first)

At transcription job start the wizard offers an engine:

- **whisper.cpp (local)** — the default; predictable, RAM-bounded.
- **delegate to agent** — for complex or heavy jobs where an optimized script
  saves time and system load.

The delegation flow:

```
agent brief (metadata + task ONLY — never media)
   ──▶ external agent CLI (opencode / claude / any configured command)
   ──▶ agent proposes an adapted/optimized local script
   ──▶ user CONFIRMS the plan        ← the trust gate
   ──▶ runs locally in an isolated per-job workdir
   ──▶ outputs rejoin the same QC gate (ALL PASS or nothing)
```

Rules that do not bend:

1. **Media never enters the brief.** Filenames, durations, language, target
   format — the agent builds the method, not the content.
2. **Confirmation before execution.** Agent-written code is arbitrary code:
   it runs only after the user approves the plan, in an isolated workdir, with
   no elevated permissions.
3. **Same QC gate.** A delegated transcript is not trusted more than a local
   one — it is verified identically.
4. **Opting out is invisible.** With no agent CLI installed, transcription
   behaves exactly as before.
5. If the agent concludes the best solution needs remote compute, it says so
   and the human decides **outside** the app — the app will not send media.

## 4. Detach / re-attach / terminate

- `q` (or closing the TUI) **detaches**: the interface closes; running and
  queued jobs keep running in the same process. Nothing is lost. This pairs
  with a terminal multiplexer (e.g. herdr) but does not require one.
- Relaunching the app **re-attaches** to the running instance (single instance
  via local socket/pidfile) and shows live progress.
- `Q` (shift+q) is the only termination — and it asks for confirmation.

## 5. Keyboard map (draft)

| Key | Action |
|---|---|
| `n` | new job (wizard) |
| `s` | sessions (vault) |
| `r` | re-auth the highlighted session |
| `enter` | job details / QC report |
| `p` | probe the highlighted session now |
| `q` | detach (jobs keep running) |
| `Q` | terminate jobs and quit (confirms) |
| `?` | help |

## 6. QC gate (the numbers)

Per file: exactly 1 video + 1 audio stream · height within cap · file duration
vs manifest within **±2 s** · audio and video streams span the full file
within **±1.5 s** · full end-to-end decode without errors · audio not silent
(above **−80 dBFS**). Result must be `ALL PASS`; the report is a first-class
deliverable, not a log.

## 7. User help draft (the TUI's `?` screen)

> Pick a job, pick a mode, confirm — the app does the rest and proves the
> result. Needs a session? The import wizard walks you through it and checks
> the session before anything downloads. Big transcription? Ask the app to
> delegate it to an AI assistant — it proposes a plan, you approve it, and the
> result is verified the same way. Your media never leaves this machine.
> Closing this window does not stop your jobs — reopen the app to watch them
> again. Full stop only happens when you ask for it.

## 8. Glossary

(as `BR.md` §2 — job · session profile · engine adapter · QC gate · codec
profile · detach · MT slot)
