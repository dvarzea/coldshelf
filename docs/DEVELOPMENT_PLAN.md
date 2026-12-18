# ColdShelf Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Deliver a Windows cold storage manager that can safely park selected HDDs, find files offline and verify archived copies.

**Architecture:** A Rust Windows service controls enrolled devices through a local authenticated interface. A Tauri desktop process runs file jobs under the signed-in user and serves the tray and management window from local snapshots. A separate unmodified smartctl process supplies health reports.

**Tech Stack:** Rust stable MSVC x64, windows-rs, Tauri 2, Svelte, TypeScript, SQLite with FTS5, BLAKE3, smartmontools 7.5 as the initial candidate, npm, Vitest and PowerShell for release checks.

**Spec:** [ColdShelf product and development roadmap](ROADMAP.md) · Read the product decisions and gate criteria before this checklist. This is a proposed greenfield repository. No implementation has started.

## Global Constraints

- Windows 11 x64, one owner, one conventional NTFS data volume per supported SATA HDD. All product scope exclusions apply.
- No changes to the system power plan. No forced dismount, automatic enrollment, automatic repair, source deletion, overwrite or privileged user-file operations.
- Enrolled persistent IDs only. Resolve and verify at point of use. No real device writes in normal test runs. All IDs, model strings and drive letters in tests must be synthetic fixtures. Never exercise destructive failure cases on the user's archive.
- Defaults are 30 minutes idle, 5-second samples, retry busy in 60 seconds, 15-minute minimum SMART interval during use, no unattended scheduled wakes. The product spec holds the full policy.
- No live file access during offline browsing. Only explicit user actions or separately authorized jobs may wake managed disks. No telemetry or remote UI.
- Keep service data under protected ProgramData and owner data under LocalAppData on an always-available system volume. Block setup if either would reside on a managed disk.
- Each task has one acceptance suite. First demonstrate the specified failure, then make it pass. Commit only tracked deliverables, never real hardware identifiers, user files, secrets or generated binaries.

## Review Focus

1. A replacement disk takes the old letter between the UI click and execution. Reject the operation and require a fresh selection. Tasks 02, 06, 15.
2. A backup opens the volume between an idle sample and parking. Leave it online and retry safely. Tasks 03, 07.
3. Windows restarts after offlining but before the motor result is saved. Recover access controls without repeating the command. Task 06.
4. An offline search result points through a changed junction or to a renamed file. Never open the wrong object. Tasks 13, 15, 16.
5. The destination fills up after copying but before verification and publication. Keep the source, prior catalogue and existing destination intact. Tasks 16, 17.

---

## Repository and interfaces

All paths below are relative to the future ColdShelf repository. The task file lists assign ownership. Test targets live in the owning crate, with isolated synthetic fixtures. A slash in a folder name indicates a directory. Brace groups expand to individual filenames.

| Path | Responsibility |
|---|---|
| `crates/core/` | Pure policy, persistent identities, clocks, transitions and deterministic simulator |
| `crates/win/` | Windows handles, storage mapping, power observations, performance counters and supported device checks |
| `crates/protocol/` | Versioned typed requests, replies and events. No shell strings |
| `crates/service/` | Windows Service Control Manager integration, authorization, machine database, serialized device actors, timers and health jobs |
| `crates/library/` | Owner-only SQLite store, offline search, archive copies, checksums and job checkpoints |
| `apps/desktop/src-tauri/` | Standard-user service client, local library worker and native tray lifecycle |
| `apps/desktop/src/` | Svelte views and shared state. Render no untrusted HTML |
| `tools/{lab,recovery}/` | Separate opt-in lab harness and signed administrator recovery utility. Never ship the lab harness |
| `packaging/`, `qa/`, `docs/` | Installer, dependency manifests, synthetic fixtures, acceptance evidence and recovery guide |

**Shared types.** Use opaque UUIDs for DiskId, JobId, EntryId and RequestId. DiskId keys an enrollment record. It is never a disk number. Store a fingerprint of a unique hardware identifier, model, serial, bus, capacity, partition layout and volume identity. Unknown or conflicting evidence blocks changes. Preserve original Windows path components as UTF-16 bytes and derive separate normalized search text. Times in reports use UTC. In-session deadlines use a monotonic clock.

**State contract.** Snapshot carries DiskId, revision, observed access (Online, Offline, Missing, Blocked, Unknown), last motor observation (Active, Standby, Unknown), observed time, current operation, blocker, deadline and optional cached health. Never infer one state from the other. Mutations include the expected revision and a unique request ID. Reject stale or duplicate requests before side effects. Operations return an updated snapshot or a typed reason and suggested next action. Reconnect by requesting a complete snapshot.

**Storage contract.** Machine tables hold owners, enrollments, policies, operations, device events, health samples and test jobs. The owner database holds disks, scan generations, entries, FTS index, tags, saved queries, file versions, hashes, copy manifests, job runs and schedules. Use foreign keys, transactional migrations, a single writer per store and consistent backup snapshots. Keep hash history until explicit purge. Default ordinary event retention is 90 days and health history is 365 days. Never expire pending recovery records. These retention periods are proposals.

**Build conventions.** Root Cargo workspace packages use the prefix `cs-`. Set up the npm workspace with `apps/desktop` as its UI package. Each Rust suite named below is a standalone integration-test target. Add each new crate's manifest, module exports, tests and workspace registration with its first task. Update lockfiles whenever dependencies change. The assertion lines below are test specifications, not implementation code. Live gates require separate lab authorization, a disposable identified disk and documented preconditions. If hardware is unavailable, report the gate as unverified.

## Work order

Follow G0 through G5 for the primary build. Within each gate use the numbered sequence. The service can use simulated device adapters until physical qualification succeeds. The task numbers below identify the minimum dependencies if work is split.

| Deliverable | Requires | Exit evidence |
|---|---|---|
| 01–04 | Product scope | Reproducible simulator and hardware support decision |
| 05–10 | 01–04 or their simulated contracts | Controller trace, recovery demonstration and approval boundary tests |
| 11–12 | 05–07 plus UI from 08 | Verified health fixtures and no-wake comparison |
| 13–15 | 01, 06–08 | Offline library benchmark and identity-checked retrieval prompt |
| 16–19 | 12–15 | End-to-end archive and restore report with a corruption fixture |
| 20–23 | All prior functional gates | Migration, installer, security, access and hardware evidence |

Use the same functional test harness from day one. A red test should fail on the stated assertion with the fixture loaded. Missing tools or a broken environment are setup errors. Each task includes necessary module registration, focused unit tests for its implementation and a review of its changed files before commit. Gated lab steps remain unchecked until performed.

## G0 · Feasibility

### 01 · Establish a safe simulator

**Files**  `Cargo.toml`, `rust-toolchain.toml`, `package.json`, `apps/desktop/package.json`, `crates/core/src/{model,simulator}.rs`, `qa/fixtures/devices.json`, `.github/workflows/check.yml`<br>
**Acceptance suite**  `crates/core/tests/simulator.rs`<br>
**Contract**  `Spec state contract → SimRig::new(Fixture) and SimRig::advance(Duration) -> Vec<Event>`

- [ ] Specify `no_hardware_by_default` in the acceptance suite. Advance the fake clock 30 minutes. Assert zero host device opens and identical event sequences for the same fixture.
- [ ] Run `cargo test -p cs-core --test simulator` and confirm the missing behavior causes the expected failure.
- [ ] Pin the stable Rust and Node toolchains, configure locked Windows CI and define the shared types, fake storage, clock and event recorder.
- [ ] Seed online, offline, busy, absent, protected and duplicate samples.
- [ ] Rerun `cargo test -p cs-core --test simulator` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g0: establish a safe simulator`.

### 02 · Identify eligible hardware without enrolling it

**Files**  `crates/win/src/{inventory,identity,dependencies}.rs`<br>
**Acceptance suite**  `crates/win/tests/eligibility.rs`<br>
**Contract**  `SimRig inventory → classify(Inventory, Fingerprint) -> Eligibility`

- [ ] Specify `reused_letter_is_not_identity` in the acceptance suite. Replace the device behind F: or duplicate its serial. Both reject. A correctly matched disk with changed number is recognized. Reject every excluded topology and unverified hidden volume.
- [ ] Run `cargo test -p cs-win --test eligibility` and confirm the missing behavior causes the expected failure.
- [ ] Map volume extents, mount folders, recovery location, paging, dump and boot roles to physical disks.
- [ ] Cross-check hardware IDs, volume GUID and layout.
- [ ] Return an explicit reason for every exclusion.
- [ ] Scan only on an explicit discovery action.
- [ ] Rerun `cargo test -p cs-win --test eligibility` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g0: identify eligible hardware without enrolling it`.

### 03 · Prove a safe Windows offline transition

**Files**  `crates/win/src/{volume_lock,offline}.rs`, `tools/lab/src/main.rs`, `qa/lock-matrix.md`<br>
**Acceptance suite**  `crates/win/tests/transition.rs`<br>
**Contract**  `Eligibility → lock_all(VerifiedDevice) -> Result<LockSet> and set_offline(&LockSet) -> Result<Access>`

- [ ] Specify `late_open_blocks_park` in the acceptance suite. Inject a late open, flush failure and lock failure. Expect no offline write. Success preserves read-only flags, records retained locks and confirms Explorer access disappeared.
- [ ] Run `cargo test -p cs-win --test transition` and confirm the missing behavior causes the expected failure.
- [ ] Build a lab-only adapter with a dry-run default.
- [ ] Flush, take exclusive locks, revalidate the handle, set only the offline attribute and verify before release.
- [ ] Record Windows API status on failure.
- [ ] Prove the reverse transition on disposable media.
- [ ] Never fall back to force.
- [ ] Rerun `cargo test -p cs-win --test transition` and require all cases to pass.
- [ ] On disposable media test an open file, writer, mount race and clean cycle. Determine whether the lock can remain held through the transition. A failed sequence blocks support for this stack.
- [ ] Review the scoped diff and commit as `g0: prove a safe windows offline transition`.

### 04 · Qualify SATA standby and wake

**Files**  `crates/win/src/{standby,activate,capabilities}.rs`, `tools/lab/src/power.rs`, `qa/power-matrix.md`<br>
**Acceptance suite**  `crates/win/tests/power.rs`<br>
**Contract**  `VerifiedDevice and Access → park_motor(OfflineDevice) -> MotorObservation and activate(VerifiedDevice) -> Result<Access>`

- [ ] Specify `standby_refusal_is_visible` in the acceptance suite. An offline disk with rejected passthrough stays Offline with Unknown motor state. A letter conflict never opens the replacement. No standby is sent before offline confirmation.
- [ ] Run `cargo test -p cs-win --test power` and confirm the missing behavior causes the expected failure.
- [ ] Evaluate native ATA standby and check-power-mode support with a bounded timeout.
- [ ] Use the same verified handle where possible.
- [ ] Record whether the check wakes the disk.
- [ ] Support recovery online even when standby failed.
- [ ] Never alter firmware settings.
- [ ] Rerun `cargo test -p cs-win --test power` and require all cases to pass.
- [ ] On an expendable SATA HDD, compare independent power evidence with observed states during park, wake, reboot and resume. Document unsupported controllers. No automatic parking until G0 passes. Use observed capability results to disable unsupported functions and show the reason in the UI.
- [ ] Review the scoped diff and commit as `g0: qualify sata standby and wake`.

## G1 · Safe controller

### 05 · Secure the Windows service boundary

**Files**  `crates/protocol/src/messages.rs`, `crates/service/src/{main,pipe,owner,enroll}.rs`, `crates/service/migrations/001_machine.sql`<br>
**Acceptance suite**  `crates/service/tests/authorization.rs`<br>
**Contract**  `Eligibility and Snapshot → handle(VerifiedCaller, Request) -> Reply`

- [ ] Specify `reject_untrusted_control` in the acceptance suite. Remote, wrong-owner, stale, oversized, malformed and raw-command requests cause zero device effects. Enrollment without administrator authorization fails. An owner can list approved disks.
- [ ] Run `cargo test -p cs-service --test authorization` and confirm the missing behavior causes the expected failure.
- [ ] Create a restricted local-only named pipe, verify both endpoints and caller identity, cap messages at 64 KiB, use protocol version 1 and fixed operation enums.
- [ ] Install a protected machine store.
- [ ] Bind admin-approved enrollment tokens to the intended owner and current hardware, with no automatic mutation.
- [ ] Rerun `cargo test -p cs-service --test authorization` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g1: secure the windows service boundary`.

### 06 · Serialize disk control and recover crashes

**Files**  `crates/service/src/{actor,journal,reconcile}.rs`, `tools/recovery/src/main.rs`<br>
**Acceptance suite**  `crates/service/tests/reconciliation.rs`<br>
**Contract**  `Request, lock_all, set_offline, park_motor and activate → apply(DiskId, Intent, Revision, RequestId) -> Result<Snapshot>`

- [ ] Specify `restart_after_offline` in the acceptance suite. Crash after each recorded phase. Restart with Windows offline and motor unknown. Expect no repeated command and an available On action. Replaying a request, swapping the device or clicking twice produces no second effect.
- [ ] Run `cargo test -p cs-service --test reconciliation` and confirm the missing behavior causes the expected failure.
- [ ] Record intent durably, execute one operation per disk, recheck identity at mutation, publish observed outcomes and reconcile on startup, removal and service loss.
- [ ] Add a read-only recovery list and a separately confirmed, identity-checked administrator online action.
- [ ] Stop before mutation if journal persistence fails.
- [ ] Rerun `cargo test -p cs-service --test reconciliation` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g1: serialize disk control and recover crashes`.

### 07 · Implement idle, holds and startup rules

**Files**  `crates/core/src/idle.rs`, `crates/service/src/{counters,timers,leases}.rs`<br>
**Acceptance suite**  `crates/core/tests/idle.rs`<br>
**Contract**  `Snapshot and Sample → evaluate_idle(Policy, Sample, Holds, Clock) -> Decision`

- [ ] Specify `busy_at_deadline` in the acceptance suite. No park at 29:59. Eligible at 30:00 with clean observations. Activity at 29:59 resets the clock. A late blocker defers by 60 seconds. Missing samples, resume, a hold or active job cannot trigger parking.
- [ ] Run `cargo test -p cs-core --test idle` and confirm the missing behavior causes the expected failure.
- [ ] Wire five-second online samples to the actor.
- [ ] Implement all timeout, startup, hold and manual Off rules from the spec.
- [ ] Add renewable job leases.
- [ ] Expired leases require a new observation period and lock checks.
- [ ] Treat OS motor sleep separately from access.
- [ ] Rerun `cargo test -p cs-core --test idle` and require all cases to pass. Add service-side counter and lease tests under `crates/service/tests/idle.rs` and require `cargo test -p cs-service --test idle` to pass too.
- [ ] Review the scoped diff and commit as `g1: implement idle, holds and startup rules`.

### 08 · Build the tray and dashboard

**Files**  `apps/desktop/src-tauri/src/{main,client,tray}.rs`, `apps/desktop/src-tauri/capabilities/default.json`, `apps/desktop/src/{App.svelte,store.ts,Dashboard.svelte,Shelf.svelte}`<br>
**Acceptance suite**  `apps/desktop/src/shelf.test.ts`<br>
**Contract**  `Reply and events → applySnapshot(snapshot: Snapshot): void and requestAccess(id: DiskId, enabled: boolean): Promise<Reply>`

- [ ] Specify `no_optimistic_sleep` in the acceptance suite. Render offline with unverified motor, busy, missing and disconnected fixtures. Double-clicking Off sends one request. Reconnect refreshes state. Closing the window keeps the tray running.
- [ ] Run `npm test --workspace apps/desktop -- --run src/shelf.test.ts` and confirm the missing behavior causes the expected failure.
- [ ] Configure a local-only Tauri window, minimal capabilities and a restrictive content policy.
- [ ] Connect the native tray and cached dashboard to a common revision-aware store.
- [ ] Provide keyboard switches, pending states, holds, pause automation and recovery links.
- [ ] Rerun `npm test --workspace apps/desktop -- --run src/shelf.test.ts` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g1: build the tray and dashboard`.

### 09 · Enroll and manage multiple disks

**Files**  `apps/desktop/src/{AddDisk,Disks,Settings,Activity}.svelte`, `apps/desktop/src-tauri/src/settings.rs`<br>
**Acceptance suite**  `apps/desktop/src/settings.test.ts`<br>
**Contract**  `Snapshot and EnrollmentCandidate → savePolicy(id: DiskId, policy: Policy): Promise<Reply>`

- [ ] Specify `enrollment_is_explicit` in the acceptance suite. No inventory scan on window open. The wizard shows every affected volume and exclusions. Enrollment changes no power state. Updating A leaves B alone. Removal offers metadata and access choices.
- [ ] Run `npm test --workspace apps/desktop -- --run src/settings.test.ts` and confirm the missing behavior causes the expected failure.
- [ ] Add explicit discovery warning, admin enrollment flow, custom names, timer validation, startup choices, login/tray preferences, activity filters and removal.
- [ ] Show why a disk is ineligible and prevent a stale confirmation from targeting changed hardware.
- [ ] Rerun `npm test --workspace apps/desktop -- --run src/settings.test.ts` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g1: enroll and manage multiple disks`.

### 10 · Validate the complete controller

**Files**  `crates/service/tests/support/controller.rs`, `qa/controller.md`, `docs/recovery.md`<br>
**Acceptance suite**  `crates/service/tests/controller.rs`<br>
**Contract**  `SimRig plus service and client → run_scenario(ControllerCase) -> Trace`

- [ ] Specify `two_disks_one_busy` in the acceptance suite. With A held open and B idle, only B parks. Disconnect the client during parking, restart and restore B. Exactly one mutation occurs per intent and the timeline explains A.
- [ ] Run `cargo test -p cs-service --test controller` and confirm the missing behavior causes the expected failure.
- [ ] Connect the same policy and device adapters used by the real service to the simulator.
- [ ] Record an independent Disk Management recovery procedure, including what to do if a letter is occupied.
- [ ] No formatting or initialization.
- [ ] Rerun `cargo test -p cs-service --test controller` and require all cases to pass.
- [ ] Demonstrate enrollment, tray control, automatic parking, holds, busy retry, service interruption, independent recovery and removal on a spare disk. Record F: separately as untested.
- [ ] Review the scoped diff and commit as `g1: validate the complete controller`.

## G2 · Health

### 11 · Bundle and isolate smartctl

**Files**  `packaging/smartmontools.lock`, `packaging/notices/README.md`, `crates/service/src/{smartctl,smart_json}.rs`, `qa/fixtures/smart/`<br>
**Acceptance suite**  `crates/service/tests/smartctl.rs`<br>
**Contract**  `VerifiedDevice and HealthAction → collect_health(DiskId, HealthAction) -> HealthResult`

- [ ] Specify `invalid_tool_fails_closed` in the acceptance suite. Missing, altered or timed-out executable disables health only. Reject unexpected arguments. Parse partial JSON and warning exit bits without reporting healthy. Offline, replaced and uncertain disks spawn no process.
- [ ] Run `cargo test -p cs-service --test smartctl` and confirm the missing behavior causes the expected failure.
- [ ] Pin the unmodified Windows release and corresponding source by digest after provenance review.
- [ ] Use a protected absolute executable path, fixed arguments, no shell, restricted environment, bounded output and timeout.
- [ ] Recheck target mapping before launch and identity in the result.
- [ ] Use documented JSON and standby guards.
- [ ] Never run smartd.
- [ ] Rerun `cargo test -p cs-service --test smartctl` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g2: bundle and isolate smartctl`.

### 12 · Report health without waking disks

**Files**  `crates/service/src/{health,self_tests}.rs`, `apps/desktop/src/{Health,HealthHistory}.svelte`, `apps/desktop/src/health.test.ts`<br>
**Acceptance suite**  `crates/service/tests/health.rs`<br>
**Contract**  `HealthResult → reduce_health(Previous, HealthResult) -> HealthSample`

- [ ] Specify `cached_health_stays_cached` in the acceptance suite. Advance a parked disk 24 hours and open Health repeatedly. Expect zero tool launches, dated cached values and unsupported fields marked unavailable. An active self-test prevents automatic parking.
- [ ] Run `cargo test -p cs-service --test health` and confirm the missing behavior causes the expected failure.
- [ ] Persist trends and thresholds, flag worsening sector counts, show actual SMART status and test history.
- [ ] Schedule observations only under the active-use policy. Treat self-tests as separate consented work and check for external tests before parking. Defer on uncertainty during known tests.
- [ ] Support explicit short/extended tests, track completion after restart and explain unsupported tests.
- [ ] Pause intensive jobs on failure alerts.
- [ ] Run the separate health UI test.
- [ ] Rerun `cargo test -p cs-service --test health` and require all cases to pass. Also run `npm test --workspace apps/desktop -- --run src/health.test.ts` and require a pass.
- [ ] Measure idle timing with health enabled and disabled. A health check that wakes a parked disk or perpetually resets its timer fails this gate.
- [ ] Review the scoped diff and commit as `g2: report health without waking disks`.

## G3 · Offline library

### 13 · Publish a reliable offline catalogue

**Files**  `crates/library/src/{store,scan,paths}.rs`, `crates/library/migrations/001_catalogue.sql`<br>
**Acceptance suite**  `crates/library/tests/scan.rs`<br>
**Contract**  `User-approved Root and JobLease → scan(Root, JobLease) -> ScanReport`

- [ ] Specify `interrupted_generation_is_hidden` in the acceptance suite. Cancel mid-scan, deny access to a subtree and inject a junction outside the root. Preserve previous records, label stale coverage, never traverse the junction and round-trip unusual UTF-16 names.
- [ ] Run `cargo test -p cs-library --test scan` and confirm the missing behavior causes the expected failure.
- [ ] Use owner permissions, explicit roots and exclusions, volume-relative IDs, chunked writes and a generation pointer switched transactionally at completion.
- [ ] Record skipped items.
- [ ] Keep entries, hash history and tags independent of mutable paths.
- [ ] Rerun `cargo test -p cs-library --test scan` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g3: publish a reliable offline catalogue`.

### 14 · Search all catalogues without disk access

**Files**  `crates/library/src/{index,search,tags}.rs`, `apps/desktop/src/{Catalogue,FileDetails}.svelte`, `apps/desktop/src/catalogue.test.ts`, `qa/fixtures/library.md`<br>
**Acceptance suite**  `crates/library/tests/search.rs`<br>
**Contract**  `ScanReport and local store → search(Query, Cursor) -> Page<EntrySummary>`

- [ ] Specify `offline_is_local_only` in the acceptance suite. Block all device, filesystem shell and thumbnail adapters. Test punctuation, short terms, accents, CJK, duplicate names, filtered pages, exclusions, stale timestamps and an absent drive. Searching still works.
- [ ] Run `cargo test -p cs-library --test search` and confirm the missing behavior causes the expected failure.
- [ ] Index normalized names and relative paths with SQLite FTS5.
- [ ] Bind literal queries and escape operators.
- [ ] Provide short-term fallback, stable paged ordering, tree navigation, tags, saved searches and cache-only properties.
- [ ] Add a deterministic million-entry fixture generator and timed query set.
- [ ] Rerun `cargo test -p cs-library --test search` and require all cases to pass. Also run `npm test --workspace apps/desktop -- --run src/catalogue.test.ts` and require a pass.
- [ ] Eject the lab drive and show the catalogue in the UI with zero attempted archive reads. Record warm p95 search latency and owner database size.
- [ ] Review the scoped diff and commit as `g3: search all catalogues without disk access`.

### 15 · Resolve an offline result safely

**Files**  `crates/library/src/resolve.rs`, `apps/desktop/src-tauri/src/open.rs`, `apps/desktop/src/WakeDialog.svelte`<br>
**Acceptance suite**  `crates/library/tests/resolve.rs`<br>
**Contract**  `EntryId and UserConsent → resolve_live(EntryId, UserConsent) -> Result<VerifiedEntry>`

- [ ] Specify `junction_changed_after_search` in the acceptance suite. Cancel yields no wake. A replacement disk, changed file ID, substituted junction or missing file produces a visible stale result and no shell call.
- [ ] Run `cargo test -p cs-library --test resolve` and confirm the missing behavior causes the expected failure.
- [ ] Route approval through the disk actor.
- [ ] Verify the resulting volume, path components, final object by handle and file identity against the selected entry.
- [ ] Show the containing folder with selection after validation. If the original item cannot be identified confidently, open only the verified containing folder after user review.
- [ ] Never auto-execute archived content.
- [ ] Offer rescan on mismatch.
- [ ] Rerun `cargo test -p cs-library --test resolve` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g3: resolve an offline result safely`.

## G4 · Verified archives

### 16 · Archive and retrieve ordinary files safely

**Files**  `crates/library/src/{copy,manifest,stage}.rs`, `apps/desktop/src/{Archive,Retrieve}.svelte`, `crates/library/migrations/002_jobs.sql`<br>
**Acceptance suite**  `crates/library/tests/copy.rs`<br>
**Contract**  `VerifiedEntry or user-selected source → copy_verified(CopyPlan, JobLease) -> CopyReport`

- [ ] Specify `disk_full_before_publish` in the acceptance suite. Run both directions with full destination, interrupted write, concurrent target creation, path redirection, metadata change and bad readback. Assert no source deletion, no overwrite and no false verified record.
- [ ] Run `cargo test -p cs-library --test copy` and confirm the missing behavior causes the expected failure.
- [ ] Preview conflicts, available space and skipped classes.
- [ ] Reject alternate streams, EFS, placeholders, nested targets, unsafe names and reparse points.
- [ ] Preserve empty directories and relative structure. Stage beside the target, hash the stable source, flush, reopen and compare the destination, then publish by no-replace rename.
- [ ] Save per-file journal phases and recover between rename and database commit.
- [ ] Preserve modification time when possible and disclose metadata limits. Record a provisional copy receipt with source and destination digests until Task 17 adds version history.
- [ ] Rerun `cargo test -p cs-library --test copy` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g4: archive and retrieve ordinary files safely`.

### 17 · Version baselines and verify files

**Files**  `crates/library/src/{baseline,verify,report}.rs`, `crates/library/migrations/003_versions.sql`, `apps/desktop/src/Integrity.svelte`<br>
**Acceptance suite**  `crates/library/tests/integrity.rs`<br>
**Contract**  `CopyReport or verified selection → verify(EntryId, BaselineId) -> Verdict`

- [ ] Specify `mismatch_preserves_baseline` in the acceptance suite. Flip a byte without changing size or modification time. Expect an unexpected mismatch and the old hash retained. Distinguish intentional change, read failure, missing file and unstable read. A failed DB write never marks verified.
- [ ] Run `cargo test -p cs-library --test integrity` and confirm the missing behavior causes the expected failure.
- [ ] Store full BLAKE3 digests, algorithm, size, times, file identity, provenance and version.
- [ ] Publish verified copy results with catalogue updates transactionally.
- [ ] Support explicit baseline creation, verification and separately confirmed rebaseline.
- [ ] Export a versioned JSON report.
- [ ] Re-read uncertain files before acceptance.
- [ ] Rerun `cargo test -p cs-library --test integrity` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g4: version baselines and verify files`.

### 18 · Find duplicate content offline

**Files**  `crates/library/src/duplicates.rs`, `apps/desktop/src/Duplicates.svelte`<br>
**Acceptance suite**  `crates/library/tests/duplicates.rs`<br>
**Contract**  `Local version store → group_copies(Filter) -> Vec<CopyGroup>`

- [ ] Specify `same_size_is_insufficient` in the acceptance suite. Equal-size different hashes never group. Identify hard links to one file separately. Old or unavailable observations carry an age and no disk wakes.
- [ ] Run `cargo test -p cs-library --test duplicates` and confirm the missing behavior causes the expected failure.
- [ ] Group by algorithm, digest and length with provenance, distinguish independent disks and report unverified candidates separately.
- [ ] Offer explicit recheck through the jobs queue.
- [ ] Omit deletion, replacement and repair operations.
- [ ] Rerun `cargo test -p cs-library --test duplicates` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g4: find duplicate content offline`.

### 19 · Schedule and resume work

**Files**  `crates/library/src/{jobs,schedule,checkpoint}.rs`, `crates/service/src/maintenance.rs`, `apps/desktop/src-tauri/src/jobs.rs`, `apps/desktop/src/{Jobs,Notifications}.svelte`<br>
**Acceptance suite**  `crates/library/tests/jobs.rs`<br>
**Contract**  `JobSpec, owner session and Policy → plan_run(JobSpec, Context) -> RunDecision`

- [ ] Specify `missed_run_does_not_wake` in the acceptance suite. Across restart, daylight-saving change, lost owner session, expired lease and two missed windows, coalesce to one deferred run. After an interrupted folder copy verify completed files and restart only incomplete items.
- [ ] Run `cargo test -p cs-library --test jobs` and confirm the missing behavior causes the expected failure.
- [ ] Implement per-disk job exclusivity with deterministic ordering for two disks.
- [ ] Offer daily, weekly, monthly or manual maintenance with separate wake consent.
- [ ] Acquire renewable holds, expose progress and notifications, stop safely on session loss and checkpoint at file boundaries.
- [ ] Resume only after identity and source checks.
- [ ] Rerun `cargo test -p cs-library --test jobs` and require all cases to pass.
- [ ] Demonstrate the full archive, park, offline search, retrieve and compare workflow. Interrupt a batch, restart and verify originals, reports and hashes.
- [ ] Review the scoped diff and commit as `g4: schedule and resume work`.

## G5 · Release candidate

### 20 · Protect and restore local records

**Files**  `crates/library/src/{backup,retention}.rs`, `crates/service/src/migrations.rs`, `apps/desktop/src/Privacy.svelte`, `docs/privacy.md`<br>
**Acceptance suite**  `crates/library/tests/recovery.rs`<br>
**Contract**  `Owner store → export_snapshot(Destination) -> BackupReport and restore_snapshot(Backup) -> RestoreReport`

- [ ] Specify `bad_restore_preserves_current_data` in the acceptance suite. Reject truncated, future-version and inconsistent exports without replacing the live store. Restored owner metadata grants no disk permissions. Purging one catalogue leaves other disks and archive files intact.
- [ ] Run `cargo test -p cs-library --test recovery` and confirm the missing behavior causes the expected failure.
- [ ] Use SQLite consistent backup, schema version and integrity checks, owner-only access lists, explicit private-data warnings and pre-migration snapshots.
- [ ] Stage and validate restore before switching.
- [ ] Test rolling back each store.
- [ ] Implement retention and purge including search indexes and journals.
- [ ] Disclose separate backup copies.
- [ ] Rerun `cargo test -p cs-library --test recovery` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g5: protect and restore local records`.

### 21 · Finish accessible interaction and errors

**Files**  `apps/desktop/src/{Status,Recovery,About}.svelte`, `apps/desktop/src/theme.css`, `qa/accessibility.md`<br>
**Acceptance suite**  `apps/desktop/src/accessibility.test.ts`<br>
**Contract**  `Snapshot, JobStatus and HealthSample → describeStatus(view: ViewState): AccessibleStatus`

- [ ] Specify `unknown_is_not_sleeping` in the acceptance suite. Exercise keyboard-only use, non-color error text, screen-reader names, offline warnings, 200% zoom, disconnected service, dark mode and focus restoration after canceled dialogs.
- [ ] Run `npm test --workspace apps/desktop -- --run src/accessibility.test.ts` and confirm the missing behavior causes the expected failure.
- [ ] Apply shared status text, actionable failure explanations, focus order, themes and high-contrast styles to all surfaces.
- [ ] Include About, licenses, privacy, logs with path redaction and recovery support.
- [ ] Add a visible pending-work decision before Quit.
- [ ] Rerun `npm test --workspace apps/desktop -- --run src/accessibility.test.ts` and require all cases to pass.
- [ ] Manually test Narrator, high DPI and tray navigation. Record tray latency and idle footprint with the management window closed.
- [ ] Review the scoped diff and commit as `g5: finish accessible interaction and errors`.

### 22 · Package, upgrade and remove safely

**Files**  `packaging/{build.ps1,installer.wxs,components.json}`, `qa/installer.ps1`, `docs/{release,uninstall}.md`<br>
**Acceptance suite**  `qa/installer.ps1`<br>
**Contract**  `Signed desktop, service, recovery tool and verified component manifest → installer and source bundle`

- [ ] Specify `missing_source_blocks_release` in the acceptance suite. Fail on missing matching sources, notices, invalid hash, writable executable location, unsigned production artifact or incompatible service protocol. Simulate failed migration and interrupted uninstall.
- [ ] Run `pwsh -NoProfile -File qa/installer.ps1 -Mode Validate` and confirm the missing behavior causes the expected failure.
- [ ] Build a per-machine signed offline installer with the WebView2 offline prerequisite where permitted.
- [ ] Register the service, restrict binaries and pipe permissions, separate user login startup, quiesce jobs during updates and roll back failures.
- [ ] Follow the source checklist below.
- [ ] Offer access restoration and catalogue export before uninstall.
- [ ] Rerun `pwsh -NoProfile -File qa/installer.ps1 -Mode Validate` and require all cases to pass.
- [ ] On clean Windows VMs test standard-user runtime, install offline, repair, upgrade, rollback and uninstall with online, offline and missing fixtures. Confirm no task, service or orphan elevated executable remains.
- [ ] Review the scoped diff and commit as `g5: package, upgrade and remove safely`.

### 23 · Qualify the supported hardware and cut a release

**Files**  `qa/{acceptance.ps1,hardware-matrix.md,release-checklist.md}`, `docs/{support,limitations}.md`<br>
**Acceptance suite**  `qa/acceptance.ps1`<br>
**Contract**  `Gate records and sanitized lab metrics → compatibility table and release recommendation`

- [ ] Specify `incomplete_evidence_blocks_release` in the acceptance suite. A missing lab record, unexpected wake, unresolved security issue or failed rollback must fail the release check. Exclude an unqualified controller from advertised support.
- [ ] Run `pwsh -NoProfile -File qa/acceptance.ps1 -Mode Validate` and confirm the missing behavior causes the expected failure.
- [ ] Collect each gate record, verify signatures and checksums, prepare the tested hardware list and known limitations with recovery steps, release notes, source and binary artifacts.
- [ ] Conduct a final review of authorization, unsafe Rust blocks and all write paths before a release decision.
- [ ] Publication needs separate authorization.
- [ ] Rerun `pwsh -NoProfile -File qa/acceptance.ps1 -Mode Validate` and require all cases to pass.
- [ ] Run the 24-hour soak, 20 physical cycles, contention and failure matrix, performance targets and an independent restore drill. Record outcomes before considering a separately approved F: pilot.
- [ ] Review the scoped diff and commit as `g5: qualify the supported hardware and cut a release`.

## References and release evidence

### Smartctl distribution checklist

- [ ] Select the exact [upstream release](https://github.com/smartmontools/smartmontools/releases/tag/RELEASE_7_5). Verify executable, database, build materials, source archive and supplied signatures against trusted provenance. Record version, architecture, hashes and source origin. Repeat for every update.
- [ ] Inspect the actual release's [license text](https://raw.githubusercontent.com/smartmontools/smartmontools/RELEASE_7_5/smartmontools/COPYING), [smartctl source header](https://raw.githubusercontent.com/smartmontools/smartmontools/RELEASE_7_5/smartmontools/smartctl.cpp), database and any accompanying runtime files. Keep all applicable copyright, warranty and license notices and ship the full license.
- [ ] Keep smartctl unmodified as its own executable using the documented command line and JSON. Test the core without it. Use the same CLI boundary for optional SMART self-tests. Review whether the delivered programs are independent under [GPLv2 sections 1–3 and 6](https://opensource.org/license/gpl-2.0). Distribution together does not by itself settle this question. Ensure any ColdShelf terms preserve recipients' GPL rights.
- [ ] Provide equivalent access to the matching complete machine-readable source, including applicable build and installation scripts, from the same download location as each installer. Retain the matching source for old binary releases. For offline media include the source on the medium. Do not rely solely on an upstream link.
- [ ] Produce a component inventory and notices for Rust, UI, database, installer and WebView2 dependencies. Check redistribution rights for each artifact. Review third-party terms alongside ColdShelf's [Apache-2.0 license](../LICENSE) before external distribution.

### Engineering references

- [Microsoft volume locking](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-fsctl_lock_volume), [dismount behavior](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-fsctl_dismount_volume) and [disk attributes](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-set_disk_attributes) inform the G0 hardware experiment. They do not prove a particular controller accepts the whole sequence.
- [Windows performance counters](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-disk_performance) and [Windows idle policy](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/ipm-hard-disk-drive-idle-timeout) cover idle observation and OS spin-down.
- [Named pipe access control](https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipe-security-and-access-rights), [Rust for Windows](https://github.com/microsoft/windows-rs), [Tauri capabilities](https://v2.tauri.app/security/capabilities/), [tray](https://v2.tauri.app/learn/system-tray/) and [installer](https://v2.tauri.app/distribute/windows-installer/) guide the desktop and service boundary.
- [smartctl manual](https://manpages.debian.org/testing/smartmontools/smartctl.8.en.html) covers JSON, standby guards, exit status bits and self-tests. Check the manual shipped with the pinned Windows build too.
- [Windows path rules](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file), [SQLite FTS5](https://sqlite.org/fts5.html), [SQLite backup API](https://www.sqlite.org/backup.html) and [BLAKE3](https://github.com/BLAKE3-team/BLAKE3) guide the offline library.

### Gate record template

Record the build commit, tool versions, environment, disk model and controller without serial numbers, test data provenance, expected outcome, observed outcome, evidence location, pass/fail, outstanding risks and reviewer. Keep private traces outside distribution artifacts.

**Final suite.** Run `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets --locked -- -D warnings`, `cargo test --workspace --locked`, `npm ci`, `npm run check --workspace apps/desktop`, `npm test --workspace apps/desktop -- --run` and both release validation scripts. Require clean results. These commands exercise simulated or isolated cases only. Separate supervised hardware records are mandatory for the hardware claims.

**First implementation decision.** Begin with G0 using a simulator. Confirm availability of a non-production SATA disk and independent observation method before the physical qualification step. Without that equipment, continue simulator, UI and catalogue work while keeping real parking disabled. No gate is marked complete by this plan.
