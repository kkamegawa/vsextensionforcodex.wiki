# Unify Built-in Commands and Skill Invocation in the Slash Menu

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/plan-2026-08-11-unified-slash-menu-skill-invocation_ja)

Date: 2026-08-11
Tracking: [Issue #140](https://github.com/kkamegawa/vsextensionforcodex/issues/140)
Baseline: `main` at `249b2c4`

## Background

The current extension requires users to switch into a separate skill mode before
selecting a skill. The target experience is one slash menu, like the ChatGPT app,
where built-in commands and locally available skills are presented together. The
existing Worker skills discovery remains the retrieval baseline; this plan defines
the final invocation surface and its turn-input handoff.

The invocation portions of the historical [Codex Custom Skills Support](https://github.com/kkamegawa/vsextensionforcodex/wiki/plan-2026-08-04-skills-support)
plan are superseded by this plan. Its Worker discovery and protocol findings remain
useful background and are not rewritten.

## Product decisions

- One slash query opens one inline, non-popup candidate list.
- Built-in commands appear first, followed by a `Skills` group.
- Selecting a skill attaches a removable chip while keeping the normal composer active.
- One skill may be attached per turn; selecting another replaces the current selection.
- Skill identity is the exact `Name + Scope + Path` tuple.
- Disabled skills remain visible as non-selectable status rows.
- Busy turns do not silently drop a skill; skill rows remain unavailable until a new
  turn can carry the structured input.
- `#` file suggestions and slash candidates are mutually exclusive overlays.
- `/skill`, `/skills`, and inline `$skill` invocation are out of scope for this UX.

## Information architecture

The candidate list is a single virtualized `ListBox` with deterministic grouping:

1. Built-in commands, with their existing argument affordances.
2. A `Skills` header followed by skill rows.
3. Passive status rows for loading, empty, disabled, truncated, and error states.

Skill rows expose only the information needed to choose safely: display name,
description, scope, enabled state, and independently validated app-server interface
metadata. A selected skill is represented by a removable chip with a stable
automation name. The list and chip must use Visual Studio theme
foreground/background resource pairs in Dark, Light, Blue, and High Contrast themes.

### Safe app-server metadata adoption

The app-server `interface` and `dependencies.tools` metadata is adopted with
independent field validation and safe fallbacks:

- **`iconSmall`** is the only icon accepted initially. The Worker resolves it under
  the skill root (including symlink containment), accepts PNG only, and enforces a
  256 KiB, 512x512, single-frame cap. A Worker `worker/skills/icon/read` operation
  returns bytes; the Extension decodes and re-encodes them into an extension-owned
  SHA-256 cache. Remote UI receives only a safe cache URI, never a raw path. Invalid
  or unavailable icons use a fixed glyph. `iconLarge` and SVG are out of scope.
- **`brandColor`** is accepted only as strict `#RRGGBB`, normalized before use, and
  applied only to a small accent or glyph decoration. It is never used as arbitrary
  text background. High Contrast always uses Visual Studio theme resources.
- **`defaultPrompt`** is passed through `ISecretRedactor`, control characters are
  removed, and length is capped at 4096 before `SafeMarkdownService` rendering in
  the Extension. It is shown as an optional suggestion after the skill chip and is
  inserted only after an explicit user action when the composer is empty; it never
  overwrites text or auto-sends.
- **`dependencies.tools`** is display-only metadata. The contract exposes at most 16
  entries with `type`, `value`, and `description`; raw URL and command fields are
  not exposed to Remote UI. The UI shows a badge or tooltip, performs no readiness
  check, execution, installation, or auto-approval, and maps unknown types to a
  generic label.

All dynamic app-server text follows the existing boundary: Worker logs use
`ISecretRedactor`, Extension display text uses `SafeMarkdownService`, and raw paths
are not Remote UI data members. A malformed metadata field falls back independently
without hiding the rest of the skill row.

## Protocol and state contract

- Add nullable `StartTurnRequest.Skill` containing `Name`, `Scope`, and `Path`.
- Serialize the turn item as `{ "type": "skill", "name": "...", "path": "..." }`.
- Add a Worker-to-extension `SkillsChanged` bridge event.
- Maintain a Worker skill cache with invalidation, generation guards, and enabled-state
  validation immediately before `turn/start`.
- Validate the selected exact identity against the current catalog; never trust a
  stale row or silently discard a selection.
- During a busy turn, keep the existing composer state but prevent a skill selection
  from entering a request path that cannot carry structured skill input.
- Add the validated metadata fields to the v15 `SkillInfo` contract and add the icon
  read operation; keep raw path values out of Remote UI data members.

## Implementation phases

### 1. Contract and Worker bridge

Define the v15 protocol DTO, serializer, bridge event, cache invalidation, and
generation guard. Preserve the existing Worker discovery behavior and make the
selected identity validation explicit.

### 2. Unified presentation model

Create a presentation model separate from the wire DTO. Merge built-in command
definitions and the Worker skill catalog into one filtered candidate source while
preserving the existing command argument behavior.

### 3. Composer interaction

Add the inline grouped list, skill chip, replacement/removal behavior, keyboard
navigation, automation names, disabled/status rows, and mutually exclusive `#` file
overlay behavior. Keep the normal composer active after selection.

### 4. Turn handoff and resilience

Wire the selection into `turn/start`, reject stale or disabled identities, handle
loading/error/truncated states, and ensure `SkillsChanged` cannot repopulate the UI
from an older generation.

### 5. Documentation and tests

Add English documentation and a matching `_ja.md` counterpart. Cover Worker,
ViewModel, serialization, keyboard, accessibility, and XAML/theme regressions.
Add parser-cap, redaction, strict color, dependency display, icon containment/
symlink/format/pixel/cache-race, explicit prompt insertion, and raw-data-member
regression tests.

## Verification

- Run the warnings-as-errors build and focused Worker, ViewModel, serialization, and
  UI tests.
- Verify that built-in commands, skills, replacement, removal, disabled rows, and
  `#` file suggestions behave deterministically.
- Inspect Dark, Light, Blue, and High Contrast Experimental Instance screenshots at
  narrow width and 200% DPI.
- Verify rebuilt, VSIX, and deployed DLL hashes plus embedded XAML before relying on
  screenshots.
- Confirm no skill is silently dropped during a busy turn or after a catalog
  invalidation.
- Confirm metadata adoption never exposes a raw path, URL, command, secret, or
  unvalidated image to Remote UI.

## Non-goals

- No separate skills panel or mode/toggle is introduced by this plan.
- No new NuGet package, `.vsct` command, or in-process extension package is required.
- `iconLarge`, SVG, arbitrary brand-color backgrounds, automatic prompt insertion or
  send, dependency readiness checks, execution, installation, and auto-approval are
  not included.
- Historical issues are not reopened or rewritten; this plan supersedes only their
  invocation-surface proposals.
