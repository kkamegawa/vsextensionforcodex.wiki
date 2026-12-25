# Codex CLI 0.180.0 対応計画

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-180-support)

親 Issue [#427](https://github.com/kkamegawa/vsextensionforcodex/issues/427) · [0.179.0 の前提設計](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-179-support_ja) · [スレッド別承認の設計](https://github.com/kkamegawa/vsextensionforcodex/wiki/thread-history-and-approval-state_ja)

## 背景と対象範囲

Visual Studio は Worker を介してローカルまたはリモートの app-server と通信する。#399 の 0.179.0 対応と #419 のスレッド別承認を引き継ぎ、以下の7機能に対応する。タスクの追跡、ポリシーの判定、ファイル保存は CLI が担い、Visual Studio は表示、安全な移動、ユーザーの選択を扱う。ログイン方式の強制、端末専用オプション、スケジュール作成 UI は対象外とする。

## 設計

### 契約と導入方針

最低版は `0.171.0` とし、安定版 `0.170.x` の互換モードと現行の推奨版 `0.177.3` を維持する。`app-server-contract.json`、リリース検証、スキーマキャッシュ、CI の上限を `0.180.0` にそろえる。Windows x64 と Arm64 の公式パッケージおよび実行ファイルを SHA-256 で固定する。両端のバージョンで安定版と実験版のスキーマを生成し、利用する差分を分類する。実験的 API は有効化しない。中間版は CI の体系的な評価対象外とする。

リモート接続でも接続先 app-server のバージョンで判定する。旧版または版が不明の場合は、新しい要求や追加引数を送らない。応答の欠落項目は利用不可として扱う。未対応のメソッドや引数を明示するエラーでは、安全な読み取りに限り従来の要求に戻す。書き込みとターンは自動再送しない。動的な表示は `SafeMarkdownService`、診断の秘匿化は `ISecretRedactor`、破壊的操作の承認は `IApprovalPolicyEngine` を経由する。

### 1. 承認者

全体の既定値とスレッド別の明示設定を維持する。Chat は読み取り専用で承認者はユーザーとする。Ask は `user`、Auto は `auto_review` を送り、Full access は引き続き確認を必須とする。Custom は上書き履歴のないスレッドで一連の上書き項目を省略する。以前の指定が残り得る場合は #422 の確認付き新規スレッド作成に従う。項目の省略では過去の上書きを解除できない。

条件を満たす `workspace-write` では、承認者が未指定ならサーバーが自動レビューを選ぶ場合がある。プロバイダー、Guardian、管理ポリシーの判定はサーバーに委ねる。選択欄は要求したモードを示し、既存の実効権限欄は対象スレッドで確定した `approvalsReviewer` または未確認状態を示す。スレッド切り替え、再接続、アカウント変更後に古い応答を適用しない。既定の承認者を明示選択として保存せず、別の承認要求に許可を流用しない。

### 2. 長時間の MCP 呼び出し

タスクの追跡は CLI が担う。`item/started` から `item/completed` まで、長さを制限した `item/mcpToolCall/progress` の最新の `message` を該当ツールカードに表示する。状態パーティション、所有者世代、接続世代、`threadId`、`turnId`、`itemId` をそれぞれ独立したキー要素とする。識別情報の欠落と重複文言は無視する。開始前の進捗は実行中ターンの件数制限付きキャッシュで呼び出しごとに最新の1件だけ保持する。通知欄には重複表示しない。

処理中や入力待ちの文言は受け取った内容を表示する。入力操作は実際の入力要求を受けた場合だけ提示する。項目完了、中断を含む `turn/completed`、切断時に一時表示を消し、最終結果は保持する。終了済みの呼び出しやターンに届いた遅延通知を破棄し、スレッド切り替えで他の会話に進捗を移さない。

### 3. ファイル参照

Worker の契約、ストリーミング、履歴復元で `agentMessage.fileEnvironment` を引き継ぐ。メッセージの `environmentId`、任意の `cwd`、`workspaceRoots` を保持し、相対リンクには生成時の作業ディレクトリを優先する。作業ディレクトリがなければ一意に対応付けられるルートを使う。メタデータのない旧履歴は従来のスレッド単位の解決を使う。不正な情報、別環境、曖昧な対応付けはテキスト表示にとどめる。

環境 ID は厳密に照合する。パス情報からアクセス権を付与しない。生成元のパス形式を尊重し、リモートパスは `RemotePathMapper` で変換する。Visual Studio で検証済みの行を開く直前に所有者、対応付け、ファイル種別、物理パス、`LocalPathBoundary` を再検証する。ルート外への移動、ジャンクション経由の逸脱、未対応の URI スキームは拒否し、ローカルの同名ファイルで代替しない。

### 4. Gateway のお知らせ

既存の `configRequirements/read` のお知らせは #404 のスコープ別ハッシュで管理する。対応する接続先では `account/workspaceMessages/read` を別途非同期で読み取る。登録済み Gateway で有効な場合だけ Gateway のメッセージを表示する。`gateway` が null なら既存の経路を維持する。配信元ごとに識別し、既存のテキスト専用パネルに1件ずつ表示する。所有者変更時に更新し、定期取得は表示中に毎分1回までとする。読み取りや失敗で会話の開始を妨げない。

`dismissedMessageId` に該当する通知を除外する。「閉じる」では現在の所有者、スコープ、掲載内容を再確認し、表示時の `scopeId` と `messageId` を `account/organizationMessages/dismiss` に渡す。再取得で反映を確認し、失敗時は再操作できるようにする。古い応答は破棄し、新しい掲載 ID は再表示する。非表示状態は app-server が自身の `CODEX_HOME` に保存し、同じ保存先とスコープを使うクライアント間で共有する。本文のログ出力やサーバーファイルの直接編集は行わない。

### 5. 委任と自動実行の履歴

`functionCallOutput.kind` が `delegation` または `automation` で、内容を識別できる空でないテキストに、翻訳済みの依頼元ラベルを付ける。通常の `toolResult`、欠落、未知の種別は従来の処理を維持する。スケジュール内部情報や非テキストをユーザー指示として表示しない。サーバーのプレビューと要約は重複表示しない。`isSteer` の指示は実行中のターン内に置き、要約の先頭にしない。履歴再生と追加読み込みではスレッド、ターン、項目ごとに重複を除く。ラベルから権限の付与やタスクの登録は行わない。

### 6. 生成画像

`tools.image_generation.storage` は CLI 設定に従う。既定は `codex_home`。`workspace` では既定の実行環境の作業ディレクトリ配下にある `generated_images` に CLI が書き込む。検証済みの成果物で利用できるプレビュー、開く、保存場所の表示だけを提供する。`savedPath` は既存のローカルまたはリモートの境界で検証する。保存拒否時はサイズと形式を検証できるインライン画像があれば表示し、なければプレビュー不可を示す。参照 ID だけならファイル操作を提供しない。パスの推測、書き込みの再試行、別の場所へのコピーは行わない。

### 7. 設定取得

対応サーバーでは Reasoning Summary と Windows Sandbox 診断の実効値取得に `config/read` の `excludeOrigins` を使う。`includeLayers` が必要なプリセット取得は維持する。同じ設定で解析結果、応答バイト数、要求数を比較し、生の設定は記録しない。現時点では `experimentalFeature/list` の呼び出し元がないため、`names` や `compact` のための通信を追加しない。統合時に利用箇所があればページ分割前に絞り込み、`states` のタプル形式とオブジェクト形式の両方を処理する。従来形式では `data` を使う。

## 実装段階と PR の順序

上から順にレビューしてマージする。スレッド別承認の統合前はそのブランチ、統合後は main を起点とする。各実装に対応するテストを含める。3～9 は契約に依存し、それぞれ独立して検証できる。差分を順にレビューできるようブランチを積み重ね、全機能の後に利用者文書を置く。

| 順序 | 対象 | Head | Base | Issue | 依存先 |
|---:|---|---|---|---|---|
| 1 | 設計と ADR | `codex/428-0180-design` | `codex/422-thread-approval-selection` | [#428](https://github.com/kkamegawa/vsextensionforcodex/issues/428) | [#422](https://github.com/kkamegawa/vsextensionforcodex/issues/422) |
| 2 | 契約と CI | `codex/429-0180-contract` | `codex/428-0180-design` | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) | [#428](https://github.com/kkamegawa/vsextensionforcodex/issues/428) |
| 3 | 承認者の既定動作 | `codex/430-0180-approval` | `codex/429-0180-contract` | [#430](https://github.com/kkamegawa/vsextensionforcodex/issues/430) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 4 | MCP の進捗 | `codex/431-0180-mcp` | `codex/430-0180-approval` | [#431](https://github.com/kkamegawa/vsextensionforcodex/issues/431) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 5 | メッセージ生成時のファイル参照 | `codex/432-0180-links` | `codex/431-0180-mcp` | [#432](https://github.com/kkamegawa/vsextensionforcodex/issues/432) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 6 | Gateway のお知らせ | `codex/433-0180-notices` | `codex/432-0180-links` | [#433](https://github.com/kkamegawa/vsextensionforcodex/issues/433) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 7 | 委任と自動実行の履歴 | `codex/434-0180-history` | `codex/433-0180-notices` | [#434](https://github.com/kkamegawa/vsextensionforcodex/issues/434) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 8 | 生成画像の保存 | `codex/435-0180-images` | `codex/434-0180-history` | [#435](https://github.com/kkamegawa/vsextensionforcodex/issues/435) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 9 | 設定取得の軽量化 | `codex/436-0180-config` | `codex/435-0180-images` | [#436](https://github.com/kkamegawa/vsextensionforcodex/issues/436) | [#429](https://github.com/kkamegawa/vsextensionforcodex/issues/429) |
| 10 | 利用者文書と統合受け入れ | `codex/437-0180-docs` | `codex/436-0180-config` | [#437](https://github.com/kkamegawa/vsextensionforcodex/issues/437) | [#430](https://github.com/kkamegawa/vsextensionforcodex/issues/430), [#431](https://github.com/kkamegawa/vsextensionforcodex/issues/431), [#432](https://github.com/kkamegawa/vsextensionforcodex/issues/432), [#433](https://github.com/kkamegawa/vsextensionforcodex/issues/433), [#434](https://github.com/kkamegawa/vsextensionforcodex/issues/434), [#435](https://github.com/kkamegawa/vsextensionforcodex/issues/435), [#436](https://github.com/kkamegawa/vsextensionforcodex/issues/436) |

## 検証と推奨版の判定

**自動検証**　公式ハッシュ、スキーマ生成、Windows Sandbox の4構成での起動、警告ゼロの Release ビルド、Core と UI のテストを確認する。Fake Server で所有者変更、中断、履歴欠落、古い非表示操作、パス拒否、旧版への切り替えを検証する。日英のリンクとバージョン表記を照合する。

**手動検証**　Visual Studio 2026 Experimental Instance でローカル接続、リモート接続、再接続、スレッド切り替えを試す。承認者、並行する MCP カード、移動先の行、保存先の共有と分離、履歴ラベル、画像保存の成否、設定の一致を確認する。UI の変更はライト、ダーク、狭い幅の画面を機密情報を除いて記録し、キーボード操作、フォーカス、折り返しを確認する。

**推奨版の判定**　リビジョン、CLI と VSIX のバージョン、アーキテクチャ、接続種別ごとに証跡を残し、実機、模擬、未実施を区別する。必須の実機確認と自動検証がすべて合格した場合にのみ推奨版を変更する。Gateway やリモート環境がなければ該当項目は未確認のまま残す。

## 参考資料

[Codex CLI 0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0) · [app-server](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/app-server/README.md) · [Auto review](https://github.com/openai/codex/pull/68884) · [File environment](https://github.com/openai/codex/pull/68845) · [Image storage](https://github.com/openai/codex/pull/68998)
