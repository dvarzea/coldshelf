# ColdShelf  |  Product and development roadmap

**Windows 11 x64  ·  Design review  ·  18 December 2026**
[Engineering plan and test checklist](DEVELOPMENT_PLAN.md)  ·  [Decisions](#decisions-for-review)  ·  [Release gates](#release-gates)  ·  [Recovery](#recovery)

**Find an archived file while the disk sleeps, wake the right disk when you need the file, and let it go back to sleep safely.** ColdShelf manages selected physical hard drives, preserves a searchable local catalogue and checks whether archived content still matches the user's recorded copy.

The first end-to-end demonstration uses one folder. On a spare drive, store a folder, wait for safe parking, search offline, retrieve one file and compare its content. A failed transfer, a missing disk or a busy application must leave an understandable path back to the data.

**Release policy.** ColdShelf ships once the full planned product passes G0 through G5. An internal demonstration does not authorize a preview, limited v1 or partial release. Parallel development changes the order of work only. Verified copies, integrity, health history, tags, saved searches, duplicates, schedules, local backup and restore, accessibility and recovery all remain in scope.

## Decisions for review

| Settled in discussion | Proposed for the first supported release |
|---|---|
| A tray switch per chosen disk and a full management window | One Windows owner per PC, multiple independently managed internal SATA HDDs |
| Park after inactivity and disappear from Explorer | 30 minutes per disk by default, configurable from 5 to 240 minutes or disabled |
| Complete cold storage management with offline browsing and integrity checks | Include verified copy-in and retrieval for ordinary files, plus read-only duplicate reports |
| Bundle smartctl with the installer | An unmodified executable for SMART data and diagnostics. Native Windows disk control remains independent |
| Plan before development | Rust service and desktop core, Tauri 2, Svelte, TypeScript, SQLite FTS5 and BLAKE3. Use Apache-2.0 for ColdShelf and review third-party terms before distribution |

**Reference configuration.** Consider a 1 TB internal SATA HDD with one NTFS data volume (F:) and three hidden partitions. Check all dependencies, including active recovery, mount points, encryption and paging. The previous drive letter and disk number are hints only. Setup does not enroll it automatically.

**Physical limit.** Offlining blocks normal filesystem access. ATA standby requests motor spin-down. Firmware, startup, a controller or another hardware utility can still wake the disk. ColdShelf cannot guarantee zero spin time or physical isolation. Keep an independent backup of important files.

## A day with ColdShelf

1. **Enroll.** Open Add disk and explicitly scan for candidates. Warn that discovery can wake hardware. Show model, capacity, serial suffix, volumes, mount paths and exclusions. Select a disk, name it Archive, confirm the whole-disk effect and set the timeout. Enrollment alone never parks or indexes it.
2. **Archive.** Select a folder and destination. Review space, conflicts, skipped items and the exact disk that would wake. Confirm once. Copy, flush and read back the destination. Keep the originals. Save a report and a hash baseline for verified files.
3. **Walk away.** The countdown starts after work finishes. A busy disk stays online. Once safe, F: disappears. The tray records Windows access and the latest verified motor observation separately.
4. **Find.** Search across all catalogues. Filter by disk, folder, extension, size or date. See the last successful scan and coverage warnings. Looking up a filename, expanding a folder or opening Properties reads only local data.
5. **Retrieve.** Select Wake and show in Explorer or Copy out. Confirm any wake, verify the disk and file identity again, and handle a changed or missing file explicitly. Leave existing destination files untouched.
6. **Check.** Review health history and integrity results. A SMART pass and a matching file checksum answer different questions. Offer a report of suspect files and locations of other known copies. Never perform silent repairs.

## What appears on screen

| Surface | Required behavior |
|---|---|
| Tray shelf | Compact list with name, letter when available, access switch, motor observation, idle countdown or blocker, Keep awake and Open ColdShelf. Show transitions immediately and suppress repeat clicks. |
| Dashboard | Disk cards, free space with observation time, recent warnings, next job, catalogue age and files awaiting verification. Preserve offline cards across restarts. |
| Disks | Add, rename, pause automatic parking, change timer, configure startup behavior, review dependencies, remove from management. Resolve conflicts without stealing letters. |
| Catalogue | Tree, search, filters, paged results, tags, saved searches, copy path, rescan, archive and retrieve. A cached path is text until the user chooses a live action. |
| Health | SMART result, temperature history, hours, starts, load cycles, reallocated/pending/uncorrectable sectors and test results when supported. Show unknowns and raw details. No invented health percentage. |
| Integrity | Create baseline, verify selection, compare history, inspect duplicates by content, export a report, explicitly accept a new version. |
| Jobs and activity | Queue, progress, pause/resume at safe boundaries, cancel, retry and reasons for deferral. Timeline of wakes, parking attempts, busy events, SMART checks and failures. |
| Settings and recovery | Login behavior, notifications, storage usage, private data export/purge, local backup/restore, bundled notices and independent recovery instructions. |

**Interaction rules.** Left-click opens the tray panel immediately. Within a double-click sequence, ignore repeated clicks and keep the panel open. Open the dashboard through the panel’s Open ColdShelf action or the tray context menu. Keyboard activation opens the same panel. Closing the window returns to the tray. Quit stops the user interface after resolving active file jobs. The service continues enforcing approved disk timers. A separate Pause automation action suspends those timers. Use a single state feed, keyboard-accessible controls, visible focus, screen-reader names, text beside colors, system light/dark mode and a layout tested at 100–200% scaling.

### What the switch means

| Windows access | Motor evidence | What the person sees |
|---|---|---|
| Online | Active or unknown | On · Available, with countdown, hold or busy reason |
| Online | Standby reported by hardware | On · Available on access. Windows may wake the drive on the next read |
| Transition | Pending | Parking or Activating, switch disabled |
| Offline | Standby confirmed | Off · Standby confirmed at the observation time |
| Offline | Unknown or still active | Off · Offline, sleep unconfirmed or Still spinning. Offer retry and bring online |
| Absent, duplicated identity, protected or service disconnected | Unknown | Disabled with a specific reason and a safe next action |

A last observation is historical. Never label an unobserved disk as sleeping or turn missing observations into precise energy savings.

### Policy defaults

- **Idle.** Sample Windows activity counters every 5 seconds for online managed disks only. Reads, writes, queue activity and completed jobs reset the timer. Missing or reset counters, resume from system sleep and service restart start a fresh observation period. An open handle can still block parking. After a busy lock failure, retry at most twice, after 60 and then 300 seconds. A third failure leaves the disk online with a visible blocker. Resume on explicit Retry or a new activity and idle cycle. See [contention rules](CONTRACTS.md#contention).
- **Holds.** Offer 1 hour, 4 hours, until 08:00 on the next local calendar date (a Monday 02:00 selection ends Tuesday 08:00) or until released. The timer starts anew after release. Explicit Off asks to end a manual hold. Ongoing transfers or tests remain protected.
- **Startup.** Persist the Windows offline flag across reboot on supported disks. Clear it persistently on successful activation. Windows access can remain hidden while firmware spins the drive up. Treat motor status as unknown after reboot. Show the persistence and recovery consequences before enrollment. Never bring a disk online just to restore a preference. Start normal idle timing for eligible online disks. Offer a separate opt-in Park after startup setting, subject to the same full safety checks and a 2-minute quiet period. Never change the global Windows power plan. An existing AC timeout of 20 minutes may put the motor to sleep before the app hides F:.
- **Health.** Collect a snapshot after activation and at most every 15 minutes during observed use if supported. Skip near-idle drives. Suspend periodic checks if monitoring keeps a drive awake. No background smartd daemon. Display last observation time, drive-specific warnings and any user-configured temperature limit.
- **Maintenance.** Offer manual or recurring catalogue, verification and SMART short/extended jobs. Schedules are opt-in. Default to the next user activation, coalesce missed runs, and require separate per-job permission to wake a drive. No simultaneous intensive jobs on one disk. No surprise wake after a missed schedule.
- **Privacy.** Local operation without telemetry. Catalogue filenames may expose sensitive information while a drive sleeps. Make indexing optional, support folder exclusions, restrict local files to the owner, omit paths from routine logs and warn before exporting. A local catalogue is readable by someone with sufficient access to the PC.

## Architecture and safety

| Boundary | Owns | Must never do |
|---|---|---|
| Tauri + Svelte, standard user | Views, prompts, accessibility, input validation and notifications | Accept remote UI content or expose an unrestricted shell |
| Rust desktop worker, standard user | Catalogue, file reads and copies, hashes, tags, saved searches and user jobs | Bypass the signed-in user's filesystem permissions |
| Rust Windows service, restricted to required privileges | Enrolled disk identity, policy, activity, power, trusted smartctl, per-disk operation queue and recovery journal | Accept arbitrary file paths, executable names, shell strings or raw disk numbers from the UI |
| SQLite on the system drive | Separate machine policy and owner catalogue databases, versioned migrations and consistent backups | Require any managed volume to start, search or recover |
| Unmodified smartctl | Structured reports and explicit supported self-tests, invoked on demand by the service | Run continuously, select its target from untrusted input or control enrollment |

Use a local named pipe with an explicit access list, owner identity verification, versioned bounded messages and request IDs. Require a [UAC-elevated approval helper and service-side verification](CONTRACTS.md#administrator-approval) to enroll hardware or change the authorized owner. Keep routine actions in the standard-user app. Use per-disk serialized operations and a distinct short-lived lock for each user job. A disconnected UI must not strand a disk in the middle of an operation.

### When Windows is busy

Keep the disk online while a file is open or an exclusive lock fails. Show the next retry time and one notification when automatic retries stop. Suggest closing open files and Explorer windows. Explain at enrollment that optional per-folder indexing exclusions may reduce background activity and also reduce Windows Search coverage. Never change indexing, disable antivirus or terminate processes automatically. For a known open file, offer best-effort app identification. Show “Windows could not identify the blocker” when the evidence is insufficient.

### Safe parking and activation

1. Re-resolve the physical device from persistent hardware identity and validated layout. Refuse duplicates, replacement devices, uncertain mappings, active system dependencies or topology changes. Only allow one conventional NTFS data volume per supported disk in v1. Permit verified inactive hidden partitions only after a dependency check. Reject unsupported cases with a reason.
2. Check holds, user jobs, tests, recent I/O and outstanding writes. Flush and obtain a Windows exclusive volume lock. Retain protection through the offline transition. If Windows cannot do this safely on the target stack, disable parking on that stack. Never force a dismount or bypass a lock failure.
3. Journal intent, transition offline, confirm volume access has disappeared, request standby, then use a bounded, validated power check. Skip checks that wake the drive. Persist the outcome on the system drive. An offline disk with unconfirmed standby remains recoverable.
4. For On, verify identity before mutation, check letter conflicts, bring the selected disk online, then validate the volume and mount path. Offer Explorer only after success. Never assign a conflicting drive letter or open a replacement volume. On timeout, reconcile before retrying.

**First engineering risk.** Prove the lock-to-offline transition, power command and non-waking confirmation on a disposable SATA HDD before relying on them. Virtual disks can test Windows state changes but cannot demonstrate mechanical standby. The service must not use a less safe fallback to pass this gate.

### File and catalogue guarantees

- Store paths relative to the enrolled volume with a lossless Windows representation. Keep display text and the search index separate from filesystem identity. Never follow junctions out of the selected root. Avoid live icons, thumbnails, shell metadata and file existence checks during offline browsing.
- Publish scans by generation. Keep the prior complete generation on interruption. Flag inaccessible subtrees as incomplete and preserve prior entries there as stale. Never interpret a missing disk as an empty disk. Update verified copies immediately and refresh other files through explicit or scheduled scans.
- Stage each ordinary file under a unique temporary name on the destination volume. Refuse ambiguous paths and special files whose contents or metadata cannot be preserved under the declared policy. Never overwrite, delete originals, silently skip errors or claim system-image backup capability. Publish a verified file with a no-replace rename. Report partial batches per file.
- Store versioned BLAKE3 baselines independently of directory scans. Distinguish matching, changed, unexpected mismatch, missing, unreadable, unstable during read and never baselined. Preserve old hashes after mismatches. Recheck before accepting new user-approved versions. Duplicate reports offer no deletion action.
- File work runs under the owner's session. Paused jobs checkpoint and wait for that owner to sign in again. Health and disk policy can continue without an open window. No automatic wake for a queued file job when its owner is unavailable.

## Release gates

Each gate ends in a demonstration and a written pass/fail record. The numbering maps to the [engineering checklist](DEVELOPMENT_PLAN.md). The gates define acceptance criteria. CS-13 and the CS-14 search engine can run beside the Windows work once CS-01 is integrated. CS-15 joins the branches and verifies both the active lease and the actual volume and directory identity before live scanning. See [root binding](CONTRACTS.md#root-binding) and [catalogue publication](CONTRACTS.md#catalogue-publication).

| Gate | Engineering tasks | Demonstration |
|---|---|---|
| G0 · Feasibility | 01–04 | Simulator and lab rig prove identity rules, persistent offline/online recovery, stock Windows contention behavior and hardware standby limits |
| G1 · Safe controller | 05–10 | Enroll a spare HDD, control it from the tray, exercise idle/hold behavior, recover after a crash |
| G2 · Health | 11–12 | Bundled tool, live and cached SMART readings, self-tests and no polling of parked hardware |
| G3 · Offline library | 13–15 | Index, unplug the test disk and browse/search one million synthetic entries without device access |
| G4 · Verified archives | 16–19 | Store and retrieve a folder, detect altered content, handle interruptions, review duplicates and schedule checks |
| G5 · Release candidate | 20–23 | Safe migration, recovery, accessible UI, license-complete installer, hardware soak and rollback |

**Estimate checkpoint after G0.** Retire the preliminary 12–20 developer-week range. It lacked measurements for service authorization, journal recovery, controller behavior, UI integration and release qualification. Before forecasting, use actual simulator and lab effort, measured contention and rework, and a fresh breakdown of the remaining briefs. Estimate implementation, tests, integration, review and hardware time separately. Record staffing, dependencies, blocked time and confidence ranges for both effort and elapsed time. If G0 is incomplete, report the missing evidence and leave the delivery date open.

### Acceptance thresholds

- Zero wrong-disk mutations, forced dismounts, silent overwrites, lost confirmed files or background wakes attributable to ColdShelf during the supported hardware test suite.
- Pass the [stock Windows contention matrix](CONTRACTS.md#contention) and recovery across restart first. Run a 24-hour parked soak plus 20 controlled park/activate cycles on expendable test hardware. Record controller, driver, tool version, activity trace and independent power observations. Separate firmware and third-party wakes from app actions.
- Proposed performance targets on a documented Windows 11 PC with 16 GB RAM and an NVMe system drive: cached tray response within 300 ms, first 100 warm search results within 500 ms at p95 across 100 representative queries on one million entries, background service below 1% average CPU over 15 idle minutes. Measure separately from webview memory and active jobs.
- Release only after successful install, upgrade, rollback and uninstall on clean and previously installed Windows systems. Every supported workflow must work offline after installation. No unresolved data-loss, access-control or wrong-disk defects.

## What to settle before release

| Decision | Recommended approach | When it matters |
|---|---|---|
| No spare test disk available | Continue simulation, catalogue and UI development with real parking disabled | Before G0 physical testing |
| Controller cannot report standby reliably | Offer explicit Offline only mode with a warning. Reserve confirmed sleep claims for verified devices | G0 support decision |
| Archive metadata fidelity | Limit v1 to ordinary file contents, relative names, empty directories and modification times where supported. Report excluded special files before copying. No promise of ACL or full filesystem restoration | Before G4 |
| Third-party licensing | Keep smartctl separate and verify the licenses of all shipped dependencies | Before external distribution |
| Update mechanism | Start with signed manual installer upgrades and rollback. Defer background updates | G5 packaging |

## Recovery

- **Changed volume.** Use [Re-verify volume](recovery.md#changed-volume) only for a recognized change, then rescan before live selection. If the NTFS serial changed, files may be gone. Verify the new volume before further archiving. An offline blocked disk must first be brought online by the user in Disk Management, never by ColdShelf. Ambiguous devices and suspected clones require [supervised recovery](recovery.md#supervised-recovery) or separate enrollment.
- **App unavailable.** Build the independent recovery command in CS-06 and require release signing in CS-22. Provide it with a read-only list and an administrator-confirmed bring-online action. Include a printed fallback using Windows Disk Management, identifying the physical drive by model, size and layout. Never initialize or format a disk to recover access.
- **Unexpected restart.** Reconcile pending operations against observed state. Do not replay a queued power command blindly. Preserve partial copies and previous catalogue generations. Present interrupted work for review.
- **Remove a disk.** Stop new jobs, resolve running jobs and offer to clear ColdShelf’s persistent offline flag with confirmation. Verify restored access or record the user’s explicit decision to leave it offline, then choose whether to retain or purge local metadata. Do not change archived content. Missing drives can be forgotten with recovery instructions retained.
- **Uninstall.** Show all managed states. Default to restoring access for confirmed present disks with user approval, disclose missing or blocked drives, and offer to export the private catalogue first. If access cannot be restored, pause normal uninstall and offer retry or explicit acknowledgement with a durable recovery guide. Never bring a disk online solely because it is offline. Verify ColdShelf ownership and target identity first.
- **Suspected failure.** Pause intensive reads when the drive reports failure or repeated I/O errors. Recommend securing another copy first. A self-test, checksum or offline switch cannot recover lost data.

## Boundaries for version 1

Start with Windows 11 x64, locally attached SATA HDDs, a single basic NTFS data volume per disk and explicit capability checks. Exclude active boot, paging, dump, recovery and system devices, Storage Spaces, RAID, spanned or dynamic disks, encrypted volumes, unsupported bridges and ambiguous mappings. Defer USB enclosures, NAS, Linux/macOS, multi-user catalogues, unattended repair, destructive deduplication, cloud sync and wake-on-file-access virtualization.

The first installer should support one offline installation path with smartctl included. Record source provenance, ship notices, provide matching complete source alongside each binary download and review the exact installer and any commercial terms before publication. ColdShelf uses [Apache-2.0](../LICENSE). Third-party software retains its own terms. [Engineering references and license checklist](DEVELOPMENT_PLAN.md#references-and-release-evidence)
