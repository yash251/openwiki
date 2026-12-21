---
type: configuration concept
title: Repository Wiki Directory Configuration
description: How OpenWiki resolves, validates, owns, and prepares the repository-relative directory that holds a repository wiki, from .openwiki.json config through the --wiki-dir option and the default openwiki/ root.
tags: [repository-wiki, configuration, ownership, paths, preparation, cli]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-21T08:06:26.761Z
sources:
  - id: openwiki-source-3fc16f0371ced4d94330f06c
    resource: repo://src/cli/commands.ts
  - id: openwiki-source-106c72a9cb6dd904077fc747
    resource: repo://src/cli/runners.ts
  - id: openwiki-source-1197594de038075f3570340c
    resource: repo://src/generation/page-jobs.ts
  - id: openwiki-source-58835b77ce38a0dd1fed8d09
    resource: repo://src/integrations/core/session-manager.ts
  - id: openwiki-source-1b08a95546bf53475b5f6a83
    resource: repo://src/linking/wiki-workspaces.ts
  - id: openwiki-source-242af4858d26d1fea5f91cd7
    resource: repo://src/repository-wiki/config.ts
  - id: openwiki-source-b27cd664e538236eabb82410
    resource: repo://src/repository-wiki/ownership.ts
  - id: openwiki-source-5d25ecd98f558445d230232f
    resource: repo://src/repository-wiki/paths.ts
  - id: openwiki-source-964ae6efe5fedf7f60c60d02
    resource: repo://src/repository-wiki/preparation.ts
  - id: openwiki-source-296dd4b820184fc8401393c9
    resource: repo://test/repository-wiki/config.test.ts
  - id: openwiki-source-27f1f530496e018352579288
    resource: repo://test/repository-wiki/ownership.test.ts
  - id: openwiki-source-366e73b016a2e0859365517d
    resource: repo://test/repository-wiki/paths.test.ts
  - id: openwiki-source-e6ca9cde5d692fe8905a82ae
    resource: repo://test/repository-wiki/preparation.test.ts
generated: { by: "openwiki/0.11.0", at: "2026-12-21T08:06:26.761Z" }
---

# Repository Wiki Directory Configuration

Each repository wiki lives in a single repository-relative directory such as `openwiki/` or `docs/wiki/`. OpenWiki resolves that directory once per run, validates it, inspects whether it is already an OpenWiki-managed tree, and (for the native CLI and host coding agents) prepares it through one shared entry point. The directory choice is then threaded everywhere as canonical page paths — the same root drives generation, the agent's filesystem tools, integrations, and cross-wiki linking.

## Resolution precedence

OpenWiki selects the wiki directory from three sources, in this order:

1. **`.openwiki.json` config** — a repository-root file containing `{"wikiDirectory": "..."}`. When present it is authoritative.
2. **`--wiki-dir` option** (or an equivalent host-agent request) — an explicit directory supplied for an `init`/`update` request.
3. **Default `openwiki/`** — used when neither a config nor an explicit selection exists.

A config and an explicit option are not additive: if both are present they must name the same directory, otherwise OpenWiki raises a `RepositoryWikiConfigError` ("Moving a repository wiki is not supported"). Resolution never silently migrates an existing wiki to a new directory; it either reuses the durable selection or refuses the conflict. The resolved location carries a `source` of `"config"`, `"option"`, or `"default"` so callers can tell how the decision was made.

This precedence is implemented in `resolveRepositoryWikiLocation`, with a synchronous twin `resolveRepositoryWikiLocationSync` for startup checks that run before the React setup lifecycle can do asynchronous work. Both read config through a single open file descriptor and re-stat the path after opening, so a pathname replaced by a symbolic link between the open and the read is rejected.

```mermaid
flowchart TD
    Start["resolveRepositoryWikiLocation(root, requested)"] --> ReadConfig["read .openwiki.json config"]
    ReadConfig --> HasConfig{config present?}
    HasConfig -- yes --> NormReq["normalize requested option"]
    HasConfig -- no --> NormReq2["normalize requested option"]
    NormReq --> Conflict{config and option differ?}
    NormReq2 --> NoConflict["no conflict"]
    Conflict -- yes --> Err["RepositoryWikiConfigError: Moving a repository wiki is not supported"]
    Conflict -- no --> UseConfig["directory = config.wikiDirectory, source = config"]
    NoConflict --> HasOption{option present?}
    HasOption -- yes --> UseOption["directory = option, source = option"]
    HasOption -- no --> UseDefault["directory = openwiki, source = default"]
    UseConfig --> Root["resolveRepositoryWikiRoot(root, directory)"]
    UseOption --> Root
    UseDefault --> Root
    Root --> Validate["assertRepositoryWikiPathSafe"]
    Validate --> Ownership["inspectRepositoryWikiOwnership"]
    Ownership --> Prepare["prepareRepositoryWikiLocation"]
```

*The directory resolution flow: config wins, an explicit option must agree, otherwise the default applies, then the path is validated and ownership is inspected before preparation.*

## The `.openwiki.json` config file

The config file is `.openwiki.json` at the repository root. It is small, strict, and deliberately limited:

- It must be a **regular file**, not a symbolic link. OpenWiki opens it with `O_NOFOLLOW` and rejects `ELOOP` (symlink) errors; it also re-stats the path after opening and requires the opened descriptor and the path to identify the same regular file, so a link swap during the read is detected.
- It must not exceed **16 KiB** (`MAX_REPOSITORY_WIKI_CONFIG_BYTES = 16 * 1024`). The byte cap is checked both on the file size and again on the bytes actually read.
- It must contain a JSON **object with exactly one field**, `wikiDirectory`, which must be a string. Extra keys, non-objects, arrays, or non-string values are rejected as invalid config rather than ignored.
- The `wikiDirectory` value is normalized through the same directory validator used everywhere else (see below); an invalid directory in config surfaces as a `RepositoryWikiConfigError`.

Config is persisted by `persistRepositoryWikiConfig`, which writes the file atomically. It only writes when the chosen directory is non-default **and** no config already exists; if a config already exists it must already agree with the requested directory (or it is a conflict), and the default `openwiki/` is never written to disk at all.

## Directory validation and normalization

`normalizeRepositoryWikiDirectory` validates and slash-normalizes one repository-relative directory. It enforces a single, portable policy before any path is used:

- **Non-empty**, and no surrounding whitespace (`value.trim()` must equal `value`).
- **No absolute or drive paths**: rejects POSIX-absolute paths, Windows-absolute paths, and `C:`-style drive prefixes (backslashes are converted to `/` first, so `docs\wiki` becomes `docs/wiki`).
- **No control characters** (`/\p{Cc}/u`).
- **No empty, dot, traversal, or whitespace-padded segments**: each segment must be non-empty, not `.` or `..`, and not whitespace-padded.
- **`.git` is reserved**: any segment whose lowercase form is `.git` is rejected.
- Segments are rejoined with `/`, producing a slash-normalized path.

`resolveRepositoryWikiRoot` then resolves the validated directory beneath an absolute repository root and verifies the result **remains below** the repository root — rejecting any input that would resolve to the root itself, a parent (`..`), or an absolute escape. This is the guard that confines a wiki to one repository.

## Physical path safety

Before a wiki is used, `assertRepositoryWikiPathSafe` walks every component of the resolved directory beneath the repository root and rejects **symbolic links** and **non-directory** components anywhere along the path — not only at the leaf. The leaf is reported as "Repository wiki target must be a directory"; an intermediate component is reported as "Repository wiki parent path must be a directory". A synchronous variant `assertRepositoryWikiPathSafeSync` provides the same checks during startup-only reads. This complements the directory-grammar validation: grammar validation rejects unsafe *strings*, path-safety inspection rejects unsafe *filesystem state*.

## Ownership inspection

`inspectRepositoryWikiOwnership` classifies a proposed wiki root without writing, moving, or deleting anything. It returns one of six statuses:

| Status | Meaning |
| --- | --- |
| `absent` | The directory does not exist yet. |
| `empty` | The directory exists and has no entries. |
| `instructions-only` | The directory contains exactly one entry, a regular `INSTRUCTIONS.md` file (no symlink). |
| `managed` | The directory contains at least one OpenWiki ownership marker (see below). |
| `unmanaged` | The directory is non-empty but contains no ownership markers; `entryCount` reports how many entries are present. |
| `unsafe` | A path component is a symlink or non-directory, an `INSTRUCTIONS.md` is a symlink, or an ownership marker is a symlink or has an unexpected file type. |

**Ownership markers** are the files and directories OpenWiki itself writes to prove it manages a tree:

- Regular-file markers: `.last-update.json` and `.page-manifest.json`.
- Directory marker: `.claims`.
- `INSTRUCTIONS.md` is allowed as a regular file only — it is the user-authored repository brief, never a symlink, and on its own yields `instructions-only` rather than `managed`.

A symlinked or wrong-typed marker makes the whole directory `unsafe`, because it could redirect OpenWiki's managed state outside the wiki. Markers, when recognized, are returned in stable sorted order so callers can compare ownership deterministically.

## Unified preparation

`prepareRepositoryWikiLocation` is the single preparation entry point shared by the **native CLI** and **host coding-agent integrations**. It takes a `mode` of `"init"` or `"update"`, an optional `requestedDirectory`, and an optional `dryRun`, and returns a prepared location plus a `configAction` describing what (if anything) it did to config.

Preparation runs the resolution flow, then path-safety, then ownership inspection, and applies the lifecycle rules:

- If the location came from **config**, no config write is needed (`configAction: "none"`).
- If the location is the **default `openwiki/`**, no config write is needed either (`configAction: "none"`) — the default is implicit and never persisted.
- Otherwise (a custom directory chosen by option, not yet in config) it inspects ownership and enforces:
  - **`init`** accepts `absent`, `empty`, `instructions-only`, and `managed` targets, but **refuses `unmanaged`** non-empty directories (to avoid clobbering existing content) and refuses `unsafe` directories. The refusal happens *before* any config is written.
  - **`update`** requires an **existing managed** wiki; it refuses anything that is not `managed` ("not an existing OpenWiki-managed wiki"), so update recovery only re-binds a directory OpenWiki already owns.
- When the directory is custom and not yet configured, preparation calls `persistRepositoryWikiConfig` to write `.openwiki.json` (unless `dryRun` is set, in which case it reports `configAction: "planned"` without writing).

The native CLI calls `prepareRepositoryWikiLocation` for `init`/`update` and falls back to `resolveRepositoryWikiLocation` for other code-mode commands such as `chat`. The host integration session manager calls the same function for both `init` and `update`, and additionally rejects an explicit directory that differs from the directory of an already-active run ("finish it before selecting …").

## The `--wiki-dir` option

The CLI surfaces an explicit directory as `--wiki-dir <dir>` (or `--wiki-dir=<dir>`). Parsing rules:

- It may be specified **only once**.
- It is only valid for **repository code mode**, and only with `--init` or `--update` (`--wiki-dir` with `chat`, or outside code mode, is an error).
- The value is normalized with `normalizeRepositoryWikiDirectory` at parse time, so malformed directories fail before the run starts.

The host coding-agent equivalent is the `wikiDirectory` field of a begin request, normalized the same way and passed to preparation as `requestedDirectory`.

## Canonical page-path policy

Once a directory is chosen, a `RepositoryWikiPaths` instance carries the canonical paths that thread through generation, the agent, integrations, and linking. For a directory `docs/wiki` it exposes:

- `directory` — the slash-normalized repository-relative directory (`docs/wiki`).
- `canonicalRoot` — the repository-root-absolute virtual root (`/docs/wiki`) used by the agent's model-facing filesystem tools.
- `quickstartPage` — `${canonicalRoot}/quickstart.md`, the canonical quickstart page. Init plans **must** include it, update plans **must not** delete it, and it is planned first.
- `instructionsPage` — `${canonicalRoot}/INSTRUCTIONS.md`, the user-authored repository brief.

`RepositoryWikiPaths` also canonicalizes any actual or wiki-relative Markdown page path into a single form: a path may be given relative to the wiki root (`overview.md`), already repository-relative (`docs/wiki/overview.md`), or root-absolute (`/docs/wiki/overview.md`), and all three normalize to `/docs/wiki/overview.md`. Non-Markdown paths, traversal/dot segments, root-absolute paths that escape the wiki root, and the root itself are rejected. The same instance backs containment checks (`.claims` and page prefixes) used by the agent backend and run-state validation, ensuring every page a run touches resolves below one configured `canonicalRoot`.

## Wiki workspaces registry

Cross-repository linking extends directory configuration across wikis. The workspace registry (`wiki-workspaces.json`, stored privately under the OpenWiki home directory) records **named repository wikis** — stable IDs and display names bound to canonical repository roots — plus named workspaces that group them. Each repository's wiki directory is resolved with `resolveRepositoryWikiLocation` when it is registered, so a linked wiki keeps using its configured (or default) directory rather than a hardcoded one. Operations that address another wiki verify the two share a workspace before granting access, keeping cross-wiki reads scoped to explicitly linked groups.

## Related pages

- [CLI reference](cli-reference.md)
- [Configuration](configuration.md)
- [Two modes](../concepts/two-modes.md)
- [Coding-agent integrations](../integrations/coding-agents.md)
- [Repository generation](../workflows/repository-generation.md)
- [Onboarding](../workflows/onboarding.md)
- [Source map](../architecture/source-map.md)
- [Quickstart](../quickstart.md)
