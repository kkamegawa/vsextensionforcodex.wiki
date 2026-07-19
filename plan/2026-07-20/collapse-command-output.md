# Collapse Command Output in the Chat Transcript

Date: 2026-07-20
Tracking: Issue #80, sub-issues #81, #82, and #83
Status: Approved

## Summary

Command execution output (`Command` role, `CommandOutputDelta` items) currently
renders at full length in the chat transcript, consuming large vertical space.
Render it collapsed by default — first 3 lines as a preview plus an expand button
labeled with the hidden line count ("▶ +N lines"), toggling to the full output —
similar to Claude Code / Codex CLI.

Decisions:

- Always collapsed (not threshold-based). Outputs of 3 lines or fewer render
  fully with no button.
- Collapsed view = first 3 lines preview + line-count button (not header-only).

Out of scope: worker/contract changes. The `StreamingBuffer` 2 MiB cap and
`ConversationEventKind` stay as-is. This is purely an extension-side change
(view model + Remote UI XAML).

## Key constraints (Remote UI)

- `ChatToolWindowContent` is a `RemoteUserControl`: no code-behind, no custom
  converters, every bound property must be `[DataMember]` on a `[DataContract]` type.
- Reuse the established collapse idiom used by reasoning items: toggle `Button` +
  `IsCollapsed` bool + `Visibility` DataTriggers. Do not introduce `Expander`.
- `TreatWarningsAsErrors`, UTF-8 BOM, CRLF, English comments.

## Changes

### 1. `src/Codex.VisualStudio.Extension/ChatViewModel.cs` — `ChatItemViewModel`

- Add `CommandPreviewLineCount = 3` and backing fields for the preview text and
  hidden line count.
- Constructor: command items also start collapsed
  (`kind is ReasoningSummaryDelta or CommandOutputDelta`), then compute the preview.
- `Text` setter: recompute the preview on every change so the streaming
  delta-append path is covered with no changes to `OnConversationEventAsync`.
- New `[DataMember]` properties:
  - `CollapsedPreviewText` — first 3 lines, trailing `\r`/`\n` trimmed.
  - `HasCollapsibleCommandOutput` — true only when hidden lines exist; gates
    button and preview visibility so short output renders fully with no button.
  - Non-DataMember `HiddenLineCount` for tests.
- Generalize `CollapseButtonText` by kind, keeping reasoning values identical:
  command collapsed → "▶ +1 line" / "▶ +{n} lines"; expanded → "▼ Collapse";
  reasoning → "▶ Reasoning" / "▼ Reasoning" (unchanged).
- Private `UpdateCommandPreview()`: no-op unless a command item. Single
  `IndexOf('\n')` scan (no full-buffer `Split` per delta). One logical line per
  `\n` plus a final partial line when the text does not end with `\n` — a trailing
  `\n` must not count as a hidden line. Raise change notifications only when
  values change.

### 2. `src/Codex.VisualStudio.Extension/ToolWindows/ChatToolWindowContent.xaml`

- Collapse button: add a `MultiDataTrigger` (`IsCommandItem` +
  `HasCollapsibleCommandOutput` → `Visible`) alongside the existing
  `IsReasoningItem` trigger; add `AutomationProperties.HelpText`.
- New preview `TextBlock` bound to `CollapsedPreviewText`, monospace styling
  matching the command text (Consolas 11, window text brush), visible via a
  three-condition `MultiDataTrigger` (`IsCommandItem` + `IsCollapsed` +
  `HasCollapsibleCommandOutput`).
- Main text `TextBlock`: add the mirroring three-condition trigger that hides
  the full text while collapsed. Only `Visibility` is set, so there is no
  conflict with the monospace font triggers.

### 3. Tests

`tests/Codex.VisualStudio.Ui.Tests/ViewModelTests.cs`

- Update `ChatItemViewModel_CommandItem_KindFlags`: command items now start
  collapsed; short output asserts no collapse affordance.
- New tests: long output preview and hidden count; short output including the
  trailing-newline edge; singular "+1 line" label; toggle to "▼ Collapse";
  streaming deltas keep the item collapsed with a frozen 3-line preview while
  the count ticks up.
- Reasoning collapse tests must pass unchanged.

`tests/Codex.VisualStudio.Ui.Tests/TranscriptPresentationTests.cs`

- XAML-as-XML assertions for the preview TextBlock (monospace, theme brush,
  three-condition visibility trigger), the main TextBlock hide trigger, and the
  collapse button visibility triggers.

## Verification

- `dotnet build` (warnings as errors), then the UI test project, then the full
  solution test run.
- Manual: in the VS experimental instance with a real codex session, run a
  prompt that executes a multi-line command; confirm the Command card shows
  3 lines + "▶ +N lines", expanding shows "▼ Collapse", short outputs show no
  button, and the card height stays fixed while output streams.
