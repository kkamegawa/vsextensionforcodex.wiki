# Codex App Server 0.166.0 Support with Staged Stable and Experimental Features

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-166-support_ja)

## Summary

Verify the Visual Studio extension against Codex App Server 0.166.0 and add the 0.165 and 0.166 features that are useful in Visual Studio. The minimum supported version stays 0.161.0. Work is split into stages that can each ship alone, so compatibility support never waits for feature work.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #240](https://github.com/kkamegawa/vsextensionforcodex/issues/240) |
| Sub-issue | [Issue #241 — Contract 0.166.0 and compatibility support](https://github.com/kkamegawa/vsextensionforcodex/issues/241) |
| Sub-issue | [Issue #242 — Separate-thread review and stable 0.166 features](https://github.com/kkamegawa/vsextensionforcodex/issues/242) |
| Sub-issue | [Issue #243 — Experimental linked forks, memory view, and workspace switching](https://github.com/kkamegawa/vsextensionforcodex/issues/243) |
| Sub-issue | [Issue #244 — End-to-end verification and evidence](https://github.com/kkamegawa/vsextensionforcodex/issues/244) |

## Background

The [0.164.0](https://github.com/openai/codex/releases/tag/rust-v0.164.0), [0.165.0](https://github.com/openai/codex/releases/tag/rust-v0.165.0), and [0.166.0](https://github.com/openai/codex/releases/tag/rust-v0.166.0) releases arrived within a week. These changes matter to the extension:

- The `detached` review delivery is removed. The product UI never used it, so compatibility only removes unused code, and separate-conversation review becomes a new feature.
- The default thread unload delay falls to 60 seconds, so unsubscribed conversations receive `thread/closed` sooner.
- Provider rejections arrive as structured JSON-RPC error `data`. `thread/resume` can be rejected while `thread/read` still works.
- `accountSession/switch` stops loaded conversations, and `account/updated` carries no workspace identity.
- The existing `GetFeatureTier` compares with the target version, so raising the target alone would lower 0.164 and 0.165 connections to the 0.163 tier.

## Design

The design is in `doc/app-server-0-166-design.md`, and the decisions are in ADR-020 and the 2026-10-31 ADR-011 amendment.

Supported versions:

| Role | Versions |
|---|---|
| Minimum (local and remote) | 0.161.0 |
| Target and recommended | 0.166.0 |
| Regression | 0.165.0, 0.164.0, 0.163.0, 0.162.1, 0.161.0 |

Key decisions:

- **Tiers:** tiers 0.165 and 0.166 are added, and each tier compares with its own introduction version. Experimental features also require the negotiated capability.
- **Review:** `/review --new-thread` runs `thread/start` and `inline` `review/start` as one Worker operation on every supported version. Permissions never widen, and the original conversation stays selected until the review has started.
- **Review permissions and history:** the stable surface sends `sandbox`; a named profile is sent as `permissions` only when experimental is negotiated. The server does not name the review conversation, so history displays its preview.
- **Network diagnostics:** `/doctor` starts the check; remote connections show the procedure to run on the server.
- **Linked forks:** 0.166 is the introduction version, and `attachedToThreadId` is the only source of children.
- **Worktree scope:** local connections only, matching the upstream `repository_cwd_filter`.
- **Account fingerprint:** adds the workspace ID, so a switch with the same email and plan updates the owner boundary.
- **Conversation text:** a fixed snapshot in a read-only editor tab, with owner-separated storage and deletion on close.
- **Conversation search:** the Search conversation button opens an in-window search with keyboard navigation to matching conversation content. Conversation and generated Plan text support selection and copying directly in the tool window.
- **Contract:** Worker contract v27 and manifest schema v4, which pins the complete Windows package. `codex-package.json` is authoritative for helper executables.

Not adopted: authentication wizards, `account/gcp/setup`, rewrite suggestions from `turn/moderationMetadata`, memory v2 defaults and import, and TUI-only operations.

## Implementation phases

1. **Compatibility ([#241](https://github.com/kkamegawa/vsextensionforcodex/issues/241)):** manifest v4, complete package, schema differences for six versions, tiers, Worker v27, `Detached` removal, item times, structured provider errors, read-only display on provider rejection, and unload regression.
2. **Stable features ([#242](https://github.com/kkamegawa/vsextensionforcodex/issues/242)):** separate-conversation review, history scopes, question Markdown, conversation text, USD usage, and network diagnostics.
3. **Experimental features ([#243](https://github.com/kkamegawa/vsextensionforcodex/issues/243)):** linked forks, memory view, and workspace switching.
4. **Integration and records ([#244](https://github.com/kkamegawa/vsextensionforcodex/issues/244)):** per-stage real CLI and UI acceptance, VSIX inspection, and the implementation and task records.

## Verification

- Contract scripts validate all six versions on stable and experimental surfaces.
- Core, UI, and Fake tests and the Debug and Release builds complete with zero warnings, and the VSIX inspection passes.
- Real CLI connections cover 0.165, 0.166, and the existing versions.
- A real Experimental Instance validates Light, Dark, High Contrast, Japanese text, a narrow width, keyboard operation, and Narrator, with screenshots and a verdict recorded.

These behaviors are confirmed on a real CLI in the named stage. If one differs from the design, the design is updated before implementation continues.

| Stage | Confirmation |
|---|---|
| 1 | Whether the complete package exists for 0.162.1, 0.163.0, and 0.165.0 |
| 2 | How a separate-conversation review appears in the history list, including its title |
| 2 | Whether `review_model` takes precedence over the inherited model |
| 2 | Whether `review/start` works in a new empty conversation on 0.161.0 |
| 3 | Whether `thread/list.attachedToThreadId` works together with `sourceKinds` |

An unperformed check in stage 1 or stage 2 blocks completion. An SSO-required workspace, multiple workspaces with the same email and plan, a plan that returns native USD, and Vertex AI or Bedrock only may complete with passing Fake tests and an explicit unverified entry in the release record.
