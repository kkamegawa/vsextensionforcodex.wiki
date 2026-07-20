# Codex Thinking Speed (Service Tier) Picker

Date: 2026-07-20
Tracking: Issue #86
Status: Planned (implementation not started)

## Summary

Add a persistent "Speed" ComboBox to the chat composer action row that sets the
Codex thinking speed, implemented as the Codex **service tier**. The available
tiers are fetched from Codex via `model/list` (`serviceTiers` with
id/name/description and `defaultServiceTier` per model). The selection persists in
`settings.json` and applies to every turn via the existing
`StartTurnRequest.ServiceTier`.

Today the service tier is only reachable through the one-shot `/fast` slash
command (`nextServiceTier = "fast"`, next turn only).

## Design decisions

- New `ServiceTierOption` `[DataContract]` catalog following the approval-mode
  picker pattern. `DisplayText` prefers `ServiceTierInfo.Name` (the server already
  sends a human-readable name), falling back to a capitalized id; the model default
  is marked "(default)".
- The first option is a "Default" sentinel (`Id = ""`): no `serviceTier` field is
  sent on `turn/start`, deferring to the Codex configuration and preserving current
  behavior.
- Persistence: new `ExtensionSettings.ServiceTierId` key (stable id only, same
  rationale as `ApprovalModeId`).
- Model switch: repopulate options from the newly selected model. Keep the persisted
  id if the new model offers it; otherwise fall back to the Default sentinel without
  rewriting settings. Merge-in-place updates on the ObservableCollection.
- Precedence: the one-shot `/fast` command overrides the picker for exactly one turn
  (`ServiceTier = nextServiceTier ?? persisted value`).
  `SelectedModelSupportsFastTier()` and `ConsumeNextTurnSettings` remain unchanged.
- The picker is hidden when the selected model reports no service tiers
  (`HasServiceTierOptions` bound through the existing `BoolToVis`).
- Tier ids are normalized to the catalog's casing before being sent.
- `/status` shows the effective tier (one-shot > persisted > default).

## Contract / protocol impact

None. `ServiceTierInfo`, `ModelInfo.ServiceTiers`, `DefaultServiceTier`, and
`StartTurnRequest.ServiceTier` already exist end-to-end; `ContractVersions.Current`
stays at 12.

## Files to modify or create

- `src/Codex.VisualStudio.Extension/ServiceTierPresentation.cs` (new):
  `ServiceTierOption`, `ServiceTierCatalog.DefaultId`, pure `BuildOptions(ModelInfo?)`
  builder.
- `src/Codex.VisualStudio.Extension/ExtensionSettings.cs`: add `ServiceTierId`.
- `src/Codex.VisualStudio.Extension/ChatViewModel.cs`: options collection,
  selected-id property (persisting setter with stale-null guard), visibility flag,
  help text; `RefreshServiceTierOptions()` from `PopulateModelsAsync` and the
  `SelectedModel` setter; fallback in `CreateStartTurnRequestAsync`; `/status` line.
- `src/Codex.VisualStudio.Extension/ToolWindows/ChatToolWindowContent.xaml`:
  ComboBox in the composer WrapPanel after the model picker with automation name
  "Thinking speed".

## Tests

- `src/Codex.AppServer.Fake/Program.cs`: extend `model/list` with `serviceTiers`
  (e.g. standard/fast with names) and `defaultServiceTier` (one model stays
  tier-less); log `serviceTier` on turn start.
- `tests/Codex.VisualStudio.Ui.Tests/ViewModelTests.cs`: option building (Name
  preferred over id, default marker, sentinel first), persistence,
  `StartTurnRequest.ServiceTier` carries the picker value, model-switch fallback
  without settings rewrite, `/fast` one-shot precedence for exactly one turn,
  hidden state for tier-less models.

## Documentation

`doc/design.md`, `doc/implementation.md`, `doc/task.md`, and `doc/adr.md` (record
the one-shot-over-persistent precedence decision). Japanese UI localization is out
of scope; no localization infrastructure exists.

## Verification

1. `dotnet build` and `dotnet test` for both test projects.
2. Manual (VS experimental instance): the picker shows tiers for a tier-reporting
   model; select Fast and confirm every turn uses it and it survives a VS restart;
   `/fast` while the picker is Standard applies for one turn only; a model without
   tiers hides the picker.
3. The fake app-server log shows the `serviceTier` value sent on `turn/start`.
