# Codex CLI 0.170 support plan

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-170-support_ja)

## Background

The Visual Studio extension is adopting the Codex CLI 0.169 features tracked in [#272](https://github.com/kkamegawa/vsextensionforcodex/issues/272). This plan moves the minimum to 0.168.0 and adds the changes needed for 0.170.0. The recommended release is 0.170.0. The 0.169 feature work continues under its existing issues.

[Codex CLI 0.170.0 release](https://github.com/openai/codex/releases/tag/rust-v0.170.0)

## Scope and implementation order

### 1. Version policy and protocol

Raise the minimum CLI to 0.168.0 for local and remote connections. Reject 0.167.x and earlier after initialize and before initialized. Use 0.168 as the baseline and preserve existing 0.169 feature gates. Gate new 0.170 behavior on the applicable contract and negotiated capability.

- Update the version-policy ADR and bilingual design, supported-version metadata, user guidance and CI.
- Pin the Windows 0.170.0 release artifacts and hashes. Compare generated stable and experimental schemas with 0.168.0 and 0.169.0. Record parsing and Worker contract decisions for affected messages.
- Exercise the version boundary, prerelease precedence, build metadata and newer-version behavior. Coordinate with [#270](https://github.com/kkamegawa/vsextensionforcodex/issues/270) and [#272](https://github.com/kkamegawa/vsextensionforcodex/issues/272).

### 2. Assistant answer display

Adopt the version 1 answer display contract on 0.170 and record the change from the 0.169 design. Apply show with supported annotations, hide with the typed replacement, and block with a safe message for the supplied reason. Treat moderation marked true with absent, invalid or unsupported display instructions as suppressed. Keep ordinary answers without moderation metadata and preserve the 0.168 and 0.169 presentation paths.

For restored history, resume and forks, resolve the presentation before the first render. For live turns, keep streaming and replace or suppress the final display and copy target as soon as the completion carries the decision. Earlier deltas may already have been visible. Diagnostics must avoid copying raw suppressed payloads. Use the existing sanitization, redaction and safe link paths.

Cover show/hide/block, unsupported version or mode, absent metadata, streamed completion, restored history, resume, fork, copy and diagnostics.

[Upstream change #60904](https://github.com/openai/codex/pull/60904)

### 3. MCP server identity

Preserve the identity of same-named MCP servers when experimental multi_environment_mcp is active. Map the 0.170 public app-server fields for listing, resources and approvals before changing Worker or UI contracts. Preserve the server-provided identity through each supported operation. When distinct candidates exist and the target cannot be resolved, disable only the ambiguous action. Keep existing single-environment behavior and the diagnostics tracked in [#305](https://github.com/kkamegawa/vsextensionforcodex/issues/305).

Test distinct targets with identical names where the contract exposes identities, rejection of ambiguous actions and the default single-environment path.

[Upstream change #60905](https://github.com/openai/codex/pull/60905)

### 4. Enterprise MCP and OTLP

Support Enterprise-managed MCP sign-in through the status, action and error fields exposed by the public app-server contract. Bind account and sign-in state to the corresponding server and respect managed policy. Sanitize displayed messages and redact logs.

Document otel.headers_helper and otel.headers_helper_refresh_interval_ms for explicitly configured OTLP HTTP exporters. The CLI owns helper execution and credential refresh. Managed-requirement exporters are outside the helper's scope. Keep credentials and header values out of the UI and logs.

Enterprise-specific verification is waived. Record “Implemented, unverified in an Enterprise environment” in the implementation issue and release notes. The ordinary build and regression checks apply.

[Enterprise MCP changes in #60905](https://github.com/openai/codex/pull/60905) · [OTLP changes in #61028](https://github.com/openai/codex/pull/61028)

### 5. Acceptance

Run contract and smoke checks with CLI 0.168.0, 0.169.0 and 0.170.0. Verify that a real 0.167.2 is rejected and exercise local and remote version gates, prerelease precedence, build metadata and newer versions.

Use Fake app-server for answer presentation and same-name MCP routing. Exercise MCP OAuth cancellation and retry, reconnect transcript consistency, and whitespace in thread search. Verify UI changes in Visual Studio 2026 with Light and Dark theme screenshots. Require a warning-free Release build and passing Core and UI tests. Record results in the implementation tracking documents. Enterprise-specific verification is waived.

## Upstream changes

The compatibility audit records the experimental biometricType response field. WebRTC call setup belongs to the TUI. Cloud connections, realtime audio UI and Windows biometric authentication are outside this plan. The CLI supplies the oversized WebSocket request fallback and Windows file replacement fixes.

[Biometric response #60948](https://github.com/openai/codex/pull/60948) · [WebRTC #61172](https://github.com/openai/codex/pull/61172)

## Tracking

- [#326 Support Codex CLI 0.168–0.170 in Visual Studio](https://github.com/kkamegawa/vsextensionforcodex/issues/326)
- [#327 Raise the minimum CLI to 0.168.0 and target 0.170.0](https://github.com/kkamegawa/vsextensionforcodex/issues/327)
- [#328 Honor versioned assistant answer display instructions](https://github.com/kkamegawa/vsextensionforcodex/issues/328)
- [#329 Preserve MCP server identity across environments](https://github.com/kkamegawa/vsextensionforcodex/issues/329)
- [#330 Support enterprise MCP sign-in and OTLP configuration guidance](https://github.com/kkamegawa/vsextensionforcodex/issues/330)
- [#331 Verify the 0.168–0.170 compatibility matrix](https://github.com/kkamegawa/vsextensionforcodex/issues/331)
