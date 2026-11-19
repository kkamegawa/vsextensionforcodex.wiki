# Visual Studio 2026 / .NET 10 Only, and Codex CLI 0.167 Minimum with 0.169 Features

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/vs2026-dotnet10-codex-cli-0-169_ja)

## Summary

Make the extension Visual Studio 2026 only (18.12 or later) on .NET 10, rewrite the codebase to use .NET 10 and C# 14 features, raise the minimum Codex CLI version to 0.167.0 with 0.169.0 as the target, and adopt four groups of app-server features added in 0.167–0.169.

## Tracking

Each phase is a parent issue. Its tasks are sub-issues.

| Type | Issue |
|---|---|
| Parent — Phase 0 | [#268 Revise design docs](https://github.com/kkamegawa/vsextensionforcodex/issues/268) |
| Sub-issue | [#273](https://github.com/kkamegawa/vsextensionforcodex/issues/273), [#274](https://github.com/kkamegawa/vsextensionforcodex/issues/274), [#275](https://github.com/kkamegawa/vsextensionforcodex/issues/275), [#276](https://github.com/kkamegawa/vsextensionforcodex/issues/276) |
| Parent — Phase 1 | [#269 Move to Visual Studio 2026 and .NET 10](https://github.com/kkamegawa/vsextensionforcodex/issues/269) |
| Sub-issue | [#277](https://github.com/kkamegawa/vsextensionforcodex/issues/277), [#278](https://github.com/kkamegawa/vsextensionforcodex/issues/278), [#279](https://github.com/kkamegawa/vsextensionforcodex/issues/279), [#280](https://github.com/kkamegawa/vsextensionforcodex/issues/280), [#281](https://github.com/kkamegawa/vsextensionforcodex/issues/281), [#282](https://github.com/kkamegawa/vsextensionforcodex/issues/282), [#283](https://github.com/kkamegawa/vsextensionforcodex/issues/283), [#284](https://github.com/kkamegawa/vsextensionforcodex/issues/284), [#285](https://github.com/kkamegawa/vsextensionforcodex/issues/285), [#286](https://github.com/kkamegawa/vsextensionforcodex/issues/286) |
| Parent — Phase 2 | [#271 Adopt .NET 10 and C# 14 features](https://github.com/kkamegawa/vsextensionforcodex/issues/271) |
| Sub-issue | [#295](https://github.com/kkamegawa/vsextensionforcodex/issues/295), [#296](https://github.com/kkamegawa/vsextensionforcodex/issues/296), [#297](https://github.com/kkamegawa/vsextensionforcodex/issues/297), [#298](https://github.com/kkamegawa/vsextensionforcodex/issues/298), [#299](https://github.com/kkamegawa/vsextensionforcodex/issues/299), [#300](https://github.com/kkamegawa/vsextensionforcodex/issues/300), [#301](https://github.com/kkamegawa/vsextensionforcodex/issues/301) |
| Parent — Phase 3 | [#270 Raise Codex CLI minimum to 0.167.0 and target 0.169.0](https://github.com/kkamegawa/vsextensionforcodex/issues/270) |
| Sub-issue | [#287](https://github.com/kkamegawa/vsextensionforcodex/issues/287), [#288](https://github.com/kkamegawa/vsextensionforcodex/issues/288), [#289](https://github.com/kkamegawa/vsextensionforcodex/issues/289), [#290](https://github.com/kkamegawa/vsextensionforcodex/issues/290), [#291](https://github.com/kkamegawa/vsextensionforcodex/issues/291), [#292](https://github.com/kkamegawa/vsextensionforcodex/issues/292), [#293](https://github.com/kkamegawa/vsextensionforcodex/issues/293), [#294](https://github.com/kkamegawa/vsextensionforcodex/issues/294) |
| Parent — Phase 4 | [#272 Adopt Codex CLI 0.167–0.169 features](https://github.com/kkamegawa/vsextensionforcodex/issues/272) |
| Sub-issue | [#302](https://github.com/kkamegawa/vsextensionforcodex/issues/302), [#303](https://github.com/kkamegawa/vsextensionforcodex/issues/303), [#304](https://github.com/kkamegawa/vsextensionforcodex/issues/304), [#305](https://github.com/kkamegawa/vsextensionforcodex/issues/305) |

## Background

Codex CLI 0.169.0 has been released. The extension supported a minimum of 0.161.0 and a target of 0.166.0, on Visual Studio 2022 17.14 or later with .NET 8. For Visual Studio 2026, out-of-process VisualStudio.Extensibility extensions run on .NET 10. Supporting only Visual Studio 2026 lets the whole codebase rely on .NET 10 and removes the version branches kept for older CLI releases.

Decisions:

- Visual Studio floor: 18.12. Visual Studio 2022 and .NET 8 are no longer supported.
- The net472 placeholder project `Codex.VisualStudio.Package` is deleted. `Codex.VisualStudio.Contracts` moves from netstandard2.0 to net10.0.
- .NET 10 and C# 14 features are applied across the codebase.
- Codex CLI: minimum 0.167.0, target 0.169.0. Only the latest patch release of each minor series is pinned and verified: 0.167.2 and 0.168.0 as regression versions, 0.169.0 as the target. Every 0.167.x release may connect. The 0.167.0 schema is generated once and compared with 0.167.2 as the evidence that the unverified 0.167.x releases are protocol-compatible; the result is recorded in the ADR and 0.167.0 is not pinned. If a newer patch or minor is released during this work, the pins move to it.
- All four feature groups are adopted: model provider switching, approval UI improvements, thread management, diagnostics and status display.

## Transition to Codex CLI 0.170

Phase 4 still delivers the four feature groups listed below, with CLI 0.169.0 as the acceptance target. [#326 and the 0.170 plan](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-170-support) track the new minimum of 0.168.0 and recommended 0.170.0. The general 0.168-compatible feature subset enters the compatibility matrix in [#331](https://github.com/kkamegawa/vsextensionforcodex/issues/331). Versioned answer display, MCP environment identity, and Enterprise MCP sign-in and OTLP guidance are tracked by [#328](https://github.com/kkamegawa/vsextensionforcodex/issues/328), [#329](https://github.com/kkamegawa/vsextensionforcodex/issues/329), and [#330](https://github.com/kkamegawa/vsextensionforcodex/issues/330), respectively.

The managed command checkpoint and policy-related paths remain in the Phase 4 implementation. Enterprise-specific acceptance is waived. Ordinary regression checks include the local approval policy that requires a direct decision for a managed checkpoint.

## Design

The work is design-first. Design documents and ADRs are revised before code changes, and the feature design is fixed from the generated 0.167–0.169 schemas and approved before the feature phase starts. Each phase lands as its own pull request, with one closing keyword per completed sub-issue.

Order of work: Phase 0, Phase 1, Phase 3, Phase 2, Phase 4. Phase 3 removes version gates from the same `CodexSessionService*.cs` files that the Phase 2 lock rewrite touches, so Phase 3 goes first to avoid conflicts. All files keep UTF-8 with BOM and CRLF line endings.

Platform:

- The project style stays `Microsoft.NET.Sdk` with explicit package references.
- The Visual Studio floor and the .NET target in the VSIX manifest come from the Extensibility SDK package version and the target framework. They are set explicitly only if the generated manifest is not `[18.12,)` and `net10.0`.
- The Worker is framework-dependent and is started through the `dotnet.exe` that Visual Studio provides, so it must target net10.0. Its roll-forward policy is decided in the design document.

Codex CLI contract:

- App-server payloads are read as JSON elements, with no generated types. Version differences are handled by feature tiers. The tiers are rebuilt as `Unsupported`, `Baseline` (0.167), `Tier168` and `Tier169`, and the gates for 0.163–0.166 are removed.
- The manifest separates the accepted minimum from the pinned versions. `scripts/validate-contract-manifest.ps1` no longer requires the minimum to be a regression version or to equal the lowest pinned release. Instead, the minimum must be in the same minor series as the lowest pinned release and must not be above it.
- Required follow-ups: `personality` deprecation, `thread/rollback` removal, default thread permissions serialized as a permission profile, `features.multi_agent` deprecation, and new terminal errors.
- Because payloads are read by hand, schema and method-name checks do not prove that decoding is correct. `doc/app-server-0-169-design.md` records a reviewed schema-to-parser mapping for every request, response, notification and server request whose shape changed between 0.166.0 and 0.169.0.

Features. Each group reuses the existing request helpers, notification dispatch, Worker contract records and presentation classes. Dynamic strings pass through `SafeMarkdownService`, log text through `ISecretRedactor`, and destructive operations through `IApprovalPolicyEngine`. Each group adds tests that show these paths cannot be bypassed.

| Group | Content |
|---|---|
| Model provider switching | On 0.169+, use `modelProvider/list`, provider-scoped `model/list`, `thread/start`, and gateway OAuth. An explicit default change uses `config/value/write` for `model_provider` when `canChangeDefault` allows it. Preserve the provider of existing and resumed conversations and explain configuration, policy and provider mismatch errors. |
| Approval UI improvements | Present the MCP tool name and available read-only, destructive, idempotent and open-world hints. With `experimentalApi`, declare `requiredHumanApproval` and require a direct decision for `humanCommand`. |
| Thread management | Archive and unarchive, confirm and authorize delete and revert, reload restored history, use experimental `thread/search` with a title-filter fallback, and list, filter and synchronize sections. |
| Diagnostics and status display | Show MCP startup failure and deferred-startup status, `sessionBudgetExceeded`, `tooManyDenials`, and `inferenceHookDenied` on 0.169+. Show assistant `item/completed.contentTokenCount` on 0.168+ and account security reminders on 0.169+. The approved design distinguishes deferred MCP startup from deferred history output. Historical tool output stays inline. |

Not adopted: Cloud connection, audio attachments, terminal-only features, Vertex AI and Bedrock setup wizards, message-board APIs, `userVerification/*`, animated image generation.

## Implementation phases

1. Phase 0 — Revise `doc/plan.md` and `doc/design.md`, add ADRs, generate the 0.167.2, 0.168.0 and 0.169.0 schemas, compare a one-off 0.167.0 schema with 0.167.2, and write `doc/app-server-0-169-design.md`.
2. Phase 1 — Retarget every project to net10.0, delete the net472 placeholder, update the Visual Studio SDK packages to 18.12, remove .NET 8-era pins, and update paths, CI, tests and documents. The paths include the Extension, Worker and Contracts output paths in `scripts/Test-VsixContents.ps1`, and the CI changes include the workflow comments about the 8.0 SDK. The non-blocking smoke test of the latest Codex CLI release stays in `ci.yml`.
3. Phase 3 — Update app-server-contract.json and its validator, the schema pin, the version constants and tiers, remove old gates and only those protocol fallbacks that the 0.167.0 stable schema proves unnecessary, follow the required protocol changes with the schema-to-parser mapping, and rebase the Fake app-server and tests. Keep filesystem permission read/write shapes while the minimum-version schema still defines them.
4. Phase 2 — Replace `lock` on objects with `System.Threading.Lock`, move to `GeneratedRegex`, `params ReadOnlySpan`, extension blocks and the `field` keyword, unify time access on `TimeProvider`, use the WebSocket keep-alive timeout, and use frozen collections on hot paths.
5. Phase 4 — Implement the four feature groups, one pull request per group.

## Verification

- Every phase: Release build with zero warnings and all Core and UI tests passing.
- Phase 1: `scripts/Test-VsixContents.ps1`, the manifest values `[18.12,)` and `net10.0`, and a manual check on Visual Studio 2026 18.12 that the tool window opens, the Worker starts and one turn completes, confirmed with screenshots.
- Phase 2: unchanged test expectations, with the concurrency tests run repeatedly after the lock rewrite.
- Phase 3: `scripts/validate-contract-manifest.ps1`, `scripts/verify-contract-surface.ps1` and `scripts/smoke-app-server.ps1` with real CLI 0.167.2 and 0.169.0, and a refused connection for CLI 0.166.0. Every changed shape in the schema-to-parser mapping has a test against the Fake app-server or real CLI. Version boundary tests cover 0.166.x, 0.167.0, 0.167.2, 0.168.0, 0.169.0, prerelease and build-metadata versions, and a version newer than the target.
- Phase 4: verify generally available features with real CLI 0.169.0 in Visual Studio 2026 and capture Light and Dark theme screenshots. Cover sanitization, redaction and approval-policy enforcement in ordinary regression. Enterprise-specific acceptance is waived.
- Completion: work and verification results recorded in `doc/task.md` with issue links.
