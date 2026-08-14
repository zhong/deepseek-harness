# Agent Note: pkg SEA VFS readdir returns plain names

Status: implemented

English | [中文](2026-08-14-pkg-sea-vfs-readdir-plain-names.zh.md)

## Problem

The packaged single-file executables built by `scripts/build-exe-for-python-sdk.ts` run every package through pkg's SEA VFS. That VFS's `readdir` ignores the `withFileTypes` option and returns plain name strings, so a directory scanner that calls Dirent methods on the entries throws `TypeError: <entry>.isDirectory is not a function`. Inside the desktop backend this broke the agent-preset roster (`agentPreset.list` answered HTTP 500) and skill discovery, whose scans read directories that live inside the snapshot (the shipped preset and skill roots).

## Decision

Directory scanners accept either entry shape — a Dirent or a plain name — and derive the kind from `lstat` when the platform supplies only names:

- `scanRoot` in `packages/preset/agent-presets/src/discovery.ts` normalizes each child to its name and tests directories with a new stat-based `isDirectory` helper that skips entries that vanish between readdir and the check.
- `tightenModes` in `packages/preset/agent-presets/src/authoring.ts` normalizes names the same way and derives the kind from `lstat`; a vanished entry fails the copy loudly, like every other mode failure on that write path.
- `nodeEntryKind` in `packages/skill/skill-filesystem/src/index.ts` accepts `string | Dirent`; for a string entry it inspects `lstat` first, then falls through to the same symlink-following `stat` path a Dirent symlink takes.

The behavior on real filesystems is unchanged: Dirent entries keep the original fast path, and `lstat` runs only for plain-name entries. Unit tests pin the plain-names contract by mocking `node:fs/promises` `readdir` to return names.

## Alternatives considered

**Patch pkg's VFS.** The SEA provider deliberately returns name arrays, and the fix belongs upstream in `@yao-pkg/pkg`; depending on an upstream release would leave every packaged build broken until then, while the scanners' tolerance is cheap and local.

**Convert the scans to stat-only.** Dropping Dirents everywhere would change the hot path on every platform for a quirk only pkg's VFS exhibits; accepting both shapes keeps the real-filesystem behavior identical.

**Skip the affected features in packaged builds.** Removing the preset roster or skill discovery from packaged runtimes loses product behavior instead of fixing the scan.

## Consequences

Bought: preset and skill discovery work inside the packaged executables and on ordinary filesystems through one code path, and the contract that readdir entries may be plain names is pinned by tests so future scanners cannot regress it.

Paid: one `lstat` per entry on the plain-names path only, and a slightly wider entry type in one internal helper.
