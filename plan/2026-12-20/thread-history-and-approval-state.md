# Thread History and Approval State

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/thread-history-and-approval-state_ja)

## Summary

Restore conversation history without synthetic errors and keep approval selections scoped to the conversation that owns them.

## Tracking

| Type | Issue |
|---|---|
| Parent | [#419](https://github.com/kkamegawa/vsextensionforcodex/issues/419) |
| History | [#420](https://github.com/kkamegawa/vsextensionforcodex/issues/420) |
| Approval design | [#421](https://github.com/kkamegawa/vsextensionforcodex/issues/421) |
| Approval implementation | [#422](https://github.com/kkamegawa/vsextensionforcodex/issues/422) |

### PR stack

| Order | Layer | Head branch | Base branch | Related issue | Depends on |
|---:|---|---|---|---|---|
| 1 | History source and tests | codex/420-history-turn-errors | codex/417-status-composer | [#420](https://github.com/kkamegawa/vsextensionforcodex/issues/420) | PR #418 |
| 2 | Approval design | codex/421-thread-approval-design | codex/420-history-turn-errors | [#421](https://github.com/kkamegawa/vsextensionforcodex/issues/421) | Layer 1 |
| 3 | Approval source and tests | codex/422-thread-approval-selection | codex/421-thread-approval-design | [#422](https://github.com/kkamegawa/vsextensionforcodex/issues/422) | Layer 2 |

## Background

Replaying a successful turn currently generates an unknown error row. Approval mode is also held in one global selection, so switching conversations can change both the picker and the next turn's policy.

## Design

Project error text for failed turns or an actual error object. An interrupted turn without an error is shown with its interrupted status and no error row. Preserve bounded, redacted server diagnostics and the existing fallback for unknown failures.

Keep the existing approval setting as the default for new conversations. Existing threads without a saved selection start with that default and continue to show server-confirmed effective permissions separately. Store explicit selections per thread, scoped by the confirmed account identity, connection target and normalized workspace. Use the existing non-secret recovery owner identity and target fingerprint. Never persist raw credentials or use the process-specific partition fingerprint as a durable key. Normalize Windows path case and separators lexically without following symbolic links. When identity is unavailable, retain the selection only for the current owner session and invalidate it when that owner changes. Ignore stale reads and confirmations after a thread or owner change.

Restore and send the same selection for the owning thread. Confirm Full access when selected, restored or inherited from the default. Confirmation is scoped to the owner session and thread. Cancelled confirmation restores a previously confirmed non-Full selection or requires a new selection. Track outgoing overrides, including recovery requests. When an existing thread may contain overrides, block Custom sends and offer a new thread with confirmation. Apply Custom only after creation succeeds for the same owner and selection. Persist each selection in a versioned file with cross-process locking and atomic replacement. The key includes the confirmed owner, target, normalized workspace and exact thread ID. Keep archived records. After confirmed permanent deletion, create a key-only deletion marker before removing the selection file. Every read and write honors the marker to prevent stale instances from restoring it. If deletion cannot be recorded, suppress the local selection and retry only for the same verified owner and key. Discard unverified pending deletion with a warning on disconnect. Retain markers without time-based eviction. Bound each record to 4096 bytes. Preserve corrupt or future-version records and keep new selections for those keys session-only.

## Implementation phases

1. Correct history projection and add Core regression tests.
2. Update the approval design and ownership rules.
3. Implement thread-scoped selection, persistence and safe switching with UI and storage tests.

## Verification

Run Release build and Core/UI tests. Cover successful, active, failed and interrupted history; switching in both directions; actual turn policies; reconnect and restart; account or target changes; archive and deletion; path normalization; corrupt or future-version records; concurrent instances; stale confirmations; failed new-thread creation; and Full access confirmation. In Visual Studio, switch conversations, revisit a past turn and verify the picker and transcript.