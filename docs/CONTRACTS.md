# ColdShelf shared contracts

[Agent handoff](HANDOFF.md) · [Task briefs](DEVELOPMENT_PLAN.md) · [Product requirements](ROADMAP.md)

These are proposed implementation contracts for the first build. They resolve choices left open in the product spec. Review and version changes with the affected consumers. Signatures in the plan show intent. Rust implementations may use borrowing, async and typed errors without changing these observable guarantees.

## Identity

**Owners** 01 for the pure model, 02 for Windows evidence and 05 for persisted enrollment.

| Value | Meaning | Invalid use |
|---|---|---|
| DiskId | Random UUID allocated at enrollment, associated with a protected fingerprint | Treating a disk number, letter or serial alone as authorization |
| CandidateId | Opaque, expiring reference to one discovery result | Reusing it after rescan, topology change or owner change |
| Fingerprint | Unique hardware ID, model, serial, capacity, bus, partition layout, data volume identity | Trusting absent, duplicated or contradictory values |
| EntryId | Owner-local UUID for one catalogue entry | Reusing it for a replacement at the same path |
| Object identity | Volume identity and file ID observed on an open handle, with generation and metadata checks | Treating two hard links as two independent copies |
| JobId, RequestId, LeaseId | Independent opaque UUIDs for durable job, command attempt and transient reservation | Replaying an expired lease or using a job ID to grant access |

The core owns value types, fake time and device abstractions. Windows code alone owns raw device handles. The protocol imports core types and defines serializable projections. The service imports the protocol and Windows adapter. The library imports core types and receives lease and wake capabilities through a narrow owner-side interface. The desktop client provides that interface. No service dependency on the owner library and no direct UI dependency on Windows disk APIs.

**Eligibility** returns Eligible, Excluded(reason) or Uncertain(reason). Only Eligible allows enrollment. A matched disk with unavailable offline volume metadata needs a previously verified mapping, consistent hardware evidence and the same trusted device binding. If that cannot be established, require supervised recovery. Do not mount an unknown disk to find out what it is.

**Fixture vocabulary.** Use A and B as synthetic labels. A starts online with a verified single NTFS data volume. B starts offline with unknown motor state. Add variants busy-A, protected-A, missing-A, replacement-at-A, ambiguous-A, offline-unsupported and interrupted-copy. Test-only factories supply deterministic UUIDs, fake time, independent state and ordered events. A host-adapter call from a fixture is a test failure even when Windows denies it.

## Messages

**Owner** 05 publishes `qa/fixtures/protocol/`. Tasks 06, 08 and 10 consume identical bytes. Add round-trip tests on both sides. The trusted owner desktop talks to the service over a local named pipe. Do not expose a generic pipe or shell bridge to webview JavaScript.

- Frame UTF-8 JSON with a four-byte little-endian payload length. Enforce 1–65,536 bytes before allocating. Accumulate partial reads, reject trailing data inside a frame, unsupported versions, unknown actions, duplicate keys and unexpected mutation fields. Page long lists.
- Use protocol version 1, camelCase fields, UUID strings, UTC RFC 3339 observation times and decimal strings for unsigned 64-bit counters, revisions and byte counts. Never compare decimal strings lexicographically.
- Obtain caller identity from the authenticated connection. The owner SID never comes from a request. Validate the server endpoint before sending control requests. Separate admin-only approval from owner requests. Require a protected local pipe ACL, reject remote endpoints and drop unexpected clients.
- Read operations include ListSnapshots, ReadActivity and ReadHealth. They return cached state. Discover requires explicit user intent and may touch hardware. ConfirmEnrollment requires fresh approval. Configure, Remove, Activate, Park, Hold, ReleaseHold, AcquireLease, RenewLease, ReleaseLease and StartSelfTest use action-specific payloads. Validate scope, identity and state at execution.
- Per-disk mutations carry requestId, diskId and expectedRevision. For enrollment use the single-use candidate approval instead. Global policy changes use their own settings revision. Never accept arbitrary device paths, raw arguments, executable names or owner file paths over this boundary.
- Scope deduplication to the authenticated owner and request ID. Same request with identical normalized payload returns its prior result or pending state. Reuse with changed payload returns RequestConflict. Persist command results and disk revisions across restarts. A stale revision must not mutate hardware even after deduplication history expires.
- On reconnect, fetch a full authoritative snapshot list before accepting clicks. Apply events only for the current service session and newer revisions. Refresh after gaps. A sample timestamp or display countdown alone must not invalidate an otherwise current user command.

**Example command and observed result** using synthetic values. The user asked for Off. Windows completed the transition, but the motor could not be verified.

```json
{
  "v": 1,
  "requestId": "00000000-0000-4000-8000-000000000101",
  "diskId": "00000000-0000-4000-8000-000000000001",
  "expectedRevision": "17",
  "action": "Park",
  "payload": { "releaseManualHold": false }
}
```

```json
{
  "v": 1,
  "requestId": "00000000-0000-4000-8000-000000000101",
  "outcome": "Partial",
  "reason": "StandbyUnconfirmed",
  "snapshot": {
    "diskId": "00000000-0000-4000-8000-000000000001",
    "revision": "19",
    "access": "Offline",
    "motor": "Unknown",
    "observedAt": "2026-01-01T10:30:04Z",
    "motorObservedAt": null,
    "operation": null,
    "blocker": null,
    "deadline": null,
    "health": null
  }
}
```

| Reason | UI response | Retry policy |
|---|---|---|
| Unauthorized, RequestConflict, InvalidMessage | Reject and show owner or compatibility guidance | No retry |
| StaleRevision, SessionChanged | Refresh authoritative state | Require fresh user intent |
| IdentityChanged, Protected, Ambiguous | Block controls and explain why | Explicit review only |
| Busy, Leased, TestRunning | Leave online and identify blocker | Automatic timer may reevaluate after eligibility returns |
| LetterConflict, MountMismatch | Show observed access and recovery path | No reassignment or Explorer launch |
| OutcomeUnknown, JournalUnavailable | Freeze new mutations until reconciled | Inspect state without replay |
| StandbyUnconfirmed, StillActive | Show offline and independent motor status | User may choose retry or On |
| Unavailable, Unsupported | Disable affected capability only | No background retry while parked |

## Power

**Owners** 03 and 04 for device primitives, 06 for serialization and recovery. Windows access is Online, Offline, Missing, Blocked or Unknown. Motor evidence is Active, Standby or Unknown, with its own observation time. Transitions are operations, never new motor observations.

| Phase | Necessary evidence | Failure behavior |
|---|---|---|
| Admit | Authorized owner, fresh revision, verified identity, no contending job, policy permits operation | Return denial before mutation |
| Prepare | Durable intent on system disk and last observed state | Journal unavailable blocks mutation |
| Guard | Flush, exclusive locks, retained handles, revalidated topology and roles | Release acquired guards, report busy or blocked |
| Offline | Persist phase before issuing change, preserve unrelated attributes, confirm offline while protected | If uncertain, reconcile without replaying the call |
| Standby | Confirmed offline proof tied to the same device, operation and topology, qualified controller | Keep access offline, show motor unknown if unobserved |
| Observe | Bounded non-waking check only on a validated stack | Mark uncertainty, never periodically poll |
| Activate | Identity evidence, unique mount destination, online confirmation and verified mount | Never open a substitute path or claim a missing letter |
| Finish | Persist reconciled state, new revision and event before final reply | Recover from journal plus fresh safe observations |

The offline proof is an in-process capability, consumed once. It cannot be constructed from JSON, disk number, prior journal or a stale snapshot. A device removal invalidates it. If the stack requires dropping a lock before the protected change, do not claim support. Lab evidence must describe the actual behavior.

**Crash matrix.** Inject failure before intent, after intent, during locking, after the offline call but before confirmation, after standby, after online but before mount validation and after durable result but before reply. After restart reconcile only. Recovery must not repeat a device command, mount an ambiguous device, erase a previous warning or lose the independent recovery route.

## Timing

**Owners** 07 for idle and leases, 19 for job runs. Use monotonic time for live deadlines. Store wall-clock schedules with a time zone and the intended local occurrence. Test against a fake clock.

1. Reject uncertainty, active jobs, unexpired holds and unknown counters. When activity resumes or a hold ends, start a fresh quiet period. Sample every 5 seconds on online managed disks only. Do not open a parked device to calculate its timer.
2. Default to 30 quiet minutes. Allow disabled or integer 5–240 minutes. Default startup uses a full window. Explicit startup parking requires at least 2 quiet minutes. A system resume discards accumulated idle time. No changes to Windows global idle policy.
3. At a manual Off request require confirmation before releasing a manual hold. Never override active work. A busy automatic attempt waits at least 60 seconds before reevaluation. Any actual I/O restarts the full idle period.
4. Serialize acquisitions with transitions. Reserve managed endpoints in ascending DiskId order. Release all on partial failure. Proposed lease lifetime is 60 seconds with renewal every 20 seconds. Loss of lease stops new work, checkpoints safely and requires fresh observations. A timeout alone never establishes safety.
5. On recovery coalesce missed occurrences per schedule. Use one effective occurrence for a repeated local time and the next valid time for a DST gap. Missed windows never wake a drive automatically. File jobs require an available owner session. An explicit grant applies only to its job and named disks.
6. Holds support 1 hour, 4 hours, tomorrow at 08:00 local time or until released. Reconcile persisted holds conservatively after wall-clock changes. A paused or crashed job cannot silently grant wake consent to its successor.

## Health

**Owners** 11 and 12. A request names an internal action and an enrolled DiskId. The service resolves the target. No UI-controlled executable path, environment, argument list or device number. Treat unknown hardware identity as a denial.

- Only inspect a drive during observed use. Never run discovery for dashboard refresh. Skip a sample near idle, when Windows may already have stopped the motor or when trustworthy standby detection is unavailable. Use the pinned tool's documented no-wake behavior on qualified hardware.
- Store reported status, measurement time, per-field availability, temperature units, power-on hours, starts, load cycles, reallocated, pending and uncorrectable sectors, current test state, diagnostic flags and last attempt. Interpret exit bits separately from JSON. A warning with usable data must remain visible.
- Keep previous values dated when a check fails. A missing value stays unknown. No percentage health score. Self-test start, observation and completion are distinct operations. A failed or uncertain active test cannot be overridden by a timer.
- Package only the approved unmodified executable and reviewed assets. Keep proof of matching source, notices and provenance in the release inventory. Core control and the catalogue must work without the executable.

## Library

**Owners** 13–15. Separate system policy from owner data. Both stores must remain available when all enrolled disks are offline. Use a single writer per store and transactional schema changes. The owner process handles file access with ordinary user permissions.

| Migration owner | Tables and keys to provide |
|---|---|
| 05 with 06 | Machine 001. Owner, enrollment by DiskId, policy revision, request uniqueness by owner and RequestId, pending operation phase, event sequence and active reservation records |
| 12 | Machine 002. Health samples by disk and observation, tests by disk and test ID, retained warning state |
| 13 with 14 | Owner 001. Root and published generation, entry with raw relative UTF-16 components and file identity, coverage, normalized path, tags, saved queries and FTS index |
| 16 | Owner 002. Runs and per-item receipts, unique stage identity, source and destination fingerprints, phase, verification digests and publication status |
| 17 | Owner 003. Immutable content versions with unique receipt reference, accepted baseline pointer and separate verification history |
| 19 | Owner 004. Schedule, occurrence uniqueness, retry, lease association and per-file checkpoints |

The earlier owner reserves the later consumer's required fields in each shared initial schema. After integration, append a new migration if a change is needed. Never rewrite a migration in use. Sequence additional versions through a single integrator.

**Search semantics.** Normalize display search keys consistently, preserve exact original names separately, bind query text as literal terms and use a safe fallback for one- and two-character queries. Apply inclusive size ranges and half-open time ranges. Use a deterministic final tie-breaker of EntryId. Cursors include query identity and published generation. A changed generation requires a refresh. Return at most 100 results per page. Offline operations cannot call existence checks, shell icon or thumbnail extraction, hardware probes or the network.

**Publication.** Build a new generation in bounded batches. Publish the visible pointer and matching index together. Preserve inaccessible ranges with an explicit stale flag. Never interpret an absent volume as an empty successful scan. Reconcile verified copy receipts arriving during a scan so a later publication cannot hide them.

## Copies

**Owners** 16–20. Work in ordinary owner-writable directories. A preview is advisory. Validate identities under leases again immediately before reading, staging and publishing. Only user-approved roots participate. Reject unsafe paths, redirected targets, same-object copies, nested destinations and unsupported classes with a visible per-item reason.

| Durable phase | Restart rule |
|---|---|
| Planned | Revalidate consent, capacity and identities. Resume only under a new lease |
| Staging | Never open or remove a name merely because it looks temporary. Verify recorded object identity before any cleanup |
| Verified | Both full source and independent destination readback digests match and source is stable. Revalidate before publishing |
| Publishing | If the final file matches the recorded staged identity and digest, finish the receipt. If either is ambiguous, pause for review |
| Published | Commit the receipt, catalogue update and baseline idempotently. Reconcile a lost database write by proof of final content |
| Recorded | Retrying cannot overwrite, delete originals or create another baseline for the same receipt |

Use a staging file in the destination directory and a no-replace rename. Check full BLAKE3 content and the byte count. Preserve relative directories, empty directories and ordinary modification times when supported. Retain the source even on successful verification. Never infer success from equal size and time. A completed user-file copy is not a filesystem image or an independent backup by itself.

**Verdicts** Match, Changed, UnexpectedMismatch, Missing, Unreadable, Unstable, Unbaselined. Changed requires recorded evidence of an intentional user change. Metadata differences alone cannot explain a content mismatch. A new accepted baseline requires either a verified initial receipt or explicit confirmation plus a fresh stable read. Preserve older versions.

**Privacy and recovery.** Keep paths out of routine event logs. Export only after a privacy warning. Rollback must preserve the previous database until the new store passes integrity, schema, ownership and relationship validation. Never activate restored schedules or import machine authorization from an owner export. Default retention proposals are 90 days for ordinary events and 365 days for health samples. Never age out pending recovery records or silently remove accepted hashes.

## Evidence

**Owners** 10, 12, 14 and 19 capture demonstrations. Tasks 21–23 consolidate evidence. Record exact commit, fixture seed, OS and controller versions, sanitized traces, expected and actual outcomes, pass or fail, and reviewer. Keep hardware identifiers, personal paths and raw private logs out of commits.

- Validation mode runs on synthetic evidence and temporary paths. It must not install a service, scan devices, publish artifacts or change host settings. Require failing fixtures for missing source, wrong build, unsigned release, untrusted executable location and inconsistent results.
- Qualify real behavior only on explicitly authorized disposable hardware with independent motor observation. Include 20 controlled cycles and a separate 24-hour soak. A virtual disk can demonstrate access transitions but cannot establish motor power.
- Use the [performance and safety thresholds](ROADMAP.md#acceptance-thresholds) and [distribution checklist](DEVELOPMENT_PLAN.md#smartctl-distribution-checklist). Report a missing observation as unverified. Any wrong-target operation, lost data, forced dismount, unexplained wake, unauthorized action or failed rollback blocks the affected release.
