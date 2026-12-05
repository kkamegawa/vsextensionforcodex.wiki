# Codex CLI 0.174.0 Support Plan

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-172-support_ja)

## Summary

Set 0.174.0 as the recommended, distributed, and app-server contract target. Set 0.171.0 as the supported minimum and allow stable 0.170.x to connect under its existing feature gates. Adopt the approved Visual Studio improvements to conversation navigation, slash-command entry, and provider-error visibility. Treat provider defaults, Bedrock credentials, and MCP approval policy as app-server-owned state. [official 0.174.0 release](https://github.com/openai/codex/releases/tag/rust-v0.174.0)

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

The extension targets app-server 0.171.0 and the recommended target for this plan is 0.174.0. The 0.172 release improves streamed provider-error reporting, links to saved and nested conversations, slash-command argument completion, remote working-directory preservation, Bedrock provider selection by app-server clients, and optional MCP startup. The extension already has thread history, slash-command suggestions, effective provider display, and explicit local-to-server path mapping. The plan closes gaps in those existing workflows while avoiding duplicate ownership of CLI configuration and credentials. The 0.173.0 contract review covers changes that affect these workflows, including MCP connection sharing, approval-policy refresh, and remote request replay. [0.172.0 feature release](https://github.com/openai/codex/releases/tag/rust-v0.172.0)

## Design

| Area | Extension behavior |
|---|---|
| Version contract | Target 0.174.0 for local and remote app-servers, with 0.171.0 as the supported minimum and 0.171.0, 0.172.0 and 0.173.0 as regression versions. Generate stable and experimental schemas and used-method tables from official Windows x64 releases. Admit stable 0.170.x under its existing feature gates and test 0.170.0 separately. Reject an affected 0.170.x peer only if an incompatibility in a required operation is demonstrated. Reject 0.169.x and earlier and 0.170.0-alpha.1 after `initialize` and before `initialized`. Build metadata does not change eligibility. Gate version-dependent features on the connected peer and negotiated `experimentalApi`. |
| Provider errors and limits | Surface streamed provider errors promptly and name the reported spend-limit category when available. Keep retry user-directed, do not infer a reset time the server did not provide, and do not log unredacted provider text. |
| Conversation links | Recognize supported saved-thread links in transcript and search results, route them through existing history selection, and provide a safe unavailable-target state. Preserve ordinary Markdown link handling for unrelated destinations. |
| Slash arguments | Extend the existing slash suggestion UI so Tab completes supported command arguments as well as command names. Derive candidates from the extension’s typed command definitions and keep unsupported or unavailable arguments non-selectable. |
| Cross-OS paths and provider state | Preserve app-server working directories and workspace roots across Windows-client/remote-server OS differences through the existing path mapper. Show the effective configured provider for new conversations, including Bedrock, without adding credential entry or sending a provider-default write. |
| MCP and schema-only changes | The CLI manages optional MCP startup and per-app-tool approval routing. Record Daybreak, `thread/sample.model` and the realtime `sessionInputSaved` variant in the schemas. Preserve image display when optional `imageMetadata` is unknown or malformed. |

## Enterprise startup and model discovery

When a local 0.174.0 CLI reports `configServerLogin` from `--print-startup-config`, use the dedicated `app-server --startup-oauth` sign-in flow. Open a validated browser destination on explicit user action, support cancellation and timeout, then recheck requirements before initialization. Remote hosts manage their own startup. Use CLI-configured Vertex AI and HTTPS gateways and their returned model catalogs. Credentials and policy stay with the CLI. [Startup OAuth](https://github.com/openai/codex/pull/62867)

## Recommended 0.174.0 UI additions

These are proposals. Include adopted items in implementation and acceptance.

- #359 — Show confirmed permissions and reviewer for the current conversation in `/status` with provider-scoped usage and limits. Redact copied fields.
- #360 — Validate path containment and line bounds on activation, then select the full cited range in the Visual Studio editor for `file.cs:42-44` or `file.cs#L42-L44`.
- #361 — Offer Auto, Concise, Detailed and None for reasoning summaries in new chats independently of reasoning effort. Inherit CLI defaults when unset.
- #362 — Show measured MCP startup `durationMs` when available, scoped to thread, environment and server.

## Implementation phases

1. Update contract, generated schema baselines, version pins, and distribution metadata for 0.174.0. Apply the supported minimum and the 0.170.x compatibility exception. See [#358](https://github.com/kkamegawa/vsextensionforcodex/issues/358).
2. Add bounded, redacted provider-error and spend-limit presentation with explicit user-directed recovery. See [#359](https://github.com/kkamegawa/vsextensionforcodex/issues/359).
3. Add transcript and search-result navigation for supported saved-thread links. See [#360](https://github.com/kkamegawa/vsextensionforcodex/issues/360).
4. Add argument completion to the existing slash menu and keyboard flow. See [#361](https://github.com/kkamegawa/vsextensionforcodex/issues/361).
5. Validate cross-OS remote paths and implement managed sign-in and support for configured providers, including Bedrock and its default model. Keep optional MCP startup and connected-app approval policy server-owned. See [#362](https://github.com/kkamegawa/vsextensionforcodex/issues/362).
6. Run integrated fake and real CLI acceptance, record evidence separately, and verify Visual Studio Light and Dark themes for changed UI. See [#363](https://github.com/kkamegawa/vsextensionforcodex/issues/363).

## Verification

- Generate both schema surfaces with 0.174.0, compare against 0.171.0, 0.172.0 and 0.173.0, and validate the manifest and used methods. Smoke-test the 0.170.0 compatibility path.
- Verify real initialization on 0.171.0, 0.172.0, 0.173.0 and 0.174.0. Test 0.170.0 and 0.170.0+build under the compatibility exception and 0.171.0+build at the support boundary. Reject 0.170.0-alpha.1, 0.169.1, 0.169.0 and 0.168.0 before `initialized`. Exercise local and remote gates and the newer-version notice. Use 0.174.0 for Visual Studio 2026 acceptance.
- Use Fake coverage for spend limits, retries, conversation links, completion and unknown fields. Verify repeated resumes preserve read-only permissions. After reconnect, reconcile history before sending queued input and avoid replaying accepted turns. Preserve multiline paste and indentation without submitting.
- Record real cross-OS remote path evidence separately from fake-server coverage. Record Bedrock as implemented with runtime behavior unverified because the environment is unavailable. Implementation satisfies the Bedrock acceptance criterion. Exercise optional MCP startup and server-owned connected-app approval behavior without claiming unsupported environments were validated. Implementation also satisfies acceptance for Enterprise-only integrations. Record live Enterprise evaluation as waived and runtime behavior as unverified.
- Review changed UI in Visual Studio 2026 Light and Dark themes and confirm keyboard and accessibility behavior for thread links and slash completion.
