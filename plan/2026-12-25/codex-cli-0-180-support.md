# Codex CLI 0.180.0 Support Plan

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-180-support_ja)

Parent [#427](https://github.com/kkamegawa/vsextensionforcodex/issues/427) · [0.179.0 baseline](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-179-support) · [Thread approval design](https://github.com/kkamegawa/vsextensionforcodex/wiki/thread-history-and-approval-state)

## Background and scope

Visual Studio communicates with a local or remote app-server through the Worker. The seven changes below build on the 0.179.0 work in #399 and per-thread approval in #419. The CLI owns task polling, policy decisions and file storage. Visual Studio owns presentation, safe navigation and user choices. Forced login methods, terminal-only options and new scheduling controls are out of scope.

## Design

### Contract and rollout

Keep the minimum at `0.171.0`, the existing stable `0.170.x` compatibility policy and the current recommendation of `0.177.3`. Set `app-server-contract.json`, release validation, schema caches and the upper CI endpoint to `0.180.0`. Pin the official Windows x64 and Arm64 packages and executables by SHA-256. Generate both stable and experimental schemas at the two endpoints. Classify each consumed difference without enabling experimental APIs. Intermediate versions have no systematic CI coverage.

Use the connected app-server version, including for remote sessions. Omit new requests and optional arguments on older or unknown servers. Treat missing response fields as unavailable. Fall back on an explicit unsupported-method or unsupported-parameter error only for safe reads. Never replay a write or a turn automatically. Keep dynamic text inert through `SafeMarkdownService`, redact diagnostics with `ISecretRedactor` and retain `IApprovalPolicyEngine` for destructive operations.

### 1. Approval reviewer

Keep the global default and explicit per-thread choices. Chat remains read-only with user review. Ask sends `user`, Auto sends `auto_review` and Full access still requires confirmation. Custom omits the override tuple on a clean thread. If previous overrides may persist, follow the confirmed new-thread flow in #422. Omitting a field cannot reset prior overrides.

On eligible `workspace-write` sessions, the server may select automatic review when the reviewer is unset. Leave provider, Guardian and managed-policy checks to the server. The picker shows the requested mode. The existing effective-permissions view shows the confirmed `approvalsReviewer` from the matching thread or an unknown state. Reject stale updates after a switch, reconnect or account change. Never convert a reported default into a saved choice or reuse a grant for a separate approval callback.

### 2. Long-running MCP calls

The CLI follows the task. Between `item/started` and `item/completed`, place the latest bounded `item/mcpToolCall/progress.message` on the matching tool card. Use distinct key fields for state partition, owner generation, connection generation, `threadId`, `turnId` and `itemId`. Ignore incomplete identities and duplicate text. Hold at most one early update per valid call in a bounded active-turn cache. Never duplicate it in the notices panel.

Show working and waiting messages as supplied. Only an actual elicitation request can create an input action. Preserve the final result and clear transient state on item completion, `turn/completed` including interruption, or connection loss. Discard updates for finished calls and turns. A thread switch must never attach progress to another conversation.

### 3. File citations

Carry `agentMessage.fileEnvironment` through Worker contracts, streaming and history. Capture `environmentId`, optional `cwd` and `workspaceRoots` from the message. Prefer the original working directory for relative links. If it is absent, use a single unambiguous mapped root. With no metadata, keep the existing thread-based resolver. A malformed snapshot, foreign environment or ambiguous mapping leaves the citation as text.

Match environment IDs exactly. These paths confer no access. Respect the source path format, map remote paths with `RemotePathMapper` and recheck the owner, mapping, file type, physical path and `LocalPathBoundary` immediately before opening the validated line in Visual Studio. Reject root escapes, junction escapes and unrecognized URI schemes. Never substitute a local namesake.

### 4. Gateway announcements

Keep #404 and its scoped hashes for `configRequirements/read` notices. Separately read `account/workspaceMessages/read` asynchronously on supported peers. Show gateway messages only when enabled for an enrolled gateway. A null gateway leaves the existing channel unchanged. Reuse the text-only, one-at-a-time panel with source-specific identities. Refresh on owner change and while visible at most once per minute for periodic reads. Neither reads nor errors block conversation startup.

Filter `dismissedMessageId`. On Dismiss, verify the current owner, scope and publication, then send the displayed `scopeId` and `messageId` to `account/organizationMessages/dismiss`. Confirm by refreshing the snapshot. On failure keep the action retryable. Ignore stale replies and show a new publication even if the previous one was dismissed. The app-server stores dismissal locally in its `CODEX_HOME`. Other clients sharing that home and scope observe it. Do not log the message or edit server files directly.

### 5. Delegated and scheduled prompts

Map `functionCallOutput.kind` values `delegation` and `automation` to localized source labels for recognized, nonblank text. Ordinary `toolResult`, missing or unknown kinds retain existing handling. Do not display scheduling envelopes or non-text content as user instructions. Use the server preview and summary once. An `isSteer` delivery belongs inside the active turn and cannot start its summary. Deduplicate replay and pagination by owning thread, turn and item. Labels grant no authority and never schedule work.

### 6. Generated images

Keep `tools.image_generation.storage` under CLI control. The default is `codex_home`. With `workspace`, the CLI writes under `generated_images` in the default executor’s working directory. Offer Preview, Open and Reveal only as supported by the validated artifact. Check `savedPath` through the existing local or remote boundary. If saving is denied, use a validated, bounded inline result when present or show an unavailable preview. A reference alone provides no file action. Never infer a path, retry the write or copy the image to another location.

### 7. Configuration reads

Use `config/read` with `excludeOrigins` for effective-value reads in reasoning summary and Windows sandbox diagnostics on supporting servers. Keep preset reads that use `includeLayers` unchanged. Compare parsed values, response bytes and request counts under identical settings. Never record raw configuration. There is no current `experimentalFeature/list` consumer. Do not introduce a call just to use `names` or `compact`. If a consumer exists at integration time, filter before pagination and handle both tuple and object rows in `states`, with regular `data` as the legacy path.

## Implementation phases and PR stack

Review and merge from top to bottom. Start on the thread approval branch while it is open, or on main after integration. Each code layer includes its tests. Rows 3–9 depend on the contract and can be tested independently. Their branch order keeps reviews incremental. Documentation follows all seven.

| Order | Layer | Head | Base | Issue | Depends on |
|---:|---|---|---|---|---|
| 1 | Define the 0.180.0 design and ADR | `codex/428-0180-design` | `codex/422-thread-approval-selection` | [#428](https://github.com/kkamegawa/vsextensionforcodex/issues/428) | [#422](https://github.com/kkamegawa/vsextensionforcodex/issues/422) |
| 2 | Update the app-server contract and CI | `codex/429-0180-contract` | `codex/428-0180-design` | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) | [#428](https://github.com/kkamegawa/vsextensionforcodex/issues/428) |
| 3 | Verify approval reviewer defaults | `codex/430-0180-approval` | `codex/429-0180-contract` | [#430](https://github.com/kkamegawa/vsextensionforcodex/issues/430) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 4 | Show live MCP task progress | `codex/431-0180-mcp` | `codex/430-0180-approval` | [#431](https://github.com/kkamegawa/vsextensionforcodex/issues/431) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 5 | Resolve file links in the original message environment | `codex/432-0180-links` | `codex/431-0180-mcp` | [#432](https://github.com/kkamegawa/vsextensionforcodex/issues/432) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 6 | Share gateway announcement dismissals | `codex/433-0180-notices` | `codex/432-0180-links` | [#433](https://github.com/kkamegawa/vsextensionforcodex/issues/433) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 7 | Identify delegated and scheduled prompts | `codex/434-0180-history` | `codex/433-0180-notices` | [#434](https://github.com/kkamegawa/vsextensionforcodex/issues/434) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 8 | Support workspace image storage | `codex/435-0180-images` | `codex/434-0180-history` | [#435](https://github.com/kkamegawa/vsextensionforcodex/issues/435) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 9 | Reduce configuration response size | `codex/436-0180-config` | `codex/435-0180-images` | [#436](https://github.com/kkamegawa/vsextensionforcodex/issues/436) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 10 | Document and validate CLI 0.180.0 support | `codex/437-0180-docs` | `codex/436-0180-config` | [#437](https://github.com/kkamegawa/vsextensionforcodex/issues/437) | [#430](https://github.com/kkamegawa/vsextensionforcodex/issues/430), [#431](https://github.com/kkamegawa/vsextensionforcodex/issues/431), [#432](https://github.com/kkamegawa/vsextensionforcodex/issues/432), [#433](https://github.com/kkamegawa/vsextensionforcodex/issues/433), [#434](https://github.com/kkamegawa/vsextensionforcodex/issues/434), [#435](https://github.com/kkamegawa/vsextensionforcodex/issues/435), [#436](https://github.com/kkamegawa/vsextensionforcodex/issues/436) |

## Verification and recommendation

**Automated.** Verify official hashes, schema generation, four Windows sandbox startup configurations, a warning-free Release build and the Core and UI suites. Use the fake server for identity changes, interrupted calls, incomplete history, stale dismissals, denied paths and protocol fallback. Check links and version claims in both languages.

**Manual.** In a Visual Studio 2026 Experimental Instance, test local and remote connections, reconnects and thread changes. Check reviewer selection, concurrent MCP cards, exact file lines, shared and separate homes, history labels, saved and unsaved images and configuration parity. Capture sanitized Light, Dark and narrow-width screenshots for UI changes. Check keyboard access, focus and wrapping.

**Release decision.** Keep evidence by revision, CLI and VSIX version, architecture and connection type. Distinguish live checks from simulated and unrun cases. Change the recommendation only after the required live checks and automated suites pass. A missing gateway or remote environment leaves the relevant check open.

## References

[Codex CLI 0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0) · [app-server](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/app-server/README.md) · [Auto review](https://github.com/openai/codex/pull/68884) · [File environment](https://github.com/openai/codex/pull/68845) · [Image storage](https://github.com/openai/codex/pull/68998)
