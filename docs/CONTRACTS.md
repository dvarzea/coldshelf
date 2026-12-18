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

### Lease interface

CS-01 defines `JobLease` in `cs-core`. A borrowed lease exposes `target(&self) -> &LeaseTarget`, `disk_id(&self) -> DiskId` derived from the target and `check(&self) -> Result<(), LeaseError>`. The immutable `LeaseTarget` carries DiskId, the enrolled data [VolumeId](#root-binding) and topology revision. Lease errors include Revoked, Expired, Disconnected and IdentityChanged. The test issuer controls time, target and fault injection without any OS device calls.

CS-05 defines the lease reply fields. CS-07 derives the target from service-verified enrollment and current device evidence, never from an owner-supplied path or volume claim. Revoke a reservation on a changed mapping. Renewal cannot silently substitute a different target. CS-15 owns the renewing desktop guard until completion, cancellation or error. If renewal fails, stop new work before expiry. Require fresh idle observations after disconnect. Offline search never acquires a lease.

### Root binding

A lease reserves an enrolled disk. A separate check establishes where a selected directory actually resides. CS-01 owns both abstractions in `cs-core`. CS-13 owns the production NTFS walker in `cs-library`. CS-15 connects that same implementation to the authenticated lease in the owner process.

**VolumeId.** Use the pair `(volumeGuid: UUID, ntfsSerial: u64)` for the enrolled volume, the lease target and the observed root. Both fields are required. On the same opened directory handle, before enumeration, perform these checks.

1. Call [GetFinalPathNameByHandleW](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getfinalpathnamebyhandlew) with `VOLUME_NAME_GUID`. Parse the GUID from the leading `\\?\Volume{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}\` component only. Compare the parsed GUID value, independent of case and directory suffix.
2. Call [GetFileInformationByHandleEx](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-getfileinformationbyhandleex) with `FileIdInfo`. Take the full 64-bit [FILE_ID_INFO.VolumeSerialNumber](https://learn.microsoft.com/en-us/windows/win32/api/winbase/ns-winbase-file_id_info). Keep the directory’s 128-bit file ID separate in RootIdentity.
3. Require equality of both fields. A different GUID with the same serial, or a changed serial under the same GUID, yields VolumeMismatch before any traversal. Missing or ambiguous evidence fails closed. Never fall back to a letter, serial alone or the expected identity. Keep the existing disk fingerprint and topology checks even when the pair matches.

**Wire format.** CS-05 persists the verified enrollment pair and emits it in `LeaseTarget.volumeId` as `{"volumeGuid":"11111111-1111-4111-8111-111111111111","ntfsSerial":"9007199254740993"}`. Use a lowercase hyphenated GUID without braces and a canonical unsigned decimal string to preserve all 64 bits. Reject absent, malformed or overflowing values. Use the same fixture with only the GUID changed to `22222222-2222-4222-8222-222222222222` for a same-serial mismatch. Both objects decode, but their identities must compare unequal. Test both a unique candidate and a [conflicting enrollment](#volume-re-verification). CS-07 compares current evidence with enrollment before granting or renewing. CS-15 passes the decoded target to CS-13 for independent handle verification. No directory path crosses the service boundary.

| Contract | Guarantee |
|---|---|
| `RootBinding::bind(&self, root: &Root, target: &LeaseTarget) -> Result<Box<dyn BoundRoot>, BindingError>` | Open the approved root under owner permissions. Verify the opened object against the lease before enumerating anything. A path, letter or cached catalogue entry alone cannot prove location. |
| `BoundRoot::identity(&self) -> &RootIdentity` | Return the observed volume identity and directory file ID. Pin the verified directory for the scan. On a rescan compare both with the accepted root record. A replacement needs new consent. |
| `BoundRoot::next_batch(&mut self, limit: usize) -> Result<Option<EntryBatch>, BindingError>` | Read relative to the retained directory. Return at most the positive limit of entries or coverage warnings, then None at completion. Refuse redirected traversal. The scanner never needs a raw path or OS handle. |
| `BoundRoot::revalidate(&self, target: &LeaseTarget) -> Result<(), BindingError>` | Reject changed identity, revoked topology, redirection or insufficient evidence. Use the same retained directory for traversal. Never reopen the original string as a fallback. |
| `BindingError` | Distinguish VolumeMismatch, RootChanged, Redirected, Unavailable and Ambiguous. A binding failure invalidates the entire pending generation. |

- **CS-01** defines VolumeId, Root, RootIdentity, EntryBatch and the interfaces above. Provide an in-memory mapping from synthetic root to independently configured volume and directory identities. A fake that simply echoes the requested target cannot detect a wrong-volume bug. Expose a traversal counter and scriptable identity changes. Test doubles are excluded from production paths.
- **CS-13** implements Windows file and directory handle operations in `crates/library/src/ntfs.rs` under owner permissions. Open the approved root without following redirected components, retain its handle and implement `BoundRoot::next_batch` there. Keep the scanner independent of raw handles, the service, the desktop and disk-control adapters. Check the lease before binding and compare the observed VolumeId with the target before traversal. Check the lease and binding before every batch and immediately before publishing. Initial mismatch means zero directory enumeration. A later mismatch stops further reads, discards staged results and leaves the prior generation visible. An inaccessible child with a still-valid root remains a coverage warning.
- **CS-15** supplies the approved root and service-issued target to the CS-13 binding and renews the lease. Never implement a second walk in the desktop. Treat a changed directory at the same path or a reused drive letter as stale. Do not mount unknown hardware for this check.

**Real walker tests.** [CS-13](DEVELOPMENT_PLAN.md#cs-13) runs the production walker on a fresh owner-controlled NTFS tree on the system drive. Use a synthetic disk and lease, with an independent parent-directory handle as the same-volume reference. Keep host observations transient and local to the disposable test. Never log, check in or enroll host identifiers. No device discovery or management is involved. Keep the outside sentinel inside the temporary sandbox but outside the scanned root. Restore only fixture ACLs and remove fixture links without following them. If a required NTFS case cannot be set up, report the specific blocker and leave that suite incomplete.

## Messages

**Owner** 05 publishes `qa/fixtures/protocol/`. Tasks 06, 08 and 10 consume identical bytes. Add round-trip tests on both sides. The trusted owner desktop talks to the service over a local named pipe. Do not expose a generic pipe or shell bridge to webview JavaScript.

- Frame UTF-8 JSON with a four-byte little-endian payload length. Enforce 1–65,536 bytes before allocating. Accumulate partial reads, reject trailing data inside a frame, unsupported versions, unknown actions, duplicate keys and unexpected mutation fields. Page long lists.
- Use protocol version 1, camelCase fields, UUID strings, UTC RFC 3339 observation times and decimal strings for unsigned 64-bit counters, revisions and byte counts. Never compare decimal strings lexicographically.
- Obtain caller identity from the authenticated connection. The owner SID never comes from a request. Validate the server endpoint before sending control requests. Separate admin-only approval from owner requests. Require a protected local pipe ACL, reject remote endpoints and drop unexpected clients.
- Read operations include ListSnapshots, ReadActivity and ReadHealth. They return cached state. Discover requires explicit user intent and may touch hardware. ConfirmEnrollment and [ReverifyVolume](#volume-re-verification) require fresh approval. Configure, Remove, Activate, Park, Hold, ReleaseHold, AcquireLease, RenewLease, ReleaseLease and StartSelfTest use action-specific payloads. Validate scope, identity and state at execution.
- Per-disk mutations carry requestId, diskId and expectedRevision. For enrollment use the single-use candidate approval instead. Global policy changes use their own settings revision. Never accept arbitrary device paths, raw arguments, executable names or owner file paths over this boundary.
- Scope deduplication to the authenticated owner and request ID. Same request with identical normalized payload returns its prior result or pending state. Reuse with changed payload returns RequestConflict. Persist command results and disk revisions across restarts. A stale revision must not mutate hardware even after deduplication history expires.
- On reconnect, fetch a full authoritative snapshot list before accepting clicks. Apply events only for the current service session and newer revisions. Refresh after gaps. A sample timestamp or display countdown alone must not invalidate an otherwise current user command.

### Administrator approval

1. The owner-side Rust client requests a pending operation over the normal authenticated pipe. The service binds it to the caller SID and session, operation, candidate fingerprint and topology revision (or proposed owner for a change), plus a one-time random challenge with a 60-second lifetime. First-owner provisioning uses a restricted bootstrap request that grants no disk authority.
2. The native client starts the installed helper by fixed protected path with the Windows [runas verb](https://learn.microsoft.com/en-us/windows/win32/shell/launch). Pass only an opaque pending-operation ID. Neither a command-line ID nor UI-supplied identity authorizes the operation. No elevated handle, token or challenge reaches the webview.
3. The helper connects to a separate local administrator-only approval pipe, verifies the service and displays the operation and owner from service state. Show disk model, capacity, serial suffix, affected mounts and persistent offline behavior for enrollment. An administrator using different credentials approves the named owner only. Do not silently substitute the administrator as owner.
4. The service [authenticates the connected pipe client](https://learn.microsoft.com/en-us/windows/win32/ipc/impersonating-a-named-pipe-client), checks an elevated administrator token and the initiating interactive session, then reverts impersonation before executing service work. Fail closed on verification failure. Verify challenge, owner connection, action and current topology again. Consume the pending request atomically with the enrollment, volume re-verification or owner update. Return only the result to the UI.
5. On cancellation, timeout, disconnect, replacement, replay or restart, invalidate the request. Reject ordinary owner requests on the approval endpoint and unapproved enrollment on the normal endpoint. No disk state change follows enrollment. CS-05 supplies simulated identities and an isolated transport test. CS-22 verifies the protected, signed path and real UAC flow in a VM.

### Volume re-verification

**Detect and block.** Compare the hardware portion of the stored fingerprint (unique hardware ID, model, hardware serial, capacity and bus), partition layout, topology and safety roles separately from the [VolumeId pair](#root-binding). If those checks still pass and either volume field differs, report `IdentityChanged` for that DiskId. Keep the enrolled pair unchanged. A root mismatch still fails locally with `VolumeMismatch`. Only independent service evidence can establish an enrollment change. Deny new leases and renewals, invalidate active guards and stop ongoing scans before further reads or publication. Block manual, scheduled and recovery paths that would park, activate, mount or otherwise change the disk. Cached history stays readable. Never update either field on discovery, restart or retry.

**Eligibility.** Offer **Re-verify volume** only for one unambiguous supported device with a complete, independently observed candidate pair. A different GUID with an NTFS serial held by another enrolled DiskId, including an absent disk, is a suspected clone. Check the full enrollment store and current inventory. Exclude only the current DiskId from the other-enrollment comparison. Reject duplicate or ambiguous devices, changed hardware, layout or topology, unresolved safety checks and conflicting identities. Direct the owner to supervised recovery or separate enrollment after resolving the conflict. Never use approval to bypass those checks, mount an unknown volume or adopt another disk’s history.

**Offline blocked disk.** The candidate pair can only be read from a mounted volume. While an IdentityChanged disk is offline, ColdShelf cannot observe it and must not bring it online itself. Report `canReverify: false` with `reverifyUnavailable: VolumeOffline` and point the owner to the manual [Disk Management step](recovery.md#changed-volume). Once the owner brings the disk online outside ColdShelf, treat that as an outside change: re-run the hardware, layout, topology and clone checks, then offer Re-verify volume only if eligible. Other `reverifyUnavailable` values are `EvidenceIncomplete`, `Ambiguous`, `HardwareChanged` and `SuspectedClone`, each linked to [supervised recovery](recovery.md#supervised-recovery).

**Wire contract.** Keep protocol v1 and the existing [administrator approval](#administrator-approval) flow. Use the existing VolumeId encoding for both pairs and decimal strings for revisions.

| Exchange | Fields and checks |
|---|---|
| Blocked owner snapshot | `diskId`, `revision`, `topologyRevision`, `access: Blocked`, `blocker: IdentityChanged`, `canReverify`, `reverifyUnavailable` (absent when `canReverify` is true) and `serialChanged`. Offer no approval when evidence is incomplete or conflicting. |
| Owner request | `action: ReverifyVolume`, `requestId`, `diskId`, `expectedRevision`, `payload.expectedTopologyRevision`. Return a pending ID for the native helper only. The service derives both identities. Reject client-provided replacement pairs. |
| Approval helper | Bind the single-use 60-second challenge to the pending operation and request, initiating owner SID and session, DiskId, expected revisions, hardware and layout evidence, `oldVolumeId` and `newVolumeId`. The helper reads `model`, `capacityBytes`, `serialSuffix`, `oldVolumeId`, `newVolumeId` and `serialChanged` from protected service state. Never trust display values from the webview. |
| Committed result and reconnect | Return the updated snapshot with `diskId`, `revision`, `volumeId`, `topologyRevision` and `serialChanged` to the authenticated owner client. Publish `VolumeReverified` after commit. Include authoritative binding data in subsequent full snapshots so a missed event cannot restore stale trust. |

The UAC-elevated helper shows the owner, model, capacity, hardware serial suffix and both complete VolumeIds side by side. Explain that moving a disk between PCs, reinstalling Windows or resetting mount records can change the GUID. A changed NTFS serial may indicate reformatting. **Archived files may be gone. Verify the new volume before archiving more files.** Show this warning whenever the serial changes, including when both fields change. These are possible explanations, never proof of continuity. Re-verification changes the enrollment only. It never formats, mounts, scans or changes power state.

**Commit and restart (CS-07).** Within the CS-06 actor, recheck the elevated caller, owner connection, challenge, exact old and new pairs, expected revisions and current device evidence. Serialize the final cross-enrollment collision check with enrollment writes. In one machine-store transaction consume the approval, replace the complete pair for the same DiskId, increment the topology and snapshot revisions, revoke all prior reservations, record the deduplicated result and append one protected audit event with request, actor, time, old and new identities and revisions. Keep raw identifiers out of routine logs. Store the audit event and the last approved change in the machine migration 003 tables [owned by CS-07](#library), keyed by DiskId, so warning and revision data survive event pruning. Do not add columns to an integrated migration. Invalidate in-memory grants before admitting work. Never carry forward queued operations, grants or offline ownership proof to the new revision.

Cancellation, expiry, changed evidence or a crash before commit leaves the old binding blocked and the challenge unusable. After commit, reconciliation reads the new binding and revoked leases from storage even if the reply was lost. Replay returns the recorded outcome without another write, event or device command. If the commit outcome cannot be established, keep controls blocked. No identity change implicitly schedules a scan.

**Catalogue reconciliation (CS-13 and CS-15).** The service never writes the owner database. At commit all prior generations for that disk become logically stale. Compare the authoritative DiskId, VolumeId and topology revision with the provenance recorded for each generation. On notification, startup, restore and reconnect, mark prior generations stale idempotently in the owner store, including after a missed event or a return to a formerly used VolumeId. Until reconciliation succeeds, permit cached browsing only. Missing provenance is stale. Never accept a lower revision or an old session’s message as proof of freshness. Reject late publications and invalidate cached live selections. Do not rely on notification delivery or on the audit log’s retention period.

Require fresh root consent under the existing binding rules and a successful, newly leased scan of the selected root under the current identity before trusting its live entries. Cancellation, a failed scan or an uncovered subtree cannot validate old entries. Never relabel, merge or automatically delete previous generations or hash baselines. Show any subsequent verification as **against the new volume**, with the current target distinguished from the baseline’s original volume and revision. A rescan alone never accepts a new baseline. Use the planned enrollment, operation journal, reservation, generation and baseline provenance records. These are pre-implementation requirements. Do not renumber migrations or modify an integrated migration.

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
| IdentityChanged | Block access changes, leases and scans. Offer [Re-verify volume](#volume-re-verification) only if eligible. Otherwise show the `reverifyUnavailable` reason and [supervised recovery](recovery.md#supervised-recovery) guidance | No automatic retry. Require fresh approval, then a fresh scan for live selection |
| Protected, Ambiguous | Block controls and explain why | Explicit review only |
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

### Persistence and ownership

CS-03 sets [SET_DISK_ATTRIBUTES.Persist](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-set_disk_attributes) to TRUE on both transitions. Mask only DISK_ATTRIBUTE_OFFLINE. Set that bit for Park and clear it for Activate. Confirm resulting access. Treat unsupported persistence or incomplete readback as an explicit capability failure. Never silently substitute volatile parking.

An [identity change](#volume-re-verification) blocks even independent bring-online and uninstall restoration actions for that disk. Preserve the recovery record and require verified identity before any action.

CS-06 stores the prior offline state, initiating operation, target identity, requested flag and reconciliation result durably. A previously offline disk, ambiguous ownership, conflicting outside changes or an interrupted write is never sufficient authorization for automatic activation. Recovery requires verified identity and explicit administrator action when ownership is uncertain. After reboot, retain historical motor readings only as history. Never infer standby from an offline volume. Do not silently issue another standby command.

CS-09 and CS-22 offer verified restoration of ColdShelf-owned access changes before removal or uninstall. If the owner chooses to remain offline, or the target is missing or blocked, preserve a recovery record outside the installation directory and require explicit acknowledgement before proceeding. Include independent Disk Management directions. Exercise restart after Park and after Activate, service failure, prior offline state, changed identity and failed restoration. No unapproved access changes or blanket online sweep.

**Crash matrix.** Inject failure before intent, after intent, during locking, after the offline call but before confirmation, after standby, after online but before mount validation and after durable result but before reply. After restart reconcile only. Recovery must not repeat a device command, mount an ambiguous device, erase a previous warning or lose the independent recovery route.

### Contention

A failed [exclusive volume lock](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-fsctl_lock_volume) never permits a forced dismount. Classify a confirmed sharing conflict as Busy. Other errors retain their own code. Do not infer the blocker from a running process name.

- Count automatic attempts within one idle period. For Busy, wait 60 seconds after attempt one and 300 seconds after attempt two. Stop after attempt three, display the blocker and notify once. Manual Retry performs one fully guarded attempt. A fresh period of observed work followed by the full quiet window resets the budget. Reopening the dashboard cannot reset it. Manual Off does not schedule its own retries.
- If the owner already knows the affected regular file, optional diagnostics in the owner process may use [RmRegisterResources](https://learn.microsoft.com/en-us/windows/win32/api/restartmanager/nf-restartmanager-rmregisterresources) and [RmGetList](https://learn.microsoft.com/en-us/windows/win32/api/restartmanager/nf-restartmanager-rmgetlist). Directory roots do not provide a whole-volume query. Show possible users of that file only, with an unknown fallback. Do not enumerate the disk to find a blocker, invoke shutdown, stop services or bypass permissions.
- **G0 lab matrix.** Keep stock indexing, Defender and Explorer settings. Record Windows build, controller, background activity and independent motor observations. For baseline idle, Explorer displaying thumbnails, active indexing, an ordinary background scan when observed, and a deliberately held file, collect five supervised opportunities per condition on sacrificial hardware. Record first-attempt and bounded-retry successes, elapsed time, denied locks, retry counts, possible blocker or unknown, and recovery after release. Record an unavailable condition as untested. Do not induce unsafe activity to fill a row.
- Require zero forced transitions, wrong targets or successful dismounts with a deliberately held incompatible handle. All five clean idle trials must park within budget and each controlled blocker must recover after release and a fresh attempt. Investigate stock background failures and document any unqualified combination before allowing automated parking. Report additional cycle counts separately from the release soak.

## Timing

**Owners** 07 for idle and leases, 19 for job runs. Use monotonic time for live deadlines. Store wall-clock schedules with a time zone and the intended local occurrence. Test against a fake clock.

1. Reject uncertainty, active jobs, unexpired holds and unknown counters. When activity resumes or a hold ends, start a fresh quiet period. Sample every 5 seconds on online managed disks only. Do not open a parked device to calculate its timer.
2. Default to 30 quiet minutes. Allow disabled or integer 5–240 minutes. Default startup uses a full window. Explicit startup parking requires at least 2 quiet minutes. A system resume discards accumulated idle time. No changes to Windows global idle policy.
3. At a manual Off request require confirmation before releasing a manual hold. Never override active work. Follow the [bounded retry budget](#contention). Any actual I/O restarts the full idle period.
4. Serialize acquisitions with transitions. Reserve managed endpoints in ascending DiskId order. Release all on partial failure. Proposed lease lifetime is 60 seconds with renewal every 20 seconds. Loss of lease stops new work, checkpoints safely and requires fresh observations. A timeout alone never establishes safety.
5. On recovery coalesce missed occurrences per schedule. Use one effective occurrence for a repeated local time and the next valid time for a DST gap. Missed windows never wake a drive automatically. File jobs require an available owner session. An explicit grant applies only to its job and named disks.
6. Holds support 1 hour, 4 hours, 08:00 on the following local calendar date or until released. Monday at 02:00 and Monday at 22:00 both target Tuesday at 08:00. Resolve the deadline once in the selection time zone, save the resulting UTC instant and display the full date. Use the first valid instant after a gap and the first occurrence in a fold. Reconcile persisted holds conservatively after wall-clock changes. A paused or crashed job cannot silently grant wake consent to its successor.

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
| 05 | Machine 001. Owner, enrollment by DiskId, policy revision and approval state |
| 06 | Machine 002. Request uniqueness by owner and RequestId, operation phases, persistent flag ownership, event sequence and recovery evidence |
| 07 | Machine 003. Reservation and hold records, the volume re-verification audit log and one last-approved-change record per DiskId (old and new VolumeId, revisions, request, actor and time). Reconcile stale reservations after restart. Audit records are exempt from ordinary event retention |
| 12 | Machine 004. Health samples, tests and retained warnings |
| 13 | Owner 001. Root with observed volume and directory identities, generations, entries, raw relative UTF-16 components, file identity, coverage and publication pointer |
| 14 | Owner 002. Normalized search keys, FTS, tags, saved queries and backfill for existing generations |
| 16 | Owner 003. Per-item receipts, stage identity, source and destination fingerprints, phase, digests and publication status |
| 17 | Owner 004. Immutable versions, unique receipt reference, accepted baseline and verification history |
| 19 | Owner 005. Schedule, occurrence uniqueness, retry, lease association and per-file checkpoints |

Each listed owner appends its own migration. The integrator reserves independent monotonically increasing numbers per store. The table assigns the initial sequence. Reconcile collisions before merging and never edit an integrated migration. Test fresh creation, upgrade from the previous version, interrupted migration and data preservation. A consumer must not require a future migration to pass its own tests.

**Search semantics.** Normalize display search keys consistently, preserve exact original names separately, bind query text as literal terms and use a safe fallback for one- and two-character queries. Apply inclusive size ranges and half-open time ranges. Use a deterministic final tie-breaker of EntryId. Cursors include query identity and published generation. A changed generation requires a refresh. Return at most 100 results per page. Offline operations cannot call existence checks, shell icon or thumbnail extraction, hardware probes or the network.

### Catalogue publication

CS-13 owns the initial generation writer in `crates/library/src/scan.rs` and `store.rs`. Its tests and publication path must work with owner migration 001 alone. Preserve inaccessible ranges as stale. Never interpret an absent disk as an empty successful scan.

CS-14 modifies those two files after CS-13 integrates. Keep one transaction owner in `store.rs`. Stage catalogue entries, normalized keys and FTS rows in bounded batches under an unpublished generation. All tree, detail and search queries must filter by the published generation in one consistent read snapshot.

1. Complete staged indexing and validate its coverage against the staged entries. In one final write transaction check the expected prior generation, complete any pending index updates, check lease and root validity, then switch the published generation. Commit once. No independent index commit may expose the new results.
2. On error, cancellation or lost binding, roll back and leave the previous generation searchable. Discard abandoned staging safely. Backfill migration 002 from stored entries without touching the source disk. If the upgrade fails, preserve the prior store.
3. Prove concurrent readers see either the old tree and old search hits or the new tree and new hits. Inject a failed FTS write and a crash before commit. Reopen the store and require the old results in both views. Retry cleanly and require the new results without duplicates. Reconcile verified receipts introduced by CS-16 so a later scan cannot hide them.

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
