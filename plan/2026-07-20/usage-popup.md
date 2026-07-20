# Remaining Usage Button and Modeless Popup

Date: 2026-07-20
Tracking: Issue #87
Status: Planned (implementation not started)

## Summary

Add a usage button to the tool window's top-right icon toolbar (next to the history
flyout button). Clicking it opens a **modeless** WPF `Popup` showing the account's
remaining usage: the rate-limit window used-percent and reset date (weekly / 5-hour
windows), credits, an "Upgrade to Pro" link, and a "Learn more" link. The popup
must not block the Visual Studio UI; it uses the same pattern as the existing
thread-history flyout (`StaysOpen="False"`, `IsOpen` two-way bound,
`Placement="Bottom"`).

The data pipeline already exists end-to-end (`account/rateLimits/read` plus the
`account/rateLimits/updated` push notification, flowing through
`WorkerBridge.RateLimitsChanged` to `ChatViewModel.OnRateLimitsChangedAsync`), but
today the result is only stored and surfaced as a one-line string by `/status`.

## Design decisions

- Promote the existing pipeline to the UI: `OnRateLimitsChangedAsync` routes through
  a new `ApplyRateLimits()` that updates precomputed `[DataMember]` properties
  (Remote UI forbids value converters, so the ViewModel formats everything). The
  `/status` fetch path routes through the same method so both consumers stay
  coherent.
- Proactive fetch: when the connection reaches Ready, call `GetRateLimitsAsync`
  once (guarded; failures are logged and never block the connection) so the popup
  has data before the first turn.
- Window labels are bucketed from `WindowDurationMinutes` ("Weekly limit" /
  "5-hour limit" / generic fallback). The reset date is formatted from `ResetsAt`
  (epoch seconds; values above 10^12 are treated as milliseconds as a guard).
- The "Upgrade to Pro" link is visible only for non-Pro consumer plans (e.g.
  free/plus); unknown plan types hide it (fail-safe, no wrong upsell).
- Links are hyperlink-styled `Button`s (not `Hyperlink` inlines, which steal focus
  in Remote UI) bound to ViewModel commands. Opening uses a new injectable
  `IExternalLinkOpener` (ShellExecute, https-only guard); tests capture the URL
  instead of launching a browser. The upgrade and details URLs are named constants
  in code (referred to here as `<UPGRADE_URL>` and `<USAGE_DETAILS_URL>`; the exact
  values are confirmed during implementation).
- Popup content is read-only TextBlocks plus the two link buttons; no focusable
  input controls (Remote UI Popup focus caveat).
- UI strings are English literals ("Usage remaining", "Weekly limit",
  "Upgrade to Pro", "Learn more"), consistent with the rest of the codebase.
  Japanese localization is out of scope (no localization infrastructure exists).

## Contract / protocol impact

None. `RateLimitsResult`, `RateLimitInfo`, `RateLimitWindowInfo.ResetsAt`, the read
RPC, and the push notification all exist; `ContractVersions.Current` stays at 12.
No worker changes.

## Files to modify or create

- `src/Codex.VisualStudio.Extension/ChatViewModel.cs`: `IsUsageOpen` +
  `ToggleUsageCommand` (mirroring `IsHistoryOpen`/`ToggleHistoryCommand`);
  precomputed usage properties (`HasUsageData`, `UsagePrimaryLabel`,
  `UsagePrimaryText`, secondary window equivalents, `UsageCreditsText`,
  `ShowUpgradeLink`); `ApplyRateLimits()`; proactive fetch on Ready;
  `OpenUpgradeLinkCommand` / `OpenUsageDetailsCommand`.
- `src/Codex.VisualStudio.Extension/ExternalLinkOpener.cs` (new):
  `IExternalLinkOpener` + `ProcessExternalLinkOpener` (ShellExecute, https-only,
  exceptions logged).
- `src/Codex.VisualStudio.Extension/ToolWindows/ChatToolWindowContent.xaml`: usage
  button + Popup block in the right toolbar StackPanel, styled after the history
  flyout; `AutomationProperties.Name` on all interactive elements.

## Tests

- `src/Codex.AppServer.Fake/Program.cs`: add an `account/rateLimits/read` handler
  returning a canned payload (weekly window with used percent and reset time,
  secondary 5-hour window, plan type, credits) matching
  `schemas/v2/AccountRateLimitsUpdatedNotification.json`; optionally emit
  `account/rateLimits/updated` after a turn to exercise the push path.
- `tests/Codex.VisualStudio.Ui.Tests/ViewModelTests.cs`: toggle command; formatting
  (percent, reset date, weekly vs 5-hour bucketing, credits); `HasUsageData` false
  paths; push notification raises PropertyChanged; upgrade-link visibility by plan
  type; link commands pass the constant URLs to a captured `IExternalLinkOpener`;
  proactive fetch on connect.

## Documentation

`doc/design.md` (toolbar/popup layout, string formats, plan-dependent upgrade-link
rule, Japanese localization deferred), `doc/implementation.md`, `doc/task.md`.

## Verification

1. `dotnet build` and `dotnet test` for both test projects.
2. Manual (VS experimental instance, signed-in ChatGPT account): the usage button
   appears; the popup opens modeless and VS stays fully interactive; weekly percent
   and reset date shown; clicking outside closes it; links open the default
   browser; after a turn the values update from the push notification; signed-out
   mode shows the "not available" placeholder.
3. Against the fake app-server: displayed values match the canned payload.
