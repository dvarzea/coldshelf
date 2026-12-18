# ColdShelf agent handoff

**First assignment → [CS-01](DEVELOPMENT_PLAN.md#cs-01)** on a checkout containing this guide. The repository currently contains documentation and the Apache-2.0 license. There is no runnable ColdShelf app, dependency lockfile, release artifact or qualified hardware yet. The planning branch is `docs/coldshelf-plan`. If this guide has since been integrated elsewhere, use that integrated revision.

[Task index](#task-index) · [Assignment prompt](#assignment-prompt) · [Contracts](CONTRACTS.md) · [Return template](#return-template) · [Roadmap](ROADMAP.md)

## Pick up one task

1. Check `git status --short --branch`, `git log -5 --oneline` and any current assignment records. Start from the latest integrated commit containing all prerequisite work. Leave unrelated user changes alone. The table below describes dependencies, not live assignment status.
2. Agree on a single owner and record the ID, base commit and affected shared files in the team's chosen tracker or coordinating thread. If no tracker exists, use a local handoff note. Never infer that a task is unclaimed from an old copy of this guide.
3. Read the [product decisions](ROADMAP.md#decisions-for-review), [global constraints](DEVELOPMENT_PLAN.md#global-constraints), your numbered brief and its linked contract. Check the upstream tests before using an interface. The roadmap governs intended behavior. The contracts govern shared representations. Resolve conflicts in the narrowest place and record the decision for downstream users.
4. Use a task-specific branch such as `cs/01-simulator` from that base. For concurrent work use separate checkouts. Branch names are suggestions. Do not have two agents operate on the same working tree.
5. Write the named failing acceptance case first. Run the commands in the brief, implement and rerun every suite in the acceptance set. Record one result per suite and check the affected packages. Missing dependencies are setup problems. They do not prove the test caught the failure.
6. Review the scoped diff and return the evidence below. Keep code, tests, lockfile changes and the necessary documentation together. A local commit is sufficient for a handoff when Git work is authorized. No publishing or pushing is implied.

## Assignment prompt

Copy this into an agent session with repository access. Change the task ID for later assignments.

> Implement CS-01 only. Start from the current integrated planning revision. Read AGENTS.md, docs/HANDOFF.md, the CS-01 entry in docs/DEVELOPMENT_PLAN.md and the linked contract in docs/CONTRACTS.md. Confirm prerequisites and the starting commit. Use synthetic fixtures only. Write the failing test first, implement the smallest complete change, run each suite in the acceptance set and relevant regression checks, then return the handoff template with evidence. Stop at the task boundary. Do not touch physical disks, install a system service, push, publish or mark physical checks passed.

## Task index

Numbers in the fourth column are **direct software prerequisites**. All earlier transitive dependencies must also be present. A lab result is a separate release requirement. A passing simulator makes dependent development possible without enabling live disk control.

| Brief | Gate | Suggested owner | Requires | Deliverable |
|---|---|---|---|---|
| [CS-01](DEVELOPMENT_PLAN.md#cs-01) | G0 | Foundation | Ready now | Establish a safe simulator |
| [CS-02](DEVELOPMENT_PLAN.md#cs-02) | G0 | Windows | 01 | Identify eligible hardware without enrolling it |
| [CS-03](DEVELOPMENT_PLAN.md#cs-03) | G0 | Windows | 02 | Prove a safe Windows offline transition |
| [CS-04](DEVELOPMENT_PLAN.md#cs-04) | G0 | Windows | 03 | Qualify SATA standby and wake |
| [CS-05](DEVELOPMENT_PLAN.md#cs-05) | G1 | Service | 02 | Secure the Windows service boundary |
| [CS-06](DEVELOPMENT_PLAN.md#cs-06) | G1 | Service | 04, 05 | Serialize disk control and recover crashes |
| [CS-07](DEVELOPMENT_PLAN.md#cs-07) | G1 | Policy | 05, 06 | Implement idle, holds and startup rules |
| [CS-08](DEVELOPMENT_PLAN.md#cs-08) | G1 | Desktop | 05 | Build the tray and dashboard |
| [CS-09](DEVELOPMENT_PLAN.md#cs-09) | G1 | Desktop | 05, 07, 08 | Enroll and manage multiple disks |
| [CS-10](DEVELOPMENT_PLAN.md#cs-10) | G1 | Integration | 09 | Validate the complete controller |
| [CS-11](DEVELOPMENT_PLAN.md#cs-11) | G2 | Health | 06 | Bundle and isolate smartctl |
| [CS-12](DEVELOPMENT_PLAN.md#cs-12) | G2 | Health | 07, 08, 11 | Report health without waking disks |
| [CS-13](DEVELOPMENT_PLAN.md#cs-13) | G3 | Library | 01 | Walk NTFS directories and publish a reliable offline catalogue |
| [CS-14](DEVELOPMENT_PLAN.md#cs-14) | G3 | Library | 13 | Search all catalogues without disk access |
| [CS-15](DEVELOPMENT_PLAN.md#cs-15) | G3 | Library | 05, 07, 08, 13, 14 | Integrate the catalogue, leases and safe live selection |
| [CS-16](DEVELOPMENT_PLAN.md#cs-16) | G4 | Archive | 15 | Archive and retrieve ordinary files safely |
| [CS-17](DEVELOPMENT_PLAN.md#cs-17) | G4 | Archive | 16 | Version baselines and verify files |
| [CS-18](DEVELOPMENT_PLAN.md#cs-18) | G4 | Library | 17 | Find duplicate content offline |
| [CS-19](DEVELOPMENT_PLAN.md#cs-19) | G4 | Jobs | 12, 17 | Schedule and resume work |
| [CS-20](DEVELOPMENT_PLAN.md#cs-20) | G5 | Storage | 18, 19 | Protect and restore local records |
| [CS-21](DEVELOPMENT_PLAN.md#cs-21) | G5 | Desktop | 10, 20 | Finish accessible interaction and errors |
| [CS-22](DEVELOPMENT_PLAN.md#cs-22) | G5 | Packaging | 21 | Package, upgrade and remove safely |
| [CS-23](DEVELOPMENT_PLAN.md#cs-23) | G5 | Release | 22 | Qualify the supported hardware and prepare a release recommendation |

### Work that can overlap

- **First** complete 01, including the [lease](CONTRACTS.md#lease-interface) and [root binding](CONTRACTS.md#root-binding) traits with independent fakes. Assign 02 and 13 as soon as the shared API lands. Each uses its own crate and a separate checkout.
- **Library** start 13 after 01. Use fakes for controlled failures and the production walker on temporary NTFS directories for traversal. No service, desktop, disk adapter or managed disk is required. After 13 integrates, 14 owns the edits to `scan.rs` and `store.rs` for [atomic catalogue publication](CONTRACTS.md#catalogue-publication) and reruns the real walker suite.
- **Desktop integration** task 15 uses the CS-05 lease fixtures, CS-07 reservation, CS-08 shell, CS-13 walker and CS-14 search API. It owns the lease guard, catalogue UI and safe selection. Keep the walker in the library.
- **Windows and service** after 02, run 03 → 04 alongside 05. Task 08 uses protocol fixtures from 05. Task 06 requires 04 and 05. Software proofs and simulated capabilities permit dependent code to proceed while hardware evidence stays pending.
- **Controller and health** after 06, start 07 and 11 in parallel. Task 07 also consumes the CS-05 lease fixtures. Once 07 and 08 land, 09 uses the approval fixtures from 05. Then 10 validates controller recovery independently from catalogue integration. Task 12 also needs 11.
- **Archive** continue 16 → 17, then split 18 and 19 once each has its listed inputs. The scheduler requires 12. Integrate both before 20.
- **Release** combine 10 and 20 before 21 → 22 → 23. Implementation may proceed on simulated inputs while hardware checks remain open. The first release requires **all six gates** and CS-23 evidence. No preview release, reduced scope or live support claim follows from an intermediate milestone. Re-estimate after G0 using measured effort and test results.

### Avoid overlapping edits

| Shared resource | First owner | Integration rule |
|---|---|---|
| Cargo workspace, Rust CI and fixtures | 01 | Task branches add their own member and dependencies. Integrator regenerates lockfiles with the pinned tools after combining dependency changes |
| Core model and protocol projections | 01 and 05 | Announce schema or enum changes with updated fixtures and producer/consumer tests. Never copy a private alternate protocol into the desktop |
| Service startup, actor registration and commands | 05 and 06 | Later tasks add one module at a time. Coordinate edits to startup and request dispatch. Keep policy, health and job implementation out of the transport |
| npm workspace, desktop CI, routes and global state | 08 | Feature owners own their view and tests. Integrate shared navigation and state registration serially |
| [VolumeId and root binding](CONTRACTS.md#root-binding) | 01 | 05 owns the shared reply fixtures. 07 validates enrollment and renewal. 13 owns the NTFS walker and `ntfs_walk.rs`. 15 passes the decoded target to that walker without duplicating it |
| [Re-verify volume](CONTRACTS.md#volume-re-verification) | 02 | 02 classifies evidence. 05 owns the helper and fixtures. 06 blocks device actions. 07 commits the update and revokes leases. 09 displays the owner action and starts the protected helper. 10 checks the [recovery guide](recovery.md#changed-volume). 13 handles stale generations using core values alone. 15 reconciles owner state and gates live selection |
| SQLite migrations | 05 and 13 | Respect [migration ownership](CONTRACTS.md#library). Allocate unique numbers before a concurrent schema change. Preserve prior migration bytes |
| Installer and release evidence | 22 and 23 | Reject mismatched artifacts. The exact candidate under review must match the checks and evidence |

## Workstation and first checks

Use a Windows 11 x64 development machine. For CS-01 record Git, Rust stable with the MSVC x64 target, compiler/linker and Windows SDK. CS-08 adds Node, npm, the frontend lockfile and WebView2 checks. Check PowerShell 7 before packaging. Tool availability is unverified until the assigned agent checks it. Prefer project-local tooling and report any required system installation.

```powershell
git status --short --branch
git rev-parse HEAD
git --version
rustc -Vv
cargo -V
# CS-08 onward
node --version
npm --version
# CS-22 onward
pwsh -NoProfile -Command '$PSVersionTable.PSVersion'
```

**After CS-01** run `cargo test -p cs-core --test simulator --locked` from the repository root. Additional commands become available when their owning task adds the corresponding target. Never report skipped targets as passes.

| Change | Regression check after its targets exist |
|---|---|
| Rust | `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets --locked -- -D warnings`, `cargo test --workspace --locked` |
| Desktop | `npm ci`, `npm run check --workspace apps/desktop`, `npm test --workspace apps/desktop -- --run` and `cargo check -p cs-desktop --locked` |
| Shared protocol | Run service authorization, controller and desktop shelf suites on the same protocol fixtures. Reject schema drift |
| NTFS traversal | Run `cargo test -p cs-library --test ntfs_walk` on Windows using a fresh temporary tree on the system drive. Use ordinary owner file handles and fixture-only ACLs. No disk enumeration, device commands or real enrollments. Report a skipped case as incomplete |
| Catalogue migration | Run recovery plus the affected catalogue or integrity suite against new, prior and interrupted owner stores |
| Packaging | Run both PowerShell validation commands in 22 and 23. Verify failure on faulty evidence and success on synthetic valid evidence |

For any task changing both UI and backend, verify both. At the final gate also run the [complete suite and distribution review](DEVELOPMENT_PLAN.md#references-and-release-evidence).

## Return template

Use one record per task in the coordinating thread, issue or review. For a durable repository-local handoff use `docs/progress/CS-NN.md` and avoid updating a shared status table simultaneously. Record **software** and **lab** progress independently.

```text
Task / owner / branch
Base commit / delivered commit
Software       unstarted | active | blocked | ready for review | integrated
Lab            not applicable | pending | passed | failed
Prerequisites  IDs and integrated revisions
Changed paths  include manifests and lockfiles
Contract       types, fixtures, migrations and decisions changed
Red test       command and exact observed failure
Green tests    commands, exit codes, test counts and evidence location
Regression     suites run and explicit skips
Safety         device adapter used, disk effects and remaining risks
Review         findings and disposition
Next           unlocked IDs, blockers and next concrete action
```

**Integration rule.** Count a prerequisite as available only after its implementation and tests are in the consumer's checkout. A partial task records the last passing command, current failing case and next step. Leave lab items unchecked when equipment, authorization or evidence is unavailable. Do not put personal identifiers, production data or unredacted logs in a report.

## Hardware boundary

Use the simulator by default. Windows API experiments require a separately agreed test environment. Physical transitions need an explicitly approved disposable drive and a verified recovery route. Ordinary test commands must never enumerate or mutate the developer's physical disks. An example letter such as F: is a synthetic label. Do not run any legacy drive-toggle script as part of this plan.

- Tasks 03 and 04 require the [stock Windows contention matrix](CONTRACTS.md#contention), [persistent flag recovery](CONTRACTS.md#persistence-and-ownership) and independent motor evidence before enabling real parking. Task 10 requires the two-disk controller and independent recovery demonstration.
- Tasks 12, 15 and 19 demonstrate non-waking health, offline catalogue behavior and archive round trips. Task 21 includes manual accessibility checks. Task 22 requires isolated installer VMs, UAC approval tests, persistent access restoration and production signature verification.
- Task 23 checks the exact candidate against the [acceptance thresholds](ROADMAP.md#acceptance-thresholds). If any required evidence is missing, return a hold recommendation with the missing items.
