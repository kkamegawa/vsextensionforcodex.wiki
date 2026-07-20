# 残り使用量ボタンとモードレスポップアップ

日付: 2026-07-20
トラッキング: Issue #87
ステータス: 計画済み(実装未着手)

## 概要

ツールウィンドウ右上のアイコンツールバー(履歴フライアウトボタンの隣)に使用量
ボタンを追加します。クリックすると**モードレス**なWPF `Popup` が開き、アカウントの
残り使用量 — レート制限ウィンドウの使用率とリセット日(週次 / 5時間ウィンドウ)、
クレジット、"Upgrade to Pro" リンク、"Learn more" リンク — を表示します。
ポップアップはVisual StudioのUIをブロックしてはなりません。既存のスレッド履歴
フライアウトと同じパターン(`StaysOpen="False"`、`IsOpen` TwoWayバインド、
`Placement="Bottom"`)を使用します。

データパイプラインはエンドツーエンドで既存です(`account/rateLimits/read` と
`account/rateLimits/updated` push通知が `WorkerBridge.RateLimitsChanged` 経由で
`ChatViewModel.OnRateLimitsChangedAsync` まで到達)。ただし現状は保存されるだけで、
`/status` の1行文字列としてしか表示されません。

## 設計判断

- 既存パイプラインをUIに昇格: `OnRateLimitsChangedAsync` を新設の
  `ApplyRateLimits()` 経由にし、事前計算済み `[DataMember]` プロパティ群を更新
  (Remote UIは値コンバーター禁止のため、整形はすべてViewModelで実施)。
  `/status` の取得経路も同メソッドに統合し、両者の整合を保ちます。
- 先行フェッチ: 接続がReadyに到達した時点で `GetRateLimitsAsync` を1回呼び出し
  (ガード付き。失敗はログのみで接続をブロックしない)、最初のターン前から
  ポップアップにデータを表示できるようにします。
- ウィンドウのラベルは `WindowDurationMinutes` からバケット化("Weekly limit" /
  "5-hour limit" / 汎用フォールバック)。リセット日は `ResetsAt`(epoch秒。
  10^12超はミリ秒として扱うガード付き)から整形します。
- "Upgrade to Pro" リンクは非Proのコンシューマープラン(free/plus等)のみ表示。
  不明なプランでは非表示(fail-safe、誤ったアップセルを避ける)。
- リンクはハイパーリンク風の `Button`(Remote UIでフォーカスを奪う `Hyperlink`
  インラインは不使用)でViewModelコマンドにバインド。オープンは新設の注入可能な
  `IExternalLinkOpener`(ShellExecute、https限定ガード)経由。テストではブラウザーを
  起動せずURLを捕捉します。アップグレード先と詳細のURLはコード内の名前付き定数
  (本書では `<UPGRADE_URL>` / `<USAGE_DETAILS_URL>` と表記。正確な値は実装時に確認)。
- ポップアップの内容は読み取り専用TextBlockと2つのリンクボタンのみ。フォーカス
  可能な入力コントロールは置かない(Remote UIのPopupフォーカス問題への配慮)。
- UI文字列は既存コードベースと同様に英語リテラル("Usage remaining"・
  "Weekly limit"・"Upgrade to Pro"・"Learn more")。日本語ローカライズは
  スコープ外(ローカライズ基盤が存在しないため)。

## コントラクト / プロトコルへの影響

なし。`RateLimitsResult`・`RateLimitInfo`・`RateLimitWindowInfo.ResetsAt`・
読み取りRPC・push通知はすべて既存。`ContractVersions.Current` は12のまま。
Workerの変更なし。

## 変更・新規ファイル

- `src/Codex.VisualStudio.Extension/ChatViewModel.cs`: `IsUsageOpen` +
  `ToggleUsageCommand`、Usage系事前計算プロパティ、`ApplyRateLimits()`、
  Ready時の先行フェッチ、リンクコマンド
- `src/Codex.VisualStudio.Extension/ExternalLinkOpener.cs`(新規)
- `src/Codex.VisualStudio.Extension/ToolWindows/ChatToolWindowContent.xaml`:
  右ツールバーStackPanelにボタン + Popup(履歴フライアウトを雛形に)

## テスト

- `src/Codex.AppServer.Fake/Program.cs`: `account/rateLimits/read` ハンドラーを追加
  (`schemas/v2/AccountRateLimitsUpdatedNotification.json` に整合する定型ペイロード:
  使用率とリセット時刻付き週次ウィンドウ、5時間の副ウィンドウ、プラン種別、
  クレジット)。必要に応じてturn後に `account/rateLimits/updated` を発行して
  push経路も検証。
- `tests/Codex.VisualStudio.Ui.Tests/ViewModelTests.cs`: トグルコマンド、整形
  (百分率・リセット日・週次/5時間バケット・クレジット)、`HasUsageData` false系、
  push通知でのPropertyChanged、プラン別リンク可視性、リンクコマンドが定数URLを
  `IExternalLinkOpener` に渡すこと、接続時の先行フェッチ。

## ドキュメント

`doc/design.md`(ツールバー/ポップアップのレイアウト、文字列書式、プラン依存の
アップグレードリンク規則、日本語ローカライズ見送りの明記)、
`doc/implementation.md`、`doc/task.md`。

## 検証

1. `dotnet build` と両テストプロジェクトの `dotnet test`。
2. 手動(VS実験インスタンス、ChatGPTアカウントでサインイン済み): 使用量ボタンが
   表示される。ポップアップがモードレスで開きVSは完全に操作可能なまま。週次
   使用率とリセット日が表示される。外側クリックで閉じる。リンクが既定ブラウザーで
   開く。ターン実行後にpush通知で値が更新される。サインアウト状態では
   "not available" プレースホルダーが表示される。
3. Fake app-serverに対して表示値が定型ペイロードと一致すること。
