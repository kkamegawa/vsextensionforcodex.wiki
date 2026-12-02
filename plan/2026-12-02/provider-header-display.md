# Show the Effective Model Provider in the Chat Header

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/provider-header-display_ja)

## Summary

Show the effective model provider as read-only text beside Sign out. New conversations use the provider marked as the configured default in the current provider catalog. Saved conversations use their stored provider name, with catalog and localized unknown-provider fallbacks.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #364](https://github.com/kkamegawa/vsextensionforcodex/issues/364) |
| Sub-issue | [Issue #365](https://github.com/kkamegawa/vsextensionforcodex/issues/365) |
| Sub-issue | [Issue #366](https://github.com/kkamegawa/vsextensionforcodex/issues/366) |
| Sub-issue | [Issue #367](https://github.com/kkamegawa/vsextensionforcodex/issues/367) |

## Background

Issue #350 removed provider selection and default-provider mutation from the composer so new conversations follow the Codex app-server configuration. The provider label for a saved conversation remained in the composer, while a new conversation had no visible provider name. A header label makes the effective provider visible beside the account action.

## Design

- Add Remote UI data members that resolve the current provider name from the catalog's configured default for new conversations and from the selected conversation for saved threads.
- Prefer the saved thread name, fall back to the catalog, and show the localized unknown-provider name when a saved provider is missing from both.
- Notify the header bindings when the provider catalog or selected conversation changes, and sanitize thread-provided names before display.
- Place a theme-aware read-only label beside Sign out. Truncate long names and expose the full name as a tooltip. Remove the duplicate provider label from the composer.

## Implementation phases

1. Expose the effective provider name and visibility through the serializable ViewModel contract.
2. Add the read-only provider label to the wrapping chat header.
3. Cover default, saved, unknown, owner-change, and binding behavior in UI tests, then update the English and Japanese design and task records.

## Verification

- Run the focused provider and Remote UI binding tests, the full Release UI suite, and the Release solution build with warnings treated as errors.
- Confirm the provider label beside Sign out in the Visual Studio Experimental Instance at normal and narrow widths in light and dark themes.
