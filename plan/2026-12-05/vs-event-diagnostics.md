# CODEX_VS_DIAGNOSTICS Event Capture and Filtering

Date: 2026-12-05
Status: Approved design and plan (2026-12-05).

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/vs-event-diagnostics_ja)

## Summary

Add opt-in, metadata-only event diagnostics across the Visual Studio extension, Worker, and Codex App Server transports. `CODEX_VS_DIAGNOSTICS=1` captures every registered event. A comma-separated list selects exact event names or trailing-asterisk prefixes, so a developer can isolate a failing operation such as `thread/delete` without collecting unrelated events.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #379](https://github.com/kkamegawa/vsextensionforcodex/issues/379) |

## Background

The Visual Studio history panel reported that an archived conversation was deleted, but the row remained after refreshing the complete archived list. Deleting the same conversation through the Codex CLI removed it from the Visual Studio list. The original RPC request and response were not available, so the failing stage could not be confirmed. A reusable event log must make the UI decision, extension-to-Worker call, App Server exchange, and history refresh observable in one local capture.

## Design

- Read `CODEX_VS_DIAGNOSTICS` when the Extension and Worker start. An unset, empty, or `0` value disables event capture. `1` enables every registered event. Other values are comma-separated event names; trim surrounding whitespace, ignore empty entries, match names case-insensitively, and allow `*` only at the end of a prefix filter. Filters are combined with OR semantics. For example, `thread/delete,thread/*` captures the delete operation and other thread events.
- Give each event a stable logical name. RPC requests and their responses or errors share the method name, while a separate stage field identifies the component, direction, and lifecycle checkpoint. This lets one filter follow an event through the UI, Worker, and App Server boundaries. Notifications use their protocol method name. UI checkpoints use stable names in the same event namespace.
- Observe complete messages at the Extension-to-Worker StreamJsonRpc boundary and at both Worker App Server transports (JSONL and WebSocket). Correlate each request with its response or error using a generated local numeric token; never persist the protocol request ID. Record UTC time, component, direction, event name, stage, elapsed duration when available, and a bounded outcome classification.
- Write local rotating JSON Lines files using a bounded asynchronous writer. Logging failures and queue pressure must not block or change RPC behavior. Record aggregate dropped-event counts without recursively logging writer failures.
- Apply the existing `ISecretRedactor` before writing log text. Serialize only allowlisted metadata. Do not include conversation IDs or titles, prompts, message content, paths, credentials, raw request or response payloads, or raw error and exception text. Validate event names before logging untrusted method strings.
- Keep event capture disabled by default and avoid adding protocol fields or changing RPC behavior.

## Implementation phases

1. Add the environment-variable parser, exact and prefix filter, metadata event model, and bounded rotating JSONL sink. Cover disabled, all-event, exact-name, prefix, invalid-pattern, rotation, overflow, and privacy behavior.
2. Instrument Extension-to-Worker RPC and Worker-to-App Server JSONL/WebSocket transports for requests, responses, errors, notifications, and connection lifecycle events. Preserve existing message handlers, correlation semantics, and notification ordering.
3. Add named checkpoints for history loading, delete confirmation and dispatch, delete completion, and list refresh so a filtered `thread/delete` capture follows the reported path end to end.
4. Run focused and full automated checks, then use a disposable archived conversation in a Visual Studio Experimental Instance. Verify the UI result, App Server response, and list refresh from filtered logs, and confirm the default mode emits no event file.

## Verification

- Test that unset, empty, and `0` values disable event capture; `1` captures all registered events; exact names and trailing-asterisk prefixes include only matching events; and case and whitespace handling are stable.
- Test that request/response/error pairs share a generated correlation token within a transport, raw protocol IDs and payloads never appear, and redacted or invalid event metadata cannot expose secrets or paths.
- Exercise both App Server transports and the Extension-to-Worker boundary. Confirm notification order, cancellation, timeout, disconnect, and response completion behavior is unchanged when logging is enabled and when the writer is full or fails.
- Build the Release solution with warnings as errors and run the relevant Core, UI, and Worker tests.
- In the Experimental Instance, reproduce delete on a disposable archived conversation with `CODEX_VS_DIAGNOSTICS=thread/delete`. Confirm the capture contains the UI confirmation, Worker/App Server request and result, and history refresh stages, and that the row disappears when deletion succeeds.
