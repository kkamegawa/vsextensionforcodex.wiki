# Codex App Server 0.164.0 Support, Minimum Version, and Shared Presets

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-164-support_ja)

## Summary

Upgrade the Visual Studio extension to Codex App Server 0.164.0, raise the minimum supported CLI to 0.161.0 for local and remote servers, and reject older or undeterminable servers. Add inline `/model` arguments, presets shared with the CLI, resumed thread settings, generated-image references, separated MCP status, diagnostic ZIP saving, and defined compaction behavior. New behavior is gated by a per-connection version tier.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #226](https://github.com/kkamegawa/vsextensionforcodex/issues/226) |
| Sub-issue | [Issue #227 — Contract 0.164.0 with a 0.161.0 minimumVersion](https://github.com/kkamegawa/vsextensionforcodex/issues/227) |
| Sub-issue | [Issue #228 — Version gating, feature tiers, and Worker v26](https://github.com/kkamegawa/vsextensionforcodex/issues/228) |
| Sub-issue | [Issue #229 — Inline /model arguments and CLI-shared presets](https://github.com/kkamegawa/vsextensionforcodex/issues/229) |
| Sub-issue | [Issue #230 — Resume, image, MCP, diagnostic ZIP, and compaction behavior](https://github.com/kkamegawa/vsextensionforcodex/issues/230) |
| Sub-issue | [Issue #231 — End-to-end verification and evidence](https://github.com/kkamegawa/vsextensionforcodex/issues/231) |

## Background

The [0.164.0 release](https://github.com/openai/codex/releases/tag/rust-v0.164.0) changes several things the extension uses:

- Inline `/model` and `/permissions` arguments.
- Ten `/presets` slots stored in `tui.presets`.
- Generated images stored as attachment-store references.
- MCP tool-list metadata.
- A `feedback/save` method that writes a diagnostic ZIP.
- Server-side fixes: resume now restores saved thread settings instead of global defaults, finds compressed histories, and no longer keeps partial summaries after a failed compaction.

Remote servers may still run 0.161.0 to 0.163.0, which return global defaults on resume and lack these methods. 0.159.1 support needed fallbacks that no supported user still requires.

## Design

**Versions and contract**

- The minimum supported version is 0.161.0, the target is 0.164.0, and the regression versions are 0.163.0, 0.162.1, and 0.161.0. 0.159.1 is unsupported.
- The contract manifest moves to schema version 3 with a required `minimumVersion`. Validation requires it to be the lowest pinned version and one of the regression versions. The Worker's version constants are tested against the manifest.

**Version determination**

- The version comes only from the first `userAgent` token of the `initialize` response. It is compared with Semantic Versioning precedence: build metadata is ignored, and a prerelease sorts below its release.
- An unknown version, `0.0.0`, or anything below 0.161.0 is rejected before `initialized`, as a non-retryable failure that keeps the settings available.
- A version newer than the target is accepted.

**Feature tiers**

| Tier | Condition | Features |
|---|---|---|
| Baseline | 0.161.0 or later | Existing features, `/model` arguments, `/permissions` |
| 0.163 | 0.163.0 or later | Local MXC opt-out, experimental read state |
| 0.164 | 0.164.0 or later | Presets, resume settings, image references, MCP status split, diagnostic ZIP |

**`/model`**

- Arguments are parsed exactly like the CLI 0.164.0 slash-command parser and validated before anything is applied.
- `standard` is sent as `default`.
- Omitting the speed keeps a supported tier. Otherwise the speed falls back to normal, with a notice.

**Presets**

- Slots are read from `config/read` layers with the workspace `cwd`.
- Each slot is written with a single `config/batchWrite` edit to `tui.presets.<digit>`, guarded by `expectedVersion`.
- A slot defined by a non-user layer cannot be edited. A slot that a non-user layer also defines cannot be deleted.
- Recalling a slot fills the composer and never sends it.

**0.164 tier behavior**

- Resume applies the model, effort, and tier together. A null tier means normal speed.
- `fileId` is treated as an unresolvable reference.
- MCP authentication, runtime state, and tool discovery are shown separately, and `toolListMeta` is never exposed.
- The diagnostic ZIP is saved only on explicit request, with logs off by default. An existing path is rejected, and a lost connection is reported as unconfirmed with no resend.

**Compaction (all tiers)**

- Displayed history always comes from the server.
- A failure leaves history unchanged and is not retried.
- Older tiers document the remaining upstream limitations instead of working around them.

## Implementation phases

1. Contract and versions: manifest schema v3, pin 0.164.0 and 0.161.0, remove 0.159.1, and generate and compare the schemas for four versions.
2. Version gate and Worker: Semantic Versioning determination, rejection, tiers, removal of the 0.159.1 fallbacks, and Worker contract v26.
3. Input and presets UI: `/model` parser parity, the `/permissions` queue hold, and the presets panel.
4. State, images, MCP, diagnostics, and compaction UI.
5. Integrated verification and bilingual records.

## Verification

- Contract scripts validate 0.164.0, 0.163.0, 0.162.1, and 0.161.0 on both surfaces, and enforce `minimumVersion`.
- Rejection cases: 0.159.1, 0.160.x, a 0.161.0 prerelease, `0.0.0`, and an invalid `userAgent`, with no recovery loop. Supported versions connect with the correct tier.
- `/model` parser parity, preset layer rules and conflicts, resume per tier, image formats, MCP combinations, and diagnostic save cases.
- A real 0.164.0 CLI: compaction followed by a resume after restart, and Windows MXC startup.
- Core, UI, and Fake tests and Debug and Release builds pass with zero warnings, and the VSIX inspection passes.
- Experimental Instance screenshots across themes, narrow widths, Japanese, keyboard operation, and screen-reader output.
