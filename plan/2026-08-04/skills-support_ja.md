# Codex カスタムスキル対応

日付: 2026-08-04
追跡: Issue #119、sub-issue #120〜#127
状態: 実装前レビューと修正済み

## 概要

`doc/task.md` Phase 3.2 に基づき Codex custom skills 対応を追加する: キャッシュ付きの
`skills/list` 取得、`$<skill-name>` メンション解決と `skill` turn input item、
`skills/config/write` による有効/無効切替、`skills/changed` による invalidation。

本計画は GitHub Copilot が作成した草案を起点とし、実装着手前にこのリポジトリの
Worker/Contracts/Remote UI のパターンおよびベンダリングされた app-server スキーマと
突き合わせてレビューした。レビューにより、そのまま実装すると壊れる、または安全でない
挙動になる複数のブロッカーを修正した（下記参照）。

## プロトコルの前提

現在インストールされている `codex-cli`（0.145.0）からプロトコルスキーマを再生成し、
ベンダリング済み `schemas/`（2026-06-10 生成）と diff して確認した: `skills/*` の
スキーマはすべて変更なし。主な事実:

- `skills/list` は `{ cwds, forceReload }` を受け取る。`cwds` が空の場合はセッションの
  作業ディレクトリに解決される。レスポンスは cwd ごとのエントリの配列で、各エントリが
  自身の `skills[]` と `errors[]` を持つ — クライアント側でフラット化する際に
  `SKILL.md` のパース失敗を黙って捨ててはいけない。
- `SkillMetadata` に `id` フィールドは無い。同一性は `(name, scope, path)` タプルで
  判定する。`scope` は `user`・`repo`・`system`・`admin` のいずれか。
- `skills/list` にはページングカーソルが無い（`model/list` や
  `permissionProfile/list` と異なる）。レスポンス配列は依然としてサーバ供給で無制限な
  ので、クライアント側で上限を設ける必要がある。
- `skills/changed` は空の `params: {}` を持つ（params なしではない）。汎用通知テールに
  到達する前にこれを捕捉するハンドラが無いと、スキルファイルを保存するたびにチャット
  トランスクリプトへ `Unknown` の会話イベントが紛れ込む。
- `skill` turn input item は `{ type: "skill", name, path }` で、`mention` と構造的に
  対称。`skills/*` のいずれのメソッドもスキーマ上 experimental とはマークされていない。
- 同じスキーマ更新で `app/read` と `app/installed` が追加されたにもかかわらず、
  `AppUserInput` に相当する turn input item はまだ存在しない — 他所で計画されている
  `$<app-slug>` メンションは、現時点ではプロトコル側の裏付けが無い。

## 修正したブロッカー

元の草案はコンパイルは通るが、複数の点で実行時に壊れる状態だった:

1. **`skills/changed` がトランスクリプトに漏れる。** `account/login/completed` 等と
   同様に、`CodexSessionService` の汎用通知テールに到達する前にこの通知を捕捉する
   必要がある。
2. **skill turn item はファイル添付パイプラインを再利用してはいけない。** 同パイプ
   ラインは `File.Exists` と（既定で）ワークスペース包含を要求するが、多くのスキル
   パスは仕様上ディレクトリであったり、ワークスペース外（`user`/`system`/`admin`
   scope）に存在したりする。スキルには専用のリクエストフィールドと、構造的妥当性
   のみを検証する専用バリデータが必要。
3. **素の DTO は Remote UI で空行として描画される。** `[DataContract]`/`[DataMember]`
   型のみが VS 側プロキシへ届く。ツールウィンドウに表示するスキル一覧には、ワイヤ
   DTO を直接ではなく専用のプレゼンテーション型が必要。
4. **`IWorkerBridge` へのイベント追加はソース互換性を壊す。**（メソッド追加とは異なり、
   イベントには既定実装を持たせられない。）`ViewModelTests.cs` の手書きテストダブル
   は、`SkillsChanged` を追加する PR と同一 PR で明示的に更新する必要がある。
5. **contract version の bump が必要。**（13 → 14）`StartTurnRequest` と
   `ICodexWorkerClient` の変更と同じ PR で行わないと、古い Worker バイナリがチャット
   上に理由の見えない接続失敗を起こす。

## 確定した決定事項

| 論点 | 決定 |
|---|---|
| `$` メンショントリガー | v1 では skills 専用に予約。他所で言及されている `$<app-slug>` メンションは、app 用 turn input type がプロトコルに追加されるまで延期。 |
| `skills/config/write` の確認 | 確認ダイアログなし — ローカルかつ即時可逆な per-item トグルであるため。`system`/`admin` scope のスキルはクライアント側でトグル不可にし、UI は常にサーバの `effectiveEnabled` に状態を照合する（要求値ではなく）。 |
| Experimental API ゲート | `ExperimentalApiEnabled` ではゲートしない。既存の `-32601` capability probe のみに依拠する。プロトコル上 skills を experimental とする記載は無く、他所で使われているハードゲートのパターンはセッション中 sticky になってしまう。 |

## Sub-issue 内訳（#120〜#127）

各 PR は前段の PR からブランチし、単体でビルド・テスト可能な 8 段の stacked PR:

| # | 範囲 |
|---|---|
| #120 | Worker セッションでの `skills/list` 取得（contract bump、capability probe、上限、Fake app-server のシードデータ）。 |
| #121 | カタログをチャットトランスクリプトに一覧表示する `/skills` スラッシュコマンド — 最初のユーザ可視機能、XAML 変更なし。 |
| #122 | `skills/changed` invalidation と Worker 初の正のキャッシュ。 |
| #123 | 補完オーバーレイ抜きでの、キャッシュ済みカタログに対する `$skill` メンション解決と `skill` turn input item。 |
| #124 | コンポーザーのインライン `$` スキル候補オーバーレイ。 |
| #125 | 読み取り専用のスキルパネル（scope・状態・読み込みエラー）。 |
| #126 | `skills/config/write` による有効/無効切替 — スタック中唯一の mutation のため単独 PR に分離。 |
| #127 | ドキュメント（`doc/skills.md` + `_ja`、`doc/task.md`、`doc/slash-commands.md`）。 |

## 検証

1. 最初の PR に着手する前に、固定した Codex CLI バージョンからスキーマを再生成し、
   `skills/*` ファイルをベンダリング済みコピーと diff する。
2. warnings-as-errors での決定的なソリューションビルド 1 回、その後 `--no-build` で
   両テストプロジェクトを実行。
3. `CodexSessionServiceTests`/`WorkerRpcServiceTests` で capability-probe のフォール
   バック、キャッシュのヒット/invalidation、不正/切り詰められたペイロード、redaction
   をカバーする。
4. `ViewModelTests`/XAML 回帰テストで、トランスクリプト出力、パネルの排他制御、
   コンポーザー候補のキーボード操作、Remote UI サニタイズをカバーする。
5. 手動確認: `Codex.AppServer.Fake` に `skills/list`/`skills/changed`/`turn/start`
   リクエストを流し込み、シードカタログ、`skills/changed` でトランスクリプトに
   余分なイベントが出ないこと、`skill` turn item が出力されることを確認する。
