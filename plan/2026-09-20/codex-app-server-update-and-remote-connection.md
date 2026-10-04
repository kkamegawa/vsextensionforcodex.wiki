# Codex App Server Update and Remote Connection

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-app-server-update-and-remote-connection_ja)

> Approved plan recorded on 2026-09-20. Implementation is tracked by parent Issue [#149](https://github.com/kkamegawa/vsextensionforcodex/issues/149) and seven child Issues.
>
> Amended on 2026-09-30: the target contract is Codex CLI 0.159.1 with 0.155.1 as the regression baseline, because Codex delivers its model catalog per client version (for example, `gpt-6.1-sol` appears only from 0.159.1). The remote connection ships as a Preview until the Phase 2 and Phase 3 items are complete.
>
> Amended on 2026-10-04: remote mode stays Preview until Phase 4 is complete and the upstream WebSocket transport is no longer experimental. Phase 3 delivers the shared mapper, physical boundary, and owner partition; consumers that do not exist yet are delivered by Phase 4 and Phase 6 (see Phase 3).
>
> Amended on 2026-10-04: Phase 4 is transient-loss recovery only, with a maximum of five automatic attempts. Because owner continuity cannot be proven after reconnect, the prior draft/settings snapshot is quarantined in memory and requires explicit connection/profile confirmation, conversation selection, then restore or discard. History is read-only and paged until the user explicitly joins the selected current-owner thread. Current Worker contract v18 advances atomically to v19 for Phase 4; Phase 5 takes the next available version after v19. Attachment notifications invalidate identity state and bounded list results provide payloads; Phase 4 keeps them as inert bounded metadata and does not implement stored-attachment actions owned by Phase 6/#155.

## Summary

Update the Visual Studio extension's existing C# integration with `codex app-server` for the CLI 0.159.1 contract and add secure, explicitly enabled connections to an already running remote App Server. Local stdio remains the default. The work includes exact request dispatch, event-order safety, remote transport, root mapping and authentication-principal isolation, reconnect and history recovery, stored thread attachments, asynchronous questions and scoped permissions, native user verification, MCP interaction and authentication recovery, daily-use events, shell execution, typed artifacts, Windows sandbox status, and integrated release validation.

## Background and decisions

The extension already uses `codex app-server`, so migration from the deprecated MCP Server is not required. Python SDK changes such as `.params` and `HookMetadata.root` do not directly affect this C# repository. Event order, history reads, request shapes, capability behavior, and error handling do affect it and must be validated against the App Server contract.

The approved operating model is:

- Keep **Extension → local Worker**. The Worker selects local stdio or WebSocket and shares JSON-RPC dispatch, limits, pending-request cleanup, and shutdown behavior across transports.
- Local stdio remains the default and owns its child process.
- A remote profile connects to an already running server. Server startup, update, SSH/tunnel management, and file synchronization remain external responsibilities.
- Remote transport is explicit because upstream WebSocket support is experimental.
- The Visual Studio host and remote server already expose the same working tree. A configured local root maps to a configured server root; the extension does not synchronize files.
- `wss` is used for remote hosts. Plain `ws` is restricted to loopback. Authentication reads a bearer token from a file, and certificate validation cannot be disabled.

## Priority and tracking

| Priority | Area | Tracking |
|---|---|---|
| Critical | Exact request dispatch; unknown requests must not fall through to generic approval | [#150](https://github.com/kkamegawa/vsextensionforcodex/issues/150) |
| Critical | Connection-generation and turn-order races | [#150](https://github.com/kkamegawa/vsextensionforcodex/issues/150) |
| High | CLI 0.159.1 target schema, 0.155.1 regression comparison, initialization metadata, capability declaration and detection | [#150](https://github.com/kkamegawa/vsextensionforcodex/issues/150) |
| High | Secure remote connection, connection ownership, diagnostics, and read-only retry | [#151](https://github.com/kkamegawa/vsextensionforcodex/issues/151) |
| High | Local/server path mapping and connection/account/authentication-principal/root state partitioning | [#152](https://github.com/kkamegawa/vsextensionforcodex/issues/152) |
| High | Reconnect, draft retention, paged history and attachment recovery, and uncertain-mutation handling | [#153](https://github.com/kkamegawa/vsextensionforcodex/issues/153) |
| High | Asynchronous questions, partial permissions, native user verification, MCP forms/authentication revocation, and secret input | [#154](https://github.com/kkamegawa/vsextensionforcodex/issues/154) |
| High | Plan/thread/config/model/MCP state, stored attachment operations, and typed artifact presentation | [#155](https://github.com/kkamegawa/vsextensionforcodex/issues/155) |
| Medium | Model modalities, reasoning levels, explicit shell execution, and independent timeouts | [#155](https://github.com/kkamegawa/vsextensionforcodex/issues/155) |
| Medium | Local Windows sandbox setup status and mapped image/file actions | [#155](https://github.com/kkamegawa/vsextensionforcodex/issues/155) |
| Release gate | Contract, race, recovery, remote, interaction, UI, build, package, and Experimental Instance evidence | [#156](https://github.com/kkamegawa/vsextensionforcodex/issues/156) |

## Architecture and security invariants

- Treat every App Server message as untrusted input. Sanitize displayed text, redact logs, and bound text, arrays, history pages, command output, and image previews.
- Route destructive operations through the existing approval policy.
- Determine feature support from implemented client capabilities, the known contract, read-only API results, and `-32601`. Do not call a mutating API merely to probe support.
- Never automatically resend user input, approval answers, MCP submissions, shell commands, or other mutations when delivery is uncertain.
- Partition connection/WebSocket state, skills, models, usage, approval records, selected conversation, drafts, attachments, and recovered history by connection profile, account, authentication principal, and working root.
- When the account or authentication principal changes, invalidate the previous owner's remote session, pending requests, WebSocket state, model catalog, caches, and late events before making the new principal active.
- Remote sandbox policy is enforced by the remote server. Local protected-directory checks do not claim to secure the remote host.
- Preserve existing ADR decisions for cache boundaries, approval semantics, and inherited/persistent/next-turn settings. Record any required change before implementation.
- Never persist bearer-token contents in settings, Remote UI, transcripts, logs, diagnostics, telemetry, or crash text.

## Phase 1 — Protocol contract and transport core

Tracking: [#150](https://github.com/kkamegawa/vsextensionforcodex/issues/150)

### Contract and schema baseline

- Pin **CLI 0.159.1 stable** as the target contract. Keep **CLI 0.155.1 stable** as the regression comparison source; do not treat a local alpha schema as either stable contract.
- Generate standard and experimental schemas separately for both 0.155.1 and 0.159.1 and compare them structurally.
- Store CLI version and generation options in schema-cache metadata. Regenerate when either differs instead of accepting any existing file as a valid cache hit.
- Keep generated schema output out of Git.
- Add contract tests for every used method, required field, enum, nullable field, unknown item, additional field, and invalid payload, including every observed 0.155.1-to-0.159.1 difference.

### Initialization and capability detection

- Preserve initialization metadata such as the server platform family/OS.
- Do not assume `initialize` returns a universal server-capability list.
- Advertise only client capabilities implemented end to end.
- Combine declared capability, known contract, read-only results, and `-32601` to determine support.
- Do not invoke a change-producing method to test availability.

### Request dispatch and lifecycle ordering

- Dispatch server requests by exact method name and expected payload shape.
- Return a protocol-appropriate error or defined refusal for unsupported requests. Never route an unknown request through generic approval or an existing grant.
- Track state by connection generation, thread ID, turn ID, item ID, and server-request ID.
- Absorb `turn/start` response versus `turn/completed`/`turn/started` notification reordering.
- On connection close, deterministically cancel or complete outstanding client and server requests.
- Ignore every late response, notification, or resolved event from an older connection generation.

### Issue #150 implementation plan (approved 2026-09-22)

- Keep a tracked contract manifest for the official stable CLI 0.155.1 regression source and 0.159.1 target, including the Windows x64 release asset digests and the stable/experimental generation surfaces.
- Cache generated schemas under `schemas/<version>/<surface>` only when CLI version, surface, generator arguments, metadata format, and sentinel all match. Generate into a temporary sibling and replace the cache atomically; generated schemas and comparison reports remain outside Git.
- In CI, download the two pinned official release assets, verify SHA-256, generate the four schema sets, and compare normalized methods, required members, types/nullability, enums, and `additionalProperties` behavior. The expected 0.159.1 additions include thread attachment methods/notification and nullable feedback prompt hash on the stable surface, plus `userVerification/cancel` and `memory/status` on the experimental surface.
- Preserve `codexHome`, platform family, platform OS, and user agent as Worker-only initialization metadata. Continue declaring only the implemented `experimentalApi` client capability; do not add Remote UI state or change Worker contract v16.
- Replace heuristic server-request recognition with exact method dispatch and per-method shape validation. Return `-32601` for unknown methods and `-32602` for malformed known requests. Safely log and ignore unknown notifications instead of projecting them into transcript or approval state.
- Bind outbound calls, callbacks, pending approval/input work, unsupported-method knowledge, and turn state to a connection-generation context. Retire old handlers and pending work on replacement or close, and ignore every old-generation result before it can mutate current state.
- Reduce turn lifecycle events by generation, thread ID, and turn ID so completion-before-start-response, late start, duplicate completion, and unrelated-thread events cannot revive or clear the current turn incorrectly.
- Verify cache invalidation and structural differences, every used wire shape, unknown/invalid payload behavior, connection-close cleanup, stale-generation events, and representative CLI 0.159.1 stdio traffic. Require focused Core tests, zero-warning Protocol/Worker Release builds, the full Core suite, and `git diff --check`.

## Phase 2 — Secure remote connection

Tracking: [#151](https://github.com/kkamegawa/vsextensionforcodex/issues/151)

### Transport and profile model

- Keep the local Worker architecture and select stdio or WebSocket inside the Worker.
- Share JSON-RPC dispatch, message limits, cancellation, pending-request completion, and shutdown behavior across transports.
- Store profile display name, endpoint, token-file path, local root, server root, enabled state, and selected profile.
- Read token contents only inside the Worker at connection time.

### Endpoint and ownership policy

- Accept `wss` for remote endpoints; accept plain `ws` only for loopback.
- Attach bearer authentication at the WebSocket handshake without logging authentication data.
- Do not expose a certificate-validation bypass.
- Local profiles own child-process restart. Remote profiles close only the connection and present the operation as reconnect.
- Serialize connect, reconnect, and close so only one connection generation becomes active.

### Diagnostics and retry

- Use health endpoints for diagnosis only; a successful health response does not prove JSON-RPC or a feature is available.
- Distinguish local process status from remote connection status.
- Apply bounded exponential backoff with jitter only to explicitly idempotent/read-only RPC after overload (`-32001`).
- Never retry a mutation automatically.

## Phase 3 — Path mapping and state isolation

Tracking: [#152](https://github.com/kkamegawa/vsextensionforcodex/issues/152)

### Path domains and mapping

- Represent local paths and server paths as different types.
- Map normalized roots component by component. A root such as `C:\repo` must not match `C:\repo2`.
- Define Windows/POSIX separators, case rules, root equality, `.`/`..`, long paths, Unicode, drives/shares, and symlink/junction behavior.
- Use one mapping service for working directory, IDE context, attachments, `localImage`, changed-file links, file artifacts, and local open/reveal actions.
- Reject an unmappable attachment before send and show an actionable reason.
- Never open a server path directly as a local file.

### Server-owned identifiers and state keys

- Keep skill paths as server-provided identity. Do not require them to exist on the Visual Studio host.
- Partition skill cache, model catalog, usage, approval grants/audit, selected conversation, drafts, attachments, history, and WebSocket/session state by connection, account, authentication principal, and working root.
- Switch or clear selected state deterministically when endpoint, account, authentication principal, or root changes.
- Bind each active connection generation and outbound result to the captured authentication principal. On account switch, logout, or owner change, close or invalidate the old remote session and discard its pending responses, cached WebSocket state, model catalog, and notifications.
- Treat remote sandbox enforcement as a remote-server responsibility.

### Scope boundary and account change (amended 2026-10-04)

- Changed-file links, file artifacts, image preview, and open/reveal are delivered by Phase 6 ([Issue #155](https://github.com/kkamegawa/vsextensionforcodex/issues/155)); stored attachments, recovered history, and drafts by Phase 4 ([Issue #153](https://github.com/kkamegawa/vsextensionforcodex/issues/153)). They must use the Phase 3 mapper, boundary, and owner partition.
- A logout or sign-in started by the current owner retires the old owner and then connects a new owner automatically without replay. Other account notifications reread the account; only a changed account fingerprint retires the owner and requires an explicit reconnect.
- Detailed follow-up plan: [Path Mapping and Owner State Isolation — Issue #152](https://github.com/kkamegawa/vsextensionforcodex/wiki/path-state-isolation).

## Phase 4 — Reconnect and history recovery

Tracking: [#153](https://github.com/kkamegawa/vsextensionforcodex/issues/153)

Detailed design: [English](https://github.com/kkamegawa/vsextensionforcodex/wiki/connection-history-recovery) / [日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/connection-history-recovery_ja). Current implementation is contract v18; this phase targets v19 and remains unimplemented.

### Connection recovery and quarantined drafts

- One Extension-owned coordinator survives Worker death and schedules a single recovery episode. Retire a dead or disconnected Bridge, including a stale non-null RPC proxy, before recreating it. Each Worker connection attempt uses the existing transition gate; callbacks enqueue loss signals and return without awaiting recovery.
- Recover only transient Worker/child-process exit, transport loss, silent peer, or unexpected server close. Authentication, TLS/certificate, profile/settings/root, known owner changes, and cancellation stop automatic attempts. Preserve #152's separate owner-initiated sign-in/sign-out connection lifecycle. Remote recovery reconnects the socket; the external server remains externally managed.
- Make at most five attempts, with waits before successive attempts of 0, 1, 2, 4, and 8 seconds and ±20% jitter on nonzero waits. Each attempt is limited to 45 seconds and the whole episode to five minutes. Serialize manual operations and show a stable manual-reconnect action after exhaustion. Re-read the token file for each eligible remote attempt; rotation alone never starts recovery.
- Distinguish Reconnecting, confirmation required, Synchronizing history, history-only viewing, and manual reconnect required. Before clearing active owner state, freeze the old draft's text, attachment references, skill, and next-turn model/reasoning/speed/personality settings in isolated Extension memory. Keep it unchanged across retries and only while the VS surface lives.
- Initialize the new connection, refresh the current owner's thread list, and require target review plus current-owner conversation selection before explicit Restore or Discard. Restore copies into the composer only; Send is separate. Revalidate attachment mapping/physical boundaries and model/skill/settings catalogs. Never carry approvals, caches, credentials, pending server requests, or secret proofs into the new owner. Add no disk persistence.

### Read-only history and attachment reconciliation

- Read thread/read with includeTurns=false, the latest 50 turn summaries using thread/turns/list with sortDirection=desc and itemsView=summary, and the latest 100 thread items using thread/items/list with sortDirection=desc. Load older pages and per-turn detail explicitly with returned string cursors. The 0.159.1 structured exclusive item anchor requires turnId and a known item boundary; the 0.155.1 regression path uses strings.
- Merge pages and buffered notifications by owner, connection generation, thread, turn, and item IDs. Completed item data takes precedence over deltas; duplicates and late deltas cannot roll display back. Keep a moving window of at most 1,000 items/16 MiB displayed text. Cap notifications at 1,024 events/8 MiB; overflow visibly fails synchronization and offers explicit read-only resynchronization.
- Keep viewing separate from Join/Resume. Only an explicit action calls thread/resume with excludeTurns=true. An active conversation is possibly in use; the contract does not prove another client's ownership. A resume failure preserves fetched history and the isolated draft; show a sanitized reason and explicit action.
- Page thread/attachment/list with limit=50 until nextCursor is null. Validate a maximum of 100 active records/thread, 100/page, 64 KiB serialized payload/record, and 256 UTF-8 bytes each for attachmentType and identityKey. #153 validates payloads and produces bounded basic metadata; #155 owns rich interpretation, preview, add/remove, and file actions. Unknown or invalid formats show an unavailable reason without enabling an action. There is no universal protocol MIME field.
- Merge attachment membership by (threadId, attachmentType, identityKey) and attachment ID. Created notifications contain no payload and trigger a bounded list refresh; deleted-ID tombstones prevent stale-page resurrection, while a later new ID can recreate the identity. Refresh after an explicit non-ephemeral fork. Ignore retired owners and generations.
- Add the four read methods and attachment notification to the contract manifest when implementing v19. Review the four read methods for the read-only overload allowlist; retain its separate three-retry/four-send policy. Never make resume or mutations overload-retryable.

### Uncertain operations and verification

- Record mutations locally at the dispatch boundary. NotSent requires proof that dispatch never began; a lost response after possible dispatch remains OutcomeUnknown. History absence or matching text/time proves nothing about the outcome. A definitive response can resolve the recorded outcome; a pre-correlated server item ID confirms acceptance only, not all side effects.
- Automatically replay zero messages, approvals, MCP submissions, shell commands, file mutations, or attachment changes. Keep uncertain content reviewable and require Copy/Edit/revalidation followed by a separate new Send action. Local operation IDs are not wire idempotency fields; expired request IDs and secret proofs are never reused.
- Verify recovery exclusions, five-attempt exhaustion, manual-operation races, stale generations, draft Restore/Discard and validation, paging/live-notification races, completion precedence, bounded-history overflow, attachment deletion/recreation/fork/limits, and zero replay. Run Core/UI tests, zero-warning Debug/Release builds, target/regression contracts and VSIX inspection. Judge Light/Dark/High Contrast, narrow width, keyboard/focus and recovery/history/draft states in Experimental Instance screenshots. All implementation checks remain pending.

## Phase 5 — Questions, permission scopes, and MCP interaction

Tracking: [#154](https://github.com/kkamegawa/vsextensionforcodex/issues/154)

### Worker contract and one-response lifecycle

- Advance the Worker contract from v19 to the next available version at merge time (v20 if no intervening contract change) and use distinct types for questions, permission requests, MCP input, user verification, and stored attachment state.
- Use a common pending-request registry keyed by connection generation and request ID.
- Guarantee at most one response across answer, cancel, timeout, disconnect, and `serverRequest/resolved` races.

### Asynchronous questions

- Render questions as independent answer cards that remain actionable while work continues.
- Preserve selected/default choices for display only. Focus, defaults, elapsed time, and preselection are not answers.
- Support server option metadata such as free-form “other” and secret markers.

### Partial permissions and command approval

- Return only the selected subset of requested network/file permissions.
- Default permission grants to turn scope; require explicit selection for session persistence.
- Display every server-provided command approval choice and additional permission request.
- Do not collapse a rule-changing choice into a generic “Accept”.

### Native user verification

- Support the experimental `openai/userVerification` MCP elicitation only when the complete local verification path is implemented and `experimentalApi` is enabled.
- Route verification through typed `userVerification/status`, `userVerification/enroll`, `userVerification/verify`, `userVerification/cancel`, and `userVerification/delete` operations. Validate bounded challenge, title, and description fields before showing native platform UI.
- Limit native verification to supported local stdio/in-process hosts. Do not advertise or forward it over WebSocket or remote-control peers; return a visible reason when the platform or transport is unsupported.
- Treat cancellation, disconnect, authentication-principal change, timeout, and `serverRequest/resolved` as one-response races. Cancel the native operation explicitly and discard any proof that arrives after resolution.
- Keep verification proofs and credential material out of transcript, settings, logs, diagnostics, telemetry, and crash text.

### MCP form, URL, and secret flow

- Support documented MCP form field types and validate required/type/range/choice rules before responding.
- Reject unsupported schemas with a visible reason and do not advertise extended-form capability early.
- Open MCP URL/browser authentication only through explicit user action and refresh status afterward.
- Do not automatically retry a failed MCP tool call after authentication or elicitation.
- Use a protected secret-input path. Refuse a secret-bearing request when no safe path is available.
- Treat `mcpServer/startupStatus/updated` with `failureReason: "reauthenticationRequired"` and failed OAuth completion as terminal authentication states. Show re-login/reconnect guidance, reset pending elicitation state after reconnect, and require a new explicit tool invocation.

## Phase 6 — Daily-use App Server features

Tracking: [#155](https://github.com/kkamegawa/vsextensionforcodex/issues/155)

### Plans and status

- Render `item/plan/delta` incrementally and reconcile it with the completed plan item without duplicate steps or unbounded growth.
- Present thread state, configuration warnings, model changes/additional confirmation, and MCP execution state with distinct bounded UI treatments.
- Sanitize all displayed text and redact diagnostics.

### Model capability handling

- Treat the model catalog as the source of truth for model ID, reasoning levels (including `max`/`ultra`), speed/service tier, and input modalities.
- Preserve existing inherited, persistent, and next-turn override semantics.
- Explain or disable unsupported image/file modalities before starting a turn.

### Explicit shell execution

- Add `/shell [--timeout-ms N] -- <command>` backed by `thread/shellCommand`.
- Execute only from explicit user action.
- Show connection/profile, exact command, working directory, and server-reported sandbox behavior before execution.
- Keep command execution timeout separate from JSON-RPC response timeout.
- Omitted timeout uses the server default; `0` means immediate timeout; negative values are input errors.

### Typed artifacts and Windows sandbox status

- Render MCP results, images, and file artifacts as typed bounded content.
- Distinguish server-reported truncation from a local display limit.
- Use a bounded image preview and enable file operations only for mapped files.
- Show local Windows sandbox initial setup, progress, completion, and actionable failure reasons.
- Do not expose the local setup flow as a remote-server configuration editor.

### Stored thread attachments

- Phase 4 recovers bounded stored-attachment metadata only. This phase owns payload rendering and explicit add/remove/open/reveal actions for stored attachments.
- Page `thread/attachment/list` with a cursor and server limit. Treat `thread/attachment/updated` as an identity invalidation and the list response as the bounded payload source; deduplicate by identity.
- Validate supported MIME types, payload/size bounds, and local/server path mapping before enabling preview, open, add, or remove actions. An unmappable or unsupported attachment remains non-openable with a visible reason.
- Preserve idempotent duplicate-add and absent-remove behavior, and rebuild attachment state after reconnect, history recovery, or a non-ephemeral fork.

## Phase 7 — Integrated validation and release readiness

Tracking: [#156](https://github.com/kkamegawa/vsextensionforcodex/issues/156)

### Contract and ordering

- Generate and structurally compare CLI 0.155.1 and 0.159.1 standard/experimental schemas, then compare the 0.159.1 target with representative live request, response, and notification traffic.
- Cover unknown methods/items/enums, extra fields, malformed payloads, missing required fields, nullability drift, and schema-cache invalidation.
- Reproduce completion-before-start-response, notification-during-history-read, duplicate item, resolved-response race, and older-generation events.

### Recovery, transport, and isolation

- Reproduce Worker exit, transient transport loss, authentication failure, token rotation, endpoint/root/profile/account/owner switch, and resume refusal without asserting another-client ownership.
- Verify same-owner draft retention, quarantined old-owner draft preview/restore/discard, five-attempt exhaustion, read-only history without resume, and zero automatic replay of uncertain mutations.
- Exercise remote `wss`, loopback `ws`, forbidden remote `ws`, certificate failure, health/RPC disagreement, retry exhaustion, and manual reconnect.
- Cover Windows/POSIX roots, mixed separators, case, sibling-prefix escape, traversal, symlink/junction escape, unmappable attachments, and mapped file actions.
- Verify multiple endpoints, accounts, roots, and Visual Studio instances cannot mix any cached/session state.
- Switch authentication principals on the same endpoint and verify the previous owner's remote session, pending requests, WebSocket state, model catalog, caches, and late events cannot be reused.
- Cover latest/older history pages, notification-during-read races, duplicate items, completed-item authority, generation rejection, read-only history after resume refusal, attachment paging/limits, duplicate identity, invalidation notifications, supported/unmapped/unsupported states, and disabled Phase 6 actions.
- Capture Experimental Instance screenshots for reconnecting, synchronizing paged history, load-older chronology, quarantined draft review/restore/discard, delivery-unknown review, and history-only after resume refusal. Mark unavailable screenshots as incomplete; do not substitute automated tests for requested visual acceptance.

### Interaction and secret protection

- Cover asynchronous answers, partial permission grants, turn/session scope, MCP supported/unsupported forms, URL flow, cancellation, disconnect, and resolved races.
- Cover supported and unsupported native user verification, enroll/verify/cancel/delete, disconnect and resolved races, principal changes, late-proof disposal, and secret/proof non-disclosure.
- Cover expired/revoked MCP OAuth, `reauthenticationRequired`, re-login success/cancel/failure, elicitation-state reset, and zero automatic replay of the failed tool call.
- Inspect transcript, Remote UI DTOs, logs, diagnostics, settings, and failure text to ensure secret values never appear.

### UI, build, and package evidence

- Run focused tests for each phase, then full Core and UI test suites.
- Run Debug and Release solution builds with zero warnings.
- Inspect VSIX contents, Worker payload, manifests, generated schema/cache metadata, embedded XAML, and relevant hashes.
- Run the installed extension in a Visual Studio Experimental Instance.
- Verify actual Light, Dark, and High Contrast rendering; keyboard navigation; focus order; accessible names/live regions; virtualization; reconnect/history states; interaction cards; artifacts; and shell confirmation.
- Capture screenshots for required themes/states and record pass/fail evidence rather than relying only on source inspection.
- Record evidence and accepted limitations in `doc/implementation.md` and `doc/task.md` with links to this issue hierarchy.

## Completion criteria

- Supported messages use exact method/type contracts; unsupported requests receive a protocol-appropriate rejection.
- A response or notification from a stale connection cannot revive a completed turn or mutate current state.
- Secure remote connection, root mapping, authentication-principal cache/state partitioning, reconnect, paged history, and stored attachment recovery work without replaying uncertain mutations.
- Partial permission approval, asynchronous questions, resolved races, supported MCP forms, supported local native verification, browser flow, MCP reauthentication guidance, and safe secret handling work end to end.
- Shell execution is explicit, bounded, connection-labelled, and governed by the existing approval policy.
- Core/UI tests, zero-warning Debug and Release builds, VSIX checks, and Experimental Instance visual/accessibility checks pass.

## Deferred follow-up capabilities

The following are useful but are separate plans because they require additional product, lifecycle, or trust-boundary design:

| Capability | Treatment |
|---|---|
| Windows shared daemon and automatic worktree creation/management | Follow-up after external-server connection is stable; server lifecycle and Git operations stay separate |
| Conversation rename, pin, and archive | Add after history recovery is complete |
| Voice/Realtime and dynamic tools | Separate UI, transport, and permission design |
| `ExternalMessage` | Define the authority difference from direct user input first |
| Plugin management and importing other-agent configuration | Separate source-of-truth and change-confirmation plan |
| Attestation | Remain opt-in until an attestation provider and trust model exist |

## References

- [Parent Issue #149](https://github.com/kkamegawa/vsextensionforcodex/issues/149)
- [Official App Server documentation](https://learn.chatgpt.com/docs/app-server)
- [Official changelog](https://learn.chatgpt.com/docs/changelog)
