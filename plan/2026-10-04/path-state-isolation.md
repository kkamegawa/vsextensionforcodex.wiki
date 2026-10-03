# Path Mapping and Owner State Isolation — Issue #152

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/path-state-isolation_ja)

## Tracking

[Issue #149](https://github.com/kkamegawa/vsextensionforcodex/issues/149) / [Issue #152](https://github.com/kkamegawa/vsextensionforcodex/issues/152) / [PR #162](https://github.com/kkamegawa/vsextensionforcodex/pull/162) / [Issue #153](https://github.com/kkamegawa/vsextensionforcodex/issues/153) / [Issue #155](https://github.com/kkamegawa/vsextensionforcodex/issues/155)

## Purpose and scope

Reconcile Issue #152 with the implementation merged in PR #162 and finish the remaining work. Phase 3 of [Codex App Server Update and Remote Connection](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-app-server-update-and-remote-connection) stays authoritative. The repository design is `doc/path-state-isolation-design.md` and ADR-013.

## Current status (2026-10-04)

Delivered by PR #162:

- Separate `LocalPath`/`ServerPath` domains, component mapping for Windows drive/UNC and POSIX roots, and physical symlink/junction containment (`LocalPathBoundary`).
- One mapper for working directory, IDE context, attachments, `localImage`, and approval paths. Unmappable attachments are rejected before `turn/start`.
- Remote skill paths stay opaque server identifiers with no host filesystem probing.
- Volatile owner partitions (connection kind, profile, endpoint, roots, credential digest, Worker instance, owner generation), contract v18 owner stamps, owner-scoped requests, and stale-result rejection in the Worker and the Extension.
- Owner replacement clears selected conversation, transcript, composer, attachments, skills, models, usage, and approvals. The disk skill cache is disabled while account continuity cannot be proven.

## Scope corrections

| Item in the original issue | Owner |
|---|---|
| Changed-file links, typed file artifacts, image preview, local open/reveal | [Issue #155](https://github.com/kkamegawa/vsextensionforcodex/issues/155), using the mapper and boundary from #152 |
| Stored attachments, recovered history, retained drafts | [Issue #153](https://github.com/kkamegawa/vsextensionforcodex/issues/153) (rendering and operations: [Issue #155](https://github.com/kkamegawa/vsextensionforcodex/issues/155)), using the owner partition from #152 |

These features do not exist yet, so #152 delivers only the shared services they must use.

## Remaining work in #152

1. **Account change lifecycle.** A logout requested by this owner, or an `account/login/completed` whose `loginId` matches the sign-in this owner started, retires the old owner and then connects a new owner automatically (connect sequence only, no replay). Any other account notification rereads the account and retires the owner only when a Worker-only account fingerprint (type, email, plan) changes; a notification processed during the owner's own logout counts as that logout. CLI 0.159.1 sends `account/updated` shortly after startup without an account change, so the previous every-notification boundary degraded every new connection.
2. **No partial attachment list.** A missing, unreadable, or protected attachment rejects the whole `turn/start`, as an unmappable one already does.
3. **Thread list working directory.** Show the mapped local path, or a fixed remote-directory label, instead of the raw server path.
4. **Rate-limit push filter.** Drop a rate-limit push from a retired owner in the Worker, as the approval audit already does.
5. **Tests.** Remote-mode integration tests for working directory, permission-profile working directory, `localImage`, IDE context, approval unmappable paths, unreadable attachments, and thread working directory; automated junction tests; account-change lifecycle tests.
6. **Acceptance.** Experimental Instance screenshots of sign-in/sign-out reconnect, remote profile switching, cleared selected state, attachment rejection, and remote skill selection.

## Preview

Remote mode remains Preview until [Issue #153](https://github.com/kkamegawa/vsextensionforcodex/issues/153) is complete and the upstream WebSocket transport is no longer experimental.

## Verification

Zero-warning Debug/Release builds, full Release Core/UI tests, pinned CLI 0.159.1 schema-cache and smoke checks, `git diff --check`, and the Experimental Instance screenshots above. Unavailable checks stay explicitly incomplete.
