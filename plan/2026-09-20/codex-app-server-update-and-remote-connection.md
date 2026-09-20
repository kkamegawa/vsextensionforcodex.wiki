# Codex App Server Update and Remote Connection

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/Codex-App-Server-Update-and-Remote-Connection_ja)

## Summary

Update the Visual Studio extension's Codex App Server integration while preserving local stdio as the default. The work adds secure, explicitly enabled WebSocket connections to already running servers, reconnect and history recovery, exact server-request routing, richer approval and MCP interaction, and the app-server capabilities needed for daily use.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #149](https://github.com/kkamegawa/vsextensionforcodex/issues/149) |
| Phase 1 | [Issue #150](https://github.com/kkamegawa/vsextensionforcodex/issues/150) |
| Phase 2 | [Issue #151](https://github.com/kkamegawa/vsextensionforcodex/issues/151) |
| Phase 3 | [Issue #152](https://github.com/kkamegawa/vsextensionforcodex/issues/152) |
| Phase 4 | [Issue #153](https://github.com/kkamegawa/vsextensionforcodex/issues/153) |
| Phase 5 | [Issue #154](https://github.com/kkamegawa/vsextensionforcodex/issues/154) |
| Phase 6 | [Issue #155](https://github.com/kkamegawa/vsextensionforcodex/issues/155) |
| Phase 7 | [Issue #156](https://github.com/kkamegawa/vsextensionforcodex/issues/156) |

## Background

The current client already uses `codex app-server`, but it assumes local stdio, has incomplete recovery after transport loss, and can route an unknown server request through the generic approval path. Current App Server versions also expose richer question, permission, MCP, history, model, and shell APIs that need explicit contracts and trust boundaries.

## Design

- Keep local stdio and child-process ownership as the default.
- Add an explicitly enabled authenticated `wss` connection to an externally managed server; plain `ws` is restricted to loopback and certificate validation cannot be disabled.
- Represent local and server roots separately and map paths component by component. Do not synchronize files.
- Partition caches and session state by connection, account, and working root.
- Track connection generations and thread, turn, and item identities so stale notifications cannot revive completed work.
- Reject unknown server requests rather than treating them as approvals. Model questions, permission subsets, and MCP form/URL requests as separate interaction types.

## Implementation phases

1. Update the CLI 0.154.0 contract baseline, schema metadata, capability probes, request routing, and turn-state handling.
2. Add secure WebSocket transport, authentication, health distinction, and bounded reconnect.
3. Add local/server root mapping and connection-scoped state isolation.
4. Preserve in-memory drafts, reconnect, and page thread history without replaying uncertain mutations.
5. Add asynchronous questions, scoped permission grants, MCP forms, and browser-based MCP authentication.
6. Add plan/status/artifact rendering, model capabilities, explicit shell execution with timeout, and local Windows sandbox setup status.
7. Run contract, race, transport, path, interaction, UI accessibility, build, VSIX, and Experimental Instance validation.

## Verification

Validate standard and experimental schemas against the pinned CLI, test notification/response races and stale connection generations, exercise authenticated local and remote transports, test Windows/POSIX root boundaries and unmappable attachments, verify safe secret handling for interaction dialogs, run Core/UI tests and zero-warning Release builds, inspect the VSIX, and check the tool window in Light, Dark, and High Contrast themes.

## Deferred

Daemon and worktree lifecycle, conversation pin/archive/rename, voice or Realtime, dynamic tools, ExternalMessage, plugin/agent configuration import, and attestation remain separate plans until their product and trust boundaries are defined.
