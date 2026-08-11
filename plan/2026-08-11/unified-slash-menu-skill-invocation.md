# Unify Built-in Commands and Skill Invocation in the Slash Menu

[日本語](unified-slash-menu-skill-invocation_ja)

Date: 2026-08-11
Tracking: [Issue #140](https://github.com/kkamegawa/vsextensionforcodex/issues/140)
Baseline: `main` at `249b2c4`

## Background

The current extension requires users to switch into a separate skill mode before
selecting a skill. The target experience is one slash menu, like the ChatGPT app,
where built-in commands and locally available skills are presented together. The
existing Worker skills discovery remains the retrieval baseline; this plan defines
the final invocation surface and its turn-input handoff.

The invocation portions of the historical [Codex Custom Skills Support](skills-support)
plan are superseded by this plan. Its Worker discovery and protocol findings remain
useful background and are not rewritten.

## Product decisions

- One slash query opens one inline, non-popup candidate list.
- Built-in commands appear first, followed by a `Skills` group.
- Selecting a skill attaches a removable chip while keeping the normal composer active.
- One skill may be attached per turn; selecting another replaces the current selection.
- Skill identity is the exact `Name + Scope + Path` tuple.
- Disabled skills remain visible as non-selectable status rows.
- Busy/WaitingForApproval turns allow skill selection, replacement, and removal. While
  a skill is pending, Send/steer is disabled and the user is told to wait or remove
  the chip. The chip is cleared only after a successful subsequent `turn/start`.
- `#` file suggestions and slash candidates are mutually exclusive overlays.
- `/skill`, `/skills`, and inline `$skill` invocation are out of scope for this UX.
- The slash trigger stays anchored at the start of the composer text (`/` at
  index 0); Remote UI cannot read caret position (ADR-001), so a true mid-text
  trigger is not feasible in this UX.
- Skill candidate matching uses the entire remainder of the text after `/` as
  the query, because skill names may contain spaces or dots (`NormalizeSkillName`
  permits both) and the existing parser would otherwise split them at the first
  whitespace, making a skill like `write tests` unreachable.
- When a skill name collides with a built-in command name, or with another
  skill in a different scope, built-in commands render first and skill rows
  carry a scope badge; execution stays unambiguous because it goes through the
  selected chip, never through free-text re-parsing.
- The skill chip does not reuse the existing single-slot
  `SlashCommands.ActiveCommand` chip, because that chip hides the composer text
  box while active. It is a separate, list-based slot analogous to the existing
  pending-attachment chips, so the composer stays visible and editable after a
  skill is selected, and accepting a skill suggestion does not clear composer
  text (unlike accepting a built-in command today).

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

Built-in rows use the existing first-token filter and cap of 8. Skill rows use the
complete remainder after `/` (spaces and dots preserved) and cap at 20. Ranking is
exact name, exact display name, name/display prefix, word-boundary prefix,
name/display substring, then description substring; ties use enabled state, scope
priority (`repo`, `user`, `system`, `admin`, `unknown`), display name, name, and path.
Rows beyond the cap and Worker-level truncation are represented by separate passive
status rows. Scope badges and safe `Repository 1 of 2`-style suffixes disambiguate
collisions without exposing raw paths.

### Safe app-server metadata adoption

This plan re-adopts fields that [ADR-008](adr#adr-008-skills-catalog-retrieval--capability-probing-flattening-and-contract-scope)
explicitly excluded from the `SkillInfo` contract (`interface.iconSmall`/
`iconLarge`, `brandColor`, `defaultPrompt`, `dependencies.tools[]`), and states
that re-adding any of them "requires its own security review and is not merely
a contract-widening change." Phase 1 of this plan therefore produces **ADR-009**,
recording that review and formally superseding the excluded-fields decision in
ADR-008, before any of these fields is added to the wire contract.

Because no image-binding path exists anywhere in Remote UI today (every glyph
is a Segoe MDL2 codepoint; custom converters do not resolve across the VS
process boundary), Phase 1 also includes a spike verifying that a cache-URI
`Image.Source` binding actually renders across the Remote UI boundary. If the
spike fails, the initial release ships with the fixed-glyph fallback only, and
icon rendering is deferred to a follow-up plan.

The app-server `interface` and `dependencies.tools` metadata is adopted with
independent field validation and safe fallbacks:

- **`iconSmall`** is the only icon accepted initially. A cache-URI `Image.Source` spike
  must pass first; otherwise the initial release uses a fixed glyph and omits icon
  DTO/RPC fields. When enabled, the Worker resolves it under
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
  generic label. Dependency values are plain text and are not links.

The icon cache is Extension-owned at `%LOCALAPPDATA%/Kkamegawa.CodexForVisualStudio/skill-icons/v1`,
with a maximum of 32 files and 8 MiB total, SHA-256 names, atomic writes, LRU eviction,
and a cross-instance lock. A lock timeout, corrupt file, or invalid image always falls
back to the fixed glyph.

The icon cache lives under the extension's `%LOCALAPPDATA%` folder, is capped
in total size, evicts least-recently-used entries, and stays safe under
concurrent reads/writes from multiple Visual Studio instances sharing the same
profile.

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
- During a busy turn, permit skill selection but prevent a pending skill from entering
  a text-only `turn/steer` path; the composer remains intact and the chip is held for
  the next successful `turn/start`.
- Add the validated metadata fields to the v15 `SkillInfo` contract and add the icon
  read operation; keep raw path values out of Remote UI data members.
- Add `IWorkerBridge.ListSkillsAsync` (and the matching `FakeWorkerBridge` test
  implementation). Today the Extension has no route to Worker skill data at
  all — issue #120 stopped at the Worker RPC boundary.
- `Scope` travels on `StartTurnRequest.Skill` for selection validation and
  display only; it is not part of the serialized turn item, since the
  app-server's `SkillUserInput` schema accepts only `{ type, name, path }`.
- The candidate list must not call `skills/list` on every keystroke. Reuse the
  existing generation-guard-plus-TTL pattern from the usage/rate-limit polling
  (ADR-005) to cache and invalidate the catalog.
- If `skills/list` is unsupported (sticky `-32601` capability probe per
  session), the menu degrades to built-in commands only for the remainder of
  the session; this "unsupported" state must be visually and programmatically
  distinct from "zero skills returned."
- A skill chip attached during an active turn is held, not dropped, and is
  cleared only after a successful subsequent `turn/start` — the same pattern as
  `ClearSentAttachments` — because `turn/steer` is text-only (ADR-001) and
  cannot carry a skill mid-turn.
- Sending `skill_approval` in the granular approval request is out of scope for
  this plan; verification instead confirms that an unexpected approval prompt
  triggered by skill invocation falls back to existing safe behavior (reject or
  generic display) rather than crashing or silently proceeding.

## Implementation phases

### 1. Contract and Worker bridge

Define the v15 protocol DTO, serializer, bridge event, Worker-authoritative 60-second
cache, `skills/changed` invalidation, generation guard, and exact enabled-identity
validation immediately before `turn/start`. `Scope` is not serialized in the
app-server skill item. Write **ADR-009**, add `IWorkerBridge.ListSkillsAsync` with
its `FakeWorkerBridge` counterpart, and keep icon RPC/cache work behind the spike gate.

### 2. Unified presentation model

Create a presentation model separate from the wire DTO. Merge built-in definitions and
the Worker snapshot into one virtualized ListBox with built-in cap 8, skill cap 20,
loading/empty/unsupported/failed/truncated rows, scope badges, and deterministic rank.

### 3. Composer interaction

Add the inline grouped list, independent one-slot PendingSkill chip, replacement/removal
behavior, keyboard/accessibility rules, disabled/status rows, metadata controls, and
mutually exclusive `#` overlay behavior. Accept clears only the slash query via
`SetComposerText("")`; the normal composer remains visible.
Built-ins stay capped at 8 and skills at 20 with an explicit truncation indicator.

### 4. Turn handoff and resilience

Wire the selection into `turn/start`, reject stale/disabled/unsupported identities,
block steer while a skill is pending, clear only after successful start, handle
loading/error/truncated states, and ensure `SkillsChanged` cannot repopulate the UI
from an older generation.

### 5. Documentation and tests

Add English documentation and a matching `_ja.md` counterpart. Cover Worker,
ViewModel, serialization, keyboard, accessibility, and XAML/theme regressions.
Add parser-cap, redaction, strict color, dependency display, icon containment/
symlink/format/pixel/cache-race, explicit prompt insertion, and raw-data-member
regression tests. Update `doc/slash-commands.md` (which currently states
commands are "never sent to the model as prompt text" — no longer true for
skills), `doc/plan.md` and `doc/task.md` (which describe a `$<skill-name>`
trigger), and their `_ja` counterparts.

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
- Confirm the skill chip is retained during Busy and is not silently dropped when a
  catalog generation changes or a turn start fails.
- Confirm the "skills unsupported" state renders distinctly from "zero skills available."
- Confirm an unexpected skill-related approval prompt falls back to safe behavior.

## Non-goals

- No separate skills panel or mode/toggle is introduced by this plan.
- No new NuGet package, `.vsct` command, or in-process extension package is required.
- `iconLarge`, SVG, arbitrary brand-color backgrounds, automatic prompt insertion or
  send, dependency readiness checks, execution, installation, and auto-approval are
  not included.
- Historical issues are not reopened or rewritten; this plan supersedes only their
  invocation-surface proposals.
- Sending `skill_approval` in the turn request.
- A true mid-text slash trigger; the trigger stays anchored at the start of the
  composer text.
