# Codex for Visual Studio — Wiki

[日本語](Home_ja)

Implementation plans for this repository, organized by category. Each plan is
reviewed and (when needed) corrected before implementation starts, and records the
GitHub issue/sub-issues that track the work. Plans live under `plan/<date>/<slug>.md`;
a `_ja` suffix marks the Japanese translation of a page.

## Startup & Connection

| Plan | Date | Tracking | 日本語 |
|---|---|---|---|
| [Unblock Startup Model Loading](plan/2026-07-15/unblock-startup-model-loading) | 2026-07-15 | [Issue #39](https://github.com/kkamegawa/vsextensionforcodex/issues/39) | — |
| [Show the Connected Codex Version](plan/2026-07-18/show-connected-codex-version) | 2026-07-18 | [Issue #61](https://github.com/kkamegawa/vsextensionforcodex/issues/61) | — |

## App Server & Remote Connection

| Plan | Date | Tracking | 日本語 |
|---|---|---|---|
| [Codex App Server Update and Remote Connection](https://github.com/kkamegawa/vsextensionforcodex/wiki/Codex-App-Server-Update-and-Remote-Connection) | 2026-09-20 | [#149](https://github.com/kkamegawa/vsextensionforcodex/issues/149)<br>[#150](https://github.com/kkamegawa/vsextensionforcodex/issues/150)<br>[#151](https://github.com/kkamegawa/vsextensionforcodex/issues/151)<br>[#152](https://github.com/kkamegawa/vsextensionforcodex/issues/152)<br>[#153](https://github.com/kkamegawa/vsextensionforcodex/issues/153)<br>[#154](https://github.com/kkamegawa/vsextensionforcodex/issues/154)<br>[#155](https://github.com/kkamegawa/vsextensionforcodex/issues/155)<br>[#156](https://github.com/kkamegawa/vsextensionforcodex/issues/156) | [日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/Codex-App-Server-Update-and-Remote-Connection_ja) |

## Slash Commands & Composer

| Plan | Date | Tracking | 日本語 |
|---|---|---|---|
| [Slash Command Integration](plan/2026-07-17/codex-slash-command-integration) | 2026-07-17 | [Issue #46](https://github.com/kkamegawa/vsextensionforcodex/issues/46) | — |
| [Fix Missing Slash-Command Candidates](plan/2026-07-18/fix-missing-slash-command-candidates) | 2026-07-18 | [Issue #51](https://github.com/kkamegawa/vsextensionforcodex/issues/51) | — |
| [File Attachment Support](plan/2026-07-19/file-attachment-support) | 2026-07-19 | [Issue #67](https://github.com/kkamegawa/vsextensionforcodex/issues/67) | [日本語](plan/2026-07-19/file-attachment-support_ja) |
| [Codex Custom Skills Support](skills-support) | 2026-08-04 | [Issue #119](https://github.com/kkamegawa/vsextensionforcodex/issues/119) | [日本語](skills-support_ja) |
| [Unified Slash Menu Skill Invocation](unified-slash-menu-skill-invocation) | 2026-08-11 | [Issue #140](https://github.com/kkamegawa/vsextensionforcodex/issues/140) | [日本語](unified-slash-menu-skill-invocation_ja) |

### Active custom-skills remediation

The custom-skills plan was updated on 2026-08-06 with the accepted review
remediation for the eight stacked PRs. Execute and push them in parent-to-child
order so each PR remains independently reviewable:

| Order | Tracking | Pull request |
|---|---|---|
| 1 | [Issue #120](https://github.com/kkamegawa/vsextensionforcodex/issues/120) | PR #128 |
| 2 | [Issue #121](https://github.com/kkamegawa/vsextensionforcodex/issues/121) | PR #129 |
| 3 | [Issue #122](https://github.com/kkamegawa/vsextensionforcodex/issues/122) | PR #130 |
| 4 | [Issue #123](https://github.com/kkamegawa/vsextensionforcodex/issues/123) | PR #131 |
| 5 | [Issue #124](https://github.com/kkamegawa/vsextensionforcodex/issues/124) | PR #132 |
| 6 | [Issue #125](https://github.com/kkamegawa/vsextensionforcodex/issues/125) | PR #133 |
| 7 | [Issue #126](https://github.com/kkamegawa/vsextensionforcodex/issues/126) | PR #134 |
| 8 | [Issue #127](https://github.com/kkamegawa/vsextensionforcodex/issues/127) | PR #135 |

## Approval & Permissions

| Plan | Date | Tracking | 日本語 |
|---|---|---|---|
| [Codex Approval Mode Picker](plan/2026-07-19/approval-mode-picker) | 2026-07-19 | [Issue #75](https://github.com/kkamegawa/vsextensionforcodex/issues/75) | [日本語](plan/2026-07-19/approval-mode-picker_ja) |

## Turn Settings Pickers

| Plan | Date | Tracking | 日本語 |
|---|---|---|---|
| [Persistent Reasoning Effort Picker](plan/2026-07-20/reasoning-effort-picker) | 2026-07-20 | [Issue #85](https://github.com/kkamegawa/vsextensionforcodex/issues/85) | [日本語](plan/2026-07-20/reasoning-effort-picker_ja) |
| [Persistent Speed Picker](plan/2026-07-20/service-tier-picker) | 2026-07-20 | [Issue #86](https://github.com/kkamegawa/vsextensionforcodex/issues/86) | [日本語](plan/2026-07-20/service-tier-picker_ja) |

## Chat Transcript & UI

| Plan | Date | Tracking | 日本語 |
|---|---|---|---|
| [Collapsible Command Output](plan/2026-07-20/collapse-command-output) | 2026-07-20 | [Issue #80](https://github.com/kkamegawa/vsextensionforcodex/issues/80) | [日本語](plan/2026-07-20/collapse-command-output_ja) |
| [Remaining Usage Flyout](plan/2026-07-20/usage-popup) | 2026-07-20 | [Issue #87](https://github.com/kkamegawa/vsextensionforcodex/issues/87) | [日本語](plan/2026-07-20/usage-popup_ja) |
| [Refresh Codex Usage After Conversation Turns](plan/2026-08-12/refresh-usage-after-turn) | 2026-08-12 | [Issue #143](https://github.com/kkamegawa/vsextensionforcodex/issues/143) | [日本語](plan/2026-08-12/refresh-usage-after-turn_ja) |

## Project Scaffold

| Plan | Date | Tracking | 日本語 |
|---|---|---|---|
| [Empty SLNX Scaffold](plan/2026-07-20/slnx-only-scaffold) | 2026-07-20 | [Issue #88](https://github.com/kkamegawa/vsextensionforcodex/issues/88) | [日本語](plan/2026-07-20/slnx-only-scaffold_ja) |
