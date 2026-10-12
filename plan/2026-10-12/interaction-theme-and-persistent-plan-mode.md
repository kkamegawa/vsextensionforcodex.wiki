# Interaction Theme Colors and Persistent Plan Mode

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/interaction-theme-and-persistent-plan-mode_ja)

## Summary

Restore readable theme colors for pending interactions and expose a persistent Plan mode checkbox in the composer. Approved on 2026-10-12.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #192](https://github.com/kkamegawa/vsextensionforcodex/issues/192) |
| Theme colors | [Issue #193](https://github.com/kkamegawa/vsextensionforcodex/issues/193) |
| Persistent Plan mode | [Issue #194](https://github.com/kkamegawa/vsextensionforcodex/issues/194) |

## Background

Pending question cards can show dark text on a dark Visual Studio background. Their nested templates and choice controls cannot rely on the root foreground alone. Plan mode is currently consumed after one successful turn and has no explicit composer control for disabling it.

## Design

- Pair pending-interaction text and backgrounds with Visual Studio dynamic theme resources. Cover question, permission, command-approval and MCP form text, and RadioButton/CheckBox content, glyphs and interaction states. Preserve existing selected-surface styles, keyboard focus and accessibility.
- Add a two-way Plan mode checkbox beside the composer settings in the existing wrapping row. `/plan` and `/plan <prompt>` enable the same state. The state survives successful, failed, completed and interrupted turns until explicitly unchecked.
- Snapshot the selected mode when preparing a turn. Disabling sends collaboration mode `default` explicitly on the next turn; omitting the field cannot be relied upon to clear server state. Changes do not alter an already running turn.
- Keep mode state with its conversation and owner, including same-owner draft/recovery paths. Do not leak it into another conversation or account/endpoint owner. Preserve existing owner-generation guards.
- Keep package versions, approval policies, secret redaction and untrusted-input handling unchanged. Update English documentation and matching Japanese translations.

## Implementation phases

1. Record the final design, then implement theme pairings and themed choice controls under #193.
2. Implement persistent Plan mode, composer binding, slash/status consistency and recovery under #194.
3. Add regression coverage, build and inspect the packaged raw XAML, and record visual evidence and any unavailable checks.

## Verification

Cover consecutive Plan turns, explicit disabling, failed starts, changes during start, conversation/owner switching and recovery. Exercise actual WPF rendering and inspect Dark, Light/Blue, High Contrast, live theme switching, keyboard focus and narrow-width wrapping. Run the relevant UI/Core suites and warning-free solution builds. Verify the packaged raw XAML matches the source. Missing Experimental Instance evidence remains incomplete and must not be reported as passed.
