# Codex CLI 0.179.0 Support Plan

[日本語](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-179-support_ja)

In 0.179.0 a single command can receive multiple approval callbacks. Session grants must respect each callback.

Parent [#399](https://github.com/kkamegawa/vsextensionforcodex/issues/399) · Parallel research only [#405](https://github.com/kkamegawa/vsextensionforcodex/issues/405)

## PR stack

Each implementation layer includes its tests.

| Order | Layer | Head | Base | Issue | Depends on |
|---:|---|---|---|---|---|
| 1 | Design and ADR | `codex/400-0179-design` | `main` | [#400](https://github.com/kkamegawa/vsextensionforcodex/issues/400) | — |
| 2 | Contract and approvals | `codex/401-0179-contract` | `codex/400-0179-design` | [#401](https://github.com/kkamegawa/vsextensionforcodex/issues/401) | [#400](https://github.com/kkamegawa/vsextensionforcodex/issues/400) |
| 3 | Recovery and permissions | `codex/402-0179-recovery` | `codex/401-0179-contract` | [#402](https://github.com/kkamegawa/vsextensionforcodex/issues/402) | [#401](https://github.com/kkamegawa/vsextensionforcodex/issues/401) |
| 4 | MCP login | `codex/403-0179-login` | `codex/402-0179-recovery` | [#403](https://github.com/kkamegawa/vsextensionforcodex/issues/403) | [#402](https://github.com/kkamegawa/vsextensionforcodex/issues/402) |
| 5 | Managed notices | `codex/404-0179-notices` | `codex/403-0179-login` | [#404](https://github.com/kkamegawa/vsextensionforcodex/issues/404) | [#403](https://github.com/kkamegawa/vsextensionforcodex/issues/403) |
| 6 | User documentation | `codex/406-0179-docs` | `codex/404-0179-notices` | [#406](https://github.com/kkamegawa/vsextensionforcodex/issues/406) | [#404](https://github.com/kkamegawa/vsextensionforcodex/issues/404) |

The Visual Studio extension uses the connected app-server for permissions and authentication in local and remote sessions. The extension owns individual approval prompts, connection status, argument completion and the presentation of managed announcements.

## 1. Contract and compatibility

| Setting | Decision |
| --- | --- |
| Formal minimum | Keep 0.171.0, the existing stable 0.170.x exception and prerelease rules |
| Contract and schemas | Move from 0.175.0 to 0.179.0. Maintain the target independently of the recommended version |
| Recommendation and CI maximum | Move from 0.177.3 to 0.179.0. Evaluate compatibility only at 0.171.0 and 0.179.0 |
| Runtime capabilities | Use the connected peer’s initialization result, negotiated capabilities and actual responses. A local installation cannot establish a remote peer’s version |

Use `app-server-contract.json` to align version checks, schema generation and verification, official Windows x64 and Arm64 package and executable SHA-256 pins, CI, release settings and setup guidance. Keep older feature gates and recognize 0.179.0 as a known target. Do not enable new experimental APIs.

The Worker validates app-server JSON and sends typed data for the current connection and authenticated owner. Clear the previous owner’s presentation on connection or account changes. Check ownership at receipt and again when applying asynchronous results to the UI. Pass dynamic display text through SafeMarkdownService and logs through ISecretRedactor.

## 2. Command reapproval

### Identity and policy

Group command history by `itemId`. Route each answer by the existing pair of connection generation and JSON-RPC request ID. Bind each UI action to its own pending interaction. Keep `approvalId` as an opaque callback identifier in the Worker. Never infer privileges from its prefix or a localized reason.

| Incoming request | Worker behavior |
| --- | --- |
| Blocked by policy | Honor IApprovalPolicyEngine before looking up a grant |
| Ordinary command with absent or null approvalId | Preserve the existing checks for grant scope, additional permissions and offered decisions |
| Ordinary command with non-null approvalId | Require a separate decision even when the first request was never observed. Do not reuse a grant or create a persistent one |
| writeStdin, humanCommand or unknown kind | Preserve existing per-kind restrictions. Keep stdin and command grants separate |
| Invalid identifier type or no safe choice | Treat as an invalid request and never auto-approve |

Ordinary commands include the legacy form with omitted kind. Centralize the decision used during automatic approval, choice construction and grant creation. For individual prompts, intersect the server choices with one-time approval, decline and cancel. Exclude policy amendments. Never synthesize an unoffered decision. When choices are omitted, restrict the existing protocol defaults.

### Approval UI and completion

- Add an individual confirmation indicator to the approval card. A sandbox retry shares the command item with its first attempt, but subcommands can also carry distinct IDs. When the reason is ambiguous, show “Additional approval required. This command may run outside the sandbox.” Include the redacted command and reason.
- Resolve each card once. A late reply, timeout or action after disconnection cannot resolve another card. Keep the existing five-minute timeout. Finalize the history item on the server completion event. Never reconstruct suppressed output after denial.
- Apply the same rule to individual requests received from older peers. Earlier CLIs may not request fresh approval themselves.

## 3. Recovery and permissions

| Scenario | Expected behavior |
| --- | --- |
| Transient HTTP failure during MCP startup | The CLI retries on a subsequent turn. Apply the newest status for the same registration and clear old failure details on ready. Use the existing status query when notifications are inconclusive |
| Authentication failure | Exclude 401 from transient retries. Follow the server authentication state for reauthentication prompts. Never open a browser automatically |
| Switch, resume or fork a thread | Apply the server-confirmed workspace roots, permissions and approval policy to the matching thread only |
| Disconnect during a permission change | Reconcile history and effective permissions on reconnect. Hold queued input when the change is unconfirmed or inconsistent and show the effective permissions for user review. Never replay a message of uncertain delivery |

Match MCP registrations by connection generation, environment, thread and server identity. Leave retry of HTTP 408, 429, 500, 502, 503 and 504 to the CLI. Add no retry timer. Status checks and completion leave lazy servers idle. The CLI owns Windows network filters and OAuth listener ports. The extension adds no exceptions.

## 4. MCP login completion

| Input | Behavior |
| --- | --- |
| `/mcp` | Preserve the current status view, including during an active turn |
| `/mcp login` | Show eligible registrations in MCP details. Wait for a selection before starting authentication |
| `/mcp login <server>` | Revalidate the registration on explicit submission. Invoke the existing OAuth flow only for one eligible match |

Extend the slash parser and argument completion. Disambiguate registrations by environment and thread. Direct ambiguous input to MCP details. Show sanitized names and only the environment information needed to distinguish entries. Keep registration identity separate from display text. Quote names containing spaces and escape quotes and backslashes for round trips. Offer the details UI for names that cannot be inserted safely after redaction.

During an active turn allow only `/mcp` status. Reject login with guidance without queuing it. The Worker checks turn state and atomically rejects duplicate login for the same registration, preserving the existing operation.

Accepting a suggestion replaces only the active argument. Tab completion and paste must never execute the command. Restore normal Tab traversal when the list closes. Discard lookups after a draft, owner, environment or thread change or dismissal. Preserve the draft on invalid arguments, disconnect, duplicate login or no candidates. Never send these inputs as prompts or queue them. Preserve explicit opening and validation of the authorization link.

## 5. Managed workspace announcements

Share the existing `configRequirements/read` result after normal connection initialization and on configuration reload. Fetch independently of the diagnostics view and coalesce concurrent reads. Use the current ten-second timeout and keep announcement processing off the connection readiness path. Advance a read generation on connection readiness and successful configuration reload. Coalesce changes during a read into one follow-up. Apply only the latest generation for the same owner. Timeouts and failures leave readiness unchanged. Exclude preflight OAuth processes from publication.

- Consume `requirements.workspaceAnnouncements` in array order. Missing, null or empty in a successful response clears the list. Ignore entries with invalid required id or message and keep the first valid occurrence of an ID. Limit the body to 500 Unicode characters and optional title and buttonLabel to 100 each. Supply a localized heading and “Dismiss” for invalid optional fields. Announcement errors must not affect managed policy evaluation.
- Show one notice between connection status and conversation history. Include a count when multiple notices remain and advance on dismissal. Wrap text and keep the controls reachable at narrow widths. Render inert text, disable link activation and restrict the button to local dismissal. Preserve composer focus.
- Store only hashes derived from endpoint, account, workspace, announcement ID and displayed content in the existing local settings area. Changed content under the same ID reappears. Keep dismissal in memory for the current connection when stable identity or storage is unavailable. Retain the last same-owner snapshot on read failure and never carry it to another owner.
- Pass a validated list and ownership context from the Worker. Include all bound properties and commands in Remote UI serialization. A delayed dismiss command cannot hide a replacement notice.

## 6. Monthly spending and Persistent mode investigation

Limit both features to research. Do not parse terminal output or inject control strings into a conversation.

| Feature | Verify against official contracts and a running peer | Adoption criteria |
| --- | --- | --- |
| Monthly spending | Amount, limit, units, period, provider scope, updates and ownership of 70% and 85% warnings | Only values with confirmed scope and units qualify for the existing status UI. Avoid percentages without a limit and duplicate warnings |
| Persistent mode | Read and write APIs, scope, resume behavior, stop, goal pause and interrupt interactions | Confirm effective state and deactivation through the server. Preserve Goal Stop behavior and prevent unintended continuation on reconnect |

For both endpoints, record methods, fields, stable or experimental designation, required settings, sanitized observations and reasons for adoption or deferral. Preserve the existing UI for terminal-only, experimental-only or unverified behavior.

## 7. Verification and release criteria

### Automated acceptance

| Area | Pass condition |
| --- | --- |
| Contract | Compare stable and experimental schemas and used methods at both endpoints. Account for consumed changes. Verify asset hashes, version gates, startup in all four Windows sandbox configurations, Release build and Core and UI suites with zero warnings |
| Approvals | A Fake session grant followed by the same item and a separate callback produces a fresh card. Cover an unseen first request, late replies, double actions, denial, disconnect, timeout, subcommands, stdin and policy blocks |
| Recovery | Exercise transient failure, 401, reauthentication, duplicate names, stale events, lazy startup, switch, resume, fork and permission uncertainty. Verify isolation and no duplicate sends |
| Completion | Exercise quoting, spaces, duplicate names, no candidates, draft changes, owner changes, Esc, Tab and multiline paste. Verify no unintended send or login |
| Announcements | Cover absent and invalid values, multiple notices, edits, storage failure, restart, account changes, stale dismissal, sanitization and serialization. Exclude notice text and credentials from logs |

### Manual acceptance

- Verify the packages on Windows x64 and Arm64. Test clean sandbox setup separately from an upgrade. Check offline loopback blocking, allowed proxy traffic and normal development workflows.
- Inspect actual server reapproval requests, offered decisions and completion after denial. Verify recovery on the next turn after HTTP 503, the 401 authentication prompt and OAuth callbacks over IPv4, IPv6 and explicit ports. Separately verify permissions and server-native workspace roots on remote sessions.
- Use the VS 2026 Experimental Instance. Capture Light, Dark and narrow-width evidence for additional approvals, login suggestions, notices and held input. Judge keyboard behavior, focus, wrapping and control reachability. Separate simulated and live evidence.

After design approval, order dependent changes as design and ADR, contract and approval code with tests, recovery and permission code with tests, completion, managed notices and user documentation. Run both investigations independently. Hold the recommendation change until required approval, permission and connection checks pass. Keep unexecuted scenarios explicitly unverified.

**References** — openai/codex rust-v0.179.0, changes #67933, #67948, #68345, #68346, #67641, #68311 and #68341, and rust-v0.178.0 spending, persistence and permissions behavior.
