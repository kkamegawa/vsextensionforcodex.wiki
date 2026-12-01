# Codex CLI 0.172.0 Support Plan

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-172-support_ja)

## Summary

Update the extension’s app-server contract from 0.171.0 to 0.172.0, set 0.170.0 as the minimum, and adopt the release changes that improve Visual Studio conversation navigation, slash-command entry, and provider-error visibility. Treat provider defaults, Bedrock credentials, and MCP approval policy as app-server-owned state. [Official 0.172.0 release](https://github.com/openai/codex/releases/tag/rust-v0.172.0)

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #357](https://github.com/kkamegawa/vsextensionforcodex/issues/357) |
| Contract and distribution | [Issue #358](https://github.com/kkamegawa/vsextensionforcodex/issues/358) |
| Spend-limit and retry UX | [Issue #359](https://github.com/kkamegawa/vsextensionforcodex/issues/359) |
| Conversation links | [Issue #360](https://github.com/kkamegawa/vsextensionforcodex/issues/360) |
| Slash argument completion | [Issue #361](https://github.com/kkamegawa/vsextensionforcodex/issues/361) |
| Cross-OS paths, Bedrock, and MCP | [Issue #362](https://github.com/kkamegawa/vsextensionforcodex/issues/362) |
| Integrated acceptance | [Issue #363](https://github.com/kkamegawa/vsextensionforcodex/issues/363) |

## Background

The extension targets app-server 0.171.0 while 0.172.0 is the current stable release. The 0.172 release improves streamed provider-error reporting, links to saved and nested conversations, slash-command argument completion, remote working-directory preservation, Bedrock provider selection by app-server clients, and optional MCP startup. The extension already has thread history, slash-command suggestions, owner-scoped provider selection, and explicit local-to-server path mapping. The plan closes gaps in those existing workflows while avoiding duplicate ownership of CLI configuration and credentials.

## Design

| Area | Extension behavior |
|---|---|
| Version contract | Set target to 0.172.0 and minimum to 0.170.0 for local and remote app-servers. Generate and record stable and experimental schemas and used-method tables from official Windows x64 CLI packages. Keep 0.170.0 and 0.171.0 as regression versions. After `initialize`, reject 0.169.0 and 0.169.1 before sending `initialized`; reject 0.170.0-alpha.1 at the minimum-version boundary and accept 0.170.0 with build metadata. Retain 0.168.0 as an earlier negative fixture. Gate version-dependent features on the connected app-server and negotiated `experimentalApi`. |
| Provider errors and limits | Surface streamed provider errors promptly and name the reported spend-limit category when available. Keep retry user-directed, do not infer a reset time the server did not provide, and do not log unredacted provider text. |
| Conversation links | Recognize supported saved-thread links in transcript and search results, route them through existing history selection, and provide a safe unavailable-target state. Preserve ordinary Markdown link handling for unrelated destinations. |
| Slash arguments | Extend the existing slash suggestion UI so Tab completes supported command arguments as well as command names. Derive candidates from the extension’s typed command definitions and keep unsupported or unavailable arguments non-selectable. |
| Cross-OS paths and provider state | Preserve app-server working directories and workspace roots across Windows-client/remote-server OS differences through the existing path mapper. Show the effective configured provider for new conversations, including Bedrock, without adding credential entry or sending a provider-default write. |
| MCP and contract-only changes | Keep optional MCP startup and per-connected-app-tool approval reviewer configuration owned by Codex CLI. Continue to display app-server startup and approval state. Record the Daybreak protocol addition in generated schemas without adding an extension control. Carry `thread/sample.model` only into the owning thread contract, and process `realtime/sessionInputSaved` as a scoped session event. |

## Implementation phases

1. Update contract, generated schema baselines, version pins, and distribution metadata for 0.172.0. Preserve the minimum and regression releases. See [#358](https://github.com/kkamegawa/vsextensionforcodex/issues/358).
2. Add bounded, redacted provider-error and spend-limit presentation with explicit user-directed recovery. See [#359](https://github.com/kkamegawa/vsextensionforcodex/issues/359).
3. Add transcript and search-result navigation for supported saved-thread links. See [#360](https://github.com/kkamegawa/vsextensionforcodex/issues/360).
4. Add argument completion to the existing slash menu and keyboard flow. See [#361](https://github.com/kkamegawa/vsextensionforcodex/issues/361).
5. Validate cross-OS remote paths and Bedrock effective-provider behavior. Keep optional MCP startup and connected-app approval policy server-owned. See [#362](https://github.com/kkamegawa/vsextensionforcodex/issues/362).
6. Run integrated fake and real CLI acceptance, record evidence separately, and verify Visual Studio Light and Dark themes for changed UI. See [#363](https://github.com/kkamegawa/vsextensionforcodex/issues/363).

## Verification

- Generate stable and experimental schemas with CLI 0.172.0, validate the contract manifest and used-method tables, and compare the minimum and regression schema surfaces.
- Verify real app-server initialization at 0.170.0, 0.171.0, and 0.172.0. After initialization, confirm 0.169.0 and 0.169.1 are rejected before `initialized`, 0.170.0-alpha.1 is rejected, and 0.170.0 with build metadata is accepted. Retain 0.168.0 as an earlier negative fixture. Exercise local and remote gates and the newer-version notice.
- Use fake-server coverage for provider errors, spend-limit presentation, saved-thread link navigation, slash argument completion, `thread/sample.model`, and scoped `realtime/sessionInputSaved` handling. Confirm late or mismatched events cannot update another owner’s UI.
- Record real remote cross-OS path and Bedrock-provider evidence separately from fake-server coverage. Exercise optional MCP startup and server-owned connected-app approval behavior without claiming unsupported environments were validated.
- Review changed UI in Visual Studio 2026 Light and Dark themes and confirm keyboard and accessibility behavior for thread links and slash completion.

