# Codex CLI 0.175.0 Support Plan

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-175-support_ja)

## Summary

Update the Visual Studio extension's Codex app-server target to stable 0.175.0 and add the release capabilities that fit its current surfaces: provider-specific usage, worktree-wide change review, and managed local-execution policy diagnostics. The plan builds on the in-progress 0.174 implementation tracked by #357 and PR #383.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #384](https://github.com/kkamegawa/vsextensionforcodex/issues/384) |
| Sub-issue | [Issue #385](https://github.com/kkamegawa/vsextensionforcodex/issues/385) |
| Sub-issue | [Issue #386](https://github.com/kkamegawa/vsextensionforcodex/issues/386) |
| Sub-issue | [Issue #387](https://github.com/kkamegawa/vsextensionforcodex/issues/387) |
| Sub-issue | [Issue #388](https://github.com/kkamegawa/vsextensionforcodex/issues/388) |
| Sub-issue | [Issue #389](https://github.com/kkamegawa/vsextensionforcodex/issues/389) |

## Background

Codex CLI 0.175.0 adds custom-provider rate-limit reporting, thread-specific gateway spending through `account/rateLimits/read`, worktree-wide `/diff` from a subdirectory, and the managed `requirements.allowLocal` policy. The release also deprecates `-c` for general CLI settings, while the `app-server` command skips the new legacy-key check. The extension already has provider-aware usage presentation and worktree path discovery, so these capabilities can be added through existing UI and Worker boundaries. See the [0.175.0 release notes](https://github.com/openai/codex/releases/tag/rust-v0.175.0), [custom-provider rate-limit update](https://github.com/openai/codex/pull/65091), [gateway usage API](https://github.com/openai/codex/pull/65193), and [managed `allowLocal` change](https://github.com/openai/codex/pull/65353).

Issue #357 and draft PR #383 are the 0.174 baseline and remain responsible for their own integrated acceptance. New implementation can stack on that code; merge after the baseline is ready. Bedrock and enterprise live environments are unavailable, so their implementation is accepted with runtime evaluation recorded as waived and unverified.

## Design

### Version contract

Recommend stable 0.175.0 and keep 0.171.0 as the minimum. Continue to accept stable 0.170.x unless a required app-server operation is demonstrated to be incompatible. Pin regression checks at 0.171.0, 0.172.0, 0.173.0, and 0.174.0, and check 0.170.0 separately. Update stable and experimental schemas, package metadata and hashes, CI, and bilingual setup guidance. Verify the existing `-c` overrides with the 0.175 `app-server` command before changing launch arguments.

### Provider-specific usage

Pass the active conversation's `threadId` to `account/rateLimits/read` when available so the app-server reads usage for that thread's provider. Extend the existing Usage popup with custom-provider rate windows and monthly spend, optional cap, reset, and `usd` or `credit` units. Preserve exact decimal values through formatting. Merge partial snapshots by provider and limit ID, retaining omitted windows and an unexpired reset when the window duration still matches. Clear cached values on provider or thread changes. A provider's `usageUnavailable` or read error stays visible for that provider and never falls back to ChatGPT usage. Provider credentials and configured usage endpoints stay on the app-server; the extension does not call provider URLs directly.

### Managed local-execution policy

Read the effective `requirements.allowLocal` value from `configRequirements/read` and show it in the existing execution diagnostics. An omitted value means allowed when no managed requirement exists or an older server omits the field; a failed or invalid read means unknown. A false value is informational and does not block or change execution. Do not display raw configuration or unredacted errors. Enterprise live evaluation is waived and remains unverified.

### Worktree changes

Add a “Worktree changes” command to the Chat tool-window toolbar. Show staged, unstaged, and untracked changes for the active Git worktree even when the conversation starts in a nested directory. Group files by change category and show a selected file's diff. Use bounded, read-only Git operations on the host that owns the active session's working directory. Preserve Windows and POSIX path semantics; never interpret a remote path as a local path. If the owner host or Git data is unavailable, show that state instead of guessing. The view does not stage, discard, or apply changes.

### Worker contracts and safety

Add `ThreadId` to the rate-limit Worker request and typed fields for monthly spend and usage status. Add an owner-scoped worktree-change request/result containing relative file paths, change categories, and diff text, with explicit empty and unavailable states. Extend the managed execution diagnostic result with the effective local-policy value. Keep calls owner-scoped and cancellable. Treat app-server output as untrusted, redact provider and log text, and avoid logging URLs, credentials, absolute remote paths, or raw service errors.

## Implementation phases

1. [Update the app-server contract and distribution (#385)](https://github.com/kkamegawa/vsextensionforcodex/issues/385): advance the target and package checks to 0.175.0 while retaining the agreed 0.170.x compatibility policy.
2. [Show provider-specific rate limits and spend (#386)](https://github.com/kkamegawa/vsextensionforcodex/issues/386): add thread-scoped reads, presentation, partial-update handling, and regression coverage.
3. [Show the managed local-execution policy (#387)](https://github.com/kkamegawa/vsextensionforcodex/issues/387): parse and display `requirements.allowLocal` without enforcing it.
4. [Show worktree-wide changes (#388)](https://github.com/kkamegawa/vsextensionforcodex/issues/388): add the toolbar view and owner-host read-only Git collection.
5. [Complete integrated acceptance (#389)](https://github.com/kkamegawa/vsextensionforcodex/issues/389): run after issues #385–#388 and record compatibility, remote-path, UI, and environment evidence.

## Verification

Build Release with warnings treated as errors; run affected Core and UI suites and the contract validators. Smoke-test the full Windows x64 and Arm64 packages for 0.175.0, the 0.171.0 minimum, and stable 0.170.0 compatibility; verify the stable and experimental method surfaces for 0.170.0–0.175.0. Use Fake app-server responses for provider caps, units, partial updates, unavailable usage, and thread/provider changes. Cover `allowLocal` true, false, omitted, invalid, and read-failure cases. Exercise worktree changes at the root and from a nested directory, including staged, unstaged, untracked, renamed, and deleted files, Windows and POSIX paths, remote ownership, cancellation, and unavailable Git. Review the Chat tool-window and Usage/policy surfaces in the Visual Studio Experimental Instance with Light and Dark screenshots, keyboard navigation, and accessibility checks. Bedrock and enterprise runtime evaluation is waived and remains unverified; ordinary remote-path and Visual Studio acceptance is still required.