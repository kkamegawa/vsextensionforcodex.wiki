# Codex App Server 0.163.0 Support, Read State, and MXC Opt-out

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-163-support_ja)

## Summary

Upgrade the Visual Studio extension to Codex App Server 0.163.0 while keeping 0.162.1 and 0.159.1 as independent regression baselines. Add experimental-only, explicit thread read-state controls, make history refresh failure-safe, preserve JSON-RPC conflict details, and add an accurate local MXC opt-out.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #217](https://github.com/kkamegawa/vsextensionforcodex/issues/217) |
| Sub-issue | [Issue #218 — Contract matrix and multi-baseline schema validation](https://github.com/kkamegawa/vsextensionforcodex/issues/218) |
| Sub-issue | [Issue #219 — Bounded JSON-RPC error data](https://github.com/kkamegawa/vsextensionforcodex/issues/219) |
| Sub-issue | [Issue #220 — Experimental thread read-state synchronization](https://github.com/kkamegawa/vsextensionforcodex/issues/220) |
| Sub-issue | [Issue #221 — Read-state UI and failure-safe history](https://github.com/kkamegawa/vsextensionforcodex/issues/221) |
| Sub-issue | [Issue #222 — MXC diagnostics and local opt-out](https://github.com/kkamegawa/vsextensionforcodex/issues/222) |
| Sub-issue | [Issue #223 — Integration validation and bilingual documentation](https://github.com/kkamegawa/vsextensionforcodex/issues/223) |

## Background

The 0.163.0 upgrade adds experimental read-state fields and operations. These APIs remain unavailable unless the connection enables experimental APIs, whose default stays disabled. A visible or active conversation must remain unread after a new response; only a user's explicit action changes its read state.

The earlier plan review also found two protocol and compatibility gaps. JSON-RPC error.data carries the latest read state when an update conflicts, so the Protocol layer must preserve that bounded data through both transports. Separately, allowedWindowsSandboxImplementations describes legacy sandbox backends and cannot determine whether MXC is allowed. The extension must remove that inference before adding an opt-out.

## Design

The contract manifest moves to schema version 2 and names the target release, both regression releases, release assets, hashes, per-version stable and experimental method sets, and baseline-specific differences. Generate the 0.162.1 and 0.163.0 stable and experimental schemas from their official assets. Keep the existing 0.159.1 baseline; do not assign a version to unversioned root schemas. Cache metadata and evidence format versions remain independent from the contract-manifest version.

The Protocol exception exposes optional ErrorData separately from Exception.Data. It retains a cloned JSON value only up to 16 KiB, carries it through stdio and WebSocket response handling, and never logs or forwards raw error data. The Worker recognizes a conflict only when code is -32600 and reason is readStateConflict. It validates embedded state and refetches thread/read if the state is missing or invalid.

Worker contract v25 adds read-state data, owner-scoped update requests and results, and generation-stamped notifications. The UI distinguishes five states:

| State | UI behavior |
|---|---|
| Read | No unread marker; explicit mark-unread action is available. |
| Unread | Show the unread marker; explicit mark-read action is available. |
| Ineligible | No marker or action for a row omitted from a valid map. |
| Unavailable | No marker; explain that the connection or state does not support the feature. |
| Malformed | No marker; disable that row's operation and show a state explanation when selected. |

Read-state data is queried after start, resume, and fork. Opening history and an explicit refresh use thread/list. The extension does not poll or subscribe to every conversation. Updates use the revision actually shown to the user, treat it as opaque, serialize same-thread writes, and never retry automatically. A conflict refreshes the latest state and asks the user to act again. Owner, connection, request, and selection generations reject stale results, including A-to-B-to-A selection changes. A response/notification race triggers a refresh rather than revision ordering.

History rows use observable Remote UI view models. Replacing or updating rows preserves selection by thread ID, and a read-state-only update does not reload conversation history. Refresh replaces the list only after a complete successful response. Pagination validates both current ownership and response ownership, suppresses duplicate requests, deduplicates thread IDs, and preserves the existing list, selection, and cursor on error. Missing-thread work is cancelled only after a complete same-owner list succeeds.

MXC opt-out adds a local-only setting that passes -c windows.allow_mxc=false. The existing initialize userAgent parser checks the CLI version before initialized is sent; no separate --version process is started. If the opt-out is selected and the local CLI is older than 0.163.0 or its version is unknown, the connection ends before Ready. config/read.windows.allow_mxc is optional diagnostic data; missing means unknown, and the extension does not infer windows.require_mxc or which sandbox backend a command used. Explicit MXC conflicts are explained using sanitized CLI errors.

The upstream contracts are documented in the [thread read-state specification](https://github.com/openai/codex/blob/rust-v0.163.0/codex-rs/app-server/README.md#thread-read-state-experimental) and the [Windows sandbox specification](https://github.com/openai/codex/blob/rust-v0.163.0/codex-rs/app-server/README.md).

## Implementation phases

1. Update the versioned contract manifest, schema assets, cache tools, and multi-baseline verification. Preserve separate regression differences for 0.162.1 and 0.159.1.
2. Preserve bounded JSON-RPC error data on both transports and add exact conflict recognition.
3. Upgrade Worker contracts and read-state synchronization, including owner and generation guards.
4. Add observable history rows, explicit read/unread actions, and failure-safe list refresh and pagination.
5. Correct MXC diagnostics, add the local opt-out, and gate Ready on the initialize version result.
6. Run integration checks, verify the Experimental Instance UI, and finish English/Japanese design, plan, implementation, and task records.

## Verification

- Generate, cache, compare, and validate stable and experimental contracts for 0.159.1, 0.162.1, and 0.163.0. Report each target-versus-baseline comparison separately.
- Test Protocol error data over stdio and WebSocket, including generic -32600, malformed payloads, and values over 16 KiB.
- Cover all five read-state cases, disabled experimental APIs, old servers, conflicts, malformed states, response/notification races, owner changes, A-to-B-to-A selection, and a visible conversation becoming unread after a response.
- Verify list errors preserve current rows, selection, and cursor; stale-owner results are rejected; partial lists do not cancel work.
- Verify MXC opt-out and explicit-MXC combinations, unknown versions and diagnostics, and legacy allow-lists without mxc.
- Run Core, UI, and Fake tests plus Debug and Release builds with zero warnings. Check steer/turn-completion races and cold-resume permission restoration.
- Test MCP resolution through the existing serverRequest/resolved path. Do not require the new core abandonment event to reach the App Server client; record the live notification limitation and retain timeout/disconnect cleanup behavior.
- Review Experimental Instance screenshots across themes and narrow widths; verify keyboard and screen-reader access.