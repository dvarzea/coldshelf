# Working on ColdShelf

Start with [the agent handoff](docs/HANDOFF.md). It contains the assignment prompt, dependency order, setup checks and return format. For a new checkout of the planning branch the first task is [CS-01](docs/DEVELOPMENT_PLAN.md#cs-01).

- Follow the [product requirements](docs/ROADMAP.md), [implementation briefs](docs/DEVELOPMENT_PLAN.md) and [shared contracts](docs/CONTRACTS.md). Use the brief for the assigned task and verify prerequisites in Git.
- Keep routine builds and tests on synthetic hardware and disposable file fixtures. Never infer permission to exercise a real disk, install a privileged service or publish a release from a planning document. Preserve user data and existing changes.
- Keep the privileged service limited to approved disk operations. The owner process handles file content. Cached browsing and health history must work without waking drives.
- Run the named acceptance tests and affected regressions. Report missing hardware evidence independently of software results. Leave a [handoff record](docs/HANDOFF.md#return-template) so the next contributor can reproduce the result.

The workflow can be followed with ordinary Git and test tools. No particular agent platform is required.
