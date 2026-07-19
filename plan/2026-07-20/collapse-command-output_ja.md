# チャットトランスクリプトのコマンド出力折りたたみ

日付: 2026-07-20
トラッキング: Issue #80、sub-issue #81・#82・#83
ステータス: 承認済み

## 概要

コマンド実行出力(`Command` ロール、`CommandOutputDelta` アイテム)は現在チャット
トランスクリプトに全文表示され、大きな縦領域を占有しています。Claude Code /
Codex CLI と同様に、既定で折りたたんで表示します — 先頭3行のプレビューと、
隠れた行数を示す展開ボタン(「▶ +N lines」)を表示し、クリックで全文表示に
切り替えます。

決定事項:

- 行数に関係なく常に折りたたみ(閾値方式ではない)。3行以下の出力はそのまま
  全文表示し、ボタンは表示しません。
- 折りたたみ時の表示 = 先頭3行プレビュー + 行数ボタン(ヘッダーのみではない)。

対象外: ワーカー/コントラクトの変更。`StreamingBuffer` の 2 MiB 上限と
`ConversationEventKind` は現状維持。拡張側(ビューモデル + Remote UI XAML)のみの
変更です。

## 主要な制約 (Remote UI)

- `ChatToolWindowContent` は `RemoteUserControl`: コードビハインド不可、カスタム
  コンバーター不可、バインドするプロパティはすべて `[DataContract]` 型の
  `[DataMember]` である必要があります。
- Reasoning アイテムで確立済みの折りたたみイディオム(トグル `Button` +
  `IsCollapsed` bool + `Visibility` DataTrigger)を流用します。`Expander` は
  導入しません。
- `TreatWarningsAsErrors`、UTF-8 BOM、CRLF、コメントは英語。

## 変更内容

### 1. `src/Codex.VisualStudio.Extension/ChatViewModel.cs` — `ChatItemViewModel`

- `CommandPreviewLineCount = 3` と、プレビューテキスト・隠れ行数のバッキング
  フィールドを追加。
- コンストラクター: コマンドアイテムも折りたたみ状態で開始
  (`kind is ReasoningSummaryDelta or CommandOutputDelta`)し、プレビューを計算。
- `Text` セッター: 変更のたびにプレビューを再計算し、ストリーミングのデルタ追記
  経路を `OnConversationEventAsync` 無変更でカバー。
- 新規 `[DataMember]` プロパティ:
  - `CollapsedPreviewText` — 先頭3行(末尾の `\r`/`\n` はトリム)。
  - `HasCollapsibleCommandOutput` — 隠れ行がある場合のみ true。ボタンと
    プレビューの表示を制御し、短い出力は全文表示・ボタンなし。
  - テスト用の非 DataMember `HiddenLineCount`。
- `CollapseButtonText` を種類別に一般化(Reasoning の値は不変):
  コマンド折りたたみ時 → 「▶ +1 line」/「▶ +{n} lines」、展開時 → 「▼ Collapse」、
  Reasoning → 「▶ Reasoning」/「▼ Reasoning」(変更なし)。
- private `UpdateCommandPreview()`: コマンドアイテム以外では no-op。デルタごとに
  全バッファを `Split` せず、`IndexOf('\n')` の単一走査。論理行は `\n` ごとに1行、
  末尾が `\n` でない場合は最後の部分行を1行として数える — 末尾の `\n` を隠れ行と
  して数えてはいけない。値が変化した場合のみ変更通知を発行。

### 2. `src/Codex.VisualStudio.Extension/ToolWindows/ChatToolWindowContent.xaml`

- 折りたたみボタン: 既存の `IsReasoningItem` トリガーに加え、`MultiDataTrigger`
  (`IsCommandItem` + `HasCollapsibleCommandOutput` → `Visible`)を追加。
  `AutomationProperties.HelpText` を付与。
- `CollapsedPreviewText` にバインドする新しいプレビュー `TextBlock`。コマンド
  テキストと同じ等幅スタイル(Consolas 11、ウィンドウテキストブラシ)。
  3条件の `MultiDataTrigger`(`IsCommandItem` + `IsCollapsed` +
  `HasCollapsibleCommandOutput`)で表示。
- 本文 `TextBlock`: 折りたたみ中に全文を隠す、対になる3条件トリガーを追加。
  `Visibility` のみを設定するため等幅フォントのトリガーとは競合しません。

### 3. テスト

`tests/Codex.VisualStudio.Ui.Tests/ViewModelTests.cs`

- `ChatItemViewModel_CommandItem_KindFlags` を更新: コマンドアイテムは折りたたみ
  状態で開始。短い出力では折りたたみ UI が出ないことを検証。
- 新規テスト: 長い出力のプレビューと隠れ行数、末尾改行エッジを含む短い出力、
  単数形「+1 line」ラベル、「▼ Collapse」へのトグル、ストリーミングデルタ中も
  折りたたみ維持・プレビューは3行で固定・行数のみ増加。
- Reasoning の折りたたみテストは無変更で成功すること。

`tests/Codex.VisualStudio.Ui.Tests/TranscriptPresentationTests.cs`

- プレビュー TextBlock(等幅、テーマブラシ、3条件表示トリガー)、本文の非表示
  トリガー、折りたたみボタンの表示トリガーに対する XAML-as-XML アサーション。

## 検証

- `dotnet build`(警告はエラー扱い)→ UI テストプロジェクト → ソリューション全体の
  テスト実行。
- 手動: VS 実験インスタンスで実際の codex セッションを使い、複数行出力のある
  コマンドを実行するプロンプトを投げる。Command カードが3行 + 「▶ +N lines」で
  表示され、展開で「▼ Collapse」になり、短い出力ではボタンが出ず、ストリーミング
  中もカードの高さが固定のままであることを確認。
