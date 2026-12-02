# Visual Studio SDK 18.12 Settings and Search

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/vs-sdk-18-12-settings-search_ja)

## Summary

Adopt the Visual Studio 18.12 SearchBox common control for conversation history and transcript search. Evaluate Unified Settings for the Experimental API and local Windows sandbox preferences, subject to the approved user/profile-scope gate. Multi-payload support is excluded because this extension targets Visual Studio 2026 and .NET 10 only.

## Tracking

| Type | Issue |
|---|---|
| Parent | [Issue #369](https://github.com/kkamegawa/vsextensionforcodex/issues/369) |
| Sub-issue | [Issue #370](https://github.com/kkamegawa/vsextensionforcodex/issues/370) |
| Sub-issue | [Issue #371](https://github.com/kkamegawa/vsextensionforcodex/issues/371) |
| Sub-issue | [Issue #372](https://github.com/kkamegawa/vsextensionforcodex/issues/372) |

## Background

Visual Studio 18.12 adds SDK support for Unified Settings and common controls. The compatibility-model announcement also describes multiple SDK-targeted VSIX payloads; that capability does not apply to this extension's supported platform set.

The Visual Studio settings experience can scope values to a user or a solution. The VisualStudio.Extensibility settings API reads the effective value from the most relevant persisted scope, and the stable API does not expose a way to force or distinguish a user-only write. The approved design requires the Experimental API and local sandbox backend preferences to stay user/profile-scoped. Therefore, retain their existing in-tool controls and JSON storage until the SDK can guarantee or reliably identify the required scope. Do not add duplicate Unified Settings entries.

## Design

### History and transcript search

Use the Visual Studio Shell.Styles SearchBox for both existing search surfaces. Route its Searching and Cleared events through Remote UI command bindings, passing the current query as a command parameter so the command does not depend on delayed two-way property synchronization.

Disable recent-item support so conversation search queries are not retained by the control. Keep the existing search result, cancellation, clearing, history paging, and transcript navigation behavior. Preserve keyboard and accessibility affordances, including search submission, clear, transcript-search close, labels, and status announcements.

### Extension preferences

Keep the Experimental API checkbox and local Windows sandbox backend selector backed by ExtensionSettings JSON. Do not migrate them to Unified Settings because solution-level overrides are available and the stable settings API has no user-only scope selector or scope-identification result. Revisit migration only when a supported API can preserve the approved scope contract and it passes two-solution acceptance.

### Compatibility boundary

Do not add multiple SDK targets, VS 2022 payloads, .NET 8 targets, or Marketplace multi-payload publishing. Keep the existing Visual Studio 2026 / .NET 10 support boundary.

## Implementation phases

1. Verify and record the Unified Settings scope gate; preserve the existing preference storage when it fails. (Issue #370)
2. Replace history and transcript search inputs with SearchBox and preserve the current search behavior. (Issue #371)
3. Add regression coverage, document the decision, and complete supported Visual Studio acceptance. (Issue #372)

## Verification

- Confirm SearchBox's 18.12 public properties and Searching/Cleared events, and validate the Remote UI command bindings.
- Run focused UI regressions and the repository's Release build and test suites with warnings treated as errors.
- Inspect the tool window in a Visual Studio Experimental Instance for focus, keyboard, accessibility, and narrow-width behavior.
- Run the required UI acceptance on Visual Studio 18.12. Results from a later SDK minor version do not satisfy the 18.12 acceptance gate.


## References

- [Compatibility model announcement](https://devblogs.microsoft.com/visualstudio/a-new-compatibility-model-for-visual-studio-extensions/)
- [Common controls for Visual Studio 2026 version 18.12](https://learn.microsoft.com/en-us/visualstudio/extensibility/visualstudio-extensibility/advanced/common-controls?view=visualstudio)
- [VisualStudio.Extensibility settings and options](https://learn.microsoft.com/en-us/visualstudio/extensibility/visualstudio-extensibility/recipes/settings?view=visualstudio)
- [Visual Studio settings and user or solution scope](https://learn.microsoft.com/en-us/visualstudio/ide/visual-studio-settings?view=visualstudio)
- [Remote UI](https://learn.microsoft.com/en-us/visualstudio/extensibility/visualstudio-extensibility/how-it-works/remote-ui?view=visualstudio)
