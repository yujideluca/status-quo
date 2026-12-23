# Automated bug-finding tests: Status Quo

Last reviewed: 55112c1 2026-12-14 (update review; the first record was written 2026-11-02 before the first commit)

## Strategy and matrix

The inherited template record described another repository and is replaced here. Tests use Rust's built-in runner with synthetic fixtures. Real account reads, compositor checks and installed-package acceptance are separate from deterministic unit tests.

| Risk / requirements | Test location | Independent expected behavior |
|---|---|---|
| Configuration and counters, SQ-2..5, SQ-21 | `crates/core/tests/behavior.rs` | Invalid changes preserve the original; exact duplicate counters do not increase totals; unavailable caches remain unavailable; overflow/regression is rejected |
| Extensible contract, SQ-1, SQ-13..14 | `crates/contract/tests/registry.rs` | An unrelated registered widget works; incompatible and oversized transport frames fail |
| View models, SQ-5, SQ-8, SQ-18 | `crates/widgets/tests/models.rs` | Missing quota is not zero; stale known values survive; children group by project and explicit state |
| Persistence, SQ-12, SQ-17 | `crates/store/tests/durable.rs` | Concurrent readers observe complete JSON; stale writers cannot overwrite valid settings; malformed originals survive |
| Source records, SQ-4, SQ-7..11, SQ-24 | `crates/sources/tests/adapters.rs` | Partial writes retry, rotated files deduplicate, cumulative totals use correct cache semantics, event schemas reject malformed input without transmitting prompts |
| Saved reading positions, SQ-55 | `crates/collector/src/workers.rs` (`restarted_local_worker_keeps_its_reading_positions`) | The real worker, started repeatedly on one state folder, does not read old lines again; an older checkpoint is read again once; a newer one is refused and unchanged |
| Save and rebuild notices, SQ-57 | `crates/collector/src/workers.rs` (`storage_error_ends_*`, `each_state_file_*`, `restarted_worker_ends_*`, `failed_discovery_keeps_*`, `refused_checkpoint_*`), `crates/sources/tests/adapters.rs` (backlog tests) | Each notice ends when it no longer applies, also in the file written by the last save before a stop; it stays while discovery fails or the pass budget left transcripts unread; deleted or unreadable transcripts do not hold it; a refused checkpoint drops both |
| Transport, SQ-13 | `crates/collector/tests/transport.rs` | Independent clients see one configuration, conflicting revisions fail, oversized frames are closed |
| Tray, SQ-1..3, SQ-16 | `crates/tray/tests/layout.rs` | Narrow packing preserves identity; hidden/detached instances do not consume tray slots; cancel/invalid import preserves configuration |
| Architecture, SQ-14, SQ-24 | `tools/rust_architecture.rs` | Planted GUI dependency, grouped IO import and unsafe/FFI defects fail the detector |
| Browser reuse, SQ-20 | `crates/web` | Same portable registry/tray compiles for WASM with deterministic simulated data |

## Update review 2026-12-14 (commit 55112c1)

Mode: update. Rows below were written from the test names and file headers (inferred, not from re-reading each test body). Basis: `docs/REQUIREMENTS.md` (SQ-1..SQ-54), ADR-0004..0007, the 64 commits since the first record.

**Observed (real runs, 2026-12-14, Linux, rustup toolchain from `rust-toolchain.toml`).** `cargo test --workspace --all-targets --locked`: 237 passed, 0 failed, 1 ignored (the desktop end-to-end test, which needs a layer-shell desktop and `/dev/uinput`: `tools/ui_e2e.sh`). `tools/pipeline-check.sh` (mode local): gate passed in 44 s, 6 checks ok, 0 falha, 0 aviso, 0 pulado; traceability: 54 requirements, all covered by tagged tests. The CI of the same commit also runs the 21 real install jobs of `packages.yml`.

**The matrix above is out of date; these rows were added by this review (what exists, where):**

| Risk / requirements | Test location | Independent expected behavior |
|---|---|---|
| Lifecycle events, SQ-8 | `crates/collector/tests/lifecycle.rs` | Concurrent lifecycle writers keep the newest observation |
| Cumulative counters, SQ-4, SQ-12 | `crates/core/tests/cumulative.rs` | Overlapping transcripts and restarts reconcile to one total; a partial regression is not a stream reset; retention does not recount old usage |
| Follow the wallpaper, SQ-37 | `crates/core/tests/wallpaper.rs`, `crates/sources/tests/wallpaper.rs` | The accent hue is the dominant colourful hue (none for grey or empty input), palettes stay readable, the setting is off by default; each desktop's wallpaper format is read |
| Several accounts, SQ-35, SQ-36 | `crates/sources/tests/accounts.rs` | Two accounts never mix tokens, sessions or health; each account reads its own folder |
| Task list of a session, SQ-38 | `crates/sources/tests/plan.rs` | Progress and the current step come from the transcript alone; a new plan replaces the old; old saved state still loads |
| Custom widgets, SQ-40 | `crates/tray/tests/custom_widget.rs` | The guide widget registers, renders and is refused when registered twice |
| Installers and docs, SQ-26, SQ-40..47, SQ-53, SQ-54 | `crates/desktop/tests/installer.rs`, `crates/desktop/tests/docs.rs` | Scripts run in a plain POSIX shell, refuse bad checksums and foreign files, every `tools/*.sh` can be started by path, the update workflow reaches main and a release only after the full CI |
| Desktop end to end, SQ-15 | `crates/desktop/tests/desktop_e2e.rs` | Real pointer through `/dev/uinput` against the production build (ignored by default, manual pass) |
| Windows host, SQ-49..52 | tests inside `crates/desktop/src/native.rs`, `install.rs`, `main.rs`, `crates/setup/src/main.rs` | Unit-level only; the real behaviour is proven by the Windows CI jobs, not by Linux tests |

**Defect found (not a code defect; evidence and impact).** The test `the_repository_updates_itself_only_through_the_full_ci` (SQ-53) checks that the workflow text orders CI before main before release. It cannot show that main accepts the push, and it does not: GitHub refuses the push of the workflow's key because checks reported by a `workflow_dispatch` run do not satisfy the required checks of `main` ("3 of 3 required status checks are expected", runs 45196810437, 46450883483, 47853720469; proved by a throwaway pull request, closed). Impact: no automatic update since 2026-11-19. This is a limit of the design, not of the workflow file; it needs a credential or a decision of the owner (GitHub issue #2). No test can prove the push without the real GitHub protection, so the only proof is a real scheduled or manual run to its end.

**Not done in this update (limits).** No mutation testing (no `cargo-mutants` installed; not installed by this review), no coverage tool (`cargo-llvm-cov` and `cargo-tarpaulin` absent), so coverage and mutation score are unknown. Windows-only code (SQ-49..52) was not run on this machine. The manual desktop pass (`tools/ui_e2e.sh`, SQ-15) was not run in this review. No new test was written: no uncovered requirement or failing behaviour was found by reading the matrix against `docs/REQUIREMENTS.md`; the gaps are the missing measurements above. Recommendation: install `cargo-mutants` once and run it on `crates/core` and `crates/sources` (the counter and parsing code) in the next review.

## Commands and current evidence

`tools/quality_gate.sh` is the production validation command; `tools/pipeline-check.sh --mode local` adds the report and GitHub observations. `cargo test --workspace --all-targets --locked` runs the Rust suite. `build/rust-architecture --self-test` plants isolated detector inputs rather than mutating a concurrent agent's source files.

The implementation and test suite are still changing. This record does not claim a final passing run, coverage percentage, mutation score or complete acceptance. Record final exact-commit results at release verification. No thresholds have been lowered. Coverage tools available on the laptop (`cargo-llvm-cov`, `cargo-mutants`) must be invoked with the final toolchain/source revision before making coverage or mutation claims.

## Gaps requiring actual evidence

Account timeout/backoff behavior, lifecycle hook preservation, concurrent assistant/subagent state changes, true window stacking, monitor recovery, login startup, installation/uninstall, browser rendering/actions and resource/latency limits require dedicated integration or real-host checks. Traceability scans requirement comments; it cannot prove those outcomes. No private conversation, memory feed or credentials may be committed as fixtures.

### Boundary checker evidence, 2026-11-02

`rustc --edition 2021 -D warnings tools/rust_architecture.rs` compiled the standalone detector; its `--self-test` and actual repository scan exited 0. A separate temporary detector copy was changed to accept grouped `process::Command` imports: `--self-test` then exited 101 at the expected assertion. The original source was not changed for this controlled mutation. The detector also tests dependency aliases, target-specific dependencies and aliased standard-library IO. This is evidence about the architecture detector, not a mutation score for application behavior.

### Actual resource acceptance harness

`rustc --edition 2021 -D warnings tools/resource_check.rs -o build/resource-check` builds a Linux `/proc` observer. Run `build/resource-check 300 COLLECTOR_PID PANEL_PID` with the two actual production PIDs. It measures summed CPU time as a percentage of one core and the highest sampled combined RSS, detects PID reuse/counter regressions and fails if either process exits. Missing/malformed observations fail explicitly. An interval shorter than 300 seconds always fails acceptance, even when sampled values are low. Its parser self-test verifies spaced process names, CPU tick fields, KiB conversion and malformed data. This checks the collector and panel themselves; it does not measure compositor/GPU memory or unrelated CLI subprocesses. No five-minute observation has yet been recorded in this file.

### First five-minute resource observations, 2026-11-02 (SQ-23 not met)

Release build, panel plus collector started by hand (not installed), `build/resource-check 300` with the two exact PIDs, on the Acer Nitro during a normal working session (assistant sessions were writing transcripts).

| Run | State | CPU, % of one core | Peak combined RSS | Result |
|---|---|---|---|---|
| 1 | Isolated empty state directory | 7.73 | 114 MiB | Failed |
| 2 | Real state directory, after the fix below | 2.05 | 115 MiB | Failed (target 1%) |

Memory meets the 200 MiB target. CPU does not. Run 1 exposed a real defect: the collector watched its own `events` directory, which did not exist until a lifecycle hook fired, and a failed watch forces the 2-second polling fallback. The collector now creates that directory (mode 0700) before watching it; test `owned_events_directory_is_private_and_avoids_polling_fallback`. Run 2 still sits above 1%: the panel uses about 0.4% and the collector about 1.2% with a steady rate plus a burst every ~25 seconds. The cause is not yet identified (ptrace and perf are blocked on this laptop; transcript activity from live assistant sessions is a suspect). Interaction latency (100 ms), window stacking, installation, uninstall and login startup are not yet observed. The installer was not run in this session because it edits the assistant hook files and the session's permission check refused that edit; it needs Giovanni's own run.

### Host compatibility layer observations, 2026-11-02 (SQ-26, SQ-27)

Plasma 6 on Wayland, Acer Nitro, release build.

| Check | Observation |
|---|---|
| Backend choice | Auto selected layer-shell (compositor offers `zwlr_layer_shell_v1`); the note is printed at start and shown in the capabilities line |
| Stacking | With Chrome maximized the surface was hidden behind it; on an empty virtual desktop it was visible, frameless, anchored top-right, no taskbar entry (screenshots by spectacle) |
| Input | A virtual pointer (`/dev/uinput`) clicked "7d" on the empty desktop: the button highlighted and the chart redrew; "24h" restored the original setting |
| X11 backend (forced) | After the window mapped, `_NET_WM_STATE` showed BELOW, SKIP_TASKBAR, SKIP_PAGER read back with `xprop`. STICKY was not accepted by KWin on XWayland (`_NET_WM_DESKTOP` stayed 0), so it is best effort. A real X11 session was not available and is untested |
| Plain window (forced) | Opens as the earlier framed window |
| 60-second idle sample | layer host 1.08% of one core, peak combined RSS 195 MB (panel about 156 MB, mostly shared GPU driver pages). This is not the five-minute acceptance run |
| Not tested | keyboard input in the layer host (customization uses the window backend), GNOME or other compositors, fractional scaling, monitor hot-plug in layer mode, the 100 ms interaction limit |
