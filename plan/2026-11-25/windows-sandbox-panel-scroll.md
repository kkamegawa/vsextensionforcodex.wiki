# Scroll the Windows Sandbox Panel with the Transcript

Date: 2026-11-25
Related issue: [Issue #200](https://github.com/kkamegawa/vsextensionforcodex/issues/200) (closed; introduced the local sandbox preference and panel).
Status: Approved design and plan (2026-11-25).

[日本語](windows-sandbox-panel-scroll_ja)

## Problem

The Windows Sandbox panel is in a fixed status area above the conversation ListBox. It therefore remains visible while the conversation is scrolled and reduces the space available to read and run work in the tool window. The desired layout puts the panel at the top of the same vertical scroll surface as the conversation.

## Design

- Keep `Items` as the canonical conversation and history collection. Do not add a synthetic panel row to it or change transcript persistence, clearing, history accounting, or message identity.
- Add a UI projection collection for the existing virtualized ListBox. It contains a presentation-only sandbox header row followed by the same message view-model instances from `Items`; mirror collection changes incrementally.
- Render the Windows Sandbox panel from the header row inside the ListBox. Scrolling down moves it out of view; returning to the top restores it.
- Move the empty-thread welcome content into this same scrolling surface so it cannot cover the sandbox controls. Keep its guidance and suggestions available when the transcript is empty.
- Preserve the ListBox's recycling virtualization and pixel scrolling. Keep app-server notices, shell-command confirmation, and pending-interaction surfaces in their existing locations.
- Keep sandbox settings persistence, backend selection, setup commands, and next-local-server-start behavior unchanged. No wire or package changes.

## Implementation

1. Create and initialize the UI projection with a stable presentation-only header row.
2. Mirror `Items` add, remove, replace, move, and reset notifications into the projection with an index offset for the header.
3. Move the sandbox panel and empty-thread welcome markup into the projection's header template; remove the fixed sandbox card from the status area.
4. Keep the existing virtualized ListBox settings and all sandbox bindings and commands.
5. Add focused coverage for projection ordering and canonical `Items` isolation, and verify the XAML still enables recycling virtualization.

## Verification

- Run focused UI tests and warning-free Debug and Release solution builds.
- Locate Visual Studio Insider with `vswhere`; inspect screenshots with an empty conversation, a populated conversation scrolled away from the top, and the same conversation returned to the top.
- Confirm the sandbox settings and commands remain bound and unchanged, the header scrolls with transcript content, the empty-state guidance remains usable, and the ListBox retains recycling virtualization.

## Scope

This is a layout-only correction to the panel introduced by the completed Issue #200. It does not create a new issue or change the sandbox backend contract or persisted preference.
