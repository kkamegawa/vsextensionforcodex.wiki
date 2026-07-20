# Codex Reasoning Effort Picker

Date: 2026-07-20
Tracking: Issue #85
Status: Planned (implementation not started)

## Summary

Add a persistent "Reasoning" ComboBox to the chat composer action row (next to the
approval-mode picker) that sets the Codex reasoning effort (thinking level). The
available levels are fetched from Codex via `model/list`
(`supportedReasoningEfforts` / `defaultReasoningEffort` per model). The selection
persists in `settings.json` and applies to every turn.

Today the reasoning effort is only reachable through the one-shot `/reasoning`
slash command, which applies to the next turn only.

## Design decisions

- New `ReasoningEffortOption` `[DataContract]` catalog following the approval-mode
  picker pattern (`ApprovalModeOption`). Remote UI forbids value converters, so the
  ViewModel precomputes all display strings.
- The first option is a "Default" sentinel (`Id = ""`): no `effort` field is sent on
  `turn/start`, deferring to the model default and preserving current behavior.
- Persistence: new `ExtensionSettings.ReasoningEffortId` key (stable id only, same
  rationale as `ApprovalModeId`).
- Model switch: repopulate options from the newly selected model. Keep the persisted
  id if the new model supports it; otherwise fall back to the Default sentinel
  without rewriting settings (only user gestures persist). Use merge-in-place
  updates on the ObservableCollection; Clear+Add triggers the Remote UI stale-null
  write-back.
- Precedence: the one-shot `/reasoning` command overrides the picker for exactly one
  turn (`Effort = nextReasoningEffort ?? persisted value`). `ConsumeNextTurnSettings`
  keeps working unchanged.
- The picker is hidden (not disabled) when the selected model reports no reasoning
  efforts (`HasReasoningEffortOptions` bound through the existing `BoolToVis`).
- Effort ids are normalized to the catalog's casing before being sent.
- `/status` shows the effective effort and marks a pending one-shot as
  "(next turn only)".

## Contract / protocol impact

None. `ModelInfo.SupportedReasoningEfforts`, `DefaultReasoningEffort`, and
`StartTurnRequest.Effort` already exist end-to-end; `ContractVersions.Current`
stays at 12.

## Files to modify or create

- `src/Codex.VisualStudio.Extension/ReasoningEffortPresentation.cs` (new):
  `ReasoningEffortOption`, `ReasoningEffortCatalog.DefaultId`, pure
  `BuildOptions(ModelInfo?)` builder.
- `src/Codex.VisualStudio.Extension/ExtensionSettings.cs`: add `ReasoningEffortId`.
- `src/Codex.VisualStudio.Extension/ChatViewModel.cs`: options collection, selected-id
  property (persisting setter with stale-null guard), visibility flag, help text;
  `RefreshReasoningEffortOptions()` from `PopulateModelsAsync` and the
  `SelectedModel` setter; fallback in `CreateStartTurnRequestAsync`; `/status` line.
- `src/Codex.VisualStudio.Extension/ToolWindows/ChatToolWindowContent.xaml`:
  ComboBox in the composer WrapPanel after the model picker with automation name
  "Reasoning effort".

## Tests

- `src/Codex.AppServer.Fake/Program.cs`: extend `model/list` with
  `supportedReasoningEfforts` and `defaultReasoningEffort` (one model stays without
  efforts to exercise the hidden state); log `effort` on turn start.
- `tests/Codex.VisualStudio.Ui.Tests/ViewModelTests.cs`: option building (sentinel
  first, default marker), persistence, `StartTurnRequest.Effort` carries the picker
  value, model-switch fallback without settings rewrite, `/reasoning` one-shot
  precedence for exactly one turn, stale-null write-back guard.

## Documentation

`doc/design.md`, `doc/implementation.md`, `doc/task.md`, and `doc/adr.md` (record
the one-shot-over-persistent precedence decision). Japanese UI localization is out
of scope; no localization infrastructure exists.

## Verification

1. `dotnet build` (TreatWarningsAsErrors) and `dotnet test` for both test projects.
2. Manual (VS experimental instance): the picker shows the model's efforts; pick one,
   send a turn, restart VS and confirm the selection survives; switch to a model
   without efforts and confirm the picker hides; `/reasoning <level>` applies for one
   turn only.
3. The fake app-server log shows the `effort` value sent on `turn/start`.
