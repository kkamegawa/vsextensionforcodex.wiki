# Codex Reasoning Effort ピッカー

日付: 2026-07-20
トラッキング: Issue #85
ステータス: 計画済み(実装未着手)

## 概要

チャットコンポーザーの操作行(approval-modeピッカーの隣)に、Codexの思考レベル
(reasoning effort)を設定する常設の "Reasoning" ComboBoxを追加します。選択肢は
Codex自身から `model/list`(モデルごとの `supportedReasoningEfforts` /
`defaultReasoningEffort`)で取得します。選択は `settings.json` に永続化され、
毎ターン適用されます。

現状、reasoning effortはワンショットの `/reasoning` スラッシュコマンド(次の
1ターンのみ有効)からしか設定できません。

## 設計判断

- approval-modeピッカーのパターン(`ApprovalModeOption`)を踏襲した
  `ReasoningEffortOption` `[DataContract]` カタログを新設。Remote UIでは
  値コンバーターが使えないため、表示文字列はすべてViewModelで事前計算します。
- 先頭に "Default" センチネル(`Id = ""`)を置き、この場合 `turn/start` に
  `effort` を送らずモデル既定に委ねます(現行動作を完全に維持)。
- 永続化: `ExtensionSettings.ReasoningEffortId` を新設(安定IDのみ保存、
  `ApprovalModeId` と同じ理由)。
- モデル切替時: 新モデルの選択肢で再構築。永続IDが新モデルでサポートされていれば
  維持し、なければセンチネルへフォールバック(settingsは書き換えない。永続化は
  ユーザー操作時のみ)。ObservableCollectionはmerge-in-placeで更新(Clear+Addは
  Remote UIのstale-null write-backを誘発)。
- 優先順位: ワンショット `/reasoning` がそのターンのみピッカーに優先
  (`Effort = nextReasoningEffort ?? 永続値`)。`ConsumeNextTurnSettings` は
  無変更で整合します。
- 選択中モデルがeffortを報告しない場合、ピッカーは非表示
  (`HasReasoningEffortOptions` + 既存の `BoolToVis`)。
- effort IDはカタログのcasingに正規化して送信します。
- `/status` は実効effortを表示し、保留中のワンショットには
  "(next turn only)" を付記します。

## コントラクト / プロトコルへの影響

なし。`ModelInfo.SupportedReasoningEfforts`・`DefaultReasoningEffort`・
`StartTurnRequest.Effort` はエンドツーエンドで既存。`ContractVersions.Current`
は12のまま。

## 変更・新規ファイル

- `src/Codex.VisualStudio.Extension/ReasoningEffortPresentation.cs`(新規)
- `src/Codex.VisualStudio.Extension/ExtensionSettings.cs`: `ReasoningEffortId` 追加
- `src/Codex.VisualStudio.Extension/ChatViewModel.cs`: プロパティ群、
  `RefreshReasoningEffortOptions()`、`CreateStartTurnRequestAsync` のフォールバック、
  `/status` 表示
- `src/Codex.VisualStudio.Extension/ToolWindows/ChatToolWindowContent.xaml`:
  モデルピッカー後方にComboBox追加

## テスト

- `src/Codex.AppServer.Fake/Program.cs`: `model/list` に
  `supportedReasoningEfforts` / `defaultReasoningEffort` を追加(1モデルは
  effortなしのままにして非表示状態を検証)。turn開始時に `effort` をログ出力。
- `tests/Codex.VisualStudio.Ui.Tests/ViewModelTests.cs`: 選択肢生成(センチネル
  先頭・default表記)、永続化、`StartTurnRequest.Effort` への反映、モデル切替
  フォールバック(settings非書き換え)、`/reasoning` ワンショット優先(1ターン
  のみ)、stale-null write-backガード。

## ドキュメント

`doc/design.md`・`doc/implementation.md`・`doc/task.md`・`doc/adr.md`
(ワンショット優先の決定を記録)。日本語UIローカライズはスコープ外
(ローカライズ基盤が存在しないため)。

## 検証

1. `dotnet build`(TreatWarningsAsErrors)と両テストプロジェクトの `dotnet test`。
2. 手動(VS実験インスタンス): ピッカーにモデルのeffort一覧が表示される。選択して
   ターン送信、VS再起動後も選択が維持される。effort未報告モデルへ切替でピッカーが
   非表示になる。`/reasoning <level>` は1ターンのみ適用される。
3. Fake app-serverのログで `turn/start` に送られた `effort` 値を確認。
