# 残りUsage Flyout

日付: 2026-07-20  
追跡: Issue #87、sub-issue #99、#100、#101  
状態: PR #91での実装を承認済み

## 修正版設計

- 残量を`clamp(100 - usedPercent)`で表示する。`usedPercent`欠落は未使用0%ではなくunavailableとする。
- `resetsAt`はUnix秒として扱い、300分と10,080分のwindowを明示し、それ以外は安全なgeneric labelとする。
- canonical `rateLimits`を優先し、`rateLimitsByLimitId`は1件だけの場合に限りfallbackする。
- SignedInかつconnection generationごとに1回取得し、snapshotが60秒を超えていればopen時に更新する。BusyからReadyでは再取得しない。
- connection generationとpush versionにより古いreadが新しいpushを上書きしないようにする。sign-out、disconnect、reconnect、disposeで無効化する。
- UsageとHistory flyoutは相互排他とし、keyboard、Escape、automation name、focus visual、VS themeに対応する。
- `Open usage dashboard`と`Learn more`は固定HTTPS URIを使用し、Wikiでは`<USAGE_DASHBOARD_URL>`、`<LEARN_MORE_URL>`と表記する。openerはhost/path allowlistを検証し、URI全体をlogへ出さない。

## 検証

- percentage clamp、window、reset範囲、credits sanitize、limit map 0/1/複数、connection generation、TTL、read/push競合、lifecycle、URI拒否、XAML、accessibility、theme、Fake app-serverのread/pushを検証する。

