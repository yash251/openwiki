---
type: integration-guide
title: Source Connectors
description: How OpenWiki's built-in source connectors (Custom MCP, Notion, Slack, Gmail/Google, X, Web Search, Hacker News, LangSmith, git-repo) are defined, run under the ConnectorRuntime contract, exposed as agent tools, and how to add a new one.
tags: [connectors, mcp, ingestion, personal-wiki, integrations, security]
sources:
  - id: openwiki-source-8db5c5b61ad96006091c727e
    resource: repo://skills/write-connector/SKILL.md
  - id: openwiki-source-a953060a04ccefcf777de48e
    resource: repo://src/agent/index.ts
  - id: openwiki-source-278e7e180eac811fc1a24f7a
    resource: repo://src/config/constants.ts
  - id: openwiki-source-7d433875b0854d0b8b951be0
    resource: repo://src/config/openwiki-home.ts
  - id: openwiki-source-e1b1c7ce5227300088c98f9d
    resource: repo://src/connectors/http.ts
  - id: openwiki-source-731d0bd0c95a95273e64efa7
    resource: repo://src/connectors/io.ts
  - id: openwiki-source-4853d2e9aa39453f2f504a6a
    resource: repo://src/connectors/mcp-client.ts
  - id: openwiki-source-56829dc66a31b64a36ed8745
    resource: repo://src/connectors/mcp-runtime.ts
  - id: openwiki-source-3632bcf6292cc01fef69c5b7
    resource: repo://src/connectors/registry.ts
  - id: openwiki-source-ebd2b316d3147e7fde3920a4
    resource: repo://src/connectors/sources/git-repo.ts
  - id: openwiki-source-0dd970ab1b5ab5ad763ca199
    resource: repo://src/connectors/sources/gmail.ts
  - id: openwiki-source-e5bd2d88cb8bc284faef6f2e
    resource: repo://src/connectors/sources/hackernews.ts
  - id: openwiki-source-e322f3319b9736ea1a0793af
    resource: repo://src/connectors/sources/langsmith/index.ts
  - id: openwiki-source-9e541d09b8e52185141cdccb
    resource: repo://src/connectors/sources/langsmith/repo-config.ts
  - id: openwiki-source-35df9639b877ace94fd3f3d0
    resource: repo://src/connectors/sources/langsmith/types.ts
  - id: openwiki-source-208e19767098e36e721f4333
    resource: repo://src/connectors/sources/mcp.ts
  - id: openwiki-source-1f94cd80bf448efe6d61d3ea
    resource: repo://src/connectors/sources/slack.ts
  - id: openwiki-source-fb0f16602b9d0cfe87d3c43c
    resource: repo://src/connectors/sources/web-search.ts
  - id: openwiki-source-bdb4edab7b339f62867857bf
    resource: repo://src/connectors/sources/x.ts
  - id: openwiki-source-01c7d07d9800df0261f20efb
    resource: repo://src/connectors/tools.ts
  - id: openwiki-source-d66b21ba71e9866a0b433226
    resource: repo://src/connectors/types.ts
  - id: openwiki-source-85064d6a188fa56bcc282f11
    resource: repo://src/ingestion/code-mode.ts
  - id: openwiki-source-c6189f89b3f67d0cbf87739f
    resource: repo://src/ingestion/ingestion.ts
  - id: openwiki-source-3c86ca0bb7fbb79f2be66a2b
    resource: repo://src/integrations/core/retrieval-tools.ts
  - id: openwiki-source-4072ea10a7d7d1352adfe32c
    resource: repo://src/integrations/pi/openwiki.ts
  - id: openwiki-source-14d4f389b56575bb7afd1310
    resource: repo://src/setup/onboarding.ts
  - id: openwiki-source-3644b45ff9c47926aa74026e
    resource: repo://test/connectors/mcp-client.test.ts
  - id: openwiki-source-f1e0a73e848dccdf387fb34f
    resource: repo://test/connectors/sources/langsmith/repo-config.test.ts
  - id: openwiki-source-a0cec66bd3bed0c13c668ff0
    resource: repo://test/git-repo-connector.test.ts
  - id: openwiki-source-caa199fea0a0f4f89151a0c8
    resource: repo://test/ingest-all-connectors.test.ts
  - id: openwiki-source-dbb4558a2e1f7159813c79c5
    resource: repo://test/x-connector-stream-isolation.test.ts
generated: { by: "openwiki/0.11.0", at: "2026-12-21T08:06:26.761Z" }
verified:
  - by: openwiki/0.11.0
    at: 2026-12-21T08:06:26.761Z
---

# Source Connectors

OpenWiki connectors are built-in TypeScript modules that pull read-only knowledge
from external sources into a per-connector staging area under the OpenWiki home
directory. They are a **personal/local-wiki capability**: a code-mode
(`repository`) run documents a codebase and is deliberately never handed
connector tools, because credentialed external fetches have no place in that
context. Ingestion is deterministic — connectors write raw JSON and manifests
that the agent later inspects — so citations preserve source IDs, timestamps,
URLs, and authors.

Two implementation families exist:

- **MCP-backed connectors** (`custom-mcp`, `notion`) wrap an external read-only
  Model Context Protocol server over HTTP or stdio.
- **Bespoke API connectors** (`git-repo`, `google`/Gmail, `slack`, `x`,
  `web-search`, `hackernews`, `langsmith`) fetch directly from a provider API or
  local filesystem with connector-specific logic.

Related pages: [Source map](../architecture/source-map.md),
[Model providers](../concepts/model-providers.md),
[Personal ingestion](../workflows/personal-ingestion.md),
[Testing overview](../testing/overview.md).

## The ConnectorRuntime contract

Every connector is a `ConnectorRuntime`: a static `ConnectorDefinition`
(`id`, `displayName`, `description`, `backend`, `mode`, `requiredEnv`,
`supportsAgenticDiscovery`) plus an `ingest()` method that returns a
`ConnectorIngestResult` (`status` of `success` / `skipped` / `error`,
`runId`, `rawFiles`, `statePath`, `message`, `warnings`).

```mermaid
flowchart LR
  reg[registry.ts<br/>createConnectorRegistry] --> rt[ConnectorRuntime]
  rt -->|reads| cfg[config.json]
  rt -->|reads/writes| st[state.json]
  rt -->|ingest| raw[raw/<run-id>/*.json]
  rt -->|backend| api[Provider API / MCP server / local git]
```

`ConnectorId` is a closed union of nine ids, and `ConnectorBackend` is one of
`direct-api`, `local-git`, `mcp-http`, or `mcp-stdio`. `mode` marks a connector
as `personal` or `code`; `langsmith` is the only `code`-mode connector and skips
cleanly when invoked without a repo root.

## Connector registry

`createConnectorRegistry()` constructs a fresh map from every `ConnectorId` to
its runtime; the `CONNECTOR_IDS` tuple is the canonical enumeration. Because the
registry is rebuilt on demand, it always reflects the current process
environment.

| id           | displayName            | backend      | requiredEnv                                                   | agentic discovery |
| ------------ | ---------------------- | ------------ | ------------------------------------------------------------- | ----------------- |
| `custom-mcp` | Custom MCP             | `mcp-stdio`  | (none)                                                        | yes               |
| `notion`     | Notion                 | `mcp-stdio`  | `OPENWIKI_NOTION_MCP_ACCESS_TOKEN`                            | yes               |
| `git-repo`   | Local Git repositories | `local-git`  | (none)                                                        | yes               |
| `google`     | Google / Gmail         | `direct-api` | `OPENWIKI_GMAIL_ACCESS_TOKEN`, `OPENWIKI_GMAIL_REFRESH_TOKEN` | no                |
| `slack`      | Slack                  | `direct-api` | `OPENWIKI_SLACK_USER_TOKEN`                                   | no                |
| `x`          | X / Twitter            | `direct-api` | `OPENWIKI_X_ACCESS_TOKEN`                                     | no                |
| `web-search` | Web Search             | `direct-api` | `TAVILY_API_KEY`                                              | no                |
| `hackernews` | Hacker News            | `direct-api` | (none)                                                        | no                |
| `langsmith`  | LangSmith              | `direct-api` | `OPENWIKI_LANGSMITH_API_KEY`                                  | no                |

`getConfiguredConnectorIds()` reports which credentialed connectors have all
their `requiredEnv` present, used purely as a telemetry adoption signal.
`isConnectorId()` validates arbitrary strings against the union.

## State, config, and raw storage

All persistence lives under `~/.openwiki/connectors/<id>/`:

- **config** in `config.json`, merged over a connector-supplied default via
  `readConnectorConfig`; a missing file falls back to the default rather than
  erroring. Config is treated as hand-editable, so `normalizeStringArray` and
  similar coercions defend against scalar/blank/non-string entries.
- **state** in `state.json`, versioned (`version: 1`) with `lastRunAt`,
  optional per-stream `latestIds` cursors, and a `runs` history that
  `updateStateWithRun` prepends to and truncates to the 20 most recent runs.
- **raw dumps** in `raw/<run-id>/<file>.json`, where the run id is an
  ISO timestamp with `:`/`.` replaced by `-`.

All state and raw files are written with owner-only permissions (files `0600`,
directories `0700`) and the connector home is restricted to the current user.
Connector ids are validated with `assertSafeConnectorId`, and raw reads/writes
are constrained inside the connector's `raw/` directory (`resolveConnectorRawPath`
rejects any path that escapes it), so a malicious relative path cannot read or
write outside the staging area.

## Agent tools

`createOpenWikiConnectorTools(outputMode)` returns the connector tool set, and
**returns an empty array for `repository` (code) mode** — this is the boundary
that keeps codebase documentation runs away from credentialed ingestion. In
personal/local-wiki mode it exposes:

- `openwiki_list_connectors` — backends, required env var names (presence only,
  never values), config and raw paths, and readiness.
- `openwiki_list_mcp_tools` / `openwiki_call_mcp_tool` — live MCP discovery and a
  single exact read-only tool call; both accept only `custom-mcp` or `notion`.
- `openwiki_ingest_connector` / `openwiki_ingest_all_connectors` — run
  deterministic ingestion for one or every configured connector (unconfigured
  connectors are skipped). `ingestAllConnectors` runs every connector
  concurrently with `Promise.allSettled` and **isolates per-connector failures**:
  a connector that throws does not discard the results of connectors that
  succeeded — each rejection is converted to an `error` result
  (`ingestFailureResult`) so the agent still sees every outcome.
- `openwiki_list_raw_items` / `openwiki_read_raw_item` — enumerate and read raw
  files, newest run first, capped at 500 KB per read and confined to the
  connector's `raw/` directory.

Secret values are never returned by any tool; env status is reported as presence
only. These connector tools are a **personal/local-wiki** surface only;
`openwiki_ingest_connector` does not include `langsmith` in its enum, because
langsmith is a code-mode connector driven by the code-mode run itself (see
[Code-mode connector driving](#code-mode-connector-driving)), not by the
personal connector tool set.

### Code-mode connector driving

Personal connectors are invoked on demand through the connector tools above, but
code-mode connectors follow a different path. `runCodeModeConnectors(repoRoot,
baseMessage)` in [code-mode.ts](../../src/ingestion/code-mode.ts) runs every
`code`-mode connector for a code-mode agent run and appends each connector's
synthesis guidance to the agent's message. It is the bridge between connector
ingestion and the code-mode generation loop.

The flow:

1. Resolve the repository wiki location (honoring the configurable wiki
   directory) and compute the ingestion **window** from `.last-update.json`'s
   `updatedAt` timestamp via `windowHoursSince` — undefined on the first run
   (or an unparseable timestamp) means "no floor," so the connector bootstraps
   with its most recent traces.
2. Iterate every connector in the registry and skip any whose `mode` is not
   `code`. `langsmith` is currently the only one.
3. Call `connector.ingest({ repoRoot, windowHours })`. Code-mode connectors read
   their committed repo config from `repoRoot`; a repo that has not configured the
   connector skips, so nothing is appended. This is fail-open: a connector that
   **throws** is skipped with a progress line (`… ingestion skipped.`) and never
   allowed to break the update it feeds.
4. For any pull that returns `status: "success"` with raw files, append the
   connector's `createConnectorSynthesisGuidance(connector)` block to the
   message.
5. If no blocks were produced, return the base message unchanged; otherwise join
   them beneath the base message so the unconfigured-repo noop-skip case leaves
   the run untouched.

Because code-mode connectors feed the repository's own documentation run, the
synthesis guidance is written into the agent message rather than surfaced as a
tool — the run already happened and the agent is told to inspect its dump, not to
re-ingest. The langsmith guidance instructs the agent to aggregate the
potentially large dump, treat the anomaly-weighted sample with the right
interpretation (bucket counts are a biased sample, not fleet rates), ground every
finding in actually-read source, and never copy raw run inputs/outputs into the
committed wiki.

### Retrieval tool surface

Distinct from connector ingestion is the read-only **retrieval tool surface**
that lets a coding agent search an existing repository wiki without a model call
or generation run. `createRetrievalTools()` in
[retrieval-tools.ts](../../src/integrations/core/retrieval-tools.ts) defines four
protocol tools: `openwiki_list_workspaces`, `openwiki_list_wikis`,
`openwiki_search`, and `openwiki_read`. These are workspace- and wiki-aware
(via [wiki-workspaces.ts](../../src/linking/wiki-workspaces.ts)): a search resolves the
current repository's wiki, applies any automatic workspace selection, and — when
workspaces remain ambiguous — returns `status=workspace_required` with choices so
the agent can ask the user and retry with an explicit workspace. Errors map to
bounded `HostIntegrationError` categories (`invalid_input` / `invalid_state`).
This retrieval surface is what hosts like the Pi extension expose alongside the
generation lifecycle tools (see [Coding-Agent Integrations](coding-agents.md)):
`openwiki.ts` registers the four retrieval tools plus the six page-job lifecycle
tools with Pi, bridging each call over stdio MCP to the OpenWiki CLI.

## MCP-backed connectors

`createMcpConnector` builds both `custom-mcp` and `notion` from a shared runtime.
Their config (`McpConnectorConfig`) carries `enabled`, a `transport` (HTTP or
stdio), optional `allowedTools`, and optional `readOnlyOperations`. Disk config
is the base and an ingest-time `connectorConfig` override wins field-by-field.

`ingest()` behavior:

- not `enabled` → `skipped` with guidance to configure the transport;
- missing `transport`/`readOnlyOperations` → `error`;
- `readOnlyOperations` empty → lists MCP tools and returns `skipped` (never
  guesses operations);
- otherwise executes the configured read-only operations and returns `success`.

### Read-only enforcement

The MCP runtime enforces a read-only posture at the tool-call boundary
(`getToolCallPolicy`). A tool is allowed only if it is in the connector's
`allowedTools`, **or** carries an MCP `readOnlyHint: true` annotation, **or**
(for `notion` only) is served by the hosted `https://mcp.notion.com/mcp`
endpoint and its name/description matches read-only verbs. Anything else is
rejected. `openwiki_call_mcp_tool` additionally rejects any tool name not
returned by a live `tools/list`.

### MCP client transport and safety

The MCP client speaks JSON-RPC 2.0 over stdio (spawned child process, no shell)
or HTTP. Key safeguards:

- HTTP URLs must be `https`, except `http` to localhost.
- HTTP headers must reference credentials as `${ENV_VAR}` and never carry a
  literal secret; template refs resolve from `process.env` or, for OAuth
  access-token env keys, through the OAuth token layer. Resolution treats an env
  var explicitly set to an empty string (`""`) as **present**, not missing —
  only a truly undefined variable (`typeof undefined`) throws the
  `… is required for MCP connector ingestion.` error. This empty-string-is-present
  rule mirrors `buildChildEnv`'s `typeof value === "string"` check for base env
  vars, so an explicitly-blank credential is passed through rather than rejected.
- `tools/list` is fully paginated but bounded twice (a repeated cursor and a
  100-page cap) so a misbehaving server cannot hang discovery.
- stdio commands and args are validated against control characters, requests
  time out (60s per JSON-RPC call), and the child is killed on close.
- Persisted transports are sanitized (`sanitizeMcpTransport` masks `${ENV}`
  references) before being written into raw dumps.

## Bespoke API connectors

- **git-repo** (`local-git`, no env): reads configured local clones and writes
  compact per-repo manifests (branch, HEAD, recent commits, status, changed
  files); the local repo remains the source of truth. It is incremental: each run
  records every repo's HEAD as a `latestIds` cursor in state, and the next run
  diffs against that recorded head to describe what landed since. A repo with an
  unsafe id is skipped. `createRepoManifest` resolves a usable previous head via
  `resolveReachableHead`, which verifies the recorded commit is still reachable
  (`git rev-parse --verify ...^{commit}`) before diffing against it. When
  `previousHead` is undefined (first run), equals the current head (nothing new),
  or is no longer reachable (history rewritten or a force-push made the recorded
  commit disappear), the manifest falls back to the working-tree diff
  (`git diff --name-status HEAD`) rather than failing, so the manifest still
  reflects local, uncommitted work.
- **google / Gmail** (`direct-api`): fetches recent messages from the Gmail API
  using OAuth access + refresh tokens.
- **slack** (`direct-api`): fetches conversations, recent messages, and assistant
  search context with a Slack user token; supports `recent_messages`,
  `my_messages_search`, and `assistant_search` streams.
- **x / Twitter** (`direct-api`): fetches home timeline, user posts, mentions,
  list posts, and bookmarks via X API v2 with an OAuth access token. Each stream
  (and each list within `list_posts`) is **isolated per run**: a failure on one
  stream — e.g. a 429 on `mentions` — records a warning and moves on instead of
  aborting the whole run. Already-fetched dumps are kept, other streams keep
  going, and state is still written so every successful stream's `since_id`
  cursor advances. If at least one dump was produced the run status is `success`;
  if nothing fetched and any stream failed it is `error` (not a benign `skipped`).
- **web-search** (`direct-api`): runs Tavily searches via the LangChain Tavily
  integration; enabled by default but produces nothing without configured
  queries.
- **hackernews** (`direct-api`, no env): pulls public HN feeds and Algolia search
  results with no credentials.
- **langsmith** (`direct-api`, `code` mode): the only code-mode connector. It
  pulls recent LangSmith traces via the official SDK, reads its workspaces and
  projects from a **committed repo config** (see [LangSmith repo
  config](#langsmith-repo-config)), requires a `repoRoot`, and builds an
  anomaly-weighted sample (errors first, then latency outliers) capped at 20
  traces. Per-workspace/per-project failures degrade to warnings rather than
  failing the run. Unlike the personal connectors above, langsmith is never
  exposed through the personal connector tools — code-mode connectors are driven
  by [runCodeModeConnectors](#code-mode-connector-driving) during a code-mode
  run, not by `openwiki_ingest_connector`.

### LangSmith repo config

LangSmith is the one connector whose configuration is **committed to the
repository** rather than living under `~/.openwiki/connectors/`, so CI and every
teammate document the same workspaces and projects. The config file is
`.langsmith.json`, written inside the repository's configured wiki directory
(`openwiki/` by default, configurable via `.openwiki.json`'s `wikiDirectory`
field — see [Code vs Personal Modes](../concepts/two-modes.md)). Its path is
resolved by `getLangSmithRepoConfigPath(repoRoot, wikiDirectory)` against the
same configurable wiki root the rest of the wiki uses, and both read and write
reject a symlinked wiki path via `assertRepositoryWikiPathSafe`.

`LangSmithRepoConfig` is a single `workspaces` array. Each workspace carries:

- `apiKeyEnv` — the **name** of the env var holding this workspace's API key
  (the key itself is never committed). A LangSmith key is workspace- and
  region-bound, so cross-region documentation needs one entry per workspace,
  each naming its own key.
- `projects` — the LangSmith project (tracing session) names to document; one
  entry is one source. Only the `name` field is kept; extra keys on a project
  entry are dropped.
- `apiBaseUrl` (optional) — a non-default API host for EU/APAC workspaces;
  omitted for the default host `https://api.smith.langchain.com`.

Because this config is committed and the base URL receives the user's API key in
an Authorization header, both mutable fields are constrained by allowlists that
defend against a malicious PR:

- `sanitizeLangSmithApiBaseUrl` returns the URL origin only when it is `https`,
  carries no embedded credentials, and targets an **official LangSmith host**
  (`api.smith.langchain.com`, `eu.api.smith.langchain.com`,
  `apac.api.smith.langchain.com`); otherwise it returns `undefined` so the
  workspace falls back to the default host. This prevents a committed config from
  pointing the key-bearing client at an arbitrary host (SSRF or key
  exfiltration).
- `sanitizeLangSmithApiKeyEnv` returns the name only when it matches the
  OpenWiki LangSmith namespace
  `OPENWIKI_LANGSMITH_API_KEY(_[A-Z0-9]+)?`; otherwise `undefined` so the
  workspace is dropped. This prevents a committed config from naming an
  unrelated secret (e.g. `AWS_SECRET_ACCESS_KEY`) and sending its value to the
  LangSmith host.

`parseLangSmithRepoConfig` drops any workspace that fails an allowlist
(`apiKeyEnv` or `apiBaseUrl`) or a shape check rather than failing the whole
config, and copies only known fields so unexpected or prototype-polluting keys
never take effect. `readLangSmithRepoConfig` returns `undefined` when the file is
absent or malformed (unparseable JSON), so an unconfigured repo skips cleanly.

At the use boundary the connector re-validates `apiBaseUrl` and `apiKeyEnv`
before handing them to the SDK client, since the API key rides along in an
Authorization header. A workspace whose named key env var is unset produces a
warning (fail-open) so the other workspaces still succeed; a bad project name or
fetch error becomes a per-project warning rather than aborting the run.

### Resilient fetching

All direct-API connectors and the HTTP MCP client fetch through
`fetchWithResilience`, which adds a per-attempt timeout (default 30s) and bounded
exponential backoff with full jitter on 429/5xx and network errors, honoring a
`Retry-After` header within a cap. Auth failures (401/403) and other 4xx are
returned unchanged so callers (e.g. Gmail) can trigger a token refresh instead of
retrying.

## Adding a connector

Follow `/skills/write-connector/SKILL.md` (read it with `limit=1000`). The short
version:

1. **Prefer `custom-mcp`** for any source that already exposes a read-only MCP
   server — configure `~/.openwiki/connectors/custom-mcp/config.json` instead of
   adding a new `ConnectorId`. Add a dedicated built-in connector only when you
   need provider-specific auth, scoping, or deterministic API pulls MCP cannot
   express.
2. Register the connector across the codebase: add the id to
   `src/connectors/types.ts` and `src/connectors/registry.ts`, add a case to
   `createConnectorSynthesisGuidance()` in `src/ingestion/ingestion.ts`, extend
   the `connectorId` schema enums in `src/connectors/tools.ts`, and (for personal
   connectors) `isKnownConnectorId()` in `src/setup/onboarding.ts`. Implement
   `src/connectors/sources/<connector>.ts` exposing a `ConnectorRuntime`.
3. Write raw dumps under `raw/<run-id>/`, state in `state.json`, config in
   `config.json`; keep secrets in `~/.openwiki/.env` and reference them only by
   env var name.
4. Never read, log, return, or hardcode secret values; validate ids and paths;
   store cursors/hashes for incremental sources; treat any wrapped MCP server as
   read-only.
5. Add tests, then tell the user which files changed, which env vars to set,
   which config to create, how to run `openwiki personal --update`, and which
   provider scopes are required.
