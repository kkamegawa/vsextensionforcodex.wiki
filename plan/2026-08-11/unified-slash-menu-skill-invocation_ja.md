# 組み込みコマンドとスキル呼び出しを Slash メニューへ統合

[English](unified-slash-menu-skill-invocation)

日付: 2026-08-11
追跡: [Issue #140](https://github.com/kkamegawa/vsextensionforcodex/issues/140)
ベースライン: `main` の `249b2c4`

## 背景

現行 main で実装済みなのは Worker 側の `skills/list` 検出までで、Extension の
スキル UI と turn input への受け渡しは未実装です。目標は ChatGPT app と同じように、
組み込みコマンドとローカルで利用可能なスキルを一つの Slash メニューに表示する体験です。

過去の [Codex カスタムスキル対応](skills-support_ja) にある呼び出し UI
部分は、この計画で置き換えます。Worker の検出方式とプロトコル上の知見は背景として
有効なため、書き換えずに残します。

## プロダクト上の決定事項

- Slash の検索 1 回で、一つのインライン・非ポップアップ候補リストを開きます。
- 組み込みコマンドを先に表示し、その後に `Skills` グループを表示します。
- スキルを選択すると削除可能なチップを付け、通常のコンポーザーをそのまま使えます。
- 1 turn に付けられるスキルは 1 つとし、別のスキルを選ぶと現在の選択を置き換えます。
- スキルの同一性は正確な `Name + Scope + Path` タプルで判定します。
- 無効なスキルも選択不可の状態行として表示します。
- 処理中または承認待ちの turn でもスキルを選択・置換・削除できます。スキルチップが
  保留中は Send/steer を無効化し、待つかチップを削除するよう案内します。チップは
  成功した次の `turn/start` の後だけ削除します。
- `#` ファイル候補と Slash 候補は相互排他的なオーバーレイにします。
- `/skill`、`/skills`、インライン `$skill` 呼び出しはこの UI の対象外です。
- Slash トリガーはコンポーザーテキストの先頭(`/` が index 0)に固定します。
  Remote UI はキャレット位置を取得できないため(ADR-001)、真の意味での
  途中入力トリガーはこの UX では実現できません。
- スキル候補の照合には `/` 以降のテキスト全体をクエリとして使います。
  スキル名には空白やドットを含み得るため(`NormalizeSkillName` は両方を許容)、
  既存のパーサのように最初の空白で分割すると `write tests` のようなスキル名に
  到達できなくなるためです。
- スキル名が組み込みコマンド名、または別 scope の他のスキル名と衝突する場合、
  組み込みコマンドを先に表示し、スキル行には scope バッジを付けます。
  実行はチップ経由で行われ自由テキストの再パースを介さないため、曖昧さは生じません。
- スキルチップは既存の単一スロットである `SlashCommands.ActiveCommand` チップを
  再利用しません。このチップは有効時にコンポーザーのテキストボックスを隠すためです。
  代わりに既存の pending-attachment チップと同様のリスト形式の別スロットとし、
  スキル選択後もコンポーザーが表示・編集可能な状態を保ちます。また、スキル候補の
  accept では(現在の組み込みコマンドの accept とは異なり)コンポーザーのテキストを
  クリアしません。
- スキル選択時は `/...` の検索文字列だけを `SetComposerText("")` で消し、通常の
  コンポーザーは表示したままにします。`SlashCommands.ActiveCommand` は再利用しません。

## 情報構造

候補リストは、次のグループを持つ一つの仮想化 `ListBox` として実装します。

1. 既存の引数 UI を持つ組み込みコマンド。
2. `Skills` ヘッダーとスキル行。
3. 読み込み中、空、無効、上限到達、エラーを表す受動的な状態行。

スキル行には安全に選ぶために必要な情報だけを表示します: 表示名、説明、scope、有効状態、
および個別検証済みの app-server interface メタデータです。選択したスキルは安定した
automation name を持つ削除可能なチップで表示します。リストとチップでは、Dark、Light、
Blue、High Contrast の各テーマで Visual Studio の foreground/background リソースペアを使います。

組み込み候補は既存の先頭トークン検索と上限8件を維持します。スキル候補は `/` 以降の
残り全体（空白・dot を保持）で検索し、上限20件とします。順位は Name完全一致、表示名完全一致、
Name/表示名前方一致、単語境界前方一致、Name/表示名部分一致、説明部分一致の順とし、同順位は
有効状態、scope優先順位（repo、user、system、admin、unknown）、表示名、Name、Pathで安定化します。
上限超過とWorker側のtruncatedは別々の受動的状態行で表示します。同名・同scope・別pathはraw pathを
表示せず、`Repository 1 of 2` のような安全な suffix で区別します。

### app-server メタデータの安全な採用

本計画は、[ADR-008](adr_ja#adr-008-スキルカタログ取得-capability-probing-flattening-contract-scope)
が `SkillInfo` 契約から明示的に除外したフィールド(`interface.iconSmall`/`iconLarge`、
`brandColor`、`defaultPrompt`、`dependencies.tools[]`)を再採用します。ADR-008 は
これらの再追加について「独自のセキュリティレビューを要し、単なる契約拡張ではない」と
明記しています。そのため本計画の Phase 1 では、そのレビュー結果を記録し ADR-008 の
除外フィールドに関する決定を正式に supersede する **ADR-009** を作成してから、
これらのフィールドを wire 契約へ追加します。

現時点で Remote UI には画像バインディングの経路が一切存在せず(すべての glyph は
Segoe MDL2 のコードポイントであり、カスタムコンバーターは VS プロセス境界を越えて
解決されません)、Phase 1 にはキャッシュ URI への `Image.Source` バインディングが
Remote UI 境界を越えて実際に描画されるかを確認する spike も含めます。spike が
失敗した場合、初期リリースは固定 glyph へのフォールバックのみとし、アイコン描画は
後続の計画へ持ち越します。

app-server の `interface` と `dependencies.tools` メタデータは、各フィールドを個別に検証し、
安全なフォールバックを持たせたうえで採用します。

- **`iconSmall`** は cache URI の `Image.Source` spike が成功した場合だけ初期採用します。失敗時は
  初版を固定 glyph とし、icon DTO/RPC を v15 から除外します。成功時、Worker はシンボリックリンク解決後も skill root 配下で
  あることを検証し、PNG のみ、256 KiB 以下、512x512 以下、単一フレームという上限を適用します。
  Worker の `worker/skills/icon/read` 操作はバイト列を返し、Extension はデコード後に Extension 所有の
  SHA-256 キャッシュ PNG へ再エンコードします。Remote UI には安全なキャッシュ URI だけを渡し、raw
  path は渡しません。無効または取得不能なアイコンは固定 glyph にフォールバックします。
  `iconLarge` と SVG は対象外です。
- **`brandColor`** は厳密な `#RRGGBB` のみ受け付け、正規化後に小さなアクセントまたは glyph の装飾
  にだけ使います。任意のテキスト背景には使いません。High Contrast では常に Visual Studio の
  theme resource を使います。
- **`defaultPrompt`** は `ISecretRedactor` を通し、制御文字を除去し、4096 文字で切り詰めた後、
  Extension の `SafeMarkdownService` で表示します。スキルチップの後に任意の候補として表示し、
  コンポーザーが空の場合にユーザーが明示操作したときだけ挿入します。既存テキストの上書きや自動送信はしません。
- **`dependencies.tools`** は表示専用メタデータです。契約で公開するのは最大16件の `type`、`value`、
  `description` だけとし、raw URL や command は Remote UI に公開しません。UI は badge または tooltip を
  表示するだけで、準備状態の確認、実行、インストール、自動承認は行いません。未知の type は汎用ラベルにします。

アイコンキャッシュは Extension 所有の `%LOCALAPPDATA%/Kkamegawa.CodexForVisualStudio/skill-icons/v1`
に置き、最大32ファイル・合計8 MiB、SHA-256名、atomic write、LRU、複数VSインスタンス間のlockを適用します。
lock timeout、破損、無効画像では固定 glyph にフォールバックします。

すべての動的な app-server 文字列には既存の境界を適用します: Worker のログは `ISecretRedactor`、
Extension の表示文字列は `SafeMarkdownService` を通し、raw path は Remote UI の data member にしません。
メタデータの一つが不正でも他のフィールドまで隠さず、フィールド単位でフォールバックします。

## プロトコルと状態の契約

- `Name`、`Scope`、`Path` を含む nullable な `StartTurnRequest.Skill` を追加します。
- turn item は `{ "type": "skill", "name": "...", "path": "..." }` としてシリアライズします。
- Worker から拡張機能への `SkillsChanged` bridge event を追加します。
- invalidation、generation guard、有効状態検証を持つ Worker スキルキャッシュを維持し、
  `turn/start` の直前に検証します。
- 選択した正確な同一性を最新カタログに対して検証し、古い行を信頼したり選択を暗黙に
  破棄したりしません。
- 処理中の turn では既存のコンポーザー状態を保ち、保留中のスキルをtext-onlyの
  `turn/steer` 経路へ入れないようにします。次の成功した `turn/start` までチップを保持します。
- 検証済みメタデータを v15 の `SkillInfo` 契約へ追加し、icon read 操作を追加します。raw path は
  Remote UI の data member には残しません。
- `IWorkerBridge.ListSkillsAsync` を追加します(対応する `FakeWorkerBridge` の
  テスト実装も含む)。現状、拡張機能から Worker のスキルデータへ到達する経路は
  一切存在せず、issue #120 は Worker の RPC 境界で止まっています。
- `Scope` は選択の検証と表示のためだけに `StartTurnRequest.Skill` に載せます。
  app-server の `SkillUserInput` スキーマは `{ type, name, path }` のみを
  受け付けるため、シリアライズする turn item には含めません。
- 候補リストはキー入力のたびに `skills/list` を呼んではいけません。既存の
  usage/rate-limit ポーリング(ADR-005)で使われている generation guard + TTL
  パターンを再利用してカタログをキャッシュ・無効化します。
- `skills/list` が未対応の場合(セッション内で sticky な `-32601` capability
  probe)、メニューはセッションの残り期間、組み込みコマンドのみに degrade します。
  この「未対応」状態は「スキル 0 件」とは視覚的・プログラム的に区別できる状態に
  します。
- 処理中の turn で付けたスキルチップは破棄せず保持し、後続の `turn/start` が
  成功した場合にのみクリアします(`ClearSentAttachments` と同じパターン)。
  `turn/steer` はテキスト専用(ADR-001)であり、turn 途中でスキルを渡す経路が
  ないためです。
- granular 承認リクエストへの `skill_approval` 送出は本計画の対象外とします。
  検証では、スキル呼び出しに起因する想定外の承認プロンプトが、クラッシュしたり
  暗黙に進行したりせず、既存の安全側動作(拒否または汎用表示)にフォールバック
  することのみを確認します。

## 実装フェーズ

### 1. 契約と Worker bridge

v15 プロトコル DTO、シリアライザー、bridge event、60秒のWorker正本キャッシュ、
`skills/changed` 無効化、generation guard、`turn/start` 直前の有効な完全同一性検証を定義します。
app-serverのskill itemにはScopeをシリアライズしません。**ADR-009** を作成し、
`IWorkerBridge.ListSkillsAsync` とその `FakeWorkerBridge` 実装を追加します。アイコンRPC/cacheはspike成功まで保留します。

### 2. 統合プレゼンテーションモデル

wire DTO とは分離したプレゼンテーションモデルを作成します。組み込み候補8件、スキル候補20件、
読み込み中・空・unsupported・失敗・truncated行、scope badge、決定的な順位を持つ一つの仮想化
ListBoxへ統合します。

### 3. コンポーザー操作

インラインのグループ化リスト、独立した一枠のPendingSkillチップ、置換・削除操作、キーボード操作、
automation name、無効・状態行、メタデータ表示、`#` ファイル候補との相互排他を追加します。選択時は
`SetComposerText("")` でSlash検索だけを消し、通常のコンポーザーを表示し続けます。
組み込みは8件、スキルは20件までとし、上限到達理由を状態行で区別します。

### 4. turn への受け渡しと堅牢性

選択を `turn/start` に接続し、古い・無効・unsupportedな同一性を拒否します。保留中はsteerを無効化し、
成功時だけチップを消去します。読み込み中・エラー・上限到達状態を扱い、古い generation の結果で
`SkillsChanged` が UI を再投入しないようにします。

### 5. ドキュメントとテスト

英語ドキュメントと対応する `_ja.md` を追加します。Worker、ViewModel、シリアライズ、
キーボード、アクセシビリティ、XAML/テーマ回帰をカバーします。parser の上限、redaction、
厳密な色、依存関係表示、icon の containment/symlink/形式/画素数/cache race、明示的な prompt
挿入、raw data member の回帰もテストします。`doc/slash-commands.md`(現在「コマンドは
モデルへのプロンプトテキストとして送られることはない」と記載しており、スキルでは
成り立たなくなります)、`doc/plan.md` と `doc/task.md`(`$<skill-name>` トリガーとして
記載)、およびそれぞれの `_ja` 版を更新します。

## 検証

- warnings-as-errors ビルドと、Worker、ViewModel、シリアライズ、UI の重点テストを実行します。
- 組み込みコマンド、スキル、置換、削除、無効行、`#` ファイル候補が決定的に動作することを確認します。
- 狭い幅と 200% DPI の Experimental Instance で Dark、Light、Blue、High Contrast のスクリーンショットを確認します。
- スクリーンショットを信頼する前に、再ビルド成果物、VSIX、配置済み DLL の hash と埋め込み XAML を検証します。
- 処理中の turn やカタログ invalidation 後にスキルが暗黙に破棄されないことを確認します。
- メタデータ採用によって raw path、URL、command、secret、未検証画像が Remote UI に漏れないことを確認します。
- 処理中の turn で付けたスキルチップが、次に成功する `turn/start` まで残り、暗黙に破棄されないことを確認します。
- 「スキル未対応」状態が「スキル 0 件」と区別可能な表示になることを確認します。
- スキルに起因する想定外の承認プロンプトが安全側動作にフォールバックすることを確認します。
- 処理中の turn やカタログ invalidation 後もチップが暗黙に破棄されないことを確認します。

## 対象外

- この計画では別のスキルパネルや mode/toggle を追加しません。
- 新しい NuGet パッケージ、`.vsct` コマンド、in-process 拡張パッケージは必要ありません。
- `iconLarge`、SVG、任意の brand-color 背景、自動 prompt 挿入・送信、依存関係の準備状態確認・実行・
  インストール・自動承認は対象外です。
- 過去の issue は再オープン・書き換えせず、呼び出し UI の提案部分だけをこの計画で置き換えます。
- turn リクエストへの `skill_approval` 送出。
- 真の意味での途中入力トリガー。Slash トリガーはコンポーザーテキストの先頭に固定します。
