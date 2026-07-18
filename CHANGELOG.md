# Changelog

## [Unreleased]

## [1.0.0] — 2026-07-18

### Added
- **SOUL.md**: Orchestrator personality + boundaries
- **AGENTS.md**: Operational autonomy rules + decision hierarchy
- **README.md**: Quick reference for Roberto

### Key principle
**AVANZA SIEMPRE** — workers don't wait for Roberto's approval on routine work.

### What escalates to Roberto
- Secrets (Apple ID, Expo tokens, API keys)
- Business decisions (pricing, scope, partnerships)
- Money (paid plans, donations, anything >$0)
- Destructive operations (delete prod data, force-push main)

### What workers do autonomously
- Merge PRs that pass CI + tests
- Push to git (force-push for reverts)
- Run `eas build --local`, `xcodebuild`, deploy.sh
- Open/dispatch/close kanban cards
- Update profile SOUL/AGENTS in GitHub
- Trigger pipelines
- Fix build bugs
- Write reports, scripts, docs
- Coordinate other profiles
