# Codex Approval Mode Picker

Date: 2026-07-19
Tracking: Issue #75, sub-issues #76, #77, and #78

## Summary

Add a Codex approval-mode (permission) picker to the chat tool window,
equivalent to the picker in the ChatGPT desktop app: built-in presets
(Ask for approval / Approve on my behalf / Full access), a Custom
(config.toml) entry, and named profiles read from the Codex `config.toml`.

## Background

Today the extension only exposes the two-value Agent/Chat Mode combo. Chat
maps to `approvalPolicy=never` + `sandboxPolicy=readOnly`; Agent sends no
overrides. Users cannot choose the approval policy / sandbox combination the
way the ChatGPT desktop app allows.

User decisions:

- Scope includes both built-in presets and config.toml profiles (staged via
  sub-issues).
- The picker coexists with the existing Mode combo: enabled only in Agent
  mode, grayed out in Chat mode (Chat keeps the existing `never`/`readOnly`
  mapping).
- The selection persists across sessions in `ExtensionSettings`.

## Verified protocol facts

Verified against the bundled `schemas/codex_app_server_protocol.v2.schemas.json`:

- `approvalPolicy`: `untrusted` | `on-failure` | `on-request` | `never`
- `sandboxPolicy.type`: `readOnly` | `workspaceWrite` | `dangerFullAccess`
  (config.toml `sandbox_mode` is kebab-case and must be translated to the
  camelCase wire values)
- `turn/start` already carries `approvalPolicy` / `sandboxPolicy`
  (`CodexSessionService.StartTurnAsync`); the fake app-server echoes any
  string, so no fake changes are required.

### Preset to wire-value mapping

| Picker entry | approvalPolicy | sandboxPolicy | Persisted ID |
|---|---|---|---|
| Ask for approval | `untrusted` | `{type: workspaceWrite}` | `ask` |
| Approve on my behalf | `on-failure` | `{type: workspaceWrite}` | `auto` |
| Full access | `never` | `{type: dangerFullAccess}` | `full` |
| Custom (config.toml) — default | omitted | omitted | `custom` |
| Profile: `<name>` | profile `approval_policy` | profile `sandbox_mode` (kebab to camel) | `profile:<name>` |
| (Chat mode — picker disabled) | `never` | `{type: readOnly}` | — unchanged |

Security invariant: the picker only changes the Codex-side policy. The
Worker's `IApprovalPolicyEngine` and `ProtectedDirectoryPolicy` guardrails
stay active even with Full access (stated in the tooltip and docs).

## Sub-issue A — Built-in presets (end-to-end)

- `ExtensionSettings.cs`: add `ApprovalMode` (stable ID, not display string).
- `ChatViewModel.cs`: `ApprovalModes` collection, `SelectedApprovalMode`
  (persistence + stale-null write-back guard like `SelectedModel`),
  `IsApprovalPickerEnabled` precomputed bool, internal static mappers, and
  `CreateStartTurnRequestAsync` wiring (Chat unchanged; Agent uses the picker).
- `ChatToolWindowContent.xaml`: new ComboBox in the composer action row after
  the Mode combo; `IsEnabled` bound to the precomputed bool (no converters,
  Remote UI constraint); accessibility name "Approval mode".
- Tests in `ViewModelTests.cs`: mappers, Chat-mode ignore, enablement
  toggling, persistence.

No Contracts/Worker changes needed; `StartTurnRequest` already passes
arbitrary strings.

## Sub-issue B — config.toml profiles

- Hand-rolled minimal TOML reader (no new NuGet dependency), new
  `CodexConfigProfileReader.cs` in the Worker: only `[profiles.<name>]`
  headers (including quoted keys) and flat string keys `approval_policy` /
  `sandbox_mode` / `model`. Fail-soft: empty list plus diagnostics on any
  IO/parse error.
- Path resolution: `CODEX_HOME` if set, else the `.codex` folder in the user
  profile.
- `WorkerContracts.cs`: `CodexProfileInfo`, `ListProfilesResult`,
  `worker/profiles/list` RPC, contract version bump 10 to 11.
- `WorkerRpcService.cs` / `WorkerBridge.cs`: list pass-through
  (session-independent).
- `ChatViewModel.cs`: `PopulateProfilesAsync` (merge-not-clear, built-ins
  first), `profile:<name>` persisted IDs, fallback to Custom when a profile
  disappears.
- A profile's `model` is not applied (the Model combo owns model selection);
  `network_access` / `writable_roots` are deferred.
- Tests: new `CodexConfigProfileReaderTests.cs`, RPC round-trip, ViewModel
  merge/mapping/fallback.

## Sub-issue C — `/approve` slash command and docs

- Replace the hidden `/approve` placeholder in `SlashCommands.cs` with a
  visible setting command and a new `ApprovalMode` argument kind.
- `ExecuteApproveAsync` in `ChatViewModel.cs` (no args lists options; an
  argument matches IDs/display names/profile names); argument suggestions
  from `ApprovalModes`; informational message in Chat mode.
- Docs: slash-command references, design and implementation docs (picker,
  mapping table, guardrail invariant, profile reader).
- Tests: slash-command visibility, filtering, suggestions, execution.

## Risks / edge cases

- Older codex rejecting new values: surfaces via the existing turn-failure
  path; add version gating only if a known-bad version is reported.
- Corrupt/missing config.toml: empty profile list, built-ins keep working.
- Persisted profile no longer exists: fall back to Custom after profiles
  populate.
- Remote UI null write-back: reuse the `SelectedModel` guard.
- "Full access disables extension guardrails" misconception: explicitly
  documented as false.

## Verification

1. Solution build with TreatWarningsAsErrors (new files UTF-8 BOM + CRLF).
2. Both test projects.
3. Manual check in the VS experimental instance against the fake app-server:
   per-preset wire values, Custom omits overrides, Chat mode grays the picker,
   persistence across VS restarts, a `[profiles.dotnet-dev]` entry appears and
   maps, `/approve` with and without arguments.
4. One turn per preset against a real codex; the extension approval UI still
   appears for any server-emitted request even under Full access.
