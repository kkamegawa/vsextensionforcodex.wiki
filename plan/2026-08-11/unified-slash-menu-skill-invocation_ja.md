# 組み込みコマンドとスキル呼び出しを Slash メニューへ統合

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/plan-2026-08-11-unified-slash-menu-skill-invocation)

日付: 2026-08-11
追跡: [Issue #140](https://github.com/kkamegawa/vsextensionforcodex/issues/140)
ベースライン: `main` の `249b2c4`

## 背景

現在の拡張機能では、スキルを選択する前に専用のスキルモードへ切り替える
必要があります。目標は ChatGPT app と同じように、組み込みコマンドとローカルで
利用可能なスキルを一つの Slash メニューに表示する体験です。既存の Worker による
スキル検出は取得の基準として維持し、この計画では最終的な呼び出し UI と turn input
への受け渡しを定義します。

過去の [Codex カスタムスキル対応](https://github.com/kkamegawa/vsextensionforcodex/wiki/plan-2026-08-04-skills-support_ja) にある呼び出し UI
部分は、この計画で置き換えます。Worker の検出方式とプロトコル上の知見は背景として
有効なため、書き換えずに残します。

## プロダクト上の決定事項

- Slash の検索 1 回で、一つのインライン・非ポップアップ候補リストを開きます。
- 組み込みコマンドを先に表示し、その後に `Skills` グループを表示します。
- スキルを選択すると削除可能なチップを付け、通常のコンポーザーをそのまま使えます。
- 1 turn に付けられるスキルは 1 つとし、別のスキルを選ぶと現在の選択を置き換えます。
- スキルの同一性は正確な `Name + Scope + Path` タプルで判定します。
- 無効なスキルも選択不可の状態行として表示します。
- 処理中の turn でスキルを暗黙に破棄しません。構造化入力を渡せる新しい turn まで
  スキル行を利用不可にします。
- `#` ファイル候補と Slash 候補は相互排他的なオーバーレイにします。
- `/skill`、`/skills`、インライン `$skill` 呼び出しはこの UI の対象外です。

## 情報構造

候補リストは、次のグループを持つ一つの仮想化 `ListBox` として実装します。

1. 既存の引数 UI を持つ組み込みコマンド。
2. `Skills` ヘッダーとスキル行。
3. 読み込み中、空、無効、上限到達、エラーを表す受動的な状態行。

スキル行には安全に選ぶために必要な情報だけを表示します: 表示名、説明、scope、
有効状態です。サーバー提供のアイコン、ブランド、既定プロンプト、ツールメタデータは
最初の選択 UI から意図的に除外します。選択したスキルは安定した automation name を
持つ削除可能なチップで表示します。リストとチップでは、Dark、Light、Blue、High
Contrast の各テーマで Visual Studio の foreground/background リソースペアを使います。

## プロトコルと状態の契約

- `Name`、`Scope`、`Path` を含む nullable な `StartTurnRequest.Skill` を追加します。
- turn item は `{ "type": "skill", "name": "...", "path": "..." }` としてシリアライズします。
- Worker から拡張機能への `SkillsChanged` bridge event を追加します。
- invalidation、generation guard、有効状態検証を持つ Worker スキルキャッシュを維持し、
  `turn/start` の直前に検証します。
- 選択した正確な同一性を最新カタログに対して検証し、古い行を信頼したり選択を暗黙に
  破棄したりしません。
- 処理中の turn では既存のコンポーザー状態を保ちますが、構造化スキル入力を渡せない
  リクエスト経路へ選択を入れないようにします。

## 実装フェーズ

### 1. 契約と Worker bridge

v15 プロトコル DTO、シリアライザー、bridge event、キャッシュ無効化、generation guard
を定義します。既存の Worker 検出動作を維持し、選択した同一性の検証を明示します。

### 2. 統合プレゼンテーションモデル

wire DTO とは分離したプレゼンテーションモデルを作成します。既存のコマンド引数動作を
保ったまま、組み込みコマンド定義と Worker のスキルカタログを一つの候補ソースへ統合します。

### 3. コンポーザー操作

インラインのグループ化リスト、スキルチップ、置換・削除操作、キーボード操作、automation
name、無効・状態行、`#` ファイル候補との相互排他を追加します。選択後も通常のコンポーザーを
有効に保ちます。

### 4. turn への受け渡しと堅牢性

選択を `turn/start` に接続し、古いまたは無効な同一性を拒否します。読み込み中・エラー・
上限到達状態を扱い、古い generation の結果で `SkillsChanged` が UI を再投入しないようにします。

### 5. ドキュメントとテスト

英語ドキュメントと対応する `_ja.md` を追加します。Worker、ViewModel、シリアライズ、
キーボード、アクセシビリティ、XAML/テーマ回帰をカバーします。

## 検証

- warnings-as-errors ビルドと、Worker、ViewModel、シリアライズ、UI の重点テストを実行します。
- 組み込みコマンド、スキル、置換、削除、無効行、`#` ファイル候補が決定的に動作することを確認します。
- 狭い幅と 200% DPI の Experimental Instance で Dark、Light、Blue、High Contrast のスクリーンショットを確認します。
- スクリーンショットを信頼する前に、再ビルド成果物、VSIX、配置済み DLL の hash と埋め込み XAML を検証します。
- 処理中の turn やカタログ invalidation 後にスキルが暗黙に破棄されないことを確認します。

## 対象外

- この計画では別のスキルパネルや mode/toggle を追加しません。
- 新しい NuGet パッケージ、`.vsct` コマンド、in-process 拡張パッケージは必要ありません。
- 過去の issue は再オープン・書き換えせず、呼び出し UI の提案部分だけをこの計画で置き換えます。
