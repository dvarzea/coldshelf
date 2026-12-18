# ColdShelf Implementation Plan

> **Start here** · [Choose an assignment](HANDOFF.md#task-index) · [Shared contracts](CONTRACTS.md) · [Return evidence](HANDOFF.md#return-template)
>
> Work one brief at a time. Follow the test-first checklist and use the recorded upstream contracts. The workflow is tool-independent.

**Goal:** Deliver a Windows cold storage manager that can safely park selected HDDs, find files offline and verify archived copies.

**Architecture:** A Rust Windows service controls enrolled devices through a local authenticated interface. A Tauri desktop process runs file jobs under the signed-in user and serves the tray and management window from local snapshots. A separate unmodified smartctl process supplies health reports.

**Tech Stack:** Rust stable MSVC x64, windows-rs, Tauri 2, Svelte, TypeScript, SQLite with FTS5, BLAKE3, smartmontools 7.5 as the initial candidate, npm, Vitest and PowerShell for release checks.

**Spec:** [ColdShelf product and development roadmap](ROADMAP.md) · Read the product decisions and gate criteria before this checklist. This revision defines the pre-implementation baseline. Use the integrated code and handoff records to establish current status.

## Global Constraints

- Windows 11 x64, one owner, one conventional NTFS data volume per supported SATA HDD. All product scope exclusions apply.
- No changes to the system power plan. No forced dismount, automatic enrollment, automatic repair, source deletion, overwrite or privileged user-file operations.
- Enrolled persistent IDs only. Resolve and verify at point of use. No real device writes in normal test runs. All IDs, model strings and drive letters in tests must be synthetic fixtures. Never exercise destructive failure cases on the user's archive.
- Defaults are 30 minutes idle, 5-second samples, at most three automatic attempts per quiet period (retry after 60 then 300 seconds), 15-minute minimum SMART interval during use, no unattended scheduled wakes. The product spec holds the full policy.
- No live file access during offline browsing. Only explicit user actions or separately authorized jobs may wake managed disks. No telemetry or remote UI.
- Keep service data under protected ProgramData and owner data under LocalAppData on an always-available system volume. Block setup if either would reside on a managed disk.
- Each task has one named acceptance set containing one or more test suites. Demonstrate the specified failure first. Run every listed suite and report each result separately. A skipped suite leaves the set incomplete. Commit only tracked deliverables, never real hardware identifiers, user files, secrets or generated binaries.

## Review Focus

1. A replacement disk takes the old letter between the UI click and execution. Reject the operation and require a fresh selection. Tasks 02, 06, 15.
2. A backup opens the volume between an idle sample and parking. Leave it online and retry safely. Tasks 03, 07.
3. Windows restarts after offlining but before the motor result is saved. Recover access controls without repeating the command. Task 06.
4. An offline search result points through a changed junction or to a renamed file. Never open the wrong object. Tasks 13, 15, 16.
5. The destination fills up after copying but before verification and publication. Keep the source, prior catalogue and existing destination intact. Tasks 16, 17.

---

## Repository and interfaces

All paths below are relative to the repository root. The task file lists assign ownership. Test targets live in the owning crate, with isolated synthetic fixtures. A slash in a folder name indicates a directory. Brace groups expand to individual filenames.

| Path | Responsibility |
|---|---|
| `crates/core/` | Pure policy, persistent identities, clocks, transitions and deterministic simulator |
| `crates/win/` | Windows handles, storage mapping, power observations, performance counters and supported device checks |
| `crates/protocol/` | Versioned typed requests, replies and events. No shell strings |
| `crates/service/` | Windows Service Control Manager integration, authorization, machine database, serialized device actors, timers and health jobs |
| `crates/library/` | Owner-only SQLite store, offline search, archive copies, checksums and job checkpoints |
| `apps/desktop/src-tauri/` | Standard-user service client, local library worker and native tray lifecycle |
| `apps/desktop/src/` | Svelte views and shared state. Render no untrusted HTML |
| `tools/{lab,recovery,approval}/` | Separate opt-in lab harness, administrator recovery utility and approval helper. CS-22 signs production tools. Never ship the lab harness |
| `packaging/`, `qa/`, `docs/` | Installer, dependency manifests, synthetic fixtures, acceptance evidence and recovery guide |

**Shared types.** Use opaque UUIDs for DiskId, JobId, EntryId and RequestId. The Rust package at `apps/desktop/src-tauri` is `cs-desktop`. DiskId keys an enrollment record. It is never a disk number. Store a fingerprint of a unique hardware identifier, model, serial, bus, capacity, partition layout and volume identity. Unknown or conflicting evidence blocks changes. Preserve original Windows path components as UTF-16 bytes and derive separate normalized search text. Times in reports use UTC. In-session deadlines use a monotonic clock.

**State contract.** Snapshot carries DiskId, revision, observed access (Online, Offline, Missing, Blocked, Unknown), last motor observation (Active, Standby, Unknown), observed time, current operation, blocker, deadline and optional cached health. Never infer one state from the other. Mutations include the expected revision and a unique request ID. Reject stale or duplicate requests before side effects. Operations return an updated snapshot or a typed reason and suggested next action. Reconnect by requesting a complete snapshot.

**Storage contract.** Machine tables hold owners, enrollments, policies, operations, device events, health samples and test jobs. The owner database holds disks, scan generations, entries, FTS index, tags, saved queries, file versions, hashes, copy manifests, job runs and schedules. Use foreign keys, transactional migrations, a single writer per store and consistent backup snapshots. Keep hash history until explicit purge. Default ordinary event retention is 90 days and health history is 365 days. Never expire pending recovery records. These retention periods are proposals.

**Build conventions.** Root Cargo workspace packages use the prefix `cs-`. In CS-08 set up the npm workspace with `apps/desktop` as its UI package. Each Rust suite named below is a standalone integration-test target. Add each new crate's manifest, module exports, tests and workspace registration with its first task. Update lockfiles whenever dependencies change. The assertion lines below are test specifications, not implementation code. Live gates require separate lab authorization, a disposable identified disk and documented preconditions. If hardware is unavailable, report the gate as unverified.

## Work order

The [assignment index](HANDOFF.md#task-index) and the prerequisite links below give the direct software dependencies. Each ID denotes one independently reviewable change. G0 through G5 are product acceptance gates. Development with simulated hardware may overlap. No live parking, hardware qualification or external release is implied by a software review. All six gates are required before the first release. No staged public releases are planned.

Each brief has a primary owner, upstream requirements, a shared contract, an acceptance set, a checklist and a return artifact. Include the named integration cases in the failing tests before implementing them. For cross-layer work run the [regression checks](HANDOFF.md#workstation-and-first-checks) on both sides. Carry a separate lab status in the [return template](HANDOFF.md#return-template).

Create the minimum runnable test target and build metadata before a task's first test run. For CS-01, bootstrap the workspace and simulator test target first, then implement the behavior only after observing the failure. A red test should fail on the stated assertion with the fixture loaded. Missing tools or a broken environment are setup errors. Each task includes necessary module registration, focused unit tests for its implementation and a review of its changed files before commit. Gated lab steps remain unchecked until performed.

## G0 · Feasibility

### CS-01

**Establish a safe simulator**  ·  Foundation  ·  G0

**Requires** None. Start here.  ·  [Shared contract](CONTRACTS.md#identity)

**Files**  `Cargo.toml`, `Cargo.lock`, `.gitignore`, `docs/setup.md`, `crates/core/{Cargo.toml,src/lib.rs,src/lease.rs,src/root_binding.rs,src/volume_id.rs}`, `rust-toolchain.toml`, `crates/core/src/{model,simulator}.rs`, `qa/fixtures/devices.json`, `.github/workflows/check.yml`<br>
**Acceptance set**  `crates/core/tests/simulator.rs`<br>
**Contract**  `Spec state contract → SimRig::new(Fixture) and SimRig::advance(Duration) -> Vec<Event>`

- [ ] Specify `no_hardware_by_default` in the acceptance set. Advance the fake clock 30 minutes. Assert zero host device opens and identical event sequences for the same fixture.
- [ ] **Integration case.** Advance 1,800 seconds in one step and again in 360 five-second steps. Require matching ordered sample times and disk IDs, no wall-clock waits and zero host calls. Test the detector with a deliberately attempted fake host open.
- [ ] Run `cargo test -p cs-core --test simulator` and confirm the missing behavior causes the expected failure.
- [ ] Document the tested Windows prerequisites, pinned tool versions, clean build and simulator command in `docs/setup.md`. Include `Cargo.lock` alongside the Rust workspace. CS-08 owns the Node toolchain and npm lockfile.
- [ ] Model two independent fake disks and a fake clock. Build a scripted fault queue keyed by device, operation and call count. Trace every attempted device operation, including rejected opens. Instantiate no Windows adapter in default tests.
- [ ] Define the [lease interface](CONTRACTS.md#lease-interface) and [root binding](CONTRACTS.md#root-binding). Define the shared `VolumeId` value and equality rules. Test GUID case normalization, equal serials with different GUIDs and a serial differing only in its upper 32 bits. Provide independent synthetic targets and directory mappings. Test revocation, expiry, disconnection, a mismatched volume and replacement of a root at the same path without Windows dependencies.
- [ ] Pin the stable Rust toolchain, configure locked Rust CI and define the shared types, fake storage, clock and event recorder.
- [ ] Seed online, offline, busy, absent, protected and duplicate samples.
- [ ] Rerun `cargo test -p cs-core --test simulator` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g0: establish a safe simulator`.

**Return the tools and fixtures.** Export fixture loading, a deterministic clock, the lease and root-binding traits, independent fakes, snapshots and a trace assertion helper from `cs-core`. Prove a clean Windows checkout can run the simulator with the lockfile. The default simulator must run without an installed service.

**Consumers** [CS-02](#cs-02), [CS-13](#cs-13) · [Assignment index](HANDOFF.md#task-index)

### CS-02

**Identify eligible hardware without enrolling it**  ·  Windows  ·  G0

**Requires** [CS-01](#cs-01)  ·  [Shared contract](CONTRACTS.md#identity)

**Files**  `crates/win/src/{inventory,identity,dependencies}.rs`<br>
**Acceptance set**  `crates/win/tests/eligibility.rs`<br>
**Contract**  `SimRig inventory → classify(Inventory, Fingerprint) -> Eligibility`

- [ ] Specify `reused_letter_is_not_identity` in the acceptance set. Replace the device behind F: or duplicate its hardware serial. Both reject. A correctly matched disk with changed number is recognized. Reject every excluded topology and unverified hidden volume.
- [ ] **Integration case.** Swap the candidate after approval but before opening the control handle. Expect `IdentityChanged` and no write. Change only the disk number and expect the original DiskId to remain valid.
- [ ] Add failing case `volume_change_is_not_new_hardware` in `eligibility.rs`. With stable hardware, layout and topology, vary GUID only, NTFS serial only and both. Require IdentityChanged without changing enrollment. Reject the same GUID-change candidate for re-verification when another enrollment holds its serial, even if absent. Also reject changed hardware, layout, topology, duplicates and unresolved evidence.
- [ ] Run `cargo test -p cs-win --test eligibility` and confirm the missing behavior causes the expected failure.
- [ ] On explicit discovery only, collect volume extents, mount folders, hardware IDs, the [VolumeId pair](CONTRACTS.md#root-binding) for the online data volume, layout and system roles (boot, recovery, paging and dump) in a read-only inventory.
- [ ] Classify the inventory without further I/O. Deduplicate paths by physical evidence. Issue a candidate only for one unambiguous supported mapping. Return a stable denial code and user-readable explanation otherwise.
- [ ] Cover missing and conflicting identifiers, duplicate paths to one disk, mirrored extents, changed layouts, protected roles, encryption and unreadable role information in a table-driven test.
- [ ] Classify [re-verification eligibility](CONTRACTS.md#volume-re-verification) separately from ordinary eligibility. Compare the hardware portion of the fingerprint independently from VolumeId. A recoverable mismatch never grants ordinary access.
- [ ] Rerun `cargo test -p cs-win --test eligibility` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g0: identify eligible hardware without enrolling it`.

**Return the device evidence.** Deliver the inventory adapter, pure classifier, a revalidation entry point and positive and negative fixtures usable by both the lock adapter and enrollment service.

**Consumers** [CS-03](#cs-03), [CS-05](#cs-05) · [Assignment index](HANDOFF.md#task-index)

### CS-03

**Prove a safe Windows offline transition**  ·  Windows  ·  G0

**Requires** [CS-02](#cs-02)  ·  [Shared contract](CONTRACTS.md#power)

**Files**  `crates/win/src/{volume_lock,offline}.rs`, `tools/lab/src/main.rs`, `qa/lock-matrix.md`<br>
**Acceptance set**  `crates/win/tests/transition.rs`<br>
**Contract**  `Eligibility → lock_all(VerifiedDevice) -> Result<LockSet> and set_offline(&LockSet) -> Result<Access>`

- [ ] Specify `late_open_blocks_park` in the acceptance set. Inject a late open, flush failure and lock failure. Expect no offline write. Success preserves read-only flags, records retained locks and confirms Explorer access disappeared.
- [ ] **Integration case.** Fault each step. Assert no unprotected interval before the offline write, no write after a failed lock and exactly one close per owned handle. Record uncertain state on post-write loss.
- [ ] Run `cargo test -p cs-win --test transition` and confirm the missing behavior causes the expected failure.
- [ ] Define a single owner of volume and disk handles. Acquire locks in deterministic volume order. Unwind in reverse order on every early return. A verification failure after the offline request is an uncertain outcome.
- [ ] Implement the reverse online path for recovery in the lab adapter before testing any real offline operation. Trace flush, lock, last identity check, attribute change, observed access and release independently.
- [ ] Default to dry-run. Under retained locks set only the offline attribute with `Persist = TRUE`. Verify before release and record the precise Windows status on failure. Never force a dismount.
- [ ] Test restart persistence for Park and Activate and classify unknown outcomes under the [ownership rules](CONTRACTS.md#persistence-and-ownership).
- [ ] Rerun `cargo test -p cs-win --test transition` and require all cases to pass.
- [ ] **Separate validation.** On disposable media test an open file, writer, mount race and clean cycle. Determine whether the lock can remain held through the transition. A failed sequence blocks support for this stack. Run the [stock Windows contention matrix](CONTRACTS.md#contention) and report success rates, timings and unknown blockers in `qa/lock-matrix.md`.
- [ ] Review the scoped diff and commit as `g0: prove a safe windows offline transition`.

**Return the guarded offline transaction.** Expose an offline proof tied to the verified device and current operation. Supply a dry-run trace plus an unfilled lab matrix until qualified. Task 04 must be able to consume the proof without opening a different device.

**Consumers** [CS-04](#cs-04) · [Assignment index](HANDOFF.md#task-index)

### CS-04

**Qualify SATA standby and wake**  ·  Windows  ·  G0

**Requires** [CS-03](#cs-03)  ·  [Shared contract](CONTRACTS.md#power)

**Files**  `crates/win/src/{standby,activate,capabilities}.rs`, `tools/lab/src/power.rs`, `qa/power-matrix.md`, `docs/estimate-review.md`<br>
**Acceptance set**  `crates/win/tests/power.rs`<br>
**Contract**  `VerifiedDevice and Access → park_motor(OfflineDevice) -> MotorObservation and activate(VerifiedDevice) -> Result<Access>`

- [ ] Specify `standby_refusal_is_visible` in the acceptance set. An offline disk with rejected passthrough stays Offline with Unknown motor state. A letter conflict never opens the replacement. No standby is sent before offline confirmation.
- [ ] **Integration case.** Simulate accepted standby followed by verification timeout, an unsupported controller, stale capability evidence and activation with a stolen letter. Assert zero fallback force operations.
- [ ] Run `cargo test -p cs-win --test power` and confirm the missing behavior causes the expected failure.
- [ ] Separate support for offline, standby, non-waking verification and online recovery. Do not equate an accepted ATA request with a motor observation.
- [ ] Implement activate with an occupied-letter preflight, identity check, bounded wait for the expected mount and verification after mounting. Report a mount conflict without changing unrelated drive letters.
- [ ] Evaluate native ATA standby and check-power-mode support with a bounded timeout.
- [ ] Use the same verified handle where possible.
- [ ] Record whether the check wakes the disk.
- [ ] Support recovery online even when standby failed. Clear the offline bit persistently on activation. Test reboot after both transitions with independent motor observation, no service replay and a lost mount letter.
- [ ] Never alter firmware settings.
- [ ] Rerun `cargo test -p cs-win --test power` and require all cases to pass.
- [ ] **Separate validation.** On an expendable SATA HDD, compare independent power evidence with observed states during park, wake, reboot and resume. Document unsupported controllers. No automatic parking until G0 passes. Use observed capability results to disable unsupported functions and show the reason in the UI.
- [ ] Review the scoped diff and commit as `g0: qualify sata standby and wake`.

**Return the capability and recovery results.** Publish one result per capability and controller tuple with evidence provenance. Provide a simulated success path and an unsupported path to the service. Real automatic parking remains disabled pending G0 lab evidence. At G0 close, document a [fresh estimate](ROADMAP.md#release-gates) with its evidence and assumptions in `docs/estimate-review.md`. If blocked, record the missing evidence instead of a date.

**Consumers** [CS-06](#cs-06) · [Assignment index](HANDOFF.md#task-index)

## G1 · Safe controller

### CS-05

**Secure the Windows service boundary**  ·  Service  ·  G1

**Requires** [CS-02](#cs-02)  ·  [Shared contract](CONTRACTS.md#messages)

**Files**  `crates/protocol/src/messages.rs`, `qa/fixtures/protocol/` (including `lease-target.json` and `lease-target-same-serial.json`), `qa/fixtures/protocol/reverify-{approve,cancel,expired,clone}.json`, `tools/approval/src/main.rs`, `crates/service/src/approval.rs`, `crates/service/src/{main,pipe,owner,enroll}.rs`, `crates/service/migrations/001_machine.sql`<br>
**Acceptance set**  `crates/service/tests/authorization.rs`<br>
**Contract**  `Eligibility and Snapshot → handle(VerifiedCaller, Request) -> Reply`

- [ ] Specify `reject_untrusted_control` in the acceptance set. Remote, wrong-owner, stale, oversized, malformed and raw-command requests cause zero device effects. Enrollment without administrator authorization fails. An owner can list approved disks.
- [ ] **Integration case.** Exercise partial reads, multiple frames, replay, invalid versions, a different local account, a forged owner field, token reuse and a disconnected caller. Assert the simulated device trace is unchanged after rejection.
- [ ] Add failing case `reverify_requires_bound_approval` in `authorization.rs`. Round-trip approve, cancel, expired-challenge and clone-rejection fixtures, plus a blocked snapshot with `canReverify: false` and `reverifyUnavailable: VolumeOffline`. Reject a `ReverifyVolume` request for that disk. Reject replay, alternate session, substitution of either pair, a stale revision and a client-supplied replacement. A valid approval authorizes exactly one matching operation. No test may trigger a device command.
- [ ] Run `cargo test -p cs-service --test authorization` and confirm the missing behavior causes the expected failure.
- [ ] Own the v1 envelope, `qa/fixtures/protocol/`, machine migration 001 and the local client codec used by the desktop. Define positive and denial fixtures before wiring OS transport. Store the verified enrollment [VolumeId](CONTRACTS.md#root-binding) in machine migration 001. Round-trip the two lease reply fixtures in the authorization suite. Preserve the decimal serial above 2^53 exactly and assert the distinct GUIDs produce unequal identities. Reject partial pairs, overflow and client-supplied volume claims.
- [ ] Implement the [UAC helper and service verification](CONTRACTS.md#administrator-approval). Test owner and approving administrator with different credentials in one interactive session. Reject a different session, a non-elevated caller, canceled UAC, expired challenge, changed owner request and replay.
- [ ] Create a restricted local-only named pipe, verify both endpoints and caller identity, cap messages at 64 KiB, use protocol version 1 and fixed operation enums.
- [ ] Initialize a protected machine store through a configurable path. Use an isolated temporary database in tests.
- [ ] Allow only the specifically approved enrollment, re-verification or owner change. Assert no drive state change, no elevated UI and no webview access to approval secrets.
- [ ] Define [ReverifyVolume and the helper display](CONTRACTS.md#volume-re-verification). Bind both pairs and the intended owner, session and revisions to the existing one-time challenge. Assert the real approval view model includes model, capacity, serial suffix, old and new pairs, possible causes and the conditional data-loss warning. Use a test transaction for the authorization boundary until CS-07 implements the durable update.
- [ ] Rerun `cargo test -p cs-service --test authorization` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g1: secure the windows service boundary`.

**Return the authenticated protocol.** Provide a fake single-owner endpoint, validated request types and snapshot fixtures. Include a separate Windows transport test using an isolated pipe name and no persistent service installation.

**Consumers** [CS-06](#cs-06), [CS-07](#cs-07), [CS-08](#cs-08), [CS-09](#cs-09), [CS-15](#cs-15) · [Assignment index](HANDOFF.md#task-index)

### CS-06

**Serialize disk control and recover crashes**  ·  Service  ·  G1

**Requires** [CS-04](#cs-04), [CS-05](#cs-05)  ·  [Shared contract](CONTRACTS.md#messages)

**Files**  `crates/service/migrations/002_journal.sql`, `crates/service/src/{actor,journal,reconcile}.rs`, `tools/recovery/src/main.rs`<br>
**Acceptance set**  `crates/service/tests/reconciliation.rs`<br>
**Contract**  `Request, lock_all, set_offline, park_motor and activate → apply(DiskId, Intent, Revision, RequestId) -> Result<Snapshot>`

- [ ] Specify `restart_after_offline` in the acceptance set. Crash after each recorded phase. Restart with Windows offline and motor unknown. Expect no repeated command and an available On action. Replaying a request, swapping the device or clicking twice produces no second effect.
- [ ] **Integration case.** Run concurrent Park and Activate with the same revision. Only one can start. Replay its request ID after restart, then reuse it with a different payload. Neither case may send another device command.
- [ ] Add failing case `identity_block_precedes_device_io` in `reconciliation.rs`. With a recorded mismatch, attempt manual and timed parking, activation, administrator recovery and replay of queued work after a restart. Expect no lock, mount, attribute write or motor command. The unrelated disk stays usable.
- [ ] Run `cargo test -p cs-service --test reconciliation` and confirm the missing behavior causes the expected failure.
- [ ] Create one mailbox per enrollment. Require request deduplication and revision comparison inside the serialized critical section. Persist a pending record before any device mutation.
- [ ] Implement the power sequence in the shared contract. Model failure before and after each durable write. A timeout is a reason to inspect observed access before deciding whether recovery is necessary.
- [ ] Record intent durably, execute one operation per disk, recheck identity at mutation, publish observed outcomes and reconcile on startup, removal and service loss.
- [ ] Add a read-only recovery list and a separately confirmed, identity-checked administrator online action. Build an unsigned development utility here. CS-22 signs and verifies it for distribution. Test prior offline state, stale ownership and a crash after a persistent flag write.
- [ ] Stop before mutation if journal persistence fails.
- [ ] Enforce the [identity block](CONTRACTS.md#volume-re-verification) before power operations and in independent recovery. Preserve the existing journal and ownership evidence. Route approval to the serialized service operation without calling the power adapter. CS-07 owns the transaction that includes reservations.
- [ ] Rerun `cargo test -p cs-service --test reconciliation` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g1: serialize disk control and recover crashes`.

**Return the operation journal.** Provide the actor entry point, sanitized timeline and recovery command with no dependency on the desktop process. Include a trace for each crash boundary and the independent bring-online procedure.

**Consumers** [CS-07](#cs-07), [CS-11](#cs-11) · [Assignment index](HANDOFF.md#task-index)

### CS-07

**Implement idle, holds and startup rules**  ·  Policy  ·  G1

**Requires** [CS-05](#cs-05), [CS-06](#cs-06)  ·  [Shared contract](CONTRACTS.md#timing)

**Files**  `crates/core/src/idle.rs`, `crates/core/tests/idle.rs`, `crates/service/tests/idle.rs`, `crates/service/migrations/003_reservations.sql`, `crates/service/src/{counters,timers,leases,reverify}.rs`<br>
**Acceptance set**  `crates/core/tests/idle.rs` and `crates/service/tests/idle.rs`<br>
**Contract**  `Snapshot and Sample → evaluate_idle(Policy, Sample, Holds, Clock) -> Decision`

- [ ] Specify `busy_at_deadline` in the acceptance set. No park at 29:59. Eligible at 30:00 with clean observations. Activity at 29:59 resets the clock. A busy lock at 30:00 permits retries at 31:00 and 36:00 only, assuming no intervening activity. Assert no fourth attempt or notification loop over 24 idle hours. Missing samples, resume, a hold or active job cannot trigger parking.
- [ ] **Integration case.** Race job acquisition with a park request. An accepted lease blocks the operation and an accepted park rejects the lease. Expiration never permits an immediate forced park.
- [ ] Add failing case `reverify_is_atomic_across_restart` in service `idle.rs`. Inject failure before commit, between each database write and after commit before reply. Expect either the old blocked pair with no successful audit event or the new pair with exactly one revision increment, one audit event and no valid old leases. Replay the request and verify no second update. Race a conflicting enrollment against approval and require rejection if the serial is no longer unique.
- [ ] Run `cargo test -p cs-core --test idle` and `cargo test -p cs-service --test idle` and confirm the missing behavior causes the expected failure.
- [ ] Implement pure decisions with clock injection first, then connect counters and lease ownership. Keep the 5-second sampler online-only. Start a full quiet window after a hold, missed interval or lost client.
- [ ] Test 5, 30 and 240 minutes, disabled mode, 2-minute startup opt-in, [bounded retry](CONTRACTS.md#contention), a hold set Monday at 02:00 ending Tuesday at 08:00, missing counters and long suspend. Use exact boundary values rather than sleeping in tests.
- [ ] Wire five-second online samples to the actor.
- [ ] Implement all timeout, startup, hold and manual Off rules from the spec.
- [ ] Derive the target from verified enrollment. In the service idle suite use both CS-05 replies to exercise [VolumeId equality](CONTRACTS.md#root-binding). Grant only when current evidence matches both fields and the disk and topology checks pass. Reject a same-serial clone at acquisition and revoke on substitution during renewal. Never retarget an existing lease.
- [ ] Cover loss of renewal, explicit Retry after three blocked attempts and a fresh full quiet period after activity.
- [ ] Expired leases require a new observation period and lock checks.
- [ ] Treat OS motor sleep separately from access.
- [ ] Add the re-verification audit log and per-disk last-approved-change record to `crates/service/migrations/003_reservations.sql` alongside reservations and holds, following [migration ownership](CONTRACTS.md#library). Exempt audit records from ordinary event retention.
- [ ] Implement [the durable re-verification transaction](CONTRACTS.md#volume-re-verification) using the existing actor and machine store. Deny acquisition, renewal and active guard checks immediately on mismatch. Invalidate previous grants, pending actions and stale publication authority. Reconcile from committed state on startup without replaying approval or device commands. Exercise an interrupted scan and an unaffected second disk.
- [ ] Rerun `cargo test -p cs-core --test idle` and require all cases to pass. Also require `cargo test -p cs-service --test idle` to pass too.
- [ ] Review the scoped diff and commit as `g1: implement idle, holds and startup rules`.

**Return the timer and lease decisions.** Publish the decision enum and reason codes, service timers, the production reservation endpoint and tests for both `cs-core` and `cs-service`. Expose the next deadline and blocker on snapshots.

**Consumers** [CS-09](#cs-09), [CS-12](#cs-12), [CS-15](#cs-15) · [Assignment index](HANDOFF.md#task-index)

### CS-08

**Build the tray and dashboard**  ·  Desktop  ·  G1

**Requires** [CS-05](#cs-05)  ·  [Shared contract](CONTRACTS.md#messages)

**Files**  `.node-version`, `package.json`, `package-lock.json`, `apps/desktop/package.json`, `.github/workflows/check.yml`, `apps/desktop/src-tauri/Cargo.toml`, `apps/desktop/src-tauri/src/{main,client,tray}.rs`, `apps/desktop/src-tauri/capabilities/default.json`, `apps/desktop/src/{App.svelte,store.ts,Dashboard.svelte,Shelf.svelte}`<br>
**Acceptance set**  `apps/desktop/src/shelf.test.ts`<br>
**Contract**  `Reply and events → applySnapshot(snapshot: Snapshot): void and requestAccess(id: DiskId, enabled: boolean): Promise<Reply>`

- [ ] Specify `no_optimistic_sleep` in the acceptance set. Render offline with unverified motor, busy, missing and disconnected fixtures. Double-clicking Off sends one request. Reconnect refreshes state. Closing the window keeps the tray running.
- [ ] **Integration case.** Inject out-of-order events and a reconnect with a new service session. Assert stale updates cannot revert the card and only one click is submitted while pending. Verify tray and dashboard use the same store.
- [ ] Run `npm test --workspace apps/desktop -- --run src/shelf.test.ts` and confirm the missing behavior causes the expected failure.
- [ ] Pin Node, create the npm workspace and generate the lockfile with real dependencies. Add desktop CI. Initialize Svelte, TypeScript, Vitest, Tauri and the frontend check script. Own the native tray, routes, shared state and `apps/desktop/src-tauri/Cargo.toml`. Use the protocol fixtures for development without an installed service.
- [ ] Render On, Off, pending, missing, blocked, failed standby, offline-only, busy and disconnected states. Offer a recovery path even if SMART data is absent. Never derive motor state from toggle position.
- [ ] Configure a local-only Tauri window, minimal capabilities and a restrictive content policy.
- [ ] Connect the native tray and cached dashboard to a common revision-aware store.
- [ ] Provide keyboard switches, pending states, holds, pause automation and recovery links. Test a native single-click plus double-click sequence. Show the tray panel once with no flash or toggle. Dashboard opening requires an explicit menu or panel action.
- [ ] Rerun `npm test --workspace apps/desktop -- --run src/shelf.test.ts` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g1: build the tray and dashboard`.

**Return the standard-user shell.** Deliver the shared view store, typed service client, accessible controls and an isolated fixture mode with no live fallback. Document where feature modules register views.

**Consumers** [CS-09](#cs-09), [CS-12](#cs-12), [CS-15](#cs-15) · [Assignment index](HANDOFF.md#task-index)

### CS-09

**Enroll and manage multiple disks**  ·  Desktop  ·  G1

**Requires** [CS-05](#cs-05), [CS-07](#cs-07), [CS-08](#cs-08)  ·  [Shared contract](CONTRACTS.md#timing)

**Files**  `apps/desktop/src/{AddDisk,Disks,Settings,Activity}.svelte`, `apps/desktop/src-tauri/src/{settings,blockers}.rs`<br>
**Acceptance set**  `apps/desktop/src/settings.test.ts`<br>
**Contract**  `Snapshot and EnrollmentCandidate → savePolicy(id: DiskId, policy: Policy): Promise<Reply>`

- [ ] Specify `enrollment_is_explicit` in the acceptance set. No inventory scan on window open. The wizard shows every affected volume and exclusions. Enrollment changes no power state. Updating A leaves B alone. Removal offers metadata and access choices.
- [ ] **Integration case.** Open two settings editors against one revision. Require refresh after the first save. Test removal while a job is active, removal of an absent disk and refusal of a changed candidate.
- [ ] Add failing case `reverify_is_explicit_and_warns_on_serial_change` in `settings.test.ts`. Exercise the four CS-05 fixtures. A unique GUID-only change offers Re-verify volume without claiming files were lost. A serial change warns of possible loss and recommends verification before archiving. Cancel and expiry keep controls blocked. Ambiguity, a hardware or layout change and clone detection offer no approval path. For each `reverifyUnavailable` value, including `VolumeOffline`, show the reason and link the matching [recovery guide](recovery.md#changed-volume) section. Never offer an in-app bring-online action for a blocked disk.
- [ ] Run `npm test --workspace apps/desktop -- --run src/settings.test.ts` and confirm the missing behavior causes the expected failure.
- [ ] Build a scan warning, whole-disk disclosure including reboot persistence, optional indexing trade-offs and explicit confirmation using CS-05’s helper. Re-resolve the candidate after admin approval. Canceling any step must leave enrollment and power state untouched.
- [ ] Show a bounded retry countdown, one notification and Retry. Support optional [known-file diagnostics](CONTRACTS.md#contention) with the owner’s consent. Test no known file, no results and access denied. Never change indexing or shut down an application.
- [ ] Round-trip paused automation, timeout, hold, startup preference, custom name and per-disk state. Expose read-only exclusion reasons, the selected mount paths and occupied-letter guidance.
- [ ] Add explicit discovery warning, admin enrollment flow, custom names, timer validation, startup choices, login/tray preferences, activity filters and removal.
- [ ] Show why a disk is ineligible and prevent a stale confirmation from targeting changed hardware.
- [ ] Render the [re-verification flow](CONTRACTS.md#volume-re-verification) from the service snapshot. Launch CS-05’s protected helper only on explicit action. Do not send replacement identities from the webview. On committed success show the rescan requirement, retain the changed-serial warning and avoid automatic wake, retry or scan.
- [ ] Rerun `npm test --workspace apps/desktop -- --run src/settings.test.ts` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g1: enroll and manage multiple disks`.

**Return the enrollment and policy editor.** Supply a two-device UI fixture, redacted enrollment events and the policy editor used by the controller demonstration. Keep metadata purge separate from removal. Implement [access restoration](CONTRACTS.md#persistence-and-ownership) and explicit acknowledgement for disks left offline.

**Consumers** [CS-10](#cs-10) · [Assignment index](HANDOFF.md#task-index)

### CS-10

**Validate the complete controller**  ·  Integration  ·  G1

**Requires** [CS-09](#cs-09)  ·  [Shared contract](CONTRACTS.md#power)

**Files**  `crates/service/tests/support/controller.rs`, `qa/controller.md`, `docs/recovery.md`<br>
**Acceptance set**  `crates/service/tests/controller.rs`<br>
**Contract**  `SimRig plus service and client → run_scenario(ControllerCase) -> Trace`

- [ ] Specify `two_disks_one_busy` in the acceptance set. With A held open and B idle, only B parks. Disconnect the client during parking, restart and restore B. Exactly one mutation occurs per intent and the timeline explains A.
- [ ] **Integration case.** Assert no activity on one disk resets another disk’s timer. Verify blocked actions never enter the device trace. Prove a recovery request refuses a changed identity.
- [ ] Add failing case `reverify_recovers_only_the_approved_disk` in `controller.rs`. On A, simulate a GUID change, denial, fresh approval and reconnect. Verify the new revision, one audit event, invalid old lease, rescan guidance and zero power commands. B remains unchanged. A colliding enrollment must never reach approval.
- [ ] Run `cargo test -p cs-service --test controller` and confirm the missing behavior causes the expected failure.
- [ ] Run the real client codec, service actor and timer policy against injected device adapters. Use the same enrollment approval path as the desktop with a synthetic caller.
- [ ] Capture ordered timelines for A busy while B parks, disconnect and reconnect during activation, maintenance hold, service restart and offline recovery without a UI.
- [ ] Connect the same policy and device adapters used by the real service to the simulator.
- [ ] Record an independent Disk Management recovery procedure, including what to do if a letter is occupied.
- [ ] No formatting or initialization.
- [ ] Extend `docs/recovery.md` with the full procedure while keeping its [Changed volume](recovery.md#changed-volume) and [Supervised recovery](recovery.md#supervised-recovery) sections. Write user steps there, not links into engineering contracts. Verify that the simulated controller reports the same next steps, including `VolumeOffline` for an offline blocked disk. Leave live catalogue freshness assertions to CS-15.
- [ ] Rerun `cargo test -p cs-service --test controller` and require all cases to pass.
- [ ] **Separate validation.** Demonstrate enrollment, tray control, automatic parking, holds, busy retry, service interruption, independent recovery and removal on a spare disk. Do not use a personal archive for this test.
- [ ] Review the scoped diff and commit as `g1: validate the complete controller`.

**Return the controller demonstration.** Supply replayable fixtures, `qa/controller.md` and `docs/recovery.md`. Give the desktop agent named examples of each operator-visible failure. List any unperformed physical checks explicitly.

**Consumers** [CS-21](#cs-21) · [Assignment index](HANDOFF.md#task-index)

## G2 · Health

### CS-11

**Bundle and isolate smartctl**  ·  Health  ·  G2

**Requires** [CS-06](#cs-06)  ·  [Shared contract](CONTRACTS.md#health)

**Files**  `packaging/smartmontools.lock`, `packaging/notices/README.md`, `crates/service/src/{smartctl,smart_json}.rs`, `qa/fixtures/smart/`<br>
**Acceptance set**  `crates/service/tests/smartctl.rs`<br>
**Contract**  `VerifiedDevice and HealthAction → collect_health(DiskId, HealthAction) -> HealthResult`

- [ ] Specify `invalid_tool_fails_closed` in the acceptance set. Missing, altered or timed-out executable disables health only. Reject unexpected arguments. Parse partial JSON and warning exit bits without reporting healthy. Offline, replaced and uncertain disks spawn no process.
- [ ] **Integration case.** Exercise warning bitmasks, unknown fields, wrong-device replies, unsupported SMART, malformed data, executable substitution and a hung child. Confirm inactive devices never launch the collector.
- [ ] Run `cargo test -p cs-service --test smartctl` and confirm the missing behavior causes the expected failure.
- [ ] Separate the trusted executable locator, process runner, parser and state reducer. Test the runner with a fake child process and recorded synthetic stdout, stderr, status and timeout combinations.
- [ ] Check provenance and pin the unmodified executable and matching source by digest. Collect no identifying fields in ordinary logs.
- [ ] Use a protected absolute executable path, fixed arguments, no shell, restricted environment, bounded output and timeout.
- [ ] Keep the device binding valid across launch and check the returned identity. Refuse uncertain mappings. Use JSON and standby guards. Never launch smartd.
- [ ] Rerun `cargo test -p cs-service --test smartctl` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g2: bundle and isolate smartctl`.

**Return the smartctl runner.** Hand over typed partial reports and fixtures plus the version, checksum, signing evidence and corresponding-source inventory. Leave packaging blocked if provenance cannot be verified.

**Consumers** [CS-12](#cs-12) · [Assignment index](HANDOFF.md#task-index)

### CS-12

**Report health without waking disks**  ·  Health  ·  G2

**Requires** [CS-07](#cs-07), [CS-08](#cs-08), [CS-11](#cs-11)  ·  [Shared contract](CONTRACTS.md#health)

**Files**  `crates/service/src/{health,self_tests}.rs`, `crates/service/migrations/004_health.sql`, `apps/desktop/src/{Health,HealthHistory}.svelte`, `apps/desktop/src/health.test.ts`<br>
**Acceptance set**  `crates/service/tests/health.rs` and `apps/desktop/src/health.test.ts`<br>
**Contract**  `HealthResult → reduce_health(Previous, HealthResult) -> HealthSample`

- [ ] Specify `cached_health_stays_cached` in the acceptance set. Advance a parked disk 24 hours and open Health repeatedly. Expect zero tool launches, dated cached values and unsupported fields marked unavailable. An active self-test prevents automatic parking.
- [ ] **Integration case.** Exercise failed SMART status, rising pending sectors, unavailable temperature and external tests. Confirm the UI explains stale readings. Simulate 24 hours offline and assert zero tool launches.
- [ ] Run `cargo test -p cs-service --test health` and `npm test --workspace apps/desktop -- --run src/health.test.ts` and confirm the missing behavior causes the expected failure.
- [ ] Add `crates/service/migrations/004_health.sql`. Model sample validity per field. Save actual sample time and separate last-attempt time. A failed refresh must not replace good history with zeroes.
- [ ] Use the shared scheduler eligibility decision. Self-tests require an exclusive hold, explicit action and a recoverable record of start, last known progress and observed result.
- [ ] Persist trends and thresholds, flag worsening sector counts, show actual SMART status and test history.
- [ ] Schedule observations only under the active-use policy. Treat self-tests as separate consented work and check for external tests before parking. Defer on uncertainty during known tests.
- [ ] Support explicit short/extended tests, track completion after restart and explain unsupported tests.
- [ ] Pause intensive jobs on failure alerts.
- [ ] Run the separate health UI test.
- [ ] Rerun `cargo test -p cs-service --test health` and require all cases to pass. Also run `npm test --workspace apps/desktop -- --run src/health.test.ts` and require a pass.
- [ ] **Separate validation.** Measure idle timing with health enabled and disabled. A health check that wakes a parked disk or perpetually resets its timer fails this gate.
- [ ] Review the scoped diff and commit as `g2: report health without waking disks`.

**Return the health history and tests.** Deliver `HealthSample`, active-test state, the intensive-job pause signal and UI fixtures for Tasks 19 and 21. Keep the no-wake comparison separate from simulation results.

**Consumers** [CS-19](#cs-19) · [Assignment index](HANDOFF.md#task-index)

## G3 · Offline library

### CS-13

**Walk NTFS directories and publish a reliable offline catalogue**  ·  Library  ·  G3

**Requires** [CS-01](#cs-01)  ·  [Shared contract](CONTRACTS.md#library)

**Files**  `crates/library/Cargo.toml`, `crates/library/src/{store,scan,paths,ntfs}.rs`, `crates/library/tests/ntfs_walk.rs`, `crates/library/migrations/001_catalogue.sql`<br>
**Acceptance set**  `crates/library/tests/scan.rs` and `crates/library/tests/ntfs_walk.rs`<br>
**Contract**  `CS-01 traits → scan(Root, &dyn JobLease, &dyn RootBinding) -> Result<ScanReport, ScanError>`

- [ ] Specify `interrupted_generation_is_hidden` in the scan suite. Simulate cancellation, disconnect, lease revocation between batches and root replacement just before publication. Stop further reads and preserve the last successful generation.
- [ ] **Integration case.** In `ntfs_walk.rs` run `scan` through the production [NTFS binding and walker](CONTRACTS.md#root-binding) with a test lease on a temporary system-drive NTFS tree. Force multiple batches. Use real directory handles and real entries for every traversal case below.
- [ ] Add failing case `old_generations_stay_stale_after_reverify` in `scan.rs`. Supply synthetic target revisions A → B → A, a late old scan and a canceled refresh. Preserve all prior generations as stale for the affected disk, leave other disks unchanged and reject stale publication. Only freshly covered entries in a successful current-generation scan regain eligibility.
- [ ] Run `cargo test -p cs-library --test scan` and `cargo test -p cs-library --test ntfs_walk` on Windows and confirm the missing behaviors fail.
- [ ] Implement the owner-side Windows `RootBinding` and `BoundRoot` in `ntfs.rs` with filesystem APIs only. Retain the checked root and perform the actual relative walk in `next_batch`. No dependency on `cs-win`, disk adapters, service or desktop. Keep CS-01 fakes for deterministic fault injection.
- [ ] In `wrong_volume_never_enumerates`, change only the fixture target GUID while keeping the observed serial. Require VolumeMismatch before the first enumeration. Also reject a changed serial under the same GUID. Never use a second disk.
- [ ] Seed a readable subtree, then deny listing that child using a reversible fixture-only ACL. Require a coverage warning, stale prior child records and continued sibling traversal. Restore the ACL during cleanup.
- [ ] Create a junction to an ancestor and a junction to a sibling outside the scan root. Require termination, skipped-link reports and no visits to the outside sentinel. Clean up the links without traversing them.
- [ ] Assert two hard-link names retain distinct paths and the same file ID. Rename a file between scans and verify the updated path. Round-trip unusual NTFS names, including non-BMP and unpaired UTF-16 code units, through stored raw components without lossy conversion.
- [ ] Open the owner store on a fixed system path. Apply [root binding checks](CONTRACTS.md#root-binding) at entry, each batch and publication. Traverse via the retained root, preserve lossless names and skip reparse points without resolving their targets.
- [ ] Own the [publication transaction](CONTRACTS.md#catalogue-publication) under migration 001. Use a per-root scan generation, cancellation tokens, bounded transactions and coverage records. Leave a previous complete generation queryable during scans. Within the same verified identity, carry stale entries forward only under inaccessible subtrees. Never carry old-volume entries into a new identity’s live generation.
- [ ] Record skipped items, root exclusions and volume-relative identities in owner migration 001.
- [ ] Keep entries, hash history and tags independent of mutable paths.
- [ ] Use CS-01 values only. Preserve the target pair and topology revision with generation provenance. Reconcile stale history idempotently per disk without deleting prior entries or rewriting their identities. Keep the [catalogue recovery rule](CONTRACTS.md#volume-re-verification) independent of service messages, desktop and future hash tables.
- [ ] Rerun `cargo test -p cs-library --test scan` and `cargo test -p cs-library --test ntfs_walk` on Windows. Require both to pass. Record unavailable fixture capabilities as incomplete, never substitute fake traversal results.
- [ ] Review the scoped diff and commit as `g3: publish a reliable offline catalogue`.

**Return the catalogue generations.** Deliver the tested production walker, fixture builder, owner migration, scan report and an immutable published-generation query for search and integrity consumers.

**Consumers** [CS-14](#cs-14), [CS-15](#cs-15) · [Assignment index](HANDOFF.md#task-index)

### CS-14

**Search all catalogues without disk access**  ·  Library  ·  G3

**Requires** [CS-13](#cs-13)  ·  [Shared contract](CONTRACTS.md#library)

**Files**  `crates/library/src/{index,search,tags}.rs`, `crates/library/src/scan.rs`, `crates/library/src/store.rs`, `crates/library/migrations/002_search.sql`, `qa/fixtures/library.md`<br>
**Acceptance set**  `crates/library/tests/search.rs`, `crates/library/tests/scan.rs` and `crates/library/tests/ntfs_walk.rs`<br>
**Contract**  `ScanReport and local store → search(Query, Cursor) -> Page<EntrySummary>`

- [ ] Specify `offline_is_local_only` in the acceptance set. Block all device, filesystem shell and thumbnail adapters. Test punctuation, short terms, accents, CJK, duplicate names, filtered pages, exclusions, stale timestamps and an absent drive. Searching still works.
- [ ] **Integration case.** Instrument every entry point to live storage and shell metadata. Assert zero attempts on browse, filter, inspect, sort and copy-path. Measure 100 warm queries separately from fixture creation.
- [ ] Add `index_failure_preserves_generation` and `readers_see_consistent_generation` to the search suite.
- [ ] Run `cargo test -p cs-library --test search` to observe the missing behavior and run both CS-13 regression suites, `cargo test -p cs-library --test scan` and `cargo test -p cs-library --test ntfs_walk`.
- [ ] Extend CS-13’s `scan.rs` staging and `store.rs` transaction per [catalogue publication](CONTRACTS.md#catalogue-publication). Fault the FTS write and interrupt the final commit. On reopen verify the old tree and matching old search results. Retry successfully and confirm a single visible generation. Bind a cursor to query, sort order and generation. A changed generation returns a refresh instruction.
- [ ] Define literal search for punctuation and short names, tag and extension filters, range semantics, stable ordering and a 100-row first page. Return icon categories without fetching shell metadata. No Tauri or hardware dependencies.
- [ ] Backfill normalized names and relative paths with SQLite FTS5 in owner migration 002. Test upgrading a published 001 catalogue without reading its source disk.
- [ ] Bind literal queries and escape operators.
- [ ] Provide short-term fallback, stable paged ordering, tree navigation, tags, saved searches and cache-only properties.
- [ ] Add a deterministic million-entry fixture generator and timed query set.
- [ ] Rerun `cargo test -p cs-library --test search`, `cargo test -p cs-library --test scan` and `cargo test -p cs-library --test ntfs_walk`. Require all three suites to pass. The NTFS suite exercises publication on temporary fixtures. Search itself must remain entirely offline. Run the million-entry benchmark against synthetic data and record warm p95 search latency and database size. The UI demonstration belongs to CS-15.
- [ ] Review the scoped diff and commit as `g3: search all catalogues without disk access`.

**Return the offline query model.** Supply the paged search API, filter state, tree data, detail projections, saved-search persistence and deterministic benchmark inputs. Record fixture seed, count, hardware and measured p95.

**Consumers** [CS-15](#cs-15) · [Assignment index](HANDOFF.md#task-index)

### CS-15

**Integrate the catalogue, leases and safe live selection**  ·  Library  ·  G3

**Requires** [CS-05](#cs-05), [CS-07](#cs-07), [CS-08](#cs-08), [CS-13](#cs-13), [CS-14](#cs-14)  ·  [Shared contract](CONTRACTS.md#library)

**Files**  `crates/library/src/resolve.rs`, `apps/desktop/src-tauri/src/{open,lease}.rs`, `apps/desktop/src/{Catalogue,FileDetails,WakeDialog}.svelte`, `apps/desktop/src/catalogue.test.ts`, `apps/desktop/src-tauri/tests/lease.rs`<br>
**Acceptance set**  `crates/library/tests/resolve.rs`, `apps/desktop/src-tauri/tests/lease.rs` and `apps/desktop/src/catalogue.test.ts`<br>
**Contract**  `EntryId and UserConsent → resolve_live(EntryId, UserConsent) -> Result<VerifiedEntry>`

- [ ] Specify `junction_changed_after_search` in the acceptance set. Cancel yields no wake. A replacement disk, changed file ID, substituted junction or missing file produces a visible stale result and no shell call.
- [ ] **Integration case.** Replace a directory with a junction between component checks. Substitute a same-name same-size object and cancel a wake prompt. Expect zero out-of-root opens and no arbitrary launch.
- [ ] Add failing case `missed_reverification_requires_rescan` in desktop `lease.rs` tests. Drop the success event and restart against the newer CS-05 snapshot. Even a matching filename and file ID must not permit live selection before a successful current scan. Exercise stale selection in `resolve.rs` and stale history, retained baseline provenance and new-volume verification labels in `catalogue.test.ts` using synthetic baseline data.
- [ ] Run `cargo test -p cs-library --test resolve`, `cargo test -p cs-desktop --test lease` and `npm test --workspace apps/desktop -- --run src/catalogue.test.ts` and confirm the missing behavior causes the expected failure.
- [ ] In `lease.rs`, wire the [production guard](CONTRACTS.md#lease-interface) to CS-07. Decode both CS-05 lease fixtures and pass the authenticated LeaseTarget unchanged to [CS-13’s production binding](CONTRACTS.md#root-binding). Use its handle-derived VolumeId and retained walker. No desktop traversal implementation.
- [ ] In the desktop lease suite, bind a temporary NTFS root with a matching test target. Substitute only the GUID as in the same-serial fixture and require VolumeMismatch before enumeration. Cover a reused letter, replaced directory and redirected ancestor. No owner path may appear in service requests. Verify lease loss, cancellation, a rejected Park while leased and no fake fallback.
- [ ] Bind the CS-14 query API to the tree, results and details views using bundled icons. Confirm zero device calls during offline browsing. Only explicit approved live actions may wake a disk.
- [ ] Bind consent to one entry and action. Resolve the saved identity after wake, open relative to a verified root and hold verified handles through the operation. Offer rescan if the target has changed.
- [ ] Keep live resolution in the owner process. Reject absolute components, parent traversal, redirected ancestors and substituted final files. Use the containing directory alone if file selection cannot be guaranteed.
- [ ] Route approval through the disk actor.
- [ ] Verify the resulting volume, path components, final object by handle and file identity against the selected entry.
- [ ] Show the containing folder with selection after validation. If the original item cannot be identified confidently, open only the verified containing folder after user review. Never use this fallback to bypass a required rescan.
- [ ] Never auto-execute archived content.
- [ ] Offer rescan on mismatch.
- [ ] Apply [catalogue reconciliation](CONTRACTS.md#volume-re-verification) on notification and full snapshot refresh. Do not trust cached selections on disconnect, failed reconciliation or incomplete refresh. Require fresh root approval and display verification against the new volume separately from the preserved baseline source. Keep earlier generations available as history only.
- [ ] Rerun `cargo test -p cs-library --test resolve`, `cargo test -p cs-desktop --test lease` and `npm test --workspace apps/desktop -- --run src/catalogue.test.ts`. Require all to pass.
- [ ] **Separate validation.** Demonstrate correct and mismatched root binding plus real service lease enforcement on approved lab hardware, then browse the published catalogue with that disk unavailable. Assert zero attempted device access and record end-to-end search latency.
- [ ] Review the scoped diff and commit as `g3: resolve an offline result safely`.

**Return the verified live selection.** Supply an opaque `VerifiedEntry` carrying validated handles and a typed stale result. Task 16 must consume the handle without relying on a cached absolute path.

**Consumers** [CS-16](#cs-16) · [Assignment index](HANDOFF.md#task-index)

## G4 · Verified archives

### CS-16

**Archive and retrieve ordinary files safely**  ·  Archive  ·  G4

**Requires** [CS-15](#cs-15)  ·  [Shared contract](CONTRACTS.md#copies)

**Files**  `crates/library/src/{copy,manifest,stage}.rs`, `apps/desktop/src/{Archive,Retrieve}.svelte`, `crates/library/migrations/003_jobs.sql`<br>
**Acceptance set**  `crates/library/tests/copy.rs`<br>
**Contract**  `VerifiedEntry or user-selected source → copy_verified(CopyPlan, JobLease) -> CopyReport`

- [ ] Specify `disk_full_before_publish` in the acceptance set. Run both directions with full destination, interrupted write, concurrent target creation, path redirection, metadata change and bad readback. Assert no source deletion, no overwrite and no false verified record.
- [ ] **Integration case.** Inject cancellation, disk full at the final byte, a conflicting file at rename, changed source, partial readback and crash after rename. Verify source and unrelated bytes are unchanged in both directions.
- [ ] Run `cargo test -p cs-library --test copy` and confirm the missing behavior causes the expected failure.
- [ ] Build preview and execution as distinct phases. Revalidate space, source identity, target ancestry and no-replace semantics at execution time. Acquire leases on both managed endpoints in sorted order.
- [ ] Use an owner-only manifest with a unique staging identity. Flush and independently re-read the destination. Journal readiness before atomic no-replace rename. Resolve interrupted publication by identity and digest.
- [ ] Preview conflicts, available space and skipped classes.
- [ ] Reject alternate streams, EFS, placeholders, nested targets, unsafe names and reparse points.
- [ ] Preserve empty directories and relative structure. Stage beside the target, hash the stable source, flush, reopen and compare the destination, then publish by no-replace rename.
- [ ] Save per-file journal phases and recover between rename and database commit.
- [ ] Preserve modification time when possible and disclose metadata limits. Record a provisional copy receipt with source and destination digests until Task 17 adds version history.
- [ ] Rerun `cargo test -p cs-library --test copy` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g4: archive and retrieve ordinary files safely`.

**Return the copy and retrieval engine.** Deliver per-item receipts, a resumable manifest, copy-in and copy-out screens and tests on disposable temporary directories. Do not treat an interrupted batch as all-or-nothing.

**Consumers** [CS-17](#cs-17) · [Assignment index](HANDOFF.md#task-index)

### CS-17

**Version baselines and verify files**  ·  Archive  ·  G4

**Requires** [CS-16](#cs-16)  ·  [Shared contract](CONTRACTS.md#copies)

**Files**  `crates/library/src/{baseline,verify,report}.rs`, `crates/library/migrations/004_versions.sql`, `apps/desktop/src/Integrity.svelte`<br>
**Acceptance set**  `crates/library/tests/integrity.rs`<br>
**Contract**  `CopyReport or verified selection → verify(EntryId, BaselineId) -> Verdict`

- [ ] Specify `mismatch_preserves_baseline` in the acceptance set. Flip a byte without changing size or modification time. Expect an unexpected mismatch and the old hash retained. Distinguish intentional change, read failure, missing file and unstable read. A failed DB write never marks verified.
- [ ] **Integration case.** Use empty, multi-chunk and equal-length modified fixture files. Inject database failure after publication, then import the same receipt twice. Assert only one new accepted version and an intact prior hash.
- [ ] Run `cargo test -p cs-library --test integrity` and confirm the missing behavior causes the expected failure.
- [ ] Create immutable version records for verified receipts. Resolve the mapping between entry identity and content version transactionally. Make receipt import idempotent and preserve earlier baselines.
- [ ] Stream hashing under a valid lease. Reject a changing source. Report content mismatch independently from metadata changes. Require confirmation and a fresh stable read before accepting a new version.
- [ ] Store full BLAKE3 digests, algorithm, size, times, file identity, provenance and version.
- [ ] Publish verified copy results with catalogue updates transactionally.
- [ ] Support explicit baseline creation, verification and separately confirmed rebaseline.
- [ ] Export a versioned JSON report.
- [ ] Re-read uncertain files before acceptance.
- [ ] Rerun `cargo test -p cs-library --test integrity` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g4: version baselines and verify files`.

**Return the verified version history.** Publish a query for latest accepted baselines, a verification report with provenance, and a user-visible confirmation path. Verification alone cannot silently accept changed bytes.

**Consumers** [CS-18](#cs-18), [CS-19](#cs-19) · [Assignment index](HANDOFF.md#task-index)

### CS-18

**Find duplicate content offline**  ·  Library  ·  G4

**Requires** [CS-17](#cs-17)  ·  [Shared contract](CONTRACTS.md#copies)

**Files**  `crates/library/src/duplicates.rs`, `apps/desktop/src/Duplicates.svelte`<br>
**Acceptance set**  `crates/library/tests/duplicates.rs`<br>
**Contract**  `Local version store → group_copies(Filter) -> Vec<CopyGroup>`

- [ ] Specify `same_size_is_insufficient` in the acceptance set. Equal-size different hashes never group. Identify hard links to one file separately. Old or unavailable observations carry an age and no disk wakes.
- [ ] **Integration case.** Include an alias, a stale entry, a distinct verified copy and a same-size mismatch. Assert one independent duplicate pair, zero host calls and no deletion command.
- [ ] Run `cargo test -p cs-library --test duplicates` and confirm the missing behavior causes the expected failure.
- [ ] Query only stored digests with matching algorithm and length. Collapse aliases of the same physical file identity. Keep separate paths and disks visible without claiming redundant protection from hard links.
- [ ] Show observation ages, unavailable copies and candidates with no verified hash. Rechecks use an explicit job request. The report itself needs no lease or mounted disk.
- [ ] Group by algorithm, digest and length with provenance, distinguish independent disks and report unverified candidates separately.
- [ ] Offer explicit recheck through the jobs queue.
- [ ] Omit deletion, replacement and repair operations.
- [ ] Rerun `cargo test -p cs-library --test duplicates` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g4: find duplicate content offline`.

**Return the duplicate report.** Deliver a read-only report, owner-facing view and fixture that Task 21 can use with every managed disk offline.

**Consumers** [CS-20](#cs-20) · [Assignment index](HANDOFF.md#task-index)

### CS-19

**Schedule and resume work**  ·  Jobs  ·  G4

**Requires** [CS-12](#cs-12), [CS-17](#cs-17)  ·  [Shared contract](CONTRACTS.md#timing)

**Files**  `crates/library/src/{jobs,schedule,checkpoint}.rs`, `crates/library/migrations/005_schedules.sql`, `crates/service/src/maintenance.rs`, `apps/desktop/src-tauri/src/jobs.rs`, `apps/desktop/src/{Jobs,Notifications}.svelte`<br>
**Acceptance set**  `crates/library/tests/jobs.rs`<br>
**Contract**  `JobSpec, owner session and Policy → plan_run(JobSpec, Context) -> RunDecision`

- [ ] Specify `missed_run_does_not_wake` in the acceptance set. Across restart, daylight-saving change, lost owner session, expired lease and two missed windows, coalesce to one deferred run. After an interrupted folder copy verify completed files and restart only incomplete items.
- [ ] **Integration case.** Test disconnection, owner logout, overnight holds, two jobs requesting disk pairs in opposite order and a bad SMART signal while queued. No deadlock, unexpected wake or duplicate publication is acceptable.
- [ ] Run `cargo test -p cs-library --test jobs` and confirm the missing behavior causes the expected failure.
- [ ] Add `crates/library/migrations/005_schedules.sql`. Separate recurring definitions, scheduled occurrences and run attempts. Give each occurrence an idempotency key and explicit per-job wake policy.
- [ ] Use a deterministic clock to cover DST gaps, repeated local times and missed runs. Resume at item boundaries, verify previous receipts and release all leases on failure. Schedule health checks through the service.
- [ ] Implement per-disk job exclusivity with deterministic ordering for two disks.
- [ ] Offer daily, weekly, monthly or manual maintenance with separate wake consent.
- [ ] Acquire renewable holds, expose progress and notifications, stop safely on session loss and checkpoint at file boundaries.
- [ ] Resume only after identity and source checks.
- [ ] Rerun `cargo test -p cs-library --test jobs` and require all cases to pass.
- [ ] **Separate validation.** Demonstrate the full archive, park, offline search, retrieve and compare workflow. Interrupt a batch, restart and verify originals, reports and hashes.
- [ ] Review the scoped diff and commit as `g4: schedule and resume work`.

**Return the restartable work queue.** Deliver the queue, actionable progress and notifications, plus a replayable end-to-end archive and restore demonstration with interruption and a failed checksum.

**Consumers** [CS-20](#cs-20) · [Assignment index](HANDOFF.md#task-index)

## G5 · Release candidate

### CS-20

**Protect and restore local records**  ·  Storage  ·  G5

**Requires** [CS-18](#cs-18), [CS-19](#cs-19)  ·  [Shared contract](CONTRACTS.md#copies)

**Files**  `crates/library/src/{backup,retention}.rs`, `crates/service/src/migrations.rs`, `apps/desktop/src/Privacy.svelte`, `docs/privacy.md`<br>
**Acceptance set**  `crates/library/tests/recovery.rs`<br>
**Contract**  `Owner store → export_snapshot(Destination) -> BackupReport and restore_snapshot(Backup) -> RestoreReport`

- [ ] Specify `bad_restore_preserves_current_data` in the acceptance set. Reject truncated, future-version and inconsistent exports without replacing the live store. Restored owner metadata grants no disk permissions. Purging one catalogue leaves other disks and archive files intact.
- [ ] **Integration case.** Run forward and rollback tests on every schema version. Corrupt the staging snapshot and interrupt the swap. Verify startup finds a valid prior store. Test purge scope with two disks and stale FTS records.
- [ ] Run `cargo test -p cs-library --test recovery` and confirm the missing behavior causes the expected failure.
- [ ] Back up from a consistent view while writes occur. Validate schema, foreign keys, integrity, origin and ownership in staging. Restore only with jobs quiesced and preserve the previous store until verification passes.
- [ ] Keep restored schedules disabled, mark unresolved manifests for review and require fresh identities before any live operation. Never import machine permissions from the owner export.
- [ ] Use SQLite consistent backup, schema version and integrity checks, owner-only access lists, explicit private-data warnings and pre-migration snapshots.
- [ ] Stage and validate restore before switching.
- [ ] Test rolling back each store.
- [ ] Implement retention and purge including search indexes and journals.
- [ ] Disclose separate backup copies.
- [ ] Rerun `cargo test -p cs-library --test recovery` and require all cases to pass.
- [ ] Review the scoped diff and commit as `g5: protect and restore local records`.

**Return the database recovery procedure.** Provide migration fixtures, retention tests, a private-data disclosure and a recovery runbook covering untrusted exports, remaining external backups and rollback.

**Consumers** [CS-21](#cs-21) · [Assignment index](HANDOFF.md#task-index)

### CS-21

**Finish accessible interaction and errors**  ·  Desktop  ·  G5

**Requires** [CS-10](#cs-10), [CS-20](#cs-20)  ·  [Shared contract](CONTRACTS.md#messages)

**Files**  `apps/desktop/src/{Status,Recovery,About}.svelte`, `apps/desktop/src/theme.css`, `qa/accessibility.md`<br>
**Acceptance set**  `apps/desktop/src/accessibility.test.ts`<br>
**Contract**  `Snapshot, JobStatus and HealthSample → describeStatus(view: ViewState): AccessibleStatus`

- [ ] Specify `unknown_is_not_sleeping` in the acceptance set. Exercise keyboard-only use, non-color error text, screen-reader names, offline warnings, 200% zoom, disconnected service, dark mode and focus restoration after canceled dialogs.
- [ ] **Integration case.** Measure cached tray latency and idle service CPU independently. Capture manual Narrator, keyboard, dark and high-contrast checks at 100%, 150% and 200% scaling. Record what automation cannot demonstrate.
- [ ] Run `npm test --workspace apps/desktop -- --run src/accessibility.test.ts` and confirm the missing behavior causes the expected failure.
- [ ] Exercise every major state with shared fixtures. Ensure a disabled control has a visible reason. Add keyboard routing, focus return, non-color status descriptions, error guidance and privacy-safe diagnostics.
- [ ] Verify pending work on Quit, closing the management window, tray navigation and reconnect behavior. Include license and recovery access without contacting the service.
- [ ] Apply shared status text, actionable failure explanations, focus order, themes and high-contrast styles to all surfaces.
- [ ] Include About, licenses, privacy, logs with path redaction and recovery support.
- [ ] Add a visible pending-work decision before Quit.
- [ ] Rerun `npm test --workspace apps/desktop -- --run src/accessibility.test.ts` and require all cases to pass.
- [ ] **Separate validation.** Manually test Narrator, high DPI and tray navigation. Record tray latency and idle footprint with the management window closed.
- [ ] Review the scoped diff and commit as `g5: finish accessible interaction and errors`.

**Return accessibility evidence.** Hand off the manual test matrix and automated UI results. Missing manual evidence leaves the accessibility gate open.

**Consumers** [CS-22](#cs-22) · [Assignment index](HANDOFF.md#task-index)

### CS-22

**Package, upgrade and remove safely**  ·  Packaging  ·  G5

**Requires** [CS-21](#cs-21)  ·  [Shared contract](CONTRACTS.md#evidence)

**Files**  `packaging/{build.ps1,installer.wxs,components.json}`, `qa/installer.ps1`, `docs/{release,uninstall}.md`<br>
**Acceptance set**  `qa/installer.ps1`<br>
**Contract**  `Signed desktop, service, recovery tool and verified component manifest → installer and source bundle`

- [ ] Specify `missing_source_blocks_release` in the acceptance set. Fail on missing matching sources, notices, invalid hash, writable executable location, unsigned production artifact or incompatible service protocol. Simulate failed migration and interrupted uninstall.
- [ ] **Integration case.** Prove the offline installation path with networking disabled. Inspect installed component hashes, service identity, protected paths and standard-user operation. Test uninstall without silent wake or loss of access.
- [ ] Run `pwsh -NoProfile -File qa/installer.ps1 -Mode Validate` and confirm the missing behavior causes the expected failure.
- [ ] Build manifests from trusted inputs. Fail validation on altered hashes, absent corresponding source, missing notices, insecure ACLs, mismatched versions or a missing production signature.
- [ ] Keep validate mode read-only. Test upgrade and rollback on isolated Windows VMs with active jobs, a missing disk and interrupted migration. Preserve owner data and provide independent recovery before uninstall.
- [ ] Prepare the per-machine offline installer with the WebView2 prerequisite where permitted. Sign and verify all production binaries, including the CS-05 approval helper and CS-06 recovery utility. Verify the cross-credential UAC flow and protected install path in a clean VM.
- [ ] Register the service, restrict binaries and pipe permissions, separate user login startup, quiesce jobs during updates and roll back failures.
- [ ] Follow the source checklist below.
- [ ] Test [persistent flag recovery](CONTRACTS.md#persistence-and-ownership) and catalogue export before uninstall, including an offline disk predating enrollment, a missing disk, explicit leave-offline, failed activation and restart after restored access.
- [ ] Rerun `pwsh -NoProfile -File qa/installer.ps1 -Mode Validate` and require all cases to pass.
- [ ] **Separate validation.** On clean Windows VMs test standard-user runtime, install offline, repair, upgrade, rollback and uninstall with online, offline and missing fixtures. Confirm no task, service or orphan elevated executable remains.
- [ ] Review the scoped diff and commit as `g5: package, upgrade and remove safely`.

**Return the offline distribution checklist.** Produce a candidate manifest, source and license checklist, VM results and signed-artifact requirements. No unapproved signing, publication or installation on the developer PC.

**Consumers** [CS-23](#cs-23) · [Assignment index](HANDOFF.md#task-index)

### CS-23

**Qualify the supported hardware and prepare a release recommendation**  ·  Release  ·  G5

**Requires** [CS-22](#cs-22)  ·  [Shared contract](CONTRACTS.md#evidence)

**Files**  `qa/{acceptance.ps1,hardware-matrix.md,release-checklist.md}`, `docs/{support,limitations}.md`<br>
**Acceptance set**  `qa/acceptance.ps1`<br>
**Contract**  `Gate records and sanitized lab metrics → compatibility table and release recommendation`

- [ ] Specify `incomplete_evidence_blocks_release` in the acceptance set. A missing lab record, unexpected wake, unresolved security issue or failed rollback must fail the release check. Exclude an unqualified controller from advertised support.
- [ ] **Integration case.** Feed the validator synthetic records for 20 cycles and a separate 24-hour soak. Remove one cycle, inject an unexplained wake and omit one gate in separate negative cases. Require a hold decision each time.
- [ ] Run `pwsh -NoProfile -File qa/acceptance.ps1 -Mode Validate` and confirm the missing behavior causes the expected failure.
- [ ] Collect evidence against one exact candidate. Reject mismatched builds, incomplete tester records or missing independent hardware observations. Separate supported controller combinations from untested configurations.
- [ ] Validate the evidence reader with missing, malformed, contradictory and stale fixtures. Run the full software suite separately from supervised physical tests. A passing validator test cannot stand in for a passing release decision.
- [ ] Collect each gate record, verify signatures and checksums, prepare the tested hardware list and known limitations with recovery steps, release notes, source and binary artifacts.
- [ ] Conduct a final review of authorization, unsafe Rust blocks and all write paths before a release decision.
- [ ] Publication needs separate authorization.
- [ ] Rerun `pwsh -NoProfile -File qa/acceptance.ps1 -Mode Validate` and require all cases to pass.
- [ ] **Separate validation.** Run the 24-hour soak, 20 physical cycles, contention and failure matrix, performance targets and an independent restore drill. Record outcomes before considering a separately approved personal-drive pilot.
- [ ] Reject a release until every G0–G5 gate passes for the complete scope. No limited preview or early public release.
- [ ] Review the scoped diff and commit as `g5: qualify hardware and record the release decision`.

**Return the release recommendation.** Deliver an explicit ship or hold recommendation with supported configurations, blockers, rollback evidence and remaining risks. Publication and any personal-drive pilot remain separate user decisions.

**Consumers** Release decision only · [Assignment index](HANDOFF.md#task-index)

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
