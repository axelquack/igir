# Changelog

This file is published with a public repository.

It must never contain IP addresses, hostnames, MAC addresses, internal paths, usernames, email addresses, vault IDs, credentials, or pane IDs.

Newest first.

The format is inspired by [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
Dates are Europe/Berlin, `YYYY-MM-DD`. This repository does not use Semantic Versioning.
Group bullets under the categories that apply: Added, Changed, Deprecated, Removed, Fixed, Security. Omit empty categories.


Use one heading per change: `## YYYY-MM-DD — title`. Under it, keep only the subsections that have items. End with a Why line.

## 2026-12-29 — Round 2: generated Role block, global hook migration, and agent-task form

### Added

- [`.github/ISSUE_TEMPLATE/agent-task.yml`](.github/ISSUE_TEMPLATE/agent-task.yml): structured `exec:` queue issue form.

### Changed

- [`AGENTS.md`](AGENTS.md): switched `## Role` + `### Routing` to generated markers sourced from `grok-bot-stack/docs/herdr-space-map.md`.

### Removed

- `.grok/config.toml`: superseded by the verified global `PreToolUse` hook (`~/.grok/hooks/pre-tool-guard.json` -> `grok-bot-stack/hooks/pre-tool-guard.sh`).

**Why:** Axel approved Round 2 of the agent setup unification on 2026-12-29.

## 2026-12-29 — Shared agent rulebook and permission guard

### Added

- [`.grok/config.toml`](.grok/config.toml): `[permission] deny` rules mirroring the shared hard limits (power actions, smart plugs, force-push, and reading `.env`).

### Changed

- [`AGENTS.md`](AGENTS.md): added `### Routing` under `## Role` with the network-reach split and link to [`grok-bot-stack/docs/agent-rules.md`](https://github.com/axelquack/grok-bot-stack/blob/master/docs/agent-rules.md).

**Why:** Axel approved unifying Grok Build, Grok Bot, and Herdr rules on 2026-12-29.

## 2026-11-24 - Changelog house style

### Changed

- Tightened the changelog header to the date-based Keep a Changelog 1.1.0 profile: Europe/Berlin dates, standard categories, and no Semantic Versioning.

**Why:** Axel approved this house style for the public, non-fork project repositories on 2026-11-24.

## 2026-11-14 — Documentation rule

### Changed

- AGENTS.md: the Documentation, commit & push section now says changes are documented in this repo's own files (not memory notes or chat), staged by explicit path, and that force-pushes need Axel.

**Why:** standing rule from Axel (2026-11-14) for every Grok Bot and Herdr agent.

## 2026-11-14 — Work tracking rule

### Changed

- AGENTS.md has a Work tracking section: open work goes on the owner's GitHub Project board, not into new TODO.md items.

**Why:** one board for all open work (Axel, 2026-11-13).
