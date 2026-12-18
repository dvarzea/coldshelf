# ColdShelf

ColdShelf is a planned Windows 11 desktop app for managing hard drives used as cold storage. Search a local catalogue while drives sleep, bring a selected drive online from the system tray and verify files when archiving or retrieving them.

## Project status

Design and planning. There is no runnable application yet. The first milestone covers a disk simulator, hardware eligibility checks and safe recovery on disposable test hardware.

## Contributing

Start with the [agent handoff and task index](docs/HANDOFF.md). The first assignment is [CS-01, the disk simulator](docs/DEVELOPMENT_PLAN.md#cs-01). Check the [shared contracts](docs/CONTRACTS.md) before changing an interface.

## Documentation

- [Product roadmap](docs/ROADMAP.md) covers the user experience, safety rules, scope and release milestones.
- [Development plan](docs/DEVELOPMENT_PLAN.md) lays out the architecture, implementation tasks and acceptance tests.

## License

ColdShelf uses the [Apache License 2.0](LICENSE). The planned smartctl integration uses a separate executable with its own GPL terms. No third-party binaries are included here.
