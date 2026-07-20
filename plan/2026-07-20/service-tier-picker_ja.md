# Codex 思考スピード(Service Tier)ピッカー

日付: 2026-07-20
トラッキング: Issue #86
ステータス: 計画済み(実装未着手)

## 概要

チャットコンポーザーの操作行に、Codexの思考スピードを設定する常設の "Speed"
ComboBoxを追加します。実体はCodexの**service tier**です。選択肢はCodex自身から
`model/list`(モデルごとの `serviceTiers`(id/name/description)と
`defaultServiceTier`)で取得します。選択は `settings.json` に永続化され、既存の
`StartTurnRequest.ServiceTier` 経由で毎ターン適用されます。

現状、service tierはワンショットの `/fast` スラッシュコマンド
(`nextServiceTier = "fast"`、次の1ターンのみ)からしか設定できません。

## 設計判断

- approval-modeピッカーのパターンを踏襲した `ServiceTierOption` `[DataContract]`
  カタログを新設。`DisplayText` は `ServiceTierInfo.Name`(サーバーが人間可読名を
  送信済み)を優先し、なければIDを大文字化。モデル既定には "(default)" を付記。
- 先頭に "Default" センチネル(`Id = ""`)を置き、この場合 `turn/start` に
  `serviceTier` を送らずCodex設定に委ねます(現行動作を維持)。
- 永続化: `ExtensionSettings.ServiceTierId` を新設(安定IDのみ保存)。
- モデル切替時: 新モデルの選択肢で再構築。永続IDが新モデルにあれば維持、なければ
  センチネルへフォールバック(settingsは書き換えない)。merge-in-place更新。
- 優先順位: ワンショット `/fast` がそのターンのみピッカーに優先
  (`ServiceTier = nextServiceTier ?? 永続値`)。`SelectedModelSupportsFastTier()`
  と `ConsumeNextTurnSettings` は無変更で整合します。
- 選択中モデルがtierを報告しない場合、ピッカーは非表示
  (`HasServiceTierOptions` + 既存の `BoolToVis`)。
- tier IDはカタログのcasingに正規化して送信します。
- `/status` は実効tier(ワンショット > 永続値 > 既定)を表示します。

## コントラクト / プロトコルへの影響

なし。`ServiceTierInfo`・`ModelInfo.ServiceTiers`・`DefaultServiceTier`・
`StartTurnRequest.ServiceTier` はエンドツーエンドで既存。
`ContractVersions.Current` は12のまま。

## 変更・新規ファイル

- `src/Codex.VisualStudio.Extension/ServiceTierPresentation.cs`(新規)
- `src/Codex.VisualStudio.Extension/ExtensionSettings.cs`: `ServiceTierId` 追加
- `src/Codex.VisualStudio.Extension/ChatViewModel.cs`: プロパティ群、
  `RefreshServiceTierOptions()`、`CreateStartTurnRequestAsync` のフォールバック、
  `/status` 表示
- `src/Codex.VisualStudio.Extension/ToolWindows/ChatToolWindowContent.xaml`:
  モデルピッカー後方にComboBox追加(オートメーション名 "Thinking speed")

## テスト

- `src/Codex.AppServer.Fake/Program.cs`: `model/list` に `serviceTiers`
  (例: standard/fast、名前付き)と `defaultServiceTier` を追加(1モデルは
  tierなしのまま)。turn開始時に `serviceTier` をログ出力。
- `tests/Codex.VisualStudio.Ui.Tests/ViewModelTests.cs`: 選択肢生成(Name優先・
  default表記・センチネル先頭)、永続化、`StartTurnRequest.ServiceTier` への反映、
  モデル切替フォールバック(settings非書き換え)、`/fast` ワンショット優先
  (1ターンのみ)、tierなしモデルでの非表示。

## ドキュメント

`doc/design.md`・`doc/implementation.md`・`doc/task.md`・`doc/adr.md`
(ワンショット優先の決定を記録)。日本語UIローカライズはスコープ外。

## 検証

1. `dotnet build` と両テストプロジェクトの `dotnet test`。
2. 手動(VS実験インスタンス): tier報告モデルでピッカーにtier一覧が表示される。
   Fastを選択すると毎ターン適用され、VS再起動後も維持される。ピッカーがStandardの
   状態で `/fast` を使うと1ターンのみfastになる。tierなしモデルではピッカーが
   非表示になる。
3. Fake app-serverのログで `turn/start` に送られた `serviceTier` 値を確認。
