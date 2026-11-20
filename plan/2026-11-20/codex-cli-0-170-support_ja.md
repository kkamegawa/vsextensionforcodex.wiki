# Codex CLI 0.169〜0.171 対応計画

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-170-support)

## バージョン方針

| 用途 | CLI バージョン |
| --- | --- |
| ローカル・リモート接続の最低対応 | 0.169.0 |
| 回帰確認の固定版 | 0.169.1 と 0.170.0 |
| ターゲットと推奨版 | 0.171.0 |

0.169.0 は最低版のスモークに使います。生成した stable・experimental スキーマが 0.169.1 と同等であることを確認します。バージョン比較は従来の Semantic Versioning の優先順位を使い、ターゲットより新しい版には確認状況を案内します。

[親 Issue #326](https://github.com/kkamegawa/vsextensionforcodex/issues/326) · [0.169.1 リリース](https://github.com/openai/codex/releases/tag/rust-v0.169.1) · [0.170.0 リリース](https://github.com/openai/codex/releases/tag/rust-v0.170.0) · [0.171.0 リリース](https://github.com/openai/codex/releases/tag/rust-v0.171.0)

## 実装

### 1. ベースラインを移行する

バージョン方針の ADR、英日設計、契約 manifest、ビルド用スキーマの固定、CI マトリクス、セットアップ案内を更新します。0.167・0.168 系の配布物ピン、スキーマ比較、回帰フィクスチャ、その版だけに必要だった分岐を削除します。0.169 までの機能条件をベースラインに統合し、対応版に必要な任意フィールドの処理、機能条件、フォールバックを維持します。接続初期化時に 0.169.0 未満を拒否し、推奨の 0.171.0 パッケージへの更新を案内します。旧版は拒否確認に使い、過去の実装記録を保存します。

[#327](https://github.com/kkamegawa/vsextensionforcodex/issues/327)・[前回の契約対応 #270](https://github.com/kkamegawa/vsextensionforcodex/issues/270)

### 2. 既存の4機能群を拡張する

- **モデルプロバイダー。** 0.171.0 以降は stable の `modelProvider/default/set` に `providerId` を渡します。0.169・0.170 は承認済みの `config/value/write` を使います。`canChangeDefault` を適用し、利用者の操作ごとに1回だけ書き込みます。成功時や結果が不明な場合は読み直し、書き込みは再送しません。GPT-6.2 Sol・Astra を含め、利用可能なモデルは `model/list` の応答で決めます。[#302](https://github.com/kkamegawa/vsextensionforcodex/issues/302)・[既定値 API](https://github.com/openai/codex/pull/61397)・[モデルカタログ](https://github.com/openai/codex/pull/62106)
- **承認と診断。** 前のターンの完了が遅れても現在の承認が維持されることと、作業ディレクトリ変更後も権限プロファイルが維持されることを確認します。0.171 の `workspaceRoutingReady` は同一所有者を確認してから準備完了として扱い、理由が不明・欠損、または所有者が異なる場合は従来どおり無効化します。0.171 の `bioPolicy` は自動再試行しない拒否として表示し、それ以前の版は既存の終端エラー処理を使います。[#303](https://github.com/kkamegawa/vsextensionforcodex/issues/303)・[#305](https://github.com/kkamegawa/vsextensionforcodex/issues/305)・[遅延した完了](https://github.com/openai/codex/pull/61801)・[権限プロファイル](https://github.com/openai/codex/pull/61195)・[アカウント更新](https://github.com/openai/codex/pull/62145)・[ポリシーエラー](https://github.com/openai/codex/pull/62176)
- **スレッド管理。** 対応版でセクションの一覧・絞り込み・同期を維持します。0.171 で実験 API が有効なら `thread/search/stream` とキャンセルを使います。途中結果をサニタイズし、リクエストと接続を照合して古い通知を無視し、最終ページで結果を確定します。0.169・0.170 で実験 API が有効なら一括検索、無効ならタイトル検索を使います。0.171 で拡大された実験的な既読通知は現在の所有者が持つ既知の行に適用し、再接続後に読み直します。[#304](https://github.com/kkamegawa/vsextensionforcodex/issues/304)・[途中結果付き検索](https://github.com/openai/codex/pull/62132)・[既読通知](https://github.com/openai/codex/pull/61852)

Phase 4 の受け入れでは従来どおり 0.169 の4機能群を確認します。以降の互換性確認では、追加動作を該当する版で検証します。[#272](https://github.com/kkamegawa/vsextensionforcodex/issues/272)

### 3. アシスタント回答の表示指示を適用する

0.170 以降は、各アシスタントメッセージの本文を項目完了と表示判定まで保留し、その間は進行状態を表示します。表示・コピー・診断で本文を公開する前に `show`・`hide`・`block` を適用します。モデレーションが明示され、指示が欠損・無効・未対応なら本文を伏せます。通常の完了したメッセージにモデレーション情報がなければ表示します。中断・切断時は未確定の本文を破棄し、確定した履歴を使います。履歴・再開・fork では初回表示前に判定します。0.169 のストリーミングは従来どおりです。

[#328](https://github.com/kkamegawa/vsextensionforcodex/issues/328)・[バージョン付き回答表示](https://github.com/openai/codex/pull/60904)

### 4. MCP の登録スコープを維持する

0.171 の公開 MCP 契約で、スレッド情報・サーバー名・登録スコープの `environmentId` を、状態・リソース・ツール呼び出し・OAuth・承認の各経路に引き継ぎます。環境が null の場合はスレッド全体の登録です。環境で状態を絞る場合は `threadId` と `serverName` を指定します。対応する操作でセレクターを使い、宛先が曖昧な操作を抑止します。通常の単一環境の経路を維持し、同名サーバー間で操作を取り違えないことを確認します。

[#329](https://github.com/kkamegawa/vsextensionforcodex/issues/329)・[複数環境の MCP](https://github.com/openai/codex/pull/60905)・[登録スコープ](https://github.com/openai/codex/pull/61257)

### 5. Enterprise MCP と OTLP に対応する

公開のサインイン・状態・ポリシー契約を使い、認証、トークン交換、ヘルパー実行は CLI が担います。更新トークンを発行しない IdP には 0.171 を案内します。0.170 ではユーザー設定の OTLP HTTP ヘルパーは対象となるユーザー設定の exporter に適用します。0.171 ではシステム・MDM の管理要件でも、同じポリシー階層で OTLP HTTP exporter とヘルパーの絶対パスを指定できます。Cloud の管理要件は対象外です。画面とログに資格情報やヘッダー値を含めません。Enterprise 実環境の受け入れを免除し、その制限を記録して通常のビルド・回帰確認を適用します。

[#330](https://github.com/kkamegawa/vsextensionforcodex/issues/330)・[Enterprise MCP サインイン](https://github.com/openai/codex/pull/62129)・[ユーザー設定の OTLP ヘルパー](https://github.com/openai/codex/pull/61028)・[管理下の OTLP](https://github.com/openai/codex/pull/62110)

## 検証

バージョン移行を先に取り込みます。固定版で stable・experimental のスキーマ生成、メソッドと差分の検証を行い、実 CLI で固定版と最低版のスモークを実施します。ローカル・リモートの接続判定と、実 CLI 0.168.0 の `initialized` 前の拒否を確認します。プレリリース、ビルドメタデータ、ターゲットより新しい版の扱いを確認します。該当する版で通常の機能回帰を検証し、応答処理や操作先の境界は Fake app-server で確認します。UI 変更は Visual Studio 2026 のライト・ダークのスクリーンショットで確認します。Release ビルドの警告ゼロと Core・UI テストの成功を条件とします。[#331](https://github.com/kkamegawa/vsextensionforcodex/issues/331)

TUI のワークスペース、プレビュー、入力 Undo/Redo、カスタムの状態表示、デバイスのペアリング、非対話型のリモート `exec` は CLI 側の機能として扱います。[0.171 リリースノート](https://github.com/openai/codex/releases/tag/rust-v0.171.0)
