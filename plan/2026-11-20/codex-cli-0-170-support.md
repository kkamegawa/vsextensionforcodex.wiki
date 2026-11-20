# Codex CLI 0.169–0.171 support plan

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-170-support_ja)

## Version policy

| Role | CLI version |
| --- | --- |
| Minimum for local and remote connections | 0.169.0 |
| Pinned regression releases | 0.169.1 and 0.170.0 |
| Pinned target and recommended release | 0.171.0 |

Use 0.169.0 for the minimum-version smoke test. Verify that its generated stable and experimental schemas match 0.169.1. Keep the existing Semantic Versioning precedence and the notice for versions newer than the target.

[Parent issue #326](https://github.com/kkamegawa/vsextensionforcodex/issues/326) · [0.169.1 release](https://github.com/openai/codex/releases/tag/rust-v0.169.1) · [0.170.0 release](https://github.com/openai/codex/releases/tag/rust-v0.170.0) · [0.171.0 release](https://github.com/openai/codex/releases/tag/rust-v0.171.0)

## Implementation

### 1. Migrate the version baseline

Update the version-policy ADR, bilingual design, contract manifest, build-time schema pin, CI matrix and setup guidance. Remove the 0.167 and 0.168 release pins, schema comparisons, regression fixtures and branches specific to those versions. Fold the 0.169 feature tiers into the baseline. Preserve optional-field handling, capability gates and protocol fallbacks needed by supported versions. At connection initialization, refuse versions below 0.169.0 and tell users to install the recommended 0.171.0 package. Retain old versions as rejection fixtures. Preserve the historical implementation records.

[#327](https://github.com/kkamegawa/vsextensionforcodex/issues/327) · [Previous contract phase #270](https://github.com/kkamegawa/vsextensionforcodex/issues/270)

### 2. Extend the four feature groups

- **Model providers.** Use stable `modelProvider/default/set` with `providerId` on 0.171.0 or later. Use the approved `config/value/write` path on 0.169 and 0.170. Keep `canChangeDefault`, perform one write per explicit action and refresh after success or an unknown outcome without replaying the write. Use the server's `model/list` response for catalog availability, including GPT-6.2 Sol and Astra. [#302](https://github.com/kkamegawa/vsextensionforcodex/issues/302) · [Default provider API](https://github.com/openai/codex/pull/61397) · [Model catalog](https://github.com/openai/codex/pull/62106)
- **Approvals and diagnostics.** Verify that a late completion from an earlier turn preserves the current approval and that a working-directory update preserves the permission profile. On 0.171, treat `workspaceRoutingReady` as a readiness update only after confirming the same owner. Use the existing invalidation path when the reason is unknown or omitted, or ownership differs. Display `bioPolicy` as a terminal denial without retry on 0.171, and use existing terminal handling on earlier releases. [#303](https://github.com/kkamegawa/vsextensionforcodex/issues/303) · [#305](https://github.com/kkamegawa/vsextensionforcodex/issues/305) · [Late completion](https://github.com/openai/codex/pull/61801) · [Permission profiles](https://github.com/openai/codex/pull/61195) · [Account updates](https://github.com/openai/codex/pull/62145) · [Policy error](https://github.com/openai/codex/pull/62176)
- **Thread management.** Keep section listing, filtering and synchronization on supported versions. On 0.171 with experimental API enabled, use `thread/search/stream` and its cancellation method. Sanitize partial results, correlate them by request and connection, ignore stale batches and replace provisional rows with the final page. On 0.169 and 0.170 with experimental API enabled, use one-shot search. Use the title filter without experimental API. On 0.171 handle expanded experimental read-state broadcasts for the current owner's known rows and refresh after reconnect. [#304](https://github.com/kkamegawa/vsextensionforcodex/issues/304) · [Streaming search](https://github.com/openai/codex/pull/62132) · [Read-state broadcasts](https://github.com/openai/codex/pull/61852)

The original Phase 4 acceptance still covers the four 0.169 feature groups. The later compatibility matrix covers the new behavior on the applicable versions. [#272](https://github.com/kkamegawa/vsextensionforcodex/issues/272)

### 3. Apply assistant answer display decisions

On 0.170 and later, buffer each assistant message body until the item completes and the display decision can be applied. Show progress during that interval. Apply `show`, `hide` or `block` before exposing content through display, copy or diagnostics. Suppress explicitly moderated content with missing, invalid or unsupported instructions. Show ordinary completed messages without moderation metadata. On interruption or disconnect discard pending text and use authoritative history. Apply the same decision before initial render for history, resume and fork. The 0.169 path retains its streaming behavior.

[#328](https://github.com/kkamegawa/vsextensionforcodex/issues/328) · [Versioned answer display](https://github.com/openai/codex/pull/60904)

### 4. Preserve MCP registration scope

Use the 0.171 public MCP contract to retain thread context, server name and registration `environmentId` through status, resources, tool calls, OAuth and approvals. A null environment identifies a thread-wide registration. A scoped status filter requires both `threadId` and `serverName`. Use selectors only on supported operations and suppress ambiguous actions. Keep the ordinary single-environment path and verify that same-named servers cannot receive each other's operations.

[#329](https://github.com/kkamegawa/vsextensionforcodex/issues/329) · [Multi-environment MCP](https://github.com/openai/codex/pull/60905) · [Registration scope](https://github.com/openai/codex/pull/61257)

### 5. Support Enterprise MCP and OTLP

Use the public sign-in, status and policy surfaces. The CLI owns authentication, token exchange and helper execution. Recommend 0.171 for an IdP that issues no refresh token. In 0.170, user-configured OTLP HTTP helpers apply to eligible user-configured exporters. In 0.171, system and MDM requirements can configure an absolute helper executable and an OTLP HTTP exporter in the same policy layer. Exclude cloud requirements. Keep credentials and header values out of the UI and log. Enterprise environment acceptance is waived. Record the limitation and apply ordinary build and regression checks.

[#330](https://github.com/kkamegawa/vsextensionforcodex/issues/330) · [Enterprise MCP sign-in](https://github.com/openai/codex/pull/62129) · [User-configured OTLP helper](https://github.com/openai/codex/pull/61028) · [Managed OTLP requirements](https://github.com/openai/codex/pull/62110)

## Verification

Land the version baseline first. Run stable and experimental schema generation, method and delta validation, and real CLI smoke tests for each pin and the minimum. Verify local and remote gates and reject real CLI 0.168.0 before `initialized`. Check prerelease ordering, build metadata and versions above the target. Exercise ordinary feature regressions across the applicable releases, use Fake app-server for response and routing edge cases, and capture Light and Dark theme screenshots in Visual Studio 2026 for UI changes. Require a warning-free Release build and passing Core and UI suites. [#331](https://github.com/kkamegawa/vsextensionforcodex/issues/331)

TUI workspaces, previews, composer Undo/Redo, custom status lines, device pairing and noninteractive remote `exec` remain CLI features. [0.171 release notes](https://github.com/openai/codex/releases/tag/rust-v0.171.0)
