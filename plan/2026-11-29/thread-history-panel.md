# Conversation History Panel and Reset

Date: 2026-11-29
Tracking: [Issue #304](https://github.com/kkamegawa/vsextensionforcodex/issues/304).
Status: Approved design and plan (2026-11-29).

[日本語](thread-history-panel_ja)

## Problem

The conversation-history surface is too small to show a useful number of conversations, can remain outside the Visual Studio tool window, and has no way to return from search or archive views to the initial list. This reduces the transcript area and leaves users without a clear recovery path.

## Design

- Keep the history surface in the Visual Studio tool-window visual tree. Do not use a WPF `Popup` or a separate window.
- Place the panel over the flexible transcript viewport and clip it to the tool-window view. Make the virtualized conversation list the primary, flexible region.
- Put selected-conversation details, related conversations, and management actions in a collapsed, height-bounded expander so they do not reduce the initial list area.
- Use Visual Studio's standard modal prompt (`VisualStudioExtensibility.Shell().ShowPromptAsync`) for Delete. It names the conversation, states that deletion cannot be undone and local file changes are preserved, and offers OK/Cancel with Cancel as the default. Cancel, Escape, or dismissing the prompt sends no mutation. OK rechecks owner, selected thread, app-server readiness, running-turn state, and linked children before dispatch. Revert confirmation remains in-panel.
- Add a distinct **Reset** command. It restores All conversations, unarchived, all sections, and no search; cancels active search and discards stale results; clears the history-row selection, related conversations, selected revert turn, expanded details, and pending delete/revert confirmation; then refreshes the list.
- Preserve the active conversation and transcript. Reset must not dispatch a server mutation or interrupt a running turn. Keep **Close** separate from Reset.
- Preserve history search, archive, section, read-state, linked-fork, delete, and revert behavior outside the reset operation.

## Implementation

1. Implement the ViewModel reset command and state transitions, including cancellation and stale-result fencing, while preserving the active conversation.
2. Move the history surface into the tool-window conversation tree; expand the list into the flexible viewport and place details/actions in the collapsed expander.
3. Replace Delete's in-panel confirmation row with the Visual Studio modal prompt, retaining the existing owner, selection, readiness, running-turn, linked-child, and dispatch safeguards. Keep Revert confirmation in-panel.
4. Build and run focused UI tests, inspect the modal in Visual Studio, capture an acceptance screenshot in the selected theme, and obtain Claude review before updating PR #340.

## Verification

- Cover the reset defaults, active-search cancellation, stale-result rejection, row-selection clearing, detail and confirmation dismissal, related-conversation clearing, active-conversation preservation, and absence of server mutation.
- Check the XAML contract for an in-tree history panel, a flexible host row, list virtualization/recycling, and bounded collapsed details.
- Verify that Delete opens a Visual Studio-owned modal prompt with Cancel as the default; Cancel, Escape, and dismissal send no mutation; and OK sends one delete only after guards are revalidated. Verify successful deletion refreshes the row away and Revert remains an in-panel confirmation.
- Run focused UI tests and a warning-free Release solution build.
- Locate Visual Studio Insiders with `vswhere`; verify the panel fits within the Codex tool window, the conversation list has useful height, and Reset returns the selected view to its initial state. One screenshot in the theme used for acceptance is sufficient.
- Obtain Claude review of the final implementation diff and address actionable findings before updating PR #340.

## Scope

This updates the history-panel usability work tracked by Issue #304. The Delete confirmation presentation changes to the standard Visual Studio modal prompt while the existing delete RPC and mutation semantics remain unchanged. Persisted settings, conversation data, and the app-server protocol are unchanged.
